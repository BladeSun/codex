# `codex-rs` crate 架构

本文是对 `codex-rs/` 的 crate 级全量分析：先给运行时怎么串，再给分层图，然后把图里合并掉的节点逐条展开。图用 Mermaid；crate 名是 Cargo package name（`codex-*`），目录名写在后面。

读图约定：

- 箭头表示**依赖方向**（上层可以用下层），不是运行时调用次数。
- `foo/*` 是目录通配，不是 Cargo 特性。
- 分层是**意图**，不是编译器强制的 DAG。越层依赖写在文末。

---

## 1. 运行时总览

`codex-cli` 打出一个 `codex` 二进制。交互 TUI、`codex exec`、IDE、SDK 都把 app-server 当控制面；Agent 循环在 `codex-core`；命令落地在 exec-server 和沙箱。

```mermaid
flowchart TB
    subgraph surfaces["L4 表面"]
        CLI["cli · codex 二进制"]
        TUI["tui"]
        EXEC["exec"]
        IDE["IDE / SDK / Desktop"]
        MCPS["mcp-server"]
        CLOUD["cloud-tasks"]
        PROXY["responses-api-proxy"]
    end

    subgraph control["L4 控制面"]
        ASC["app-server-client"]
        ASD["app-server-daemon"]
        AS["app-server"]
        AST["app-server-transport"]
        EXTREG["ext/* 在此组装"]
    end

    subgraph runtime["L3 编排"]
        CORE["core"]
        COREAPI["core-api"]
    end

    subgraph domain["L2 领域服务"]
        PLUGINS["core-plugins"]
        MCP["codex-mcp"]
        ES["exec-server"]
        CM["code-mode 家族"]
        STORE["history / rollout / thread-store / state"]
        AUTH["login / models-manager"]
    end

    subgraph execp["L1 执行与模型 I/O"]
        TOOLS["tools"]
        SB["sandboxing 家族"]
        API["http-client → client → api"]
        EA["extension-api"]
    end

    CLI --> TUI
    CLI --> EXEC
    CLI --> AS
    CLI --> MCPS
    CLI --> CLOUD
    CLI --> PROXY
    TUI --> ASC
    EXEC --> ASC
    IDE --> ASC
    ASC --> AS
    ASD --> AS
    AS --> AST
    AS --> EXTREG
    AS --> CORE
    CORE --> COREAPI
    CORE --> PLUGINS
    CORE --> MCP
    CORE --> ES
    CORE --> CM
    CORE --> STORE
    CORE --> AUTH
    CORE --> TOOLS
    CORE --> SB
    CORE --> API
    CORE --> EA
```

内部协议是 `protocol` 里的 `Op` / `Event`（submission queue / event queue）。对外协议是 `app-server-protocol` 的 JSON-RPC v2。TUI 和 exec 走进程内 channel，语义仍是同一套 RPC。

一轮 turn 的数据流：

```mermaid
sequenceDiagram
    participant U as TUI / exec / IDE
    participant AS as app-server
    participant TM as ThreadManager
    participant S as Session
    participant M as ModelClient
    participant R as ToolRouter
    participant O as ToolOrchestrator
    participant E as exec-server / sandbox

    U->>AS: thread/start 或 turn/start
    AS->>TM: 创建或恢复线程
    TM->>S: CodexThread.submit(Op)
    S->>S: 组 Prompt：world state · skills · tools
    S->>M: 流式 Responses API
    alt 文本或推理
        S-->>AS: Event
        AS-->>U: item/* notification
    else 工具调用
        S->>R: ToolCall
        R->>O: 审批 → 选沙箱 → 执行
        O->>E: spawn / patch / MCP / code-mode
        E-->>S: ToolOutput
        S->>M: 写回下一轮请求
    end
    S->>S: 必要时 compact
    S-->>U: turn completed
```

---

## 2. Crate 分层全图

workspace `members` 共 134 个。图里把相近 crate 收成带 `*` 的节点，避免 100+ 个框挤在一张图里。每个 `*` 节点在第 3 节有完整清单。

另外 6 个 path 依赖 crate 未进 `members`，在第 4 节单独列出，图中用虚线框。

