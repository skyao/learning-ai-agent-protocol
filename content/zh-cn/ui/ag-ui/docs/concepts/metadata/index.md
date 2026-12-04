---
title: "元数据"
linkTitle: "元数据"
weight: 50
date: 2026-12-02
description: >
  为事件、消息和工具调用附加额外信息。
---

元数据（metadata）是协议中附加额外信息的正式途径——token 用量、trace id、finish reason，以及应用需要在对话之外携带的任何内容。

在它出现之前，生产者会把未声明的属性挂在事件上，并期望消费者把它们透传下去。这正是 1.0 中移除“未知属性到达订阅者”的原因：元数据用一个已声明且有类型、消费者必须携带的对象取代了这种做法。

## 位置 {#where-it-lives}

共有四处，全部可选：

| 携带 `metadata` 的对象 | 说明 |
| - | - |
| 每个事件 | 在基础事件上声明一次，因此所有事件类型都具备 |
| 每条消息 | 全部七种角色：developer、system、assistant、user、tool、activity、reasoning |
| 每次工具调用 | 工具调用不是消息——见[工具调用](#tool-calls) |
| 每个恢复条目 | 属于请求字段，因此没有内容会合并进去——见[恢复条目](#resume-entries) |

## 结构 {#shape}

该对象**按 key 开放**。任意 key 下允许任意 JSON 值，包括 `null`。你放入的内容没有模式约束。

```typescript
{
  type: EventType.TEXT_MESSAGE_END,
  messageId: "msg_123",
  metadata: {
    "ag-ui": { usage: { input: 1200, output: 340 } },
    finishReason: "stop",
    traceId: "abc-123",
    retries: 0,
    labels: ["experimental"]
  }
}
```

对象本身要么**不存在，要么是对象——绝不能是 `null`**。空对象是合法的，表示“无内容可说”，等同于省略该字段。

> [!NOTE]
>
> 生产者从不发出 `"metadata": null`：在所有官方 SDK 中，没有值的可选字段会完全从 JSON 中省略。TypeScript 客户端强制执行这一点，并拒绝 `null` 元数据对象——与一些较旧的可选字段不同，元数据没有需要兼容的历史生产者。注意这种不对称性：**某个 key 下的 `null` 值**是有意义的数据，始终会被保留。只有代表整个对象的 `null` 才是无效的。

## 保留 key {#the-reserved-key}

`ag-ui` 这个 key 保留给 AG-UI 自用。其他所有 key 都属于你。

运行时没有任何东西会拒绝写入 `ag-ui`——强制拒绝会违背按 key 开放的规则——但请将其视为禁区，因为 AG-UI 可能在未来的版本中在那里放置自己的值。

## 合并到消息 {#merging-into-messages}

一条消息由一系列事件组装而成，而有意义的值往往要到结束时才知道：提供商在生成完成之前并不知道自己的 token 用量。因此消费者会在事件序列到达时，**把每个事件的元数据合并到该事件所构建的消息中**。

这里描述的是从流中组装消息的客户端，例如 TypeScript 客户端。.NET 客户端不会组装 AG-UI 消息——见下文 SDK 说明。

规则是逐 key 的最后写入胜出：

```typescript
// TEXT_MESSAGE_START    metadata: { source: "openai", stage: "start" }
// TEXT_MESSAGE_CONTENT  metadata: { stage: "content" }
// TEXT_MESSAGE_END      metadata: { stage: "end", usage: { output: 340 } }

message.metadata
// { source: "openai", stage: "end", usage: { output: 340 } }
```

`source` 得以保留，因为后面没有设置它。`stage` 最终停留在最后写入的值上。`usage` 只在结束时到达，这正是关键所在。

### 值被替换，从不混合 {#values-are-replaced-never-blended}

合并从不递归。持有数组或对象的 key 会被整体替换：

```typescript
// earlier: { tags: ["a", "b", "c"] }
// later:   { tags: ["z"] }
// result:  { tags: ["z"] }        not ["a", "b", "c", "z"]
```

这条规则对 `ag-ui` 同样适用。如果需要向嵌套结构追加内容，请发送完整的新值。

### 什么不会合并 {#what-does-not-merge}

不构建消息的事件上的元数据留在该事件上，永远不会到达消息：

* `RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`
* `STEP_STARTED`、`STEP_FINISHED`
* `STATE_SNAPSHOT`、`STATE_DELTA`
* `RAW`、`CUSTOM`
* `REASONING_START`、`REASONING_END`、`REASONING_ENCRYPTED_VALUE`

`MESSAGES_SNAPSHOT` 是特殊情况：它内部的消息携带自己的元数据，到达时已经附加好，因此事件自身的元数据不会合并到其中任何一条消息。

> [!TIP]
>
> 把运行级总计放在 `RUN_FINISHED` 上是可行的，而且常常是正确的——只需从事件中读取它们，而不是期望它们出现在消息上。如果希望它们出现在某条特定消息上，请在该消息的 `*_END` 事件中发送。

## 工具调用 {#tool-calls}

工具调用事件——`TOOL_CALL_START`、`TOOL_CALL_ARGS`、`TOOL_CALL_END`——合并到**工具调用**中，而不是合并到拥有它的助手消息中。

```typescript
assistantMessage.toolCalls[0].metadata
// { provider: "anthropic", latencyMs: 84 }
```

原因在于多个工具调用可以共享同一条父助手消息。把它们的所有元数据都折叠到父消息中，会让结果取决于这些调用交错出现的顺序——而流转换是允许改变该顺序的。让每次工具调用拥有自己的元数据就消除了共享目标，因此无论流如何处理，结果都相同。

`TOOL_CALL_RESULT` 不同：它会创建一条工具消息，因此其元数据会像其他任何构建消息的事件一样合并到该消息中。

## 恢复条目 {#resume-entries}

`RunAgentInput.resume` 中的每个条目——即运行以中断结果结束后，客户端回传的针对每个中断的响应——都携带自己的元数据。它保存关于该响应的信封数据，例如证明人类决策未被篡改的签名，或路由 key；Agent 所请求的答案应放在 `payload` 中。

恢复条目是请求字段，而不是从流中组装出来的内容，因此**没有合并语义**——没有任何内容会累积到其中。完整的恢复约定见[中断](../interrupts/#resuming-a-run)。

## 传输 {#transports}

在 JSON 上——SSE 所承载的、也是每个 SDK 读写的内容——元数据就是一个普通对象，每种值形态都能精确往返：null、数组、嵌套对象、字符串和数字。

二进制 protobuf 格式将其承载为 `google.protobuf.Struct`，其值类型有真正的 null 情形，因此某个 key 下的 `null` 会被保留而不是近似处理，缺失的对象也能与空对象区分开。这里有两点注意事项，且都与元数据本身无关：

* **并非每个事件都有 protobuf 表示。** 该线格式只覆盖事件类型的一个子集——工具结果、活动、推理以及已废弃的 thinking 事件没有对应的 protobuf 消息，因此无论是否带元数据，它们都完全无法通过该传输。.NET 编码器会直接拒绝它们；TypeScript 编码器会生成空载荷，随后解码时又被拒绝。无论哪种情况，事件都不会到达，因此不要依赖二进制传输来传递这些事件。
* **数字是 IEEE-754 双精度浮点数。** `google.protobuf.Value` 把每个数字都建模为 double，因此超过 2^53 的整数在往返中会丢失精度。这是格式本身的属性，同样适用于 `state` 以及所有其他动态载荷。

不同编码器之间不保证字节级一致的输出：`Struct` 是 `map<string, Value>`，而 protobuf map 条目的顺序不是规范化的。可以保证的是双方解码出相同的值。实践中，TypeScript 与 .NET 编码器在跨语言测试套件的每个 fixture 上确实会输出完全相同的字节（测试中对此有断言），但不要依赖这一点。

## SDK 参考 {#sdk-reference}

> [!NOTE]
>
> 元数据在每个 SDK 中都按 key 开放，因此其类型被有意设计得较为宽松。你有责任让内容保持可 JSON 序列化——函数或 `bigint` 在类型层面会被接受，但编码时会失败。

**TypeScript**——`metadata?: Record<string, any>`，用于事件、消息、工具调用和恢复条目。如果你自行组装消息，`@ag-ui/core` 导出了 `mergeMetadata(existing, incoming)`，以及用于保留 key 的 `AGUI_METADATA_KEY`。

**Python**——`metadata: Optional[Dict[str, Any]]`。基础模型在所有序列化路径上都会省略任何未设置的可选字段，因此缺失的对象会被省略，而不会作为 `null` 发出——无需 `exclude_none=True`。`Metadata` 和 `AGUI_METADATA_KEY` 从 `ag_ui.core` 导出。

**.NET**——`JsonElement? Metadata`，位于 `BaseEvent`、`AGUIMessage`、`AGUIToolCall` 和 `AGUIResume` 上，保留 key 对应 `AGUIMetadata.ReservedKey`。

它是**线级字段**。它能通过 JSON 和 protobuf 忠实往返，因此读取 `RunAgentInput` 的服务端或解码流的客户端会完整地看到它，`AGUIMessage.Metadata` 也会在 `MESSAGES_SNAPSHOT` 内的消息上携带它。它被有意地不暴露在 `Microsoft.Extensions.AI` 的 `ChatMessage` 上，这与 `encryptedValue` 和 `AGUIToolMessage.Error` 现有的行为一致。

如果你通过 `AGUIChatClient` 消费流，请注意这在实践中意味着什么：`EventStreamConverter` 不会为 `TEXT_MESSAGE_START`、`TEXT_MESSAGE_END`、`TOOL_CALL_START` 或 `TOOL_CALL_ARGS` 发出任何 `ChatResponseUpdate`，因此这些事件上的元数据——包括按上文建议放在 `TEXT_MESSAGE_END` 上的用量——也不会到达 `RawRepresentation`。请从原始事件流中读取，而不是从高层聊天客户端读取。

## 压缩 {#compaction}

TypeScript 客户端中的 `compactEvents` 会把一段流式事件压缩为更少的事件，以便存储或回放，并有意重新排序，使每个流的事件保持在一起。

元数据自身不会引入新的顺序敏感性：每个合并目标都是唯一的——每条消息有自己的目标，每次工具调用各自携带元数据而不会折叠进它可能共享的父消息——因此合并到同一目标的两个事件之间永远不会发生相对重排。

不过，压缩的重排序在一般情况下并不保持语义，这一点在元数据出现之前就已存在。打断某个流的事件会在该流之后发出，因此消息中途到达的 `MESSAGES_SNAPSHOT` 会在该消息自身的事件之后回放，并覆盖它们所产生的内容——追加的内容以及合并的元数据都是如此。如果你依赖精确的回放等价性，请避免让快照与尚未关闭的流交错。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/metadata)
