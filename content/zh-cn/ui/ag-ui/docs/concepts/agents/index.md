---
title: "Agent"
linkTitle: "Agent"
weight: 20
date: 2026-12-02
description: >
  了解 Agent User Interaction Protocol 中的 Agent。
---

Agent 是 AG-UI 协议中处理请求并生成响应的核心组件。它们为前端应用建立了一种标准化的方式，通过一致的接口与 AI 服务通信，而与底层实现无关。

## 什么是 Agent？ {#what-is-an-agent}

在 AG-UI 中，Agent 是一个类，它：

1. 管理对话状态和消息历史
2. 处理传入的消息和上下文
3. 通过事件驱动的流式接口生成响应
4. 遵循标准化的通信协议

Agent 可以被实现为连接任何 AI 服务，包括：

* 大语言模型（LLM），如 GPT-4 或 Claude
* 自定义 AI 系统
* 检索增强生成（RAG）系统
* 多 Agent 系统

## Agent 架构 {#agent-architecture}

AG-UI 中的所有 Agent 都继承 `AbstractAgent` 类，该类为以下能力提供基础：

* 状态管理
* 消息历史跟踪
* 事件流处理
* 工具使用

```typescript
import { AbstractAgent } from "@ag-ui/client"

class MyAgent extends AbstractAgent {
  run(input: RunAgentInput): RunAgent {
    // Implementation details
  }
}
```

### 核心组件 {#core-components}

AG-UI Agent 包含几个关键组件：

1. **配置**：Agent ID、thread ID 和初始状态
2. **消息**：包含用户和助手消息的对话历史
3. **状态**：跨交互持久存在的结构化数据
4. **事件**：用于与客户端通信的标准化消息
5. **工具**：Agent 可用于与外部系统交互的函数

## Agent 类型 {#agent-types}

AG-UI 提供不同的 Agent 实现以满足各种需求：

### AbstractAgent

所有 Agent 都继承的基类。它处理核心的事件处理、状态管理和消息历史。

### HttpAgent

通过 HTTP 连接远程 AI 服务的具体实现：

```typescript
import { HttpAgent } from "@ag-ui/client"

const agent = new HttpAgent({
  url: "https://your-agent-endpoint.com/agent",
  headers: {
    Authorization: "Bearer your-api-key",
  },
})
```

### 自定义 Agent {#custom-agents}

你可以通过继承 `AbstractAgent` 创建自定义 Agent 来集成任何 AI 服务：

```typescript
class CustomAgent extends AbstractAgent {
  // Custom properties and methods

  run(input: RunAgentInput): RunAgent {
    // Implement the agent's logic
  }
}
```

## 实现 Agent {#implementing-agents}

### 基本实现 {#basic-implementation}

要创建自定义 Agent，请继承 `AbstractAgent` 类并实现必需的 `run` 方法：

```typescript
import {
  AbstractAgent,
  RunAgent,
  RunAgentInput,
  EventType,
  BaseEvent,
} from "@ag-ui/client"
import { Observable } from "rxjs"

class SimpleAgent extends AbstractAgent {
  run(input: RunAgentInput): RunAgent {
    const { threadId, runId } = input

    return () =>
      new Observable<BaseEvent>((observer) => {
        // Emit RUN_STARTED event
        observer.next({
          type: EventType.RUN_STARTED,
          threadId,
          runId,
        })

        // Send a message
        const messageId = Date.now().toString()

        // Message start
        observer.next({
          type: EventType.TEXT_MESSAGE_START,
          messageId,
          role: "assistant",
        })

        // Message content
        observer.next({
          type: EventType.TEXT_MESSAGE_CONTENT,
          messageId,
          delta: "Hello, world!",
        })

        // Message end
        observer.next({
          type: EventType.TEXT_MESSAGE_END,
          messageId,
        })

        // Emit RUN_FINISHED event
        observer.next({
          type: EventType.RUN_FINISHED,
          threadId,
          runId,
        })

        // Complete the observable
        observer.complete()
      })
  }
}
```

## Agent 能力 {#agent-capabilities}

AG-UI 协议中的 Agent 提供丰富的能力，支持复杂的 AI 交互：

### 交互式通信 {#interactive-communication}

Agent 通过事件流与前端应用建立双向通信通道。这实现了：

* 逐字符的实时流式响应
* 用户与 AI 之间的即时反馈循环
* 长时间运行操作的进度指示
* 双向的结构化数据交换

### 工具使用 {#tool-usage}

Agent 可以使用工具执行操作并访问外部资源。重要的是，工具由前端应用定义并传入 Agent，从而形成灵活且可扩展的系统：

```typescript
// Tool definition
const confirmAction = {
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
      details: {
        type: "string",
        description: "Additional details about the action",
      },
    },
    required: ["action"],
  },
}

// Running an agent with tools from the frontend
agent.runAgent({
  tools: [confirmAction], // Frontend-defined tools passed to the agent
  // other parameters
})
```

工具通过一系列事件被调用：

1. `TOOL_CALL_START`：表示工具调用的开始
2. `TOOL_CALL_ARGS`：流式传输工具调用的参数
3. `TOOL_CALL_END`：标记工具调用的完成

前端应用随后可以执行该工具并将结果返回给 Agent。这种双向流程支持复杂的人类参与（human-in-the-loop）工作流：

