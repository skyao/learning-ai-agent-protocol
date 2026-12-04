---
title: "ACP 生态"
linkTitle: "生态"
weight: 80
date: 2026-12-04
description: >
  支持 ACP 的编辑器与 Agent、ACP Registry、Claude Code 适配器和 v2
---

> 资料来源：[Agents](https://agentclientprotocol.com/get-started/agents)、[Clients](https://agentclientprotocol.com/get-started/clients)、[Registry](https://agentclientprotocol.com/get-started/registry)、[The ACP Registry is Live](https://zed.dev/blog/acp-registry)、[Claude Code via ACP](https://zed.dev/blog/claude-code-via-acp)、[ACP Updates](https://agentclientprotocol.com/updates)，2026-12-04 用规范仓库 [agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) 的 `docs/` 源文件核对。官方的 Agent 和客户端列表由社区提交，未经官方验证。

## 客户端（编辑器）

| 类别 | 例子 |
|---|---|
| 编辑器 / IDE | Zed、JetBrains IDE、Neovim（CodeCompanion、avante.nvim、agentic.nvim 等）、Emacs（agent-shell）、VS Code（多个扩展）、Visual Studio、Qt Creator、Sublime Text、Obsidian、Unity |
| 其他 | CLI / TUI（如 Toad）、桌面与 Web 应用、移动端、聊天平台桥接、marimo 笔记本 |
| 框架与桥接 | fast-agent、LangChain Deep Agents、Mastra、Koog、LlamaIndex；ACP-to-AG-UI、stdio-to-HTTP、A2A 桥接 |

## Agent

官方列表约 60 个，常见的有：

| Agent | 接入方式 |
|---|---|
| Gemini CLI | 原生支持，首个参考实现 |
| Claude Agent（Claude Code） | 适配器 `claude-agent-acp`，基于 Claude Agent SDK 把交互翻译成 ACP |
| Codex CLI | 适配器 `codex-acp` |
| GitHub Copilot | 原生（公开预览） |
| goose、OpenCode、Qwen Code、Kiro CLI、Junie、Cline、Cursor、Amp、Kimi CLI、Mistral Vibe、Docker cagent … | 原生或适配器 |

**适配器模式**值得注意：Claude Code 本身不说 ACP，Zed 写了一个适配器包装 Claude Code 的 SDK，把它的交互翻译成 ACP 的 JSON-RPC。Claude Code 作为独立进程运行，界面由编辑器提供。2025-09 的 Zed 博客中这个适配器叫 `zed-industries/claude-code-acp`，现在 Registry 中列出的是 `agentclientprotocol/claude-agent-acp`。

## ACP Registry

以前每个编辑器要单独为每个 Agent 做扩展或让用户手动安装。Registry 让 Agent **注册一次，所有支持 ACP 的客户端都能安装**。

```mermaid
flowchart LR
    Dev["Agent 开发者"] -- "PR：agent.json + icon.svg" --> Repo["Registry 仓库"]
    Repo -- "合并后发布" --> CDN["registry.json<br/>cdn.agentclientprotocol.com"]
    CDN --> Zed["Zed"]
    CDN --> JB["JetBrains IDE"]
    CDN --> Other["其他客户端"]
    Zed -- "一键安装 / 启动" --> AgentProc["Agent 子进程"]
```

- 2026-01-28 上线（Zed 博客），Zed 和 JetBrains IDE 内置支持；JetBrains 推动了 Registry 规范；ACP 官网记录 Registry RFD 于 2026-03-09 完成
- 是**精选**列表：只收录支持认证的 Agent
- 数据地址：`https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json`，包含 Agent 元数据和自动安装所需的分发信息
- 提交方式：fork 仓库，新建以 Agent ID 命名的目录，放入符合 `agent.schema.json` 的 `agent.json` 和可选的 16×16 `icon.svg`，提 PR
- Zed 原有的 Agent Extensions 格式成为 Registry schema 的基础，将来会被弃用

## v2

- 2026-07-20 发布 v2 Draft，2026-11-20 进入 Preview
- v1 仍是稳定基线，许多新特性同时在 v1 和 v2 中稳定（如客户端提供的系统提示词、子 Agent 会话、计划操作）
- 具体变化见本站 [v2](../v2/) 一页

## 远程传输

2026-04 成立 Transports 工作组，由 JetBrains 的 Anna Zhdan 和 Block 的 Alex Hancock 牵头，制定基于 WebSocket 和 HTTP 的远程 Agent 传输（Streamable HTTP RFD）。届时 Agent 不必是编辑器的本地子进程，可以运行在云端。
