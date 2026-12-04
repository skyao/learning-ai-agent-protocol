---
title: "推理"
linkTitle: "推理"
weight: 210
date: 2026-12-02
description: >
  流式传输模型正在思考的内容，并让模型不得泄露的内容往返——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前尚无任何 SDK
> 实现它。当前发布版本是
> [1.0](../../../1.0/)；草案改动了什么，见[关键变更](../../changelog/)。

推理是模型在作答之前思考的内容。生产者将其流式传输，好让 UI 展示进行中的工作，并且在提供商把真正的思维链保持私密之处，携带一个加密产物，由消费者存储并返回，而无法读取其内容。

## 用户交互模型 {#user-interaction-model}

推理通常与对话分开渲染——默认折叠，以思考的样式呈现。协议不强制任何呈现方式；消费者 MAY 完全隐藏推理。

## 事件 {#events}

### 区间：`REASONING_START` 与 `REASONING_END` {#spans-reasoning_start-and-reasoning_end}

一个推理区间括住一段思考，由 `REASONING_START` 开启、`REASONING_END` 关闭，通过 `messageId` 匹配。一个区间 MAY 包含多条推理消息。

* 生产者 MUST NOT 开启一个 `messageId` 已经开启的区间，MUST 在运行结束之前关闭它开启的每个区间，并且 MUST NOT 关闭它没有开启的区间。
* 区间的标识符不构成任何命名空间：区间内的推理消息携带它们自己的 `messageId`。

### 推理消息 {#reasoning-messages}

推理消息遵循[流式模式](../../basic/patterns/streaming/)：
`REASONING_MESSAGE_START` 开启一条（其 `role` 固定为 `reasoning`），`REASONING_MESSAGE_CONTENT` 扩展它，`REASONING_MESSAGE_END` 关闭它，全部通过 `messageId` 匹配——而 `REASONING_MESSAGE_CHUNK` 是紧凑写法，其首个分块 MUST 携带 `messageId`。该模式的规则与文本消息完全一样地适用。

消费者 MUST 检测对该纪律的违反，并使运行失败，区间和推理消息皆然：

* 指名一条没有任何事件开启过的消息的 `REASONING_MESSAGE_CONTENT` 或 `REASONING_MESSAGE_END` 没有指称对象，消费者 MUST NOT 凭空发明一个孤立片段所指名的消息。同样的形状对文本消息也会被拒绝；推理不是例外。
* 指名一个没有任何事件开启过的区间的 `REASONING_END` 以同样方式被拒绝，重新开启已开启区间的 `REASONING_START` 也是如此。
* 指名一条已经开启的推理消息的 `REASONING_MESSAGE_START` 同样被拒绝——该消息必须先以 `REASONING_MESSAGE_END` 关闭，其 `messageId` 才能再次使用。一个区间与其内部的消息 MAY 共用一个标识符，因此各自针对自己的开启集合检查。
* 运行结束时仍处于打开状态的区间或推理消息会使运行失败。

区间与推理消息是彼此分离的命名空间：`REASONING_START` 开启一个区间而不是消息，因此指名某个区间 `messageId` 的片段与其他任何孤立片段一样孤立。

### `REASONING_ENCRYPTED_VALUE`

携带提供商的不透明、加密的推理产物。`subtype` 说明 `entityId` 命名的是何种东西——一条消息或一次工具调用——这决定该值存储于何处。

* 消费者 MUST 将 `encryptedValue` 视为不透明：绝不解析、绝不解释、绝不假定其为任何特定格式。
* 消费者 MUST 将该值与其所指名的消息或工具调用一起存储，并在后续运行输入中原样返回，以便生产者能够恢复它所代表的推理上下文。该规则预设了一个能容纳它的目标：活动消息按模式不携带加密值，因此指名活动消息的事件被视为没有指名消费者所知道的任何东西——即下文的未知 `entityId` 情形。
* 无法保留它的消费者——降级路径、无法承载它的存储——是在丢失内容，MUST 发出警告（[版本管理](../../basic/versioning/)）。
* 该产物依附于其消息。重述该消息的 [`MESSAGES_SNAPSHOT`](../state/) 会整体替换它，包括 `encryptedValue`——因此仍然需要该产物的生产者 MUST 在快照的副本中重述它，而省略它的生产者则已撤回自己的产物。消费者的职责是在所有事件应用完毕之后返回它所持有的内容，而不是让快照移除的东西复活。