* Agent 可以请求执行特定操作
* 人类可以运用适当的判断执行这些操作
* 结果被反馈给 Agent 以继续推理
* Agent 始终了解过程中做出的所有决策

这一机制在实现 AI 与人类协作的界面时尤其强大。例如，[CopilotKit](https://docs.copilotkit.ai/) 通过其 [`useCopilotAction`](https://docs.copilotkit.ai/guides/frontend-actions) hook 使用了完全相同的模式，该 hook 提供了一种在 React 应用中定义和处理工具的简化方式。

通过工具机制让 AI 了解人类的决策，应用可以保持上下文，并在用户与 AI 助手之间创造更自然的协作体验。

### 状态管理 {#state-management}

Agent 维护跨交互持久存在的结构化状态。该状态可以：

* 通过 `STATE_DELTA` 事件增量更新
* 通过 `STATE_SNAPSHOT` 事件完全刷新
* 被 Agent 和前端共同访问
* 用于存储用户偏好、对话上下文或应用状态

```typescript
// Accessing agent state
console.log(agent.state.preferences)

// State is automatically updated during agent runs
agent.runAgent().subscribe((event) => {
  if (event.type === EventType.STATE_DELTA) {
    // State has been updated
    console.log("New state:", agent.state)
  }
})
```

### 多 Agent 协作 {#multi-agent-collaboration}

AG-UI 支持 Agent 之间的移交与协作：

* Agent 可以将任务委派给其他专业 Agent
* 多个 Agent 可以在协调的工作流中协同工作
* 状态和上下文可以在 Agent 之间传递
* 前端在 Agent 切换过程中保持一致的用户体验

例如，通用助手 Agent 可以在需要编程帮助时移交给专门的编码 Agent，同时传递对话上下文和具体要求。

### 人类参与的工作流 {#human-in-the-loop-workflows}

Agent 支持人类干预和协助：

* Agent 可以就特定决策请求人类输入
* 前端可以暂停 Agent 执行，并在人类反馈后恢复
* 人类专家可以在 Agent 输出最终确定前进行审查和修改
* 混合工作流将 AI 的效率与人类的判断结合起来

这使应用中的 Agent 成为协作伙伴，而不是自主系统。

### 对话记忆 {#conversational-memory}

Agent 维护完整的对话消息历史：

* 过去的交互影响未来的响应
* 消息历史在客户端和服务端之间同步
* 消息可以包含丰富内容（文本、结构化数据、引用）
* 可以管理上下文窗口以聚焦相关信息

```typescript
// Accessing message history
console.log(agent.messages)

// Adding a new user message
agent.messages.push({
  id: "msg_123",
  role: "user",
  content: "Can you explain that in more detail?",
})
```

### 元数据与插桩 {#metadata-and-instrumentation}

Agent 可以发出关于其内部过程的元数据：

* 通过自定义事件记录推理步骤
* 性能指标和计时信息
* 来源引用和参考跟踪
* 不同响应选项的置信度分数

这使前端能够透明地展示 Agent 的决策过程，帮助用户理解结论是如何得出的。

## 使用 Agent {#using-agents}

实现或实例化 Agent 后，你可以这样使用它：

```typescript
// Create an agent instance
const agent = new HttpAgent({
  url: "https://your-agent-endpoint.com/agent",
})

// Add initial messages if needed
agent.messages = [
  {
    id: "1",
    role: "user",
    content: "Hello, how can you help me today?",
  },
]

// Run the agent
agent
  .runAgent({
    runId: "run_123",
    tools: [], // Optional tools
    context: [], // Optional context
  })
  .subscribe({
    next: (event) => {
      // Handle different event types
      switch (event.type) {
        case EventType.TEXT_MESSAGE_CONTENT:
          console.log("Content:", event.delta)
          break
        // Handle other events
      }
    },
    error: (error) => console.error("Error:", error),
    complete: () => console.log("Run complete"),
  })
```

## Agent 配置 {#agent-configuration}

Agent 通过构造函数接受配置：

```typescript
interface AgentConfig {
  agentId?: string // Unique identifier for the agent
  description?: string // Human-readable description
  threadId?: string // Conversation thread identifier
  initialMessages?: Message[] // Initial messages
  initialState?: State // Initial state object
}

// Using the configuration
const agent = new HttpAgent({
  agentId: "my-agent-123",
  description: "A helpful assistant",
  threadId: "thread-456",
  initialMessages: [
    { id: "1", role: "system", content: "You are a helpful assistant." },
  ],
  initialState: { preferredLanguage: "English" },
})
```

## Agent 状态管理 {#agent-state-management}

AG-UI Agent 跨交互维护状态：

```typescript
// Access current state
console.log(agent.state)

// Access messages
console.log(agent.messages)

// Clone an agent with its state
const clonedAgent = agent.clone()
```

## 结论 {#conclusion}

Agent 是 AG-UI 协议的基础，提供了一种将前端应用与 AI 服务连接起来的标准化方式。通过实现 `AbstractAgent` 类，你可以为任何 AI 服务创建自定义集成，同时为你的应用保持一致接口。

事件驱动架构实现了现代 AI 应用必不可少的实时流式交互，而标准化协议确保了不同实现之间的兼容性。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/agents)
