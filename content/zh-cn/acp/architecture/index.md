---
title: "ACP 架构"
linkTitle: "架构"
weight: 20
date: 2026-12-04
description: >
  客户端与 Agent 的角色、整体流程、传输方式和约定，以及与 MCP、A2A、LSP 的关系
---

> 资料来源：[Architecture](https://agentclientprotocol.com/get-started/architecture)、[Overview](https://agentclientprotocol.com/protocol/v1/overview)、[Transports](https://agentclientprotocol.com/protocol/v1/transports)、[ACP and related protocols](https://agentclientprotocol.com/get-started/related-protocols)，2026-12-04 用规范仓库 [agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) 的 `docs/` 源文件核对。

## 角色

- **Client（客户端）**：编辑器 / IDE。按需启动 Agent 子进程，渲染界面，管理文件、终端和权限
- **Agent**：编码 Agent。接收提示词，调用模型和工具，通过通知把进度推给编辑器

通信是**双向**的：客户端调用 Agent（发提示、建会话），Agent 也会反过来调用客户端（读写文件、开终端、请求权限）。一个连接可以同时承载多个会话。

## 方法一览

| 方向 | 必须支持 | 可选 |
|---|---|---|
| 客户端 → Agent | `initialize`、`authenticate`、`session/new`、`session/prompt`；通知 `session/cancel` | `session/load`、`session/resume`、`session/close`、`session/list`、`session/delete`、`session/set_mode`、`logout` 等 |
| Agent → 客户端 | `session/request_permission`；通知 `session/update` | `fs/read_text_file`、`fs/write_text_file`、`terminal/*`、`elicitation/create` |

## 整体流程

```mermaid
sequenceDiagram
    participant C as 编辑器（Client）
    participant A as Agent（子进程）
    Note over C,A: 1. 初始化
    C->>A: initialize（protocolVersion, clientCapabilities）
    A-->>C: protocolVersion, agentCapabilities, authMethods
    opt 需要登录
        C->>A: authenticate（methodId）
        A-->>C: {}
    end
    Note over C,A: 2. 建立会话
    C->>A: session/new（cwd, mcpServers）
    A-->>C: sessionId
    Note over C,A: 3. 提示轮次（可多轮）
    C->>A: session/prompt（sessionId, prompt）
    loop Agent 工作中
        A--)C: session/update（思考、消息、计划、工具调用）
        opt 需要编辑器能力
            A->>C: fs/read_text_file、terminal/create …
            C-->>A: 结果
        end
        opt 敏感操作
            A->>C: session/request_permission
            C-->>A: 用户选择
        end
    end
    A-->>C: stopReason（end_turn …）
```

## 传输

v1 唯一定义的传输是 **stdio**：

- 客户端把 Agent 作为子进程启动
- 消息是 UTF-8 编码的 JSON-RPC，按换行符 `\n` 分隔，消息内部不能有换行
- Agent 可以往 stderr 写日志，但 stdout 上只能出现合法的 ACP 消息；客户端往 stdin 写的也只能是 ACP 消息

远程的 Streamable HTTP / WebSocket 传输正在由 Transports 工作组以 RFD 的形式制定。

## 约定

- 对象的键用 camelCase，判别字段的字符串值用 snake_case（如 `agent_message_chunk`）
- **所有文件路径必须是绝对路径**，行号从 1 开始
- 错误用标准 JSON-RPC `error` 对象；通知没有响应
- 规范使用 RFC 2119 关键词

## 与相关协议的关系

### MCP

MCP 把 Agent 连到工具、资源和提示词；ACP 把编辑器连到 Agent。二者的交汇点：

- 编辑器在 `session/new` 中把配置好的 MCP Server 列表交给 Agent，由 **Agent 直接连接**这些 Server
- 编辑器可以把自己的能力包装成一个 MCP Server 提供给 Agent；如果 Agent 只支持 stdio 的 MCP，编辑器可以提供一个小代理把 MCP 隧道回自己
- ACP 的内容块是 MCP 内容块的超集，Agent 可以把 MCP 工具输出原样转发
- 还有一个 RFD 提议直接在 ACP 连接上承载 MCP 请求（MCP-over-ACP）

### A2A

A2A 用于相互独立的 Agent 之间**委派任务**（通过 Agent Card 发现）；ACP 用于编辑器**逐轮驱动**一个 Agent。需要人在编辑器里一轮一轮地协作，用 ACP；需要把整个任务交给另一个 Agent，用 A2A。

### LSP

ACP 在结构上模仿 LSP：都是 JSON-RPC 2.0、服务端作为子进程通过 stdio 运行、初始化时协商能力。不同的是 ACP 定义了自己的方法：提示轮次、工具调用、权限请求等。