```mermaid
flowchart BT
    subgraph L0["L0 基础：类型、配置、通用工具"]
        P["protocol"]
        ASP["app-server-protocol"]
        ASPM["app-server-protocol-noop-macros"]
        FEAT["features"]
        CFG["config"]
        CTX["context-fragments"]
        PR["prompts"]
        CMT["collaboration-mode-templates"]
        ITEMS["ext/items"]
        UTILS["utils/*"]
        ADJ["git-utils · file-system · async-utils<br/>ansi-escape · uds · stdio-to-uds"]
        HOME["codex-home · install-context<br/>terminal-detection · process-hardening"]
        OBS["otel · diagnostics · build-info"]
        MACROS["experimental-api-macros"]
    end

    subgraph L1["L1 可复用能力：还不编排 Session"]
        TOOLS["tools"]
        EA["ext/extension-api"]
        PLUG["plugin"]
        SANDBOX["sandboxing 家族"]
        ESP["exec-server-protocol"]
        CMP["code-mode-protocol"]
        CMR["code-mode-runtime"]
        PATCH["apply-patch · execpolicy"]
        SHELL["shell-command · shell-escalation"]
        HTTP["http-client · websocket-client"]
        CLIENT["codex-client · codex-api"]
        MP["model-provider-info · model-provider"]
        SK["skills"]
        CONN["connectors"]
        NP["network-proxy"]
        FS["file-search · file-watcher"]
        ARG0["arg0"]
        RMCP["rmcp-client"]
        MEM["memories/read · memories/write"]
        TEL["analytics · feedback · hooks"]
        ID["identity 家族"]
        AGS["agent-graph-store"]
        SEC["keyring-store · secrets"]
    end

    subgraph L2["L2 领域服务"]
        LOGIN["login"]
        MM["models-manager"]
        PERSIST["history · rollout · rollout-trace<br/>thread-store · state"]
        CP["core-plugins"]
        MCP["codex-mcp"]
        ES["exec-server"]
        CM["code-mode · code-mode-host"]
        BACKEND["backend-client · chatgpt"]
        CLOUDC["cloud-config · cloud-tasks-client"]
        OSS["ollama · lmstudio"]
        EXT["ext/* 功能扩展"]
        AST["app-server-transport"]
        RDC["response-debug-context"]
        EAM["external-agent-migration"]
        BOM["backend-openapi-models"]
        MH["message-history"]
    end

    subgraph L3["L3 编排"]
        CORE["core"]
        COREAPI["core-api"]
    end

    subgraph L4["L4 控制面与产品表面"]
        AS["app-server"]
        ASC["app-server-client"]
        ASD["app-server-daemon"]
        TUI["tui"]
        EXEC["exec"]
        MCPS["mcp-server"]
        CLI["cli"]
        CT["cloud-tasks"]
        RAP["responses-api-proxy"]
    end

    subgraph LX["测试、样例、实验"]
        TEST["test-support 家族"]
        SAMPLE["thread-manager-sample · v8-poc"]
    end

    L0 --> L1
    L1 --> L2
    L2 --> L3
    CORE --> COREAPI
    L3 --> L4
    TUI --> ASC
    EXEC --> ASC
    ASC --> AS
    ASD --> AS
    CLI --> TUI
    CLI --> EXEC
    CLI --> AS
    CLI --> MCPS
    CLI --> CT
    CLI --> RAP
```

---

## 3. 合并节点展开

下面每个表对应图中的一个合并节点。未合并的节点（例如 `core`、`login`）在第 4 节的总表里仍有条目。

### 3.1 `utils/*`（24）

全部在 `codex-rs/utils/`。原则是：无 Session 知识、可被任意层依赖、每个 crate 只做一件小事。

