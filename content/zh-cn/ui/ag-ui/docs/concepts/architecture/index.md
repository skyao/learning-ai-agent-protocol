---
title: "核心架构"
linkTitle: "核心架构"
weight: 10
date: 2026-12-02
description: >
  了解 AG-UI 如何把前端应用与 AI Agent 连接起来。
---

Agent User Interaction Protocol（AG-UI）构建在灵活、事件驱动的架构之上，使前端应用与 AI Agent 之间能够进行无缝、高效的通信。本文介绍核心的架构组件与概念。

## 设计原则 {#design-principles}

AG-UI 的设计目标是轻量且尽可能少做规定，从而易于集成到各种 Agent 实现中。协议的灵活性来自其简单的需求：

1. **事件驱动通信**：Agent 在执行期间需要发出 16 种标准化事件类型中的任意一种，形成客户端可以处理的更新流。

2. **双向交互**：Agent 接受用户输入，从而支持人类与 AI 无缝协作的工作流。

协议包含一个内置的中间件层，通过两种关键方式最大化兼容性：

* **灵活的事件结构**：事件不必与 AG-UI 的格式完全一致——只需与 AG-UI 兼容即可。这使现有 Agent 框架能够以极小的工作量适配其原生事件格式。

* **传输无关**：AG-UI 不规定事件的投递方式，支持包括 Server-Sent Events（SSE）、webhook、WebSocket 等在内的多种传输机制。这种灵活性让开发者可以选择最适合自身架构的传输方式。

这种务实的方式使 AG-UI 易于采用，无需对现有 Agent 实现或前端应用做重大改动。

## 架构概览 {#architectural-overview}

AG-UI 采用客户端-服务端架构，标准化 Agent 与应用之间的通信：

```mermaid
flowchart LR
    subgraph "前端"
        App["应用"]
        Client["AG-UI 客户端"]
    end

    subgraph "后端"
        A1["AI Agent A"]
        P["安全代理"]
        A2["AI Agent B"]
        A3["AI Agent C"]
    end

    App <--> Client
    Client <-->|"AG-UI 协议"| A1
    Client <-->|"AG-UI 协议"| P
    P <-->|"AG-UI 协议"| A2
    P <-->|"AG-UI 协议"| A3

    class P mintStyle;
    classDef mintStyle fill:#E0F7E9,stroke:#66BB6A,stroke-width:2px,color:#000000;

    style App rx:5, ry:5;
    style Client rx:5, ry:5;
    style A1 rx:5, ry:5;
    style P rx:5, ry:5;
    style A2 rx:5, ry:5;
    style A3 rx:5, ry:5;
```

* **应用（Application）**：面向用户的应用（例如聊天或任何支持 AI 的应用）。
* **AG-UI 客户端（AG-UI Client）**：通用通信客户端，如 `HttpAgent`，或用于连接现有协议的专用客户端。
* **Agent**：处理请求并生成流式响应的后端 AI Agent。
* **安全代理（Secure Proxy）**：提供额外能力并充当安全代理的后端服务。

## 核心组件 {#core-components}

### 协议层 {#protocol-layer}

AG-UI 的协议层为 Agent 通信提供了灵活的基础。

* **通用兼容性**：通过实现 `run(input: RunAgentInput) -> Observable<BaseEvent>` 即可连接到任何协议。

协议的主要抽象使应用能够运行 Agent 并接收事件流：

```typescript
// Core agent execution interface
type RunAgent = () => Observable<BaseEvent>

class MyAgent extends AbstractAgent {
  run(input: RunAgentInput): RunAgent {
    const { threadId, runId } = input
    return () =>
      from([
        { type: EventType.RUN_STARTED, threadId, runId },
        {
          type: EventType.MESSAGES_SNAPSHOT,
          messages: [
            { id: "msg_1", role: "assistant", content: "Hello, world!" }
          ],
        },
        { type: EventType.RUN_FINISHED, threadId, runId },
      ])
  }
}
```

### 标准 HTTP 客户端 {#standard-http-client}

AG-UI 提供了标准 HTTP 客户端 `HttpAgent`，可用于连接任何端点：该端点接受请求体类型为 `RunAgentInput` 的 POST 请求，并发送 `BaseEvent` 对象流。

`HttpAgent` 支持以下传输方式：

* **HTTP SSE（Server-Sent Events）**

  * 基于文本的流式传输，兼容性广
  * 易于阅读和调试

* **HTTP 二进制协议**
  * 高性能且节省空间的定制传输
  * 面向生产环境的稳健二进制序列化

### 消息类型 {#message-types}

AG-UI 为 Agent 通信的不同方面定义了几类事件：

* **生命周期事件**

  * `RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`
  * `STEP_STARTED`、`STEP_FINISHED`

* **文本消息事件**

  * `TEXT_MESSAGE_START`、`TEXT_MESSAGE_CONTENT`、`TEXT_MESSAGE_END`

* **工具调用事件**

  * `TOOL_CALL_START`、`TOOL_CALL_ARGS`、`TOOL_CALL_END`

* **状态管理事件**

  * `STATE_SNAPSHOT`、`STATE_DELTA`、`MESSAGES_SNAPSHOT`

* **特殊事件**
  * `RAW`、`CUSTOM`

## 运行 Agent {#running-agents}

要运行一个 Agent，你需要创建客户端实例并执行它：

```typescript
// Create an HTTP agent client
const agent = new HttpAgent({
  url: "https://your-agent-endpoint.com/agent",
  agentId: "unique-agent-id",
  threadId: "conversation-thread"
});

// Start the agent and handle events
agent.runAgent({
  tools: [...],
  context: [...]
}).subscribe({
  next: (event) => {
    // Handle different event types
    switch(event.type) {
      case EventType.TEXT_MESSAGE_CONTENT:
        // Update UI with new content
        break;
      // Handle other event types
    }
  },
  error: (error) => console.error("Agent error:", error),
  complete: () => console.log("Agent run complete")
});
```

## 状态管理 {#state-management}

AG-UI 通过专门的事件提供高效的状态管理：

* `STATE_SNAPSHOT`：某一时间点的完整状态表示
* `STATE_DELTA`：使用 JSON Patch 格式（RFC 6902）的增量状态变化
* `MESSAGES_SNAPSHOT`：完整对话历史

这些事件以最少的数据传输实现高效的客户端状态管理。

## 工具与移交 {#tools-and-handoff}

AG-UI 通过标准化事件支持 Agent 之间的移交和工具使用：

* 工具定义通过 `runAgent` 参数传入
* 工具调用以 `TOOL_CALL_START` → `TOOL_CALL_ARGS` → `TOOL_CALL_END` 事件序列的形式流式传输
* Agent 可以移交给其他 Agent，并保持上下文连续性

## 事件 {#events}

AG-UI 中的所有通信都基于带类型的事件。每个事件都继承自 `BaseEvent`：

```typescript
interface BaseEvent {
  type: EventType
  timestamp?: number
  rawEvent?: any
}
```

事件经过严格的类型定义和校验，确保组件之间可靠的通信。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/architecture)
