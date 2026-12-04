---
title: "流式消息"
linkTitle: "流式消息"
weight: 90
date: 2026-12-02
description: >
  开启–内容–关闭的规则、分块形式，以及约束二者的规则——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前还没有 SDK 实现它。当前发布版是
> [1.0](../../../../1.0/)；关于草案改动了什么，参见[关键变更](../../../changelog/)。

有三个事件族以分片方式流式传输长值：文本消息、工具
调用和推理消息。三者都遵循同一种模式，只是有两种写法——
显式的**开启–内容–关闭**三元组，以及面向那些否则不得不
缓冲的生产者的紧凑**分块**形式。本页定义一次该模式；各事件族页面
（[文本消息](../../../events/text-messages/)、
[工具调用](../../../events/tool-calls/)、
[推理](../../../events/reasoning/)）只补充各自
事件族特有的内容。

## 开启、内容、关闭 {#open-content-close}

一个流式项由它的 `*_START` 事件开启，由零个或多个
内容事件扩展，并由它的 `*_END` 事件关闭，全部通过该项的
标识符匹配（消息用 `messageId`，工具调用用 `toolCallId`）。

* 生产者不得开启标识符已经打开的项。
* 生产者不得为未打开的标识符发送内容事件或结束事件。
* 生产者开启的每一项都必须在运行结束前关闭。

开启事件携带描述该项的字段；内容事件
只携带标识符和一个 `delta`。增量按到达顺序拼接，
形成该项的值。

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

消息、工具调用、推理消息和步骤彼此独立。生产者
可以自由交错它们——一个工具调用可以在一条消息仍在
流式传输时开启——前提是每一项都遵守自己的开启/关闭规则。

独立事件（`STATE_SNAPSHOT`、`STATE_DELTA`、`MESSAGES_SNAPSHOT`、
`ACTIVITY_SNAPSHOT`、`ACTIVITY_DELTA`、`CUSTOM`、`RAW`、
`REASONING_ENCRYPTED_VALUE`）不开启也不关闭自己的任何项，并且可以
出现在已开启运行中的任何位置。在分块形式中，其中一些确实会结束
一个打开的分块流——它们的到达告诉消费者该简写
无法再继续——如[关闭分块流](#closing-a-chunk-stream)所列。

## 分块形式 {#the-chunked-form}

`TEXT_MESSAGE_CHUNK`、`TOOL_CALL_CHUNK` 和 `REASONING_MESSAGE_CHUNK` 是
三元组的一种紧凑写法。消费者必须在验证之前、在应用代码之前
把它们展开为开启/内容/结束形式，因此
三元组的每条规则都适用于展开后的事件。展开相对于强制执行和中间件
所处的位置在[处理模型](../../processing/)中规定；
在每条路径上都成立的不变量是：分块按它本身就是的事件来评判——无论哪个阶段
先遇到畸形分块，都拒绝它而不是修复它。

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

两种写法不得在同一个项内混用。由分块开启的项以分块形式
继续并关闭——它的 `*_END` 是合成的，绝不会被发送——
而由 `*_START` 开启的项则显式继续并关闭。一个
携带某个分块流正在组装的标识符的显式事件并不是它的
延续：它结束该简写，如
[关闭分块流](#closing-a-chunk-stream)所述，接下来的内容
按三元组规则评判——这使得在同一个项内混用两种形式成为一种
生产者不得发出的畸形序列。

### 第一个分块 {#the-first-chunk}

一个项的第一个分块携带开启它所需的全部内容；后续分块可以
省略这些字段，继续已经打开的内容。

* 一条消息的第一个 `TEXT_MESSAGE_CHUNK` 必须携带 `messageId`。它可以
  携带 `role`；角色缺失意味着 `assistant`，与
  `TEXT_MESSAGE_START` 上完全一致。
* 一条消息的第一个 `REASONING_MESSAGE_CHUNK` 必须携带 `messageId`。
* 一次调用的第一个 `TOOL_CALL_CHUNK` 必须同时携带 `toolCallId` 和
  `toolCallName`。

消费者必须把缺少必需字段的第一个分块视为协议
违规，而不是编造一个标识符。

### 延续分块 {#continuation-chunks}

* 后续分块如果携带标识符，必须携带它正在
  延续的同一个标识符。命名了不同标识符的分块会开启一个新项，
  前一项先关闭。
* 延续分块可以重复其开启者已确立的字段——文本消息上的 `role` 或
  `name`，工具调用上的 `toolCallName` 或 `parentMessageId`——
  但只能使用相同的值。消费者必须把冲突的重复视为
  协议违规。这包括与开启者通过省略所确立的值相冲突：一条在没有角色的情况下开启的消息是 `assistant`
  消息，后续分块声称其他角色即与之矛盾。

> [!NOTE]
>
> 冲突重复规则与
> [子代理归属规则](../../../events/subagents/)对
> 延续与其开启者在 `subagentRunId` 上不一致时所作的判断相同：
> 生产者对同一个项说了两件互不兼容的事，而
> 在它们之间做出选择没有正确的方式。

### 关闭分块流 {#closing-a-chunk-stream}

分块形式没有显式的结束事件，因此消费者在流
无法继续时合成 `*_END`：

* 当某个分块在同一通道中开启不同项时；
* 当消息、工具调用、步骤、状态、自定义或推理事件到达
  该项所在的通道时——但有四个例外不参与组装并且
  不关闭任何东西：`RAW`、`ACTIVITY_SNAPSHOT`、`ACTIVITY_DELTA`、
  `REASONING_ENCRYPTED_VALUE`（以及 `SUBAGENT_STARTED`，它开启一个新通道
  而不是触碰当前通道）；
* 当运行级事件到达时——`RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`
  或 `MESSAGES_SNAPSHOT`——它们关闭每一个通道，或者当该项归属的
  子代理终止时，关闭该子代理的通道。

简写延续属于哪个通道——父 Agent 的还是
子代理的——由[归属规则](../../../events/subagents/)决定，
而对于既不带标识符也不带标签的延续，则由
解析决定：如果存在父 Agent 同类型的打开流，它延续该流；
否则延续该类型唯一的打开流。当多个通道都持有该类型的打开流
且其中没有父 Agent 的流时，该
延续没有唯一指称对象，必须作为有歧义而拒绝——运行并行
子代理的生产者必须为其延续标注归属。分块
流不得比其所有者活得更久：由子代理开启的项最迟在该子代理的
终止事件时关闭。

### 分块元数据 {#chunk-metadata}

分块的 `metadata` 适用于由该分块合成的事件，并
按照[元数据规则](../../metadata/)合并进该项。一个
只携带元数据的延续分块——报告用量和结束原因的最终分块——是
合法的：它不添加内容，其元数据仍会到达它所
延续的项。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/basic/patterns/streaming)
