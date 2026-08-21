# `codex-core` 内部架构

本文拆 `codex-rs/core`：它是 Agent 运行时，不是 UI。TUI / `codex exec` / IDE 经 app-server 进来，对外句柄是 `ThreadManager` + `CodexThread`；真正转圈的是 crate 内的 `Session`。

和 [codex-rs-crate-architecture.md](./codex-rs-crate-architecture.md) 的关系：那篇把 core 画成 L3 的一个框；这篇把框打开。

统计口径是 `core/src` 下的 Rust 文件（含同目录测试）。`session/` 和 `tools/` 各约 2.4–2.6 万行，是体积主体。集成测试在 `core/tests/suite/`（约 122 个文件），优先走 `core_test_support`，不要直接 `cargo test`。

---

## 1. 它在整条链上的位置

```mermaid
flowchart TB
    AS["app-server MessageProcessor"]
    TM["ThreadManager"]
    CT["CodexThread"]
    S["Session · crate 私有"]
    LOOP["submission_loop"]
    TASK["tasks: Regular / Review / Compact / UserShell"]
    TURN["session/turn.rs · run_turn"]

    AS --> TM
    TM --> CT
    CT -->|"submit(Op)"| S
    S --> LOOP
    LOOP --> TASK
    TASK --> TURN
```

公开 API 很小，`lib.rs` 主要再导出：

| 类型 | 角色 |
|---|---|
| `ThreadManager` | 线程工厂：start / resume / fork / spawn_subagent |
| `CodexThread` | 单线程句柄，`submit(Op)`，读配置快照 |
| `TurnContext` | 一轮的配置快照（模型、审批、permission、environment） |
| `ModelClient` / `ModelClientSession` | session 级 / turn 级 Responses API |
| `Config` | core 自己的有效配置对象（加载逻辑大半在 `codex-config`） |

旧名 `ConversationManager` / `CodexConversation` 仍能编过，已 deprecated。

`Session` **不对外**。app-server 也不该直接碰它。

---

## 2. 对象图：谁持有谁

```mermaid
flowchart TB
    TM["ThreadManager"]
    CT["CodexThread"]
    S["Session"]
    SS["SessionServices"]
    ST["SessionState"]
    AT["ActiveTurn · 同时最多 1 个"]
    IQ["InputQueue"]
    TC["TurnContext · 一轮不变"]
    SC["StepContext · 一次 sampling 可变"]

    TM -->|"HashMap ThreadId"| CT
    CT --> S
    S --> SS
    S --> ST
    S --> AT
    S --> IQ
    AT --> TC
    TC --> SC
```

**`Session`**：一条线程的状态机。注释写明 *at most 1 running task at a time*，可被 `Op::Interrupt` 打断。

**`SessionServices`**（`state/service.rs`）是进程内协作对象的袋子，主要包括：

- `ModelClient`、`AuthManager`、`SharedModelsManager`
- `McpRuntime` / `McpManager`、`PluginsManager`、`HostSkillsService`
- `ExtensionRegistry` + session/thread 级 `ExtensionData`
- `UnifiedExecProcessManager`、`ExecPolicyManager`、`ApprovalStore`
- `Environment` 相关（经 `ThreadEnvironments`）、`CodeModeService`
- hooks、analytics、otel、rollout trace、`ThreadStore`

**三层上下文**不要混：

| 对象 | 寿命 | 里面有什么 |
|---|---|---|
| `Session` / `SessionConfiguration` | 整条线程 | 模型默认值、permission profile、history mode、parent/fork id |
| `TurnContext` | 一轮 | 本轮模型、审批策略、environment 快照、trace、extension_data |
| `StepContext` | 一次 sampling 请求 | 可能因 model switch 变化的 effort/tier/MCP binding/`ToolRouter`/AGENTS.md |

`run_turn` 里会循环多次 sampling；每次可以换一个 `StepContext`，`TurnContext` 通常不变。

---

## 3. 提交循环：Op 进、Event 出

`Session::spawn` 拉起 `submission_loop`（`session/handlers.rs`）。`CodexThread::submit` 把 `Op` 丢进 channel；循环里 `match` 完所有变体，**没有通配臂**。

```mermaid
sequenceDiagram
    participant C as CodexThread
    participant L as submission_loop
    participant Q as InputQueue
    participant T as RegularTask
    participant R as run_turn

    C->>L: Submission { id, Op }
    alt TurnInput StartOrSteer / StartIfIdle
        L->>Q: 入队或直接开 turn
        L->>T: spawn_task RegularTask
        T->>R: run_turn
        R-->>C: Event 流
    else Steer
        L->>Q: 注入当前 ActiveTurn
    else 审批 / elicitation / permissions
        L->>T: oneshot 解开阻塞的工具调用
    else Interrupt / Shutdown / Compact / Review / …
        L->>L: 对应 handler
    end
```

