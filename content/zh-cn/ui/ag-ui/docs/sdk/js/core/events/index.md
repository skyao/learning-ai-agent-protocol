---
title: "事件"
linkTitle: "事件"
weight: 30
date: 2026-12-02
description: >
  Agent User Interaction Protocol SDK 中使用的事件文档。
---

> Agent User Interaction Protocol SDK 中使用的事件文档

Agent User Interaction Protocol SDK 采用流式、基于事件的架构。事件是 Agent 与前端之间通信的基本单元。本节记录事件类型及其属性。

## EventType 枚举 {#eventtype-enum}

`EventType` 枚举定义了系统中所有可能的事件类型：

```typescript
enum EventType {
  TEXT_MESSAGE_START = "TEXT_MESSAGE_START",
  TEXT_MESSAGE_CONTENT = "TEXT_MESSAGE_CONTENT",
  TEXT_MESSAGE_END = "TEXT_MESSAGE_END",
  TOOL_CALL_START = "TOOL_CALL_START",
  TOOL_CALL_ARGS = "TOOL_CALL_ARGS",
  TOOL_CALL_END = "TOOL_CALL_END",
  TOOL_CALL_RESULT = "TOOL_CALL_RESULT",
  STATE_SNAPSHOT = "STATE_SNAPSHOT",
  STATE_DELTA = "STATE_DELTA",
  MESSAGES_SNAPSHOT = "MESSAGES_SNAPSHOT",
  ACTIVITY_SNAPSHOT = "ACTIVITY_SNAPSHOT",
  ACTIVITY_DELTA = "ACTIVITY_DELTA",
  RAW = "RAW",
  CUSTOM = "CUSTOM",
  RUN_STARTED = "RUN_STARTED",
  RUN_FINISHED = "RUN_FINISHED",
  RUN_ERROR = "RUN_ERROR",
  STEP_STARTED = "STEP_STARTED",
  STEP_FINISHED = "STEP_FINISHED",
  REASONING_START = "REASONING_START",
  REASONING_MESSAGE_START = "REASONING_MESSAGE_START",
  REASONING_MESSAGE_CONTENT = "REASONING_MESSAGE_CONTENT",
  REASONING_MESSAGE_END = "REASONING_MESSAGE_END",
  REASONING_MESSAGE_CHUNK = "REASONING_MESSAGE_CHUNK",
  REASONING_END = "REASONING_END",
  REASONING_ENCRYPTED_VALUE = "REASONING_ENCRYPTED_VALUE",
  SUBAGENT_STARTED = "SUBAGENT_STARTED",
  SUBAGENT_FINISHED = "SUBAGENT_FINISHED",
  SUBAGENT_ERROR = "SUBAGENT_ERROR",
}
```

## BaseEvent

所有事件都继承自 `BaseEvent` 类型，它提供了所有事件类型共享的通用属性。

