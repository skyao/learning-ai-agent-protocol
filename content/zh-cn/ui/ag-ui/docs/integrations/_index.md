---
title: "集成"
linkTitle: "集成"
weight: 40
date: 2026-12-02
description: >
  AG-UI 集成列表。
---

本页展示了各种 Agent User Interaction Protocol（AG-UI）集成，以演示该协议的能力与多样性。

## 前端集成 {#frontend-integrations}

* **[CopilotKit](https://copilotkit.ai)** - 为你的产品提供 AI Copilot。

## Agent 框架 {#agent-frameworks}

* **[LangChain](https://www.langchain.com/langgraph)** - 在 Agent 控制力与自主性之间取得平衡
* **[Microsoft Agent Framework](https://github.com/microsoft/agent-framework)** - 用于构建、编排和部署 AI Agent 及多 Agent 工作流的框架，支持 Python 和 .NET。
* **[Google ADK](https://google.github.io/adk-docs/)** - Google 的 Agent 开发套件，用于基于 Gemini 模型构建 AI Agent。AG-UI 同时支持 [Python 中间件](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/adk-middleware/python)和 [JavaScript 运行时集成](./google-adk-js/)，并提供一个 [ADK JavaScript 在线演示](https://dojo.ag-ui.com/adk-js/feature/agentic_chat?openCopilot=true)。
* **[Google Antigravity](https://github.com/google-antigravity/antigravity-sdk-python)** - Google 的 Agent 运行框架 SDK，在打包的本地进程中运行模型、其工具及其会话
* **[AWS Strands Agents](https://github.com/strands-agents/sdk-python)** - 一种模型驱动的 AI Agent 构建方式
* **[Mastra](https://mastra.ai)** - TypeScript Agent 框架
* **[Pydantic AI](https://github.com/pydantic/pydantic-ai)** - 可用于生产环境的 Python AI Agent
* **[Agno](https://agno.com)** - 用于构建多 Agent 系统的全栈框架
* **[LlamaIndex](https://www.llamaindex.ai)** - 面向 LLM 应用的数据框架，具备 RAG 能力和工作流编排
* **[CrewAI](https://crewai.com)** - 借助强大的 AI Agent 简化各行业的工作流。
* **[AG2](https://ag2.ai)** - 开源 AgentOS
* **[Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)** - Anthropic 的托管 Agent 会话，在 TypeScript、Python 和 .NET 中桥接到 AG-UI
* **[Claude Agent SDK](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/claude-agent-sdk)** - Anthropic 的本地 Agent SDK，通过 AG-UI 提供服务
* **[Langroid](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/langroid)** - 用于构建多 Agent LLM 应用的轻量 Python 框架
* **[OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)** - OpenAI 用于构建 Agent 应用的 Python 框架
* **[Cloudflare Agents](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/community/cloudflare-agents)** - 运行在 Cloudflare Workers 和 Durable Objects 上的 Agent，通过 AG-UI 提供服务
* **[Omnara](https://omnara.com)** - 面向持久托管 Agent 的开源控制平面，在 TypeScript 中桥接到 AG-UI（[快速开始](https://docs.ag-ui.com/integrations/omnara)）

## 基础设施 / 部署 {#infrastructure-deployment}

* **[Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/)** - 全托管基础设施，可将 AG-UI Agent 部署到生产环境，具备原生协议支持、托管认证、会话隔离和自动伸缩。参见[部署指南](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-agui.html)和[发布公告](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-bedrock-agentcore-runtime-ag-ui-protocol/)。

## 规范（标准） {#specification-standard}

* **[Oracle Open Agent Spec](http://oracle.github.io/agent-spec/)** - 用于定义 Agent 系统的可移植语言
* **[A2A Middleware](https://a2a-protocol.org/)** - 为 Agent 互操作提供权威的通用语言

## 生成式 UI {#generative-ui}

* **[A2UI](https://github.com/google/A2UI)** - 声明式生成式 UI，用于生成丰富、可交互的界面
* **[MCP Apps](https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/)** - 直接在聊天界面中渲染来自 MCP 服务器的交互式 UI 组件

## SDK {#sdks}

\| [Kotlin](https://github.com/ag-ui-protocol/ag-ui/blob/main/docs/sdk/kotlin/overview.mdx)
\| [Golang](https://github.com/ag-ui-protocol/ag-ui/blob/main/docs/sdk/go/overview.mdx)
\| [Dart](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/dart)
\| [Java](https://github.com/ag-ui-protocol/ag-ui/blob/main/docs/sdk/java/overview.mdx)
\| [Rust](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/rust/crates/ag-ui-client)
\| [Ruby](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/ruby)
\| [C++](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/c%2B%2B)
\| [.NET](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/dotnet/samples/GettingStarted)

#### （即将推出） {#coming-soon}

\| [Nim](https://github.com/ag-ui-protocol/ag-ui/pull/29)
\| [Flowise](https://github.com/ag-ui-protocol/ag-ui/issues/367)
\| [Langflow](https://github.com/ag-ui-protocol/ag-ui/issues/366)

### 客户端 {#clients}

\| [CopilotKit](https://docs.copilotkit.ai/direct-to-llm/guides/quickstart)
\| [终端 + Agent](../quickstart/clients/)
\| [聊天平台 — Slack、Microsoft Teams](https://github.com/CopilotKit/channels-sdk)
\| [React Native](https://github.com/CopilotKit/CopilotKit/tree/main/examples/v2/react-native/demo)
\| [OpenBot](https://open.bot/builders)

加入 [Discord](https://discord.gg/Jd3FzfdJa8) 与 AG-UI 社区交流。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/integrations)
