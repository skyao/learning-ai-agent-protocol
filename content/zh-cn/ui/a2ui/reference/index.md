---
title: "A2UI 参考资料"
linkTitle: "参考资料"
weight: 100
date: 2026-12-01
description: >
  A2UI 官方文档、规范、仓库和发布文章
---

## 官方文档与规范

- [a2ui.org](https://a2ui.org/)：[Overview](https://a2ui.org/concepts/overview/)、[Catalogs](https://a2ui.org/concepts/catalogs/)
- 规范：[v1.0](https://a2ui.org/specification/v1.0-a2ui/)（当前）、[v0.9.1](https://a2ui.org/specification/v0.9.1-a2ui/)（已关闭）、[v0.8](https://a2ui.org/specification/v0.8-a2ui/)（旧版）
- [v1.0 Evolution Guide](https://a2ui.org/specification/v1.0-evolution-guide/)：从 0.9 升级到 1.0
- 集成指南：[MCP Apps in A2UI](https://a2ui.org/guides/mcp-apps-in-a2ui/)、[A2UI in MCP Apps](https://a2ui.org/guides/a2ui-in-mcp-apps/)
- 仓库：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)（原 [google/A2UI](https://github.com/google/A2UI)）

## 发布文章（Google Developers Blog）

- [Introducing A2UI: An open project for agent-driven interfaces](https://developers.googleblog.com/en/introducing-a2ui-an-open-project-for-agent-driven-interfaces/)（2025-12-15）
- [A2UI v0.9: The New Standard for Portable, Framework-Agnostic Generative UI](https://developers.googleblog.com/a2ui-v0-9-generative-ui/)（2026-04-17）
- [A2UI + MCP Apps: Combining the best of declarative and custom agentic UIs](https://developers.googleblog.com/en/a2ui-and-mcp-apps/)（2026-06-17）
- [A2UI 1.0: Build delightful, fast, reliable, agentic experiences](https://developers.googleblog.com/en/a2ui-10-build-delightful-fast-reliable-agentic-experiences/)（2026-11-11）

## 相关文章

- [CopilotKit: AG-UI and A2UI Explained](https://www.copilotkit.ai/blog/ag-ui-and-a2ui-explained-how-the-emerging-agentic-stack-fits-together)
- [The New Stack: Agent UI standards multiply — MCP Apps and Google's A2UI](https://thenewstack.io/agent-ui-standards-multiply-mcp-apps-and-googles-a2ui/)

## 包名速查

| 类别 | 包 |
|---|---|
| Web 渲染器 | `@a2ui/react`、`@a2ui/angular`、`@a2ui/lit`、`@a2ui/web_core`、`@a2ui/markdown-it` |
| Flutter | `a2ui_flutter`、`a2ui_core` |
| SwiftUI | `A2UISwiftUI`、`BasicCatalogSwiftUI` |
| Agent SDK | Python：`a2ui-agent-sdk`、`a2ui-core`、`a2ui-a2a`、`a2ui-adk`；TypeScript：`@a2ui/agent`；Dart：`a2ui_agent` |
| 工具 | `a2ui_cli`（代码生成与检查）；仓库内 `skills/a2ui` 提供给编码 Agent 的 skill |
