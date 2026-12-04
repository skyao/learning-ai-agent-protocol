---
title: "流式消息"
linkTitle: "流式消息"
weight: 90
date: 2026-12-02
description: >
  开启–内容–关闭的纪律、分块形式，以及约束二者的规则——1.0。
---

三个事件族以一次一片的方式流式传输长值：文本消息、工具调用和推理消息。三者都遵循同一个模式，只是有两种写法——显式的**开启–内容–关闭**三元组，以及一种紧凑的**分块**形式，供那些否则将不得不进行缓冲的生产者使用。本页一次性定义该模式；各族页面（[文本消息](../../../events/text-messages/)、[工具调用](../../../events/tool-calls/)、[推理](../../../events/reasoning/)）只补充各族特有的内容。

## 开启、内容、关闭 {#open-content-close}

一个流式条目由其 `*_START` 事件开启，由零个或多个内容事件扩展，由其 `*_END` 事件关闭，全部通过条目的标识符匹配（消息用 `messageId`，工具调用用 `toolCallId`）。

* 生产者 MUST NOT 开启一个标识符已处于开启状态的条目。
* 生产者 MUST NOT 为未开启的标识符发送内容事件或结束事件。
* 生产者开启的每一个条目都 MUST 在运行结束前关闭。

开启事件携带描述该条目的字段；内容事件只携带标识符和一个 `delta`。增量按到达顺序拼接，形成条目的值。

```mermaid
sequenceDiagram
    participant Producer
    participant Consumer

    Producer->>Consumer: TEXT_MESSAGE_START (messageId: "msg-1")
    Producer->>Consumer: TEXT_MESSAGE_CONTENT (delta: "Hello, ")
    Producer->>Consumer: TEXT_MESSAGE_CONTENT (delta: "world.")
    Producer->>Consumer: TEXT_MESSAGE_END (messageId: "msg-1")
```

## 交错 {#interleaving}

消息、工具调用、推理消息和步骤彼此独立。生产者 MAY 自由交错它们——工具调用 MAY 在一条消息仍在流式传输时开启——只要每个条目遵守自己的开启/关闭纪律。

