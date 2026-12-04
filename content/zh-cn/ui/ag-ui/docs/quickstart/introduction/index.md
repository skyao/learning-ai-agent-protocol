---
title: "简介"
linkTitle: "简介"
weight: 10
date: 2026-12-02
description: >
  了解如何开始构建 AG-UI 集成。
---

> 了解如何开始构建 AG-UI 集成

<video src="https://copilotkit-public-assets.s3.us-east-1.amazonaws.com/docs/ag-ui/ag-ui-animation-simple.mp4" autoPlay playsInline muted />

## 什么是集成？ {#what-is-an-integration}

AG-UI 集成让你的 Agent 能够使用 AG-UI 协议。这意味着你的 Agent 可以与任何兼容 AG-UI 的客户端应用协作——例如聊天界面、copilot 或自定义 AI 工具。

可以把它看作是为你的 Agent 添加一个通用翻译器。你无需为每个客户端构建自定义 API，只需实现一次 AG-UI，即可立即与任何兼容的应用协作。

与 AG-UI 集成的 Agent 可以：

* **流式返回响应**——随着生成过程实时呈现文本
* **调用客户端工具**——你的 Agent 可以使用客户端定义的函数和服务
* **共享状态**——你的 Agent 状态是双向共享状态
* **通用执行**——与任何兼容 AG-UI 的客户端应用集成
* **以及更多！**——在[此处](../../concepts/events/)查看完整规范。

### 什么时候需要自己构建集成？ {#when-should-i-make-any-integration}

如果你需要的集成未列在我们的[集成页面](../../integrations/)上，你就需要构建一个集成。我们在下文提供了几份指南！

不过，如果你想使用现有的集成（例如 LangGraph、CrewAI、Mastra 等），可以跳过这一步，直接进入[构建应用](../applications/)。

## 集成的类型 {#types-of-integrations}

既然你已经确定需要构建集成，那太好了——实现 AG-UI 集成有**两种主要方式**：

> [card] [服务端实现](../server/)
>
> 从你的 Agent 或服务端**直接发出 AG-UI 事件**。

> [card] [中间件实现](../middleware/)
>
> **把现有协议**和应用**转换为 AG-UI 事件**。

### 何时使用服务端实现 {#when-to-use-a-server-implementation}

服务端实现允许你从 Agent 或服务端直接发出 AG-UI 事件。如果你没有使用 Agent 框架，或者尚未为你的 Agent 框架创建协议，这是最好的入门方式。

服务端实现也非常适合：

* 从零构建**新的 Agent 框架**
* 对事件如何发出以及发出什么事件拥有**最大控制权**
* 将你的 Agent 作为**独立 API** 暴露

### 何时使用中间件实现 {#when-to-use-a-middleware-implementation}

中间件是更灵活的选择。它允许你把现有协议和应用转换为 AG-UI 事件，从而在现有系统与 AG-UI 之间建立桥梁。

中间件非常适合：

* 将你**现有的协议或 API****通用地转换**
* 在**现有系统或框架**的范围内工作
* **当你无法直接控制** Agent 框架或系统时

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/quickstart/introduction)
