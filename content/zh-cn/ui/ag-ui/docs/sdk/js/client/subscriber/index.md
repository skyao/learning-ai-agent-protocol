---
title: "AgentSubscriber"
linkTitle: "AgentSubscriber"
weight: 50
date: 2026-12-02
description: >
  事件驱动的订阅者系统，用于处理 Agent 生命周期与事件。
---

> 事件驱动的订阅者系统，用于处理 Agent 生命周期与事件

## AgentSubscriber

`AgentSubscriber` 接口提供了一套完整的事件驱动系统，用于在 Agent 执行期间处理 Agent 生命周期事件、消息更新和状态变更。它允许你挂接到 Agent 运行的各个阶段，并修改其行为。

```typescript
import { AgentSubscriber } from "@ag-ui/client"
```

## 概述 {#overview}

`AgentSubscriber` 定义了一组可选的事件处理器和生命周期钩子，可以响应 Agent 执行的不同阶段。该接口中的所有方法都是可选的，因此你可以只实现自己需要处理的事件。

所有订阅者方法既可以是同步的，也可以是异步的——如果它们返回 Promise，Agent 会在继续之前等待其完成。

## 向 Agent 添加订阅者 {#adding-subscribers-to-agents}

可以通过两种方式向 Agent 添加订阅者：

### 永久订阅 {#permanent-subscription}

使用 `subscribe()` 方法添加一个会在多次 Agent 运行间持续存在的订阅者：

```typescript
const agent = new HttpAgent({ url: "https://api.example.com/agent" })

const subscriber: AgentSubscriber = {
  onTextMessageContentEvent: ({ textMessageBuffer }) => {
    console.log("Streaming text:", textMessageBuffer)
  },
}

// 添加永久订阅者
const subscription = agent.subscribe(subscriber)

// 之后如有需要，移除该订阅者
subscription.unsubscribe()
```

### 临时订阅 {#temporary-subscription}

将订阅者直接传给 `runAgent()` 以一次性使用：

```typescript
const temporarySubscriber: AgentSubscriber = {
  onRunFinishedEvent: ({ result }) => {
    console.log("Run completed with result:", result)
  },
}

// 仅在本次运行中使用该订阅者
await agent.runAgent({ tools: [myTool] }, temporarySubscriber)
```

## 核心接口 {#core-interfaces}

### AgentSubscriber

定义所有可用事件处理器和生命周期钩子的主接口。该接口中的所有方法都是可选的，因此你可以只实现自己需要处理的事件。

### AgentStateMutation

事件处理器可以返回一个 `AgentStateMutation` 对象，以修改 Agent 的状态并控制事件处理：

```typescript
interface AgentStateMutation {
  messages?: Message[] // 更新消息历史
  state?: State // 更新 Agent 状态
  stopPropagation?: boolean // 阻止后续订阅者处理此事件
}
```

当订阅者返回一个变更时：

* **messages**：替换当前消息历史
* **state**：替换当前 Agent 状态
* **stopPropagation**：如果为 `true`，则阻止后续订阅者处理
  该事件（可用于覆盖默认行为）

### AgentSubscriberParams

传给大多数订阅者方法的通用参数：

```typescript
interface AgentSubscriberParams {
  messages: Message[] // 当前消息历史
  state: State // 当前 Agent 状态
  agent: AbstractAgent // Agent 实例
  input: RunAgentInput // 原始输入参数
}
```

## 事件处理器 {#event-handlers}

### 生命周期事件 {#lifecycle-events}

#### onRunInitialized()

在 Agent 运行首次初始化时、任何处理开始之前调用。

```typescript
onRunInitialized?(params: AgentSubscriberParams): MaybePromise<Omit<AgentStateMutation, "stopPropagation"> | void>
```

#### onRunFailed()

在 Agent 运行遇到错误时调用。

