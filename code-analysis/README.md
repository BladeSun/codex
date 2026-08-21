# 代码分析

本目录存放对本仓库内部结构的分析笔记，不是给最终用户看的产品文档。

官方产品文档在 [developers.openai.com/codex](https://developers.openai.com/codex)；贡献说明仍在仓库根目录的 `docs/`。

| 文档 | 内容 |
|---|---|
| [codex-rs-crate-architecture.md](./codex-rs-crate-architecture.md) | `codex-rs` 全部 crate 的分层、职责、合并项说明，以及 Mermaid 架构图 |
| [codex-core-architecture.md](./codex-core-architecture.md) | `codex-core` 内部：Session / turn / 工具管线 / 上下文 / 模块清单 |

统计口径（以写文档时的 `codex-rs/Cargo.toml` 为准）：

- workspace `members`：**134**
- 以 path 依赖存在、未列入 `members` 的发布/平台 crate：**3**（`chatgpt`、`message-history`、`windows-sandbox-rs`）
- 测试辅助 crate（未列入 `members`）：**3**（`app_test_support`、`core_test_support`、`mcp_test_support`）

图中把功能相近的 crate 收成 `utils/*`、`ext/*` 这类节点；每个合并节点在正文里都有逐条展开。
