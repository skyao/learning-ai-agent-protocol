---
title: "工具"
linkTitle: "工具"
weight: 100
date: 2026-12-02
description: >
  理解工具，以及它们如何支撑人在回路（human-in-the-loop）的 AI 工作流。
---

工具是 AG-UI 协议中的一个基础概念，它使 AI Agent 能够与外部系统交互，并将人的判断融入其工作流。

AG-UI 区分由 Agent 后端定义的工具和由客户端在运行时提供的工具。后端定义的工具保留在后端 Agent 或框架配置中。客户端定义的工具通过 `RunAgentInput.tools` 传入，以便 Agent 可以回调应用特定的前端行为，例如 UI 操作、批准或由用户参与的工作流。

## 什么是工具？ {#what-are-tools}

在 AG-UI 中，工具是 Agent 可以调用的函数，用于：

1. 请求特定信息
2. 在外部系统中执行操作
3. 请求人工输入或确认
4. 访问专门的能力

工具弥合了 AI 推理与现实世界操作之间的差距，使 Agent 能够完成仅靠对话无法完成的任务。

## 工具结构 {#tool-structure}

工具遵循一致的结构，该结构定义了它们的名称、用途和预期参数：

```typescript
interface Tool {
  name: string // Unique identifier for the tool
  description: string // Human-readable explanation of what the tool does
  parameters: {
    // JSON Schema defining the tool's parameters
    type: "object"
    properties: {
      // Tool-specific parameters
    }
    required: string[] // Array of required parameter names
  }
}
```

