---
title: "AG-UI 采用情况：谁原生支持，证据是什么"
linkTitle: "采用情况"
weight: 15
date: 2026-12-02
description: >
  逐项核实的 AG-UI 支持清单（Agent 框架、云平台、商业产品），按证据强度分级，附原文引用和局限
---

> 核实时间：2026-12-02。每一项都尽量找**厂商自己的**文档或博客；只在 AG-UI 项目或第三方页面里出现的，单独标注。引用为原文摘录。

## 结论先行

- **主流 Agent 框架基本都已支持**：Microsoft、Google、AWS、Oracle、LangChain、CrewAI、LlamaIndex、Pydantic、Agno、AG2、Mastra 都有自己的文档或博客说明可以通过 AG-UI 对接前端
- **云平台开始把 AG-UI 当作托管协议**：Amazon Bedrock AgentCore Runtime（2026-03）、阿里云 AgentCore、腾讯云 CloudBase 都直接提供 AG-UI 端点
- **协议本身已稳定**：AG-UI 1.0 是冻结的、由 JSON Schema 定义的规范，双向向后兼容；Microsoft 还贡献了官方 .NET SDK
- **短板**：OpenAI、Anthropic 自家的 Agent SDK 没有官方集成（只有社区或合作示例）；很多框架的适配包由 AG-UI / CopilotKit 维护，而不是框架厂商自己维护

## 证据分级

| 级别 | 含义 |
|---|---|
| **A** | 厂商自己的产品或包内置 AG-UI，并在厂商自己的文档或博客中说明 |
| **B** | 厂商文档或博客说明支持，但适配包放在 AG-UI 仓库、由 AG-UI / CopilotKit 社区维护 |
| **C** | 只在 AG-UI 项目列表或第三方页面出现，厂商侧没有找到确认 |

## Agent 框架