| 目录 | package | 职责 |
|---|---|---|
| `utils/absolute-path` | `codex-utils-absolute-path` | 绝对路径 newtype |
| `utils/path-utils` | `codex-utils-path` | 路径规范化、symlink、原子写 |
| `utils/path-uri` | `codex-utils-path-uri` | 跨平台 `file:` URI |
| `utils/home-dir` | `codex-utils-home-dir` | home 目录解析 |
| `utils/cli` | `codex-utils-cli` | 各二进制共享的 clap 片段、config override |
| `utils/string` | `codex-utils-string` | 字符串小工具 |
| `utils/elapsed` | `codex-utils-elapsed` | 耗时格式化 |
| `utils/cache` | `codex-utils-cache` | 通用缓存 |
| `utils/image` | `codex-utils-image` | 图像预处理 |
| `utils/audio` | `codex-utils-audio` | 音频预处理与按时长估 token |
| `utils/pty` | `codex-utils-pty` | PTY 会话，exec-server 用 |
| `utils/template` | `codex-utils-template` | 严格 `{{ name }}` 模板 |
| `utils/json-to-toml` | `codex-utils-json-to-toml` | JSON → TOML |
| `utils/output-truncation` | `codex-utils-output-truncation` | 工具/exec 输出截断 |
| `utils/stream-parser` | `codex-utils-stream-parser` | 流式文本解析 |
| `utils/fuzzy-match` | `codex-utils-fuzzy-match` | 模糊匹配（TUI 搜索等） |
| `utils/plugins` | `codex-utils-plugins` | 插件路径、mention sigil、MCP connector 辅助 |
| `utils/approval-presets` | `codex-utils-approval-presets` | 审批预设 |
| `utils/sandbox-summary` | `codex-utils-sandbox-summary` | 沙箱策略的人可读摘要 |
| `utils/sleep-inhibitor` | `codex-utils-sleep-inhibitor` | 跑 turn 时阻止系统休眠 |
| `utils/oss` | `codex-utils-oss` | 本地 OSS 提供方选择（TUI/exec 共用） |
| `utils/readiness` | `codex-utils-readiness` | 带 token 的就绪旗标 |
| `utils/rustls-provider` | `codex-utils-rustls-provider` | rustls crypto provider 初始化 |
| `utils/cargo-bin` | `codex-utils-cargo-bin` | 测试里解析工作区二进制路径（Cargo 与 Bazel） |

与 `utils/*` 同类、但不在该目录下的相邻 crate：

| 目录 | package | 职责 |
|---|---|---|
| `git-utils` | `codex-git-utils` | git 信息、diff、worktree |
| `file-system` | `codex-file-system` | 抽象 FS，本地与 exec-server 远程共用 |
| `async-utils` | `codex-async-utils` | 取消、`OrCancel` 等异步辅助 |
| `ansi-escape` | `codex-ansi-escape` | ANSI 转义处理 |
| `uds` | `codex-uds` | 跨平台 Unix domain socket |
| `stdio-to-uds` | `codex-stdio-to-uds` | 把 stdio 转到 UDS，隐藏 helper |

图中的 `ADJ` 节点就是上面这 6 个。

### 3.2 观测与安装上下文

图中 `OBS` + `HOME` + `MACROS`。

| 目录 | package | 职责 |
|---|---|---|
| `otel` | `codex-otel` | OpenTelemetry、session telemetry |
| `diagnostics` | `codex-diagnostics` | 诊断计数、gauge |
| `build-info` | `codex-build-info` | 当前运行时的 release 身份 |
| `codex-home` | `codex-home` | `CODEX_HOME`、用户 instructions 提供方 |
| `install-context` | `codex-install-context` | 安装渠道、更新相关上下文 |
| `terminal-detection` | `codex-terminal-detection` | 终端探测，供 UA 与 TUI 配置 |
| `process-hardening` | `codex-process-hardening` | 进程加固（禁用 core dump 等） |
| `codex-experimental-api-macros` | `codex-experimental-api-macros` | 实验 API 的 derive / 标记 |

### 3.3 协议与配置（L0 未合并的核心）

这些在图里是独立框，因为几乎所有上层都点名依赖它们。

| 目录 | package | 职责 |
|---|---|---|
| `protocol` | `codex-protocol` | 内部 `Op`/`Event`、模型类型、权限、审批。应少依赖、少业务逻辑 |
| `app-server-protocol` | `codex-app-server-protocol` | 对外 JSON-RPC。新 API 只加 v2 |
| `app-server-protocol-noop-macros` | `codex-app-server-protocol-noop-macros` | 生产构建里把 ts-rs/schemars derive 换成空操作 |
| `features` | `codex-features` | 功能开关 registry 与解析 |
| `config` | `codex-config` | 多层 TOML 合并、origin 追踪 |
| `context-fragments` | `codex-context-fragments` | `ContextualUserFragment` 等注入模型窗口的有界片段 |
| `prompts` | `codex-prompts` | 内置 prompt 文本（如 review） |
| `collaboration-mode-templates` | `codex-collaboration-mode-templates` | 协作模式模板 |
| `ext/items` | `codex-extension-items` | 扩展拥有的展示 item 类型。刻意放在 protocol **之下**，让 core 能携带它们却不拥有各扩展的 schema |

