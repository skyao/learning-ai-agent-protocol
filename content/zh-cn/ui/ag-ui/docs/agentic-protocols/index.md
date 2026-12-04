---
title: "MCP、A2A 与 AG-UI"
linkTitle: "协议对比"
weight: 20
date: 2026-12-02
description: >
  了解 AG-UI 如何补充 MCP 和 A2A，并与它们协同工作。
---

## Agent 协议 {#agentic-protocols}

Agent 生态正迅速围绕一族开放、互补的协议组织起来——每一个协议都针对交互中的一个不同层面。AG-UI 已成为 AI 协议版图中的第三条腿：

![AI 协议栈](https://mintcdn.com/tawkitai/p1KIIAcVU0goF39y/images/ai-protocol-stack.png?fit=max\&auto=format\&n=p1KIIAcVU0goF39y\&q=85\&s=934df9d29866b7e61d3f95a650cf456a)

你可以通过 **AG-UI**、**MCP** 和 **A2A** 将应用直接连接到 Agent。

* **MCP**（Model Context Protocol）将 Agent 连接到工具和上下文——但这些工具本身也正在变得 Agent 化。
* **A2A**（Agent to Agent）将 Agent 连接到其他 Agent。
* **AG-UI（Agent–User Interaction）**将 Agent 连接到用户（通过面向用户的应用）。

  你可以把 AG-UI 看作**"大杂烩"协议**——它源自构建一流 Agent 应用时自下而上的真实需求。

这三种 Agent 协议互为补充，具有不同的技术目标；单个 Agent 可以、而且经常同时使用全部三种协议。

## AG-UI 与 MCP、A2A 的握手 {#ag-ui-handshakes-with-mcp-and-a2a}

AG-UI 贡献者最近加入了握手机制，允许 AG-UI 为使用 MCP 和 A2A 协议的 Agent 充当"前端"，从而让 AG-UI 客户端应用和库能够无缝使用支持 MCP 和 A2A 的 Agent。

AG-UI 的使命是支持现代 Agent 应用所需的全部构建模块。

## 生成式 UI 规范 {#generative-ui-specs}

最近发布了若干[生成式 UI 规范](../concepts/generative-ui-specs/)（包括 MCP-UI、Open JSON UI 和 A2UI），它们允许 Agent 通过交互协议交付 UI 组件。AG-UI 可与所有这些规范配合使用。请访问我们的[生成式 UI 规范页面](../concepts/generative-ui-specs/)了解更多。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/agentic-protocols)
