---
title: "架构"
linkTitle: "架构"
weight: 30
date: 2026-12-02
description: >
  组件、作为交互单元的运行，以及两者背后的原则——草案。
---

> [!WARNING]
>
> **草案。** 这是下一个 AG-UI 版本（1.1）的工作草案。它仍可能变化，
> 目前还没有任何 SDK 实现它。当前发布版本是
> [1.0](../../1.0/)；草案改动了什么，见[关键变更](../changelog/)。

AG-UI 通过一个通道把 Agent 连接到面向用户的应用：一条有序的类型化事件流，作为对单一请求的应答。用户所能看到的 Agent 的一切——文本、工具调用、推理、状态、进度——都在流中；没有旁路通道。

## 核心组件 {#core-components}

```mermaid
graph LR
    subgraph "应用"
        UI[用户界面]
        C[AG-UI 客户端<br/>中间件 · 强制执行 · 校验]
        UI --- C
    end
    subgraph "Agent 侧"
        E[Agent 端点]
        B[框架桥接]
        A[Agent / LLM 框架]
        E --- B
        B --- A
    end
    C -- "RunAgentInput" --> E
    E -- "事件流" --> C
```

### 应用 {#the-application}

拥有用户。它渲染流，执行它所宣告的[工具调用](../events/tool-calls/)，保存 Agent 与它共享的[状态](../events/state/)，并决定什么需要用户同意。

### 客户端 {#the-client}

消费者一方的协议机制，通常是一个 SDK。它发送[运行输入](../basic/run-input/)，对返回的内容运行[处理管线](../basic/processing/)——兼容性转换、中间件、强制执行、分块展开、验证——并把一条它可信任的流交给应用。

### Agent 端点及其桥接层 {#the-agent-endpoint-and-its-bridge}

生产者。桥接层把框架的原生事件转换为协议事件；端点使用某种[传输绑定](../basic/transports/)。协议不携带任何框架概念，这正是让一个客户端能够面对任意框架的原因。

### 中间件 {#middleware}

任一方安装到客户端管线中的代码。它会在强制执行剥离任何内容**之前**看到每个事件，因此兼容性垫片可以转换[被弃用的形态](../basic/versioning/#retired-shapes)，扩展也可以作用于当前版本未定义的材料。

## 运行 {#the-run}

交互的单元。消费者用一条 `RunAgentInput` 开启一次交换；生产者以由[运行生命周期](../events/lifecycle/)括起来的事件作答——即所请求的运行，可能前面还有重放的历史；对话是由此类运行组成的线程，累积消息和状态。

```mermaid
sequenceDiagram
    participant Application
    participant Agent

    Application->>Agent: RunAgentInput (threadId, runId, messages, tools, state)
    Agent->>Application: RUN_STARTED
    Agent->>Application: … 消息、工具调用、状态、活动 …
    Agent->>Application: RUN_FINISHED (outcome, usage)
    Note over Application: 渲染、执行、存储
    Application->>Agent: 下一次 RunAgentInput（相同 threadId）
```

## 设计原则 {#design-principles}

1. **Agent 应极其易于暴露。** 桥接层是一种转换，而不是一种实现：框架发出的任何内容都会映射到一小组事件家族，而所有可选内容都是可选的。强制性的表面只有运行生命周期，别无其他。

2. **一切可观察的内容都在交换中。** Agent 可见行为的任何内容都不会走旁路：持有这些交换的记录器——每次运行输入及其应答的事件——可以重建 UI 在每一时刻所知的内容，这正是协议可测试、可回放且与传输无关的原因。

3. **宽容的读取者，严格的写入者。** 生产者 MUST 只发出模式所定义的内容；消费者 MUST 能够承受它无法识别的内容，在发出警告的同时将其剥离，而不是失败。完整的不对称性——以及为什么格式错误的已知值会受到相反对待——见[处理模型](../basic/processing/)。

4. **中间件在强制执行之前运行。** 转换在任何内容被剥离之前获得机会，因此协议可以在演进的同时不抛弃任何一方：昨天的形态在边界处被转换，明天的形态则一路传递给认识它们的人。

5. **传输是绑定。** 语义绝不因线格式而异。无论是在 SSE 文本中封装还是在 protobuf 帧中封装，都是相同的事件、相同的规则——并通过共享字节语料固定跨实现的一致性。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/architecture)