### 3.1 `Op` 全表（`codex-protocol`）

按作用分组，core 的 `submission_loop` 都要处理。

**会话控制**

| Op | 行为 |
|---|---|
| `Interrupt` | 中止当前 task，不清后台 PTY |
| `CleanBackgroundTerminals` | 关掉本线程 unified exec 进程 |
| `Shutdown` | 结束 submission_loop |
| `ThreadSettings` | 改持久线程设置，不开 turn |
| `SetThreadMemoryMode` | 是否还允许生成 memory |
| `ThreadRollback` | 丢掉最近 N 个 user turn（不回滚磁盘） |
| `ReloadUserConfig` | 热加载用户配置层 |

**开 turn / 转向**

| Op | 行为 |
|---|---|
| `TurnInput { mode }` | `StartOrSteer` / `StartIfIdle` / `Steer { expected_turn_id }` |
| `RecoverTurn` | 从打断点恢复同一 `turn_id` 继续采样 |
| `InterAgentCommunication` | 子 agent 邮件入 mailbox，必要时触发 turn |
| `Compact` | 开 `CompactTask`，总结历史 |
| `Review` | 开 `ReviewTask` 或 spawn review 子线程 |
| `RunUserShellCommand` | 用户 `!cmd`，不走模型 |

**Realtime**

`RealtimeConversationStart` / `Audio` / `Text` / `Speech` / `Close` / `ListVoices`：语音会话，旁路普通 turn。

**把工具从阻塞里放出来**（用户或客户端的答复）

| Op | 对应工具/闸门 |
|---|---|
| `ExecApproval` | shell / unified exec |
| `PatchApproval` | apply_patch |
| `ResolveElicitation` | MCP elicitation |
| `UserInputAnswer` | `request_user_input` |
| `RequestPermissionsResponse` | `request_permissions` |
| `DynamicToolResponse` | 动态/客户端工具 |
| `RefreshMcpServers` | 重建 MCP 连接与工具表 |
| `ApproveGuardianDeniedAction` | Guardian 拒绝后再试一次 |

`TurnInput` 被接受后立刻返回 `TurnInputSubmission::Started | Steered | …`，**不等** hook、写历史、采样。采样是异步 Event。

---

## 4. 一轮 Regular turn

入口：`tasks/regular.rs` → `session/turn.rs::run_turn`。

```mermaid
flowchart TD
    START["RegularTask::run"] --> PREWARM["consume startup prewarm"]
    PREWARM --> TS["发 TurnStarted"]
    TS --> COMPACT0["run_pre_sampling_compact"]
    COMPACT0 --> MCP["解析输入需要的 MCP / plugin mention"]
    MCP --> STEP["capture StepContext + ToolRouter"]
    STEP --> WS["record world_state 差量"]
    WS --> SKILL["build_skills_and_plugins"]
    SKILL --> HOOK["hooks + 记录 user input"]
    HOOK --> LOOP["sampling loop"]

    LOOP --> DRAIN["drain pending input / mailbox"]
    DRAIN --> PROMPT["build_prompt"]
    PROMPT --> STREAM["ModelClientSession 流式 Responses"]
    STREAM --> TEXT["文本 / 推理 → Event"]
    STREAM --> TOOL["ToolRouter.dispatch"]
    TOOL --> MORE{"还要继续采样?"}
    MORE -->|tool 输出 / steer| LOOP
    MORE -->|结束| AC["maybe auto-compact"]
    AC --> STOP["TurnComplete + turn_stop hooks"]
```

要点：

1. **Prewarm** 不挡 `TurnStarted`。第一轮生命周期刻意不等 websocket 预热。
2. **Pre-turn compact** 在写入本轮 user message **之前**跑，避免新输入把窗口撑爆。
3. **World state** 只注入相对上一轮的差量（`ContextualUserFragment`），不整段重写历史。
4. Sampling loop 里 pending input 默认在请求前 drain；turn 开头和刚 compact 完会推迟，以免把 steer 抢在首包前面。
5. `ModelClientSession` 整轮复用：sticky routing、websocket、retry 预算都挂在它上面。

其它 `TaskKind`：