### 3.4 沙箱家族（图中 `sandboxing 家族`）

| 目录 | package | 职责 |
|---|---|---|
| `sandboxing` | `codex-sandboxing` | 统一 `SandboxManager`：选后端、变换 spawn、记录 violation |
| `linux-sandbox` | `codex-linux-sandbox` | Linux helper：seccomp + bubblewrap；也可经 `arg0` 再执行 |
| `bwrap` | `codex-bwrap` | 捆绑 / 定位 bubblewrap |
| `windows-sandbox-rs` | `codex-windows-sandbox` | Windows restricted token / elevated sandbox。path 依赖，未进 `members` |

macOS Seatbelt 实现在 `sandboxing` 内部（`seatbelt` 模块），没有单独 crate。

### 3.5 模型 I/O 栈

图中 `http-client · websocket-client` 和 `codex-client · codex-api`。

| 目录 | package | 职责 |
|---|---|---|
| `http-client` | `codex-http-client` | 工作区唯一应直接碰 reqwest 的地方：连接池、代理、自定义 CA |
| `websocket-client` | `codex-websocket-client` | 带代理的 WebSocket |
| `codex-client` | `codex-client` | 重试、SSE 分帧、请求 telemetry。不感知 OpenAI API |
| `codex-api` | `codex-api` | Responses / Compact / Memories / Realtime 的 typed client |
| `model-provider-info` | `codex-model-provider-info` | 内置 + 用户定义的 provider 注册表 |
| `model-provider` | `codex-model-provider` | provider 运行时实现 |
| `models-manager` | `codex-models-manager` | 模型目录刷新与缓存（L2，因为有网络/状态） |

`core` 的 `ModelClient` 叠在 `codex-api` 上，负责 session/turn 级路由、预热 websocket、鉴权刷新。不要在 core 里再拼 HTTP。

### 3.6 身份与密钥（图中 `identity 家族` + `keyring-store · secrets`）

| 目录 | package | 职责 |
|---|---|---|
| `login` | `codex-login` | ChatGPT / API key / device code；`AuthManager` |
| `agent-identity` | `codex-agent-identity` | Agent 身份断言 |
| `workload-identity` | `codex-workload-identity` | 工作负载身份 |
| `aws-auth` | `codex-aws-auth` | AWS 凭证 |
| `keyring-store` | `codex-keyring-store` | 系统钥匙串 |
| `secrets` | `codex-secrets` | 密钥存取 |

### 3.7 `ext/*`（14）

全部在 `codex-rs/ext/`。其中两个**不是**功能扩展，分层不同，图里也分开画了：

| 目录 | package | 图中位置 | 职责 |
|---|---|---|---|
| `ext/items` | `codex-extension-items` | L0 | 扩展展示 item 的类型 |
| `ext/extension-api` | `codex-extension-api` | L1 | contributor trait 与 `ExtensionRegistry` |

其余 12 个是功能扩展，在 `app-server/src/extensions.rs` 里 `install()` 进 registry。图中 `ext/* 功能扩展` 指的是它们：

| 目录 | package | 职责 |
|---|---|---|
| `ext/skills` | `codex-skills-extension` | skill 目录、检索、注入 prompt |
| `ext/memories` | `codex-memories-extension` | 记忆工具（list/read/search/note） |
| `ext/goal` | `codex-goal-extension` | `/goal`、预算、续跑 |
| `ext/queue` | `codex-queue-extension` | 空闲时投递排队用户消息 |
| `ext/mcp` | `codex-mcp-extension` | MCP 与 executor plugin 贡献 |
| `ext/web-search` | `codex-web-search-extension` | 联网搜索工具 |
| `ext/image-generation` | `codex-image-generation-extension` | 生图工具 |
| `ext/guardian-v2` | `codex-guardian-v2` | 异步安全评分，可再 spawn review agent |
| `ext/git-attribution` | `codex-git-attribution` | 改动归属 |
| `ext/history-notes` | `codex-history-notes-extension` | 历史笔记 |
| `ext/agent` | `codex-agent-extension` | 多 agent 相关扩展 |
| `ext/connectors` | `codex-connectors-extension` | executor 侧 connector 声明加载 |

