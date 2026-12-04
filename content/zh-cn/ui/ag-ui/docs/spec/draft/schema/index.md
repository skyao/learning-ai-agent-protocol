---
title: "模式参考"
linkTitle: "模式参考"
weight: 270
date: 2026-12-02
description: >
  草案模式的每一个定义，各占一个锚点——自动生成，请勿编辑。
---

> [!WARNING]
>
> **草案。** 这是下一个 AG-UI 版本（1.1）的工作草案。它仍可能变化，
> 目前还没有任何 SDK 实现它。当前发布版本是
> [1.0](../../1.0/)；草案改动了什么，见[关键变更](../changelog/)。

本页从结构的事实来源——[`/spec/draft/schema.json`](https://docs.ag-ui.com/spec/draft/schema.json) 处的机器可读模式——生成，因此文字规范可以链接到某个定义，而不是重述它。不要手工编辑：修改模式并重新生成。

每个定义的锚点都是其名称的小写形式。

## 事件 {#events}

事件联合、它的判别式，以及每一个事件。各事件字段来源的混入列在[混入](#mixins)下。

### `EventType`

每个事件携带的判别式。

**取值：**

`TEXT_MESSAGE_START` · `TEXT_MESSAGE_CONTENT` · `TEXT_MESSAGE_END` · `TEXT_MESSAGE_CHUNK` · `TOOL_CALL_START` · `TOOL_CALL_ARGS` · `TOOL_CALL_END` · `TOOL_CALL_CHUNK` · `TOOL_CALL_RESULT` · `STATE_SNAPSHOT` · `STATE_DELTA` · `MESSAGES_SNAPSHOT` · `ACTIVITY_SNAPSHOT` · `ACTIVITY_DELTA` · `RAW` · `CUSTOM` · `RUN_STARTED` · `RUN_FINISHED` · `RUN_ERROR` · `STEP_STARTED` · `STEP_FINISHED` · `REASONING_START` · `REASONING_MESSAGE_START` · `REASONING_MESSAGE_CONTENT` · `REASONING_MESSAGE_END` · `REASONING_MESSAGE_CHUNK` · `REASONING_END` · `REASONING_ENCRYPTED_VALUE` · `SUBAGENT_STARTED` · `SUBAGENT_FINISHED` · `SUBAGENT_ERROR`

### `TextMessageStartEvent`

开启一条流式文本消息。内容以 TEXT\_MESSAGE\_CONTENT 事件到达，消息以 TEXT\_MESSAGE\_END 关闭。

**字段：**

* `type` — `"TEXT_MESSAGE_START"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。标识这条流所构建的消息，并把后续的内容和结束事件与它关联起来。
* `role` — [`TextMessageRole`](#textmessagerole)，可选。消息来自谁。缺省 role 表示 assistant；这一含义是规范性的，并在正文中说明，因为校验器把默认值当作文档而不是行为。默认值：`"assistant"`。
* `name` — `string`，可选。作者的可选显示名称，供在一个角色中区分多个参与者的提供方使用。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `TextMessageContentEvent`

向流式文本消息追加一个片段。

**字段：**

* `type` — `"TEXT_MESSAGE_CONTENT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。此片段所属的消息。
* `delta` — `string`，**必需**。要追加的片段。可以是空字符串：提供方会发出空增量作为保活信号，也会在工具调用尚未决定时发出；拒绝它们会杀死本来正常工作的运行。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `TextMessageEndEvent`

关闭一条流式文本消息。

**字段：**

* `type` — `"TEXT_MESSAGE_END"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在关闭的消息。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `TextMessageChunkEvent`

一种简写，代替开始、内容和结束序列，供无法预先知道消息从何处开始的生产者使用。每个字段都是可选的，因为后续分块会省略未变化的内容；一个没有任何字段的分块延续哪条消息，是正文规范回答的序列问题。

**字段：**

* `type` — `"TEXT_MESSAGE_CHUNK"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，可选。此分块所属的消息。缺省则延续已经打开的消息。
* `role` — [`TextMessageRole`](#textmessagerole)，可选。消息来自谁，出现在开启它的分块上。
* `delta` — `string`，可选。要追加的片段。可以是空字符串。
* `name` — `string`，可选。作者的可选显示名称。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ToolCallStartEvent`

开启一次工具调用。参数以 TOOL\_CALL\_ARGS 事件到达，调用以 TOOL\_CALL\_END 关闭。

**字段：**

* `type` — `"TOOL_CALL_START"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `toolCallId` — `string`，**必需**。标识这次调用，并把后续的 args、end 和 result 事件与它关联起来。
* `toolCallName` — `string`，**必需**。正在调用哪个工具。
* `parentMessageId` — `string`，可选。持有此次调用的 assistant 消息。缺省表示生产者未将其归属到某条消息。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ToolCallArgsEvent`

追加工具调用参数的一个片段。

**字段：**

* `type` — `"TOOL_CALL_ARGS"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `toolCallId` — `string`，**必需**。这些参数所属的调用。
* `delta` — `string`，**必需**。参数的一个片段，这些片段拼接成该调用的参数文本——按惯例是一个 JSON 文档，尽管协议并不校验它（见 FunctionCall.arguments）。刻意使用字符串而不是解析后的 JSON：片段本身不是文档。可以是空字符串。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ToolCallEndEvent`

关闭一次工具调用，意味着其参数已完整。

**字段：**

* `type` — `"TOOL_CALL_END"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `toolCallId` — `string`，**必需**。正在关闭的调用。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ToolCallChunkEvent`

一种简写，代替工具调用的开始、参数和结束序列。每个字段都是可选的，原因与 TEXT\_MESSAGE\_CHUNK 相同。

**字段：**

* `type` — `"TOOL_CALL_CHUNK"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `toolCallId` — `string`，可选。此分块所属的调用。缺省则延续已经打开的调用。
* `toolCallName` — `string`，可选。正在调用哪个工具，出现在开启它的分块上。
* `parentMessageId` — `string`，可选。持有此次调用的 assistant 消息。
* `delta` — `string`，可选。参数的一个片段。可以是空字符串。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ToolCallResultEvent`

携带工具返回的内容。它铸造一条 tool 消息，而不是追加到现有消息，因此有自己的 messageId。

**字段：**

* `type` — `"TOOL_CALL_RESULT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。此结果所成为的 tool 消息。
* `toolCallId` — `string`，**必需**。正在被应答的调用。
* `content` — `string` | [`ContentPart`](#contentpart) 数组，**必需**。工具返回的内容：要么纯文本，要么有序的部分列表，与该事件所铸造的 tool 消息上完全一致。返回结构化数据的工具会将其序列化为文本；媒体则作为各自的部分传递。
* `role` — `"tool"`，可选。仅为与它铸造的消息对称而存在；值是固定的，因此生产者可以省略。
* `error` — `string`，可选。工具失败时的原因。字符串会把工具调用标记为失败，而不是运行失败。生产者 MUST NOT 发送空字符串；收到空字符串的消费者仍会读作失败，这就是模式接受它的原因。此事件铸造的 tool 消息把同一个值作为自己的 error 携带。缺省表示生产者未在此事件上报告失败，而不是调用成功。它与 content 并存而非取代 content，因此部分结果能在失败中保留。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `StateSnapshotEvent`

整体替换 Agent 状态。当增量无法表达变化时发送，或用于重新同步消费者。

**字段：**

* `type` — `"STATE_SNAPSHOT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `snapshot` — [`State`](#state)，**必需**。完整的新状态。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `StateDeltaEvent`

以增量的方式改变 Agent 状态。

**字段：**

* `type` — `"STATE_DELTA"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `delta` — [`JsonPatch`](#jsonpatch)，**必需**。变化，表示为针对当前状态的 RFC 6902 补丁。此处的结构有效性并不意味着补丁能应用：一个格式良好的操作可能指向不存在的路径，RFC 6902 把这一点留给应用者。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `MessagesSnapshotEvent`

生产者拥有的完整消息集合，按顺序排列。它是会话范围的，而不是简单的覆盖：消费者可能保留生产者不跟踪的自己的消息，因此快照与这些消息究竟如何协调属于行为问题，应放在正文中。由于是会话范围的，它不能属于单个子代理，因此不携带归属信息；但它确实通过消息本身确立了每条消息由哪个子代理拥有。

**字段：**

* `type` — `"MESSAGES_SNAPSHOT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `messages` — [`Message`](#message) 数组，**必需**。生产者正在声明的消息，按顺序排列。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)；被组合的字段列于上方。

### `ActivitySnapshotEvent`

报告不属于对话内容的结构化进度，例如 UI 渲染为独立部件的某个步骤。

**字段：**

* `type` — `"ACTIVITY_SNAPSHOT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。此事件所描述的活动消息。
* `activityType` — `string`，**必需**。这是什么类型的活动。开放字符串：集合由生产者定义，而非协议。
* `content` — `object`，按键开放，**必需**。活动的载荷，按键开放。
* `replace` — `boolean`，可选。此快照是否覆盖活动已有的内容。缺省表示覆盖，且该含义是规范性的；只有显式 false 才要求消费者保留已有内容。它并不要求合并——ACTIVITY\_DELTA 才是增量改变内容的方式。消费者如何处理不覆盖的快照属于行为问题，应放在正文中。默认值：`true`。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ActivityDeltaEvent`

以增量的方式改变活动消息的内容。

**字段：**

* `type` — `"ACTIVITY_DELTA"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在改变的活动消息。
* `activityType` — `string`，**必需**。这是什么类型的活动。
* `patch` — [`JsonPatch`](#jsonpatch)，**必需**。变化，表示为针对活动内容的 RFC 6902 补丁。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `RawEvent`

原样透传提供方原生事件，供需要协议未建模细节的消费者使用。

**字段：**

* `type` — `"RAW"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `event` — 任意 JSON 值，**必需**。提供方自己的事件。任意 JSON 值，且为必需：一个唯一目的就是携带它的事件，没有它便什么也没说。
* `source` — `string`，可选。事件来自哪个提供方或框架。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `CustomEvent`

协议为应用自有事件提供的扩展点。消费者对它的任何处理都超出协议范围。

**字段：**

* `type` — `"CUSTOM"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `name` — `string`，**必需**。这个自定义事件是什么。必需：没有它消费者无法路由该值。
* `value` — 任意 JSON 值，**必需**。载荷。任意 JSON 值，且为必需。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `RunStartedEvent`

开启一次运行。运行范围，因此不携带子代理归属。

**字段：**

* `type` — `"RUN_STARTED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `threadId` — `string`，**必需**。此运行所属的会话。
* `runId` — `string`，**必需**。标识此次运行。
* `protocolVersion` — `string`，可选。此生产者所说的协议版本，例如 "1.0"——生产者自己的版本，而不是对输入版本的复述，这正是让这一对构成协商的原因：每一方声明自己，消费者在降级发生的那一刻就能看到。缺省表示这是协议携带版本之前的生产者。
* `parentRunId` — `string`，可选。产生此次运行的运行，当 Agent 将另一个 Agent 作为独立运行调用，而不是作为同一次运行中的子代理时。
* `input` — [`RunAgentInput`](#runagentinput)，可选。此次运行起始自的请求，回显出来，使未发出该请求的消费者仍能看到 Agent 被要求做什么。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)；被组合的字段列于上方。

### `RunFinishedEvent`

关闭一次未失败的运行。运行范围，因此不携带子代理归属。

**字段：**

* `type` — `"RUN_FINISHED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `threadId` — `string`，**必需**。此运行所属的会话。
* `runId` — `string`，**必需**。正在关闭的运行。
* `result` — 除 `null` 外的任意 JSON 值，可选。运行的返回值，如果有的话。任意 JSON 值。
* `outcome` — [`RunFinishedOutcome`](#runfinishedoutcome)，可选。运行为何结束。缺省表示成功，因此每个在 outcome 出现之前编写的生产者都已符合规范。
* `usage` — [`TokenUsage`](#tokenusage) 数组，可选。此运行的 token 用量，每个提供方和模型一条，这样调用了多个模型的运行能把它们分开。只要总计的消费者对各项求和即可。运行是记账边界：用量覆盖运行内进行的每一次模型调用，包括其子代理所做的调用；通过 parentRunId 作为独立运行调用的 Agent 在自己的终止事件上报告自己的用量；恢复被中断运行的运行只报告它自己所做的调用，而不包括被中断运行的调用。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)；被组合的字段列于上方。

### `RunErrorEvent`

结束一次失败的运行。运行范围，因此不携带子代理归属；一个失败但未结束运行的子代理会改为报告 SUBAGENT\_ERROR。

**字段：**

* `type` — `"RUN_ERROR"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `message` — `string`，**必需**。出了什么问题，供人阅读。
* `code` — `string`，可选。机器可读的错误码。开放字符串：协议未定义任何词汇表。
* `usage` — [`TokenUsage`](#tokenusage) 数组，可选。失败之前累积的 token 用量，用于在终止前完成了一次或多次模型调用的运行。范围与 RUN\_FINISHED 相同：运行自己的调用，包括子代理。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)；被组合的字段列于上方。

### `StepStartedEvent`

在运行内开启一个有名称的步骤，供那些框架具有值得暴露的步骤概念的生产者使用。

**字段：**

* `type` — `"STEP_STARTED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `stepName` — `string`，**必需**。步骤的名称。它标识该步骤：匹配的 STEP\_FINISHED 携带相同的名称。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `StepFinishedEvent`

关闭一个有名称的步骤。

**字段：**

* `type` — `"STEP_FINISHED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `stepName` — `string`，**必需**。正在关闭的步骤。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ReasoningStartEvent`

开启一段推理。一个段可以包含多条推理消息。

**字段：**

* `type` — `"REASONING_START"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在开启的段。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ReasoningMessageStartEvent`

开启一条流式推理消息。

**字段：**

* `type` — `"REASONING_MESSAGE_START"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。这条流所构建的推理消息。
* `role` — `"reasoning"`，**必需**。固定，且必需而非默认。这一要求继承自各 SDK，而非自行选择。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ReasoningMessageContentEvent`

向流式推理消息追加一个片段。

**字段：**

* `type` — `"REASONING_MESSAGE_CONTENT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。此片段所属的推理消息。
* `delta` — `string`，**必需**。要追加的片段。可以是空字符串。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ReasoningMessageEndEvent`

关闭一条流式推理消息。

**字段：**

* `type` — `"REASONING_MESSAGE_END"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在关闭的推理消息。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ReasoningMessageChunkEvent`

一种简写，代替推理消息的开始、内容和结束序列。

**字段：**

* `type` — `"REASONING_MESSAGE_CHUNK"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，可选。此分块所属的推理消息。缺省则延续已经打开的那条。
* `delta` — `string`，可选。要追加的片段。可以是空字符串。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ReasoningEndEvent`

关闭一段推理。

**字段：**

* `type` — `"REASONING_END"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在关闭的段。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ReasoningEncryptedValueEvent`

携带提供方不透明的加密推理制品，消费者将其存储，并在后续轮次原样返回，而无法读取它。

**字段：**

* `type` — `"REASONING_ENCRYPTED_VALUE"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此事件所属的子代理调用。缺省表示由父 Agent 直接产生。
* `subtype` — [`ReasoningEncryptedValueSubtype`](#reasoningencryptedvaluesubtype)，**必需**。entityId 命名的是哪种实体，这决定该值存储在哪里。
* `entityId` — `string`，**必需**。该值属于什么：根据 subtype 是消息 id 还是工具调用 id。
* `encryptedValue` — `string`，**必需**。提供方的不透明制品。
* `encryptedValueType` — `string`，可选。生产者自己对 encryptedValue 是何种制品的称呼，以便生产者能将其恢复为正确的提供方块。开放字符串：取值由生产者定义，消费者连同值一起存储并返回，不加以解释。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `SubagentStartedEvent`

宣告一次子代理调用已经开始。子代理之后产生的一切都通过携带其 subagentRunId 来归属，因此消费者无需重放流即可对工作进行分组。它仅由 BaseEvent 组合而成，而非 Attributable，因为在这里 subagentRunId 标识子代理，而不是把事件归属给某个子代理；对上层子代理的归属由 parentSubagentRunId 表示。

**字段：**

* `type` — `"SUBAGENT_STARTED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，**必需**。正在宣告的调用。
* `name` — `string`，**必需**。子代理的名称，与 subagentRunId 不同，它可在多次调用间复用。
* `description` — `string`，可选。这个子代理的用途，供消费者显示。
* `parentSubagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。产生此调用的子代理调用，用于嵌套委派。缺省表示由父 Agent 直接产生。
* `parentToolCallId` — `string`，可选。产生此子代理的工具调用，用于将 Agent 作为工具暴露给模型的模式。使消费者无需读取 rawEvent 即可把子代理与调用关联起来。
* `parentMessageId` — `string`，可选。持有产生它的工具调用的消息。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)；被组合的字段列于上方。

### `SubagentFinishedEvent`

结束子代理调用在本次运行中的片段，或因为工作完成，或因为它处于挂起状态、等待外部输入。

**字段：**

* `type` — `"SUBAGENT_FINISHED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，**必需**。正在关闭的调用。
* `result` — 除 `null` 外的任意 JSON 值，可选。子代理的返回值，如果有的话。任意 JSON 值，对应 RUN\_FINISHED.result。
* `outcome` — [`SubagentFinishedOutcome`](#subagentfinishedoutcome)，可选。该片段为何结束。缺省表示成功。挂起的子代理既不是成功也不是失败，这就是为什么明确说明它需要自己的取值，而不是从后续的中断中推断。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)；被组合的字段列于上方。

### `SubagentErrorEvent`

报告一次子代理调用失败。运行可以继续：父 Agent 可以自由处理失败的子代理，这就是为什么它不是 RUN\_ERROR。

**字段：**

* `type` — `"SUBAGENT_ERROR"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，**必需**。失败的调用。
* `message` — `string`，**必需**。出了什么问题，供人阅读。
* `code` — `string`，可选。机器可读的错误码。开放字符串。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseEvent`](#baseevent)；被组合的字段列于上方。

### `Event`

任何 AG-UI 事件。每个成员都是规范性的：没有可选层级，也没有消费者可以拒绝实现的事件。由 type 属性判别。

**成员：**

* [`TextMessageStartEvent`](#textmessagestartevent)
* [`TextMessageContentEvent`](#textmessagecontentevent)
* [`TextMessageEndEvent`](#textmessageendevent)
* [`TextMessageChunkEvent`](#textmessagechunkevent)
* [`ToolCallStartEvent`](#toolcallstartevent)
* [`ToolCallArgsEvent`](#toolcallargsevent)
* [`ToolCallEndEvent`](#toolcallendevent)
* [`ToolCallChunkEvent`](#toolcallchunkevent)
* [`ToolCallResultEvent`](#toolcallresultevent)
* [`StateSnapshotEvent`](#statesnapshotevent)
* [`StateDeltaEvent`](#statedeltaevent)
* [`MessagesSnapshotEvent`](#messagessnapshotevent)
* [`ActivitySnapshotEvent`](#activitysnapshotevent)
* [`ActivityDeltaEvent`](#activitydeltaevent)
* [`RawEvent`](#rawevent)
* [`CustomEvent`](#customevent)
* [`RunStartedEvent`](#runstartedevent)
* [`RunFinishedEvent`](#runfinishedevent)
* [`RunErrorEvent`](#runerrorevent)
* [`StepStartedEvent`](#stepstartedevent)
* [`StepFinishedEvent`](#stepfinishedevent)
* [`ReasoningStartEvent`](#reasoningstartevent)
* [`ReasoningMessageStartEvent`](#reasoningmessagestartevent)
* [`ReasoningMessageContentEvent`](#reasoningmessagecontentevent)
* [`ReasoningMessageEndEvent`](#reasoningmessageendevent)
* [`ReasoningMessageChunkEvent`](#reasoningmessagechunkevent)
* [`ReasoningEndEvent`](#reasoningendevent)
* [`ReasoningEncryptedValueEvent`](#reasoningencryptedvalueevent)
* [`SubagentStartedEvent`](#subagentstartedevent)
* [`SubagentFinishedEvent`](#subagentfinishedevent)
* [`SubagentErrorEvent`](#subagenterrorevent)

由 `type` 判别。

## 消息 {#messages}

消息联合，以及对话历史持有的消息类型。

### `TextMessageRole`

流式文本消息可以承担的角色。不包括 tool，它由 TOOL\_CALL\_RESULT 携带，而不是作为文本流式传输。

**取值：**

`developer` · `system` · `assistant` · `user`

### `DeveloperMessage`

来自应用开发者的指令。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此消息所属的子代理调用。缺省表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识这条消息。
* `role` — `"developer"`，**必需**。消息来自谁。每条消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明制品，由消费者存储并在后续轮次返回。
* `encryptedValueType` — `string`，可选。生产者自己对 encryptedValue 是何种制品的称呼。随它一起存储并返回，消费者从不解释。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。
* `content` — `string`，**必需**。指令。必需：一条没有任何内容的 developer 消息什么也没说。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseMessage`](#basemessage)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `SystemMessage`

来自系统的指令。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此消息所属的子代理调用。缺省表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识这条消息。
* `role` — `"system"`，**必需**。消息来自谁。每条消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明制品，由消费者存储并在后续轮次返回。
* `encryptedValueType` — `string`，可选。生产者自己对 encryptedValue 是何种制品的称呼。随它一起存储并返回，消费者从不解释。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。
* `content` — `string`，**必需**。指令。必需。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseMessage`](#basemessage)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `AssistantMessage`

来自 Agent 的消息。内容是可选的，因为一个轮次可能只由工具调用组成。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此消息所属的子代理调用。缺省表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识这条消息。
* `role` — `"assistant"`，**必需**。消息来自谁。每条消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明制品，由消费者存储并在后续轮次返回。
* `encryptedValueType` — `string`，可选。生产者自己对 encryptedValue 是何种制品的称呼。随它一起存储并返回，消费者从不解释。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。
* `content` — `string`，可选。Agent 说了什么，如果它说了的话。
* `toolCalls` — [`ToolCall`](#toolcall) 数组，可选。本轮所做的工具调用。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseMessage`](#basemessage)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `UserMessage`

来自使用应用的人的消息。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此消息所属的子代理调用。缺省表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识这条消息。
* `role` — `"user"`，**必需**。消息来自谁。每条消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明制品，由消费者存储并在后续轮次返回。
* `encryptedValueType` — `string`，可选。生产者自己对 encryptedValue 是何种制品的称呼。随它一起存储并返回，消费者从不解释。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。
* `content` — `string` | [`ContentPart`](#contentpart) 数组，**必需**。人发送的内容：要么纯文本，要么多模态消息的有序部分列表。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`BaseMessage`](#basemessage)、[`Attributable`](#attributable)；被组合的字段列于上方。

### `ToolMessage`

工具返回的内容，作为会话中的一条消息。它独立存在而不组合 BaseMessage，因为它不携带 name。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此消息所属的子代理调用。缺省表示由父 Agent 直接产生。
* `id` — `string`，**必需**。标识这条消息。
* `role` — `"tool"`，**必需**。固定。在此声明而非继承，因为此消息不组合 BaseMessage。
* `content` — `string` | [`ContentPart`](#contentpart) 数组，**必需**。工具返回的内容：要么纯文本，要么有序的部分列表。返回结构化数据的工具会将其序列化为文本；媒体则作为各自的部分传递。
* `toolCallId` — `string`，**必需**。此消息应答的调用。
* `error` — `string`，可选。工具失败时的原因。与 content 并存而非取代它，因此部分结果能在失败中保留。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明制品。
* `encryptedValueType` — `string`，可选。生产者自己对 encryptedValue 是何种制品的称呼。随它一起存储并返回，消费者从不解释。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`Attributable`](#attributable)；被组合的字段列于上方。

### `ActivityMessage`

不属于对话内容的结构化进度，物化为一条消息，从而在序列中保留其位置。它独立存在而不组合 BaseMessage，因为其内容是对象而不是字符串。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此消息所属的子代理调用。缺省表示由父 Agent 直接产生。
* `id` — `string`，**必需**。标识这条消息。
* `role` — `"activity"`，**必需**。固定。在此声明而非继承，因为此消息不组合 BaseMessage。
* `activityType` — `string`，**必需**。这是什么类型的活动。开放字符串：集合由生产者定义。
* `content` — `object`，按键开放，**必需**。活动的载荷，按键开放。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`Attributable`](#attributable)；被组合的字段列于上方。

### `ReasoningMessage`

Agent 推理的一个段，物化为一条消息。它独立存在而不组合 BaseMessage，因为它不携带 name。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此消息所属的子代理调用。缺省表示由父 Agent 直接产生。
* `id` — `string`，**必需**。标识这条消息。
* `role` — `"reasoning"`，**必需**。固定。在此声明而非继承，因为此消息不组合 BaseMessage。
* `content` — `string`，**必需**。推理文本。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明推理制品。
* `encryptedValueType` — `string`，可选。生产者自己对 encryptedValue 是何种制品的称呼——例如经过脱敏的推理，或对内容的签名。随它一起存储并返回，消费者从不解释。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`Attributable`](#attributable)；被组合的字段列于上方。

### `Message`

会话中的任何消息。由 role 判别。

**成员：**

* [`DeveloperMessage`](#developermessage)
* [`SystemMessage`](#systemmessage)
* [`AssistantMessage`](#assistantmessage)
* [`UserMessage`](#usermessage)
* [`ToolMessage`](#toolmessage)
* [`ActivityMessage`](#activitymessage)
* [`ReasoningMessage`](#reasoningmessage)

由 `role` 判别。

### `Role`

物化消息可以拥有的每一个角色。

**取值：**

`developer` · `system` · `assistant` · `user` · `tool` · `activity` · `reasoning`

## 运行输入 {#run-input}

启动一次运行的请求，以及只有它携带的类型。行为：[运行输入](../basic/run-input/)。

### `TextPart`

一个文本部分。

**字段：**

* `type` — `"text"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此部分。可选，且目前无任何内容读取它：保留它，是为了当 assistant 消息也携带部分时，流式部分能匹配到历史中的对应条目。
* `text` — `string`，**必需**。文本。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此部分的额外信息。与媒体部分一样不受约束。文本搜索命中就在这里携带其来源和标题，而不是由协议建模一个自己的搜索结果部分。

封闭对象：模式会拒绝未在此列出的成员。

### `DataSource`

内联携带的字节。

**字段：**

* `type` — `"data"`，**必需**。判别式。
* `value` — `string`，**必需**。字节，base64 编码。contentEncoding 在 2020-12 中是注解而非约束，因此格式错误的字符串在此仍能通过校验；拒绝它是解码器的职责。编码：`base64`。
* `mimeType` — `string`，**必需**。字节是什么。这里必需，与 URL 来源不同，因为除此之外没有别的东西能告诉消费者如何读取它们。

封闭对象：模式会拒绝未在此列出的成员。

### `UrlSource`

由 URL 引用的字节，由需要它们的人获取。

**字段：**

* `type` — `"url"`，**必需**。判别式。
* `value` — `string`，**必需**。URL。刻意不约束为 URI 格式，这样生产者已在使用的方案不会在此被拒绝。
* `mimeType` — `string`，可选。资源是什么，当生产者知道时。可选，因为响应可以说明。

封闭对象：模式会拒绝未在此列出的成员。

### `FileSource`

已在提供方处的字节，由提供方签发的句柄命名：OpenAI 或 Anthropic 的文件 id、Gemini 文件 URI、只有该提供方能读取的存储 URL。没有字节传输，也不获取任何内容。只有铸造该句柄的提供方才能解析它；无法解析的对端会像丢弃任何无法使用的部分那样丢弃该部分。

**字段：**

* `type` — `"file"`，**必需**。判别式。
* `value` — `string`，**必需**。句柄，完全按提供方签发时的样子。不透明：消费者 MUST NOT 获取它、解析它，或从中读出一个方案。
* `provider` — `string`，可选。谁签发了句柄，当生产者知道时。可选：Agent 已经知道它与哪个提供方通信。存在时，SHOULD 是 TokenUsage.provider 使用的全小写厂商 id（openai、anthropic、google），这样对端在发送前就能判断句柄是否是它能用的。
* `mimeType` — `string`，可选。文件是什么，当生产者知道时。可选，因为持有字节的提供方知道。

封闭对象：模式会拒绝未在此列出的成员。

### `PartSource`

媒体部分的字节来自哪里：内联携带、由 URL 引用，或已在提供方处、位于它签发的句柄之下。

**成员：**

* [`DataSource`](#datasource)
* [`UrlSource`](#urlsource)
* [`FileSource`](#filesource)

由 `type` 判别。

### `ImagePart`

一个图像部分。

**字段：**

* `type` — `"image"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此部分。可选，且目前无任何内容读取它：与文本部分一样保留。
* `source` — [`PartSource`](#partsource)，**必需**。图像来自哪里。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此部分的额外信息。不受约束而非对象：继承自各 SDK，它们将其声明为 unknown 而不是 record；在 README 中列为已知差异，而不是在此解决。

封闭对象：模式会拒绝未在此列出的成员。

### `AudioPart`

一个音频部分。

**字段：**

* `type` — `"audio"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此部分。可选，且目前无任何内容读取它：与文本部分一样保留。
* `source` — [`PartSource`](#partsource)，**必需**。音频来自哪里。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此部分的额外信息。与其它媒体部分一样不受约束。

封闭对象：模式会拒绝未在此列出的成员。

### `VideoPart`

一个视频部分。

**字段：**

* `type` — `"video"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此部分。可选，且目前无任何内容读取它：与文本部分一样保留。
* `source` — [`PartSource`](#partsource)，**必需**。视频来自哪里。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此部分的额外信息。与其它媒体部分一样不受约束。

封闭对象：模式会拒绝未在此列出的成员。

### `DocumentPart`

一个文档部分。

**字段：**

* `type` — `"document"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此部分。可选，且目前无任何内容读取它：与文本部分一样保留。
* `source` — [`PartSource`](#partsource)，**必需**。文档来自哪里。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此部分的额外信息。与其它媒体部分一样不受约束。

封闭对象：模式会拒绝未在此列出的成员。

### `ContentPart`

消息正文的一个部分：人在 user 消息中发送的内容，或工具在 tool 消息中返回的内容。由 type 判别。以其是什么来命名，而不是以方向命名，因为同一个部分既会在 user 消息中进入模型，也会在工具结果中从流里返回。

**成员：**

* [`TextPart`](#textpart)
* [`ImagePart`](#imagepart)
* [`AudioPart`](#audiopart)
* [`VideoPart`](#videopart)
* [`DocumentPart`](#documentpart)

由 `type` 判别。

### `Tool`

Agent 可以调用的工具。

**字段：**

* `name` — `string`，**必需**。工具的名称，Agent 将以此调用它。
* `description` — `string`，**必需**。工具做什么，供 Agent 决定何时使用。
* `parameters` — 除 `null` 外的任意 JSON 值，可选。描述工具参数的 JSON Schema。不透明携带：协议不约束也不校验它。可选，因为三个 SDK 都已如此对待它，而不接受参数的工具没有什么可声明的；对 Agent 而言，缺失的模式与空模式含义相同。
* `metadata` — [`Metadata`](#metadata)，可选。关于工具的额外信息，供将自身渲染或路由信息附加到其上的消费者使用。

封闭对象：模式会拒绝未在此列出的成员。

### `Context`

为本次运行提供给 Agent 的一段具名环境信息，与对话不同。

**字段：**

* `description` — `string`，**必需**。此上下文是什么，供 Agent 解释。
* `value` — `string`，**必需**。上下文本身。

封闭对象：模式会拒绝未在此列出的成员。

### `ResumeEntry`

对一次中断的回答，在从中继续的运行上发送。

**字段：**

* `interruptId` — `string`，**必需**。正在被应答的中断。
* `status` — `"resolved"` | `"cancelled"`，**必需**。中断是被应答还是被放弃。
* `payload` — 除 `null` 外的任意 JSON 值，可选。Agent 所要求并将据此行动的答案。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。关于响应的信封信息，例如签名或路由键，与 payload（答案本身）相对。

封闭对象：模式会拒绝未在此列出的成员。

### `RunAgentInput`

运行 Agent 的请求。也会作为 RUN\_STARTED.input 回显。只有 threadId、runId 和 messages 是必需的：这是各 SDK 已经达成一致的三项，而对于工具和上下文，缺失的键与空数组含义相同，因此要求它们不会捕获任何生产者可能出错的地方。

**字段：**

* `threadId` — `string`，**必需**。此运行所属的会话。
* `runId` — `string`，**必需**。标识此次运行。
* `protocolVersion` — `string`，可选。此消费者所说的协议版本，例如 "1.0"。缺省表示该输入在协议携带版本之前产生——正文中的版本管理规则规定各方如何处理这种情况。它在带内发送而非通过传输发送，因此一次被记录的交换仍能自我描述。
* `parentRunId` — `string`，可选。产生此次运行的运行。
* `state` — [`State`](#state)，但不可为 `null`，可选。运行起始时的状态。
* `messages` — [`Message`](#message) 数组，**必需**。目前为止的对话，按顺序排列。
* `tools` — [`Tool`](#tool) 数组，可选。Agent 可以调用的工具。缺省表示没有。
* `context` — [`Context`](#context) 数组，可选。为本次运行提供的环境信息。缺省表示没有。
* `forwardedProps` — 除 `null` 外的任意 JSON 值，可选。原样传递给 Agent 的应用特定值。任意 JSON 值。
* `resume` — [`ResumeEntry`](#resumeentry) 数组，可选。对结束上一次运行的那些中断的回答，当本次运行从其中继续时。

封闭对象：模式会拒绝未在此列出的成员。

## 结果与中断 {#outcomes-and-interrupts}

运行和子代理如何报告结束，以及被中断的运行在等待什么。行为：[中断与恢复](../basic/patterns/interrupt-resume/)。

### `RunFinishedSuccessOutcome`

运行已完成。等同于缺失 outcome。像其它每个对象一样封闭，这也使它无法携带挂起兄弟的 interrupts——一个仍有待处理中断的成功会是矛盾，而不是扩展。已完成的运行仍可能留下前端工具调用供应用应答；pendingToolCallIds 命名它们。

**字段：**

* `type` — `"success"`，**必需**。判别式。
* `pendingToolCallIds` — `string` 数组，可选。此运行启动并留下未应答的工具调用——运行中没有 TOOL\_CALL\_RESULT——供应用在下一输入的 messages 中应答，按它们发生的顺序。缺省或为空表示生产者未命名任何一项，消费者从流中推导该列表；否则它就是该列表，且与流一致。放在 success outcome 上而不是事件上，因为停在某个前端工具调用上的运行就是已完成的运行：应用是否继续该会话是它自己的决定，因此生产者只报告它所知道的，不多报。每一项：工具调用 id，如 TOOL\_CALL\_START 所携带。

封闭对象：模式会拒绝未在此列出的成员。

### `Interrupt`

运行在继续之前需要从外部获得的东西，例如批准或缺失的值。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此中断所属的子代理调用。缺省表示由父 Agent 直接产生。
* `id` — `string`，**必需**。标识中断。恢复条目通过此 id 应答它。
* `reason` — `string`，**必需**。运行为何停止。开放字符串而非枚举：协议不试图对 Agent 可能需要输入的每一种原因进行分类。
* `message` — `string`，可选。面向应答者的可读提示。
* `toolCallId` — `string`，可选。此中断涉及的工具调用，当它是工具批准时。
* `responseSchema` — `object`，按键开放，可选。描述此中断所期望答案的 JSON Schema，使消费者能为其构建表单。不透明携带：协议不约束也不校验它。限制为对象，因为 TypeScript 和 Python 都如此声明；.NET 将其视为任意 JSON，而委托此模式的那张工单把它列在任意 JSON 字段之中。遵循那两个约束它的语言，可以避免模式接受参考客户端会拒绝的文档，代价是拒绝 JSON Schema 同样允许的布尔模式——用于“任意答案”的裸 `true`。记为已知差异，而非已解决。
* `expiresAt` — `string`，可选。中断何时不再可应答。刻意不加约束，而不是使用 date-time 格式，因为生产者们对表示方式已经存在分歧，在此收紧会拒绝今天可用的流。文档化的约定是 ISO 8601，比较此值的消费者会将其解析为日期，因此不是日期的值会让该中断看起来永不过期。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此中断的额外信息。

封闭对象：模式会拒绝未在此列出的成员。

组合了 [`Attributable`](#attributable)；被组合的字段列于上方。

### `RunFinishedInterruptOutcome`

运行已暂停，等待它之外的某些东西。恢复意味着启动一次新的运行，其 resume 条目应答这些中断。

**字段：**

* `type` — `"interrupt"`，**必需**。判别式。
* `interrupts` — [`Interrupt`](#interrupt) 数组（最小 1），**必需**。运行在等待什么。至少一个：没有任何可应答内容的中断 outcome 会让消费者无事可做。

封闭对象：模式会拒绝未在此列出的成员。

### `RunFinishedCancelledOutcome`

运行在完成之前被运行它的人停止，且并未失败。既不是成功也不是中断：没有产生任何结果，也没有在等待什么，因此该会话上的下一次运行是普通的新运行，而不是恢复。像其兄弟一样封闭：被取消的运行没有中断可携带。在 1.0 之前就命名在模式中，因为消费者无法识别的 outcome 会被剥离并读作成功——后来添加的取消会让每个 1.0 消费者都将其读作已完成的运行。

**字段：**

* `type` — `"cancelled"`，**必需**。判别式。

封闭对象：模式会拒绝未在此列出的成员。

### `RunFinishedOutcome`

运行为何结束。

**成员：**

* [`RunFinishedSuccessOutcome`](#runfinishedsuccessoutcome)
* [`RunFinishedInterruptOutcome`](#runfinishedinterruptoutcome)
* [`RunFinishedCancelledOutcome`](#runfinishedcancelledoutcome)

由 `type` 判别。

### `SubagentFinishedSuccessOutcome`

子代理完成了它的工作。等同于缺失 outcome。

**字段：**

* `type` — `"success"`，**必需**。判别式。

封闭对象：模式会拒绝未在此列出的成员。

### `SubagentFinishedSuspendedOutcome`

子代理暂停，等待外部输入。对本次流是终止的，但对子代理不是：一旦中断被应答，后续运行可以继续同一次调用。

**字段：**

* `type` — `"suspended"`，**必需**。判别式。
* `interruptIds` — `string` 数组，可选。此子代理自己引发的运行级中断。可以为空或缺省：因为其后代被中断而挂起的子代理不拥有自己的中断。每一项：一个 Interrupt.id。

封闭对象：模式会拒绝未在此列出的成员。

### `SubagentFinishedOutcome`

子代理在运行中的片段为何结束。向下镜像 RunFinishedOutcome 一层。

**成员：**

* [`SubagentFinishedSuccessOutcome`](#subagentfinishedsuccessoutcome)
* [`SubagentFinishedSuspendedOutcome`](#subagentfinishedsuspendedoutcome)

由 `type` 判别。

## 通用类型 {#common-types}

上述各节共享的一切。

### `Metadata`

附加到事件、消息、工具调用、工具、中断或恢复条目的额外信息。按键开放：键下允许任意 JSON 值，包括 null，因为那里的 null 是有意义的数据。对象本身可以缺失，但存在时永不为 null。键 ag-ui 保留给协议自身使用；保留是按约定进行的，因为校验某个键的值形态会与按键开放相矛盾。

**类型：** `object`，按键开放

### `SubagentRunId`

一次子代理调用的不透明句柄，而不是子代理定义的可复用名称：同一子代理的两次调用携带两个不同的值。命名方式向下镜像 runId 一层，正如子代理的 name 镜像 agentId。

**类型：** `string`

### `State`

Agent 状态。任意 JSON 值：协议携带状态而不解释它，因此对象、数组、字符串和数字都有效。

**类型：** 任意 JSON 值

### `JsonPointer`

由 RFC 6901 定义的 JSON Pointer。要么是空字符串，表示整个文档；要么是一系列以斜杠为前缀的引用令牌，其中波浪号转义为 \~0，斜杠转义为 \~1。没有前导斜杠的值，或波浪号后跟 0 或 1 以外任何字符的值，都不是 JSON Pointer。

**类型：** `string`，匹配 `^(/([^/~]|~[01])*)*$`

### `AddOperation`

在 path 处插入 value。RFC 6902 第 4.1 节。

**字段：**

* `op` — `"add"`，**必需**。add 操作的判别式。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。在哪里插入值。
* `value` — 任意 JSON 值，**必需**。要插入的值。任意 JSON 值，包括 null，它是合法的可添加内容。

开放对象：超出这些的成员是协议允许的，且永远不会被剥离。

### `RemoveOperation`

移除 path 处的值。RFC 6902 第 4.2 节。

**字段：**

* `op` — `"remove"`，**必需**。remove 操作的判别式。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。要移除什么。

开放对象：超出这些的成员是协议允许的，且永远不会被剥离。

### `ReplaceOperation`

替换 path 处的值。RFC 6902 第 4.3 节。

**字段：**

* `op` — `"replace"`，**必需**。replace 操作的判别式。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。要替换什么。
* `value` — 任意 JSON 值，**必需**。替换值。任意 JSON 值，包括 null。

开放对象：超出这些的成员是协议允许的，且永远不会被剥离。

### `MoveOperation`

把 from 处的值移动到 path。RFC 6902 第 4.4 节。

**字段：**

* `op` — `"move"`，**必需**。move 操作的判别式。
* `from` — [`JsonPointer`](#jsonpointer)，**必需**。值从何处移出。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。值移动到何处。

开放对象：超出这些的成员是协议允许的，且永远不会被剥离。

### `CopyOperation`

把 from 处的值复制到 path。RFC 6902 第 4.5 节。

**字段：**

* `op` — `"copy"`，**必需**。copy 操作的判别式。
* `from` — [`JsonPointer`](#jsonpointer)，**必需**。值从何处复制。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。值复制到何处。

开放对象：超出这些的成员是协议允许的，且永远不会被剥离。

### `TestOperation`

断言 path 处的值等于 value。RFC 6902 第 4.6 节。

**字段：**

* `op` — `"test"`，**必需**。test 操作的判别式。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。要比较什么。
* `value` — 任意 JSON 值，**必需**。目标必须相等的值。任意 JSON 值，包括 null。

开放对象：超出这些的成员是协议允许的，且永远不会被剥离。

### `JsonPatchOperation`

单个 RFC 6902 操作。必须恰好有一种操作形态匹配，由 op 判别。与协议自己的对象不同，这些操作是开放的：RFC 6902 第 4 节要求忽略操作未定义的成员而不是拒绝它们，因此一个携带遗留 value 的 remove 是有效补丁。RFC 有两条规则是值之间的关系而非形态，因此没有静态模式能表达它们，这里也都不检查：move 的 from 是其 path 的严格前缀（第 4.4 节），以及任何指针在目标文档中无法解析的操作。两者都由应用者拒绝。

**成员：**

* [`AddOperation`](#addoperation)
* [`RemoveOperation`](#removeoperation)
* [`ReplaceOperation`](#replaceoperation)
* [`MoveOperation`](#moveoperation)
* [`CopyOperation`](#copyoperation)
* [`TestOperation`](#testoperation)

由 `op` 判别。

### `JsonPatch`

由 RFC 6902 定义的 JSON Patch 文档，被 STATE\_DELTA.delta 和 ACTIVITY\_DELTA.patch 引用：应用到目标文档的有序操作序列。空数组是有效的无操作补丁。这些操作是否真的能应用到它们所针对的文档，是 RFC 6902 留给应用者的运行时问题；此处的结构有效性对此不作任何说明。

**类型：** [`JsonPatchOperation`](#jsonpatchoperation) 数组

### `FunctionCall`

工具调用的名称和参数。

**字段：**

* `name` — `string`，**必需**。正在调用哪个工具。
* `arguments` — `string`，**必需**。作为 JSON 字符串的参数，而不是解析后的 JSON。按原样保留，因为模型可能发出不是有效 JSON 的参数，在协议边界处丢失它们会让必须处理该故障的消费者看不到问题。

封闭对象：模式会拒绝未在此列出的成员。

### `ToolCall`

assistant 消息所做的一次调用。它自身不携带子代理归属，而继承其所在消息的归属，因为多个调用可以共享同一个父级。

**字段：**

* `id` — `string`，**必需**。标识这次调用。应答的 tool 消息将此值作为其 toolCallId 携带。
* `type` — `"function"`，**必需**。协议建模的唯一一种调用。
* `function` — [`FunctionCall`](#functioncall)，**必需**。正在调用什么，以及用什么调用。
* `encryptedValue` — `string`，可选。属于此调用的提供方不透明制品。
* `encryptedValueType` — `string`，可选。生产者自己对 encryptedValue 是何种制品的称呼。随它一起存储并返回，消费者从不解释。
* `metadata` — [`Metadata`](#metadata)，可选。关于此调用的额外信息。在此携带而不是折叠进所在消息，因为多个调用可以共享一个父级，合并它们会使结果依赖它们的顺序。

封闭对象：模式会拒绝未在此列出的成员。

### `TokenUsage`

一个提供方和模型的 token 计数，按协议自己的记账方式：每个计数要么是总计，要么是总计的具名部分，因此来自不同提供方的条目相加不会重复计数。inputTokens 和 outputTokens 是总计；reasoningTokens、cachedInputTokens 和 cacheWriteInputTokens 是它们的一部分，绝不是对它们的追加；totalTokens 是两个总计之和。每个字段都是标签或数字——没有任何承载内容或标识性的东西，没有提示、补全、消息，也没有 thread、run 和 user 标识符。

**字段：**

* `provider` — `string`，可选。哪个提供方处理了请求。
* `model` — `string`，可选。哪个模型处理了请求。
* `inputTokens` — `integer`（最小 0，最大 9007199254740991），可选。此次调用被计费的每一个提示 token：从提供方缓存读取的 token、写入缓存的 token，以及音频或其他非文本输入，都计入这里。cachedInputTokens 和 cacheWriteInputTokens 分解这个数字，绝不被加到它上面——如果一个提供方在较小的输入计数旁报告其缓存计数，生产者会在条目离开之前把它们加进去。像 timestamp 一样受限，原因也相同：超过 JSON 安全整数范围的计数无法往返，消费者会静默读到与生产者写入不同的数字。
* `outputTokens` — `integer`（最小 0，最大 9007199254740991），可选。每一个生成的 token，在提供方加以区分时包括推理。reasoningTokens 分解这个数字，绝不被加到它上面——在较小的补全计数旁报告推理 token 的提供方，其推理 token 由生产者加进去。
* `totalTokens` — `integer`（最小 0，最大 9007199254740991），可选。按上述记账方式，inputTokens 加 outputTokens。生产者 MAY 计算它，而不是复制提供方的总计；只有当提供方的总计以相同方式计数时才复制它，这样消费者可以把此字段读作另外两个字段之和。
* `reasoningTokens` — `integer`（最小 0，最大 9007199254740991），可选。花在推理上的输出 token，在提供方加以区分时。是 outputTokens 的一部分，而不是对其的追加。
* `cachedInputTokens` — `integer`（最小 0，最大 9007199254740991），可选。从提供方缓存读取的输入 token。是 inputTokens 的一部分，而不是对其的追加，且与 cacheWriteInputTokens 不相交。
* `cacheWriteInputTokens` — `integer`（最小 0，最大 9007199254740991），可选。此次调用写入提供方缓存的输入 token，在提供方加以区分时。是 inputTokens 的一部分，而不是对其的追加，且与 cachedInputTokens 不相交。它有独立字段，因为提供方对缓存写入与缓存读取的定价不同，计算成本的消费者不能没有它。

封闭对象：模式会拒绝未在此列出的成员。

### `ReasoningEncryptedValueSubtype`

REASONING\_ENCRYPTED\_VALUE 属于一条消息还是一次工具调用。

**取值：**

`tool-call` · `message`

### `SubagentInfo`

描述一个可由父 Agent 调用的子代理。

**字段：**

* `name` — `string`，**必需**。子代理的唯一名称或标识符。
* `description` — `string`，可选。此子代理擅长什么。帮助客户端构建 Agent 选择 UI。

封闭对象：模式会拒绝未在此列出的成员。

### `IdentityCapabilities`

关于 Agent 的基本元数据。对发现类 UI、Agent 市场以及调试有用。当你希望客户端显示 Agent 信息，或当有多个 Agent 可用、用户需要选择其一时，设置这些内容。

**字段：**

* `name` — `string`，可选。在 UI 和 Agent 选择器中显示的可读名称。
* `type` — `string`，可选。驱动此 Agent 的框架或平台（例如 "langgraph"、"mastra"、"crewai"）。
* `description` — `string`，可选。此 Agent 做什么——帮助用户和路由逻辑决定何时使用它。
* `version` — `string`，可选。Agent 的语义版本（例如 "1.2.0"）。对兼容性检查有用。
* `provider` — `string`，可选。维护此 Agent 的组织或团队。
* `documentationUrl` — `string`，可选。指向 Agent 文档或主页的 URL。
* `metadata` — [`Metadata`](#metadata)，可选。用于集成特定身份信息的任意键值对。

封闭对象：模式会拒绝未在此列出的成员。

### `TransportCapabilities`

声明 Agent 支持哪些传输机制。客户端用它选择最佳连接策略。只为你 Agent 实际处理的传输把标志设为 true——不支持的应省略或设为 false。

**字段：**

* `streaming` — `boolean`，可选。若 Agent 通过 SSE 流式返回响应，设为 true。大多数 Agent 会启用此项。
* `websocket` — `boolean`，可选。若 Agent 接受持久 WebSocket 连接，设为 true。
* `httpBinary` — `boolean`，可选。若 Agent 支持 AG-UI 二进制协议（HTTP 上的 protobuf），设为 true。
* `pushNotifications` — `boolean`，可选。若 Agent 能在运行结束后通过 webhook 发送异步更新，设为 true。
* `resumable` — `boolean`，可选。若 Agent 支持通过序列号恢复被中断的流，设为 true。

封闭对象：模式会拒绝未在此列出的成员。

### `ToolsCapabilities`

工具调用能力。区分 Agent 自身提供的工具（列在 items 中）与客户端在运行时通过 RunAgentInput.tools 传入的工具。当你的 Agent 能调用函数、搜索网络、执行代码等时，启用此项。

**字段：**

* `supported` — `boolean`，可选。若 Agent 能进行工具调用，设为 true。设为 false 可显式表示即使 items 存在，工具调用也已禁用。
* `items` — [`Tool`](#tool) 数组，可选。此 Agent 自己提供的工具（完整的 JSON Schema 定义）。它们与通过 RunAgentInput.tools 传入的客户端提供工具不同。
* `parallelCalls` — `boolean`，可选。若 Agent 能在单个步骤内并发调用多个工具，设为 true。
* `clientProvided` — `boolean`，可选。若 Agent 接受并使用客户端在运行时提供的工具，设为 true。

封闭对象：模式会拒绝未在此列出的成员。

### `OutputCapabilities`

输出格式支持。当你的 Agent 能返回符合 JSON schema 的响应时，启用 structuredOutput，这对程序化消费很有用。

**字段：**

* `structuredOutput` — `boolean`，可选。若 Agent 能生成匹配所提供 schema 的结构化 JSON 输出，设为 true。
* `supportedMimeTypes` — `string` 数组，可选。Agent 能生成的 MIME 类型（例如 \["text/plain", "application/json"]）。若 Agent 仅生成纯文本，则省略。

封闭对象：模式会拒绝未在此列出的成员。

### `StateCapabilities`

状态与内存管理能力。这些告诉客户端 Agent 如何处理共享状态，以及对话上下文是否跨运行持久存在。

**字段：**

* `snapshots` — `boolean`，可选。若 Agent 发出 STATE\_SNAPSHOT 事件（完整状态替换），设为 true。
* `deltas` — `boolean`，可选。若 Agent 发出 STATE\_DELTA 事件（JSON Patch 增量更新），设为 true。
* `memory` — `boolean`，可选。若 Agent 具有超出当前会话的长期记忆（例如向量存储、知识库或跨会话召回），设为 true。
* `persistentState` — `boolean`，可选。若状态在同一会话的多次运行之间保留，设为 true。为 false 时，状态在每次运行时重置。

封闭对象：模式会拒绝未在此列出的成员。

### `MultiAgentCapabilities`

多 Agent 协调能力。当你的 Agent 能编排或将工作移交给其他 Agent 时，启用这些。

**字段：**

* `supported` — `boolean`，可选。若 Agent 参与任何形式的多 Agent 协调，设为 true。
* `delegation` — `boolean`，可选。若 Agent 能把子任务委派给其他 Agent 并保留控制权，设为 true。
* `handoffs` — `boolean`，可选。若 Agent 能把对话完全转移给另一个 Agent，设为 true。
* `subagents` — [`SubagentInfo`](#subagentinfo) 数组，可选。此 Agent 可以调用的子代理列表。帮助客户端构建 Agent 选择 UI。

封闭对象：模式会拒绝未在此列出的成员。

### `ReasoningCapabilities`

推理与思考能力。当你的 Agent 暴露其内部思考过程（例如思维链、扩展思考）时，启用这些。

**字段：**

* `supported` — `boolean`，可选。若 Agent 产生对客户端可见的推理/思考 token，设为 true。
* `streaming` — `boolean`，可选。若推理 token 以增量方式流式传输（而非一次性全部返回），设为 true。
* `encrypted` — `boolean`，可选。若推理内容已加密（零数据保留模式），设为 true。客户端应预期不透明的 encryptedValue 字段，而不是可读内容。

封闭对象：模式会拒绝未在此列出的成员。

### `MultimodalInputCapabilities`

Agent 可作为输入接受的模态。客户端用它显示或隐藏文件上传按钮、录音器、图片选择器等。

**字段：**

* `image` — `boolean`，可选。若 Agent 能处理图像输入（例如截图、照片），设为 true。
* `audio` — `boolean`，可选。若 Agent 能处理音频输入（语音、录音），设为 true。
* `video` — `boolean`，可选。若 Agent 能处理视频输入，设为 true。
* `pdf` — `boolean`，可选。若 Agent 能处理 PDF 文档，设为 true。
* `file` — `boolean`，可选。若 Agent 能处理任意文件上传：即 image、audio、video 和 document 部分未覆盖的那类文件，设为 true。它不说明文件如何到达；部分的来源（内联、URL 或提供方句柄）是另一个问题。

封闭对象：模式会拒绝未在此列出的成员。

### `MultimodalOutputCapabilities`

Agent 可作为输出产生的模态。客户端用它预判 Agent 响应中的富内容。

**字段：**

* `image` — `boolean`，可选。若 Agent 能在响应中生成图像，设为 true。
* `audio` — `boolean`，可选。若 Agent 能产生音频输出（文本转语音、音频文件），设为 true。

封闭对象：模式会拒绝未在此列出的成员。

### `MultimodalCapabilities`

多模态输入与输出支持。组织为 input 和 output 两个子对象，使客户端能独立查询 Agent 接受什么与产生什么。

**字段：**

* `input` — [`MultimodalInputCapabilities`](#multimodalinputcapabilities)，可选。Agent 可作为输入接受的模态（图像、音频、视频、PDF、文件）。
* `output` — [`MultimodalOutputCapabilities`](#multimodaloutputcapabilities)，可选。Agent 可作为输出产生的模态（图像、音频）。

封闭对象：模式会拒绝未在此列出的成员。

### `ExecutionCapabilities`

执行控制与限制。声明这些，以便客户端对 Agent 运行可能持续多久或进行多少步骤建立预期。

**字段：**

* `codeExecution` — `boolean`，可选。若 Agent 能在运行期间执行代码（例如 Python、JavaScript），设为 true。
* `sandboxed` — `boolean`，可选。若代码执行发生在沙箱或隔离环境中，设为 true。仅当 codeExecution 为 true 时有意义。
* `maxIterations` — `integer`（最小 0，最大 9007199254740991），可选。Agent 每次运行将执行的最大工具调用/推理迭代次数。帮助客户端显示进度或设置超时预期。
* `maxExecutionTime` — `integer`（最小 0，最大 9007199254740991），可选。Agent 在超时前将运行的最长墙钟时间（以毫秒计）。

封闭对象：模式会拒绝未在此列出的成员。

### `HumanInTheLoopCapabilities`

人在回路交互支持。当你的 Agent 能暂停执行以请求人工输入、批准或反馈后再继续时，启用这些。

**字段：**

* `supported` — `boolean`，可选。若 Agent 支持任何形式的人在回路交互，设为 true。
* `approvals` — `boolean`，可选。若 Agent 能暂停并在执行敏感操作（例如发送邮件、删除数据）前请求明确批准，设为 true。
* `interventions` — `boolean`，可选。若 Agent 允许人在执行中途介入并修改其计划，设为 true。
* `feedback` — `boolean`，可选。若 Agent 能吸收用户反馈（点赞/点踩、纠正）以在当前会话内改进其行为，设为 true。
* `interrupts` — `boolean`，可选。若 Agent 参与 AG-UI 中断协议：它以携带 interrupt outcome 的 RUN\_FINISHED 结束运行，并在 RunAgentInput.resume 中接受答案返回，设为 true。
* `approveWithEdits` — `boolean`，可选。若工具调用中断在 resume 载荷中接受 editedArgs，设为 true。仅当 interrupts 为 true 时有意义。

封闭对象：模式会拒绝未在此列出的成员。

### `AgentCapabilities`

Agent 当前能力的类型化、分类快照。所有字段都是可选的——Agent 只声明它支持的内容。省略的字段意味着该能力未被声明（未知），而不是不受支持。custom 字段是逃生舱，用于不适合标准分类的集成特定能力。

**字段：**

* `identity` — [`IdentityCapabilities`](#identitycapabilities)，可选。Agent 身份与元数据。
* `transport` — [`TransportCapabilities`](#transportcapabilities)，可选。支持的传输机制（SSE、WebSocket、二进制等）。
* `tools` — [`ToolsCapabilities`](#toolscapabilities)，可选。Agent 提供的工具与工具调用配置。
* `output` — [`OutputCapabilities`](#outputcapabilities)，可选。输出格式支持（结构化输出、MIME 类型）。
* `state` — [`StateCapabilities`](#statecapabilities)，可选。状态与内存管理（快照、增量、持久化）。
* `multiAgent` — [`MultiAgentCapabilities`](#multiagentcapabilities)，可选。多 Agent 协调（委派、移交、子代理）。
* `reasoning` — [`ReasoningCapabilities`](#reasoningcapabilities)，可选。推理与思考支持（思维链、加密思考）。
* `multimodal` — [`MultimodalCapabilities`](#multimodalcapabilities)，可选。多模态输入/输出支持（图像、音频、视频、文件）。
* `execution` — [`ExecutionCapabilities`](#executioncapabilities)，可选。执行控制与限制（代码执行、超时、迭代上限）。
* `humanInTheLoop` — [`HumanInTheLoopCapabilities`](#humanintheloopcapabilities)，可选。人在回路支持（批准、介入、反馈）。
* `custom` — `object`，按键开放，可选。标准分类未覆盖的集成特定能力。按键开放：键下允许任意 JSON 值，因为上述分类无法预知某个集成会声明什么。

封闭对象：模式会拒绝未在此列出的成员。

## 混入 {#mixins}

共享字段集，展平到每个组合它们的定义中。它们在模式中作为具名定义存在，使其文档只写一次；任何线上对象都不会只是一个混入。

### `Attributable`

组合进一切可以属于子代理工作的东西：描述内容或进度的事件、消息类型，以及每个中断。运行范围的事件省略它——RUN\_STARTED、RUN\_FINISHED 和 RUN\_ERROR 描述运行本身，MESSAGES\_SNAPSHOT 是会话范围的，因此它们都不能属于单个子代理。工具调用也省略它，并继承其所在消息的归属。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此内容所属的子代理调用。缺省表示由父 Agent 直接产生。

### `BaseEvent`

每个事件无论类型都携带的字段。组合进每个事件定义而不是重复，这样此处的改动会一次到达每个事件。

**字段：**

* `type` — [`EventType`](#eventtype)，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限定在 JSON 数字往返后仍能保持的范围内，因此消费者读到的值就是生产者写入的值。刻意不是浮点数。此处不约束单位，因为从未有过规范性说明；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，选择其他单位的生产者即便能通过校验，也会被消费者误读。协议中没有任何内容用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。这个事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。

### `BaseMessage`

developer、system、assistant 和 user 消息共享的字段。刻意排除 content，因为 user 消息的 content 可能是数组，而其他的是字符串，此处的组合是交集而不是覆盖：一个将 content 约束为字符串的基类会使数组内容无效。tool、activity 和 reasoning 消息不组合它，因为它们不携带 name。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此消息所属的子代理调用。缺省表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识这条消息。
* `role` — `string`，**必需**。消息来自谁。每条消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明制品，由消费者存储并在后续轮次返回。
* `encryptedValueType` — `string`，可选。生产者自己对 encryptedValue 是何种制品的称呼。随它一起存储并返回，消费者从不解释。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/schema)
