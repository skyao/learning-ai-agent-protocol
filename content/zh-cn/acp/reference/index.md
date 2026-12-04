---
title: "ACP 参考资料"
linkTitle: "参考资料"
weight: 100
date: 2026-12-04
description: >
  Agent Client Protocol 官方文档、规范、博客和仓库
---

## 官方文档

- [agentclientprotocol.com](https://agentclientprotocol.com/)，文档索引：[llms.txt](https://agentclientprotocol.com/llms.txt)
- 入门：[Introduction](https://agentclientprotocol.com/get-started/introduction)、[Architecture](https://agentclientprotocol.com/get-started/architecture)、[ACP and related protocols](https://agentclientprotocol.com/get-started/related-protocols)
- 列表：[Agents](https://agentclientprotocol.com/get-started/agents)、[Clients](https://agentclientprotocol.com/get-started/clients)、[Registry](https://agentclientprotocol.com/get-started/registry)
- 动态：[Updates](https://agentclientprotocol.com/updates)

## 规范（v1）

- [Overview](https://agentclientprotocol.com/protocol/v1/overview)
- [Initialization](https://agentclientprotocol.com/protocol/v1/initialization)、[Authentication](https://agentclientprotocol.com/protocol/v1/authentication)
- [Session Setup](https://agentclientprotocol.com/protocol/v1/session-setup)、[Session Modes](https://agentclientprotocol.com/protocol/v1/session-modes)
- [Prompt Turn](https://agentclientprotocol.com/protocol/v1/prompt-turn)、[Content](https://agentclientprotocol.com/protocol/v1/content)
- [Tool Calls](https://agentclientprotocol.com/protocol/v1/tool-calls)、[File System](https://agentclientprotocol.com/protocol/v1/file-system)、[Terminals](https://agentclientprotocol.com/protocol/v1/terminals)
- [Agent Plan](https://agentclientprotocol.com/protocol/v1/agent-plan)、[Slash Commands](https://agentclientprotocol.com/protocol/v1/slash-commands)、[Extensibility](https://agentclientprotocol.com/protocol/v1/extensibility)、[Transports](https://agentclientprotocol.com/protocol/v1/transports)
- [v2 迁移说明](https://agentclientprotocol.com/protocol/v2/migration)

## 规范（v2，Preview）

- [v2 Overview](https://agentclientprotocol.com/protocol/v2/overview)、[Migrating from v1](https://agentclientprotocol.com/protocol/v2/migration)、[Prompt Lifecycle](https://agentclientprotocol.com/protocol/v2/prompt-lifecycle)
- 公告：[ACP v2 is available in Draft](https://agentclientprotocol.com/announcements/acp-v2-draft)（2026-07-20）、[ACP v2 is available in Preview](https://agentclientprotocol.com/announcements/acp-v2-preview)（2026-11-20）
- 源文件：仓库 `docs/protocol/v2/`，Schema 在 `schema/v2/`

## SDK 与测试

- [rust-sdk](https://github.com/agentclientprotocol/rust-sdk)、[typescript-sdk](https://github.com/agentclientprotocol/typescript-sdk)、[python-sdk](https://github.com/agentclientprotocol/python-sdk)、[kotlin-sdk](https://github.com/agentclientprotocol/kotlin-sdk)、[java-sdk](https://github.com/agentclientprotocol/java-sdk)
- [acp-tck](https://github.com/agentclientprotocol/acp-tck)：Agent 兼容性测试套件（实验性）
- [MAINTAINERS.md](https://github.com/agentclientprotocol/agent-client-protocol/blob/main/MAINTAINERS.md)、[GOVERNANCE.md](https://github.com/agentclientprotocol/agent-client-protocol/blob/main/GOVERNANCE.md)

## Zed 博客

- [Bring Your Own Agent to Zed — Featuring Gemini CLI](https://zed.dev/blog/bring-your-own-agent-to-zed)（2025-08-27，发布 ACP）
- [Claude Code: Now in Beta in Zed](https://zed.dev/blog/claude-code-via-acp)（2025-09-03）
- [How the Community is Driving ACP Forward](https://zed.dev/blog/acp-progress-report)（2025-10-02）
- [The ACP Registry is Live](https://zed.dev/blog/acp-registry)（2026-01-28）

## 仓库

- [agentclientprotocol/claude-agent-acp](https://github.com/agentclientprotocol/claude-agent-acp)（原 [zed-industries/claude-code-acp](https://github.com/zed-industries/claude-code-acp)）
- [agentclientprotocol/codex-acp](https://github.com/agentclientprotocol/codex-acp)

## 其他

- [The Register: Google and Zed team up on ACP](https://www.theregister.com/2025/08/28/google_zed_acp/)
- [Tessl: Zed debuts Agent Client Protocol](https://tessl.io/blog/zed-debuts-agent-client-protocol-to-connect-ai-coding-agents-to-any-editor/)
