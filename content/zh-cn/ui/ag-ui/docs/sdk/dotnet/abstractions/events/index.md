---
title: "事件"
linkTitle: "事件"
weight: 30
date: 2026-12-02
description: >
  AGUI.Abstractions 中流式事件类型的文档。
---

> AGUI.Abstractions 中流式事件类型的文档


AG-UI 采用基于流的、以事件驱动的架构。事件是从 Agent 后端到前端 UI 的通信单位。在 .NET 中，每个协议事件都派生自 `BaseEvent`，并带有一个 `type` 鉴别符。

## 事件类型常量 {#event-type-constants}

`AGUIEventTypes` 定义了 SCREAMING\_SNAKE\_CASE 的传输鉴别符：

```csharp
AGUIEventTypes.RunStarted; // "RUN_STARTED"
AGUIEventTypes.RunFinished; // "RUN_FINISHED"
AGUIEventTypes.RunError; // "RUN_ERROR"
AGUIEventTypes.StepStarted; // "STEP_STARTED"
AGUIEventTypes.StepFinished; // "STEP_FINISHED"
AGUIEventTypes.TextMessageStart; // "TEXT_MESSAGE_START"
AGUIEventTypes.TextMessageContent; // "TEXT_MESSAGE_CONTENT"
AGUIEventTypes.TextMessageEnd; // "TEXT_MESSAGE_END"
AGUIEventTypes.ToolCallStart; // "TOOL_CALL_START"
AGUIEventTypes.ToolCallArgs; // "TOOL_CALL_ARGS"
AGUIEventTypes.ToolCallEnd; // "TOOL_CALL_END"
AGUIEventTypes.ToolCallResult; // "TOOL_CALL_RESULT"
AGUIEventTypes.StateSnapshot; // "STATE_SNAPSHOT"
AGUIEventTypes.StateDelta; // "STATE_DELTA"
AGUIEventTypes.MessagesSnapshot; // "MESSAGES_SNAPSHOT"
AGUIEventTypes.ActivitySnapshot; // "ACTIVITY_SNAPSHOT"
AGUIEventTypes.ActivityDelta; // "ACTIVITY_DELTA"
AGUIEventTypes.ReasoningStart; // "REASONING_START"
AGUIEventTypes.ReasoningMessageStart; // "REASONING_MESSAGE_START"
AGUIEventTypes.ReasoningMessageContent; // "REASONING_MESSAGE_CONTENT"
AGUIEventTypes.ReasoningMessageEnd; // "REASONING_MESSAGE_END"
AGUIEventTypes.ReasoningMessageChunk; // "REASONING_MESSAGE_CHUNK"
AGUIEventTypes.ReasoningEnd; // "REASONING_END"
AGUIEventTypes.ReasoningEncryptedValue; // "REASONING_ENCRYPTED_VALUE"
AGUIEventTypes.Raw; // "RAW"
AGUIEventTypes.Custom; // "CUSTOM"
```

## BaseEvent

所有事件都继承自 `BaseEvent`。

