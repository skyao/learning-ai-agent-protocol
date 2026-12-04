---
title: "序列化"
linkTitle: "序列化"
weight: 90
date: 2026-12-02
description: >
  在 AG-UI 中序列化事件流，以支持历史恢复、分支和时间压缩。
---

AG-UI 中的序列化提供了一种标准方式，用于持久化和恢复驱动 Agent–UI 会话的事件流。借助序列化的事件流，你可以：

* 在重新加载或重新连接后恢复聊天历史和 UI 状态
* 附加到正在运行的 Agent 并继续接收事件
* 从任何先前的运行创建分支（时间旅行）
* 压缩存储的历史记录，在不丢失语义的情况下减小体积

本页解释其模型、更新后的事件字段，以及带示例的实用模式。

## 核心概念 {#core-concepts}

* 流序列化 – 将完整的事件历史与可移植表示（例如 JSON）相互转换，以便存储到数据库、文件或日志中。
* 事件压缩 – 将冗长的事件流缩减为快照，同时保留语义（例如合并内容分块，将增量折叠为快照）。
* 运行谱系 – 使用 `parentRunId` 跟踪对话分支，形成类似 git 的仅追加日志，从而支持时间旅行和替代路径。

## 更新后的事件字段 {#updated-event-fields}

`RunStarted` 事件包含额外的可选字段：

```ts
type RunStartedEvent = BaseEvent & {
  type: EventType.RUN_STARTED
  threadId: string
  runId: string
  /** Parent for branching/time travel within the same thread */
  parentRunId?: string
  /** Exact agent input for this run (may omit messages already in history) */
  input?: AgentInput
}
```

这些字段支持谱系跟踪，并让实现可以精确记录传递给 Agent 的内容，而不依赖于先前记录的消息。

## 事件压缩 {#event-compaction}

压缩可减少事件流中的噪声，同时保持相同的可观察结果。一种典型实现会提供工具函数：

```ts
declare function compactEvents(events: BaseEvent[]): BaseEvent[]
```

常见的压缩规则包括：

* 消息流 – 将 `TEXT_MESSAGE_*` 序列合并为单个消息快照；将同一条消息的相邻 `TEXT_MESSAGE_CONTENT` 拼接起来。
* 推理流 – 以相同方式拼接同一条推理消息的 `REASONING_MESSAGE_CONTENT`。
* 工具调用 – 将工具调用的 start/content/end 折叠为紧凑记录。
* 状态 – 将连续的 `STATE_DELTA` 事件合并为单个最终的 `STATE_SNAPSHOT`，并丢弃被取代的更新。
* 运行输入规范化 – 从 `RunStarted.input.messages` 中移除事件流中先前已存在的任何消息。

## 分支与时间旅行 {#branching-and-time-travel}

在 `RunStarted` 事件上设置 `parentRunId` 可创建类似 git 的谱系。事件流成为不可变的仅追加日志，其中每次运行都可以从任何先前的运行分支。

```mermaid
gitGraph
    commit id: "run1"
    commit id: "run2"
    branch alternative
    checkout alternative
    commit id: "run3 (parent run2)"
    commit id: "run4"
    checkout main
    commit id: "run5 (parent run2)"
    commit id: "run6"
```

优势：

* 同一序列化日志中的多个分支
* 不可变历史（仅追加）
* 可确定地时间旅行到任意点

## 示例 {#examples}

### 基本序列化 {#basic-serialization}

```ts
// Serialize event stream
const events: BaseEvent[] = [...];
const serialized = JSON.stringify(events);

await storage.save(threadId, serialized);

// Restore and compact later
const restored = JSON.parse(await storage.load(threadId));
const compacted = compactEvents(restored);
```

### 事件压缩 {#event-compaction-1}

压缩前：

```ts
[
  { type: "TEXT_MESSAGE_START", messageId: "msg1", role: "user" },
  { type: "TEXT_MESSAGE_CONTENT", messageId: "msg1", delta: "Hello " },
  { type: "TEXT_MESSAGE_CONTENT", messageId: "msg1", delta: "world" },
  { type: "TEXT_MESSAGE_END", messageId: "msg1" },
  { type: "STATE_DELTA", patch: { op: "add", path: "/foo", value: 1 } },
  { type: "STATE_DELTA", patch: { op: "replace", path: "/foo", value: 2 } },
]
```

压缩后：

```ts
[
  {
    type: "MESSAGES_SNAPSHOT",
    messages: [{ id: "msg1", role: "user", content: "Hello world" }],
  },
  {
    type: "STATE_SNAPSHOT",
    state: { foo: 2 },
  },
]
```

### 使用 `parentRunId` 进行分支 {#branching-with-parentrunid}

```ts
// Original run
{
  type: "RUN_STARTED",
  threadId: "thread1",
  runId: "run1",
  input: { messages: ["Tell me about Paris"] },
}

// Branch from run1
{
  type: "RUN_STARTED",
  threadId: "thread1",
  runId: "run2",
  parentRunId: "run1",
  input: { messages: ["Actually, tell me about London instead"] },
}
```

### 规范化输入 {#normalized-input}

```ts
// First run includes full message
{
  type: "RUN_STARTED",
  runId: "run1",
  input: { messages: [{ id: "msg1", role: "user", content: "Hello" }] },
}

// Second run omits already‑present message
{
  type: "RUN_STARTED",
  runId: "run2",
  input: { messages: [{ id: "msg2", role: "user", content: "How are you?" }] },
  // msg1 omitted; it already exists in history
}
```

## 元数据 {#metadata}

事件和消息携带一个可选的 [`metadata`](../metadata/) 对象，它是你所序列化内容的一部分——请将其与其他所有内容一起持久化，否则重放的事件流将缺少 token 用量、trace id 以及生产者附加的任何其他信息。

持久化时需要注意两点：

* **压缩会折叠它。** 折叠增量时会合并其元数据，后写入者胜出。关于顺序方面的注意事项，参见 [事件压缩](#event-compaction) 和 [压缩参考](../../sdk/js/client/compaction/)。
* **二进制的表达范围比 JSON 窄。** 在 protobuf 中，元数据是 `google.protobuf.Struct`，因此 null、数组和嵌套对象都能保留——但数字是 IEEE-754 双精度浮点数，所以超过 2^53 的整数会丢失精度，而且若干事件类型根本没有 protobuf 表示。JSON 可以精确地往返序列化一切。归档存储请优先使用 JSON。

## 实现说明 {#implementation-notes}

* 为压缩和（反）序列化提供 SDK 辅助函数。
* 以仅追加方式存储事件流；尽可能优先使用增量写入。
* 持久化长历史记录时考虑压缩。
* 按 `threadId`、`runId` 和时间戳添加索引，以便快速检索。

## 另请参阅 {#see-also}

* 概念：[事件](../events/)、[元数据](../metadata/)、[状态管理](../state/)
* SDK：TypeScript 编码器和核心事件类型

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/serialization)
