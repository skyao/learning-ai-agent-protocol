---
title: "流压缩"
linkTitle: "流压缩"
weight: 60
date: 2026-12-02
description: >
  用于精简冗长流式序列的 compactEvents 工具。
---

> 用于精简冗长流式序列的 compactEvents 工具

## compactEvents

`compactEvents` 在保持语义不变的前提下，减少事件数组中冗长的流式序列。你可以用它来在持久化前压缩日志，或简化 Server-Sent Events（SSE）流的后处理。

```ts
import { compactEvents, EventType, type BaseEvent } from "@ag-ui/client"

const compacted: BaseEvent[] = compactEvents(events)
```

## API

```ts
function compactEvents(events: BaseEvent[]): BaseEvent[]
```

## 功能说明 {#what-it-does}

* 文本消息：对同一 `messageId` 的 `TEXT_MESSAGE_START` → `TEXT_MESSAGE_CONTENT*` →
  `TEXT_MESSAGE_END` 进行分组，把所有 `delta`
  分块连接成单个 `TEXT_MESSAGE_CONTENT` 事件。
* 推理消息：以相同方式对同一
  `messageId` 的 `REASONING_MESSAGE_START` →
  `REASONING_MESSAGE_CONTENT*` → `REASONING_MESSAGE_END` 进行分组，合并成
  单个 `REASONING_MESSAGE_CONTENT` 事件。
  `REASONING_START`、`REASONING_END` 和 `REASONING_ENCRYPTED_VALUE` 原样
  透传。
* 工具调用：对同一 `toolCallId` 的 `TOOL_CALL_START` → `TOOL_CALL_ARGS*` → `TOOL_CALL_END`
  进行分组，把所有 `delta` 分块连接成单个
  `TOOL_CALL_ARGS` 事件。
* 交错事件：在开始/结束对之间发生的任何事件都会被移到该序列
  之后，使流式块保持连续。每个块都留在其流开始的位置，因此重叠的流会保持它们
  打开时的顺序。增量不会跨 `MESSAGES_SNAPSHOT` 合并，该事件会留在
  它到达的位置。
* 透传：所有其他事件（状态、自定义等）都原样保留。

## 示例 {#example}

压缩前：

```ts
[
  { type: EventType.TEXT_MESSAGE_START, messageId: "m1", role: "assistant" },
  { type: EventType.TEXT_MESSAGE_CONTENT, messageId: "m1", delta: "Hello" },
  { type: EventType.TEXT_MESSAGE_CONTENT, messageId: "m1", delta: " " },
  { type: EventType.CUSTOM, name: "thinking" },
  { type: EventType.TEXT_MESSAGE_CONTENT, messageId: "m1", delta: "world" },
  { type: EventType.TEXT_MESSAGE_END, messageId: "m1" },
]
```

压缩后：

```ts
[
  { type: EventType.TEXT_MESSAGE_START, messageId: "m1", role: "assistant" },
  { type: EventType.TEXT_MESSAGE_CONTENT, messageId: "m1", delta: "Hello world" },
  { type: EventType.TEXT_MESSAGE_END, messageId: "m1" },
  { type: EventType.CUSTOM, name: "thinking" },
]
```

推理消息和工具调用的压缩对 `REASONING_MESSAGE_CONTENT` 和 `TOOL_CALL_ARGS` 分块的工作方式类似。

## 适用场景 {#when-to-use}

* 持久化事件历史（以相同含义存储更少的帧）
* 为分析或导出准备快照
* 减少测试或调试输出中的噪声

## 元数据 {#metadata}

折叠一串增量事件时，也会折叠它们的
[元数据](../../../../concepts/metadata/)，逐个键合并，后写入者胜出，因此
压缩后的流产生的元数据与原始流相同。在第一个增量之后到达的元数据——无论是来自后续增量还是来自
重放的开始事件——都会按到达顺序附加到折叠后的事件上，因为压缩会把
开始事件放在它之前发出。

压缩会移动事件，使每个流的事件保持在流开始的位置，因此重放会按原始顺序创建消息。
两个并行工具调用的结束事件到达顺序与其开始顺序相反时，
它们在助手消息的 `toolCalls` 数组中仍保持原有顺序，各自携带自己的
元数据。中断某个流的事件会在该流之后发出，但 `MESSAGES_SNAPSHOT` 除外：
它会重述消息，因此每个打开的流在它之前交付的内容会在它之前发出，其余内容在它之后发出，并且没有增量
会跨它合并。

## 注意事项与限制 {#notes-limitations}

* 该工具专注于消息流和工具调用流。它不会修改
  状态事件（`STATE_SNAPSHOT`/`STATE_DELTA`），也不会生成消息快照。
* 关于后台任务和更广泛的模式（分支、规范化），请参阅
  [序列化](../../../../concepts/serialization/)。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/js/client/compaction)