| Kind | 模块 | 干什么 |
|---|---|---|
| `Regular` | `tasks/regular.rs` | 普通对话 |
| `Review` | `tasks/review.rs` | 代码审查，单独 prompt |
| `Compact` | `tasks/compact.rs` | 用户或策略触发的总结 |
| （辅助） | `tasks/user_shell.rs` | `!cmd`，可挂在 active turn 上 |

`Session::spawn_task` 保证同一时刻只有一个 `ActiveTurn`。

---

## 5. 工具管线

模型可见的形状在 `codex-tools`；**编排仍在 core**。

```mermaid
flowchart LR
    PLAN["spec_plan<br/>本步暴露哪些工具"]
    REG["registry"]
    ROUTER["ToolRouter"]
    HAND["handlers/"]
    ORCH["orchestrator"]
    RT["runtimes/"]
    BACK["exec-server / sandbox / V8 / MCP"]

    PLAN --> REG --> ROUTER --> HAND --> ORCH --> RT --> BACK
```

`ToolOrchestrator` 对任意 `ToolRuntime` 都是：**审批 → 选沙箱 → 尝试 → 被拒则升级沙箱重试**。网络审批可以延后，不和 exec 审批绑死。

### 5.1 Handler 分组（`tools/handlers/`）

图里可收成这几簇；下面是实际 handler。

**执行**

| Handler | 作用 |
|---|---|
| `ExecCommandHandler` / `WriteStdinHandler` | unified exec：PTY 命令 + 写 stdin |
| `ApplyPatchHandler` | 结构化补丁 |
| `WaitForEnvironmentHandler` | 等 environment 就绪 |

**MCP / 动态 / 扩展**

| Handler | 作用 |
|---|---|
| `McpHandler` | 调外部 MCP 工具 |
| `List/Read MCP Resource*` | MCP 资源 |
| `DynamicToolHandler` | 客户端动态工具 |
| `ExtensionToolAdapter` | `ext/*` 贡献的工具 |

**多 agent**

- v1：`Spawn/Wait/SendInput/Resume/CloseAgent`
- v2：`Spawn/Wait/SendMessage/FollowupTask/Interrupt/ListAgents`

**会话元工具**

`PlanHandler`、`RequestPermissionsHandler`、`RequestUserInputHandler`、`RequestPluginInstallHandler`、`ListAvailablePluginsToInstallHandler`、`ToolSearchHandler`、`GetContextRemainingHandler`、`NewContextWindowHandler`、`CurrentTimeHandler`、`SleepHandler`、`ViewImageHandler`、`SendUserMessageAsyncHandler`、`TestSyncHandler`（测试）

**Code Mode**（`tools/code_mode/`）

`CodeModeExecuteHandler` / `CodeModeWaitHandler`：把工具编进 V8，模型写 JS 而不是每个调用都走 JSON function call。`ToolMode` 为 `Direct` / `CodeMode` / `CodeModeOnly`。

### 5.2 Runtimes（真正 spawn）

`tools/runtimes/`：`unified_exec`、`apply_patch`、`zsh_fork`（Unix escalation）。Handler 负责协议和审批上下文；runtime 交给 orchestrator 做沙箱。

并行：`tools/parallel.rs` 的 `ToolCallRuntime` 在模型允许 `parallel_tool_calls` 时一起跑，取消 token 共享。

---

## 6. 模型上下文

两层：

1. **`context/`**：实现 `ContextualUserFragment` 的有界片段（user instructions、permission 说明、plugin/skills 说明、inter-agent 消息、legacy 警告、realtime 指令……）。规则是增量、有上限、单条不能到 10K tokens 量级。
2. **`context/world_state/`**：可持久化、可 diff 的分区状态：environment、permissions、AGENTS.md、model、personality、collaboration mode、plugins、tools、realtime、multi-agent。turn 开始时和上一快照比，只注入变化。

`context_manager/` 管历史条目的规范化、token 估计、function output 截断，给 compact 用。

`agents_md` / `agents_md_manager`：加载 `AGENTS.md`（及 local 变体），放进 world state。未信任项目会忽略项目 instructions。

---

## 7. Compact

不是一种实现，是一条带分支的策略。

| 模块 | 何时 |
|---|---|
| `compact.rs` | 本地总结。pre-turn / mid-turn / 手动 `Op::Compact` |
| `compact_remote.rs` | 旧远程 compact |
| `compact_remote_v2.rs` | 现行远程 compact |
| `compact_token_budget.rs` | 阈值 |
| `compact_model_fallback.rs` | 换模型后再压 |

`InitialContextInjection`：

