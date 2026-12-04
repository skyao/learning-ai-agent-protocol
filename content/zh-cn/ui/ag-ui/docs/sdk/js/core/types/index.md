---
title: "类型"
linkTitle: "类型"
weight: 20
date: 2026-12-02
description: >
  Agent User Interaction Protocol SDK 中使用的核心类型文档。
---

> Agent User Interaction Protocol SDK 中使用的核心类型文档


Agent User Interaction Protocol SDK 构建在一组核心类型之上，这些类型表示整个系统中所使用的基本结构。本页记录这些类型及其属性。

## RunAgentInput

运行 Agent 的输入参数。在 HTTP API 中，这是 `POST` 请求的请求体。

`tools` 包含客户端为本次运行提供的工具。后端定义的工具应保留在后端 Agent 或框架配置中，并可通过 Agent 能力单独公布。

```typescript
type RunAgentInput = {
  threadId: string
  runId: string
  parentRunId?: string
  state?: any // 缺省表示“无状态”；裸 null 也会被读作缺省
  messages: Message[]
  tools: Tool[]
  context: Context[]
  forwardedProps: any
  resume?: ResumeEntry[]
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `threadId` | `string` | 会话线程的 ID |
| `runId` | `string` | 当前运行的 ID |
| `parentRunId` | `string (optional)` | 派生本次运行的运行 ID |
| `state` | `any (optional)` | Agent 的当前状态；缺省表示“无状态”，裸 `null` 也会被读作缺省 |
| `messages` | `Message[]` | 会话中的消息数组 |
| `tools` | `Tool[]` | 本次运行可用的、由客户端提供的工具 |
| `context` | `Context[]` | 提供给 Agent 的上下文对象数组 |
| `forwardedProps` | `any` | 转发给 Agent 的附加属性 |
| `resume` | `ResumeEntry[] (optional)` | 以中断结果结束的运行，其恢复所需的逐中断响应 |

## ResumeEntry

`RunAgentInput.resume` 中的一条逐中断响应，用于处理上一次运行中的某个中断。完整的恢复约定参见[中断](../../../../concepts/interrupts/#resuming-a-run)。

```typescript
type ResumeEntry = {
  interruptId: string
  status: "resolved" | "cancelled"
  payload?: any
  metadata?: Record<string, any>
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `interruptId` | `string` | 本条记录所处理的中断 ID |
| `status` | `"resolved" \| "cancelled"` | 用户是响应了该中断还是放弃了它 |
| `payload` | `any (optional)` | 响应本身，会依据该中断的 `responseSchema` 进行校验 |
| `metadata` | `Record<string, any> (optional)` | 关于该响应的信封数据 —— 签名、路由键 —— 而不是答案本身 |

`metadata` 遵循协议中其他各处元数据的相同约定：按键开放，任意键下允许任意 JSON 值（包括 `null`），对象本身缺省或为对象但绝不为 `null`，且 `ag-ui` 键为保留键。恢复条目是请求字段，因此不会有任何内容合并到其中；参见[元数据](../../../../concepts/metadata/#resume-entries)。

## 消息类型 {#message-types}

SDK 包含若干消息类型，表示系统中不同种类的消息。

> [!NOTE]
>
> 每种消息类型都携带一个可选的 `metadata` 对象
> （`Record<string, any>`），`ToolCall` 也是如此。为简明起见，下文的
> 各类型表格中均省略了它们。
> 它按键开放 —— 任意键下允许任意 JSON 值，包括 `null` ——
> 且对象本身可以缺省，但绝不为 `null`。`ag-ui` 键为
> AG-UI 自身使用而保留。元数据会随着消息由其事件构建而不断累积；
> 合并规则参见[元数据](../../../../concepts/metadata/)。

### Role

表示消息发送者可能具有的角色。

```typescript
type Role =
  | "developer"
  | "system"
  | "assistant"
  | "user"
  | "tool"
  | "activity"
  | "reasoning"
```

### DeveloperMessage

表示来自开发者的消息。

```typescript
type DeveloperMessage = {
  id: string
  role: "developer"
  content: string
  name?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `string` | 消息的唯一标识符 |
| `role` | `"developer"` | 消息发送者的角色，固定为 "developer" |
| `content` | `string` | 消息的文本内容（必填） |
| `name` | `string` | 发送者的可选名称 |

### SystemMessage

表示系统消息。

```typescript
type SystemMessage = {
  id: string
  role: "system"
  content: string
  name?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `string` | 消息的唯一标识符 |
| `role` | `"system"` | 消息发送者的角色，固定为 "system" |
| `content` | `string` | 消息的文本内容（必填） |
| `name` | `string` | 发送者的可选名称 |

### AssistantMessage

表示来自助手的消息。

```typescript
type AssistantMessage = {
  id: string
  role: "assistant"
  content?: string
  name?: string
  toolCalls?: ToolCall[]
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `string` | 消息的唯一标识符 |
| `role` | `"assistant"` | 消息发送者的角色，固定为 "assistant" |
| `content` | `string` (optional) | 消息的文本内容 |
| `name` | `string` (optional) | 发送者的名称 |
| `toolCalls` | `ToolCall[]` (optional) | 本条消息中发起的工具调用 |

### UserMessage

表示来自用户的消息。

```typescript
type UserMessage = {
  id: string
  role: "user"
  content: string | ContentPart[]
  name?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `string` | 消息的唯一标识符 |
| `role` | `"user"` | 消息发送者的角色，固定为 "user" |
| `content` | `string \| ContentPart[]` | 纯文本，或多模态内容片段的有序数组 |
| `name` | `string` | 发送者的可选名称 |

### ContentPart

受支持内容片段的联合类型。同样的片段会出现在 `UserMessage`
和 `ToolMessage` 上：工具结果是字符串或它们的列表。每个片段
都可以携带一个可选的 `id`；`metadata` 不受约束，文本
搜索命中结果正是在此保留其来源和标题。

```typescript
type ContentPart = TextPart | ImagePart | AudioPart | VideoPart | DocumentPart
```

### PartSource

```typescript
type PartSource = DataSource | UrlSource | FileSource

type DataSource = {
  type: "data"
  value: string
  mimeType: string
}

type UrlSource = {
  type: "url"
  value: string
  mimeType?: string
}

type FileSource = {
  type: "file"
  value: string // 句柄，与提供方签发时完全一致
  provider?: string // 签发方，例如 "openai"、"anthropic"、"google"
  mimeType?: string
}
```

`FileSource` 指向已经存在于模型提供方处的字节 —— 例如
OpenAI 或 Anthropic 的文件 ID、Gemini 文件 URI。不会抓取任何内容，`value`
是不透明的：Agent 将其交给自己的提供方，或丢弃该片段，而绝不会
把它当作 URL 处理。

### TextPart

```typescript
type TextPart = {
  type: "text"
  id?: string
  text: string
  metadata?: unknown
}
```

### ImagePart

```typescript
type ImagePart = {
  type: "image"
  id?: string
  source: PartSource
  metadata?: unknown
}
```

### AudioPart

```typescript
type AudioPart = {
  type: "audio"
  id?: string
  source: PartSource
  metadata?: unknown
}
```

### VideoPart

```typescript
type VideoPart = {
  type: "video"
  id?: string
  source: PartSource
  metadata?: unknown
}
```

### DocumentPart

```typescript
type DocumentPart = {
  type: "document"
  id?: string
  source: PartSource
  metadata?: unknown
}
```

### ToolMessage

表示来自工具的消息。

```typescript
type ToolMessage = {
  id: string
  content: string | ContentPart[]
  role: "tool"
  toolCallId: string
  error?: string
  encryptedValue?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `string` | 消息的唯一标识符 |
| `content` | `string` | 消息的文本内容 |
| `role` | `"tool"` | 消息发送者的角色，固定为 "tool" |
| `toolCallId` | `string` | 本条消息所响应的工具调用 ID |
| `error` | `string` (optional) | 工具调用失败时的错误消息 |
| `encryptedValue` | `string` (optional) | 通过签名附加的可选加密值 |

### ActivityMessage

表示在聊天消息之间发出的结构化活动进度。

```typescript
type ActivityMessage = {
  id: string
  role: "activity"
  activityType: string
  content: Record<string, any>
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `string` | 活动消息的唯一标识符 |
| `role` | `"activity"` | 固定判别符，用于将该消息标识为活动 |
| `activityType` | `string` | 用于选择渲染器的活动判别符 |
| `content` | `Record<string, any>` | 表示活动状态的结构化载荷 |

### ReasoningMessage

表示来自 Agent 内部思考过程的推理/思考消息。

```typescript
type ReasoningMessage = {
  id: string
  role: "reasoning"
  content: string
  encryptedValue?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `string` | 推理消息的唯一标识符 |
| `role` | `"reasoning"` | 固定判别符，用于标识推理角色 |
| `content` | `string` | 推理/思考内容 |
| `encryptedValue` | `string` (optional) | 通过签名附加的可选加密值 |

### Message

表示系统中任意类型消息的联合类型。

```typescript
type Message =
  | DeveloperMessage
  | SystemMessage
  | AssistantMessage
  | UserMessage
  | ToolMessage
  | ActivityMessage
  | ReasoningMessage
```

### ToolCall

表示 Agent 发起的工具调用。

```typescript
type ToolCall = {
  id: string
  type: "function"
  function: FunctionCall
  encryptedValue?: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `string` | 工具调用的唯一标识符 |
| `type` | `"function"` | 工具调用的类型，始终为 "function" |
| `function` | `FunctionCall` | 被调用函数的详细信息 |
| `encryptedValue` | `string` (optional) | 通过签名附加的可选加密值 |

#### FunctionCall

表示工具调用中的函数名和参数。

```typescript
type FunctionCall = {
  name: string
  arguments: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `name` | `string` | 要调用的函数名称 |
| `arguments` | `string` | 传给函数参数的 JSON 编码字符串 |

## Context

表示提供给 Agent 的一条上下文信息。

```typescript
type Context = {
  description: string
  value: string
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `description` | `string` | 对该上下文所表示内容的描述 |
| `value` | `string` | 实际的上下文值 |

## Tool

定义 Agent 可以调用的工具。

```typescript
type Tool = {
  name: string
  description: string
  parameters: any // JSON Schema
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `name` | `string` | 工具的名称 |
| `description` | `string` | 对该工具功能的描述 |
| `parameters` | `any` | 定义该工具参数的 JSON Schema |

## State

表示 Agent 在执行期间的状态。

```typescript
type State = any
```

状态类型是灵活的，可以保存 Agent 实现所需的任意数据结构。

## AgentCapabilities

由 `getCapabilities()` 返回的类型化能力声明。所有字段均为
可选 —— Agent 只声明其支持的内容。

```typescript
interface AgentCapabilities {
  identity?: IdentityCapabilities
  transport?: TransportCapabilities
  tools?: ToolsCapabilities
  output?: OutputCapabilities
  state?: StateCapabilities
  multiAgent?: MultiAgentCapabilities
  reasoning?: ReasoningCapabilities
  multimodal?: MultimodalCapabilities
  execution?: ExecutionCapabilities
  humanInTheLoop?: HumanInTheLoopCapabilities
  custom?: Record<string, unknown>
}
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `identity` | `IdentityCapabilities` | Agent 身份与元数据 |
| `transport` | `TransportCapabilities` | 支持的传输机制 |
| `tools` | `ToolsCapabilities` | Agent 提供的工具与工具调用配置 |
| `output` | `OutputCapabilities` | 输出格式支持 |
| `state` | `StateCapabilities` | 状态与记忆管理 |
| `multiAgent` | `MultiAgentCapabilities` | 多 Agent 协调 |
| `reasoning` | `ReasoningCapabilities` | 推理与思考支持 |
| `multimodal` | `MultimodalCapabilities` | 多模态输入/输出支持 |
| `execution` | `ExecutionCapabilities` | 执行控制与限制 |
| `humanInTheLoop` | `HumanInTheLoopCapabilities` | 人在环路支持 |
| `custom` | `Record<string, unknown>` | 集成特定的能力 |

完整的类别类型定义与使用模式参见[能力](../../../../concepts/capabilities/)。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/js/core/types)
