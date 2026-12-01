---
title: "A2UI 版本演进"
linkTitle: "版本演进"
weight: 70
date: 2026-12-01
description: >
  A2UI 从 v0.8 到 v1.0 的变化
---

> 资料来源：Google Developers Blog 的三篇发布文章、[v0.9.1 Specification](https://a2ui.org/specification/v0.9.1-a2ui/)、[v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)，2026-12 查阅。
>
> 完整的升级差异见官方的 v0.9 → v1.0 Evolution Guide，本页尚未逐条对照。

## 时间线

```mermaid
timeline
    2025-12-15 : v0.8 公开发布 : 渲染器 Lit / Angular / Flutter
    2026-04-17 : v0.9 : Standard 目录改名 Basic : React 渲染器 : Agent SDK（Python）
    v0.9.1 : 取代 v0.9 : Gemini 与 Compose 渲染器当前支持的版本
    2026-11-11 : v1.0 稳定版 : 双向函数调用 : 无障碍 : 扩展元数据 : SwiftUI 渲染器
```

## v0.8 → v0.9

v0.9.1 规范自己的总结：v0.8 针对支持**结构化输出**的 LLM 优化，v0.9 则设计成可以**直接嵌入模型提示词**，schema 更丰富、更模块化。

v0.9 的主要变化：

- 可选组件集从 "Standard" 改名为 "Basic"，强调前端不必实现新组件
- 引入共享的 `web-core` 库；官方 React 渲染器上线
- A2UI Agent SDK（`pip install a2ui-agent-sdk`），带缓存层、版本协商、动态目录、能增量解析 LLM 输出的流式处理
- 客户端定义的函数（如校验）、客户端到服务端的数据同步（协同编辑）、更好的错误处理
- 传输简化：可以跑在 MCP、WebSocket、REST、AG-UI、A2A 上

## v0.9.1 → v1.0

| 项 | v0.9.1 | v1.0 |
|---|---|---|
| 信封命名 | `server_to_client` / `client_to_server` | `agent_to_renderer` / `renderer_to_agent` |
| Agent 端消息 | 4 种 | 6 种，新增 `callRendererFunction`、`agentFunctionResponse` |
| 函数 | 只在渲染器上运行 | 双向调用；新增 `allowedCallers`、`validationResult` 返回类型 |
| `createSurface.catalogId` | 必填 | 可选 |
| `createSurface` 内容 | 不能带组件和数据 | 可以一次带上 `components` 和 `dataModel` |
| `createSurface.theme` | 可选 | **移除**，带 theme 视为无效消息 |
| `updateDataModel.value` | 可选，省略即删除 | 必填，`null` 表示删除 |
| 绑定写法 | `{"path": ...}`、`{"call": ..., "args": ...}` | `{"@path": ...}`、`{"@call": ...}` |
| 组件协议字段 | `accessibility`、`checks` | `@accessibility`、`@checks`、`@metadata`、`@catalogId` |
| 校验规则 | `checks: [{call, args, message}]` | `@checks: [{condition, message}]` |
| `action` | `name`、`context` | 新增 `userMessage` |
| 混用目录 | 不支持 | 组件级 `@catalogId` |
| 标识符 | 较宽松 | 严格遵循 UAX #31，`@` 命名空间保留 |
| `surfaceId` 唯一性 | 会话内唯一 | 渲染器生命周期内全局唯一 |

v1.0 博客称其为"第一个稳定版本"，新增双向函数调用、无障碍支持和用于附加元数据的扩展，但没有给出明确的兼容或弃用政策。
