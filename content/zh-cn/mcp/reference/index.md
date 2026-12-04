---
title: "MCP 参考资料"
linkTitle: "参考资料"
weight: 100
date: 2026-12-04
description: >
  MCP 的规范、Schema、扩展、注册表、SDK、工具和一手发布
---

## 规范与源码

| 资料 | 说明 |
|---|---|
| [规范 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) | 当前版本正文 |
| [Key Changes（2026-07-28）](https://modelcontextprotocol.io/specification/2026-07-28/changelog) | 相对 `2025-11-25` 的变更 |
| [Deprecated Features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) | 废弃功能登记表 |
| [规范 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25) | 上一版，有 `initialize` 握手的最后一版 |
| [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) | 规范仓库：`docs/specification/`、`schema/`、`seps/`、`blog/` |
| [schema.ts（2026-07-28）](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/schema/2026-07-28/schema.ts) | 权威定义，`schema.json` 由它生成 |
| [SEP 列表](https://modelcontextprotocol.io/seps) | 规范修改提案 |

本章依据规范仓库 2026-12-04 的 main 分支。

## 本章引用较多的规范页面

| 页面 | 本站对应 |
|---|---|
| Architecture、Base Protocol Overview | [基础协议](../architecture/) |
| Versioning and Compatibility、Discovery | [基础协议](../architecture/#版本协商)、[传输](../transports/#和旧版本互通) |
| Transports：stdio、Streamable HTTP | [传输](../transports/) |
| Message Patterns：MRTR、Subscriptions、Progress、Cancellation | [消息模式](../patterns/) |
| Server：Tools、Resources、Prompts；Utilities：Caching、Completion、Pagination | [Server 功能](../server-features/) |
| Client：Elicitation、Roots、Sampling；Logging | [Client 功能](../client-features/) |
| Authorization、Security Best Practices | [授权与安全](../authorization/) |

## 扩展

| 资料 | 说明 |
|---|---|
| [Extensions Overview](https://modelcontextprotocol.io/extensions/overview) | 扩展机制、生命周期、官方扩展列表 |
| [Extension Support Matrix](https://modelcontextprotocol.io/extensions/client-matrix) | 各 Client 支持哪些扩展 |
| [ext-apps](https://github.com/modelcontextprotocol/ext-apps) | MCP Apps |
| [ext-tasks](https://github.com/modelcontextprotocol/ext-tasks) | Tasks |
| [ext-skills](https://github.com/modelcontextprotocol/ext-skills) | Skills over MCP |
| [ext-events](https://github.com/modelcontextprotocol/ext-events) | Events |
| [ext-auth](https://github.com/modelcontextprotocol/ext-auth) | OAuth Client Credentials、Enterprise-Managed Authorization |

## 注册表

| 资料 | 说明 |
|---|---|
| [MCP Registry 文档](https://modelcontextprotocol.io/registry/about) | 注册表是什么、怎么发布 |
| [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io) | 注册表 API |
| [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry) | 代码、`server.json` Schema、OpenAPI 规范 |

## SDK 与工具

| 资料 | 说明 |
|---|---|
| [SDK 列表](https://modelcontextprotocol.io/docs/sdk) | 官方 SDK 和分级 |
| [typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)、[python-sdk](https://github.com/modelcontextprotocol/python-sdk)、[csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk)、[go-sdk](https://github.com/modelcontextprotocol/go-sdk)、[rust-sdk](https://github.com/modelcontextprotocol/rust-sdk)、[ruby-sdk](https://github.com/modelcontextprotocol/ruby-sdk) | Tier 1 |
| [java-sdk](https://github.com/modelcontextprotocol/java-sdk) | Tier 2 |
| [swift-sdk](https://github.com/modelcontextprotocol/swift-sdk)、[php-sdk](https://github.com/modelcontextprotocol/php-sdk)、[kotlin-sdk](https://github.com/modelcontextprotocol/kotlin-sdk) | Tier 3 |
| [inspector](https://github.com/modelcontextprotocol/inspector) | MCP Inspector，调试 Server |
| [servers](https://github.com/modelcontextprotocol/servers) | 官方参考 Server |

## 社区与治理

| 资料 | 说明 |
|---|---|
| [Governance](https://modelcontextprotocol.io/community/governance) | 维护者结构和决策流程 |
| [MAINTAINERS.md](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/MAINTAINERS.md) | 现任维护者 |
| [Feature Lifecycle](https://modelcontextprotocol.io/community/feature-lifecycle) | 废弃策略 |
| [Release Cycle](https://modelcontextprotocol.io/community/release-cycle) | 发布周期 |
| [SDK Tiers](https://modelcontextprotocol.io/community/sdk-tiers) | SDK 分级标准 |
| [Roadmap](https://modelcontextprotocol.io/development/roadmap) | 路线图 |

## 一手发布

- [Anthropic：Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)（2024-11-25）
- [MCP 博客：Building to Last: A New Governance Model for MCP](https://blog.modelcontextprotocol.io/posts/2025-07-31-governance-for-mcp/)（2025-07-31）
- [MCP 博客：Introducing the MCP Registry](https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/)（2025-09-08）
- [MCP 博客：MCP joins the Agentic AI Foundation](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)（2025-12-09）
- [MCP 博客：MCP Apps - Bringing UI Capabilities To MCP Clients](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)（2026-01-26）
- [MCP 博客：The 2026-07-28 Specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/)（2026-07-28）
- [MCP 博客：The New MCP Roadmap](https://blog.modelcontextprotocol.io/posts/mcp-roadmap/)（2026-08-22）

博客文章的源文件在规范仓库的 `blog/content/posts/` 下；上面的博客链接按 Hugo 的路由规则推出，本站没有逐一打开核实。

## 本站相关

- [协议逐个介绍：MCP](../../overview/protocols/#mcp)
- [治理归属](../../overview/governance/)
- [MCP Apps](../../ui/mcp-apps/)
- [A2A](../../a2a/)
- [Agent Skills](../../skills/)
