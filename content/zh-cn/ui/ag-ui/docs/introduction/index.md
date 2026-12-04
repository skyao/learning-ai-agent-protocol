---
title: "AG-UI 概览"
linkTitle: "概览"
weight: 10
date: 2026-12-02
description: >
  AG-UI 是一个开放、轻量、基于事件的协议，用于标准化 AI Agent 与面向用户的应用之间的连接。
---

## Agent–User 交互（AG-UI）协议 {#the-agentuser-interaction-ag-ui-protocol}

AG-UI 是一个**开放**、**轻量**、**基于事件**的协议，用于标准化 AI Agent 与面向用户的应用之间的连接方式。

AG-UI 被设计为面向用户的应用与任意 Agent 后端之间的通用双向连接。

它以简单和灵活为目标，标准化了 Agent 状态、UI 意图和用户交互如何在你的模型/Agent 运行时与面向用户的前端应用之间流动——让应用开发者能够快速交付可靠、可调试、用户友好的 Agent 功能，同时专注于应用本身的需求，避免复杂的临时拼接。

![AG-UI 概览](https://mintcdn.com/tawkitai/p1KIIAcVU0goF39y/images/ag-ui-overview-with-partners.png?fit=max\&auto=format\&n=p1KIIAcVU0goF39y\&q=85\&s=62e8ee85a2e1623d1bfbbea76227ca99)

***

## Agent 协议 {#agentic-protocols}

> [!NOTE]
>
> **分不清 "A2UI" 和 "AG-UI"？** 这很正常！尽管名字相似，它们其实差别很大，而且可以很好地配合使用。A2UI 是一种[生成式 UI 规范](../concepts/generative-ui-specs/)——让 Agent 能够交付 UI 组件；而 AG-UI 是 Agent↔用户交互协议——将 Agent 前端连接到任意 Agent 后端。[了解更多](https://copilotkit.ai/ag-ui-and-a2ui)

AG-UI 是三种重要的开放 [Agent 协议](../agentic-protocols/)之一。

| **层面** | **协议 / 示例** | **用途** |
| - | - | - |
| **Agent ↔ 用户交互** | **AG-UI（Agent–User Interaction Protocol）** | 开放、基于事件的标准，将 Agent 连接到面向用户的应用——实现实时、多模态、交互式体验。 |
| **Agent ↔ 工具与数据** | **MCP（Model Context Protocol）** | 开放标准（由 Anthropic 发起），让 Agent 能够安全地连接外部系统——工具、工作流和数据源。 |
| **Agent ↔ Agent** | **A2A（Agent to Agent）** | 开放标准（由 Google 发起），定义了 Agent 如何在分布式 Agent 系统中协作和共享工作。 |

***

## 构建模块（现状与规划） {#building-blocks-today-upcoming}

流式聊天

为多轮会话提供实时的 token 与事件流，并支持取消与恢复。

多模态

类型化附件与实时媒体（文件、图像、音频、转录文本）；支持语音、预览、标注和来源信息。

生成式 UI（静态）

在应用控制下，将模型输出渲染为稳定的类型化组件。

生成式 UI（声明式）

一种小型声明式语言，用于构建受限但开放的 Agent UI；Agent 提出组件树和约束，应用负责校验并挂载。

共享状态

（只读与读写）。Agent 与应用之间共享的类型化存储，具备流式事件溯源差异和冲突解决能力，支持流畅协作。

思考步骤

可视化来自追踪和工具事件的中间推理过程；不暴露原始思维链。

前端工具调用

从 Agent 到前端执行操作的类型化交接，以及反向的交接。

后端工具渲染

在应用和聊天中可视化后端工具输出，将副作用作为一等事件发出。

中断（人在回路）

在不丢失状态的情况下于流程中途暂停、批准、编辑、重试或升级。

子代理与组合

带作用域状态、追踪和取消能力的嵌套委派。

Agent 操控

通过实时用户输入动态重定向 Agent 执行，以引导行为和结果。

工具输出流

流式传输工具结果和日志，使 UI 能够实时渲染长时间运行的副作用。

自定义事件

为协议未覆盖的需求提供开放式数据交换。

***

## 为什么 Agent 应用需要 AG-UI {#why-agentic-apps-need-ag-ui}

Agent 应用打破了前 Agent 时代主导前后端开发的简单请求/响应模型：客户端发出请求，服务端返回数据，客户端渲染数据，交互结束。

#### 面向用户的 Agent 有哪些要求 {#the-requirements-of-userfacing-agents}

虽然 Agent 本质上只是软件，但它们表现出一些特性，使得通过传统 REST/GraphQL API 来提供服务颇具挑战：

* Agent 是**长时间运行**的，并且会**流式**输出中间工作——通常跨越多个会话轮次。
* Agent 是**非确定性的**，并且能够**以非确定的方式控制应用 UI**。
* Agent 同时混合**结构化与非结构化 IO**（例如文本与语音，以及工具调用和状态更新）。
* Agent 需要用户可交互的**组合**能力：例如它们可能调用子代理，且常常是递归调用。
* 还有更多……

AG-UI 是一个基于事件的协议，支持 Agent 前端与后端之间的动态通信。它构建在 Web 的基础协议（HTTP、WebSocket）之上，作为为 Agent 时代设计的抽象层，弥合传统客户端-服务端架构与 AI Agent 动态、有状态特性之间的鸿沟。

***

## AG-UI 实践 {#ag-ui-in-action}

<video width="100%" height="auto" autoPlay muted loop controls>
  <source src="https://mintcdn.com/tawkitai/3646SYYoMG8sZMDf/videos/Dojo-overview.mp4?fit=max&auto=format&n=3646SYYoMG8sZMDf&q=85&s=0b26be27024fa21fcadace432f310d64" type="video/mp4" />

  你的浏览器不支持 video 标签。
</video>

你可以在 [AG-UI Dojo](https://dojo.ag-ui.com/) 中使用你选择的框架查看 AG-UI 功能的演示应用，其中包含预览、代码和演练文档。

***

## 支持的集成 {#supported-integrations}

AG-UI 诞生于 CopilotKit 与 LangChain、CrewAI 的初始**合作**——并将极受欢迎的 Agent-用户交互基础设施带给了更广泛的 Agent 生态。

**一方（1st party）** = 内置 AG-UI 并提供指导文档的平台。

### 直连 LLM {#direct-to-llm}

| 框架 | 状态 | AG-UI 资源 |
| :- | - | - |
| Direct to LLM | 已支持 | [文档](https://docs.copilotkit.ai/direct-to-llm) |

### Agent 框架 - 合作伙伴 {#agent-framework---partnerships}

| 框架 | 状态 | AG-UI 资源 |
| :- | - | - |
| [LangChain](https://www.langchain.com/langgraph) | 已支持 | [文档](https://docs.copilotkit.ai/langgraph/)、[演示](https://dojo.ag-ui.com/langgraph-fastapi/feature/shared_state) |
| [CrewAI](https://crewai.com/) | 已支持 | [文档](https://docs.copilotkit.ai/crewai-flows)、[演示](https://dojo.ag-ui.com/crewai/feature/shared_state) |

### Agent 框架 - 一方支持 {#agent-framework---1st-party}

| 框架 | 状态 | AG-UI 资源 |
| :- | - | - |
| [Microsoft Agent Framework](https://azure.microsoft.com/en-us/blog/introducing-microsoft-agent-framework/) | 已支持 | [文档](https://docs.copilotkit.ai/microsoft-agent-framework)、[演示](https://dojo.ag-ui.com/microsoft-agent-framework-dotnet/feature/shared_state) |
| [Google ADK](https://google.github.io/adk-docs/get-started/) | 已支持 | [文档](https://docs.copilotkit.ai/adk)、[演示](https://dojo.ag-ui.com/adk-middleware/feature/shared_state?openCopilot=true) |
| [Google ADK (JavaScript)](https://adk.dev/get-started/typescript/) | 已支持 | [快速开始](../integrations/google-adk-js/)、[演示](https://dojo.ag-ui.com/adk-js/feature/agentic_chat?openCopilot=true) |
| [Google Antigravity](https://github.com/google-antigravity/antigravity-sdk-python) | 已支持 | [文档](https://docs.copilotkit.ai/google-antigravity)、[演示](https://dojo.ag-ui.com/antigravity/feature/shared_state) |
| [AWS Strands Agents](https://github.com/strands-agents/sdk-python) | 已支持 | [文档](https://docs.copilotkit.ai/aws-strands)、[演示](https://dojo.ag-ui.com/aws-strands/feature/shared_state) |
| [AWS Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-agui-protocol-contract.html) | 已支持 | [文档](https://github.com/awslabs/fullstack-solution-template-for-agentcore) |
| [Mastra](https://mastra.ai/) | 已支持 | [文档](https://docs.copilotkit.ai/mastra/)、[演示](https://dojo.ag-ui.com/mastra/feature/tool_based_generative_ui) |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | 已支持 | [文档](https://docs.copilotkit.ai/pydantic-ai/)、[演示](https://dojo.ag-ui.com/pydantic-ai/feature/shared_state) |
| [Agno](https://github.com/agno-agi/agno) | 已支持 | [文档](https://docs.copilotkit.ai/agno/)、[演示](https://dojo.ag-ui.com/agno/feature/tool_based_generative_ui) |
| [LlamaIndex](https://github.com/run-llama/llama_index) | 已支持 | [文档](https://docs.copilotkit.ai/llamaindex/)、[演示](https://dojo.ag-ui.com/llamaindex/feature/shared_state) |
| [AG2](https://ag2.ai/) | 已支持 | [文档](https://docs.copilotkit.ai/ag2/) [演示](https://dojo.ag-ui.com/ag2/feature/shared_state) |
| [AWS Bedrock Agents](https://aws.amazon.com/bedrock/agents/) | 进行中 | – |

### Agent 框架 - 社区 {#agent-framework---community}

| 框架 | 状态 | AG-UI 资源 |
| :- | - | - |
| [Claude Agent SDK](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/claude-agent-sdk) | 已支持 | [演示](https://dojo.ag-ui.com/claude-agent-sdk-python/feature/shared_state) |
| [Claude Managed Agents SDK](https://platform.claude.com/docs/en/managed-agents/overview) | 已支持 | [集成](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/claude-managed-agents)、[演示](https://dojo.ag-ui.com/claude-managed-agents-python/feature/tool_based_generative_ui) |
| [Langroid](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/langroid) | 已支持 | [演示](https://dojo.ag-ui.com/langroid/feature/shared_state) |
| [Omnara](https://omnara.com) | 已支持 | [快速开始](https://docs.ag-ui.com/integrations/omnara)、[集成](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/community/omnara/typescript)、[演示](https://dojo.ag-ui.com/omnara/feature/tool_based_generative_ui) |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | 已支持 | [集成](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/openai-agents)、[演示](https://dojo.ag-ui.com/openai-agents-python/feature/tool_based_generative_ui) |
| [Cloudflare Agents](https://developers.cloudflare.com/agents/) | 已支持 | [集成](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/community/cloudflare-agents) |

### Agent 交互协议 {#agent-interaction-protocols}

| 协议 | 状态 | AG-UI 资源 | 集成方式 |
| :- | - | - | - |
| [A2A Middleware](https://a2a-protocol.org/) | 已支持 | [文档](https://docs.copilotkit.ai/a2a-protocol) | 合作伙伴 |

### 基础设施 / 部署 {#infrastructure-deployment}

| 平台 | 状态 | AG-UI 资源 | 集成方式 |
| :- | - | - | - |
| [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/) | 已支持 | [文档](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-agui.html) | 一方支持 |

### 规范（标准） {#specification-standard}

| 框架 | 状态 | AG-UI 资源 |
| :- | - | - |
| [Oracle Agent Spec](http://oracle.github.io/agent-spec/) | 已支持 | [文档](https://go.copilotkit.ai/copilotkit-oracle-docs)、[演示](https://dojo.ag-ui.com/agent-spec-langgraph/feature/tool_based_generative_ui) |

### 生成式 UI {#generative-ui}

| 框架 | 状态 | AG-UI 资源 |
| :- | - | - |
| [A2UI](https://github.com/google/A2UI) | 已支持 | [文档](../concepts/generative-ui-specs/) |
| [MCP Apps](https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/) | 已支持 | [文档](https://docs.copilotkit.ai/generative-ui-specs/mcp-apps) |

### SDK {#sdks}

| SDK | 状态 | AG-UI 资源 | 集成方式 |
| :- | - | - | - |
| [Kotlin]() | 已支持 | [入门](https://github.com/ag-ui-protocol/ag-ui/blob/main/docs/sdk/kotlin/overview.mdx) | 社区 |
| [Golang]() | 已支持 | [入门](https://github.com/ag-ui-protocol/ag-ui/blob/main/docs/sdk/go/overview.mdx) | 社区 |
| [Dart]() | 已支持 | [入门](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/dart) | 社区 |
| [Java]() | 已支持 | [入门](https://github.com/ag-ui-protocol/ag-ui/blob/main/docs/sdk/java/overview.mdx) | 社区 |
| [Rust]() | 已支持 | [入门](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/rust/crates/ag-ui-client) | 社区 |
| [Ruby]() | 已支持 | [入门](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/ruby) | 社区 |
| [C++]() | 已支持 | [GitHub 源码](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/c%2B%2B) | 社区 |
| [.NET]() | 已支持 | [入门](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/dotnet/samples/GettingStarted) | 社区 |
| [Nim]() | 进行中 | [PR](https://github.com/ag-ui-protocol/ag-ui/pull/29) | 社区 |
| [Flowise]() | 进行中 | [GitHub 源码](https://github.com/ag-ui-protocol/ag-ui/issues/367) | 社区 |
| [Langflow]() | 进行中 | [GitHub 源码](https://github.com/ag-ui-protocol/ag-ui/issues/366) | 社区 |

### 客户端 {#clients}

| 客户端 | 状态 | AG-UI 资源 | 集成方式 |
| :- | - | - | - |
| [CopilotKit](https://github.com/CopilotKit/CopilotKit) | 已支持 | [入门](https://docs.copilotkit.ai/direct-to-llm/guides/quickstart) | 一方支持 |
| [终端 + Agent]() | 已支持 | [入门](../quickstart/clients/) | 社区 |
| 聊天平台（Slack、Microsoft Teams） | 已支持 | [Channels SDK](https://github.com/CopilotKit/channels-sdk)、[OpenTag 示例](https://github.com/CopilotKit/OpenTag) | 一方支持 |
| [React Native](https://reactnative.dev/) | 已支持 | [示例](https://github.com/CopilotKit/CopilotKit/tree/main/examples/v2/react-native/demo) | 一方支持 |
| [OpenBot](https://open.bot) | 已支持 | [入门](https://open.bot/builders)、[源码](https://github.com/CopilotKit/OpenBot) | 一方支持 |

AG-UI 客户端不一定是 Web 应用。该协议描述的是事件流而非渲染目标，因此终端、移动应用或聊天平台都可以作为客户端。

聊天平台客户端是任何人都可以基于 AG-UI 构建的东西。[Channels SDK](https://github.com/CopilotKit/channels-sdk) 是其中一种实现，而 [OpenTag](https://github.com/CopilotKit/OpenTag) 是基于它构建的完整应用：一个 Python LangGraph Agent 通过 AG-UI 提供服务，接入 Slack 和 Microsoft Teams。在该应用中，Agent 及其运行时是自托管的，而平台凭证和消息投递由 CopilotKit Intelligence 处理——这是一个托管服务，不属于协议的一部分。

[OpenBot](https://open.bot) 是协议客户端侧的完整应用：一个面向 AI 同事的开源工作空间，可连接任意 AG-UI Agent 端点。每个同事都可以拥有自己的计算机，包含浏览器、文件和工具，它执行的每个操作都会在运行前根据部署的策略进行检查。应用由你自己托管。它将线程和记忆保存在 CopilotKit Intelligence 中，这是一个独立服务，不属于协议的一部分，CopilotKit 可以为你托管，也可以由你自己运行。

***

## 快速开始 {#quick-start}

选择适合你需求的路径：

> [card] [构建 Agent 应用](../quickstart/applications/)
>
> 构建由 AG-UI 兼容 Agent 驱动的 Agent 应用。

> [card] [构建新的 AG-UI 集成](../quickstart/introduction/)
>
> 为新的 Agent 框架构建集成、构建自定义内部方案，或在不使用任何 Agent 框架的情况下使用 AG-UI。

> [card] [构建 AG-UI 兼容客户端](../quickstart/clients/)
>
> 为 AG-UI 兼容 Agent 构建新的客户端（Web、移动端、Slack、消息平台等）。

## 探索 AG-UI {#explore-ag-ui}

深入了解 AG-UI 的核心概念与能力：

> [card] [核心架构](../concepts/architecture/)
>
> 了解 AG-UI 如何连接 Agent、协议和前端

> [card] [事件](../concepts/events/)
>
> 了解 AG-UI 的事件驱动协议

## 资源 {#resources}

探索指南、工具和集成，帮助你构建、优化和扩展 AG-UI 实现。这些资源涵盖了从实际开发工作流到调试技巧的方方面面。

> [card] [使用 Cursor 开发](../tutorials/cursor/)
>
> 使用 Cursor 更快地构建 AG-UI 实现

> [card] [AG-UI 故障排查](../tutorials/debugging/)
>
> 解决使用 AG-UI 服务端和客户端时的常见问题

## 贡献 {#contributing}

想要贡献？请查看我们的[贡献指南](../development/contributing/)，了解如何帮助改进 AG-UI。

## 支持与反馈 {#support-and-feedback}

获取帮助或提供反馈的方式如下：

* 对于与 AG-UI 规范、SDK 或文档（开源）相关的缺陷报告和功能请求，请[创建 GitHub issue](https://github.com/ag-ui-protocol/ag-ui/issues)
* 有关 AG-UI 的讨论或问答，请加入 [Discord 社区](https://discord.gg/Jd3FzfdJa8)
* 如需生产架构或实现方面的帮助，请参阅[生产支持](../talk-to-us/)

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/introduction)