相关但不在 `ext/` 下：

| 目录 | package | 职责 |
|---|---|---|
| `skills` | `codex-skills` | skill 文件格式与加载（扩展的底层） |
| `memories/read` | `codex-memories-read` | 记忆注入、citation、读路径 telemetry |
| `memories/write` | `codex-memories-write` | 启动时记忆流水线、写路径 |
| `connectors` | `codex-connectors` | connector 运行时 |
| `plugin` | `codex-plugin` | 插件包模型、id、source provider |
| `core-plugins` | `codex-core-plugins` | marketplace、安装、manifest、远程 bundle |
| `hooks` | `codex-hooks` | 用户/项目 hook 配置与执行 |

扩展是**进程内 Rust trait**，不是热加载动态库。marketplace 管「装了什么」；`extension-api` 管「怎么钩进 turn」。

### 3.8 code-mode 家族

| 目录 | package | 职责 |
|---|---|---|
| `code-mode-protocol` | `codex-code-mode-protocol` | host ↔ runtime 的协议类型 |
| `code-mode-runtime` | `codex-code-mode-runtime` | 沙箱化 V8 里跑 JS 工具编排 |
| `code-mode` | `codex-code-mode` | 会话提供方：进程内 / websocket / gRPC |
| `code-mode-host` | `codex-code-mode-host` | 独立 host 进程 |
| `v8-poc` | `codex-v8-poc` | 预留给后续 V8 实验的 Bazel 桩 |

Code Mode 是第三条工具路径（相对 Direct function call 与 MCP）：模型写 JS，在 V8 里调工具，而不是每个调用都走一轮 JSON tool call。

### 3.9 持久化家族（图中 `history · rollout · …`）

| 目录 | package | 职责 |
|---|---|---|
| `history` | `codex-history` | 模型历史与 rollout 的领域类型 |
| `rollout` | `codex-rollout` | 会话 JSONL 落盘、发现、归档 |
| `rollout-trace` | `codex-rollout-trace` | trace bundle 的 schema / writer / reducer |
| `thread-store` | `codex-thread-store` | 以 `ThreadId` 为句柄的存储中立接口 + 本地实现 |
| `state` | `codex-state` | 把 rollout 元数据镜像进 SQLite |
| `message-history` | `codex-message-history` | `~/.codex/history.jsonl` 全局追加历史。path 依赖，未进 `members` |
| `agent-graph-store` | `codex-agent-graph-store` | 子 agent 的父子拓扑，存储中立 |

### 3.10 云、后端、本地模型

| 目录 | package | 职责 |
|---|---|---|
| `cloud-config` | `codex-cloud-config` | 云下发配置的传输、缓存、刷新。解析仍在 `config` |
| `cloud-tasks-client` | `codex-cloud-tasks-client` | Codex Cloud 任务 HTTP 客户端 |
| `cloud-tasks` | `codex-cloud-tasks` | `codex cloud` CLI |
| `cloud-tasks-mock-client` | `codex-cloud-tasks-mock-client` | 上述客户端的测试替身 |
| `backend-client` | `codex-backend-client` | Codex 后端 API 客户端 |
| `codex-backend-openapi-models` | `codex-backend-openapi-models` | 后端 OpenAPI 生成模型 |
| `chatgpt` | `codex-chatgpt` | ChatGPT 侧任务/connector/`codex apply`。path 依赖，未进 `members` |
| `ollama` | `codex-ollama` | Ollama 本地模型 |
| `lmstudio` | `codex-lmstudio` | LM Studio 本地模型 |

### 3.11 app-server 卫星

