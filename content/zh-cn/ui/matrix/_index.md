---
title: "Matrix"
linkTitle: "Matrix"
weight: 40
date: 2026-12-04
description: >
  Matrix：开放、去中心化的即时通讯协议。用它承载人与人、人与 Agent、多人与多 Agent 在同一个房间里的交流，并和 AG-UI 配合使用
---

## 一句话

Matrix 是一个开放的即时通讯协议：用户属于某个 **homeserver**（`@alice:example.org`），在**房间**（room）里收发**事件**（event），房间的历史由所有参与的服务器共同保存、互相同步。它定义的是"一群参与者在一个持久的共享空间里交流"，不关心参与者是人还是程序。

Matrix 不是阿里推出的协议。它 2014 年发布，由非营利的 Matrix.org Foundation 维护，Element 等客户端都基于它。阿里在多 Agent 产品 AgentTeams 里**采用**了 Matrix，让人和 Agent 都在 Matrix 房间里协作，见[阿里 AgentTeams 案例](agentteams/)。

## 为什么放在这里

这一组笔记的目标：**用 Matrix 承载 IM 交互**，覆盖三类对话：

| 对话 | 谁在房间里 | 主要用到 |
|---|---|---|
| 人和人聊天 | 两个或多个人 | 纯 Matrix |
| 人和 Agent 聊天 | 一个人 + 一个 Agent | Matrix + **AG-UI** |
| 群聊 | 多个人 + 多个 Agent | Matrix + AG-UI + 触发、上下文、并发规则 |

## 和 AG-UI 的分工

两者解决的不是同一个问题，正好互补：

| | AG-UI | Matrix |
|---|---|---|
| 回答的问题 | 一次 Agent **运行**的过程怎么实时传到前端 | 一个**会话**里谁说了什么，怎么持久保存、多端同步 |
| 基本单位 | 一次运行（run）：一个请求 + 一条事件流 | 一个房间（room）：一条持久的事件时间线 |
| 参与者 | 一个前端 ↔ 一个 Agent | 任意多个人和程序，平等的房间成员 |
| 流式输出、工具调用、状态、中断 | 有，都是一等概念 | 没有标准机制 |
| 持久化、多端同步、离线消息、推送通知 | 不管 | 有，都是一等概念 |
| 群聊、成员与权限、已读、回复、线程、表情回应 | 不管 | 有 |
| 联邦、端到端加密 | 不管 | 有 |

一句话：**Matrix 是"会话的事实记录"，AG-UI 是"一次运行的实时通道"。** 什么时候用哪个、怎么组合，见[分工与选型](division/)；两者都用时怎么接起来，见[与 AG-UI 联合](with-ag-ui/)。

```mermaid
flowchart LR
    subgraph Clients["客户端"]
        Web["自己的 Web 应用<br/>Matrix SDK + AG-UI 客户端"]
        El["Element 等<br/>任意 Matrix 客户端"]
    end
    HS["Homeserver<br/>Synapse / Tuwunel"]
    GW["Agent 网关<br/>Matrix AppService<br/>持有所有 Agent 账号"]
    subgraph Agents["Agent"]
        A1["Agent A"]
        A2["Agent B"]
    end
    Web -- "Matrix C-S API<br/>收发消息" --> HS
    El -- "Matrix C-S API" --> HS
    HS -- "AppService API<br/>推送房间事件" --> GW
    Web -. "AG-UI<br/>实时流（可选）" .-> GW
    GW -- "AG-UI / ACP / A2A …" --> A1
    GW --> A2
```

## 基本信息

| 项 | 内容 |
|---|---|
| 维护方 | Matrix.org Foundation（非营利） |
| 规范 | [spec.matrix.org](https://spec.matrix.org/)，最新发布 **v1.19**（2026-07-08）；主分支上已合入、标为 v1.20 新增的有粘性事件（MSC4354）、可取消的延迟事件（MSC4140）等 |
| 主要 API | Client-Server API、Server-Server API（联邦）、Application Service API |
| 默认房间版本 | 12 |
| 服务端实现 | Synapse（Element 维护，主力）、Tuwunel（conduwuit 的官方继任者）、Continuwuity（社区）、Dendrite（仅安全维护） |
| 客户端 | Element Web / Element X、FluffyChat 等；SDK：matrix-js-sdk、matrix-rust-sdk、mautrix（Go / Python） |
| 变更机制 | MSC（Matrix Spec Change）提案，合并后进入规范 |

## 阅读顺序

1. [基础](basics/)：概念总览与模型图、homeserver、房间、事件、消息与对话、同步、成员与权限、Spaces、加密
2. [采纳情况](adoption/)：政府、国际组织、医疗、开源社区、商业产品，基金会治理，以及说服时该讲和该承认的
3. [即时通讯功能](messaging/)：消息类型、回复、线程、编辑、表情回应、提及、输入状态、已读，以及消息怎么组织成会话
4. [Agent 接入](bots/)：Bot 与 AppService、加密、流式输出的现状、交互式消息
5. [分工与选型](division/)：职责划分规则、任务与产物放在哪里、四种组合模式、什么场景用哪个、常见误用、演进路径
6. [与 AG-UI 联合](with-ag-ui/)：模式 3 的详细设计：架构、入口、字段映射、流式、中断、历史
7. [三个场景](scenarios/)：人和人、人和 Agent、多人多 Agent 群聊
8. [对接钉钉、飞书](external-im/)：机器人接口的限制、三种方案、外部 IM 适配器的入口模式与镜像模式
9. [阿里 AgentTeams 案例](agentteams/)
10. [参考资料](reference/)
