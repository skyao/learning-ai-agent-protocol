---
title: "AbstractAgent"
linkTitle: "AbstractAgent"
weight: 20
date: 2026-12-02
description: >
  包含核心事件处理的基础 Agent 实现。
---

> 包含核心事件处理的基础 Agent 实现

## AbstractAgent

`AbstractAgent` 类为 Agent User Interaction Protocol 中的所有 Agent 实现提供基础。它负责核心事件流处理、状态管理和消息历史。

```typescript
import { AbstractAgent } from "@ag-ui/client"
```

## 配置 {#configuration}

默认情况下，所有 Agent 都通过在构造函数中提供可选的 `AgentConfig` 对象进行配置。

```typescript
interface AgentConfig {
  agentId?: string // Agent 的标识符
  description?: string // Agent 的描述，供 LLM 使用
  threadId?: string // 会话线程标识符
  initialMessages?: Message[] // 初始消息数组
  initialState?: State // Agent 的初始状态
  maxEnforcedEntries?: number // 每个传入事件和 HttpAgent 每个传出输入的条目上限（默认 1,000,000；Infinity 表示禁用）
}
```

### 在子类中添加配置选项 {#adding-configuration-options-in-your-subclass}

要添加额外的配置选项，建议扩展 `AgentConfig` 接口，并在子类的构造函数中把扩展后的配置传给 super 构造函数，如下所示：

```typescript
interface MyAgentConfig extends AgentConfig {
  myConfigOption: string
}

class MyAgent extends AbstractAgent {
  private myConfigOption: string

  constructor(config: MyAgentConfig) {
    super(config)
    this.myConfigOption = config.myConfigOption
  }
}
```

## 核心方法 {#core-methods}

### runAgent()

执行 Agent 并处理结果的主要方法。

```typescript
runAgent(parameters?: RunAgentParameters, subscriber?: AgentSubscriber): Promise<RunAgentResult>
```

#### 参数 {#parameters}

```typescript
interface RunAgentParameters {
  runId?: string // 本次执行运行的唯一 ID
  tools?: Tool[] // Agent 可用的工具
  context?: Context[] // 上下文信息
  forwardedProps?: Record<string, any> // 要转发的附加属性
}
```

可选的 `subscriber` 参数允许你提供一个
[AgentSubscriber](../subscriber/)，用于在本次特定运行期间处理事件。

#### 返回值 {#return-value}

```typescript
interface RunAgentResult {
  result: any // Agent 返回的最终结果
  newMessages: Message[] // 本次运行期间新增的消息
}
```

### subscribe()

添加一个 [AgentSubscriber](../subscriber/)，用于跨多次 Agent 运行处理事件。

```typescript
subscribe(subscriber: AgentSubscriber): { unsubscribe: () => void }
```

返回一个带有 `unsubscribe()` 方法的对象，可在不再需要时移除该订阅者。

### use()

向 Agent 的事件处理管道添加中间件。

```typescript
use(...middlewares: (Middleware | MiddlewareFunction)[]): this
```

中间件可以是：

* **函数中间件**：转换事件流的简单函数
* **类中间件**：`Middleware` 类的实例，用于有状态操作

```typescript
// 函数中间件
agent.use((input, next) => {
  console.log("Processing:", input.runId);
  return next.run(input);
});

// 类中间件
agent.use(new FilterToolCallsMiddleware({
  allowedToolCalls: ["search"]
}));

// 链式添加多个中间件
agent.use(loggingMiddleware, authMiddleware, filterMiddleware);
```

中间件按添加顺序执行，每一层包裹下一层。中间件在 `runAgent()` 中应用；`connectAgent()` 目前直接调用 `connect()`。更多细节请参阅[中间件文档](../middleware/)。

### getCapabilities()

返回 Agent 当前的能力。该方法可选——子类通过实现它来声明自己支持的能力。未实现时返回 `undefined`。

```typescript
getCapabilities?(): Promise<AgentCapabilities>
```

完整的 `AgentCapabilities` 类型定义和使用模式请参阅[能力](../../../../concepts/capabilities/)。

### abortRun()

取消当前的 Agent 执行。

```typescript
abortRun(): void
```

### clone()

创建 Agent 实例的深拷贝。

```typescript
clone(): AbstractAgent
```

### connectAgent()

与实现了 `connect()` 方法的 Agent 建立持久连接。

```typescript
connectAgent(parameters?: RunAgentParameters, subscriber?: AgentSubscriber): Promise<RunAgentResult>
```

与 `runAgent()` 类似，但内部使用 `connect()` 方法。Agent 必须实现 `connect()`，或者该功能必须由
[CopilotKit](https://copilotkit.ai) 之类的框架提供。

## 可观察属性 {#observable-properties}

### events\$

Agent 执行期间发出的所有事件的可观察流。

```typescript
events$: Observable<BaseEvent>
```

该属性提供对 Agent 事件流的直接访问。事件使用 `ReplaySubject` 存储，因此后加入的订阅者也能收到所有
历史事件。

## 属性 {#properties}

* `agentId`：Agent 实例的唯一标识符
* `description`：人类可读的描述
* `threadId`：会话线程标识符
* `messages`：会话消息数组
* `state`：当前 Agent 状态对象
* `events$`：Agent 执行期间发出的所有 `BaseEvent` 对象的可观察流
  （会为后加入的订阅者重放）

## 受保护方法 {#protected-methods}

这些方法供子类实现或扩展：

### run()

执行 Agent 并返回可观察的事件流。

```typescript
protected abstract run(input: RunAgentInput): RunAgent
```

### connect()

建立持久连接并返回可观察的事件流。

```typescript
protected connect(input: RunAgentInput): RunAgent
```

重写此方法以实现持久连接。默认实现
抛出 `ConnectNotImplementedError`。

### apply()

处理来自运行的事件并更新 Agent 状态。

```typescript
protected apply(input: RunAgentInput): ApplyEvents
```

### prepareRunAgentInput()

准备 Agent 执行的输入参数。

```typescript
protected prepareRunAgentInput(parameters?: RunAgentParameters): RunAgentInput
```

### onError() 与 onFinalize() {#onerror-and-onfinalize}

用于错误处理和清理操作的生命周期钩子。

```typescript
protected onError(error: Error): void
protected onFinalize(): void
```

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/js/client/abstract-agent)
