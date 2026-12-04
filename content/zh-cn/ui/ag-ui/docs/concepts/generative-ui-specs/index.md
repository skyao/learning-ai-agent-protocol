---
title: "生成式 UI"
linkTitle: "生成式 UI"
weight: 140
date: 2026-12-02
description: >
  理解 AG-UI 与生成式 UI 规范之间的关系。
---

## **AG-UI 与生成式 UI 规范** {#ag-ui-and-generative-ui-specs}

最近发布的若干规范使 Agent 能够返回生成式 UI，从而提升了 Agent 与用户之间对话的能力和灵活性。

A2UI、MCP-UI 和 Open-JSON-UI 都是**生成式 UI 规范。** 生成式 UI 允许 Agent 不仅以文本，还能以动态 UI 组件来响应用户。

| **规范** | **来源 / 维护者** | **用途** |
| - | - | - |
| **A2UI** | Google | 一种声明式、对 LLM 友好的生成式 UI 规范。基于 JSONL 并支持流式传输，旨在实现平台无关的渲染。 |
| **Open-JSON-UI** | OpenAI | 对 OpenAI 内部声明式生成式 UI schema 的开放标准化。 |
| **MCP-UI** | Microsoft + Shopify | 一个完全开放、基于 iframe 的生成式 UI 标准，扩展 MCP 以支持面向用户的体验。 |

尽管名称相似，**AG-UI 并不是一种生成式 UI 规范**——它是一种**用户交互协议**，提供 Agent 与应用之间的**双向运行时连接**。

AG-UI 原生支持上述所有生成式 UI 规范，同时也允许开发者定义**他们自己的自定义生成式 UI 标准**。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/generative-ui-specs)