```csharp
public abstract class BaseEvent
{
    public abstract string Type { get; } // "type"
    public long? Timestamp { get; set; } // "timestamp"
    public JsonElement? RawEvent { get; set; } // "rawEvent"
    public JsonElement? Metadata { get; set; } // "metadata"
}
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `string` | 事件鉴别符 |
| `Timestamp` | `timestamp` | `long?` | 可选的事件时间戳 |
| `RawEvent` | `rawEvent` | `JsonElement?` | 可选的原始事件数据 |
| `Metadata` | `metadata` | `JsonElement?` | 可选的额外信息，按键开放 |

`Metadata` 按键开放：任意 JSON 值都允许出现在某个键下，包括 `null`。对象可以缺失，但存在的对象绝不为 `null`——显式的 `null` 会被读回为缺失，缺失的对象会从传输中省略，而不是序列化为 `null`。`AGUIMetadata.ReservedKey`（`"ag-ui"`）保留给 AG-UI 自用。

## 生命周期事件 {#lifecycle-events}

生命周期事件表示运行和步骤的生命周期。

### RunStartedEvent

表示 Agent 运行的开始。

```csharp
var evt = new RunStartedEvent
{
    ThreadId = "thread-1",
    RunId = "run-1",
    ParentRunId = "run-0",
    Input = input,
    ProtocolVersion = AGUIProtocol.Version
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"RUN_STARTED"` | 事件鉴别符 |
| `ThreadId` | `threadId` | `string` | 会话线程 ID |
| `RunId` | `runId` | `string` | Agent 运行 ID |
| `ParentRunId` | `parentRunId` | `string?` | 可选的父运行 ID |
| `Input` | `input` | `RunAgentInput?` | 该运行的可选输入负载 |
| `ProtocolVersion` | `protocolVersion` | `string?` | 生产者使用的 AG-UI 协议版本。在每个手工构建的事件上都应设为 `AGUIProtocol.Version`（`"1.0"`）；不带该版本的流会按 1.0 之前读取 |

### RunFinishedEvent

表示 Agent 运行的完成。

```csharp
var evt = new RunFinishedEvent
{
    ThreadId = "thread-1",
    RunId = "run-1",
    Outcome = new RunFinishedSuccessOutcome()
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"RUN_FINISHED"` | 事件鉴别符 |
| `ThreadId` | `threadId` | `string` | 会话线程 ID |
| `RunId` | `runId` | `string` | Agent 运行 ID |
| `Result` | `result` | `JsonElement?` | 可选的运行结果 |
| `Outcome` | `outcome` | `RunFinishedOutcome?` | 可选的类型化结果 |
| `Usage` | `usage` | `IList<TokenUsage>?` | 该运行的可选 token 使用量 |

`RunFinishedOutcome` 是一个多态值，`type: "success"` 或 `type: "interrupt"`。`RunFinishedInterruptOutcome` 携带 `interrupts`，即 `IList<AGUIInterrupt>`。

`Usage` 在 [TokenUsage](#tokenusage) 下描述。

### RunErrorEvent

表示 Agent 运行期间发生的错误。

```csharp
var evt = new RunErrorEvent
{
    Message = "The model request failed.",
    Code = "model_error"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"RUN_ERROR"` | 事件鉴别符 |
| `Message` | `message` | `string` | 错误消息 |
| `Code` | `code` | `string?` | 可选的错误代码 |
| `Usage` | `usage` | `IList<TokenUsage>?` | 失败前累积的可选部分使用量 |

### TokenUsage

由两个终止运行事件携带的、提供方报告的 token 使用量。每个 `(provider, model)` 对一个条目，因此调用多个模型的运行会将它们分开保留；只需要总量的消费者可以对各条目求和。

```csharp
var evt = new RunFinishedEvent
{
    ThreadId = "thread-1",
    RunId = "run-1",
    Outcome = new RunFinishedSuccessOutcome(),
    Usage =
    [
        new TokenUsage
        {
            Provider = "openai",
            Model = "gpt-4o",
            InputTokens = 658,
            OutputTokens = 188,
            TotalTokens = 846
        }
    ]
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Provider` | `provider` | `string?` | 处理请求的提供方 |
| `Model` | `model` | `string?` | 处理请求的模型 |
| `InputTokens` | `inputTokens` | `long?` | 所有输入 token，包含缓存读取和写入 |
| `OutputTokens` | `outputTokens` | `long?` | 所有输出 token，包含推理 |
| `TotalTokens` | `totalTokens` | `long?` | `inputTokens` 加上 `outputTokens` |
| `ReasoningTokens` | `reasoningTokens` | `long?` | 用于推理的输出 token；属于 `outputTokens` 的一部分 |
| `CachedInputTokens` | `cachedInputTokens` | `long?` | 从提示词缓存读取的输入 token；属于 `inputTokens` 的一部分 |
| `CacheWriteInputTokens` | `cacheWriteInputTokens` | `long?` | 写入提示词缓存的输入 token；属于 `inputTokens` 的一部分。`Microsoft.Extensions.AI` 没有针对它的一等属性，因此 `AGUI.Server` 从 `UsageDetails.AdditionalCounts["CacheWriteInputTokens"]` 读取，`AGUI.Client` 则写入到那里 |

每个字段都是可选的。null 计数表示提供方未报告该项，这与报告为零不同——因此 `usage` 绝不会捏造提供方未给出的计数。该类型按设计仅含数值：它不携带提示词、补全内容、消息、工具参数或线程/运行/用户标识符。

使用 `AGUI.Server` 托管时，Microsoft.Extensions.AI 以 `UsageContent` 报告的使用量会被自动累积并附加到终止事件。`ModelId` 提供模型标签；用 `AGUIStreamOptions.WithUsageProvider("openai")` 设置提供方标签。

### StepStartedEvent

表示命名步骤的开始。

```csharp
var evt = new StepStartedEvent { StepName = "plan" };
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"STEP_STARTED"` | 事件鉴别符 |
| `StepName` | `stepName` | `string` | 步骤名称 |

### StepFinishedEvent

表示命名步骤的完成。

```csharp
var evt = new StepFinishedEvent { StepName = "plan" };
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"STEP_FINISHED"` | 事件鉴别符 |
| `StepName` | `stepName` | `string` | 步骤名称 |

## 文本消息事件 {#text-message-events}

文本消息事件以开始/内容/结束序列流式传输助手文本。

### TextMessageStartEvent

```csharp
var evt = new TextMessageStartEvent
{
    MessageId = "msg-1",
    Role = AGUIRoles.Assistant,
    Name = "assistant"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"TEXT_MESSAGE_START"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 消息 ID |
| `Role` | `role` | `string` | 消息角色，通常为 `"assistant"` |
| `Name` | `name` | `string?` | 可选的发送者名称 |

### TextMessageContentEvent

```csharp
var evt = new TextMessageContentEvent
{
    MessageId = "msg-1",
    Delta = "Hello"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"TEXT_MESSAGE_CONTENT"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 开始事件中的消息 ID |
| `Delta` | `delta` | `string` | 文本增量 |

### TextMessageEndEvent

```csharp
var evt = new TextMessageEndEvent { MessageId = "msg-1" };
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"TEXT_MESSAGE_END"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 开始事件中的消息 ID |

## 工具调用事件 {#tool-call-events}

工具调用事件流式传输工具调用参数以及可选的服务端结果。

### ToolCallStartEvent

```csharp
var evt = new ToolCallStartEvent
{
    ParentMessageId = "msg-1",
    ToolCallId = "call-1",
    ToolCallName = "get_weather"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"TOOL_CALL_START"` | 事件鉴别符 |
| `ParentMessageId` | `parentMessageId` | `string?` | 可选的父助手消息 ID |
| `ToolCallId` | `toolCallId` | `string` | 工具调用 ID |
| `ToolCallName` | `toolCallName` | `string` | 工具名称 |

### ToolCallArgsEvent

```csharp
var evt = new ToolCallArgsEvent
{
    ToolCallId = "call-1",
    Delta = """{"city":"Seattle"}"""
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"TOOL_CALL_ARGS"` | 事件鉴别符 |
| `ToolCallId` | `toolCallId` | `string` | 工具调用 ID |
| `Delta` | `delta` | `string` | 参数 JSON 分块 |

### ToolCallEndEvent

```csharp
var evt = new ToolCallEndEvent { ToolCallId = "call-1" };
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"TOOL_CALL_END"` | 事件鉴别符 |
| `ToolCallId` | `toolCallId` | `string` | 工具调用 ID |

### ToolCallResultEvent

```csharp
var evt = new ToolCallResultEvent
{
    MessageId = "tool-msg-1",
    ToolCallId = "call-1",
    Content = """{"temperature":72}""",
    Role = AGUIRoles.Tool
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"TOOL_CALL_RESULT"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 工具结果消息 ID |
| `ToolCallId` | `toolCallId` | `string` | 工具调用 ID |
| `Content` | `content` | `string` | 工具结果内容 |
| `Role` | `role` | `string?` | 可选角色，通常为 `"tool"` |

## 状态管理事件 {#state-management-events}

状态事件同步前端状态和消息历史。

### StateSnapshotEvent

提供完整的状态快照。

```csharp
var evt = new StateSnapshotEvent
{
    Snapshot = JsonDocument.Parse("""{"draft":"hello"}""").RootElement.Clone()
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"STATE_SNAPSHOT"` | 事件鉴别符 |
| `Snapshot` | `snapshot` | `JsonElement` | 完整的状态值 |

### StateDeltaEvent

提供增量状态变更，通常以 JSON Patch 操作表示。

```csharp
var evt = new StateDeltaEvent
{
    Delta = JsonDocument.Parse("""
        [{ "op": "replace", "path": "/draft", "value": "hello world" }]
        """).RootElement.Clone()
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"STATE_DELTA"` | 事件鉴别符 |
| `Delta` | `delta` | `JsonElement` | 状态增量负载 |

### MessagesSnapshotEvent

用服务端的视图替换前端会话历史。

```csharp
var evt = new MessagesSnapshotEvent
{
    Messages =
    [
        new AGUIUserMessage { Id = "user-1", Content = "Hello" }
    ]
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"MESSAGES_SNAPSHOT"` | 事件鉴别符 |
| `Messages` | `messages` | `IList<AGUIMessage>` | 完整的消息列表 |

## 推理事件 {#reasoning-events}

推理事件暴露模型或 Agent 的推理流。它们可以在消息历史中创建和更新 `AGUIReasoningMessage` 条目。

### ReasoningStartEvent

```csharp
var evt = new ReasoningStartEvent { MessageId = "reasoning-1" };
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"REASONING_START"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 推理阶段 ID |

### ReasoningMessageStartEvent

```csharp
var evt = new ReasoningMessageStartEvent
{
    MessageId = "reasoning-1",
    Role = AGUIRoles.Reasoning
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"REASONING_MESSAGE_START"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 推理消息 ID |
| `Role` | `role` | `string` | 默认为 `"reasoning"` |

### ReasoningMessageContentEvent

```csharp
var evt = new ReasoningMessageContentEvent
{
    MessageId = "reasoning-1",
    Delta = "Checking constraints..."
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"REASONING_MESSAGE_CONTENT"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 推理消息 ID |
| `Delta` | `delta` | `string` | 推理内容增量 |

### ReasoningMessageEndEvent

```csharp
var evt = new ReasoningMessageEndEvent { MessageId = "reasoning-1" };
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"REASONING_MESSAGE_END"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 推理消息 ID |

### ReasoningMessageChunkEvent

带可选字段的紧凑推理消息分块事件。

```csharp
var evt = new ReasoningMessageChunkEvent
{
    MessageId = "reasoning-1",
    Delta = "Partial reasoning..."
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"REASONING_MESSAGE_CHUNK"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string?` | 可选的推理消息 ID |
| `Delta` | `delta` | `string?` | 可选的推理内容增量 |

### ReasoningEndEvent

```csharp
var evt = new ReasoningEndEvent { MessageId = "reasoning-1" };
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"REASONING_END"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 推理阶段 ID |

### ReasoningEncryptedValueEvent

将加密值附加到消息或工具调用。

```csharp
var evt = new ReasoningEncryptedValueEvent
{
    Subtype = "message",
    EntityId = "reasoning-1",
    EncryptedValue = "opaque-token"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"REASONING_ENCRYPTED_VALUE"` | 事件鉴别符 |
| `Subtype` | `subtype` | `string` | 实体子类型，例如 `"message"` 或 `"tool-call"` |
| `EntityId` | `entityId` | `string` | 消息或工具调用 ID |
| `EncryptedValue` | `encryptedValue` | `string` | 不透明的加密值 |

## 活动事件 {#activity-events}

活动事件为 UI 渲染器携带结构化的进度状态。

### ActivitySnapshotEvent

```csharp
var evt = new ActivitySnapshotEvent
{
    MessageId = "activity-1",
    ActivityType = "PLAN",
    Content = JsonDocument.Parse("""{"status":"running"}""").RootElement.Clone(),
    Replace = true
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"ACTIVITY_SNAPSHOT"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 活动消息 ID |
| `ActivityType` | `activityType` | `string` | 活动鉴别符 |
| `Content` | `content` | `JsonElement` | 结构化的活动内容 |
| `Replace` | `replace` | `bool?` | 可选的替换/合并提示 |

### ActivityDeltaEvent

```csharp
var evt = new ActivityDeltaEvent
{
    MessageId = "activity-1",
    ActivityType = "PLAN",
    Patch = JsonDocument.Parse("""
        [{ "op": "replace", "path": "/status", "value": "done" }]
        """).RootElement.Clone()
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"ACTIVITY_DELTA"` | 事件鉴别符 |
| `MessageId` | `messageId` | `string` | 活动消息 ID |
| `ActivityType` | `activityType` | `string` | 活动鉴别符 |
| `Patch` | `patch` | `JsonElement` | 活动 JSON Patch 负载 |

## 子代理事件 {#subagent-events}

这些事件报告 Agent 将工作委派给子代理，因此前端可以把输出归因到产生它的子代理。归因本身通过大多数其他事件类型上的可选 `SubagentRunId` 传递。

`SubagentRunId` 标识的是**一次调用**，而不是可复用的子代理定义——同一个子代理运行两次会产生两个不同的值。完整模型参见[子代理](../../../../concepts/subagents/)。

### SubagentStartedEvent

宣布一次新的子代理调用，并为其命名以供显示。

```csharp
var evt = new SubagentStartedEvent
{
    SubagentRunId = "sub-1",
    Name = "researcher",
    Description = "Searches for supporting sources"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"SUBAGENT_STARTED"` | 事件鉴别符 |
| `SubagentRunId` | `subagentRunId` | `string` | 本次调用的不透明 id |
| `Name` | `name` | `string` | 声明的子代理名称，用于显示 |
| `Description` | `description` | `string?` | 可选描述 |
| `ParentSubagentRunId` | `parentSubagentRunId` | `string?` | 嵌套时的外层子代理 |
| `ParentToolCallId` | `parentToolCallId` | `string?` | 派生此子代理的工具调用 |
| `ParentMessageId` | `parentMessageId` | `string?` | 持有该工具调用的消息 |

### SubagentFinishedEvent

将一次子代理调用标记为已完成。

```csharp
var evt = new SubagentFinishedEvent { SubagentRunId = "sub-1" };
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"SUBAGENT_FINISHED"` | 事件鉴别符 |
| `SubagentRunId` | `subagentRunId` | `string` | 与 `SubagentStartedEvent` 中的 id 匹配 |
| `Result` | `result` | `object?` | 可选负载，对应 `RunFinishedEvent.Result` |
| `Outcome` | `outcome` | `SubagentFinishedOutcome?` | `SubagentFinishedSuccessOutcome` 或 `SubagentFinishedSuspendedOutcome`（带可选 `InterruptIds`）；`null` 表示成功（旧式读法）。Suspended 表示子代理已设检查点，等待外部输入；`InterruptIds` 指明哪些运行级中断的应答可恢复它。 |

### SubagentErrorEvent

将一次子代理调用标记为失败。

```csharp
var evt = new SubagentErrorEvent
{
    SubagentRunId = "sub-1",
    Message = "Search backend unavailable"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"SUBAGENT_ERROR"` | 事件鉴别符 |
| `SubagentRunId` | `subagentRunId` | `string` | 与 `SubagentStartedEvent` 中的 id 匹配 |
| `Message` | `message` | `string` | 人类可读的错误消息 |
| `Code` | `code` | `string?` | 可选的错误代码 |

### 其他事件上的归因 {#attribution-on-other-events}

大多数事件类型都提供可选的 `SubagentRunId`。不带该字段的事件属于父 Agent，因此从不设置该字段的流的行为与子代理出现之前完全一致。

`RunStartedEvent`、`RunFinishedEvent` 和 `RunErrorEvent` 不可归因——它们描述的是整个运行。`MessagesSnapshotEvent` 则改为按消息携带归因。

`StateSnapshotEvent` 和 `StateDeltaEvent` 可以归因，但它们的归因是来源信息而非所有权——它记录是哪个子代理产生了更新。状态仍以运行为作用域，因此带归因的快照或增量与不带归因的一样，都会应用到该运行唯一的状态文档上。

当事件被转换为 `Microsoft.Extensions.AI` 类型时，归因会保留在 `ChatMessage.AdditionalProperties` 的 `agui.subagentRunId` 键下，因为这些类型没有专门用于它的字段。

## 特殊事件 {#special-events}

### RawEvent

透传未处理的外部数据。

```csharp
var evt = new RawEvent
{
    Event = JsonDocument.Parse("""{"provider":"example","event":"token"}""").RootElement.Clone(),
    Source = "provider"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"RAW"` | 事件鉴别符 |
| `Event` | `event` | `JsonElement` | 原始负载 |
| `Source` | `source` | `string?` | 可选的来源标识符 |

### CustomEvent

携带应用特定的数据。

```csharp
var evt = new CustomEvent
{
    Name = "progress",
    Value = JsonDocument.Parse("""{"percent":50}""").RootElement.Clone()
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"CUSTOM"` | 事件鉴别符 |
| `Name` | `name` | `string` | 自定义事件名称 |
| `Value` | `value` | `JsonElement?` | 可选的自定义负载 |

## 序列化 {#serialization}

`BaseEvent` 使用基于 `type` 字段的鉴别式 JSON 转换器。所有具体事件类型都注册在 `AGUIJsonSerializerContext` 中。

```csharp
BaseEvent evt = new TextMessageContentEvent
{
    MessageId = "msg-1",
    Delta = "Hello"
};

var json = JsonSerializer.Serialize(
    evt,
    AGUIJsonSerializerContext.Default.BaseEvent);
```

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/dotnet/abstractions/events)
