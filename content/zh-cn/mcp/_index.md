---
title: "MCP (Model Context Protocol)"
linkTitle: "MCP"
weight: 10
menu:
  main:
    weight: 10
    pre: <i class='fas fa-paper-plane'></i>
date: 2026-12-04
cascade:
- type: "docs"
description: >
  MCP（Model Context Protocol）：让 AI 应用以统一方式连接外部工具、数据和提示词的开放协议
---

> 本章依据 MCP 规范 `2026-07-28` 版（仓库 [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) 中的 `docs/specification/2026-07-28/` 和 `schema/2026-07-28/schema.ts`，2026-12-04 的 main 分支），以及仓库里的扩展文档、注册表文档、社区治理文档和官方博客。旧版（`2025-11-25` 及以前）的写法只在[版本与治理](versions/)里对照说明。

## 一句话

MCP 让 AI 应用（Claude、ChatGPT、IDE、编码 Agent）用**同一套协议**接入外部系统：系统方写一个 **MCP Server**，暴露**工具**（让模型调用的函数）、**资源**（给模型看的数据）和**提示词**（给用户选的模板）；任何支持 MCP 的应用都能直接用它。

## 在协议栈中的位置

| 交互对象 | 协议 |
|---|---|
| **Agent ↔ 工具与数据** | **MCP** |
| Agent ↔ Agent | A2A |
| Agent ↔ 用户（应用前端） | AG-UI，以及 MCP 的扩展 MCP Apps |
| 人 ↔ 人 ↔ Agent（IM 会话） | Matrix |

MCP 的对面是"能力"：工具、数据、模板，由调用方（宿主和模型）决定怎么用。A2A 的对面是另一个有自主性的 Agent，调用方只交代目标。两者的区别见[介绍](introduction/#和其他协议的关系)。

## 基本信息

| 项 | 内容 |
|---|---|
| 起源 | Anthropic，2024-11-25 发布，首个规范版本 `2024-11-05` |
| 治理 | 2025-12-09 捐给 Linux Foundation 下新成立的 Agentic AI Foundation（AAIF），是其创始项目；技术决策仍由维护者团队负责，见[版本与治理](versions/) |
| 当前版本 | `2026-07-28`（2026-07-28 发布）。规范版本号就是发布日期 |
| 权威定义 | TypeScript 写的 `schema.ts`；JSON Schema 由它自动生成 |
| 消息格式 | JSON-RPC 2.0 |
| 传输 | stdio（本地子进程）、Streamable HTTP（远程）；旧的 HTTP+SSE 已废弃 |
| 这一版最大的变化 | **无状态**：去掉 `initialize` 握手和会话，每个请求自带协议版本和客户端能力 |
| 官方 SDK | Tier 1：TypeScript、Python、C#、Go、Rust、Ruby；Tier 2：Java；Tier 3：Swift、PHP、Kotlin |
| 许可 | 规范和代码 Apache 2.0；文档 CC BY 4.0 |
| 文档 | [modelcontextprotocol.io](https://modelcontextprotocol.io/specification/2026-07-28) |

## 阅读顺序

1. [介绍](introduction/)：MCP 解决什么问题，Host / Client / Server 三个角色，设计原则，和函数调用、A2A、AG-UI 的关系
2. [基础协议](architecture/)：无状态、每个请求的 `_meta`、能力协商、消息类型、`resultType`、错误码
3. [传输](transports/)：stdio 和 Streamable HTTP，HTTP 头、取消、和旧版本的互通
4. [消息模式](patterns/)：请求响应、进度、取消、多轮往返请求（MRTR）、订阅
5. [Server 功能](server-features/)：工具、资源、提示词，以及补全、分页、缓存
6. [Client 功能](client-features/)：Elicitation（向用户追问），以及已废弃的 Roots、Sampling、Logging
7. [授权与安全](authorization/)：基于 OAuth 2.1 的授权流程，常见攻击和防护
8. [扩展](extensions/)：扩展机制和生命周期；MCP Apps、Tasks、Skills、Events、认证扩展
9. [注册表](registry/)：官方 MCP Registry，`server.json`，命名空间验证
10. [版本与治理](versions/)：版本历史、`2026-07-28` 的破坏性变更、旧版握手、废弃策略、维护者结构、SDK
11. [参考资料](reference/)
