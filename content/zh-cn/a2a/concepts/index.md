---
title: "A2A 核心概念"
linkTitle: "核心概念"
weight: 20
date: 2026-12-04
description: >
  Agent Card、Task、Message、Part、Artifact、contextId：一张模型图看清 A2A 的概念
---

## 概念一览

| 概念 | 是什么 | 一句话 |
|---|---|---|
| A2A Client | 代表用户或另一个系统发起请求的应用或 Agent | 委托方 |
| A2A Server（远程 Agent） | 暴露 A2A 端点、处理任务的 Agent | 受托方，对客户端是黑盒 |
| Agent Card | 远程 Agent 发布的 JSON 元数据 | 名片：我是谁、会什么、怎么连、怎么认证 |
| Skill | Agent Card 里声明的一项技能 | 能力清单里的一项 |
| Message | 客户端和远程 Agent 之间的一轮通信，角色是 `user` 或 `agent` | 对话的一句话 |
| Task | 有唯一 ID、有状态机的工作单元 | 一件被委托的事 |
| Part | Message 或 Artifact 里最小的内容单元：文本、文件、结构化数据 | 内容块 |
| Artifact | 任务产出的结果：文档、图片、结构化数据，由 Part 组成 | 交付物 |
| Context（`contextId`） | 把相关的多个任务和消息归到一起的标识 | 一段会话 |
| Streaming | 通过流实时收到状态变化和产物片段 | 实时进度 |
| Push Notification | 远程 Agent 主动 POST 到客户端的 Webhook | 离线也能收到通知 |
| Extension | 在核心规范之外增加能力或数据的机制 | 插件 |

## 模型图

```mermaid
erDiagram
    AGENT_CARD ||--|{ AGENT_INTERFACE : "supportedInterfaces"
    AGENT_CARD ||--|{ AGENT_SKILL : "skills"
    AGENT_CARD ||--o{ SECURITY_SCHEME : "securitySchemes"
    AGENT_CARD ||--o{ AGENT_EXTENSION : "capabilities.extensions"
    CONTEXT ||--o{ TASK : "contextId 归组"
    CONTEXT ||--o{ MESSAGE : "contextId 归组"
    TASK ||--|| TASK_STATUS : "status"
    TASK_STATUS ||--o| MESSAGE : "status.message"
    TASK ||--o{ MESSAGE : "history"
    TASK ||--o{ ARTIFACT : "artifacts"
    MESSAGE ||--|{ PART : "parts"
    ARTIFACT ||--|{ PART : "parts"
    MESSAGE }o--o{ TASK : "referenceTaskIds"
```

读图要点：

- **Agent Card 描述 Agent，Task 描述一次工作**。前者是静态的、公开的；后者是动态的、属于某个客户端
- **Message 和 Artifact 都由 Part 组成**，但用途不同（见下文）
- **Context 不是一个对象**，只是一个 ID。协议里没有"创建会话"的操作，同一个 `contextId` 下的任务和消息就算同一段会话

## Message 和 Artifact：沟通和交付分开

规范 3.7 节专门强调：**消息不应该（SHOULD NOT）用来交付任务结果，结果应该（SHOULD）作为任务的 Artifact 返回。**

| | Message | Artifact |
|---|---|---|
| 用途 | 沟通：发起任务、澄清问题、报告进度、请求补充输入 | 交付：任务产出的结果 |
| 谁发 | 双方都发（`ROLE_USER`、`ROLE_AGENT`） | 只有远程 Agent 产出 |
| 归属 | 可以属于任务（在 `history` 或 `status.message` 里），也可以独立存在 | 总是属于某个 Task |
| 可靠性 | **不保证**都存进历史；断线重连可能丢状态消息，不能用来传关键信息 | 是任务状态的一部分，`GetTask` 能拿到 |
| 流式 | 一条消息一次性发出 | 可以分块流式发出（`append`、`lastChunk`） |

这条分界和本站一贯的原则一致：要保存、要追溯的东西放进任务记录（Artifact），消息只是沟通。

## Message 还是 Task：远程 Agent 自己决定

客户端每次都是"发一条消息"，远程 Agent 可以回两种东西：

- **直接回一条 Message**：简单的问答，不需要跟踪，比如"你能做什么？"
- **回一个 Task**：有实际工作要做、要跟踪状态和产物

官方 topics 文档把 Agent 分成两类：只回消息的（适合简单包装一个 LLM），和总是创建任务的；也可以混用：先用消息来回澄清需求，确定要干活了再创建任务。**一旦创建了任务，之后对这个任务的回应就只会是 Task。**

## contextId 和 taskId

| | contextId | taskId |
|---|---|---|
| 谁生成 | 通常是远程 Agent；客户端**可以**自带，但前提是知道服务端会怎么处理 | **只能**由远程 Agent 生成，客户端不能指定新任务的 ID |
| 作用 | 把多个任务和消息归到同一段会话，Agent 可以据此保留上下文 | 标识一个具体的工作单元 |
| 客户端怎么用 | 带 `contextId`、不带 `taskId`：在同一会话里开新任务 | 带 `taskId`：继续或细化这个任务（任务必须还没结束） |
| 约束 | 同时带两个时，必须一致，否则拒绝 | 只带 `taskId` 时，Agent 必须从任务推出 `contextId` |

还有一个 `referenceTaskIds`：在消息里显式引用之前的任务，比如"按任务 1 订好的航班，再订个酒店"。

## 和 Matrix、AG-UI 概念对照

| A2A | Matrix | AG-UI |
|---|---|---|
| Context（`contextId`） | 房间或线程 | Thread（`threadId`） |
| Task | 没有对应概念 | Run 最接近，但 Run 没有持久的状态机 |
| Message | 消息事件 | 消息 |
| Artifact | 没有对应概念，只能用 `m.file` 消息承载文件 | 没有对应概念，见 [AG-UI 事件：任务完成后的产物](../../ui/ag-ui/events/#任务完成后的产物没有专门事件用现有事件组合) |
| Agent Card | 没有对应概念 | 没有对应概念 |

Task 和 Artifact 是 A2A 独有的，这正是"任务和产物的权威记录"可以放在 A2A 里的原因。
