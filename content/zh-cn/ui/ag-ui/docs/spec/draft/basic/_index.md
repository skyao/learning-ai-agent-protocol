---
title: "事件模型"
linkTitle: "事件模型"
weight: 40
date: 2026-12-02
description: >
  事件信封、其通用字段、标识符，以及所有事件的地图——草案。
---

> [!WARNING]
>
> **草案。** 这是下一个 AG-UI 版本（1.1）的工作草案。它仍可能变化，
> 目前还没有任何 SDK 实现它。当前发布版本是
> [1.0](../../1.0/)；草案改动了什么，见[关键变更](../changelog/)。

基础协议是每个实现无论使用哪些特性都会使用的内容：

* **事件模型**——即本页：每个事件共享的信封、其通用字段，以及把事件联系在一起的标识符。
* **[运行输入](./run-input/)**——反方向传输的那一条消息。
* **[元数据](./metadata/)**——一切之上的开放通道，以及它如何合并。
* **[能力](./capabilities/)**——Agent 在运行前对自身的声明，以及声明所带来的义务。
* **[事件模式](./patterns/)**——事件组合成流的方式。
* **[传输](./transports/)**——流如何被封装和投递。
* **[处理模型](./processing/)**——消费者如何处理它无法识别的材料。
* **[版本管理与兼容性](./versioning/)**——与更旧或更新的对端通信。

所有实现 MUST 支持事件模型和事件模式。运行生命周期之外的[事件家族](../events/)是特性：生产者有内容要表达时才发出它们。

## 事件 {#events}

每个事件都是一个共享同一信封的 JSON 对象，由模式定义为 `BaseEvent`：

* `type`——REQUIRED。判别式，取 `EventType` 的 31 个值之一。本规范中的每条规则都通过该字段附加到事件上。
* `timestamp`——OPTIONAL。事件创建的时间。它是信息性的：消费者 MUST NOT 用它来排序事件——到达顺序才是协议的顺序。按惯例，单位是自 Unix 纪元起的毫秒数。
* `rawEvent`——OPTIONAL。此事件所转换自的提供商原生事件，原样携带。消费者 MUST NOT 从中推导协议行为。
* `metadata`——OPTIONAL。参见[通用字段](#general-fields)。

可以属于子代理工作的事件还会携带一个可选的 `subagentRunId`（模式中的 `Attributable`）；[子代理规则](../events/subagents/)管辖它。运行范围的事件——`RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`、`MESSAGES_SNAPSHOT`——描述整个运行或对话，不携带归属信息。

## 通用字段 {#general-fields}

### `metadata`

一切之上的开放通道：按 key 开放，任意 key 下可放任意 JSON 值，在构建某个条目的多个事件之间累积——逐 key、最后写入胜出、不递归——并具有按家族的合并目标和一个保留的 `ag-ui` key。它有独立的页面：[元数据](./metadata/)。

### 缺失就是缺失 {#absent-means-absent}

没有值的可选字段 MUST 被省略，而不是作为 `null` 发送。

这适用于每个可选字段，包括携带任意 JSON 的字段，例如 `rawEvent`、`RUN_FINISHED.result` 和 `forwardedProps`。整个被设为 `null` 的可选字段 MUST 被省略。必需的 JSON 载荷可以是 `null`，例如 `CUSTOM.value` 或 `STATE_SNAPSHOT.snapshot`。

> [!NOTE]
>
> 这不是风格偏好。必须同时接受两种拼写的消费者，就不得不在所有地方把它们视为相等，而每一种这样的宽容一旦发布就是永久的。协议只携带每个实现都能表示的那一种拼写。

*按 key 开放的对象下的 `null` 值*——一个元数据值、`state` 中的某个内容——是数据，MUST 被保留。只有代表整个缺失字段的 `null` 才被禁止。

当协议已经对可选位置中的 `null` 发布了宽容处理时，由兼容性垫片而不是本规则来处理。参见[版本管理与兼容性](./versioning/)。

## 标识符 {#identifiers}

* `threadId` 标识一段对话。它由应用铸造，并在多次运行之间保持稳定。
* `runId` 标识一次运行。它 MUST NOT 在同一线程的另一次运行中复用。
* `messageId` 标识一条消息。它跨越运行边界——后续运行中的快照 MAY 通过 id 重述某条消息——因此它 MUST 在其线程内唯一。
* `toolCallId` 标识一次工具调用，并把它的结果以及任何与之相关的中断联系回它。
* `subagentRunId` 是一次子代理*调用*的不透明句柄，而不是子代理定义的可复用名称：同一子代理的两次调用携带两个不同的值。

所有标识符都是不透明字符串：消费者 MUST NOT 从中解析结构。

## 事件 {#the-events}

三十一种事件类型，分为八个家族：

| 家族 | 事件 | 模式 |
| - | - | - |
| [运行与步骤](../events/lifecycle/) | `RUN_STARTED` `RUN_FINISHED` `RUN_ERROR` `STEP_STARTED` `STEP_FINISHED` | lifecycle |
| [文本消息](../events/text-messages/) | `TEXT_MESSAGE_START` `TEXT_MESSAGE_CONTENT` `TEXT_MESSAGE_END` `TEXT_MESSAGE_CHUNK` | [流式](./patterns/streaming/) |
| [工具调用](../events/tool-calls/) | `TOOL_CALL_START` `TOOL_CALL_ARGS` `TOOL_CALL_END` `TOOL_CALL_CHUNK` `TOOL_CALL_RESULT` | [流式](./patterns/streaming/) |
| [推理](../events/reasoning/) | `REASONING_START` `REASONING_END` `REASONING_MESSAGE_START` `REASONING_MESSAGE_CONTENT` `REASONING_MESSAGE_END` `REASONING_MESSAGE_CHUNK` `REASONING_ENCRYPTED_VALUE` | [流式](./patterns/streaming/) |
| [状态](../events/state/) | `STATE_SNAPSHOT` `STATE_DELTA` `MESSAGES_SNAPSHOT` | [快照–增量](./patterns/snapshots/) |
| [活动](../events/activity/) | `ACTIVITY_SNAPSHOT` `ACTIVITY_DELTA` | [快照–增量](./patterns/snapshots/) |
| [子代理](../events/subagents/) | `SUBAGENT_STARTED` `SUBAGENT_FINISHED` `SUBAGENT_ERROR` | lifecycle |
| [透传](../events/passthrough/) | `RAW` `CUSTOM` | standalone |

## 模式 {#schema}

协议的完整结构由 [`/spec/draft/schema.json`](https://docs.ag-ui.com/spec/draft/schema.json) 处的 JSON Schema 定义。它是真相之源：TypeScript、Python 和 .NET 模型都由它生成，而本文档提到某个字段时，只是在命名模式所定义的东西，绝不是重述其形态。

模式有意不表达本文档所表达的内容：顺序、生命周期、归属、错误处理和兼容性都是行为性的，模式无法表达它们。如果两者在结构上出现分歧，以模式为准，而本文档存在缺陷。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/basic)