- **DoNotInject**：pre-turn / 手动。历史换成 summary，下一轮 regular turn 会完整重注 initial context。
- **BeforeLastUserMessage**：mid-turn。模型训练假设 summary 在历史末尾，所以 initial context 插在最后一条真实 user message 上面。

---

## 8. 其它子系统（图中合并，这里展开）

### 8.1 线程与多 agent

| 模块 | 职责 |
|---|---|
| `thread_manager.rs` | 创建/恢复/fork、子 agent、thread store、code-mode provider |
| `codex_thread.rs` | 对外 submit / 读 snapshot |
| `agent/` | 子 agent 注册、深度限制、control/spawn/residency |
| `agent_communication.rs` | mailbox 收发 telemetry |
| `codex_delegate.rs` | 把活委派成另一条 Session |
| `session/multi_agents.rs` | 线程内多 agent 协调 |

### 8.2 MCP / plugins / skills

| 模块 | 职责 |
|---|---|
| `mcp.rs` + `session/mcp*.rs` | 连接生命周期、prewarm、refresh |
| `mcp_tool_call.rs` | 一次 MCP 调用（含审批模板） |
| `mcp_tool_exposure.rs` | 哪些 MCP 工具出现在模型面前 |
| `plugins/` | mention、注入、discoverable 推荐 |
| `skills.rs` | 隐式 skill 调用 |
| `connectors.rs` | app/connector 选择 |

### 8.3 执行与安全

| 模块 | 职责 |
|---|---|
| `exec.rs` / `exec_env.rs` / `spawn.rs` | 进程环境、spawn |
| `exec_policy.rs` | 前缀策略（底下是 `codex-execpolicy`） |
| `unified_exec/` | 后台 PTY 进程管理、head-tail buffer |
| `safety.rs` | 命令安全性判断 |
| `sandboxing/` | 接到 `codex-sandboxing` |
| `windows_sandbox.rs` | Windows 策略细节 |
| `apply_patch.rs` | core 侧补丁入口（实现在 `codex-apply-patch`） |
| `guardian/` | 审批审查、prompt、circuit breaker；体积大，测试更多 |
| `network_policy_decision.rs` | 受管网络是否放行 |

### 8.4 模型 I/O

| 模块 | 职责 |
|---|---|
| `client.rs` | `ModelClient`：鉴权、预热 WS、sticky routing、retry |
| `client_common.rs` | `Prompt` / `ResponseEvent` |
| `responses_retry.rs` / `responses_metadata.rs` | 重试与请求元数据 |
| `realtime_conversation.rs` 等 | 语音会话 |
| `image_preparation.rs` | 图像预算与缩放 |

### 8.5 配置（core 内的 `config/`）

`codex-config` 做层合并；**core 的 `config/mod.rs`（约 4.6k 行）** 把 TOML 收成运行时 `Config`：permission profile、feature、MCP、proxy、agent roles。`config/edit.rs` 负责写回。新字段优先加在 `codex-config`，不要把加载逻辑再堆进 core。

### 8.6 持久化胶水

真正的 JSONL / SQLite 在 `codex-rollout`、`codex-thread-store`、`codex-state`。core 里是：

- `rollout.rs`、`session/rollout_reconstruction.rs`：从 rollout 重建 Session
- `thread_rollout_truncation.rs`：按 turn id 截断
- `state_db_bridge.rs`：接到 state DB

### 8.7 Hooks / 杂项

`hook_runtime.rs`、`hook_mcp_executor.rs`：session start / turn stop / compact 前后的用户 hook。`elicitation.rs`、`attestation.rs`、`installation_id.rs`、`shell.rs`、`event_mapping.rs`（`ResponseItem` → `TurnItem`）。

---

## 9. `core/src` 模块清单（按体积分组）

数字含同文件测试，便于知道「改哪里会碰到一块大石头」。

```mermaid
flowchart BT
    subgraph small["小模块 · 多数 &lt; 400 行"]
        MISC["apply_patch · safety · spawn · shell<br/>skills · web_search · attestation<br/>event_mapping · otel_init · util"]
    end

    subgraph mid["中等 · 编排辅助"]
        TM["thread_manager · codex_thread"]
        CL["client · realtime_conversation"]
        CP["compact* · context_manager"]
        AG["agent/ · unified_exec/"]
        PL["plugins/ · mcp* · hook_runtime"]
    end

    subgraph big["主体"]
        SESS["session/"]
        TOOLS["tools/"]
        CFG["config/"]
        CTX["context/"]
        GUA["guardian/"]
    end

    small --> mid --> big
```

