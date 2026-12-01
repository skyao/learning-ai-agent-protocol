---
title: "MCP Apps"
linkTitle: "MCP Apps"
weight: 30
date: 2026-12-01
description: >
  MCP Apps：MCP 的第一个官方扩展，让 MCP Server 提供在宿主沙箱 iframe 中运行的交互式界面
---

## 一句话

MCP Apps 让 MCP Server 除了返回文本和结构化数据，还能提供一个**交互式界面**：工具通过元数据指向一个 `ui://` 资源（一段 HTML），宿主把它放进**沙箱 iframe** 里渲染，界面与宿主之间用 **MCP JSON-RPC over postMessage** 通信。

## 在 UI 协议中的位置

| | AG-UI | A2UI | MCP Apps |
|---|---|---|---|
| 层次 | 运行时事件管道 | 声明式 UI 描述 | 完整的 Web 应用 |
| UI 由谁实现 | — | 宿主的原生组件 | MCP Server 提供的 HTML/JS |
| 隔离方式 | — | 只能用目录中的组件 | 沙箱 iframe + CSP |
| 自由度 | — | 中 | 高 |

三者可以组合使用，见 [A2UI 传输与集成](../a2ui/transport/) 和 [AG-UI 与生成式 UI](../ag-ui/generative-ui/)。

## 基本信息

| 项 | 内容 |
|---|---|
| 规范 | SEP-1865，Extensions Track |
| 扩展 ID | `io.modelcontextprotocol/ui` |
| 状态 | Stable（2026-01-26），MCP 的第一个官方扩展 |
| 历程 | 2025-11-21 提出；2026-01-26 稳定 |
| 来源 | 在 MCP-UI 和 OpenAI Apps SDK 的基础上，由 MCP-UI 作者、Anthropic、OpenAI 共同设计 |
| 内容类型 | 目前只有 HTML：`text/html;profile=mcp-app` |
| 宿主支持 | Claude（Web、桌面）、ChatGPT、VS Code（GitHub Copilot）、Microsoft 365 Copilot、Goose、Postman、MCPJam 等 |
| 仓库 | [modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps)（规范 + SDK），Apache 2.0 |
| 文档 | [MCP Apps 文档](https://modelcontextprotocol.io/docs/extensions/apps)、[SDK 文档](https://apps.extensions.modelcontextprotocol.io/) |

## 阅读顺序

1. [介绍](introduction/)：为什么需要，MCP-UI 与 OpenAI Apps SDK 的渊源，设计决策
2. [资源与工具](resources-and-tools/)：`ui://` 资源、CSP 与权限、工具关联、可见性、能力协商
3. [通信](communication/)：握手、宿主上下文、全部消息、显示模式、主题、生命周期
4. [安全](security/)：威胁模型与四层防护
5. [开发](development/)：SDK、示例、宿主支持
6. [参考资料](reference/)