#### `encryptedValueType`

[1.1 新增 · #2888](https://github.com/ag-ui-protocol/ag-ui/pull/2888)

一个提供商可能发出不止一种产物，而字节本身并不说明是哪一种。例如 Anthropic 会为可见的思考返回一个签名，同时还会返回一个被编辑的思考块，二者都必须以各自的块类型返回。`encryptedValueType` 指明种类。它在此事件上与 `encryptedValue` 相邻，也出现在每一条携带值的消息上，以及工具调用上。它是 1.1 新增的。

* 值由生产者定义。协议不定义任何值。生产者 SHOULD 为其值加上赋予其含义的提供商或框架前缀——`anthropic.redacted_thinking`、`openai.encrypted_content`——这样来自不同生产者的值就不会冲突。
* 消费者 MUST 像对待 `encryptedValue` 一样对待 `encryptedValueType`：不透明、与值一同存储，并原样返回。
* 类型描述一个值，并随该值一起被替换。存储新 `encryptedValue` 的消费者 MUST 同时存储该事件的 `encryptedValueType`，并且当事件不携带类型时 MUST 移除已存储的类型。旧类型留在新字节上会给它们贴错标签。
* 生产者 MUST NOT 在没有 `encryptedValue` 的情况下发送 `encryptedValueType`。
* 没有类型的值是有效的：在字段存在之前每个生产者发送的就是这种值，也是 1.0 消费者在剥离类型之后返回的值。生产者 MUST 在后续运行输入中接受它。
* 发现无法识别类型的生产者 MAY 丢弃该值，而不是把它未发出的提供商字节发给提供商。

该事件是独立事件：它不开启任何东西、不关闭任何东西，并且 MAY 出现在已开启运行内的任何位置，尽管按惯例它到达于捕获其思考的那个区间之内。

## 消息流 {#message-flow}

```mermaid
sequenceDiagram
    participant Agent
    participant Client

    Agent->>Client: REASONING_START (span-1)
    Agent->>Client: REASONING_MESSAGE_START (msg-9, reasoning)
    Agent->>Client: REASONING_MESSAGE_CONTENT (delta) ×N
    Agent->>Client: REASONING_MESSAGE_END (msg-9)
    Agent->>Client: REASONING_ENCRYPTED_VALUE (message, msg-9)
    Agent->>Client: REASONING_END (span-1)
    Note over Client: 存储 msg-9 及其加密值，<br/>在下一次运行的输入中返回两者
```

## 数据类型 {#data-types}

事件形状由[模式参考](../../schema/)定义：
[`ReasoningStartEvent`](../../schema/#reasoningstartevent)、[`ReasoningEndEvent`](../../schema/#reasoningendevent)、[`ReasoningMessageStartEvent`](../../schema/#reasoningmessagestartevent)、
[`ReasoningMessageContentEvent`](../../schema/#reasoningmessagecontentevent)、[`ReasoningMessageEndEvent`](../../schema/#reasoningmessageendevent)、
[`ReasoningMessageChunkEvent`](../../schema/#reasoningmessagechunkevent)、[`ReasoningEncryptedValueEvent`](../../schema/#reasoningencryptedvalueevent)。在对话历史中，推理消息是 [`ReasoningMessage`](../../schema/#reasoningmessage)。

## 错误处理 {#error-handling}

`entityId` 未指名消费者所知任何东西的 `REASONING_ENCRYPTED_VALUE` 无法存储到它所属的位置；消费者 SHOULD 警告并 MAY 丢弃它，并且 MUST NOT 因此使运行失败。

格式错误的推理事件——缺少必需字段、`subtype` 不是字符串——是格式错误的已知值，与其他任何情况一样致命。`subtype` 是模式未命名的字符串则不同：它属于无法识别的材料——在此消费者发布之后新增的成员——[处理模型](../../basic/processing/)会伴随警告将其剥离，若它位于必需位置，则会把携带它的事件整个移除。

## 安全考虑 {#security-considerations}

推理内容通常包含生产者选择不在答案中说出的材料。消费者 SHOULD 以与对话相同的保密级别对待它，并且 MUST NOT 将 `encryptedValue` 提供给除了发出它的生产者之外的任何东西——它是用于恢复上下文的能力，而不是供应用使用的数据。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/events/reasoning)