独立事件（`STATE_SNAPSHOT`、`STATE_DELTA`、`MESSAGES_SNAPSHOT`、`ACTIVITY_SNAPSHOT`、`ACTIVITY_DELTA`、`CUSTOM`、`RAW`、`REASONING_ENCRYPTED_VALUE`）不开启也不关闭任何属于自己的条目，并且 MAY 出现在一个已开启运行内的任意位置。在分块形式中，其中一些确实会结束一个开启的分块流——它们的到达就是在告诉消费者该简写无法再继续——如[关闭分块流](#closing-a-chunk-stream)所列。

## 分块形式 {#the-chunked-form}

`TEXT_MESSAGE_CHUNK`、`TOOL_CALL_CHUNK` 和 `REASONING_MESSAGE_CHUNK` 是三元组的一种紧凑写法。消费者 MUST 在校验之前、在应用代码之前把它们展开为开启/内容/结束形式，因此三元组的每一条规则都适用于展开后的事件。展开相对于强制执行和中间件所处的位置，[处理模型](../../processing/)中已有规定；在每条路径上都成立的不变量是：分块按照它所代表的事件来判定——无论哪个阶段先遇到格式错误的分块，都会拒绝它，而不是修复它。

```mermaid
sequenceDiagram
    participant Producer
    participant Expansion
    participant Consumer

    Producer->>Expansion: TOOL_CALL_CHUNK (toolCallId, toolCallName, delta)
    Expansion->>Consumer: TOOL_CALL_START
    Expansion->>Consumer: TOOL_CALL_ARGS
    Producer->>Expansion: TOOL_CALL_CHUNK (delta)
    Expansion->>Consumer: TOOL_CALL_ARGS
    Producer->>Expansion: RUN_FINISHED
    Expansion->>Consumer: TOOL_CALL_END
    Expansion->>Consumer: RUN_FINISHED
```

两种写法不会在同一个条目内混用。由分块开启的条目以分块形式续接和关闭——它的 `*_END` 是合成的，绝不会被发送——而由 `*_START` 开启的条目则被显式续接和关闭。一个携带了某个分块流正在组装的标识符的显式事件，并不是该分块流的续接：它会结束该简写，如[关闭分块流](#closing-a-chunk-stream)所述，之后的材料按三元组规则判定——这使得在同一个条目内混用两种形式成为格式错误的序列，生产者 MUST NOT 发出。

### 第一个分块 {#the-first-chunk}

一个条目的第一个分块携带开启它所需的字段；后续分块 MAY 省略这些字段，续接已经开启的内容。

* 一条消息的第一个 `TEXT_MESSAGE_CHUNK` MUST 携带 `messageId`。它 MAY 携带 `role`；缺失 role 意味着 `assistant`，与 `TEXT_MESSAGE_START` 上完全一致。
* 一条消息的第一个 `REASONING_MESSAGE_CHUNK` MUST 携带 `messageId`。
* 一个调用的第一个 `TOOL_CALL_CHUNK` MUST 同时携带 `toolCallId` 和 `toolCallName`。

消费者 MUST 把缺少必需字段的第一个分块视为协议违规，而不是凭空编造一个标识符。

### 续接分块 {#continuation-chunks}

* 后续分块如果携带标识符，MUST 携带它所续接的同一个标识符。命名了不同标识符的分块会开启一个新条目，而先前的条目先关闭。
* 续接分块 MAY 重复其开启者已确立的字段——文本消息上的 `role` 或 `name`，工具调用上的 `toolCallName` 或 `parentMessageId`——但只能使用相同的值。消费者 MUST 把冲突的重复视为协议违规。这也包括与开启者通过省略所确立的值相冲突：一条未携带 role 而开启的消息就是 `assistant` 消息，后续分块若声称另一个 role 便与之矛盾。

> [!NOTE]
>
> 冲突重复规则与[子代理归属规则](../../../events/subagents/)对续接中与开启者就 `subagentRunId` 不一致的情况所作的是同一种判定：生产者就同一个条目说了两件互不相容的事，而两者之间不存在正确的取舍方式。

### 关闭分块流 {#closing-a-chunk-stream}

分块形式没有显式的结束事件，因此消费者在流无法继续时合成 `*_END`：

* 当一个分块在同一通道中开启了不同的条目时；
* 当一条消息、工具调用、步骤、状态、自定义或推理事件到达该条目所在的通道时——但存在四个例外，它们置身组装之外、不关闭任何东西：`RAW`、`ACTIVITY_SNAPSHOT`、`ACTIVITY_DELTA`、`REASONING_ENCRYPTED_VALUE`（以及 `SUBAGENT_STARTED`，它开启一个新通道，而不是触碰这一个）；
* 当运行级事件到达时——`RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR` 或 `MESSAGES_SNAPSHOT`——它会关闭每一条通道，或者当该条目所属的子代理终止时，这会关闭那个子代理的通道。

一个简写续接属于哪条通道——父 Agent 的还是某个子代理的——由[归属规则](../../../events/subagents/)决定；对于既不带标识符也不带标签的续接，则由推断决定：如果父 Agent 存在同类开启流，它续接该流，否则续接同类中唯一开启的流。当多条通道都持有该类的开启流，且没有一条属于父 Agent 时，该续接没有唯一所指，MUST 作为歧义被拒绝——运行并行子代理的生产者 MUST 为其续接声明归属。分块流 MUST NOT 比它的所有者存活更久：由子代理开启的条目，其关闭不得晚于该子代理的终止事件。

### 分块元数据 {#chunk-metadata}

一个分块的 `metadata` 适用于由该分块合成的事件，并按[元数据规则](../../metadata/)合并进条目。一个只携带元数据的续接分块——报告用量和结束原因的最终分块——是合法的：它不添加任何内容，其元数据仍然到达它所续接的条目。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/basic/patterns/streaming)
