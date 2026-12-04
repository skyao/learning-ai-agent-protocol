---
title: "模式参考"
linkTitle: "模式参考"
weight: 270
date: 2026-12-02
description: >
  1.0 模式的每一个定义，每个定义一个锚点——由生成而来，请勿编辑
---

本页由位于 [`/spec/1.0/schema.json`](https://docs.ag-ui.com/spec/1.0/schema.json) 的机器可读模式生成——那是结构的真相来源——因此散文规范可以链接某个定义，而不必重述它。请勿手工编辑本页：修改模式并重新生成。

每个定义的锚点就是它的小写名称。

## 事件 {#events}

事件联合、它的判别式，以及每一个事件。它们字段来源的 mixin 列在 [Mixin](#mixins) 下。

### `EventType`

每个事件携带的判别式。

**值：**

`TEXT_MESSAGE_START` · `TEXT_MESSAGE_CONTENT` · `TEXT_MESSAGE_END` · `TEXT_MESSAGE_CHUNK` · `TOOL_CALL_START` · `TOOL_CALL_ARGS` · `TOOL_CALL_END` · `TOOL_CALL_CHUNK` · `TOOL_CALL_RESULT` · `STATE_SNAPSHOT` · `STATE_DELTA` · `MESSAGES_SNAPSHOT` · `ACTIVITY_SNAPSHOT` · `ACTIVITY_DELTA` · `RAW` · `CUSTOM` · `RUN_STARTED` · `RUN_FINISHED` · `RUN_ERROR` · `STEP_STARTED` · `STEP_FINISHED` · `REASONING_START` · `REASONING_MESSAGE_START` · `REASONING_MESSAGE_CONTENT` · `REASONING_MESSAGE_END` · `REASONING_MESSAGE_CHUNK` · `REASONING_END` · `REASONING_ENCRYPTED_VALUE` · `SUBAGENT_STARTED` · `SUBAGENT_FINISHED` · `SUBAGENT_ERROR`

### `TextMessageStartEvent`

开启一条流式文本消息。内容以 TEXT\_MESSAGE\_CONTENT 事件到达，消息以 TEXT\_MESSAGE\_END 关闭。

**字段：**

* `type` — `"TEXT_MESSAGE_START"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。标识此流所构建的消息，并把后续的内容事件和结束事件与它关联起来。
* `role` — [`TextMessageRole`](#textmessagerole)，可选。消息来自谁。角色缺失表示 assistant；这一含义是规范性的，并在散文规范中陈述，因为校验器把默认值当作文档而非行为。默认：`"assistant"`。
* `name` — `string`，可选。作者的可选显示名称，用于区分同一角色下多个参与者的提供方。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `TextMessageContentEvent`

向流式文本消息追加一个片段。

**字段：**

* `type` — `"TEXT_MESSAGE_CONTENT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。此片段所属的消息。
* `delta` — `string`，**必需**。要追加的片段。可以是空字符串：提供方会在工具调用尚在决定期间发出空增量作为保活，拒绝它们会杀死本来正常运行的运行。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `TextMessageEndEvent`

关闭一条流式文本消息。

**字段：**

* `type` — `"TEXT_MESSAGE_END"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在关闭的消息。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `TextMessageChunkEvent`

一种简写，代替开始、内容和结束的序列，供无法预先知道消息从何处开始的生产者使用。每个字段都是可选的，因为延续分块会省略未改变的内容；一个没有任何字段的分块继续的是哪条消息，是散文规范回答的序列问题。

**字段：**

* `type` — `"TEXT_MESSAGE_CHUNK"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，可选。此分块所属的消息。缺失则延续已经打开的消息。
* `role` — [`TextMessageRole`](#textmessagerole)，可选。消息来自谁，仅在打开它的分块上出现。
* `delta` — `string`，可选。要追加的片段。可以是空字符串。
* `name` — `string`，可选。作者的可选显示名称。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ToolCallStartEvent`

开启一次工具调用。参数以 TOOL\_CALL\_ARGS 事件到达，调用以 TOOL\_CALL\_END 关闭。

**字段：**

* `type` — `"TOOL_CALL_START"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `toolCallId` — `string`，**必需**。标识此次调用，并把后续的参数、结束和结果事件与它关联起来。
* `toolCallName` — `string`，**必需**。正在调用哪个工具。
* `parentMessageId` — `string`，可选。持有此次调用的 assistant 消息。缺失表示生产者未将其归属到任何消息。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ToolCallArgsEvent`

追加工具调用参数的一个片段。

**字段：**

* `type` — `"TOOL_CALL_ARGS"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `toolCallId` — `string`，**必需**。这些参数所属的调用。
* `delta` — `string`，**必需**。参数的一个片段，拼接起来构成该调用的参数字文本——惯例上是一个 JSON 文档，尽管协议不校验它（见 FunctionCall.arguments）。刻意使用字符串而非解析后的 JSON：片段本身不是文档。可以是空字符串。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ToolCallEndEvent`

关闭一次工具调用，意味着其参数已经完整。

**字段：**

* `type` — `"TOOL_CALL_END"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `toolCallId` — `string`，**必需**。正在关闭的调用。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ToolCallChunkEvent`

一种简写，代替一次工具调用的开始、参数和结束序列。每个字段都是可选的，原因与 TEXT\_MESSAGE\_CHUNK 相同。

**字段：**

* `type` — `"TOOL_CALL_CHUNK"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `toolCallId` — `string`，可选。此分块所属的调用。缺失则延续已经打开的调用。
* `toolCallName` — `string`，可选。正在调用哪个工具，仅在打开它的分块上出现。
* `parentMessageId` — `string`，可选。持有此次调用的 assistant 消息。
* `delta` — `string`，可选。参数的一个片段。可以是空字符串。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ToolCallResultEvent`

携带工具返回的内容。它会铸造一条 tool 消息，而不是向已有消息追加，这就是它拥有自己的 messageId 的原因。

**字段：**

* `type` — `"TOOL_CALL_RESULT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。此结果将成为的 tool 消息。
* `toolCallId` — `string`，**必需**。正在被应答的调用。
* `content` — `string` | [`ContentPart`](#contentpart) 数组，**必需**。工具返回的内容：要么是纯文本，要么是有序的分部列表，与此事件铸造的 tool 消息上的完全一致。返回结构化数据的工具会把它序列化为文本；媒体则作为各自的分部传输。
* `role` — `"tool"`，可选。仅为与其铸造的消息保持对称而存在；值固定，因此生产者可以省略。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `StateSnapshotEvent`

整体替换 Agent 状态。在增量无法表达变更时发送，或用于重新同步消费者。

**字段：**

* `type` — `"STATE_SNAPSHOT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `snapshot` — [`State`](#state)，**必需**。完整的新状态。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `StateDeltaEvent`

以增量方式更改 Agent 状态。

**字段：**

* `type` — `"STATE_DELTA"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `delta` — [`JsonPatch`](#jsonpatch)，**必需**。变更，作为针对当前状态的 RFC 6902 补丁。此处的结构有效性并不意味着补丁可应用：一个格式良好的操作可能指向不存在的路径，这由 RFC 6902 留给应用者处理。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `MessagesSnapshotEvent`

生产者拥有的完整消息集合，按顺序排列。它是会话范围的，而非简单的覆盖：消费者可能保留一些生产者并不跟踪的自己的消息，因此快照如何与这些消息协调是行为性的，属于散文规范。由于是会话范围的，它不可能属于单个子代理，因此不携带归属；但它确实通过消息本身确立了其中每条消息归哪个子代理所有。

**字段：**

* `type` — `"MESSAGES_SNAPSHOT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `messages` — [`Message`](#message) 数组，**必需**。生产者正在声明的消息，按顺序排列。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)；组合的字段已在上方列出。

### `ActivitySnapshotEvent`

报告不属于对话内容的结构化进度，例如 UI 渲染为自己部件的某个步骤。

**字段：**

* `type` — `"ACTIVITY_SNAPSHOT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。此事件所描述的活动消息。
* `activityType` — `string`，**必需**。这是哪种活动。一个开放字符串：集合由生产者定义，而非协议。
* `content` — `object`，按键开放，**必需**。活动的负载，按键开放。
* `replace` — `boolean`，可选。此快照是否覆盖活动的现有内容。缺失表示会覆盖，这一含义是规范性的；只有显式的 false 才要求消费者保留已有内容。它并不要求合并——ACTIVITY\_DELTA 才是增量更改内容的方式。消费者如何处理非覆盖式快照是行为性的，属于散文规范。默认：`true`。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ActivityDeltaEvent`

以增量方式更改活动消息的内容。

**字段：**

* `type` — `"ACTIVITY_DELTA"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在被更改的活动消息。
* `activityType` — `string`，**必需**。这是哪种活动。
* `patch` — [`JsonPatch`](#jsonpatch)，**必需**。变更，作为针对活动内容的 RFC 6902 补丁。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `RawEvent`

未经翻译地透传提供方原生事件，供需要协议未建模细节的消费者使用。

**字段：**

* `type` — `"RAW"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `event` — 任意 JSON 值，**必需**。提供方自己的事件。任意 JSON 值，且必需：一个唯一目的就是携带它的事件，若没有它便什么也没说。
* `source` — `string`，可选。事件来自哪个提供方或框架。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `CustomEvent`

协议为应用自身事件提供的扩展点。消费者对它做什么都在协议之外。

**字段：**

* `type` — `"CUSTOM"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `name` — `string`，**必需**。这个自定义事件是什么。必需：没有它，消费者无法路由该值。
* `value` — 任意 JSON 值，**必需**。负载。任意 JSON 值，且必需。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `RunStartedEvent`

开启一次运行。它是运行范围的，因此不携带子代理归属。

**字段：**

* `type` — `"RUN_STARTED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `threadId` — `string`，**必需**。此次运行所属的会话。
* `runId` — `string`，**必需**。标识此次运行。
* `protocolVersion` — `string`，可选。此生产者所说的协议版本，例如 "1.0"——是生产者自己的版本，而非对输入端版本的复述，这正是使二者构成协商的原因：双方各自声明自己，消费者在降级发生的那一刻就能看到。缺失表示该生产者来自协议开始携带版本之前。
* `parentRunId` — `string`，可选。产生此次运行的那次运行，适用于 Agent 把另一个 Agent 作为独立的运行而非同一次运行中的子代理来调用的情形。
* `input` — [`RunAgentInput`](#runagentinput)，可选。此次运行所源自的请求，回显出来，使没有发起请求的消费者也能看到 Agent 被要求了什么。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)；组合的字段已在上方列出。

### `RunFinishedEvent`

关闭一次未失败的运行。它是运行范围的，因此不携带子代理归属。

**字段：**

* `type` — `"RUN_FINISHED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `threadId` — `string`，**必需**。此次运行所属的会话。
* `runId` — `string`，**必需**。正在关闭的运行。
* `result` — 除 `null` 外的任意 JSON 值，可选。运行的返回值，如果它有的话。任意 JSON 值。
* `outcome` — [`RunFinishedOutcome`](#runfinishedoutcome)，可选。运行为何结束。缺失表示成功，因此每个在 outcome 出现之前编写的生产者已经符合规范。
* `usage` — [`TokenUsage`](#tokenusage) 数组，可选。此次运行的 token 用量，每个提供方和模型一条，因此调用多个模型的运行会将它们分开保留。只想要总量的消费者可跨条目求和。运行是计账边界：用量覆盖运行内进行的每一次模型调用，包括其子代理所做的调用；在 parentRunId 下作为独立运行被调用的 Agent 在自己的终止事件上报告自己的用量；而恢复被中断运行的运行只报告它自己所做的调用，不包括被中断运行的调用。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)；组合的字段已在上方列出。

### `RunErrorEvent`

结束一次失败的运行。它是运行范围的，因此不携带子代理归属；一个失败但未结束运行的子代理改为报告 SUBAGENT\_ERROR。

**字段：**

* `type` — `"RUN_ERROR"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `message` — `string`，**必需**。出了什么问题，供人阅读。
* `code` — `string`，可选。机器可读的错误代码。一个开放字符串：协议未定义任何词汇表。
* `usage` — [`TokenUsage`](#tokenusage) 数组，可选。失败之前累积的 token 用量，适用于在死亡前完成了一次或多次模型调用的运行。范围与 RUN\_FINISHED 相同：运行自身的调用，包括子代理。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)；组合的字段已在上方列出。

### `StepStartedEvent`

在运行内开启一个命名步骤，供其框架拥有值得呈现的步骤概念的生产者使用。

**字段：**

* `type` — `"STEP_STARTED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `stepName` — `string`，**必需**。步骤的名称。用于标识它：匹配的 STEP\_FINISHED 携带相同的名称。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `StepFinishedEvent`

关闭一个命名步骤。

**字段：**

* `type` — `"STEP_FINISHED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `stepName` — `string`，**必需**。正在关闭的步骤。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ReasoningStartEvent`

开启一段推理。一段可以包含多条推理消息。

**字段：**

* `type` — `"REASONING_START"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在开启的段。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ReasoningMessageStartEvent`

开启一条流式推理消息。

**字段：**

* `type` — `"REASONING_MESSAGE_START"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。此流所构建的推理消息。
* `role` — `"reasoning"`，**必需**。固定，且是必需而非默认。这一要求继承自 SDK，而非选择而来。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ReasoningMessageContentEvent`

向流式推理消息追加一个片段。

**字段：**

* `type` — `"REASONING_MESSAGE_CONTENT"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。此片段所属的推理消息。
* `delta` — `string`，**必需**。要追加的片段。可以是空字符串。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ReasoningMessageEndEvent`

关闭一条流式推理消息。

**字段：**

* `type` — `"REASONING_MESSAGE_END"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在关闭的推理消息。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ReasoningMessageChunkEvent`

一种简写，代替一条推理消息的开始、内容和结束序列。

**字段：**

* `type` — `"REASONING_MESSAGE_CHUNK"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，可选。此分块所属的推理消息。缺失则延续已经打开的那条。
* `delta` — `string`，可选。要追加的片段。可以是空字符串。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ReasoningEndEvent`

关闭一段推理。

**字段：**

* `type` — `"REASONING_END"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `messageId` — `string`，**必需**。正在关闭的段。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ReasoningEncryptedValueEvent`

携带提供方不透明的、加密的推理产物，消费者存储它，并在后续回合原样返回，而无法读取它。

**字段：**

* `type` — `"REASONING_ENCRYPTED_VALUE"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `subtype` — [`ReasoningEncryptedValueSubtype`](#reasoningencryptedvaluesubtype)，**必需**。entityId 命名的是哪一类东西，这决定了该值存储在何处。
* `entityId` — `string`，**必需**。该值属于什么：根据 subtype 为消息 id 或工具调用 id。
* `encryptedValue` — `string`，**必需**。提供方的不透明产物。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `SubagentStartedEvent`

宣告一次子代理调用已经开始。此后子代理产生的一切都通过携带其 subagentRunId 来归属，因此消费者可以对手上的工作分组，而无需重放整个流。它仅由 BaseEvent 组成而非 Attributable，因为这里的 subagentRunId 标识的是子代理本身，而不是将事件归属于某个子代理；归属于外层子代理用的是 parentSubagentRunId。

**字段：**

* `type` — `"SUBAGENT_STARTED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，**必需**。正在宣告的调用。
* `name` — `string`，**必需**。子代理的名称，可在多次调用间复用，这一点与 subagentRunId 不同。
* `description` — `string`，可选。此子代理的用途，供消费者显示。
* `parentSubagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。产生此次调用的子代理调用，用于嵌套委托。缺失表示由父 Agent 直接产生。
* `parentToolCallId` — `string`，可选。产生此子代理的工具调用，适用于 Agent 作为工具暴露给模型的模式。使消费者无需读取 rawEvent 就能把子代理与调用关联起来。
* `parentMessageId` — `string`，可选。持有产生调用的那条消息。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)；组合的字段已在上方列出。

### `SubagentFinishedEvent`

结束一次子代理调用在此次运行中的片段，原因要么是工作完成，要么是它被挂起以等待外部输入。

**字段：**

* `type` — `"SUBAGENT_FINISHED"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，**必需**。正在关闭的调用。
* `result` — 除 `null` 外的任意 JSON 值，可选。子代理的返回值，如果它有的话。任意 JSON 值，与 RUN\_FINISHED.result 相对应。
* `outcome` — [`SubagentFinishedOutcome`](#subagentfinishedoutcome)，可选。此片段为何结束。缺失表示成功。被挂起的子代理既不是成功也不是失败，这正是为何需要用它自己的值来表明，而不是从后续的中断中推断。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)；组合的字段已在上方列出。

### `SubagentErrorEvent`

报告一次子代理调用失败。运行可以继续：父 Agent 可以自由处理失败的子代理，因此这不是 RUN\_ERROR。

**字段：**

* `type` — `"SUBAGENT_ERROR"` ([`EventType`](#eventtype))，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。
* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，**必需**。失败的调用。
* `message` — `string`，**必需**。出了什么问题，供人阅读。
* `code` — `string`，可选。机器可读的错误代码。一个开放字符串。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseEvent`](#baseevent)；组合的字段已在上方列出。

### `Event`

任意 AG-UI 事件。每个成员都是规范性的：没有可选的层级，也没有消费者可以拒绝实现的事件。由 type 属性判别。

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

消息联合，以及会话历史所保存的消息类型。

### `TextMessageRole`

流式文本消息可以承担的角色。排除 tool，它由 TOOL\_CALL\_RESULT 携带，而非作为文本流式传输。

**值：**

`developer` · `system` · `assistant` · `user`

### `DeveloperMessage`

来自应用开发者的指令。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识此消息。
* `role` — `"developer"`，**必需**。消息来自谁。每个消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明产物，由消费者存储，并在后续回合返回。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。
* `content` — `string`，**必需**。指令。必需：一条空洞的 developer 消息什么也没说。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseMessage`](#basemessage)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `SystemMessage`

来自系统的指令。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识此消息。
* `role` — `"system"`，**必需**。消息来自谁。每个消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明产物，由消费者存储，并在后续回合返回。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。
* `content` — `string`，**必需**。指令。必需。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseMessage`](#basemessage)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `AssistantMessage`

来自 Agent 的消息。内容是可选的，因为一个回合可以仅由工具调用构成。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识此消息。
* `role` — `"assistant"`，**必需**。消息来自谁。每个消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明产物，由消费者存储，并在后续回合返回。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。
* `content` — `string`，可选。Agent 说了什么，如果它说了的话。
* `toolCalls` — [`ToolCall`](#toolcall) 数组，可选。此回合做出的工具调用。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseMessage`](#basemessage)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `UserMessage`

来自使用应用的人的消息。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识此消息。
* `role` — `"user"`，**必需**。消息来自谁。每个消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明产物，由消费者存储，并在后续回合返回。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。
* `content` — `string` | [`ContentPart`](#contentpart) 数组，**必需**。此人发送的内容：要么是纯文本，要么是多模态消息的有序分部列表。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`BaseMessage`](#basemessage)、[`Attributable`](#attributable)；组合的字段已在上方列出。

### `ToolMessage`

工具返回的内容，作为会话中的一条消息。它独立存在而非组合 BaseMessage，因为它不携带 name。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `id` — `string`，**必需**。标识此消息。
* `role` — `"tool"`，**必需**。固定。在此处声明而非继承，因为此消息不组合 BaseMessage。
* `content` — `string` | [`ContentPart`](#contentpart) 数组，**必需**。工具返回的内容：要么是纯文本，要么是有序的分部列表。返回结构化数据的工具会把它序列化为文本；媒体则作为各自的分部传输。
* `toolCallId` — `string`，**必需**。此消息应答的调用。
* `error` — `string`，可选。工具失败时的原因。与 content 并存而非取代它，因此部分结果能在失败后保留下来。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明产物。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`Attributable`](#attributable)；组合的字段已在上方列出。

### `ActivityMessage`

不属于对话内容的结构化进度，物化为一条消息，以便在序列中保留其位置。它独立存在而非组合 BaseMessage，因为其内容是对象而非字符串。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `id` — `string`，**必需**。标识此消息。
* `role` — `"activity"`，**必需**。固定。在此处声明而非继承，因为此消息不组合 BaseMessage。
* `activityType` — `string`，**必需**。这是哪种活动。一个开放字符串：集合由生产者定义。
* `content` — `object`，按键开放，**必需**。活动的负载，按键开放。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`Attributable`](#attributable)；组合的字段已在上方列出。

### `ReasoningMessage`

Agent 推理的一段，物化为一条消息。它独立存在而非组合 BaseMessage，因为它不携带 name。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `id` — `string`，**必需**。标识此消息。
* `role` — `"reasoning"`，**必需**。固定。在此处声明而非继承，因为此消息不组合 BaseMessage。
* `content` — `string`，**必需**。推理文本。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明推理产物。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`Attributable`](#attributable)；组合的字段已在上方列出。

### `Message`

会话中的任意消息。由 role 判别。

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

**值：**

`developer` · `system` · `assistant` · `user` · `tool` · `activity` · `reasoning`

## 运行输入 {#run-input}

启动一次运行的请求，以及只有它携带的类型。行为：[运行输入](../basic/run-input/)。

### `TextPart`

一个文本分部。

**字段：**

* `type` — `"text"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此分部。可选，且尚无任何东西读取它：保留用于将来 assistant 消息也携带分部时，把流式分部与其历史记录中的条目匹配起来。
* `text` — `string`，**必需**。文本。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此分部的额外信息。不受约束，与其他媒体分部相同。文本搜索命中在此携带其来源和标题，而不是让协议自己建模一个搜索结果分部。

封闭对象：模式拒绝此处未列出的成员。

### `DataSource`

内联携带的字节。

**字段：**

* `type` — `"data"`，**必需**。判别式。
* `value` — `string`，**必需**。字节，base64 编码。在 2020-12 中 contentEncoding 是注解而非约束，因此格式错误的字符串在此仍能通过校验；拒绝它是解码器的职责。编码：`base64`。
* `mimeType` — `string`，**必需**。这些字节是什么。此处必需，与 URL 来源不同，因为除此之外没有东西能告诉消费者如何读取它们。

封闭对象：模式拒绝此处未列出的成员。

### `UrlSource`

通过 URL 引用的字节，由需要它们的一方获取。

**字段：**

* `type` — `"url"`，**必需**。判别式。
* `value` — `string`，**必需**。URL。刻意不约束为 URI 格式，这样生产者已在使用的方案不会被此处拒绝。
* `mimeType` — `string`，可选。资源是什么，当生产者知道时。可选，因为响应可以说明。

封闭对象：模式拒绝此处未列出的成员。

### `FileSource`

已经位于提供方处的字节，由提供方签发的句柄命名：一个 OpenAI 或 Anthropic 文件 id、一个 Gemini 文件 URI、一个只有该提供方能读取的存储 URL。没有字节传输，也不获取任何东西。只有铸造该句柄的提供方能解析它；无法解析的对端会丢弃该分部，就像丢弃任何它无法使用的分部一样。

**字段：**

* `type` — `"file"`，**必需**。判别式。
* `value` — `string`，**必需**。句柄，与提供方签发的完全一致。不透明：消费者必须（MUST NOT）获取它、解析它或从中读取出方案。
* `provider` — `string`，可选。谁签发了句柄，当生产者知道时。可选：Agent 已经知道自己与哪个提供方对话。存在时，应当是 TokenUsage.provider 使用的全小写厂商 id（openai、anthropic、google），以便对端在发送前就能判断该句柄是否是它能使用的。
* `mimeType` — `string`，可选。文件是什么，当生产者知道时。可选，因为持有字节的提供方知道。

封闭对象：模式拒绝此处未列出的成员。

### `PartSource`

媒体分部的字节来自何处：内联携带、通过 URL 引用，或已位于提供方处并由其签发的句柄命名。

**成员：**

* [`DataSource`](#datasource)
* [`UrlSource`](#urlsource)
* [`FileSource`](#filesource)

由 `type` 判别。

### `ImagePart`

一个图像分部。

**字段：**

* `type` — `"image"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此分部。可选，且尚无任何东西读取它：与文本分部一样保留。
* `source` — [`PartSource`](#partsource)，**必需**。图像来自何处。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此分部的额外信息。不受约束而非对象：继承自 SDK，它们将其声明为 unknown 而非 record；列在 README 的已知差异中，而非在此解决。

封闭对象：模式拒绝此处未列出的成员。

### `AudioPart`

一个音频分部。

**字段：**

* `type` — `"audio"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此分部。可选，且尚无任何东西读取它：与文本分部一样保留。
* `source` — [`PartSource`](#partsource)，**必需**。音频来自何处。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此分部的额外信息。不受约束，与其他媒体分部相同。

封闭对象：模式拒绝此处未列出的成员。

### `VideoPart`

一个视频分部。

**字段：**

* `type` — `"video"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此分部。可选，且尚无任何东西读取它：与文本分部一样保留。
* `source` — [`PartSource`](#partsource)，**必需**。视频来自何处。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此分部的额外信息。不受约束，与其他媒体分部相同。

封闭对象：模式拒绝此处未列出的成员。

### `DocumentPart`

一个文档分部。

**字段：**

* `type` — `"document"`，**必需**。判别式。
* `id` — `string`，可选。在其消息内标识此分部。可选，且尚无任何东西读取它：与文本分部一样保留。
* `source` — [`PartSource`](#partsource)，**必需**。文档来自何处。
* `metadata` — 除 `null` 外的任意 JSON 值，可选。关于此分部的额外信息。不受约束，与其他媒体分部相同。

封闭对象：模式拒绝此处未列出的成员。

### `ContentPart`

消息正文的一个分部：用户在 user 消息中发送的内容，或工具在 tool 消息中返回的内容。由 type 判别。它按分部是什么来命名，而非按方向，因为同一个分部会随 user 消息进入模型，并随工具结果从流中出来。

**成员：**

* [`TextPart`](#textpart)
* [`ImagePart`](#imagepart)
* [`AudioPart`](#audiopart)
* [`VideoPart`](#videopart)
* [`DocumentPart`](#documentpart)

由 `type` 判别。

### `Tool`

Agent 可以调用的一个工具。

**字段：**

* `name` — `string`，**必需**。工具的名称，Agent 将以它来调用。
* `description` — `string`，**必需**。工具做什么，供 Agent 决定何时使用它。
* `parameters` — 除 `null` 外的任意 JSON 值，可选。描述工具参数的 JSON Schema。不透明地携带：协议不约束也不校验它。可选，因为三个 SDK 都已如此对待它，且不接受参数的工具没有可声明的东西；对 Agent 而言，缺失的模式和空的模式含义相同。
* `metadata` — [`Metadata`](#metadata)，可选。关于工具的额外信息，供那些附加自己的渲染或路由信息的消费者使用。

封闭对象：模式拒绝此处未列出的成员。

### `Context`

在运行中提供给 Agent 的一段带名称的环境信息，与对话相区别。

**字段：**

* `description` — `string`，**必需**。此上下文是什么，供 Agent 解读。
* `value` — `string`，**必需**。上下文本身。

封闭对象：模式拒绝此处未列出的成员。

### `ResumeEntry`

对一个中断的回答，在从中继续的那次运行上发送。

**字段：**

* `interruptId` — `string`，**必需**。正在被应答的中断。
* `status` — `"resolved"` | `"cancelled"`，**必需**。中断是被应答还是被放弃。
* `payload` — 除 `null` 外的任意 JSON 值，可选。Agent 所要求并将据以行动的答案。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。关于响应的信封信息，例如签名或路由键，与 payload 相对，后者是答案本身。

封闭对象：模式拒绝此处未列出的成员。

### `RunAgentInput`

运行一个 Agent 的请求。也会作为 RUN\_STARTED.input 回显。只有 threadId、runId 和 messages 是必需的：这是 SDK 已经达成一致的三者，而对于 tools 和 context，缺失的键与空数组含义相同，因此要求它们不会捕获任何生产者可能出错的东西。

**字段：**

* `threadId` — `string`，**必需**。此次运行所属的会话。
* `runId` — `string`，**必需**。标识此次运行。
* `protocolVersion` — `string`，可选。此消费者所说的协议版本，例如 "1.0"。缺失表示该输入在协议开始携带版本之前产生——散文规范中的版本管理规则规定了双方对此如何处理。在带内发送而非通过传输发送，因此录制的交换仍能自我描述。
* `parentRunId` — `string`，可选。产生此次运行的那次运行。
* `state` — 除 `null` 外的 [`State`](#state)，可选。运行起始时的状态。
* `messages` — [`Message`](#message) 数组，**必需**。到此为止的会话，按顺序排列。
* `tools` — [`Tool`](#tool) 数组，可选。Agent 可以调用的工具。缺失表示没有。
* `context` — [`Context`](#context) 数组，可选。供此次运行使用的环境信息。缺失表示没有。
* `forwardedProps` — 除 `null` 外的任意 JSON 值，可选。原样透传给 Agent 的应用特定值。任意 JSON 值。
* `resume` — [`ResumeEntry`](#resumeentry) 数组，可选。对结束上一次运行的中断的回答，当此次运行从中继续时使用。

封闭对象：模式拒绝此处未列出的成员。

## 结果与中断 {#outcomes-and-interrupts}

运行和子代理如何报告结束，以及被中断的运行在等待什么。行为：[中断与恢复](../basic/patterns/interrupt-resume/)。

### `RunFinishedSuccessOutcome`

运行已完成。等同于缺失的 outcome。像其他所有对象一样封闭，这也使它无法携带挂起兄弟的 interrupts——一个成功却仍有待处理中断，将是矛盾而非扩展。已完成的运行仍可能留下前端工具调用等待应用应答；pendingToolCallIds 会命名它们。

**字段：**

* `type` — `"success"`，**必需**。判别式。
* `pendingToolCallIds` — `string` 数组，可选。此次运行发起但未得到应答的工具调用——运行中没有 TOOL\_CALL\_RESULT——供应用在下一次输入的消息中应答，按其发起的顺序排列。缺失或为空表示生产者没有命名任何一项，消费者从流中推导出该列表；否则它就是该列表，且与流一致。放在 success 结果上而非事件上，是因为停在前端工具调用上的运行就是已完成的运行：应用是否继续该会话是它自己的决定，因此生产者报告它所知道的内容，不多不少。每一项：一个工具调用 id，如 TOOL\_CALL\_START 所携带的。

封闭对象：模式拒绝此处未列出的成员。

### `Interrupt`

运行在继续之前需要从外部获得的东西，例如一次批准或一个缺失的值。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `id` — `string`，**必需**。标识此中断。一条恢复条目通过此 id 应答它。
* `reason` — `string`，**必需**。运行为何停止。一个开放字符串而非枚举：协议不尝试对 Agent 可能需要输入的每一种原因进行分类。
* `message` — `string`，可选。面向应答者的人类可读提示。
* `toolCallId` — `string`，可选。此中断涉及的工具调用，当它是工具批准时。
* `responseSchema` — `object`，按键开放，可选。描述此中断所期望答案的 JSON Schema，使消费者可以为其构建表单。不透明地携带：协议不约束也不校验它。限制为对象，因为 TypeScript 和 Python 都这样声明它；.NET 将其持有为任意 JSON，而委托此模式的工单把它列在任意 JSON 字段之中。遵循约束它的两者，可避免模式接受参考客户端会拒绝的文档，代价是拒绝 JSON Schema 同样允许的布尔模式——一个裸的 true 表示“任意答案”。记录为已知差异而非已解决。
* `expiresAt` — `string`，可选。中断何时不再可应答。刻意不约束为 date-time 格式，因为生产者对表示法已有分歧，在此收紧会拒绝今天仍能工作的流。文档化的惯例是 ISO 8601，比较此值的消费者会将其解析为日期，因此一个并非日期的值会让该中断看起来永久未过期。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此中断的额外信息。

封闭对象：模式拒绝此处未列出的成员。

组合了 [`Attributable`](#attributable)；组合的字段已在上方列出。

### `RunFinishedInterruptOutcome`

运行已暂停，等待其外部的某个东西。恢复意味着启动一次新的运行，其恢复条目应答这些中断。

**字段：**

* `type` — `"interrupt"`，**必需**。判别式。
* `interrupts` — [`Interrupt`](#interrupt) 数组（最少 1 项），**必需**。运行正在等待的东西。至少一项：一个没有任何可应答内容的中断结果会让消费者无事可做。

封闭对象：模式拒绝此处未列出的成员。

### `RunFinishedCancelledOutcome`

运行在完成之前被其运行者停止，且没有失败。既不是成功也不是中断：没有产生任何结果，也没有在等待任何东西，因此该会话上的下一次运行是普通的新运行而非恢复。像其兄弟一样封闭：被取消的运行没有中断可携带。在 1.0 之前就已在模式中命名，因为消费者无法识别的 outcome 会被剥离并读作成功——后来添加的取消会以已完成运行的形式到达每一个 1.0 消费者。

**字段：**

* `type` — `"cancelled"`，**必需**。判别式。

封闭对象：模式拒绝此处未列出的成员。

### `RunFinishedOutcome`

运行为何结束。

**成员：**

* [`RunFinishedSuccessOutcome`](#runfinishedsuccessoutcome)
* [`RunFinishedInterruptOutcome`](#runfinishedinterruptoutcome)
* [`RunFinishedCancelledOutcome`](#runfinishedcancelledoutcome)

由 `type` 判别。

### `SubagentFinishedSuccessOutcome`

子代理完成了它的工作。等同于缺失的 outcome。

**字段：**

* `type` — `"success"`，**必需**。判别式。

封闭对象：模式拒绝此处未列出的成员。

### `SubagentFinishedSuspendedOutcome`

子代理已暂停，等待外部输入。对这个流是终止的，对子代理则不然：一旦中断得到应答，后续的运行可以继续同一次调用。

**字段：**

* `type` — `"suspended"`，**必需**。判别式。
* `interruptIds` — `string` 数组，可选。此子代理自己提出的运行级中断。可以为空或缺失：一个因后代中断而挂起的子代理并不拥有自己的中断。每一项：一个 Interrupt.id。

封闭对象：模式拒绝此处未列出的成员。

### `SubagentFinishedOutcome`

子代理在此次运行中的片段为何结束。在低一层对应 RunFinishedOutcome。

**成员：**

* [`SubagentFinishedSuccessOutcome`](#subagentfinishedsuccessoutcome)
* [`SubagentFinishedSuspendedOutcome`](#subagentfinishedsuspendedoutcome)

由 `type` 判别。

## 通用类型 {#common-types}

上述各节共享的一切。

### `Metadata`

附加到事件、消息、工具调用、工具、中断或恢复条目的额外信息。按键开放：在某个键下允许任意 JSON 值，包括 null，因为此处的 null 是有意义的数据。对象本身可以缺失，但存在时从不为 null。`ag-ui` 键保留给协议自身使用；保留是约定性的，因为校验某个键值的形态会与按键开放相矛盾。

**类型：** `object`，按键开放

### `SubagentRunId`

一次子代理调用的不透明句柄，而非子代理定义的可复用名称：同一子代理的两次调用携带两个不同的值。命名上在低一层对应 runId，正如子代理的 name 对应 agentId。

**类型：** `string`

### `State`

Agent 状态。任意 JSON 值：协议携带状态而不解释它，因此对象、数组、字符串和数字都有效。

**类型：** 任意 JSON 值

### `JsonPointer`

由 RFC 6901 定义的 JSON Pointer。要么是空字符串，表示整个文档，要么是一系列以斜杠为前缀的引用令牌，其中波浪号转义为 \~0，斜杠转义为 \~1。没有前导斜杠的值，或波浪号后跟 0 或 1 以外任何字符的值，都不是 JSON Pointer。

**类型：** 匹配 `^(/([^/~]|~[01])*)*$` 的 `string`

### `AddOperation`

在 path 处插入 value。RFC 6902 第 4.1 节。

**字段：**

* `op` — `"add"`，**必需**。add 操作的判别式。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。插入值的位置。
* `value` — 任意 JSON 值，**必需**。要插入的值。任意 JSON 值，包括 null，它是一个合法的可添加对象。

开放对象：超出这些的成员在协议上是合法的，永远不会被剥离。

### `RemoveOperation`

移除 path 处的值。RFC 6902 第 4.2 节。

**字段：**

* `op` — `"remove"`，**必需**。remove 操作的判别式。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。要移除的内容。

开放对象：超出这些的成员在协议上是合法的，永远不会被剥离。

### `ReplaceOperation`

替换 path 处的值。RFC 6902 第 4.3 节。

**字段：**

* `op` — `"replace"`，**必需**。replace 操作的判别式。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。要替换的内容。
* `value` — 任意 JSON 值，**必需**。替换值。任意 JSON 值，包括 null。

开放对象：超出这些的成员在协议上是合法的，永远不会被剥离。

### `MoveOperation`

把 from 处的值移动到 path。RFC 6902 第 4.4 节。

**字段：**

* `op` — `"move"`，**必需**。move 操作的判别式。
* `from` — [`JsonPointer`](#jsonpointer)，**必需**。值从何处移出。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。值移动到何处。

开放对象：超出这些的成员在协议上是合法的，永远不会被剥离。

### `CopyOperation`

把 from 处的值复制到 path。RFC 6902 第 4.5 节。

**字段：**

* `op` — `"copy"`，**必需**。copy 操作的判别式。
* `from` — [`JsonPointer`](#jsonpointer)，**必需**。值从何处复制。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。值复制到何处。

开放对象：超出这些的成员在协议上是合法的，永远不会被剥离。

### `TestOperation`

断言 path 处的值等于 value。RFC 6902 第 4.6 节。

**字段：**

* `op` — `"test"`，**必需**。test 操作的判别式。
* `path` — [`JsonPointer`](#jsonpointer)，**必需**。要比较的内容。
* `value` — 任意 JSON 值，**必需**。目标必须等于的值。任意 JSON 值，包括 null。

开放对象：超出这些的成员在协议上是合法的，永远不会被剥离。

### `JsonPatchOperation`

一个 RFC 6902 操作。必须恰好匹配一种操作形态，由 op 判别。与协议自己的对象不同，这些操作是开放的：RFC 6902 第 4 节要求忽略操作未定义的成员而非拒绝它们，因此一个携带遗留 value 的 remove 也是有效补丁。RFC 有两条规则是值之间的关系而非形态之间的关系，因此没有静态模式能表达它们，此处也都不检查：from 是 path 的严格前缀的 move（第 4.4 节），以及任何指针在目标文档中无法解析的操作。两者都留给应用者去拒绝。

**成员：**

* [`AddOperation`](#addoperation)
* [`RemoveOperation`](#removeoperation)
* [`ReplaceOperation`](#replaceoperation)
* [`MoveOperation`](#moveoperation)
* [`CopyOperation`](#copyoperation)
* [`TestOperation`](#testoperation)

由 `op` 判别。

### `JsonPatch`

由 RFC 6902 定义的 JSON Patch 文档，由 STATE\_DELTA.delta 和 ACTIVITY\_DELTA.patch 引用：应用于目标文档的有序操作序列。空数组是有效的无操作补丁。操作是否真的应用于其目标文档，是 RFC 6902 留给应用者的运行时问题；此处的结构有效性对此不作任何说明。

**类型：** [`JsonPatchOperation`](#jsonpatchoperation) 数组

### `FunctionCall`

工具调用的名称和参数。

**字段：**

* `name` — `string`，**必需**。正在调用哪个工具。
* `arguments` — `string`，**必需**。参数，作为 JSON 字符串，而非解析后的 JSON。按原样保留，因为模型可能输出不是有效 JSON 的参数，而在协议边界丢失它们会把故障隐藏起来，不让必须处理它的消费者看到。

封闭对象：模式拒绝此处未列出的成员。

### `ToolCall`

assistant 消息做出的一次调用。它自身不携带子代理归属，而是继承其所在消息的归属，因为多个调用可以共享同一个父消息。

**字段：**

* `id` — `string`，**必需**。标识此次调用。应答的 tool 消息将其作为自己的 toolCallId 携带。
* `type` — `"function"`，**必需**。协议建模的唯一一种调用。
* `function` — [`FunctionCall`](#functioncall)，**必需**。正在调用什么，以及用什么调用。
* `encryptedValue` — `string`，可选。属于此次调用的提供方不透明产物。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此调用的额外信息。在此处携带而非并入所在消息，因为多个调用可以共享一个父消息，合并它们会使结果依赖于它们的顺序。

封闭对象：模式拒绝此处未列出的成员。

### `TokenUsage`

单个提供方和模型的 token 计数，采用协议自己的计账方式：每个计数要么是一个总量，要么是其中的一个具名部分，因此来自不同提供方的条目相加时不会重复计算。inputTokens 和 outputTokens 是总量；reasoningTokens、cachedInputTokens 和 cacheWriteInputTokens 是它们的一部分，绝不是对它们的追加；totalTokens 是两个总量之和。每个字段都是标签或数字——没有任何承载内容或标识性的东西，没有提示词、补全、消息，也没有 thread、run 和用户标识符。

**字段：**

* `provider` — `string`，可选。哪个提供方服务了该请求。
* `model` — `string`，可选。哪个模型服务了该请求。
* `inputTokens` — `integer`（最小 0，最大 9007199254740991），可选。该调用被计费的每一个提示词 token：从提供方缓存读取的 token、写入缓存的 token，以及音频或其他非文本输入都计入此处。cachedInputTokens 和 cacheWriteInputTokens 拆解这个数字，从不加给它——把缓存的计数报告在较小的输入计数旁边的提供方，由生产者在条目离开之前把它们加进来。像 timestamp 一样受限，原因也相同：超出 JSON 安全整数范围的计数无法往返存活，因此消费者会无声地读到与生产者写入不同的数字。
* `outputTokens` — `integer`（最小 0，最大 9007199254740991），可选。每一个生成的 token，在提供方区分时包括推理。reasoningTokens 拆解这个数字，从不加给它——把推理 token 报告在较小的补全计数旁边的提供方，由生产者把它们加进来。
* `totalTokens` — `integer`（最小 0，最大 9007199254740991），可选。按上述计账方式，inputTokens 加 outputTokens。生产者可以（MAY）计算它而非复制提供方的总量，并且仅当提供方的总量以相同方式计数时才复制它，因此消费者可以把此字段读作另外两者之和。
* `reasoningTokens` — `integer`（最小 0，最大 9007199254740991），可选。在提供方区分时，花在推理上的输出 token。是 outputTokens 的一部分，而非额外追加。
* `cachedInputTokens` — `integer`（最小 0，最大 9007199254740991），可选。从提供方缓存读取的输入 token。是 inputTokens 的一部分，而非额外追加，且与 cacheWriteInputTokens 不相交。
* `cacheWriteInputTokens` — `integer`（最小 0，最大 9007199254740991），可选。在提供方区分时，此次调用写入提供方缓存的输入 token。是 inputTokens 的一部分，而非额外追加，且与 cachedInputTokens 不相交。它拥有独立字段，因为提供方对缓存写入与缓存读取的定价不同，计算成本的消费者不能没有它。

封闭对象：模式拒绝此处未列出的成员。

### `ReasoningEncryptedValueSubtype`

一个 REASONING\_ENCRYPTED\_VALUE 属于消息还是属于工具调用。

**值：**

`tool-call` · `message`

### `SubagentInfo`

描述一个可由父 Agent 调用的子代理。

**字段：**

* `name` — `string`，**必需**。子代理的唯一名称或标识符。
* `description` — `string`，可选。此子代理专长于什么。帮助客户端构建 Agent 选择 UI。

封闭对象：模式拒绝此处未列出的成员。

### `IdentityCapabilities`

关于 Agent 的基本元数据。适用于发现 UI、Agent 市场以及调试。当你希望客户端显示 Agent 信息，或有多个 Agent 可用而用户需要选择其一时，设置这些字段。

**字段：**

* `name` — `string`，可选。在 UI 和 Agent 选择器中显示的人类可读名称。
* `type` — `string`，可选。支撑此 Agent 的框架或平台（例如 "langgraph"、"mastra"、"crewai"）。
* `description` — `string`，可选。此 Agent 做什么——帮助用户和路由逻辑决定何时使用它。
* `version` — `string`，可选。Agent 的语义化版本（例如 "1.2.0"）。用于兼容性检查。
* `provider` — `string`，可选。维护此 Agent 的组织或团队。
* `documentationUrl` — `string`，可选。指向 Agent 文档或主页的 URL。
* `metadata` — [`Metadata`](#metadata)，可选。用于集成特定身份信息的任意键值对。

封闭对象：模式拒绝此处未列出的成员。

### `TransportCapabilities`

声明 Agent 支持哪些传输机制。客户端借此选择最佳连接策略。只为你 Agent 实际处理的传输将标志设为 true——不支持的则省略或设为 false。

**字段：**

* `streaming` — `boolean`，可选。如果 Agent 通过 SSE 流式传输响应，设为 true。大多数 Agent 会启用此项。
* `websocket` — `boolean`，可选。如果 Agent 接受持久 WebSocket 连接，设为 true。
* `httpBinary` — `boolean`，可选。如果 Agent 支持 AG-UI 二进制协议（HTTP 上的 protobuf），设为 true。
* `pushNotifications` — `boolean`，可选。如果 Agent 能在运行结束后通过 webhook 发送异步更新，设为 true。
* `resumable` — `boolean`，可选。如果 Agent 支持通过序列号恢复被中断的流，设为 true。

封闭对象：模式拒绝此处未列出的成员。

### `ToolsCapabilities`

工具调用能力。区分 Agent 自身提供的工具（列在 items 中）与客户端在运行时通过 RunAgentInput.tools 传入的工具。当你的 Agent 能调用函数、搜索网络、执行代码等时，启用此项。

**字段：**

* `supported` — `boolean`，可选。如果 Agent 根本能进行工具调用，设为 true。设为 false 可显式表示即使 items 存在，工具调用也已禁用。
* `items` — [`Tool`](#tool) 数组，可选。此 Agent 自己提供的工具（完整的 JSON Schema 定义）。这些区别于通过 RunAgentInput.tools 传入的客户端提供的工具。
* `parallelCalls` — `boolean`，可选。如果 Agent 能在单个步骤内并发调用多个工具，设为 true。
* `clientProvided` — `boolean`，可选。如果 Agent 接受并使用客户端在运行时提供的工具，设为 true。

封闭对象：模式拒绝此处未列出的成员。

### `OutputCapabilities`

输出格式支持。当你的 Agent 能返回符合 JSON 模式的响应时，启用 structuredOutput，这对程序化消费很有用。

**字段：**

* `structuredOutput` — `boolean`，可选。如果 Agent 能生成符合所提供模式的结构化 JSON 输出，设为 true。
* `supportedMimeTypes` — `string` 数组，可选。Agent 能产生的 MIME 类型（例如 \["text/plain", "application/json"]）。如果 Agent 只产生纯文本，则省略。

封闭对象：模式拒绝此处未列出的成员。

### `StateCapabilities`

状态与记忆管理能力。这些告诉客户端 Agent 如何处理共享状态，以及对话上下文是否跨运行持久存在。

**字段：**

* `snapshots` — `boolean`，可选。如果 Agent 发出 STATE\_SNAPSHOT 事件（完整状态替换），设为 true。
* `deltas` — `boolean`，可选。如果 Agent 发出 STATE\_DELTA 事件（JSON Patch 增量更新），设为 true。
* `memory` — `boolean`，可选。如果 Agent 拥有超出当前 thread 的长期记忆（例如向量存储、知识库或跨会话回忆），设为 true。
* `persistentState` — `boolean`，可选。如果状态在同一 thread 内的多次运行间保留，设为 true。为 false 时，状态在每次运行时重置。

封闭对象：模式拒绝此处未列出的成员。

### `MultiAgentCapabilities`

多 Agent 协调能力。当你的 Agent 能编排工作或将其移交给其他 Agent 时，启用这些。

**字段：**

* `supported` — `boolean`，可选。如果 Agent 参与任何形式的多 Agent 协调，设为 true。
* `delegation` — `boolean`，可选。如果 Agent 能在保留控制权的同时将子任务委托给其他 Agent，设为 true。
* `handoffs` — `boolean`，可选。如果 Agent 能将对话完全移交给另一个 Agent，设为 true。
* `subagents` — [`SubagentInfo`](#subagentinfo) 数组，可选。此 Agent 能调用的子代理列表。帮助客户端构建 Agent 选择 UI。

封闭对象：模式拒绝此处未列出的成员。

### `ReasoningCapabilities`

推理与思考能力。当你的 Agent 暴露其内部思考过程（例如思维链、扩展思考）时，启用这些。

**字段：**

* `supported` — `boolean`，可选。如果 Agent 产生对客户端可见的推理/思考 token，设为 true。
* `streaming` — `boolean`，可选。如果推理 token 是增量流式传输的（而非一次性全部返回），设为 true。
* `encrypted` — `boolean`，可选。如果推理内容是加密的（零数据保留模式），设为 true。客户端应预期不透明的 encryptedValue 字段，而非可读的内容。

封闭对象：模式拒绝此处未列出的成员。

### `MultimodalInputCapabilities`

Agent 能接受为输入的模态。客户端借此显示或隐藏文件上传按钮、录音器、图片选择器等。

**字段：**

* `image` — `boolean`，可选。如果 Agent 能处理图像输入（例如截图、照片），设为 true。
* `audio` — `boolean`，可选。如果 Agent 能处理音频输入（语音、录音），设为 true。
* `video` — `boolean`，可选。如果 Agent 能处理视频输入，设为 true。
* `pdf` — `boolean`，可选。如果 Agent 能处理 PDF 文档，设为 true。
* `file` — `boolean`，可选。如果 Agent 能处理任意文件上传——即 image、audio、video 和 document 分部不涵盖的那类文件，设为 true。不说明文件如何到达；分部的来源（内联、URL 或提供方句柄）是另一个问题。

封闭对象：模式拒绝此处未列出的成员。

### `MultimodalOutputCapabilities`

Agent 能作为输出产生的模态。客户端借此预判 Agent 响应中的富内容。

**字段：**

* `image` — `boolean`，可选。如果 Agent 能作为其响应的一部分生成图像，设为 true。
* `audio` — `boolean`，可选。如果 Agent 能产生音频输出（文本转语音、音频文件），设为 true。

封闭对象：模式拒绝此处未列出的成员。

### `MultimodalCapabilities`

多模态输入和输出支持。组织为 input 和 output 两个子对象，使客户端可以独立查询 Agent 接受什么、产生什么。

**字段：**

* `input` — [`MultimodalInputCapabilities`](#multimodalinputcapabilities)，可选。Agent 能接受为输入的模态（图像、音频、视频、PDF、文件）。
* `output` — [`MultimodalOutputCapabilities`](#multimodaloutputcapabilities)，可选。Agent 能作为输出产生的模态（图像、音频）。

封闭对象：模式拒绝此处未列出的成员。

### `ExecutionCapabilities`

执行控制与限制。声明这些，使客户端能对 Agent 运行可能耗费多长时间或多少步骤设定预期。

**字段：**

* `codeExecution` — `boolean`，可选。如果 Agent 能在运行期间执行代码（例如 Python、JavaScript），设为 true。
* `sandboxed` — `boolean`，可选。如果代码执行发生在沙箱或隔离环境中，设为 true。仅当 codeExecution 为 true 时有意义。
* `maxIterations` — `integer`（最小 0，最大 9007199254740991），可选。Agent 每次运行将执行的最大工具调用/推理迭代次数。帮助客户端显示进度或设定超时预期。
* `maxExecutionTime` — `integer`（最小 0，最大 9007199254740991），可选。Agent 在超时前将运行的最大墙钟时间（毫秒）。

封闭对象：模式拒绝此处未列出的成员。

### `HumanInTheLoopCapabilities`

人在环中交互支持。当你的 Agent 能暂停执行以请求人工输入、批准或反馈后再继续时，启用这些。

**字段：**

* `supported` — `boolean`，可选。如果 Agent 支持任何形式的人在环中交互，设为 true。
* `approvals` — `boolean`，可选。如果 Agent 能在执行敏感操作（例如发送邮件、删除数据）之前暂停并请求明确批准，设为 true。
* `interventions` — `boolean`，可选。如果 Agent 允许人工在执行中途介入并修改其计划，设为 true。
* `feedback` — `boolean`，可选。如果 Agent 能吸收用户反馈（赞/踩、纠正）以在当前会话内改进其行为，设为 true。
* `interrupts` — `boolean`，可选。如果 Agent 参与 AG-UI 中断协议——它以携带中断结果的 RUN\_FINISHED 结束运行，并在 RunAgentInput.resume 中接受回答——设为 true。
* `approveWithEdits` — `boolean`，可选。如果工具调用中断在恢复 payload 中接受 editedArgs，设为 true。仅当 interrupts 为 true 时有意义。

封闭对象：模式拒绝此处未列出的成员。

### `AgentCapabilities`

Agent 当前能力的类型化、分类快照。所有字段都是可选的——Agent 只声明它所支持的东西。省略的字段意味着该能力未被声明（未知），而非不受支持。custom 字段是逃生通道，用于不适合标准分类的集成特定能力。

**字段：**

* `identity` — [`IdentityCapabilities`](#identitycapabilities)，可选。Agent 身份与元数据。
* `transport` — [`TransportCapabilities`](#transportcapabilities)，可选。支持的传输机制（SSE、WebSocket、二进制等）。
* `tools` — [`ToolsCapabilities`](#toolscapabilities)，可选。Agent 提供的工具及工具调用配置。
* `output` — [`OutputCapabilities`](#outputcapabilities)，可选。输出格式支持（结构化输出、MIME 类型）。
* `state` — [`StateCapabilities`](#statecapabilities)，可选。状态与记忆管理（快照、增量、持久化）。
* `multiAgent` — [`MultiAgentCapabilities`](#multiagentcapabilities)，可选。多 Agent 协调（委托、移交、子代理）。
* `reasoning` — [`ReasoningCapabilities`](#reasoningcapabilities)，可选。推理与思考支持（思维链、加密思考）。
* `multimodal` — [`MultimodalCapabilities`](#multimodalcapabilities)，可选。多模态输入/输出支持（图像、音频、视频、文件）。
* `execution` — [`ExecutionCapabilities`](#executioncapabilities)，可选。执行控制与限制（代码执行、超时、迭代上限）。
* `humanInTheLoop` — [`HumanInTheLoopCapabilities`](#humanintheloopcapabilities)，可选。人在环中支持（批准、介入、反馈）。
* `custom` — `object`，按键开放，可选。标准分类未涵盖的集成特定能力。按键开放：在某个键下允许任意 JSON 值，因为上述分类无法预判某个集成会声明什么。

封闭对象：模式拒绝此处未列出的成员。

## Mixin {#mixins}

共享的字段集，被扁平化进每个组合它们的定义。它们在模式中作为具名定义存在，使其文档只存在一处；线上对象从来不会只是一个 mixin。

### `Attributable`

组合进一切可以属于某个子代理工作的东西：描述内容或进度的事件、消息类型，以及每个中断。运行范围的事件省略它——RUN\_STARTED、RUN\_FINISHED 和 RUN\_ERROR 描述运行本身，而 MESSAGES\_SNAPSHOT 是会话范围的，因此它们都不能属于某个子代理。工具调用也省略它，并继承其所在消息的归属。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。

### `BaseEvent`

每个事件无论类型如何都携带的字段。组合进每个事件定义而非重复，因此此处的修改会一次性到达每个事件。

**字段：**

* `type` — [`EventType`](#eventtype)，**必需**。这是哪个事件。每个事件定义都将其收窄为单一值。
* `timestamp` — `integer`（最小 -9007199254740991，最大 9007199254740991），可选。事件创建的时间。限制在 JSON 数字能往返存活的范围内，因此消费者读到的值就是生产者写入的值。刻意不用浮点数。此处不约束单位，因为它从未被规范化地声明过；实践中每个设置它的 SDK 都使用 Unix 纪元以来的毫秒数，而选择其他单位的生产者虽然能通过校验，却会被消费者误读。协议中没有任何东西会用这个值进行计算。
* `rawEvent` — 除 `null` 外的任意 JSON 值，可选。此事件翻译自的提供方原生事件，原样携带，用于调试，以及供需要协议未建模细节的消费者使用。任意 JSON 值。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此事件的额外信息。

### `BaseMessage`

developer、system、assistant 和 user 消息共享的字段。刻意排除 content，因为 user 消息的 content 可能是数组，而其他消息的是字符串，而此处组合是取交集而非覆盖：一个把 content 约束为字符串的基类会使数组 content 无效。tool、activity 和 reasoning 消息不组合它，因为它们不携带 name。

**字段：**

* `subagentRunId` — [`SubagentRunId`](#subagentrunid)，可选。此项所属的子代理调用。缺失表示由父 Agent 直接产生。
* `id` — `string`，**必需**。在会话内标识此消息。
* `role` — `string`，**必需**。消息来自谁。每个消息定义都将其收窄为单一值。
* `name` — `string`，可选。作者的可选显示名称。
* `encryptedValue` — `string`，可选。属于此消息的提供方不透明产物，由消费者存储，并在后续回合返回。
* `metadata` — [`Metadata`](#metadata)，可选。附加到此消息的额外信息。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/schema)