| 目录 | package | 职责 |
|---|---|---|
| `app-server` | `codex-app-server` | JSON-RPC 服务、`MessageProcessor`、扩展组装、in-process runtime |
| `app-server-protocol` | `codex-app-server-protocol` | 见 3.3 |
| `app-server-transport` | `codex-app-server-transport` | stdio / unix / websocket 传输 |
| `app-server-client` | `codex-app-server-client` | TUI/exec 用的 in-process 客户端门面 |
| `app-server-daemon` | `codex-app-server-daemon` | 本机共享 daemon、remote control 生命周期 |
| `app-server-test-client` | `codex-app-server-test-client` | 打真实二进制的协议测试客户端 |

### 3.12 测试与样例（图中 `test-support 家族`）

| 目录 | package | 是否 `members` | 职责 |
|---|---|---|---|
| `exec-server/tests/support` | `codex-exec-server-test-support` | 是 | exec-server 集成测试夹具 |
| `app-server-test-client` | `codex-app-server-test-client` | 是 | 见上 |
| `test-binary-support` | `codex-test-binary-support` | 是 | 测试里定位/启动工作区二进制 |
| `thread-manager-sample` | `codex-thread-manager-sample` | 是 | `ThreadManager` 用法样例 |
| `v8-poc` | `codex-v8-poc` | 是 | 见 3.8 |
| `app-server/tests/common` | `app_test_support` | 否 | app-server 集成测试 |
| `core/tests/common` | `core_test_support` | 否 | core 集成测试（`test_codex`、SSE mock） |
| `mcp-server/tests/common` | `mcp_test_support` | 否 | mcp-server 测试 |

---

## 4. 未合并节点 + 全量表

图里单独成框、上面分组表没覆盖完的 crate：

| 目录 | package | 层 | 职责 |
|---|---|---|---|
| `core` | `codex-core` | L3 | Agent 运行时：`ThreadManager`、`Session`、turn、ToolRouter、compact、MCP glue。**尽量别再往里加代码**。内部拆解见 [codex-core-architecture.md](./codex-core-architecture.md) |
| `core-api` | `codex-core-api` | L3 | 对 `core` 的再导出门面，不是第二套运行时 |
| `tools` | `codex-tools` | L1 | 模型可见的 `ToolSpec`/`ToolCall`/`ToolExecutor`，以及 MCP/code-mode 适配。不持有 Session |
| `apply-patch` | `codex-apply-patch` | L1 | 结构化补丁 |
| `execpolicy` | `codex-execpolicy` | L1 | 命令前缀策略（Starlark `prefix_rule`） |
| `shell-command` | `codex-shell-command` | L1 | 命令解析与安全辅助 |
| `shell-escalation` | `codex-shell-escalation` | L1 | 提权/escalation 路径 |
| `arg0` | `codex-arg0` | L1 | 按 argv0 把同一二进制再执行为 sandbox / apply-patch helper |
| `exec-server-protocol` | `codex-exec-server-protocol` | L1 | exec-server JSON-RPC 类型 |
| `exec-server` | `codex-exec-server` | L2 | 进程/PTY/文件 JSON-RPC 服务；可远程 Noise relay |
| `network-proxy` | `codex-network-proxy` | L1 | 受管网络代理与域名策略 |
| `file-search` | `codex-file-search` | L1 | 工作区文件搜索 |
| `file-watcher` | `codex-file-watcher` | L1 | 订阅路径的粗粒度变更通知 |
| `rmcp-client` | `codex-rmcp-client` | L1 | MCP 客户端（rmcp） |
| `codex-mcp` | `codex-mcp` | L2 | Codex 侧 MCP 连接管理、工具缓存 |
| `mcp-server` | `codex-mcp-server` | L4 | 把 Codex 自身暴露成 MCP server |
| `analytics` | `codex-analytics` | L1 | 分析事件 |
| `feedback` | `codex-feedback` | L1 | 用户反馈 |
| `response-debug-context` | `codex-response-debug-context` | L2 | 响应调试上下文 |
| `external-agent-migration` | `codex-external-agent-migration` | L2 | 从外部 agent 配置迁入 |
| `tui` | `codex-tui` | L4 | 交互终端。经 in-process app-server 驱动会话 |
| `exec` | `codex-exec` | L4 | 非交互；stdout 只允许最终结果或 JSONL |
| `cli` | `codex-cli` | L4 | `codex` 多工具入口：分发 TUI/exec/login/plugin/cloud/… |
| `responses-api-proxy` | `codex-responses-api-proxy` | L4 | 内部 Responses API 代理 |

