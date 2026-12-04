---
title: "ACP (Agent Client Protocol)"
linkTitle: "ACP"
weight: 40
menu:
  main:
    weight: 40
    pre: <i class='fas fa-paper-plane'></i>
date: 2026-12-04
cascade:
- type: "docs"
description: >
  Agent Client Protocol：连接编辑器与编码 Agent 的开放协议，相当于 Agent 领域的 LSP
---

## 一句话

ACP 标准化了**编辑器（客户端）与编码 Agent** 之间的通信：编辑器把 Agent 作为子进程启动，双方通过 stdio 上的 JSON-RPC 2.0 交互。就像 LSP 让"语言智能"脱离了单一 IDE，ACP 让任何编码 Agent 可以接入任何支持 ACP 的编辑器。

> 注意缩写冲突："ACP" 至少指三个不同的协议。本节的 ACP 是 Zed 发起的 **Agent Client Protocol**。IBM 的 Agent Communication Protocol 已并入 A2A，见 [A2A 前史](../a2a/history/)；OpenAI 与 Stripe 的 Agentic Commerce Protocol 见 [支付](../payment/)。

## 在协议栈中的位置

```mermaid
flowchart LR
    User(["开发者"]) --> Editor
    subgraph Editor["编辑器 / IDE（ACP Client）<br/>Zed、JetBrains、Neovim、Emacs …"]
    end
    Editor <-- "ACP<br/>JSON-RPC over stdio" --> Agent["编码 Agent（ACP Agent）<br/>Claude Agent、Codex、Gemini CLI、Copilot …"]
    Agent -- "调用模型" --> LLM["LLM"]
    Agent <-- "MCP" --> Tools["MCP Server<br/>（由编辑器在会话创建时传入）"]
```

| 协议 | 连接的两端 |
|---|---|
| **ACP** | 编辑器 ↔ 编码 Agent，逐轮驱动 |
| MCP | Agent ↔ 工具与数据 |
| A2A | Agent ↔ Agent，委派整个任务 |
| AG-UI | 应用前端 ↔ Agent 后端 |

ACP 和 MCP 不是二选一：大多数 ACP Agent 同时也是 MCP 客户端，编辑器在创建会话时把自己配置的 MCP Server 交给 Agent。

## 基本信息

| 项 | 内容 |
|---|---|
| 发起方 | Zed Industries，2025-08-27 发布；Google Gemini CLI 为首个参考实现 |
| 维护 | Zed 与 JetBrains 合作推进。Lead Maintainers：Ben Brandt（Zed）、Sergey Ignatov（JetBrains，2026-02 加入）；Core Maintainers 4 人（`MAINTAINERS.md`，2026-06-01） |
| 版本 | v1 稳定（`protocolVersion: 1`）；v2 于 2026-07-20 发布 Draft，2026-11-20 进入 Preview，见 [v2](v2/) |
| 传输 | stdio（本地子进程）；远程的 HTTP / WebSocket 传输由 Transports 工作组制定中 |
| SDK | 官方：Rust、TypeScript（2026-06 发布 1.0.0）、Python、Kotlin、Java |
| 兼容性测试 | `acp-tck`：把 Agent 作为子进程跑一遍协议并报告结果；实验性，通过不代表官方认证 |
| 许可 | Apache 2.0 |
| 官网 | [agentclientprotocol.com](https://agentclientprotocol.com/) |

## 阅读顺序

1. [介绍](introduction/)：为什么需要 ACP，设计原则，发展历程
2. [架构](architecture/)：客户端与 Agent、传输、与 MCP / A2A / LSP 的关系
3. [初始化与认证](initialization/)：`initialize`、能力协商、认证方式
4. [会话](sessions/)：创建、加载、恢复、关闭会话，MCP Server 配置，模式与系统提示词
5. [提示轮次](prompt-turn/)：`session/prompt`、`session/update` 的全部类型、停止原因、取消、内容块
6. [工具调用](tool-calls/)：工具调用的上报、权限请求、文件系统、终端
7. [计划、命令与扩展](plan-and-commands/)：Agent 计划、斜杠命令、扩展机制
8. [v2](v2/)：提示不再占有整轮、upsert 更新、去掉客户端文件系统和终端、后台工作，以及怎么和 v1 并存
9. [生态](ecosystem/)：支持的编辑器与 Agent、ACP Registry、远程传输
10. [参考资料](reference/)