| 区域 | 约行数 | 说明 |
|---|---|---|
| `session/` | 26k（其中 `tests.rs` 11k，`mod.rs` 4.3k，`turn.rs` 2.8k） | 状态机 + Op 分发 + turn。`mod.rs` 已经过大 |
| `tools/` | 24k（`handlers/` 19k，`runtimes/` 5k） | 工具编排。新 handler 必须新文件 |
| `guardian/` | 9.5k（测试 3.8k） | 审批审查 |
| `config/` | 8.9k（测试为主；`mod.rs` 4.6k） | 运行时 Config |
| `context/` | 4.9k | fragment + world_state |
| `agent/` | 3.3k | 子 agent |
| `unified_exec/` | 3.1k | 后台终端 |
| `client.rs` | 2.5k | 模型客户端 |
| `realtime_conversation.rs` | 2.5k | 语音 |
| `mcp_tool_call.rs` | 2.3k | 单次 MCP 调用 |
| `thread_manager.rs` | 2.2k | 工厂 |
| `tasks/` | 2.0k | Regular/Review/Compact/UserShell |
| 其余单文件 | 多数 &lt; 1.2k | 见第 8 节 |

workspace 规则：模块目标 &lt; 500 LoC、超过约 800 就不要再往里加功能。`session/mod.rs`、`session/turn.rs`、`config/mod.rs`、`client.rs`、`thread_manager.rs` 都已经超标；新逻辑用新文件。

---

## 10. 测试怎么铺

- **集成测试**：`core/tests/suite/*.rs`，用 `TestCodexBuilder::build_with_auto_env()` + `core_test_support::responses` mock SSE。改 agent 逻辑必须加这里的测试。
- **单元测试**：`*_tests.rs` 或 `#[path = "..._tests.rs"]`。
- **远程/Wine**：`README.md` 里的 skip 宏（`skip_if_remote!`、`skip_if_wine_exec!` 等）。app-server 和 exec-server 可以不在同一 OS。

跑：`just test -p codex-core`（在 `codex-rs` 目录）。不要直接 `cargo test`。

---

## 11. 分层泄漏与放代码的位置

core 已经依赖 `exec-server` 和 `app-server-protocol`：Session 直接握 `EnvironmentManager`，对外 item 映射也在 core 里。这是现状，不是目标形态。

| 你要加的东西 | 优先放哪 |
|---|---|
| 模型可见工具 schema / 适配 | `codex-tools`，不要再胀 `core/src/tools/spec.rs` 这类历史位置 |
| 可插拔能力（memories、goals…） | `ext/*` + `extension-api`，app-server `extensions.rs` 注册 |
| 新内置工具 | `tools/handlers/` 新文件 + `spec_plan` 注册；runtime 若要 spawn 则 `tools/runtimes/` |
| 新的模型窗口片段 | `context/` 新 fragment，实现 `ContextualUserFragment` |
| 配置字段 | `codex-config`，core `config/` 只做运行时投影 |
| turn 编排、审批、compact 策略 | 只能留在 core，但**新模块**，不要继续写进 `session/mod.rs` / `turn.rs` |

AGENTS.md 的原话仍然有效：**resist adding code to codex-core**。

---

## 12. 按问题找文件

| 问题 | 文件 |
|---|---|
| 用户消息怎么变成一轮 | `session/turn_input.rs` → `tasks/regular.rs` → `session/turn.rs` |
| Op 分发 | `session/handlers.rs::submission_loop` |
| 组 prompt | `session/turn.rs::build_prompt`、`context/`、`context/world_state/` |
| 打模型 | `client.rs` |
| 工具出现在模型面前 | `tools/spec_plan.rs` |
| 工具真正执行 | `tools/handlers/…` → `orchestrator.rs` → `runtimes/` |
| 审批 / 沙箱升级 | `tools/orchestrator.rs`、`tools/approvals.rs`、`guardian/` |
| compact | `compact.rs`、`compact_remote_v2.rs` |
| 子 agent | `agent/`、`tools/handlers/multi_agents*.rs`、`thread_manager.rs::spawn_subagent` |
| MCP | `mcp.rs`、`mcp_tool_call.rs`、`session/mcp*.rs` |
| 开/恢复线程 | `thread_manager.rs`、`codex_thread.rs` |
| 有效配置 | `config/mod.rs` |

读代码最短路径：`thread_manager.rs` → `codex_thread.rs` → `session/handlers.rs` → `tasks/regular.rs` → `session/turn.rs` → `tools/orchestrator.rs`。
