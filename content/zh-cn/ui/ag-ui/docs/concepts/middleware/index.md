---
title: "中间件"
linkTitle: "中间件"
weight: 120
date: 2026-12-02
description: >
  在 AG-UI Agent 中转换和拦截事件。
---

AG-UI 中的中间件提供了一种强大的方式，用于转换、过滤和增强流经 Agent 的事件流。它让你能够添加横切关注点，例如日志、认证、限流和事件过滤，而无需修改 Agent 的核心逻辑。

以下示例假定已导入相关的 RxJS 操作符/工具（`map`、`tap`、`catchError`、`switchMap`、`timer` 等）。

## 什么是中间件？ {#what-is-middleware}

中间件位于 Agent 执行与事件消费者之间，允许你：

1. **转换事件** – 在事件流经管道时修改或增强它们
2. **过滤事件** – 有选择地允许或阻止某些事件
3. **添加元数据** – 注入额外的上下文或跟踪信息
4. **处理错误** – 实现自定义的错误恢复策略
5. **监控执行** – 添加日志、指标或调试能力

## 中间件如何工作 {#how-middleware-works}

中间件形成一条链，每个中间件包裹下一个，从而创建功能分层。当 Agent 运行时，事件流依次流经每个中间件。

```typescript
import { AbstractAgent } from "@ag-ui/client"

const agent = new MyAgent()

// Middleware chain: logging -> auth -> filter -> agent
agent.use(loggingMiddleware, authMiddleware, filterMiddleware)

// When agent runs, events flow through all middleware
await agent.runAgent()
```

通过 `agent.use(...)` 添加的中间件会在 `runAgent()` 中生效。`connectAgent()` 目前直接调用 `connect()`，不会运行中间件。

## 基于函数的中间件 {#function-based-middleware}

对于简单的转换，你可以使用基于函数的中间件。这是添加中间件最简洁的方式：

```typescript
import { MiddlewareFunction } from "@ag-ui/client"
import { EventType } from "@ag-ui/core"

const prefixMiddleware: MiddlewareFunction = (input, next) => {
  return next.run(input).pipe(
    map(event => {
      if (
        event.type === EventType.TEXT_MESSAGE_CHUNK ||
        event.type === EventType.TEXT_MESSAGE_CONTENT
      ) {
        return {
          ...event,
          delta: `[AI]: ${event.delta}`
        }
      }
      return event
    })
  )
}

agent.use(prefixMiddleware)
```

## 基于类的中间件 {#class-based-middleware}

对于需要状态或配置的更复杂场景，请使用基于类的中间件：

```typescript
import { Middleware } from "@ag-ui/client"
import { Observable } from "rxjs"
import { tap } from "rxjs/operators"

class MetricsMiddleware extends Middleware {
  private eventCount = 0

  constructor(private metricsService: MetricsService) {
    super()
  }

  run(input: RunAgentInput, next: AbstractAgent): Observable<BaseEvent> {
    const startTime = Date.now()

    return this.runNext(input, next).pipe(
      tap(event => {
        this.eventCount++
        this.metricsService.recordEvent(event.type)
      }),
      finalize(() => {
        const duration = Date.now() - startTime
        this.metricsService.recordDuration(duration)
        this.metricsService.recordEventCount(this.eventCount)
      })
    )
  }
}

agent.use(new MetricsMiddleware(metricsService))
```

如果你编写类中间件，请优先使用辅助方法：

* `runNext(input, next)` 将分块事件规范化为完整的 `TEXT_MESSAGE_*`/`TOOL_CALL_*` 序列。
* `runNextWithState(input, next)` 还会在每个事件之后提供累积的 `messages` 和 `state`。

## 内置中间件 {#built-in-middleware}

AG-UI 为常见用例提供了若干内置中间件组件：

### FilterToolCallsMiddleware

基于允许或禁止列表过滤工具调用：

```typescript
import { FilterToolCallsMiddleware } from "@ag-ui/client"

// Only allow specific tools
const allowedFilter = new FilterToolCallsMiddleware({
  allowedToolCalls: ["search", "calculate"]
})

// Or block specific tools
const blockedFilter = new FilterToolCallsMiddleware({
  disallowedToolCalls: ["delete", "modify"]
})

agent.use(allowedFilter)
```

