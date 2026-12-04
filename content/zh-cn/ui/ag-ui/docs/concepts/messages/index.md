---
title: "消息"
linkTitle: "消息"
weight: 40
date: 2026-12-02
description: >
  理解 AG-UI 中的消息结构与通信方式。
---

消息构成了 AG-UI 协议中通信的骨干。它们表示用户与 AI Agent 之间的对话历史，并提供一种标准化的信息交换方式，而与所使用的底层 AI 服务无关。

## 消息结构 {#message-structure}

AG-UI 消息遵循厂商中立的格式，在保持结构一致的同时确保跨不同 AI 提供商的兼容性。这使应用可以在不同 AI 服务（如 OpenAI、Anthropic 或自定义模型）之间切换，而无需改动客户端实现。

基本消息结构包括：

```typescript
interface BaseMessage {
  id: string // Unique identifier for the message
  role: string // The role of the sender (user, assistant, system, tool, reasoning)
  content?: string // Optional text content of the message
  name?: string // Optional name of the sender
  encryptedContent?: string // Optional encrypted content for privacy-preserving state continuity
  metadata?: Record<string, any> // Optional extra information attached to the message
}
```

`role` 判别字段可以是 `"user"`、`"assistant"`、`"system"`、`"tool"`、`"developer"`、`"activity"` 或 `"reasoning"`。具体的消息类型在此基础上扩展各自需要的字段。

每种消息类型都携带 `metadata`，这是一个可选的、按 key 开放的对象，会随着消息由其事件逐步构建而累积。工具调用也各自携带一个。规则见 [元数据](../metadata/)。

> `encryptedContent` 字段支持隐私保护的工作流：敏感内容（例如推理链）可以跨轮次传递，而不暴露原始内容。这对零数据保留（ZDR）合规和 `store:false` 场景尤其有用。

## 消息类型 {#message-types}

AG-UI 支持多种消息类型，以适应对话中的不同参与者：

### 用户消息 {#user-messages}

来自终端用户发往 Agent 的消息：

```typescript
interface UserMessage {
  id: string
  role: "user"
  content: string | ContentPart[] // Text or multimodal input from the user
  name?: string // Optional user identifier
}

type ContentPart =
  | TextPart
  | ImagePart
  | AudioPart
  | VideoPart
  | DocumentPart

interface DataSource {
  type: "data"
  value: string
  mimeType: string
}

interface UrlSource {
  type: "url"
  value: string
  mimeType?: string
}

interface FileSource {
  type: "file"
  value: string // a handle the provider issued; opaque, never fetched
  provider?: string // who issued it, e.g. "openai"
  mimeType?: string
}

type PartSource = DataSource | UrlSource | FileSource

interface TextPart {
  type: "text"
  text: string
}

interface ImagePart {
  type: "image"
  source: PartSource
  metadata?: Record<string, unknown>
}

interface AudioPart {
  type: "audio"
  source: PartSource
  metadata?: Record<string, unknown>
}

interface VideoPart {
  type: "video"
  source: PartSource
  metadata?: Record<string, unknown>
}

interface DocumentPart {
  type: "document"
  source: PartSource
  metadata?: Record<string, unknown>
}
```

> 在 Python 中，原先的 `BinaryInputContent` 模型已废弃，仅作为兼容路径临时保留。

这种结构既保留了传统纯文本输入的可用性，又支持在同一条消息中携带更丰富的内容，如图片、音频片段或上传的文件。

### 助手消息 {#assistant-messages}

来自 AI 助手发往用户的消息：

```typescript
interface AssistantMessage {
  id: string
  role: "assistant"
  content?: string // Text response from the assistant (optional if using tool calls)
  name?: string // Optional assistant identifier
  toolCalls?: ToolCall[] // Optional tool calls made by the assistant
  encryptedContent?: string // Optional encrypted content for state continuity
}
```

### 系统消息 {#system-messages}

提供给 Agent 的指令或上下文：

```typescript
interface SystemMessage {
  id: string
  role: "system"
  content: string // Instructions or context for the agent
  name?: string // Optional identifier
}
```

### 工具消息 {#tool-messages}

工具执行的结果：