```typescript
onRunFailed?(params: { error: Error } & AgentSubscriberParams): MaybePromise<Omit<AgentStateMutation, "stopPropagation"> | void>
```

#### onRunFinalized()

在 Agent 运行完成时调用，无论成功还是失败。

```typescript
onRunFinalized?(params: AgentSubscriberParams): MaybePromise<Omit<AgentStateMutation, "stopPropagation"> | void>
```

### 事件处理器 {#event-handlers-1}

#### onEvent()

通用事件处理器，接收 Agent 执行期间的所有事件。

```typescript
onEvent?(params: { event: BaseEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onRunStartedEvent()

在 Agent 运行开始执行时触发。

```typescript
onRunStartedEvent?(params: { event: RunStartedEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onRunFinishedEvent()

在 Agent 运行成功完成时调用。

```typescript
onRunFinishedEvent?(params: { event: RunFinishedEvent; result?: any } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onRunErrorEvent()

在 Agent 运行遇到错误时触发。

```typescript
onRunErrorEvent?(params: { event: RunErrorEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onStepStartedEvent()

在 Agent 运行中的某个步骤开始时调用。

```typescript
onStepStartedEvent?(params: { event: StepStartedEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onStepFinishedEvent()

在 Agent 运行中的某个步骤完成时触发。

```typescript
onStepFinishedEvent?(params: { event: StepFinishedEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

### 消息事件 {#message-events}

#### onTextMessageStartEvent()

在文本消息开始生成时触发。

```typescript
onTextMessageStartEvent?(params: { event: TextMessageStartEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onTextMessageContentEvent()

在文本内容生成过程中，每产生一个分块时调用。

```typescript
onTextMessageContentEvent?(params: { event: TextMessageContentEvent; textMessageBuffer: string } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onTextMessageEndEvent()

在文本消息生成完成时调用。

```typescript
onTextMessageEndEvent?(params: { event: TextMessageEndEvent; textMessageBuffer: string } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

### 工具调用事件 {#tool-call-events}

#### onToolCallStartEvent()

在工具调用开始时触发。

```typescript
onToolCallStartEvent?(params: { event: ToolCallStartEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onToolCallArgsEvent()

在工具调用参数被解析时调用，同时提供原始参数和已解析的参数数据。

```typescript
onToolCallArgsEvent?(params: { event: ToolCallArgsEvent; toolCallBuffer: string; toolCallName: string; partialToolCallArgs: Record<string, any> } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onToolCallEndEvent()

在工具调用完成并带有最终参数时调用。

```typescript
onToolCallEndEvent?(params: { event: ToolCallEndEvent; toolCallName: string; toolCallArgs: Record<string, any> } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onToolCallResultEvent()

在收到工具调用结果时触发。

```typescript
onToolCallResultEvent?(params: { event: ToolCallResultEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

### 状态事件 {#state-events}

#### onStateSnapshotEvent()

在提供完整状态快照时调用。

```typescript
onStateSnapshotEvent?(params: { event: StateSnapshotEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onStateDeltaEvent()

在应用部分状态变更时触发。

```typescript
onStateDeltaEvent?(params: { event: StateDeltaEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onMessagesSnapshotEvent()

在提供完整消息历史快照时调用。

```typescript
onMessagesSnapshotEvent?(params: { event: MessagesSnapshotEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onActivitySnapshotEvent()

在收到活动快照时调用。处理器会同时收到原始事件和任何已存在的 `ActivityMessage`（如果存在），以便你在默认客户端逻辑运行之前检查或替换它。

```typescript
onActivitySnapshotEvent?(params: {
  event: ActivitySnapshotEvent
  activityMessage?: ActivityMessage
  existingMessage?: Message
} & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onActivityDeltaEvent()

针对每个活动增量触发。使用此钩子可以在传入的 JSON Patch 操作更新会话记录之前对其进行转换或防抖。

```typescript
onActivityDeltaEvent?(params: {
  event: ActivityDeltaEvent
  activityMessage?: ActivityMessage
} & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onRawEvent()

原始、未处理事件的处理程序。

```typescript
onRawEvent?(params: { event: RawEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

#### onCustomEvent()

应用自定义事件的处理程序。

```typescript
onCustomEvent?(params: { event: CustomEvent } & AgentSubscriberParams): MaybePromise<AgentStateMutation | void>
```

### 状态变更处理器 {#state-change-handlers}

#### onMessagesChanged()

在 Agent 的消息历史更新时调用。

```typescript
onMessagesChanged?(params: Omit<AgentSubscriberParams, "input"> & { input?: RunAgentInput }): MaybePromise<void>
```

#### onStateChanged()

在 Agent 的状态被修改时触发。

```typescript
onStateChanged?(params: Omit<AgentSubscriberParams, "input"> & { input?: RunAgentInput }): MaybePromise<void>
```

#### onNewMessage()

在会话中新增消息时调用。

```typescript
onNewMessage?(params: { message: Message } & Omit<AgentSubscriberParams, "input"> & { input?: RunAgentInput }): MaybePromise<void>
```

#### onNewToolCall()

在消息中新增工具调用时触发。

```typescript
onNewToolCall?(params: { toolCall: ToolCall } & Omit<AgentSubscriberParams, "input"> & { input?: RunAgentInput }): MaybePromise<void>
```

### 消息和状态是只读的 {#messages-and-state-are-read-only}

请把处理器收到的消息和状态，以及 `agent.messages`，都视为只读。修改之前请先复制。

* 未发生变化的消息在前后两次更新之间保持同一个对象，因此可以通过身份进行比较。就地编辑某个消息也会改变所有持有它的更早更新。
* 发生变化的消息会与 reducer 的工作副本共享其未变化的嵌套值，例如元数据和多模态内容。就地编辑这些值可能会改变后续更新所包含的内容。
* `agent.state` 和活动消息的 `content` 在发出时会被复制，因此对它们的编辑不会影响后续更新。但持有同一对象的更早更新仍会看到这次编辑。

## 异步支持 {#async-support}

所有订阅者方法都同时支持同步和异步执行：

```typescript
const subscriber: AgentSubscriber = {
  // 同步处理器
  onTextMessageContentEvent: ({ textMessageBuffer }) => {
    updateUI(textMessageBuffer)
  },

  // 异步处理器
  onStateChanged: async ({ state }) => {
    await saveStateToDatabase(state)
  },

  // 带变更的异步处理器
  onRunInitialized: async ({ messages, state }) => {
    const enrichedState = await loadUserPreferences()
    return {
      state: { ...state, ...enrichedState },
    }
  },
}
```

## 多个订阅者 {#multiple-subscribers}

Agent 可以有多个订阅者，它们按添加顺序依次处理：

```typescript
// 第一个订阅者修改状态
const stateEnricher: AgentSubscriber = {
  onRunInitialized: ({ state }) => ({
    state: { ...state, timestamp: new Date().toISOString() },
  }),
}

// 第二个订阅者会看到修改后的状态
const logger: AgentSubscriber = {
  onRunInitialized: ({ state }) => {
    console.log("State after enrichment:", state)
  },
}

agent.subscribe(stateEnricher)
agent.subscribe(logger)
```

## 与 Agent 集成 {#integration-with-agents}

基本用法模式：

```typescript
const agent = new HttpAgent({ url: "https://api.example.com/agent" })

// 添加持久订阅者
agent.subscribe({
  onTextMessageContentEvent: ({ textMessageBuffer }) => {
    updateStreamingUI(textMessageBuffer)
  },
  onRunFinishedEvent: ({ result }) => {
    displayFinalResult(result)
  },
})

// 运行 Agent（订阅者会被自动调用）
const result = await agent.runAgent({
  tools: [myTool],
})
```

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/js/client/subscriber)
