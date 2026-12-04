---
title: "类型"
linkTitle: "类型"
weight: 20
date: 2026-12-02
description: >
  AGUI.Abstractions 中协议类型的文档。
---

> AGUI.Abstractions 中协议类型的文档


`AGUI.Abstractions` 包含 AG-UI .NET 客户端和服务端共享的协议模型。JSON 传输名称为 camelCase，与 AG-UI 协议一致。

## RunAgentInput

`RunAgentInput` 是运行 Agent 的请求负载。在 HTTP API 中，它是 `POST` 请求的请求体。

```csharp
using System.Text.Json;
using AGUI.Abstractions;

var input = new RunAgentInput
{
    ThreadId = "thread-1",
    RunId = "run-1",
    Messages =
    [
        new AGUIUserMessage
        {
            Id = "msg-1",
            Content = "Hello!"
        }
    ],
    Tools =
    [
        new AGUITool
        {
            Name = "get_weather",
            Description = "Get the weather for a city",
            Parameters = JsonDocument.Parse("""
                {
                  "type": "object",
                  "properties": {
                    "city": { "type": "string" }
                  },
                  "required": ["city"]
                }
                """).RootElement.Clone()
        }
    ]
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `ThreadId` | `threadId` | `string` | 会话线程的 ID |
| `RunId` | `runId` | `string` | 当前运行的 ID |
| `ParentRunId` | `parentRunId` | `string?` | 用于分支或时间旅行的可选谱系指针 |
| `Messages` | `messages` | `IList<AGUIMessage>` | 会话消息 |
| `Tools` | `tools` | `IList<AGUITool>?` | Agent 可用的工具 |
| `State` | `state` | `JsonElement?` | 当前前端或 Agent 状态 |
| `Resume` | `resume` | `IList<AGUIResume>?` | 用于被中断运行的恢复负载 |
| `Context` | `context` | `IList<AGUIContext>?` | 提供给 Agent 的上下文对象 |
| `ForwardedProperties` | `forwardedProps` | `JsonElement` | 客户端转发的附加属性 |

## AGUIResume

`RunAgentInput.Resume` 中按中断逐项给出的响应，用于回应上一次运行中的某个中断。完整的恢复约定参见[中断](../../../../concepts/interrupts/#resuming-a-run)。

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `InterruptId` | `interruptId` | `string` | 本条记录所对应的中断 ID |
| `Status` | `status` | `string` | 用户已响应则为 `ResumeStatus.Resolved`，放弃则为 `ResumeStatus.Cancelled` |
| `Payload` | `payload` | `JsonElement?` | 响应本身，会依据中断的 `responseSchema` 进行校验 |
| `Metadata` | `metadata` | `JsonElement?` | 关于该响应的信封数据——签名、路由键——绝不是答案本身 |

`Metadata` 遵循协议中其他所有位置元数据的相同约定：键开放，任意 JSON 值都允许出现在某个键下，包括 `null`；对象本身可以缺失或是对象，但在传输上绝不为 `null`；`ag-ui` 键（`AGUIMetadata.ReservedKey`）保留。恢复条目是请求字段，因此不会向其中合并任何内容；参见[元数据](../../../../concepts/metadata/#resume-entries)。对于非工具中断，托管层会将其带到 `InterruptResponseContent.Metadata` 上，`AGUIChatClient` 会把它从 `InterruptResponseContent` 复制到它发送的条目上。工具审批条目通过 MEAI 自身的审批内容类型转换，这些类型没有元数据表面——如果需要在那里读取元数据，请从 `RunAgentInput.Resume` 的原始条目中读取。

## 消息类型 {#message-types}

消息构成一个以 `AGUIMessage` 为根的封闭层次结构。基类型只携带每个角色共有的字段：`Id`、`Role` 和 `Metadata`。诸如 `content`、`name`、`encryptedValue`、`toolCalls` 和 `toolCallId` 等角色专属属性声明在密封的角色类上。

> [!NOTE]
>
> 每个消息角色以及 `AGUIToolCall` 都携带 `Metadata`（`JsonElement?`，JSON 字段
> `metadata`），为简洁起见，下表省略了它。它按键开放——任意 JSON 值都允许出现
> 在某个键下，包括 `null`——对象本身可以缺失，但绝不为 `null`。
> `AGUIMetadata.ReservedKey`（`"ag-ui"`）保留给 AG-UI 自用。消息从事件构建时会
> 累积元数据，工具调用事件则会累积到工具调用本身；合并规则参见
> [元数据](../../../../concepts/metadata/)。

```csharp
public abstract class AGUIMessage
{
    public string? Id { get; set; } // "id"
    public abstract string Role { get; } // "role"
    public JsonElement? Metadata { get; set; } // "metadata"
}
```

### 角色 {#roles}

`Role` 属性返回 `AGUIRoles` 中的一个小写常量：

| 常量 | JSON 值 |
| - | - |
| `AGUIRoles.Developer` | `developer` |
| `AGUIRoles.System` | `system` |
| `AGUIRoles.Assistant` | `assistant` |
| `AGUIRoles.User` | `user` |
| `AGUIRoles.Tool` | `tool` |
| `AGUIRoles.Activity` | `activity` |
| `AGUIRoles.Reasoning` | `reasoning` |

### AGUIDeveloperMessage

```csharp
var message = new AGUIDeveloperMessage
{
    Id = "dev-1",
    Content = "Prefer concise answers.",
    Name = "policy"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Id` | `id` | `string?` | 消息 ID |
| `Role` | `role` | `"developer"` | 固定的角色鉴别符 |
| `Content` | `content` | `string` | 开发者指令内容 |
| `Name` | `name` | `string?` | 可选的发送者名称 |
| `EncryptedValue` | `encryptedValue` | `string?` | 可选的不透明加密值 |

### AGUISystemMessage

```csharp
var message = new AGUISystemMessage
{
    Id = "sys-1",
    Content = "You are a helpful assistant.",
    Name = "system"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Id` | `id` | `string?` | 消息 ID |
| `Role` | `role` | `"system"` | 固定的角色鉴别符 |
| `Content` | `content` | `string` | 系统指令内容 |
| `Name` | `name` | `string?` | 可选的发送者名称 |
| `EncryptedValue` | `encryptedValue` | `string?` | 可选的不透明加密值 |

### AGUIAssistantMessage

```csharp
var message = new AGUIAssistantMessage
{
    Id = "asst-1",
    Content = "I can help with that.",
    ToolCalls =
    [
        new AGUIToolCall
        {
            Id = "call-1",
            Function = new AGUIToolCallFunction
            {
                Name = "get_weather",
                Arguments = """{"city":"Seattle"}"""
            }
        }
    ]
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Id` | `id` | `string?` | 消息 ID |
| `Role` | `role` | `"assistant"` | 固定的角色鉴别符 |
| `Content` | `content` | `string?` | 可选的助手文本 |
| `Name` | `name` | `string?` | 可选的助手名称 |
| `EncryptedValue` | `encryptedValue` | `string?` | 可选的不透明加密值 |
| `ToolCalls` | `toolCalls` | `IList<AGUIToolCall>?` | 该消息中发起的工具调用 |

### AGUIUserMessage

`AGUIUserMessage.Content` 是一个 `AGUIContent` 值。它为 AG-UI 传输联合 `string | InputContent[]` 建模。

```csharp
var textOnly = new AGUIUserMessage
{
    Id = "user-1",
    Content = "Summarize this image."
};

AGUIInputContent textPart = new AGUITextInputContent
{
    Text = "What is shown here?"
};

AGUIInputContent imagePart = new AGUIImageInputContent
{
    Source = new AGUIInputContentUrlSource
    {
        Value = "https://example.com/screen.png",
        MimeType = "image/png"
    }
};

var multimodal = new AGUIUserMessage
{
    Id = "user-2",
    Content = [textPart, imagePart]
};
```

`AGUIContent` 支持从 `string`、`List<AGUIInputContent>` 和 `AGUIInputContent[]` 的隐式转换。它还有集合构建器，因此 C# 集合表达式可用。读取时，它实现 `IReadOnlyList<AGUIInputContent>`；纯字符串会作为一个 `AGUITextInputContent` 片段暴露。

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Id` | `id` | `string?` | 消息 ID |
| `Role` | `role` | `"user"` | 固定的角色鉴别符 |
| `Content` | `content` | `AGUIContent` | 纯文本或有序的多模态片段 |
| `Name` | `name` | `string?` | 可选的用户名称 |
| `EncryptedValue` | `encryptedValue` | `string?` | 可选的不透明加密值 |

`AGUIInputContent` 层次结构参见[多模态输入](../multimodal-inputs/)。

### AGUIToolMessage

```csharp
var message = new AGUIToolMessage
{
    Id = "tool-msg-1",
    ToolCallId = "call-1",
    Content = """{"temperature":72}"""
};

// A result may also carry content parts — a document the tool returned, say.
var attachment = new AGUIToolMessage
{
    Id = "tool-msg-2",
    ToolCallId = "call-2",
    Content =
    [
        new AGUITextInputContent { Text = "Invoice attached." },
        new AGUIDocumentInputContent
        {
            Source = new AGUIInputContentUrlSource { Value = "https://example.com/INV-2291.pdf", MimeType = "application/pdf" },
        },
    ],
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Id` | `id` | `string?` | 消息 ID |
| `Role` | `role` | `"tool"` | 固定的角色鉴别符 |
| `Content` | `content` | `AGUIContent` | 工具结果：纯文本或有序内容片段，与用户消息上的一样 |
| `ToolCallId` | `toolCallId` | `string` | 该消息所回答的工具调用 ID |
| `Error` | `error` | `string?` | 可选的错误消息 |
| `EncryptedValue` | `encryptedValue` | `string?` | 可选的不透明加密值 |

### AGUIActivityMessage

```csharp
var message = new AGUIActivityMessage
{
    Id = "activity-1",
    ActivityType = "PLAN",
    Content = JsonDocument.Parse("""{"status":"running"}""").RootElement.Clone()
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Id` | `id` | `string?` | 消息 ID |
| `Role` | `role` | `"activity"` | 固定的角色鉴别符 |
| `ActivityType` | `activityType` | `string` | 用于选择渲染器的活动鉴别符 |
| `Content` | `content` | `JsonElement` | 结构化的活动负载 |

### AGUIReasoningMessage

```csharp
var message = new AGUIReasoningMessage
{
    Id = "reasoning-1",
    Content = "Thinking through the problem..."
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Id` | `id` | `string?` | 消息 ID |
| `Role` | `role` | `"reasoning"` | 固定的角色鉴别符 |
| `Content` | `content` | `string` | 推理文本 |
| `EncryptedValue` | `encryptedValue` | `string?` | 可选的不透明加密值 |

### AGUIToolCall

```csharp
var call = new AGUIToolCall
{
    Id = "call-1",
    Type = "function",
    Function = new AGUIToolCallFunction
    {
        Name = "get_weather",
        Arguments = """{"city":"Seattle"}"""
    }
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Id` | `id` | `string` | 工具调用 ID |
| `Type` | `type` | `string` | 工具调用类型；默认为 `"function"` |
| `Function` | `function` | `AGUIToolCallFunction` | 函数名称和 JSON 编码的参数 |
| `EncryptedValue` | `encryptedValue` | `string?` | 可选的不透明加密值 |

`AGUIToolCallFunction` 具有 `Name`（`name`）和 `Arguments`（`arguments`）。

## Context

`AGUIContext` 表示提供给 Agent 的一条上下文信息。

```csharp
var context = new AGUIContext
{
    Description = "Current customer tier",
    Value = "enterprise"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Description` | `description` | `string` | 对该上下文所代表内容的描述 |
| `Value` | `value` | `string` | 上下文值 |

## Tool

`AGUITool` 定义 Agent 可以调用的工具。

```csharp
var tool = new AGUITool
{
    Name = "get_weather",
    Description = "Get the weather for a city",
    Parameters = JsonDocument.Parse("""
        {
          "type": "object",
          "properties": {
            "city": { "type": "string" }
          },
          "required": ["city"]
        }
        """).RootElement.Clone(),
    Metadata = JsonDocument.Parse("""{"ui":"compact"}""").RootElement.Clone()
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Name` | `name` | `string` | 工具名称 |
| `Description` | `description` | `string?` | 可选的工具描述 |
| `Parameters` | `parameters` | `JsonElement` | 工具参数的 JSON Schema |
| `Metadata` | `metadata` | `JsonElement?` | 可选的任意工具元数据 |

## State

状态在 `RunAgentInput.State` 上表示为 `JsonElement?`，在 `StateSnapshotEvent` 和 `StateDeltaEvent` 中表示为 `JsonElement` 负载。

```csharp
input.State = JsonDocument.Parse("""{"draft":"hello"}""").RootElement.Clone();
```

状态的模式由 Agent 定义。协议只负责承载它。

## AgentCapabilities

`AgentCapabilities` 是 Agent 可以公布的结构化声明，使客户端可以发现其支持的能力。所有字段都是可选的。

```csharp
var capabilities = new AgentCapabilities
{
    Identity = new IdentityCapabilities
    {
        Name = "Support Agent",
        Version = "1.0.0"
    },
    Transport = new TransportCapabilities
    {
        Streaming = true,
        Resumable = true
    },
    Tools = new ToolsCapabilities
    {
        Supported = true,
        ClientProvided = true
    },
    Multimodal = new MultimodalCapabilities
    {
        Input = new MultimodalInputCapabilities
        {
            Image = true,
            Audio = true,
            Pdf = true
        }
    }
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Identity` | `identity` | `IdentityCapabilities?` | Agent 身份和元数据 |
| `Transport` | `transport` | `TransportCapabilities?` | 流式、WebSocket、二进制、推送和可恢复性支持 |
| `Tools` | `tools` | `ToolsCapabilities?` | 工具支持和工具调用配置 |
| `Output` | `output` | `OutputCapabilities?` | 结构化输出和受支持的 MIME 类型 |
| `State` | `state` | `StateCapabilities?` | 快照、增量、记忆和持久化支持 |
| `MultiAgent` | `multiAgent` | `MultiAgentCapabilities?` | 委派、交接和子 Agent 信息 |
| `Reasoning` | `reasoning` | `ReasoningCapabilities?` | 推理、流式传输和加密推理支持 |
| `Multimodal` | `multimodal` | `MultimodalCapabilities?` | 多模态输入和输出支持 |
| `Execution` | `execution` | `ExecutionCapabilities?` | 代码执行以及迭代/时间限制 |
| `HumanInTheLoop` | `humanInTheLoop` | `HumanInTheLoopCapabilities?` | 审批、干预、反馈、中断和带编辑的审批 |
| `Custom` | `custom` | `JsonElement?` | 集成特定的能力，按键开放；使用 `JsonSerializer.SerializeToElement(...)` 构建 |

协议级概念和使用模式参见[能力](../../../../concepts/capabilities/)。

## 序列化 {#serialization}

所有协议类型都注册在 `AGUIJsonSerializerContext` 中，这是一个源生成的 `JsonSerializerContext`。在对 AOT 敏感的代码中序列化协议类型时请使用它。

```csharp
var json = JsonSerializer.Serialize(
    input,
    AGUIJsonSerializerContext.Default.RunAgentInput);
```

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/dotnet/abstractions/types)