| 框架 | 厂商 | 级别 | 接入方式 | 证据（原文） |
|---|---|---|---|---|
| Microsoft Agent Framework | Microsoft | A | Python `agent-framework-ag-ui`（`add_agent_framework_fastapi_endpoint`）；.NET `Microsoft.Agents.AI.Hosting.AGUI.AspNetCore`（`MapAGUIServer`） | [Microsoft Learn](https://learn.microsoft.com/en-us/agent-framework/integrations/by-component/ui/ag-ui/)："The Agent Framework AG-UI integration provides seamless connectivity between your agents and web clients." |
| AG-UI .NET SDK | Microsoft | A | NuGet `AGUI.Server`、`AGUI.Client`、`AGUI.Abstractions`、`AGUI.Formatting`、`AGUI.Protobuf` | [.NET Blog，2026-09-25](https://devblogs.microsoft.com/dotnet/ag-ui-dotnet-sdk/)："we've contributed a .NET SDK for AG-UI in collaboration with CopilotKit" |
| Pydantic AI | Pydantic | A | `pydantic-ai-slim[ag-ui]`，`AGUIAdapter` | [Pydantic 文档](https://pydantic.dev/docs/ai/integrations/ui/ag-ui)："The Pydantic AI AG-UI integration supports all features of the spec" |
| Agno | Agno | A | `agno[os,agui]`，`from agno.os.interfaces.agui import AGUI`，`POST /agui` | [Agno 文档](https://docs.agno.com/agent-os/interfaces/ag-ui/introduction)："Expose Agno agents via the AG-UI protocol" |
| LlamaIndex | LlamaIndex | A | `llama-index-protocols-ag-ui`，`get_ag_ui_workflow_router` | [LlamaIndex 博客，2025-06-18](https://www.llamaindex.ai/blog/announcing-easy-agentic-frontends-with-ag-ui-and-copilotkit)："launching the official LlamaIndex integration to AG-UI" |
| AG2 | AG2 | A¹ | `ag2[ag-ui]`，`autogen.ag_ui.AGUIStream` | [AG2 文档](https://docs.ag2.ai/latest/docs/user-guide/ag-ui/) |
| AgentScope（Java） | AgentScope 开源项目 | A | Maven `io.agentscope:agentscope-extensions-agui`、`agentscope-agui-spring-boot-starter` | [AgentScope Java 文档](https://java.agentscope.io/v2/en/integration/protocol/agui.html)："converts AgentScope v2 AgentEvent streams into AG-UI Protocol events" |
| Google ADK | Google | B | `ag_ui_adk`（`ADKAgent`、`add_adk_fastapi_endpoint`），位于 AG-UI 仓库 | [Google Developers Blog，2025-09-26](https://developers.googleblog.com/en/delight-users-by-combining-adk-agents-with-fancy-frontends-using-ag-ui/)："the Agent Development Kit (ADK) now works with AG-UI" |
| AWS Strands Agents | AWS | B¹ | Python `ag-ui-strands`（`StrandsAgent`）；TS `@ag-ui/aws-strands` | [Strands 文档](https://strandsagents.com/docs/community/integrations/ag-ui/)（位于其 community integrations 栏目）；AWS AgentCore 文档的 AG-UI 教程使用 `ag-ui-strands` |
| Oracle Open Agent Spec | Oracle | B | `ag_ui_agentspec`（`add_agentspec_fastapi_endpoint`），源码在 AG-UI 仓库 | [Agent Spec 文档](https://oracle.github.io/agent-spec/26.1.0/howtoguides/howto_ag_ui.html)："Agent Spec x AG-UI integration, you can take a portable Agent Spec configuration" |
| LangGraph / Deep Agents | LangChain | B | TS `@ag-ui/langgraph`；Python `ag-ui-langgraph`（CopilotKit 维护） | [LangChain 文档](https://docs.langchain.com/oss/python/deepagents/ag-ui)："Expose deep agents over the Agent User Interaction Protocol (AG-UI)" |
| CrewAI | CrewAI | B | `ag-ui-crewai`，`add_crewai_flow_fastapi_endpoint` | [CrewAI 文档](https://docs.crewai.com/en/guides/frontend/overview)："The `ag-ui-crewai` package exposes any Crew or Flow as an AG-UI endpoint." |
| Mastra | Mastra | B | `@ag-ui/mastra` | [Mastra 文档](https://mastra.ai/integrations/agentic-ui/copilotkit.md)："CopilotKit talks to Mastra through the AG-UI protocol." |
| Claude Managed Agents | Anthropic | B² | AG-UI 仓库 `integrations/claude-managed-agents`；Anthropic 的 [claude-quickstarts](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/copilot-kit-ag-ui) 仓库有示例 | [CopilotKit 博客，2026-08-12](https://www.copilotkit.ai/blog/claude-managed-agents-agui-compatible)："Anthropic just shipped a full AG-UI integration for Claude Managed Agents" |

¹ 厂商页面本次直接抓取失败（连接被关闭），内容来自搜索结果摘要，引用时建议再打开确认。
² 说"Anthropic 发布"的是 CopilotKit；Anthropic 侧只找到 GitHub 上的示例仓库，没有找到 anthropic.com / platform.claude.com 的说明页面。

## 云平台与商业产品

| 产品 | 公司 | 级别 | 支持内容 | 证据（原文） |
|---|---|---|---|---|
| Amazon Bedrock AgentCore Runtime | AWS | A | 托管运行 AG-UI 服务端，SSE 和 WebSocket，负责鉴权、会话隔离和扩缩容；CLI `agentcore add runtime --protocol AGUI` | [AWS What's New，2026-03-13](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-bedrock-agentcore-runtime-ag-ui-protocol)："Amazon Bedrock AgentCore Runtime now supports the Agent-User Interaction (AG-UI) protocol"；[开发者指南](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-agui.html) |
| 阿里云 AgentCore（托管 Harness） | 阿里云 | A | `POST {agent_endpoint}/ag-ui/agent`（SSE）、`/ag-ui/agent/stop`；另有重连（Attach）和停止接口作为扩展 | [阿里云文档（中文）](https://help.aliyun.com/zh/agentcore/ag-ui-protocol-reference)、[英文版，更新于 2026-10-12](https://www.alibabacloud.com/help/en/agentcore/ag-ui-protocol-reference)："AG-UI always returns SSE and does not provide a stream:false switch." |
| 腾讯云 CloudBase | 腾讯云 | A | Agent 对外即 AG-UI；`@cloudbase/agent-server` 部署，`@cloudbase/agent-react-core` 前端 | [CloudBase 文档](https://docs.cloudbase.net/en/ai/agent-development/protocol)："CloudBase Agents are fully compatible with the AG-UI Protocol"（注意：用 `cloudbase-agent` 模板创建的 Agent 走 ACP） |
| TanStack AI harness | TanStack | A | `POST run` / `GET run` 是标准 AG-UI；会话流里的 AG-UI 事件包在自己的 `harness.*` 帧中 | [TanStack 文档](https://tanstack.com/ai/latest/docs/harness/protocol)："POST run and GET run: standard AG-UI for useChat." |
| Umbraco AI（Agent Runtime） | Umbraco | A | `POST .../agents/{agentIdOrAlias}/stream-agui`，SSE | [Umbraco 文档](https://docs.umbraco.com/ai-in-umbraco/17.latest/add-ons/agent/api/stream-agui)："Runs an agent and streams events using the AG-UI protocol over Server-Sent Events" |

## 只在 AG-UI 项目或社区出现（C 级）

| 名称 | 现状 |
|---|---|
| Claude Agent SDK | AG-UI 仓库 `integrations/claude-agent-sdk`，社区维护；Anthropic 侧未见说明 |
| OpenAI Agents SDK | AG-UI 文档列入"Agent Frameworks"，仓库有 `integrations/openai-agents`；但有的 README 版本标注为 In Progress；OpenAI 侧未见说明 |
| Google Antigravity | AG-UI README 列为 "Built in"，但没有找到 Google 自己的 AG-UI 页面 |
| Cloudflare Agents | AG-UI 仓库有社区集成；不同页面的状态不一致（有的写 Open to Contributions）；Cloudflare 侧未见说明 |
| Spring AI | 社区 Java SDK 和 `integrations/community/spring-ai`；Spring AI 仓库里有用户询问是否支持的讨论，没有官方支持 |
| IBM watsonx Orchestrate | AG-UI 仓库有 `integrations/watsonx`，PyPI 有第三方 `ag-ui-watsonx`；IBM 文档中外部 Agent 只列出 A2A 等协议 |
| Langroid、Omnara、Genkit（Go） | AG-UI 社区集成 |
| Flowise、Langflow | AG-UI 文档标注 coming soon，对应 issue #367、#366 |

## 查过但没有找到 AG-UI 支持的

Microsoft Copilot Studio 和 Azure AI Foundry（只找到 A2A 相关资料）、Dify、Salesforce、ServiceNow、Kore.ai、Vercel、华为、百度、字节跳动。"没找到"不等于"不支持"，只表示本次检索范围内没有官方证据。

## 协议本身的成熟度

| 事实 | 来源 |
|---|---|
| 1.0 是稳定、冻结、由 JSON Schema 定义的规范，双向向后兼容（0.x Agent 能配 1.0 客户端，反之亦然） | [AG-UI README](https://github.com/ag-ui-protocol/ag-ui) |
| 一方 SDK：TypeScript、Python、.NET（.NET 由 Microsoft 贡献）；社区 SDK：Kotlin、Go、Java、Dart、Rust、Ruby、C++、Swift | AG-UI README、[.NET Blog](https://devblogs.microsoft.com/dotnet/ag-ui-dotnet-sdk/) |
| GitHub 约 2.24 万 star、2.1k fork（2026-12） | AG-UI README |
| A2UI 规范把 AG-UI 列为 Agent ↔ 用户交互的标准传输绑定；AG-UI 也支持 MCP Apps | 见 [生成式 UI](../generative-ui/) |
| MIT 许可，由 CopilotKit 发起，"developed in the open with the community" | AG-UI README |

## 用于说服时的建议说法

可以说的：

1. **它是"Agent ↔ 用户"这一层事实上的开放标准**：MCP 管工具、A2A 管 Agent 之间，AG-UI 管 Agent 和前端；三大云里 AWS 托管了它，阿里云、腾讯云直接把它作为 Agent 对外协议
2. **主流框架都能直接产出 AG-UI**：Microsoft、Google、AWS、Oracle、LangChain、CrewAI、LlamaIndex、Pydantic 等都有官方文档。以后接入这些框架做的 Agent，网关基本只需要做归一化
3. **规范已冻结、有多语言 SDK**，不是一个还在大改的草案
4. **即使 Agent 不支持，北向用它也划算**：网关做适配器的成本只在南向，前端和所有 Agent 的交互体验只需要做一次

应该主动承认的（提前讲出来更有说服力）：

1. **治理**：AG-UI 由 CopilotKit 发起和主导，很多框架的适配包也由它维护，而不是由框架厂商维护（上表 B 级）。本次没有查到它被中立基金会托管的信息
2. **OpenAI、Anthropic 自家的 Agent SDK 没有官方集成**
3. **协议有空白**：没有标准的能力发现机制，也没有"读取历史"的请求，这些要网关补（见 [实践：网关配置](../practice/gateway-config/)）
4. **生态里的版本差异**：例如 `ag-ui-langgraph` 默认仍发旧式中断事件，需要显式打开标准 outcome

## 来源汇总

厂商来源：[Microsoft Learn](https://learn.microsoft.com/en-us/agent-framework/integrations/by-component/ui/ag-ui/)、[.NET Blog](https://devblogs.microsoft.com/dotnet/ag-ui-dotnet-sdk/)、[Google Developers Blog](https://developers.googleblog.com/en/delight-users-by-combining-adk-agents-with-fancy-frontends-using-ag-ui/)、[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-bedrock-agentcore-runtime-ag-ui-protocol)、[AWS AgentCore 开发者指南](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-agui.html)、[AWS ML Blog](https://aws.amazon.com/blogs/machine-learning/build-generative-ui-for-ai-agents-on-amazon-bedrock-agentcore-with-the-ag-ui-protocol/)、[Strands](https://strandsagents.com/docs/community/integrations/ag-ui/)、[Oracle Agent Spec](https://oracle.github.io/agent-spec/26.1.0/howtoguides/howto_ag_ui.html)、[Oracle 博客](https://blogs.oracle.com/ai-and-datascience/announcing-ag-ui-integration-for-agent-spec)、[LangChain](https://docs.langchain.com/oss/python/deepagents/ag-ui)、[CrewAI](https://docs.crewai.com/en/guides/frontend/overview)、[LlamaIndex](https://www.llamaindex.ai/blog/announcing-easy-agentic-frontends-with-ag-ui-and-copilotkit)、[Pydantic AI](https://pydantic.dev/docs/ai/integrations/ui/ag-ui)、[Agno](https://docs.agno.com/agent-os/interfaces/ag-ui/introduction)、[AG2](https://docs.ag2.ai/latest/docs/user-guide/ag-ui/)、[Mastra](https://mastra.ai/integrations/agentic-ui/copilotkit.md)、[AgentScope Java](https://java.agentscope.io/v2/en/integration/protocol/agui.html)、[阿里云 AgentCore](https://help.aliyun.com/zh/agentcore/ag-ui-protocol-reference)、[腾讯云 CloudBase](https://docs.cloudbase.net/en/ai/agent-development/protocol)、[TanStack AI](https://tanstack.com/ai/latest/docs/harness/protocol)、[Umbraco](https://docs.umbraco.com/ai-in-umbraco/17.latest/add-ons/agent/api/stream-agui)、[IBM watsonx Orchestrate 外部 Agent](https://developer.watson-orchestrate.ibm.com/agents/connect_agent)

AG-UI 项目与第三方：[AG-UI README](https://github.com/ag-ui-protocol/ag-ui)、[AG-UI Integrations](https://docs.ag-ui.com/integrations)、[CopilotKit：Claude Managed Agents](https://www.copilotkit.ai/blog/claude-managed-agents-agui-compatible)、[ag_ui_adk（PyPI）](https://pypi.org/project/ag-ui-adk/)、[ag-ui-watsonx（PyPI）](https://pypi.org/project/ag-ui-watsonx/)、[Spring AI 讨论 #5761](https://github.com/spring-projects/spring-ai/discussions/5761)
