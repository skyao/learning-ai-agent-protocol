---
title: "A2UI 版本演进"
linkTitle: "版本演进"
weight: 70
date: 2026-12-04
description: >
  A2UI 从 v0.8 到 v1.0 的变化
---

> 资料来源：Google Developers Blog 的三篇发布文章、[v0.9.1 Specification](https://a2ui.org/specification/v0.9.1-a2ui/)、[v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)，2026-12-04 用 [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) 仓库的规范源文件（2026-12-04 的 main 分支）核对。
>
> v0.9.1 → v1.0 的差异已和仓库 `specification/v1_0/docs/evolution_guide.md` 逐条核对。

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
| `createSurface.theme` | 可选 | **移除**（目录里的 `theme` 和 `primaryColor` 也一起去掉，把布局和品牌分开）；带 theme 的消息严格校验会失败，宽松的渲染器直接丢掉 |
| `updateDataModel.value` | 可选，省略即删除 | 必填，`null` 表示删除 |
| 绑定写法 | `{"path": ...}`、`{"call": ..., "args": ...}` | `{"@path": ...}`、`{"@call": ...}` |
| 组件协议字段 | `accessibility`、`checks` | `@accessibility`、`@checks`、`@metadata`、`@catalogId` |
| 校验规则 | `checks: [{call, args, message}]` | `@checks: [{condition, message}]` |
| `action` | `name`、`context` | 新增 `userMessage` |
| 混用目录 | 不支持 | 组件级 `@catalogId` |
| 标识符 | 较宽松 | 严格遵循 UAX #31，`@` 命名空间保留 |
| `surfaceId` 唯一性 | 未明确 | 明确规定在一个渲染器会话内全局唯一，未删除就重复创建是错误 |
| 无障碍 | `label`、`description` | 新增 WAI-ARIA 的 `live`（`off` / `polite` / `assertive`）和 `hidden` |
| 组合约束 | 无 | 目录可以给组件定义 `allowedParents`、`allowedChildren`，以 `Surface` 为根类型 |
| 目录版本 | 跟协议版本走 | 从 `v1` 起**目录独立编号**，目录自己声明面向哪个协议版本 |

### 迁移时的一个坑

官方迁移指南特别警告：**不要把 v0.9 的 `"path":` 全局替换成 `"@path":`**。只有数据绑定和函数调用的位置加前缀，这些地方不加：

- `ChildList` 模板对象：`{"componentId": "itemTemplate", "path": "/items"}`
- `updateDataModel` 消息本身的 `path` 参数
- 作为普通数据的 `"call"`，比如基础目录 `Icon` 名字枚举里的 `call`
- `FunctionCall.catalogId`、`createSurface.catalogId`、各种 `metadata`

在会被当作动态值求值的对象里，真想要一个以 `@` 开头的字面键时，要写两个 `@` 转义：`"@@type"` 表示字面的 `"@type"`。

v1.0 博客称其为"第一个稳定版本"，新增双向函数调用、无障碍支持和用于附加元数据的扩展，但没有给出明确的兼容或弃用政策。
