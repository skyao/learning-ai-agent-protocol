---
title: "A2A 介绍"
linkTitle: "介绍"
weight: 10
date: 2026-12-04
description: >
  A2A 解决什么问题，设计原则，规范的三层结构，以及和 MCP、AG-UI、Matrix 的分工
---

## 解决什么问题

不同团队、不同公司、不同框架做出来的 Agent 越来越多：一个用 LangGraph，一个用 ADK，一个是 SaaS 厂商的黑盒。想让它们分工合作，就得回答几个问题：

- **怎么找到对方，知道它能做什么**：A2A 用 **Agent Card** 描述身份、技能、接口和认证要求
- **怎么把活交过去**：发一条 **Message**
- **活要做很久怎么办**：对方返回一个 **Task**，有状态机，可以轮询、订阅流式更新，或者等 Webhook 推送
- **中途要补充信息或授权怎么办**：任务进入 `input-required` 或 `auth-required`，客户端补一条消息再继续
- **结果怎么拿回来**：任务的 **Artifact**（产物），由 **Part** 组成，可以是文本、文件、结构化数据

规范第 1 节给出的目标是：发现彼此的能力，协商交互方式（文本、文件、结构化数据），管理协作任务，**在不访问对方内部状态、记忆和工具的前提下**安全地交换信息。

## 设计原则

规范 1.2 节列了五条：

| 原则 | 含义 |
|---|---|
| 简单（Simple） | 复用 HTTP、JSON-RPC 2.0、SSE 这些成熟标准 |
| 企业可用（Enterprise Ready） | 认证、授权、安全、隐私、追踪、监控都按企业已有的做法来 |
| 异步优先（Async First） | 为很长的任务和人在回路（human-in-the-loop）设计 |
| 与模态无关（Modality Agnostic） | 文本、音视频（通过文件引用）、结构化数据和表单，甚至嵌入式 UI |
| 不透明执行（Opaque Execution） | 只按声明的能力和交换的信息协作，不共享内部的思考、计划和工具实现 |

"不透明"是 A2A 和 MCP 最根本的区别：MCP 的对面是工具，调用方决定怎么用；A2A 的对面是另一个有自主性的 Agent，调用方只交代目标。

## 规范的三层结构

1.0 把规范拆成了三层，这是 1.0 最大的一次重构：

```mermaid
flowchart TB
    subgraph L1["第 1 层：数据模型（a2a.proto）"]
        direction LR
        A["Task"] ~~~ B["Message"] ~~~ C["Part"] ~~~ D["Artifact"] ~~~ E["AgentCard"] ~~~ F["Extension"]
    end
    subgraph L2["第 2 层：抽象操作"]
        direction LR
        G["发送消息"] ~~~ H["流式发送"] ~~~ I["查询任务"] ~~~ J["列出任务"] ~~~ K["取消任务"] ~~~ L["订阅任务"] ~~~ M["推送配置"]
    end
    subgraph L3["第 3 层：协议绑定"]
        direction LR
        N["JSON-RPC 2.0"] ~~~ O["gRPC"] ~~~ P["HTTP+JSON / REST"] ~~~ Q["自定义绑定"]
    end
    L1 --> L2 --> L3
```

- **数据模型**用 Protocol Buffers 定义，`a2a.proto` 是唯一的规范性来源
- **抽象操作**和传输无关，比如"发送消息"就是发送消息，不管走 HTTP 还是 gRPC
- **协议绑定**把操作映射到具体协议：JSON-RPC 的方法名、gRPC 的 RPC、REST 的 URL。一个 Agent 支持多个绑定时，功能必须完全等价

好处是：加一种新传输不用改数据模型，学的时候也可以先理解操作，再看具体绑定。

## 一次典型的交互

```mermaid
sequenceDiagram
    participant C as 客户端 Agent
    participant S as 远程 Agent（A2A Server）
    C->>S: GET /.well-known/agent-card.json
    S-->>C: Agent Card（技能、接口、认证方式）
    C->>S: SendMessage（"把这份合同翻译成英文"）
    S-->>C: Task（id=t1, state=TASK_STATE_WORKING）
    Note over S: 远程 Agent 在内部用自己的模型和工具干活
    S-->>C: 状态更新：TASK_STATE_INPUT_REQUIRED（"要美式还是英式拼写？"）
    C->>S: SendMessage（taskId=t1，"美式"）
    S-->>C: 产物更新：Artifact（contract_en.docx）
    S-->>C: 状态更新：TASK_STATE_COMPLETED
```

更新可以通过流式（SSE）实时收到，也可以靠轮询 `GetTask` 或 Webhook 推送，见[更新的投递](../updates/)。

## 和其他协议的分工

| 对比 | 区别 |
|---|---|
| A2A vs MCP | MCP 的对面是工具，细粒度调用，调用方掌控过程；A2A 的对面是 Agent，委托整个任务，对方自主完成。两者叠加：远程 Agent 内部用 MCP 调工具 |
| A2A vs AG-UI | AG-UI 把一次运行的过程实时推给**人看的前端**，有逐字输出、工具调用、共享状态；A2A 是**程序之间**的委托，关心任务状态和产物，不关心过程细节 |
| A2A vs Matrix | Matrix 是人和 Agent 都能看见、参与的持久房间；A2A 是 Agent 间的程序化调用，任务结束就结束 |
| A2A vs IBM 的 Agent Communication Protocol | 后者 2025-08 已并入 A2A，见[前史](../history/) |

一个常见的组合：用户在网页上通过 AG-UI 和主 Agent 对话，主 Agent 通过 A2A 把子任务委托给专业 Agent，专业 Agent 通过 MCP 查数据。A2A 的任务状态和产物，就是"任务和产物的权威记录"应该放的地方之一，见 [Matrix 分工与选型](../../ui/matrix/division/#任务与产物放在哪里)。

## 什么时候用 A2A

适合：

- 调用**别的团队、别的公司**提供的 Agent，对方不愿意也不需要暴露内部实现
- 任务**耗时长**，需要状态跟踪、中途补充信息、断线后继续查询
- 需要**发现**：从目录或 well-known 地址拿到 Agent Card，再决定调谁

不必用：

- 只是调用一个确定的函数或 API：用 MCP，或者直接调 API
- 同一个进程、同一个框架里的几个子 Agent：框架自带的编排就够了，A2A 的价值在跨边界