### 4.1 workspace `members` 完整目录列表（134）

按 `Cargo.toml` 声明顺序，便于核对图有没有漏：

`aws-auth`, `analytics`, `agent-graph-store`, `agent-identity`, `backend-client`, `bwrap`, `build-info`, `ansi-escape`, `async-utils`, `app-server`, `app-server-transport`, `app-server-daemon`, `app-server-client`, `app-server-protocol`, `app-server-protocol-noop-macros`, `app-server-test-client`, `apply-patch`, `arg0`, `feedback`, `features`, `install-context`, `codex-backend-openapi-models`, `code-mode`, `code-mode-host`, `code-mode-protocol`, `code-mode-runtime`, `codex-home`, `cloud-config`, `cloud-tasks`, `cloud-tasks-client`, `cloud-tasks-mock-client`, `cli`, `collaboration-mode-templates`, `connectors`, `config`, `context-fragments`, `shell-command`, `shell-escalation`, `skills`, `core`, `core-api`, `core-plugins`, `diagnostics`, `hooks`, `history`, `http-client`, `secrets`, `exec`, `file-system`, `exec-server-protocol`, `exec-server`, `exec-server/tests/support`, `execpolicy`, `ext/agent`, `ext/connectors`, `ext/extension-api`, `ext/goal`, `ext/git-attribution`, `ext/guardian-v2`, `ext/history-notes`, `ext/image-generation`, `ext/items`, `ext/memories`, `ext/mcp`, `ext/queue`, `ext/skills`, `ext/web-search`, `external-agent-migration`, `keyring-store`, `file-search`, `file-watcher`, `linux-sandbox`, `lmstudio`, `login`, `codex-mcp`, `mcp-server`, `memories/read`, `memories/write`, `model-provider-info`, `models-manager`, `network-proxy`, `ollama`, `process-hardening`, `protocol`, `prompts`, `rollout`, `rollout-trace`, `rmcp-client`, `responses-api-proxy`, `response-debug-context`, `sandboxing`, `stdio-to-uds`, `otel`, `tui`, `tools`, `v8-poc`, `websocket-client`, `workload-identity`, `utils/absolute-path`, `utils/audio`, `utils/path-uri`, `utils/cargo-bin`, `git-utils`, `utils/cache`, `utils/image`, `utils/json-to-toml`, `utils/home-dir`, `utils/pty`, `utils/readiness`, `utils/rustls-provider`, `utils/string`, `utils/cli`, `utils/elapsed`, `utils/sandbox-summary`, `utils/sleep-inhibitor`, `utils/approval-presets`, `utils/oss`, `utils/output-truncation`, `utils/path-utils`, `utils/plugins`, `utils/fuzzy-match`, `utils/stream-parser`, `utils/template`, `codex-client`, `codex-api`, `state`, `terminal-detection`, `test-binary-support`, `thread-manager-sample`, `thread-store`, `uds`, `codex-experimental-api-macros`, `plugin`, `model-provider`

### 4.2 未进 `members` 的 crate（6）

| 目录 | package | 原因 |
|---|---|---|
| `chatgpt` | `codex-chatgpt` | workspace.dependencies 的 path crate，CLI/`codex apply` 使用 |
| `message-history` | `codex-message-history` | 同上，TUI 用全局 JSONL 历史 |
| `windows-sandbox-rs` | `codex-windows-sandbox` | Windows 专用，core/tui 以 path 依赖 |
| `app-server/tests/common` | `app_test_support` | 仅测试 |
| `core/tests/common` | `core_test_support` | 仅测试 |
| `mcp-server/tests/common` | `mcp_test_support` | 仅测试 |

---

## 5. 工具与扩展怎么挂到分层上

```mermaid
flowchart LR
    subgraph host["L1 tools"]
        SPEC["ToolSpec / ToolName"]
        ADAPT["MCP / dynamic / code-mode 适配"]
    end

    subgraph coreTools["L3 core/src/tools"]
        PLAN["spec_plan"]
        ROUTER["ToolRouter"]
        HAND["handlers"]
        ORCH["orchestrator"]
        RT["runtimes"]
    end

    subgraph backends["落地"]
        DIRECT["本机 spawn"]
        V8["code-mode-runtime"]
        REMOTE["exec-server"]
        MCPB["MCP"]
    end

    SPEC --> PLAN
    ADAPT --> PLAN
    PLAN --> ROUTER
    ROUTER --> HAND
    HAND --> ORCH
    ORCH --> RT
    RT --> DIRECT
    RT --> V8
    RT --> REMOTE
    RT --> MCPB
```

