---
title: "AG-UI 参考资料"
linkTitle: "参考资料"
weight: 100
date: 2026-12-04
description: >
  AG-UI 官方文档、规范、仓库和相关文章
---

## 官方

- [AG-UI 文档](https://docs.ag-ui.com/)，文档索引：[llms.txt](https://docs.ag-ui.com/llms.txt)
- 中文翻译：[AG-UI 官方文档全文翻译](../docs/)
- 概念：[Architecture](https://docs.ag-ui.com/concepts/architecture)、[Events](https://docs.ag-ui.com/concepts/events)、[Messages](https://docs.ag-ui.com/concepts/messages)、[State](https://docs.ag-ui.com/concepts/state)、[Tools](https://docs.ag-ui.com/concepts/tools)、[Interrupts](https://docs.ag-ui.com/concepts/interrupts)、[Subagents](https://docs.ag-ui.com/concepts/subagents)、[Serialization](https://docs.ag-ui.com/concepts/serialization)、[Generative UI Specs](https://docs.ag-ui.com/concepts/generative-ui-specs)
- 规范：[Spec draft（1.1 草案）](https://docs.ag-ui.com/spec/draft)，JSON Schema 为结构的权威定义
- SDK 类型：[JS Core Types](https://docs.ag-ui.com/sdk/js/core/types)
- 仓库：[ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)
- 规范源文件：仓库 [`spec/`](https://github.com/ag-ui-protocol/ag-ui/tree/main/spec)，含 `1.0/schema.json`、`draft/schema.json`、一致性测试的 `fixtures/` 和测试套件，以及 `RECONCILIATION.md`（TypeScript、Python、.NET 各 SDK 与 Schema 在字段必填与否上的对照，自动生成）
  - Schema 的原则是"**对象精确、接收方宽容**"：每个对象都是封闭的（`unevaluatedProperties: false`），多一个字段就校验失败；跨版本兼容交给接收方，SDK 遇到不认识的字段时剥掉并警告，而不是拒绝整个流。所以用现成的校验器校验线上流量只能做同版本的一致性检查，要用不旧于生产方的 Schema 版本
  - 每个定义都有锚点，可以单独引用，如 `https://ag-ui.com/spec/1.0/schema.json#RunAgentInput`
- 弃用清单：[DEPRECATIONS.md](https://github.com/ag-ui-protocol/ag-ui/blob/main/DEPRECATIONS.md)，0.x 兼容层及其到期时间（2027-09-17）
- 在线演示：[AG-UI Dojo](https://dojo.ag-ui.com/)

## 平台与框架

- [Amazon Bedrock AgentCore Runtime 支持 AG-UI](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-bedrock-agentcore-runtime-ag-ui-protocol)（2026-03）
- [AWS: Build generative UI for AI agents on AgentCore with AG-UI](https://aws.amazon.com/blogs/machine-learning/build-generative-ui-for-ai-agents-on-amazon-bedrock-agentcore-with-the-ag-ui-protocol/)
- [Microsoft: Building interactive agent UIs with AG-UI and Microsoft Agent Framework](https://techcommunity.microsoft.com/blog/AzureDevCommunityBlog/building-interactive-agent-uis-with-ag-ui-and-microsoft-agent-framework/4488249)

## 文章

- [CopilotKit: The State of Agentic UI — AG-UI, MCP-UI, A2UI](https://copilotkit.ai/blog/the-state-of-agentic-ui-comparing-ag-ui-mcp-ui-and-a2ui-protocols)
- [CopilotKit: AG-UI and A2UI Explained](https://www.copilotkit.ai/blog/ag-ui-and-a2ui-explained-how-the-emerging-agentic-stack-fits-together)
- [CopilotKit: The Developer's Guide to Generative UI in 2026](https://www.copilotkit.ai/blog/the-developer-s-guide-to-generative-ui-in-2026)
- [Thoughtworks Technology Radar: AG-UI Protocol](https://www.thoughtworks.com/en-ca/radar/platforms/ag-ui-protocol)
- [The 16 events you need to master to build AG-UI apps](https://hackernoon.com/the-16-events-you-need-to-master-to-build-ag-ui-apps)：早期版本，事件数量已过时，仅作对照
