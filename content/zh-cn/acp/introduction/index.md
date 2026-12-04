---
title: "ACP 介绍"
linkTitle: "介绍"
weight: 10
date: 2026-12-04
description: >
  ACP 解决什么问题、设计原则和发展历程
---

> 资料来源：[Bring Your Own Agent to Zed](https://zed.dev/blog/bring-your-own-agent-to-zed)（2025-08-27）、[ACP Introduction](https://agentclientprotocol.com/get-started/introduction)、[Architecture](https://agentclientprotocol.com/get-started/architecture)、[ACP Updates](https://agentclientprotocol.com/updates)，2026-12-04 用规范仓库 [agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) 的 `docs/` 源文件核对。

## 为什么需要

编码 Agent 越来越多：Claude Code、Codex、Gemini CLI、Copilot……它们在不同方向上竞争。问题是：

- **对开发者**：每个 Agent 往往绑定自己的界面（终端 TUI 或某个 IDE 插件），换 Agent 就得换工具
- **对 Agent 开发者**：想要一个好的编辑器界面，要么 fork VS Code，要么给每个编辑器各写一个插件
- **对编辑器**：每接入一个 Agent 都要单独集成

Zed 最初在内嵌终端里跑 Gemini CLI，但终端里只有 ANSI 转义码，编辑器无法理解 Agent 在做什么（改了哪个文件、要执行什么命令）。于是 Zed 定义了一组最小的 JSON-RPC 接口，让编辑器能结构化地收发请求、渲染响应，这就是 ACP。

```mermaid
flowchart LR
    subgraph Before["没有 ACP：M × N 个集成"]
        direction LR
        E1["Zed"] --- G1["Gemini CLI"]
        E1 --- C1["Claude Code"]
        E2["Neovim"] --- G1
        E2 --- C1
        E3["JetBrains"] --- G1
        E3 --- C1
    end
    subgraph After["有 ACP：M + N 个实现"]
        direction LR
        E4["Zed"] --> P(("ACP"))
        E5["Neovim"] --> P
        E6["JetBrains"] --> P
        P --> G2["Gemini CLI"]
        P --> C2["Claude Agent"]
        P --> X2["Codex …"]
    end
```

这和 LSP 的思路完全一样：LSP 把语言智能从大而全的 IDE 中拆出来，ACP 把 Agent 从编辑器中拆出来。

## 设计原则

1. **对 MCP 友好**：基于 JSON-RPC，尽可能复用 MCP 的 JSON 表示（如内容块），只在需要时新增类型，比如 diff、计划、权限请求
2. **UX 优先**：协议围绕编辑器里的交互体验设计：实时显示 Agent 的思考、工具调用、文件 diff、执行计划
3. **可信场景**：前提是用户信任所用的模型。编辑器把本地文件和 MCP Server 的访问权交给 Agent，但敏感操作仍可要求用户批准

另外，ACP 假定用户主要在编辑器里工作，只是把特定任务交给 Agent；面向用户的文本默认是 Markdown。

## 本地与远程

| | 本地 Agent | 远程 Agent |
|---|---|---|
| 运行位置 | 编辑器的子进程 | 云端或其他基础设施 |
| 传输 | JSON-RPC over stdio | HTTP / WebSocket |
| 状态 | 稳定 | 制定中（2026-04 成立 Transports 工作组） |

## 发展历程

```mermaid
timeline
    2025-08-27 : Zed 发布 ACP : Gemini CLI 为参考实现 : CodeCompanion 带到 Neovim
    2025-09-03 : Claude Code 经适配器接入 Zed（beta）
    2025-10 : Emacs agent-shell、avante.nvim、marimo 等客户端 : Goose 支持 ACP
    2026-01-28 : ACP Registry 上线 : Zed 与 JetBrains 内置支持
    2026-02 : JetBrains 的 Sergey Ignatov 任 Lead Maintainer
    2026-04 : Transports 工作组成立（远程传输）
    2026-06 : Rust 与 TypeScript SDK 1.0.0
    2026-07-20 : ACP v2 草案
    2026-11-20 : v2 进入 Preview : 子 Agent 会话、计划操作稳定
    2026-11-26 : speed 配置分类稳定
```

v1 在这期间持续稳定了一批特性：会话列表 / 恢复 / 关闭 / 删除、会话配置项、用量更新、请求取消、elicitation（表单与 URL 两种模式）、终端认证、会话压缩、客户端提供系统提示词等。
