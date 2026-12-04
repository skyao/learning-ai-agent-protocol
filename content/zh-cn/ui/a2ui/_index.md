---
title: "A2UI"
linkTitle: "A2UI"
weight: 20
date: 2026-12-04
description: >
  A2UI（Agent-to-User Interface）：声明式生成 UI 协议，Agent 以 JSON 消息流描述界面，客户端用自己的原生组件渲染
---

## 一句话

A2UI 让 Agent 用一串 JSON 消息**描述**一个可交互的界面，客户端用**自己的原生组件**把它画出来。Agent 发的是数据，不是 HTML 或代码，官方说法是"像数据一样安全，像代码一样有表达力"。

## 和 AG-UI 的分工

| | AG-UI | A2UI |
|---|---|---|
| 回答的问题 | Agent 的运行过程怎么传到前端 | 界面长什么样 |
| 内容 | 文本流、工具调用、状态、中断等事件 | 组件树、数据模型、用户动作 |
| 关系 | 管道 | 管道里传的一种内容 |

A2UI v1.0 规范把 AG-UI 列为 Agent ↔ 用户交互的**标准传输绑定**；A2UI 也可以跑在 A2A、MCP、WebSocket、REST 上。

## 基本信息

| 项 | 内容 |
|---|---|
| 发起方 | Google（A2UI Team），Opal、Gemini Enterprise、Flutter GenUI 团队参与；CopilotKit 首日兼容 |
| 发布 | 2025-12-15 公开（v0.8）；2026-04-17 v0.9；2026-11-11 v1.0 稳定版 |
| 当前版本 | v1.0 |
| 许可 | Apache 2.0 |
| 仓库 | [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)（最初在 google/A2UI） |
| 文档 | [a2ui.org](https://a2ui.org/) |
| 渲染器 | Web：React、Angular、Lit（支持 v0.8、v0.9.1、v1.0）；Flutter、SwiftUI（v0.9.1、v1.0）；Jetpack Compose（AndroidX 发布，目前只到 v0.9.1） |
| Agent SDK | Python、TypeScript、Dart；Swift 和 Kotlin 只做客户端渲染 |
| 版本状态 | v1.0 current；v0.9.1、v0.9 previous；v0.8 deprecated（仓库 `specification/versions.json`） |

## 阅读顺序

1. [介绍](introduction/)：为什么不直接发 HTML，设计原则，采用情况
2. [消息](messages/)：Agent → 渲染器、渲染器 → Agent 的全部消息类型
3. [组件与数据绑定](components-and-data/)：扁平组件列表、root、JSON Pointer 绑定、双向绑定
4. [目录](catalogs/)：catalog 契约、基础目录的 18 个组件、目录协商
5. [函数与校验](functions/)：客户端函数、双向函数调用、`@checks`
6. [推理格式](inference-formats/)：模型写 A2UI Express，SDK 编译成线上 JSON；推理、传输、渲染三层架构
7. [传输与集成](transport/)：AG-UI、A2A、MCP 绑定，与 MCP Apps 的三种组合
8. [版本演进](versions/)：v0.8 → v0.9 → v0.9.1 → v1.0
9. [参考资料](reference/)