```typescript
type BaseEvent = {
  type: EventType // 判别字段
  timestamp?: number
  rawEvent?: any
  metadata?: Record<string, any>
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `type` | `EventType` | 事件类型（联合类型的判别字段） |
| `timestamp` | `number` (optional) | 事件创建时的时间戳 |
| `rawEvent` | `any` (optional) | 若该事件经过转换，则为原始事件数据 |
| `metadata` | `Record<string, any>` (optional) | 附加到事件上的额外信息 |

`metadata` 按键开放：任意键下允许任意 JSON 值，包括
`null`。该对象可以缺省，但存在时绝不为 `null` —— 显式的
`null` 会被解析为缺省。`ag-ui` 键为 AG-UI 自身使用而保留。
使用 `@ag-ui/core` 中的 `mergeMetadata` 将事件元数据折叠进
消息；参见[元数据](../../../../concepts/metadata/)。

## 生命周期事件 {#lifecycle-events}

这些事件表示 Agent 运行的生命周期。

### RunStartedEvent

标记 Agent 运行的开始。

```typescript
type RunStartedEvent = BaseEvent & {
  type: EventType.RUN_STARTED
  threadId: string
  runId: string
  parentRunId?: string
  input?: RunAgentInput
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `threadId` | `string` | 会话线程的 ID |
| `runId` | `string` | Agent 运行的 ID |
| `parentRunId` | `string` (optional) | （可选）用于分支/时间旅行的谱系指针。若存在，则指同一线程内的先前运行 |
| `input` | `RunAgentInput` (optional) | （可选）本次运行发送给 Agent 的确切输入载荷。可省略已在历史中的消息 |

### TokenUsage

一种可复用的、仅含数字的 token 用量摘要，携带在终结性运行事件上。
它有意**只**包含提供方/模型标签和 token 计数 —— 不含
提示词、补全内容、消息或标识符。计数遵循
协议的[计量规则](../../../../spec/1.0/events/lifecycle/#token-usage)：输入
与输出计数是总量，而缓存和推理计数是其中的一部分，
绝不是额外相加的量。

```typescript
type TokenUsage = {
  provider?: string
  model?: string
  inputTokens?: number
  outputTokens?: number
  totalTokens?: number
  reasoningTokens?: number
  cachedInputTokens?: number
  cacheWriteInputTokens?: number
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `provider` | `string` (optional) | 报告该用量的提供方（例如 `openai`） |
| `model` | `string` (optional) | 产生该用量的模型 |
| `inputTokens` | `number` (optional) | 全部输入 token，包含缓存读取与写入 |
| `outputTokens` | `number` (optional) | 全部输出 token，包含推理 |
| `totalTokens` | `number` (optional) | `inputTokens` 加上 `outputTokens` |
| `reasoningTokens` | `number` (optional) | 用于推理的输出 token；属于 `outputTokens` 的一部分 |
| `cachedInputTokens` | `number` (optional) | 从提示词缓存读取的输入 token；属于 `inputTokens` 的一部分 |
| `cacheWriteInputTokens` | `number` (optional) | 写入提示词缓存的输入 token；属于 `inputTokens` 的一部分 |

### RunFinishedEvent

标记 Agent 运行成功完成。

```typescript
type RunFinishedEvent = BaseEvent & {
  type: EventType.RUN_FINISHED
  threadId: string
  runId: string
  result?: any
  usage?: TokenUsage[]
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `threadId` | `string` | 会话线程的 ID |
| `runId` | `string` | Agent 运行的 ID |
| `result` | `any` (optional) | Agent 运行的结果数据 |
| `usage` | `TokenUsage[]` (optional) | 本次运行按（提供方，模型）分组的 token 用量（如有报告） |

### RunErrorEvent

标记 Agent 运行期间发生错误。

```typescript
type RunErrorEvent = BaseEvent & {
  type: EventType.RUN_ERROR
  message: string
  code?: string
  usage?: TokenUsage[]
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message` | `string` | 错误消息 |
| `code` | `string` (optional) | 错误代码 |
| `usage` | `TokenUsage[]` (optional) | 已完成的模型调用所产生的部分 token 用量 |

### StepStartedEvent

标记 Agent 运行中某个步骤的开始。

```typescript
type StepStartedEvent = BaseEvent & {
  type: EventType.STEP_STARTED
  stepName: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `stepName` | `string` | 步骤名称 |

### StepFinishedEvent

标记 Agent 运行中某个步骤的完成。

```typescript
type StepFinishedEvent = BaseEvent & {
  type: EventType.STEP_FINISHED
  stepName: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `stepName` | `string` | 步骤名称 |

## 文本消息事件 {#text-message-events}

这些事件表示会话中文本消息的生命周期。

### TextMessageStartEvent

标记文本消息的开始。

```typescript
type TextMessageStartEvent = BaseEvent & {
  type: EventType.TEXT_MESSAGE_START
  messageId: string
  role: "assistant"
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 消息的唯一标识符 |
| `role` | `"assistant"` | 角色始终为 "assistant" |

### TextMessageContentEvent

表示流式文本消息中的一个内容分块。

```typescript
type TextMessageContentEvent = BaseEvent & {
  type: EventType.TEXT_MESSAGE_CONTENT
  messageId: string
  delta: string // 非空字符串
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 与 TextMessageStartEvent 中的 ID 匹配 |
| `delta` | `string` | 文本内容分块（非空） |

### TextMessageEndEvent

标记文本消息的结束。

```typescript
type TextMessageEndEvent = BaseEvent & {
  type: EventType.TEXT_MESSAGE_END
  messageId: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 与 TextMessageStartEvent 中的 ID 匹配 |

### TextMessageChunkEvent

便捷事件，在 JS/TS 客户端中会自动展开为 `TextMessageStart` →
`TextMessageContent` → `TextMessageEnd`。

```typescript
type TextMessageChunkEvent = BaseEvent & {
  type: EventType.TEXT_MESSAGE_CHUNK
  messageId?: string // 对于一条消息，首个分块上必填
  role?: "developer" | "system" | "assistant" | "user"
  delta?: string
}
```

行为

* 省略 start/end：客户端会把分块序列转换为标准的
  start/content/end 三段式，因此你无需手动发出它们。
* 首个分块的要求：一条消息的首个分块必须包含
  `messageId`。当省略 `role` 时，默认为 `assistant`。
* 流式传输：具有相同 `messageId` 的后续分块会发出
  `TextMessageContent` 事件。当另一条消息开始或流完成时，
  会自动发出 `TextMessageEnd`。

## 工具调用事件 {#tool-call-events}

这些事件表示 Agent 发起工具调用的生命周期。

### ToolCallStartEvent

标记工具调用的开始。

```typescript
type ToolCallStartEvent = BaseEvent & {
  type: EventType.TOOL_CALL_START
  toolCallId: string
  toolCallName: string
  parentMessageId?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `toolCallId` | `string` | 工具调用的唯一标识符 |
| `toolCallName` | `string` | 被调用工具的名称 |
| `parentMessageId` | `string` (optional) | 父消息的 ID |

### ToolCallArgsEvent

表示工具调用的一个参数数据分块。

```typescript
type ToolCallArgsEvent = BaseEvent & {
  type: EventType.TOOL_CALL_ARGS
  toolCallId: string
  delta: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `toolCallId` | `string` | 与 ToolCallStartEvent 中的 ID 匹配 |
| `delta` | `string` | 参数数据分块 |

### ToolCallEndEvent

标记工具调用的结束。

```typescript
type ToolCallEndEvent = BaseEvent & {
  type: EventType.TOOL_CALL_END
  toolCallId: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `toolCallId` | `string` | 与 ToolCallStartEvent 中的 ID 匹配 |

### ToolCallResultEvent

提供工具调用执行的结果。

```typescript
type ToolCallResultEvent = BaseEvent & {
  type: EventType.TOOL_CALL_RESULT
  messageId: string
  toolCallId: string
  content: string
  role?: "tool"
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 该结果所属会话消息的 ID |
| `toolCallId` | `string` | 与对应 ToolCallStartEvent 中的 ID 匹配 |
| `content` | `string` | 工具执行的实际结果/输出内容 |
| `role` | `"tool"` (optional) | 可选的角色标识符，工具结果通常为 "tool" |

## 状态管理事件 {#state-management-events}

这些事件用于管理 Agent 状态。

### StateSnapshotEvent

提供 Agent 状态的完整快照。

```typescript
type StateSnapshotEvent = BaseEvent & {
  type: EventType.STATE_SNAPSHOT
  snapshot: any // StateSchema
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `snapshot` | `any` | 完整的状态快照 |

### StateDeltaEvent

使用 JSON Patch 提供 Agent 状态的部分更新。

```typescript
type StateDeltaEvent = BaseEvent & {
  type: EventType.STATE_DELTA
  delta: any[] // JSON Patch 操作（RFC 6902）
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `delta` | `any[]` | JSON Patch 操作数组 |

### MessagesSnapshotEvent

提供会话中所有消息的快照。

```typescript
type MessagesSnapshotEvent = BaseEvent & {
  type: EventType.MESSAGES_SNAPSHOT
  messages: Message[]
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messages` | `Message[]` | 消息对象数组 |

### ActivitySnapshotEvent

交付活动消息的完整快照。

```typescript
type ActivitySnapshotEvent = BaseEvent & {
  type: EventType.ACTIVITY_SNAPSHOT
  messageId: string
  activityType: string
  content: Record<string, any>
  replace?: boolean
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 目标 `ActivityMessage` 的标识符 |
| `activityType` | `string` | 活动判别符，例如 `"PLAN"` 或 `"SEARCH"` |
| `content` | `Record<string, any>` | 描述完整活动状态的结构化载荷 |
| `replace` | `boolean` (optional) | 默认为 `true`；当为 `false` 时，若已存在相同 ID 的消息，则忽略该快照 |

### ActivityDeltaEvent

使用 JSON Patch 提供对活动快照的增量更新。

```typescript
type ActivityDeltaEvent = BaseEvent & {
  type: EventType.ACTIVITY_DELTA
  messageId: string
  activityType: string
  patch: any[] // RFC 6902 JSON Patch 操作
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 目标 `ActivityMessage` 的标识符 |
| `activityType` | `string` | 与最近一次快照对应的活动判别符 |
| `patch` | `any[]` | 应用于结构化活动载荷的 JSON Patch 操作 |

## 推理事件 {#reasoning-events}

这些事件表示 Agent 内部推理/思考过程的生命周期。推理事件
允许 Agent 将内部思考过程暴露给前端，创建以角色
`"reasoning"` 持久存在于消息历史中的 `ReasoningMessage` 对象。

### ReasoningStartEvent

标记推理阶段的开始。这是一个透传事件，
会通知订阅者，但不会创建消息。

```typescript
type ReasoningStartEvent = BaseEvent & {
  type: EventType.REASONING_START
  messageId: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 推理阶段的标识符 |

### ReasoningMessageStartEvent

标记推理消息的开始。在消息历史中创建一条新的
`ReasoningMessage`。

```typescript
type ReasoningMessageStartEvent = BaseEvent & {
  type: EventType.REASONING_MESSAGE_START
  messageId: string
  role: "reasoning"
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 消息的唯一标识符 |
| `role` | `"reasoning"` | 角色始终为 "reasoning" |

### ReasoningMessageContentEvent

表示流式推理消息中的一个内容分块。

```typescript
type ReasoningMessageContentEvent = BaseEvent & {
  type: EventType.REASONING_MESSAGE_CONTENT
  messageId: string
  delta: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 与 ReasoningMessageStartEvent 中的 ID 匹配 |
| `delta` | `string` | 推理内容分块 |

### ReasoningMessageEndEvent

标记推理消息的结束。

```typescript
type ReasoningMessageEndEvent = BaseEvent & {
  type: EventType.REASONING_MESSAGE_END
  messageId: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 与 ReasoningMessageStartEvent 中的 ID 匹配 |

### ReasoningMessageChunkEvent

便捷事件，在 JS/TS 客户端中会自动展开为 `ReasoningMessageStart` →
`ReasoningMessageContent` → `ReasoningMessageEnd`。

```typescript
type ReasoningMessageChunkEvent = BaseEvent & {
  type: EventType.REASONING_MESSAGE_CHUNK
  messageId?: string // 对于一条消息，首个分块上必填
  delta?: string
}
```

行为

* 省略 start/end：客户端会把分块序列转换为标准的
  start/content/end 三段式。
* 首个分块的要求：一条消息的首个分块必须包含
  `messageId`。
* 流式传输：具有相同 `messageId` 的后续分块会发出
  `ReasoningMessageContent` 事件。当另一条消息开始或流完成时，
  会自动发出 `ReasoningMessageEnd`。

### ReasoningEndEvent

标记推理阶段的结束。这是一个透传事件，会通知
订阅者，但不会修改消息。

```typescript
type ReasoningEndEvent = BaseEvent & {
  type: EventType.REASONING_END
  messageId: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messageId` | `string` | 推理阶段的标识符 |

### ReasoningEncryptedValueEvent

将加密值附加到消息或工具调用。发出此事件时，
它会通过 `entityId` 找到所引用的实体，并设置其
`encryptedValue` 字段。

```typescript
type ReasoningEncryptedValueEvent = BaseEvent & {
  type: EventType.REASONING_ENCRYPTED_VALUE
  subtype: "tool-call" | "message"
  entityId: string
  encryptedValue: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `subtype` | `"tool-call" \| "message"` | 该值所属实体的类型 |
| `entityId` | `string` | 要附加该值的工具调用或消息的 ID |
| `encryptedValue` | `string` | 要附加到实体的加密值 |

## 子代理事件 {#subagent-events}

这些事件报告 Agent 将工作委派给了子 Agent，因此前端
可以将输出归属到产生它的子代理。归属本身在大多数其他事件类型上
以一个可选的 `subagentRunId` 传递。

`subagentRunId` 标识的是**一次调用**，而不是可复用的子代理
定义 —— 同一个子代理运行两次会产生两个不同的值。完整模型参见
[子代理](../../../../concepts/subagents/)。

### SubagentStartedEvent

宣告一次新的子代理调用，并为其命名以供显示。

```typescript
type SubagentStartedEvent = BaseEvent & {
  type: EventType.SUBAGENT_STARTED
  subagentRunId: string
  name: string
  description?: string
  parentSubagentRunId?: string
  parentToolCallId?: string
  parentMessageId?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `subagentRunId` | `string` | 本次调用的不透明标识符 |
| `name` | `string` | 声明的子代理名称或类型，用于显示 |
| `description` | `string` | 可选描述 |
| `parentSubagentRunId` | `string` | 可选的外层子代理（存在嵌套时） |
| `parentToolCallId` | `string` | 可选，派生出该子代理的工具调用 |
| `parentMessageId` | `string` | 可选，持有该工具调用的消息 |

### SubagentFinishedEvent

将一次子代理调用标记为完成。

```typescript
type SubagentFinishedEvent = BaseEvent & {
  type: EventType.SUBAGENT_FINISHED
  subagentRunId: string
  result?: any
  outcome?: { type: "success" } | { type: "suspended"; interruptIds?: string[] }
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `subagentRunId` | `string` | 与 `SubagentStartedEvent` 中的 id 匹配 |
| `result` | `any` | 可选载荷，对应 `RunFinishedEvent.result` |
| `outcome` | `SubagentFinishedOutcome` | 可选的可辨识联合；省略表示成功（旧有解读）。`{ type: "suspended", interruptIds?: string[] }` 表示该子代理已建立检查点，正等待外部输入；`interruptIds` 指明哪些运行级中断的答复可恢复它。 |

### SubagentErrorEvent

将一次子代理调用标记为失败。

```typescript
type SubagentErrorEvent = BaseEvent & {
  type: EventType.SUBAGENT_ERROR
  subagentRunId: string
  message: string
  code?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `subagentRunId` | `string` | 与 `SubagentStartedEvent` 中的 id 匹配 |
| `message` | `string` | 人类可读的错误消息 |
| `code` | `string` | 可选的错误代码 |

### 其他事件上的归属 {#attribution-on-other-events}

大多数事件类型都接受一个可选的 `subagentRunId`。不带该字段的事件
属于父 Agent，因此从不设置该字段的流，其行为与子代理出现之前
完全一致。

`RunStartedEvent`、`RunFinishedEvent` 和 `RunErrorEvent` 不可归属 ——
它们描述的是整个运行。`MessagesSnapshotEvent` 则按消息逐个携带归属，
因为一个快照会混合来自多个产生者的消息。

`StateSnapshotEvent` 和 `StateDeltaEvent` 可归属，但其上的归属
表示的是来源而非归属权 —— 它记录的是哪个子代理产生了
该更新。状态仍以运行为范围，因此带归属的快照或增量会与不带归属的
一样应用于该运行唯一的状态文档。不存在按子代理划分的状态。

订阅者可以通过 `onSubagentStartedEvent`、
`onSubagentFinishedEvent` 和 `onSubagentErrorEvent` 直接响应
这些生命周期事件。

## 特殊事件 {#special-events}

### RawEvent

用于透传来自外部系统的事件。

```typescript
type RawEvent = BaseEvent & {
  type: EventType.RAW
  event: any
  source?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `event` | `any` | 原始事件数据 |
| `source` | `string` (optional) | 事件来源 |

### CustomEvent

用于应用特定的自定义事件。

```typescript
type CustomEvent = BaseEvent & {
  type: EventType.CUSTOM
  name: string
  value: any
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `name` | `string` | 自定义事件的名称 |
| `value` | `any` | 与该事件关联的值 |

## 已弃用事件 {#deprecated-events}

> [!WARNING]
>
> `THINKING_*` 事件已弃用，并将在 1.0.0 版本中移除。
> 新实现应改用 `REASONING_*` 事件。

### 思考事件（已弃用） {#thinking-events-deprecated}

以下事件类型已弃用：

| 已弃用事件 | 替代项 |
| - | - |
| `THINKING_START` | `REASONING_START` |
| `THINKING_END` | `REASONING_END` |
| `THINKING_TEXT_MESSAGE_START` | `REASONING_MESSAGE_START` |
| `THINKING_TEXT_MESSAGE_CONTENT` | `REASONING_MESSAGE_CONTENT` |
| `THINKING_TEXT_MESSAGE_END` | `REASONING_MESSAGE_END` |

详细的迁移指引参见[推理迁移](../../../../concepts/reasoning/#migration-from-thinking-events)。

## 事件模式 {#event-schemas}

SDK 使用 Zod 模式来校验事件：

```typescript
const EventSchemas = z.discriminatedUnion("type", [
  TextMessageStartEventSchema,
  TextMessageContentEventSchema,
  TextMessageEndEventSchema,
  ToolCallStartEventSchema,
  ToolCallArgsEventSchema,
  ToolCallEndEventSchema,
  ToolCallResultEventSchema,
  StateSnapshotEventSchema,
  StateDeltaEventSchema,
  MessagesSnapshotEventSchema,
  ActivitySnapshotEventSchema,
  ActivityDeltaEventSchema,
  RawEventSchema,
  CustomEventSchema,
  RunStartedEventSchema,
  RunFinishedEventSchema,
  RunErrorEventSchema,
  StepStartedEventSchema,
  StepFinishedEventSchema,
  ReasoningStartEventSchema,
  ReasoningMessageStartEventSchema,
  ReasoningMessageContentEventSchema,
  ReasoningMessageEndEventSchema,
  ReasoningMessageChunkEventSchema,
  ReasoningEndEventSchema,
  ReasoningEncryptedValueEventSchema,
])
```

这允许对事件进行运行时校验，并提供 TypeScript 类型
推断。

### ToolCallChunkEvent

便捷事件，在 JS/TS 客户端中会自动展开为 `ToolCallStart` →
`ToolCallArgs` → `ToolCallEnd`。

```typescript
type ToolCallChunkEvent = BaseEvent & {
  type: EventType.TOOL_CALL_CHUNK
  toolCallId?: string // 对于一次工具调用，首个分块上必填
  toolCallName?: string // 对于一次工具调用，首个分块上必填
  parentMessageId?: string
  delta?: string
}
```

行为

* 省略 start/end：客户端会把分块序列转换为标准的
  start/args/end 三段式。
* 首个分块的要求：首个分块必须同时包含 `toolCallId` 和
  `toolCallName`；若给出 `parentMessageId`，则会被传播到 `ToolCallStart`。
* 流式传输：具有相同 `toolCallId` 的后续分块会发出 `ToolCallArgs`。
  当工具调用发生变化或流完成时，会自动发出
  `ToolCallEnd`。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/js/core/events)