```typescript
interface ToolMessage {
  id: string
  role: "tool"
  content: string // Result from the tool execution
  toolCallId: string // ID of the tool call this message responds to
  error?: string // Optional error message if the tool execution failed
  encryptedValue?: string // Optional encrypted reasoning for state continuity
}
```

要点：

* `toolCallId` 将结果关联回原始工具调用
* 使用 `error` 表示工具执行失败
* 使用 `encryptedValue` 附加与 Agent 如何解读或处理工具结果相关的加密思维链

### 活动消息 {#activity-messages}

仅存在于前端的结构化 UI 消息。用于进度、状态或任何不应发送给模型的自定义视觉元素：

```typescript
interface ActivityMessage {
  id: string
  role: "activity"
  activityType: string // e.g. "PLAN", "SEARCH", "SCRAPE"
  content: Record<string, any> // Structured payload rendered by the frontend
}
```

要点

* 通过 `ACTIVITY_SNAPSHOT` 和 `ACTIVITY_DELTA` 发出，以支持实时的、可更新的 UI（清单、步骤、搜索进行中等）。
* **仅前端**：绝不转发给 Agent，因此无需过滤，也不会让 LLM 混淆。
* **可自定义**：定义你自己的 `activityType` 和 `content`，并渲染匹配的 UI 组件。
* **可流式传输**：可以随时间更新，用于长时间运行的操作。
* 通过把自定义事件转换为持久的消息对象，帮助持久化和恢复这些事件。

### 开发者消息 {#developer-messages}

用于开发或调试的内部消息：

```typescript
interface DeveloperMessage {
  id: string
  role: "developer"
  content: string
  name?: string
}
```

### 推理消息 {#reasoning-messages}

表示 Agent 内部推理或思维链过程的消息：

```typescript
interface ReasoningMessage {
  id: string
  role: "reasoning"
  content: string // Reasoning content (visible to client)
  encryptedValue?: string // Optional encrypted reasoning for state continuity
}
```

> [!TIP]
>
> 与 Activity 消息不同，推理消息意在表示 Agent 的内部思考过程，可能为隐私而加密，并且需要在后续轮次中回传给 Agent 继续处理。

要点：

* 通过 `REASONING_MESSAGE_START`、`REASONING_MESSAGE_CONTENT` 和 `REASONING_MESSAGE_END` 事件发出。
* **可见性控制**：内容可以对用户可见（作为摘要），也可以完全加密。
* **加密值**：使用 `REASONING_ENCRYPTED_VALUE` 事件将加密思维链附加到消息或工具调用上，而不暴露内容。
* **状态连续性**：加密的推理条目可以跨对话轮次传递，而不暴露原始思维链。
* **隐私优先**：在保留推理能力的同时支持 `store:false` 和零数据保留（ZDR）策略。
* **与助手消息分离**：推理与最终响应保持独立，避免污染对话历史。

