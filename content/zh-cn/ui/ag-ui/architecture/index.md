---
title: "AG-UI 架构"
linkTitle: "架构"
weight: 20
date: 2026-12-01
description: >
  run(input) 接口、RunAgentInput、HttpAgent 与传输方式
---

> 资料来源：[Architecture](https://docs.ag-ui.com/concepts/architecture)、[Core Types](https://docs.ag-ui.com/sdk/js/core/types)、[Spec draft](https://docs.ag-ui.com/spec/draft)，2026-12 查阅。

## 组件

```mermaid
flowchart LR
    subgraph FE["前端"]
        App["Application<br/>面向用户的应用"]
        Client["AG-UI Client<br/>如 HttpAgent"]
        App --- Client
    end
    Proxy["Secure Proxy<br/>（可选）"]
    subgraph BE["后端"]
        A1["Agent A<br/>如 LangGraph"]
        A2["Agent B<br/>如 CrewAI"]
    end
    Client -- "RunAgentInput（POST）" --> Proxy
    Proxy -- "有序的 BaseEvent 事件流" --> Client
    Proxy <--> A1
    Proxy <--> A2
    Client -. "也可直连" .-> A1
```

- **Application**：面向用户的应用，聊天界面或任何带 AI 的应用
- **AG-UI Client**：通用客户端（如 `HttpAgent`），或为现有协议定制的客户端
- **Agent**：处理请求、流式返回事件的后端
- **Secure Proxy**：可选的后端服务，在客户端与多个 Agent 之间做安全代理，并提供额外能力

规范把双方称为 **producer**（产生事件的一方，即 Agent）和 **consumer**（消费事件的一方，即客户端）。

## 设计原则

- **事件驱动**：Agent 在执行过程中发出标准化事件
- **双向交互**：Agent 接收用户输入（消息、工具结果、中断恢复）
- **中间件兼容**：事件不必与 AG-UI 格式逐字一致，只要能转换成兼容格式即可，原始事件可以放在 `rawEvent` 里
- **传输无关**：SSE、WebSocket、webhook 都可以

## 核心接口：run(input)

任何 Agent 要接入 AG-UI，只需实现一个函数：

```typescript
run(input: RunAgentInput) -> Observable<BaseEvent>
```

输入一个 `RunAgentInput`，输出一个事件流。最小示例（TypeScript SDK）：

```typescript
class MyAgent extends AbstractAgent {
  run(input: RunAgentInput): RunAgent {
    const { threadId, runId } = input
    return () => from([
      { type: EventType.RUN_STARTED, threadId, runId },
      { type: EventType.MESSAGES_SNAPSHOT,
        messages: [{ id: "msg_1", role: "assistant", content: "Hello, world!" }] },
      { type: EventType.RUN_FINISHED, threadId, runId },
    ])
  }
}
```

## RunAgentInput

客户端每次发起一次 run，POST 的请求体就是 `RunAgentInput`：

```typescript
type RunAgentInput = {
  threadId: string          // 会话线程 ID
  runId: string             // 本次运行 ID，同一线程内不可重用
  parentRunId?: string      // 派生出本次运行的上一次运行（分支 / 时间回溯）
  state?: any               // 共享状态；缺省表示"没有状态"，null 视同缺省
  messages: Message[]       // 消息历史
  tools: Tool[]             // 只放前端（客户端）提供的工具
  context: Context[]        // 额外上下文
  forwardedProps: any       // 透传给 Agent 的任意属性
  resume?: ResumeEntry[]    // 恢复被中断的运行，见"工具与中断"
}

type Tool    = { name: string; description: string; parameters: any /* JSON Schema */ }
type Context = { description: string; value: string }
```

几个要点：

- **AG-UI 是无状态请求**：每次 run 都带上完整的消息历史和状态，Agent 不需要在服务端维护会话（当然也可以维护）
- **`tools` 只包含前端工具**：后端自己的工具留在后端配置里，不通过这里传
- **线程与运行**：一个 `threadId` 下有多个 `runId`；`parentRunId` 让运行之间形成类似 git 的追加式谱系

## HttpAgent：标准 HTTP 客户端

`HttpAgent` 连接任何"接受 POST `RunAgentInput`、返回事件流"的端点：

```typescript
const agent = new HttpAgent({
  url: "https://your-agent-endpoint.com/agent",
  agentId: "unique-agent-id",
  threadId: "conversation-thread",
})

agent.runAgent({ tools: [...], context: [...] }).subscribe({
  next: (event) => {
    switch (event.type) {
      case EventType.TEXT_MESSAGE_CONTENT: /* 追加文本 */ break
    }
  },
  error: (err) => console.error("Agent error:", err),
  complete: () => console.log("Agent run complete"),
})
```

## 传输

协议本身不强制传输方式。官方客户端支持两种：

| 传输 | 特点 |
|---|---|
| HTTP + SSE | 文本格式，易读易调试 |
| HTTP + Protobuf 二进制 | 性能好、体积小，适合生产 |

Amazon Bedrock AgentCore 等平台还支持 WebSocket。

## 版本与规范状态

- **1.0**：当前稳定版，以 JSON Schema 为结构的权威定义，文字规范描述行为；一方 SDK（TS / Python / .NET）由 Schema 生成
- **1.1**：草案，[spec/draft](https://docs.ag-ui.com/spec/draft) 页面，可能变化，尚无 SDK 实现
- 规范使用 RFC 2119 关键词（MUST / SHOULD / MAY）
- 安全要求：有副作用的工具调用前需要用户同意；模型输出视为不可信；producer 不应（SHOULD NOT）把密钥放进状态或消息