`FilterToolCallsMiddleware` 过滤发出的 `TOOL_CALL_*` 事件。它不会阻止上游模型/运行时中的工具执行。

## 中间件模式 {#middleware-patterns}

常见模式包括日志、通过 `forwardedProps` 进行认证，以及限流。具体实现参见 [JS 中间件参考](../../sdk/js/client/middleware/)。

## 组合中间件 {#combining-middleware}

你可以组合多个中间件，以创建复杂的处理管道：

```typescript
const logMiddleware: MiddlewareFunction = (input, next) => next.run(input)
const metricsMiddleware = new MetricsMiddleware(metricsService)
const filterMiddleware = new FilterToolCallsMiddleware({ allowedToolCalls: ["search"] })

agent.use(logMiddleware, metricsMiddleware, filterMiddleware)
```

## 执行顺序 {#execution-order}

中间件按添加顺序执行，每个中间件包裹下一个：

1. 第一个中间件接收原始输入
2. 它可以在传递给下一个中间件之前修改输入
3. 每个中间件处理来自链中下一个中间件的事件
4. 最后一个中间件调用实际的 Agent

```typescript
agent.use(middleware1, middleware2, middleware3)

// Execution flow:
// → middleware1
//   → middleware2
//     → middleware3
//       → agent.run()
//     ← events flow back through middleware3
//   ← events flow back through middleware2
// ← events flow back through middleware1
```

## `RUN_STARTED` 上的协议版本 {#protocol-version-on-run_started}

每次运行的 `RUN_STARTED.protocolVersion` 命名的是该运行的流所讲的版本，而不是谁中继了它（[版本控制](../../spec/1.0/basic/versioning/#version-negotiation)）。对中间件而言，这意味着一条规则，由谁产生该运行来决定：

* **转发运行。** 当 `RUN_STARTED` 来自链中的下一个 Agent 时，原样传递其 `protocolVersion`，不做改动。不要添加、覆盖或移除它。如果下游 Agent 早于该字段，那么缺失的声明就是真实的声明。
* **合成运行。** 当中间件自行应答请求并发出自己的 `RUN_STARTED`（没有下游 Agent 运行）时，中间件就是该运行的生产者。用 SDK 的 `PROTOCOL_VERSION` 常量声明它构建时所依据的版本。不要镜像客户端的 `RunAgentInput.protocolVersion`，也不要省略该字段。
* **转换运行。** 将流改写为不同协议版本的中间件声明它所发出的版本。

合成的运行像任何其他生产者一样使用输入的 `threadId` 和 `runId`：

```typescript
import { EventType, PROTOCOL_VERSION, type RunStartedEvent } from "@ag-ui/client"

const runStarted: RunStartedEvent = {
  type: EventType.RUN_STARTED,
  threadId: input.threadId,
  runId: input.runId,
  protocolVersion: PROTOCOL_VERSION,
}
```

## 最佳实践 {#best-practices}

1. **保持中间件专注** – 每个中间件应只承担单一职责
2. **优雅地处理错误** – 使用 RxJS 错误处理操作符
3. **避免阻塞操作** – 对 I/O 操作使用异步模式
4. **记录副作用** – 明确说明中间件是否修改状态
5. **独立测试中间件** – 为每个中间件编写单元测试
6. **考虑性能** – 注意事件流中的处理开销

## 高级用例 {#advanced-use-cases}

### 条件中间件 {#conditional-middleware}

基于运行时条件应用中间件：

```typescript
const conditionalMiddleware: MiddlewareFunction = (input, next) => {
  if (input.forwardedProps?.debug === true) {
    // Apply debug logging
    return next.run(input).pipe(
      tap(event => console.debug(event))
    )
  }
  return next.run(input)
}
```

关于事件转换和流控制变体，参见 [JS 中间件参考](../../sdk/js/client/middleware/)。

## 结论 {#conclusion}

中间件提供了一种灵活而强大的方式，在不修改 AG-UI Agent 核心逻辑的情况下扩展它们。无论你需要简单的事件转换还是复杂的有状态处理，中间件系统都提供了构建健壮、可维护的 Agent 应用所需的工具。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/middleware)
