---
title: "AG-UI 与生成式 UI"
linkTitle: "生成式 UI"
weight: 70
date: 2026-12-01
description: >
  AG-UI 与 A2UI、MCP Apps、Open-JSON-UI 等生成式 UI 规范的关系
---

> 资料来源：[Generative UI Specs](https://docs.ag-ui.com/concepts/generative-ui-specs)、[CopilotKit: The State of Agentic UI](https://copilotkit.ai/blog/the-state-of-agentic-ui-comparing-ag-ui-mcp-ui-and-a2ui-protocols)、[Google: A2UI + MCP Apps](https://developers.googleblog.com/en/a2ui-and-mcp-apps/)，2026-12 查阅。

## AG-UI 不是生成式 UI 规范

最容易混淆的一点：AG-UI **不定义** UI 长什么样。它是"用户交互协议"，提供 Agent 与前端之间的双向运行时连接；生成式 UI 规范定义的是"界面描述"本身。前者是管道，后者是管道里传的一种内容。

| 规范 | 发起方 | 形式 |
|---|---|---|
| A2UI | Google | 基于 JSONL 的声明式 UI，支持流式，平台无关；宿主用自己的组件渲染 |
| Open-JSON-UI | OpenAI | 其内部声明式 UI schema 的开放标准化 |
| MCP-UI / MCP Apps | Microsoft + Shopify 发起，后成为 MCP 扩展 | 在沙箱 iframe 中运行开发者自己写的 Web 应用 |

AG-UI 原生支持以上规范，也支持自定义格式。

## 三种生成式 UI 模式

CopilotKit 按"控制度 vs 自由度"把生成式 UI 分成三类：

| 模式 | 控制度 | 自由度 | 代表 | 做法 |
|---|---|---|---|---|
| 受控 | 高 | 低 | AG-UI（前端工具 / 工具渲染） | 前端预先写好组件，Agent 只决定何时显示、传什么参数 |
| 声明式 | 中 | 中 | A2UI、Open-JSON-UI | Agent 输出 UI 描述，宿主按自己的设计系统渲染 |
| 开放 | 低 | 高 | MCP Apps | Agent 提供完整 Web 应用，在 iframe 里运行 |

## 怎么组合

- A2UI v1.0 规范把 AG-UI 列为 Agent ↔ 用户交互的**标准传输绑定**；A2UI v0.9 发布时，任何 AG-UI Agent 都可以通过 AG-UI 中间件驱动 A2UI（CopilotKit 提供 `--framework a2ui` 模板）。见 [A2UI 传输与集成](../../a2ui/transport/)
- AG-UI 官方集成列表也把 MCP Apps 列为"已支持"
- 反过来，用 A2UI 或 MCP Apps **不一定**需要 AG-UI；AG-UI 的价值在于统一了"运行过程"这一层（流式文本、工具调用、状态、中断），而不仅仅是 UI

更多 A2UI 和 MCP Apps 的内容见同级的 [A2UI](../../a2ui/) 和 [MCP Apps](../../mcp-apps/)。