`parameters` 字段使用 [JSON Schema](https://json-schema.org/) 来定义工具所接受参数的结构。该 schema 同时被 Agent（用于生成有效的工具调用）和前端（用于校验和解析工具参数）使用。

## 前端定义的工具 {#frontend-defined-tools}

AG-UI 工具系统的一个关键方面是，工具在前端定义，并在执行期间传递给 Agent：

```typescript
// Define tools in the frontend
const userConfirmationTool = {
  name: "confirmAction",
  description: "Ask the user to confirm a specific action before proceeding",
  parameters: {
    type: "object",
    properties: {
      action: {
        type: "string",
        description: "The action that needs user confirmation",
      },
      importance: {
        type: "string",
        enum: ["low", "medium", "high", "critical"],
        description: "The importance level of the action",
      },
    },
    required: ["action"],
  },
}

// Pass tools to the agent during execution
agent.runAgent({
  tools: [userConfirmationTool],
  // Other parameters...
})
```

这种方法有几个优势：

1. **前端控制**：前端决定 Agent 可以使用哪些能力
2. **动态能力**：可以根据用户权限、上下文或应用状态添加或移除工具
3. **关注点分离**：Agent 专注于推理，而前端负责工具实现
4. **安全性**：敏感操作由应用控制，而不是由 Agent 控制

`RunAgentInput.tools` 仅用于这些由客户端提供的工具。它并不打算包含后端 Agent 可用的每一个工具。如果你的集成有后端工具，请在后端框架中定义它们，或通过 Agent 能力来声明它们，而不是从客户端发送它们的 schema。

## 工具调用生命周期 {#tool-call-lifecycle}

当 Agent 需要使用工具时，它会遵循标准化的事件序列：

1. **ToolCallStart**：以唯一 ID 和工具名称指示工具调用的开始

   ```typescript
   {
     type: EventType.TOOL_CALL_START,
     toolCallId: "tool-123",
     toolCallName: "confirmAction",
     parentMessageId: "msg-456" // Optional reference to a message
   }
   ```

2. **ToolCallArgs**：在参数生成时流式传输工具参数

   ```typescript
   {
     type: EventType.TOOL_CALL_ARGS,
     toolCallId: "tool-123",
     delta: '{"act' // Partial JSON being streamed
   }
   ```

   ```typescript
   {
     type: EventType.TOOL_CALL_ARGS,
     toolCallId: "tool-123",
     delta: 'ion":"Depl' // More JSON being streamed
   }
   ```

   ```typescript
   {
     type: EventType.TOOL_CALL_ARGS,
     toolCallId: "tool-123",
     delta: 'oy the application to production"}' // Final JSON fragment
   }
   ```

3. **ToolCallEnd**：标记工具调用的完成
   ```typescript
   {
     type: EventType.TOOL_CALL_END,
     toolCallId: "tool-123"
   }
   ```

前端累积这些增量，以构造完整的工具调用参数。工具调用完成后，前端可以执行该工具并将结果返回给 Agent。

### 工具调用元数据 {#tool-call-metadata}

上述三个事件都可以携带 `metadata` 对象，并且它会累积到**工具调用本身**，而不是累积到拥有该调用的助手消息上：

```typescript
assistantMessage.toolCalls[0].metadata
// { provider: "anthropic", latencyMs: 84 }
```

这是有意为之。一条助手消息可以拥有多个工具调用，因此将它们的元数据折叠进父消息会使结果取决于调用恰好交错发生的顺序。为每个工具调用保留各自的元数据可以避免歧义。

`ToolCallResult` 则不同——它会创建一条工具消息，因此其元数据会像任何其他构建消息的事件一样合并到该消息中。参见 [元数据](../metadata/)。

## 工具结果 {#tool-results}

工具执行后，结果以“工具消息”的形式发送回 Agent：

```typescript
{
  id: "result-789",
  role: "tool",
  content: "true", // Tool result as a string
  toolCallId: "tool-123" // References the original tool call
}
```

该消息成为对话历史的一部分，使 Agent 能够在后续响应中引用并纳入工具的结果。

如果工具未成功，请将 `error` 设置为失败消息：

```typescript
{
  id: "result-789",
  role: "tool",
  content: "Deployment blocked: the production environment is locked",
  toolCallId: "tool-123",
  error: "the production environment is locked" // Marks this result as a failure
}
```

`error` 是协议表达客户端工具失败的方式。如果没有它，失败的工具与成功的工具就无法区分——前端恰好放入 `content` 的内容就是 Agent 所能依据的全部信息。有关 `ToolMessage` 的完整形态，参见 [消息](../messages/)。

## 人在回路工作流 {#human-in-the-loop-workflows}

AG-UI 工具系统在实现人在回路工作流方面尤为强大。通过定义请求人工输入或确认的工具，开发者可以创造将自主运行与人的判断无缝融合的 AI 体验。

例如：

1. Agent 需要做出重要决策
2. Agent 调用 `confirmAction` 工具，并附上关于该决策的详细信息
3. 前端向用户显示确认对话框
4. 用户提供输入
5. 前端将用户的决策发送回 Agent
6. Agent 在知晓用户选择的情况下继续处理

这种模式支持如下用例：

* **审批工作流**：AI 建议需要人工批准的操作
* **数据验证**：人工验证或更正 AI 生成的数据
* **协作决策**：AI 与人类共同解决复杂问题
* **监督学习**：人工反馈改进未来的 AI 决策

## CopilotKit 集成 {#copilotkit-integration}

[CopilotKit](https://docs.copilotkit.ai/) 通过其 [`useCopilotAction`](https://docs.copilotkit.ai/guides/frontend-actions) 钩子，提供了一种在 React 应用中使用 AG-UI 工具的简化方式：

```tsx
import { useCopilotAction } from "@copilotkit/react-core"

// Define a tool for user confirmation
useCopilotAction({
  name: "confirmAction",
  description: "Ask the user to confirm an action",
  parameters: {
    type: "object",
    properties: {
      action: {
        type: "string",
        description: "The action to confirm",
      },
    },
    required: ["action"],
  },
  handler: async ({ action }) => {
    // Show a confirmation dialog
    const confirmed = await showConfirmDialog(action)
    return confirmed ? "approved" : "rejected"
  },
})
```

这种方法可以轻松定义与 React 组件集成、并以清晰、声明式方式处理工具执行逻辑的工具。

## 工具示例 {#tool-examples}

以下是 AG-UI 应用中常见的一些工具类型：

### 用户确认 {#user-confirmation}

```typescript
{
  name: "confirmAction",
  description: "Ask the user to confirm an action",
  parameters: {
    type: "object",
    properties: {
      action: {
        type: "string",
        description: "The action to confirm"
      },
      importance: {
        type: "string",
        enum: ["low", "medium", "high", "critical"],
        description: "The importance level"
      }
    },
    required: ["action"]
  }
}
```

### 数据检索 {#data-retrieval}

```typescript
{
  name: "fetchUserData",
  description: "Retrieve data about a specific user",
  parameters: {
    type: "object",
    properties: {
      userId: {
        type: "string",
        description: "ID of the user"
      },
      fields: {
        type: "array",
        items: {
          type: "string"
        },
        description: "Fields to retrieve"
      }
    },
    required: ["userId"]
  }
}
```

### 用户界面控制 {#user-interface-control}

```typescript
{
  name: "navigateTo",
  description: "Navigate to a different page or view",
  parameters: {
    type: "object",
    properties: {
      destination: {
        type: "string",
        description: "Destination page or view"
      },
      params: {
        type: "object",
        description: "Optional parameters for the navigation"
      }
    },
    required: ["destination"]
  }
}
```

### 内容生成 {#content-generation}

```typescript
{
  name: "generateImage",
  description: "Generate an image based on a description",
  parameters: {
    type: "object",
    properties: {
      prompt: {
        type: "string",
        description: "Description of the image to generate"
      },
      style: {
        type: "string",
        description: "Visual style for the image"
      },
      dimensions: {
        type: "object",
        properties: {
          width: { type: "number" },
          height: { type: "number" }
        },
        description: "Dimensions of the image"
      }
    },
    required: ["prompt"]
  }
}
```

## 最佳实践 {#best-practices}

为 AG-UI 设计工具时：

1. **清晰的命名**：使用描述性的、面向操作的名称
2. **详细的描述**：包含详尽的描述，帮助 Agent 理解何时以及如何使用该工具
3. **结构化参数**：用描述性的字段名和约束定义精确的参数 schema
4. **必填字段**：仅当参数确实必要时才将其标记为必填
5. **错误处理**：在工具执行代码中实现健壮的错误处理
6. **用户体验**：设计能为人工决策提供适当上下文的工具 UI

## 结论 {#conclusion}

AG-UI 中的工具弥合了 AI 推理与现实世界操作之间的差距，使结合 AI 与人类智能优势的复杂工作流成为可能。通过在前端定义工具并将其传递给 Agent，开发者可以创造 AI 与人类高效协作的交互体验。

工具系统在实现人在回路工作流方面尤为强大，在这种工作流中，AI 可以建议操作，但将关键决策交由人类做出。这在自动化与人的判断之间取得平衡，创造出既强大又值得信赖的 AI 体验。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/tools)