流式事件生命周期见[推理事件](../events/#reasoning-events)。

## 厂商中立 {#vendor-neutrality}

AG-UI 消息被设计为厂商中立，这意味着它们可以轻松地映射到各种 AI 提供商使用的专有格式，或从中映射回来：

```typescript
// Example: Converting AG-UI messages to OpenAI format
const openaiMessages = agUiMessages
  .filter((msg) => ["user", "system", "assistant"].includes(msg.role))
  .map((msg) => ({
    role: msg.role as "user" | "system" | "assistant",
    content: msg.content || "",
    // Map tool calls if present
    ...(msg.role === "assistant" && msg.toolCalls
      ? {
          tool_calls: msg.toolCalls.map((tc) => ({
            id: tc.id,
            type: tc.type,
            function: {
              name: tc.function.name,
              arguments: tc.function.arguments,
            },
          })),
        }
      : {}),
  }))
```

这种抽象使 AG-UI 无论底层 AI 服务如何，都能充当通用接口。

## 消息同步 {#message-synchronization}

消息可以通过两种主要机制在客户端与服务端之间同步：

### 完整快照 {#complete-snapshots}

`MESSAGES_SNAPSHOT` 事件提供对话中所有消息的完整视图：

```typescript
interface MessagesSnapshotEvent {
  type: EventType.MESSAGES_SNAPSHOT
  messages: Message[] // Complete array of all messages
}
```

通常用于：

* 初始化对话时
* 连接中断之后
* 发生重大状态变化时
* 确保客户端与服务端同步

### 流式消息 {#streaming-messages}

对于实时交互，新消息可以在生成时流式发送：

1. **开始一条消息**：表示正在创建新消息

   ```typescript
   interface TextMessageStartEvent {
     type: EventType.TEXT_MESSAGE_START
     messageId: string
     role: string
   }
   ```

2. **流式发送内容**：内容分块可用时立即发送

   ```typescript
   interface TextMessageContentEvent {
     type: EventType.TEXT_MESSAGE_CONTENT
     messageId: string
     delta: string // Text chunk to append
   }
   ```

3. **结束一条消息**：表示消息已完成
   ```typescript
   interface TextMessageEndEvent {
     type: EventType.TEXT_MESSAGE_END
     messageId: string
   }
   ```

这种流式方式通过即时反馈提供响应迅速的用户体验。

## 消息中的工具集成 {#tool-integration-in-messages}

AG-UI 消息优雅地集成了工具使用，使 Agent 能够执行操作并处理其结果：

### 工具调用 {#tool-calls}

工具调用嵌入在助手消息中：

```typescript
interface ToolCall {
  id: string // Unique ID for this tool call
  type: "function" // Type of tool call
  function: {
    name: string // Name of the function to call
    arguments: string // JSON-encoded string of arguments
  }
}
```

带工具调用的助手消息示例：

```typescript
{
  id: "msg_123",
  role: "assistant",
  content: "I'll help you with that calculation.",
  toolCalls: [
    {
      id: "call_456",
      type: "function",
      function: {
        name: "calculate",
        arguments: '{"expression": "24 * 7"}'
      }
    }
  ]
}
```

### 工具结果 {#tool-results}

工具执行的结果表示为工具消息：

```typescript
{
  id: "result_789",
  role: "tool",
  content: "168",
  toolCallId: "call_456" // References the original tool call
}
```

这形成了一条清晰的工具使用链：

1. 助手请求工具调用
2. 工具执行并返回结果
3. 助手可以引用该结果并作出响应

## 流式工具调用 {#streaming-tool-calls}

与文本消息类似，工具调用也可以流式传输，从而实时呈现 Agent 的操作：

1. **开始工具调用**：

   ```typescript
   interface ToolCallStartEvent {
     type: EventType.TOOL_CALL_START
     toolCallId: string
     toolCallName: string
     parentMessageId?: string // Optional link to parent message
   }
   ```

2. **流式发送参数**：

   ```typescript
   interface ToolCallArgsEvent {
     type: EventType.TOOL_CALL_ARGS
     toolCallId: string
     delta: string // JSON fragment to append to arguments
   }
   ```

3. **结束工具调用**：
   ```typescript
   interface ToolCallEndEvent {
     type: EventType.TOOL_CALL_END
     toolCallId: string
   }
   ```

这使前端能够在 Agent 构建推理的过程中逐步展示被调用的工具。

## 实际示例 {#practical-example}

下面是一个包含工具使用的完整对话示例：

```typescript
// Conversation history
;[
  // User query
  {
    id: "msg_1",
    role: "user",
    content: "What's the weather in New York?",
  },

  // Assistant response with tool call
  {
    id: "msg_2",
    role: "assistant",
    content: "Let me check the weather for you.",
    toolCalls: [
      {
        id: "call_1",
        type: "function",
        function: {
          name: "get_weather",
          arguments: '{"location": "New York", "unit": "celsius"}',
        },
      },
    ],
  },

  // Tool result
  {
    id: "result_1",
    role: "tool",
    content:
      '{"temperature": 22, "condition": "Partly Cloudy", "humidity": 65}',
    toolCallId: "call_1",
  },

  // Assistant's final response using tool results
  {
    id: "msg_3",
    role: "assistant",
    content:
      "The weather in New York is partly cloudy with a temperature of 22°C and 65% humidity.",
  },
]
```

## 结论 {#conclusion}

AG-UI 的消息结构在保持厂商中立的同时，支持复杂的对话式 AI 体验。通过标准化消息的表示、同步和流式传输方式，AG-UI 提供了一种一致的途径，无论底层 AI 服务如何，都能实现交互式的人与 Agent 通信。

该系统支持从简单文本交流到复杂工具工作流的各种场景，同时兼顾实时响应性与高效的数据传输。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/messages)
