---
title: "A2A 任务生命周期"
linkTitle: "任务生命周期"
weight: 30
date: 2026-12-04
description: >
  任务状态机、阻塞与非阻塞、多轮交互、任务不可变、并行跟进、产物修订、任务中的授权
---

## 状态机

`TaskState` 一共 9 个值（含 `TASK_STATE_UNSPECIFIED`），分三类：

| 类别 | 状态 | 含义 |
|---|---|---|
| 进行中 | `TASK_STATE_SUBMITTED` | 已提交、已确认 |
| | `TASK_STATE_WORKING` | 正在处理 |
| 中断（等客户端） | `TASK_STATE_INPUT_REQUIRED` | 需要用户补充输入 |
| | `TASK_STATE_AUTH_REQUIRED` | 需要授权才能继续 |
| 终态 | `TASK_STATE_COMPLETED` | 成功完成 |
| | `TASK_STATE_FAILED` | 出错结束 |
| | `TASK_STATE_CANCELED` | 完成前被取消 |
| | `TASK_STATE_REJECTED` | Agent 决定不做：可以在创建时就拒绝，也可以做到一半发现做不了 |
| 其他 | `TASK_STATE_UNSPECIFIED` | 未知或不确定 |

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED
    [*] --> REJECTED: 创建时就拒绝
    SUBMITTED --> WORKING
    WORKING --> INPUT_REQUIRED: 需要补充信息
    WORKING --> AUTH_REQUIRED: 需要授权
    INPUT_REQUIRED --> WORKING: 客户端带 taskId 发消息
    AUTH_REQUIRED --> WORKING: 拿到凭证
    WORKING --> COMPLETED
    WORKING --> FAILED
    WORKING --> REJECTED: 做到一半决定不做
    SUBMITTED --> CANCELED: CancelTask
    WORKING --> CANCELED: CancelTask
    INPUT_REQUIRED --> CANCELED: CancelTask
    COMPLETED --> [*]
    FAILED --> [*]
    CANCELED --> [*]
    REJECTED --> [*]
```

状态名在 JSON 里写全名，如 `"TASK_STATE_COMPLETED"`。0.3 及以前写作 `"completed"`、`"input-required"`，1.0 改了，见[数据模型](../data-model/#json-的写法约定)。

规范没有给出完整的状态转移表，上图是按各状态的定义和规范中的行为要求画的示意，不是规范原图。

## 阻塞与非阻塞

`SendMessage` 默认是**阻塞**的，由请求里的 `configuration.returnImmediately` 控制：

| 模式 | 何时返回 | 之后怎么跟进 |
|---|---|---|
| 阻塞（默认，`returnImmediately` 为 `false` 或不填） | 任务进入**终态**或**中断态**时返回，带上最新状态和全部产物 | 中断态时补消息；终态就结束了 |
| 非阻塞（`returnImmediately: true`） | 创建任务后立即返回，状态通常是 `WORKING` | 轮询 `GetTask`、订阅 `SubscribeToTask` 或等推送通知 |

这个字段对三种情况无效：Agent 直接回了 Message；流式操作（本来就是实时的）；推送通知（独立于执行模式）。

## 多轮交互：补充输入

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 远程 Agent
    C->>S: SendMessage（"帮我订机票"）
    S-->>C: Task t1：INPUT_REQUIRED<br/>status.message = "从哪儿飞到哪儿？"
    C->>S: SendMessage（taskId=t1，"旧金山到纽约"）
    S-->>C: Task t1：WORKING → COMPLETED + 产物
```

要点：

- Agent 把要问的话放在 `status.message` 里
- 客户端回复时带上同一个 `taskId`（`contextId` 可带可不带，带了就必须一致）
- 对处在终态的任务发消息，会收到 `UnsupportedOperationError`

## 任务不可变

**任务一旦进入终态就不能重新开始。** 后续的任何相关交互，比如"再改改"，都必须在同一个 `contextId` 下开一个**新任务**。官方 topics 文档给出的理由：

- 客户端可以可靠地引用一个任务的状态、产物和消息，输入和输出一一对应，便于编排和追溯
- 每个新请求、细化、跟进都是一个独立的任务，便于记账和追踪每个产物的来源
- Agent 开发者不用纠结"是重启旧任务还是开新任务"

## 细化与并行跟进

细化之前的结果：在同一个 `contextId` 下发新消息，用 `referenceTaskIds` 指出参考哪个任务，Agent 回一个新任务或一条消息。

同一个 `contextId` 下可以**并行**开多个任务。官方的例子：

```mermaid
flowchart LR
    T1["任务 1：订去赫尔辛基的机票"] --> T2["任务 2：按任务 1 订酒店"]
    T1 --> T3["任务 3：按任务 1 订雪地摩托"]
    T2 --> T4["任务 4：按任务 2 加订水疗"]
```

## 产物的修订

细化任务往往会基于旧产物生成新版本。官方 topics 文档的建议：

- **版本历史由客户端维护**，不是协议的一部分。客户端最清楚哪个版本可以接受，应该记录"新产物是基于哪个旧产物"，并给用户看最新的可接受版本
- 远程 Agent 生成修订版时，应该**沿用同一个产物名称**（`name`），方便客户端对应
- 客户端要细化时，最好明确指出是哪个产物；可以在 Part 的 `metadata` 里放 `artifactId`、`taskId`
- 没指明而且有歧义时，Agent 应该进入 `INPUT_REQUIRED` 问清楚

## 任务中的授权：AUTH_REQUIRED

Agent 干到一半，发现需要授权：比如要调用某个 API 需要 OAuth 令牌，或者删除前需要人批准。A2A 让 Agent 把这件事交给客户端：

1. Agent 必须用 Task 跟踪这项工作，把状态改成 `TASK_STATE_AUTH_REQUIRED`
2. 在 `status.message` 里说明需要什么授权（除非已经通过带外方式或扩展约定好）
3. **凭证默认走带外**（比如用户在浏览器里完成 OAuth，凭证直接到 Agent），不在 A2A 消息里传；拿到后 Agent 可以直接继续，不需要客户端再发消息
4. 客户端可以回消息协商、纠正或拒绝；也可以找别的人或服务来完成授权
5. 如果客户端本身也是一个正在处理任务的 A2A Agent，它可以把自己的任务也改成 `AUTH_REQUIRED`，**把授权请求一路往上传**，形成一条链

因为凭证可能在客户端不知道的时候到达，客户端应该订阅任务、注册 Webhook 或开始轮询，否则会错过后续更新。

安全上，规范强调：`AUTH_REQUIRED` 这个状态本身**不代表**任何授权；拿到的凭证管什么范围、多久有效、能否用于后续消息，由实现或扩展定义，协议不规定。

## 取消

`CancelTask` 尽力而为，不保证成功（任务可能已经结束，或当前阶段不支持取消）。对已在终态的任务取消，返回 `TaskNotCancelableError`。取消是幂等的，重复取消效果相同。
