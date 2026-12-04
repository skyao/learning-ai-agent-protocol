---
title: "A2A (Agent2Agent Protocol)"
linkTitle: "A2A"
weight: 20
menu:
  main:
    weight: 20
    pre: <i class='fas fa-paper-plane'></i>
date: 2026-12-04
cascade:
- type: "docs"
description: >
  A2A（Agent2Agent Protocol）：一个 Agent 把任务委托给另一个 Agent，并跟踪状态、拿回产物的开放协议
---

> 本章依据 A2A 规范 1.0（仓库 [a2aproject/A2A](https://github.com/a2aproject/A2A) 中的 `docs/specification.md` 和 `specification/a2a.proto`，2026-12-04 的版本），以及仓库里的 CHANGELOG、GOVERNANCE 和官方 topics 文档。旧版（0.3 及以前）的写法只在[版本与治理](versions/)里对照说明。

## 一句话

A2A 让一个 Agent（客户端）把**整个任务**交给另一个 Agent（远程 Agent）：发一条消息过去，对方返回一个有状态的 **Task**，客户端跟踪它的状态，最后拿回 **Artifact**（产物）。对方是黑盒，不需要暴露自己的模型、工具和记忆。

## 在协议栈中的位置

| 交互对象 | 协议 |
|---|---|
| Agent ↔ 工具与数据 | MCP |
| **Agent ↔ Agent** | **A2A** |
| Agent ↔ 用户（应用前端） | AG-UI |
| 人 ↔ 人 ↔ Agent（IM 会话） | Matrix |

规范附录 B 自己的说法：MCP 是 Agent "使用"一个能力，A2A 是 Agent 之间"合作"或"委托"。一个 A2A 远程 Agent 在内部完全可以用 MCP 调工具。

## 基本信息

| 项 | 内容 |
|---|---|
| 起源 | Google，2025-04-09 发布 |
| 治理 | 2025-06-23 捐给 Linux Foundation；技术指导委员会（TSC）9 个席位，现为 AAIF 项目，见[版本与治理](versions/) |
| 当前版本 | 1.0（规范 1.0.0 于 2026-03-12 发布，1.0.1 于 2026-05-26 发布，只修 bug） |
| 权威定义 | `a2a.proto` 是唯一的规范性定义，JSON Schema 和各语言 SDK 都从它生成 |
| 协议绑定 | JSON-RPC 2.0、gRPC、HTTP+JSON（REST）三种，功能必须等价；也允许自定义绑定 |
| 流式与异步 | SSE 流式；Webhook 推送通知；轮询 |
| 官方 SDK | Python、Go、Java、JavaScript、C#/.NET、Rust |
| 许可 | Apache 2.0 |
| 文档 | [a2a-protocol.org](https://a2a-protocol.org/latest/specification/) |

## 阅读顺序

1. [介绍](introduction/)：A2A 解决什么问题，设计原则，规范的三层结构，和 MCP、AG-UI、Matrix 的分工
2. [核心概念](concepts/)：Agent Card、Task、Message、Part、Artifact、contextId，一张模型图看清它们的关系
3. [任务生命周期](tasks/)：状态机、阻塞与非阻塞、多轮交互、任务不可变、产物的修订
4. [数据模型](data-model/)：Task、Message、Part、Artifact、流式事件的字段，以及 JSON 的写法约定
5. [操作与绑定](operations/)：11 个操作在 JSON-RPC、gRPC、REST 下的名字，请求参数，错误码，版本协商
6. [更新的投递](updates/)：轮询、流式、推送通知三种方式，各自什么时候用
7. [Agent Card](agent-card/)：字段、发现方式、缓存、签名、认证方案、扩展 Agent Card
8. [扩展](extensions/)：怎么在不改核心规范的前提下增加能力
9. [版本与治理](versions/)：版本历史、1.0 的破坏性变更、TSC、SDK 与工具、采用情况
10. [前史](history/)：并入 A2A 的 IBM Agent Communication Protocol
11. [参考资料](reference/)
