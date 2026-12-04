---
title: "推理"
linkTitle: "推理"
weight: 210
date: 2026-12-02
description: >
  流式传输模型正在思考的内容，并往返传递它不得泄露的内容——1.0。
---

推理是模型在作答之前的思考。生产者将其流式传输，使 UI 能展示进行中的工作；并且在提供商把真实思维链保持私密时，携带一个加密产物——消费者存储并原样返回它，却无法读取。

## 用户交互模型 {#user-interaction-model}

推理通常与对话分开渲染——默认折叠，以思考的样式呈现。协议不强制任何呈现方式；消费者 MAY 完全隐藏推理。

## 事件 {#events}

### 跨度：`REASONING_START` 和 `REASONING_END` {#spans-reasoning_start-and-reasoning_end}

一个推理跨度括住一段思考，由 `REASONING_START` 开启，由 `REASONING_END` 关闭，通过 `messageId` 匹配。一个跨度 MAY 包含多条推理消息。

* 生产者 MUST NOT 开启一个 `messageId` 已经打开的跨度，MUST 在运行结束前关闭它开启的每一个跨度，并且 MUST NOT 关闭一个它没有开启的跨度。
* 跨度的标识符不划定任何命名空间：跨度内的推理消息携带自己的 `messageId`。

### 推理消息 {#reasoning-messages}

推理消息遵循[流式模式](../../basic/patterns/streaming/)：`REASONING_MESSAGE_START` 开启一条（其 `role` 固定为 `reasoning`），`REASONING_MESSAGE_CONTENT` 扩展它，`REASONING_MESSAGE_END` 关闭它，全部通过 `messageId` 匹配——而 `REASONING_MESSAGE_CHUNK` 是紧凑写法，其首分块 MUST 携带 `messageId`。该模式的规则与文本消息的情况完全一样地适用。

消费者 MUST 检测对该纪律的违反并使运行失败，跨度和推理消息皆然：

* 命名了一条无任何事件开启的消息的 `REASONING_MESSAGE_CONTENT` 或 `REASONING_MESSAGE_END` 没有指涉对象，消费者 MUST NOT 凭空创造孤儿片段所命名的消息。同样的形态对文本消息也会被拒绝；推理不是例外。
* 命名了一个无任何事件开启的跨度的 `REASONING_END` 也会以同样的方式被拒绝，重新开启已打开跨度的 `REASONING_START` 亦然。
* 命名了一条已经打开的推理消息的 `REASONING_MESSAGE_START` 同样被拒绝——该消息必须先以 `REASONING_MESSAGE_END` 关闭，其 `messageId` 才能再次使用。一个跨度与其内部的消息 MAY 共享标识符，因此二者各自对照自己的打开集合接受检查。
* 运行结束时仍然打开的跨度或推理消息会使运行失败。

跨度与推理消息是独立的命名空间：`REASONING_START` 开启的是一个跨度，而不是消息，因此命名某个跨度 `messageId` 的片段会像任何其他片段一样成为孤儿。

### `REASONING_ENCRYPTED_VALUE`

携带提供商不透明的加密推理产物。`subtype` 说明 `entityId` 命名的是哪种事物——消息还是工具调用——这决定该值存储在哪里。

* 消费者 MUST 把 `encryptedValue` 视为不透明：绝不解析、绝不解释、绝不假定为任何特定格式。
* 消费者 MUST 将该值与其所命名的消息或工具调用一起存储，并在后续运行输入中原样返回，以便生产者恢复它所代表的推理上下文。该规则预设了一个能够持有它的目标：按模式，活动消息不携带加密值，因此命名活动消息的事件会被视为命名了消费者不认识的东西——即下文的未知 `entityId` 情形。
* 无法保留它的消费者——降级路径、无法承载它的存储——正在丢失内容，MUST 发出警告（[版本管理](../../basic/versioning/)）。
* 该产物搭乘其消息。重述该消息的 [`MESSAGES_SNAPSHOT`](../state/) 会整体替换它，包括 `encryptedValue`——因此仍需要该产物的生产者 MUST 在快照的副本中重述它，而省略它的生产者则撤回了自己的产物。消费者的职责是在所有事件应用完毕后返回它所持有的内容，而不是复活快照已移除的内容。

该事件是独立的：它不开启任何东西、不关闭任何东西，MAY 出现在已打开运行内的任何位置，不过按惯例它会在捕获其思考的那个跨度内到达。

## 消息流程 {#message-flow}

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

事件形状由[模式参考](../../schema/)定义：[`ReasoningStartEvent`](../../schema/#reasoningstartevent)、[`ReasoningEndEvent`](../../schema/#reasoningendevent)、[`ReasoningMessageStartEvent`](../../schema/#reasoningmessagestartevent)、[`ReasoningMessageContentEvent`](../../schema/#reasoningmessagecontentevent)、[`ReasoningMessageEndEvent`](../../schema/#reasoningmessageendevent)、[`ReasoningMessageChunkEvent`](../../schema/#reasoningmessagechunkevent)、[`ReasoningEncryptedValueEvent`](../../schema/#reasoningencryptedvalueevent)。在对话历史中，推理消息是 [`ReasoningMessage`](../../schema/#reasoningmessage)。

## 错误处理 {#error-handling}

一个 `REASONING_ENCRYPTED_VALUE`，若其 `entityId` 命名了消费者不认识的东西，就无法存储到它所属的位置；消费者 SHOULD 发出警告，MAY 丢弃它，并且 MUST NOT 因此使运行失败。

格式错误的推理事件——缺少必需字段、`subtype` 不是字符串——是格式错误的已知值，与任何其他此类情况一样是致命的。模式未命名的字符串 `subtype` 则不同：它是无法识别的材料——在该消费者发布之后才添加的成员——[处理模型](../../basic/processing/)会发出警告并剥离它，而在必需位置这样剥离会移除携带它的事件。

## 安全考量 {#security-considerations}

推理内容通常包含生产者选择不在答案中说出材料。消费者 SHOULD 以与对话相同的机密性对待它，并且 MUST NOT 把 `encryptedValue` 提供给除签发它的生产者之外的任何东西——它是用于恢复上下文的能力，而不是供应用使用的数据。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/events/reasoning)
