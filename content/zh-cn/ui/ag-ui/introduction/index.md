---
title: "AG-UI 介绍"
linkTitle: "介绍"
weight: 10
date: 2026-12-01
description: >
  AG-UI 解决什么问题、起源、能力清单和生态支持
---

> 资料来源：[AG-UI Introduction](https://docs.ag-ui.com/introduction)、[GitHub README](https://github.com/ag-ui-protocol/ag-ui)，2026-12 查阅。

## 是什么

AG-UI 是一个开放、轻量、基于事件的协议，用来标准化 AI Agent 与面向用户的应用之间的连接。它是一条**双向**通道：Agent 把状态、UI 意图、执行进度推给前端，前端把用户输入、工具结果、审批决定送回 Agent。

"客户端"不一定是网页。终端、移动应用、Slack / Teams 这样的聊天平台都可以是 AG-UI 客户端。

## 为什么需要

传统 Web 应用是请求/响应模型。Agent 应用打破了这个模型：

- **长时间运行**：一次任务要跑很久，过程中不断产出中间结果，需要流式推送
- **不确定性**：Agent 会以不可预知的方式驱动 UI
- **结构化与非结构化混合**：既有自然语言文本，也有工具调用、状态对象
- **组合**：Agent 会调用子 Agent，甚至递归

如果每个 Agent 框架都自己定义一套前端通信格式，前端就要为每个框架写一遍适配。AG-UI 在 HTTP / WebSocket 之上加一层统一的事件抽象，让"任意前端 × 任意 Agent 框架"可以直接互通。

## 起源

AG-UI 源自 CopilotKit 与 LangChain、CrewAI 的合作，2025-05 发布。GitHub 组织是 `ag-ui-protocol`，MIT 许可。2026 年发布 1.0，README 称 1.0 是由 JSON Schema 支撑的稳定、冻结的规范，并且**双向向后兼容**：0.x 的 Agent 能配 1.0 的客户端，反之亦然。

## 能力清单

官方列出的构建模块（部分已实现，部分在路上）：

- 流式聊天、多模态
- 生成式 UI（静态 / 声明式）
- 共享状态（只读和读写）
- 思考步骤（reasoning）
- 前端工具调用、后端工具渲染
- 中断（人在回路）
- 子 Agent 与组合
- Agent 引导（steering）
- 工具输出流式传输
- 自定义事件

## 生态支持（2026-12）

> 下表按 AG-UI 项目自己的分类整理。逐项核实厂商证据、按证据强度分级的版本见 [采用情况](../adoption/)。

| 类别 | 项目 |
|---|---|
| 合作伙伴集成 | LangChain（LangGraph）、CrewAI |
| 一方（框架自带）集成 | Microsoft Agent Framework、Google ADK（Python / JS）、Google Antigravity、AWS Strands Agents、Mastra、Pydantic AI、Agno、LlamaIndex、AG2 |
| 社区集成 | Claude Agent SDK、Claude Managed Agents、OpenAI Agents SDK、Cloudflare Agents、Spring AI、IBM watsonx Orchestrate、Langroid、Omnara、Genkit（Go） |
| 部署平台 | Amazon Bedrock AgentCore（2026-03 宣布支持 AG-UI，SSE 和 WebSocket） |
| 规范 | Oracle Agent Spec |
| 其他协议 | A2A 中间件、MCP、MCP Apps、A2UI |
| 客户端 | CopilotKit、Slack & Teams、终端、React Native、OpenBot |
| SDK | 一方：TypeScript（`@ag-ui/client`、`@ag-ui/core`）、Python（`ag-ui-protocol`）、.NET（`AGUI.Client`）；社区：Kotlin、Go、Java、Dart、Rust、Ruby、C++、Swift |

README 显示约 2.2 万 star（2026-12）。官方提供 [Dojo](https://dojo.ag-ui.com/)，每个集成都有可交互的演示。