`ToolOrchestrator` 对任何 `ToolRuntime` 都走同一条：**审批 → 选沙箱 → 尝试 → 被拒则升级沙箱重试**。

扩展组装（只发生在 app-server，不在 TUI）：

```mermaid
flowchart TB
    AS["app-server/src/extensions.rs"]
    B["ExtensionRegistryBuilder"]
    AS --> B
    B --> Q["queue"]
    B --> G["goal"]
    B --> M["memories"]
    B --> S["skills"]
    B --> MCP["mcp"]
    B --> W["web-search"]
    B --> I["image-generation"]
    B --> GV["guardian-v2"]
    B --> GA["git-attribution"]
    B --> HN["history-notes"]
    B --> REG["ExtensionRegistry"]
    REG --> TL["Thread / Turn lifecycle"]
    REG --> PR["Prompt / Context / World state"]
    REG --> TO["Tool / Tool lifecycle"]
    REG --> SK["Skill invocation"]
```

---

## 6. 分层泄漏（图是意图，不是现状）

| 现象 | 含义 |
|---|---|
| `core` 依赖 `exec-server` | Session 直接持有 `EnvironmentManager`，执行器没有完全藏在接口后面 |
| `core` 依赖 `app-server-protocol` | 对外 item/event 映射进了运行时 |
| `tui` 不依赖 `core`，但仍依赖 `config` / `login` / `rollout` | 表面层还没瘦成「只讲 JSON-RPC」 |
| `cli` 直接依赖大量 L1/L2 | fat binary：login、doctor、plugin、cloud 不经过 app-server |
| `protocol` 依赖 `ext/items` | 为了让核心事件能携带扩展 item，类型向下沉了一层 |

往哪放新代码的经验规则：

1. 纯类型 → `protocol` 或 `app-server-protocol`（对外才用后者）
2. 无 Session 的工具形状 / schema → `tools`
3. 可插拔能力 → `ext/*` + 在 `extensions.rs` 注册
4. 平台执行 / 沙箱 → `sandboxing` 或 `exec-server`
5. 只有走不掉的编排 → 才进 `core`，并优先新模块而不是继续胀 `session.rs`

---

## 7. 按问题找 crate

| 想改的东西 | 先打开 |
|---|---|
| CLI 子命令 | `cli/src/main.rs` |
| TUI 渲染、快捷键 | `tui/` |
| IDE / SDK 协议 | `app-server-protocol/src/protocol/v2/`、`app-server/` |
| 一轮推理 | `core/src/session/turn.rs` |
| 某个工具 | `core/src/tools/handlers/`，形状在 `tools/` |
| 沙箱 | `sandboxing/`、`linux-sandbox/`、`windows-sandbox-rs/` |
| Skills / memories / goals | `ext/` 对应 crate |
| 配置层合并 | `config/` |
| 模型 HTTP | `http-client` → `codex-client` → `codex-api` → `core/src/client.rs` |
| 远程执行 | `exec-server/` |

---

## 8. 统计

| 口径 | 数量 |
|---|---|
| workspace `members` | 134 |
| `utils/*` | 24 |
| `ext/*` | 14（含 `extension-api` 与 `items`） |
| 功能扩展（`install()` 进 registry 的） | 12 |
| app-server 卫星（含 protocol/macros/test-client） | 6 |
| code-mode 家族（含 `v8-poc`） | 5 |
| 未进 `members` 的 path crate | 6 |
| 图中独立成框、未用 `*` 合并的主要产品 crate | `core`、`core-api`、`tui`、`exec`、`cli`、`app-server`、`mcp-server` 等 |

本文只描述 `codex-rs/`。仓库根上还有 `codex-cli`（npm 包装）、`sdk/typescript`、`sdk/python`、`third_party/v8`，它们不是 Cargo workspace 成员。
