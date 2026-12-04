---
title: "HttpAgent"
linkTitle: "HttpAgent"
weight: 30
date: 2026-12-02
description: >
  基于 HTTP 的 Agent，用于连接远程 AI Agent。
---

> 基于 HTTP 的 Agent，用于连接远程 AI Agent

## HttpAgent

`HttpAgent` 扩展了 `AbstractAgent`，提供到远程 AI Agent 的基于 HTTP 的连接能力。它负责请求/响应循环，并将 HTTP 事件流转换为标准的 Agent User Interaction Protocol 事件。

```typescript
import { HttpAgent } from "@ag-ui/client"
```

## 配置 {#configuration}

创建 HTTP Agent 时，需要提供一个 `HttpAgentConfig` 对象：

```typescript
interface HttpAgentConfig extends AgentConfig {
  url: string // Agent 服务的端点 URL
  headers?: Record<string, string> // 可选的 HTTP 请求头
}
```

## 创建 HttpAgent {#creating-an-httpagent}

```typescript
const agent = new HttpAgent({
  url: "https://api.example.com/v1/agent",
  headers: {
    Authorization: "Bearer your-api-key",
  },
})
```

## 方法 {#methods}

### runAgent()

通过向配置的端点发起 HTTP 请求来执行 Agent。

```typescript
runAgent(parameters?: RunAgentParameters, subscriber?: AgentSubscriber): Promise<RunAgentResult>
```

#### 参数 {#parameters}

`parameters` 参数遵循标准的 `RunAgentParameters` 接口。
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

### abortRun()

使用 AbortController 取消当前的 HTTP 请求。

```typescript
abortRun(): void
```

## 受保护方法 {#protected-methods}

### requestInit()

配置 HTTP 请求。重写此方法以自定义请求的发起方式。

```typescript
protected requestInit(input: RunAgentInput): RequestInit
```

默认实现：

```typescript
{
  method: "POST",
  headers: {
    ...this.headers,
    "Content-Type": "application/json",
    Accept: "text/event-stream",
  },
  body: JSON.stringify(input),
  signal: this.abortController.signal,
}
```

### run()

使用 HTTP 请求实现 `AbstractAgent` 中的抽象 `run()` 方法。

```typescript
run(input: RunAgentInput): RunAgent
```

## 属性 {#properties}

* `url`：Agent 服务的端点 URL
* `headers`：随请求一起发送的 HTTP 请求头
* `abortController`：用于取消请求的 AbortController 实例

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/js/client/http-agent)
