---
title: "IBM ACP"
linkTitle: "IBM ACP"
weight: 10
date: 2026-12-04
description: >
  IBM BeeAI 的 Agent Communication Protocol，2025-08 并入 A2A
---

> 依据：LF AI & Data 博客《ACP Joins Forces with A2A》（IBM Research 的 Kate Blair 与 Google 的 Todd Segal 合写，2025-08-29 发布，2025-09-04 更新），以及 IBM Research 的项目页。

## 是什么

| 项 | 内容 |
|---|---|
| 全称 | Agent Communication Protocol |
| 发起 | IBM Research，2025-03，为自己的 BeeAI 平台设计 |
| 托管 | 发布当月，BeeAI 和 ACP 一起捐给 Linux Foundation |
| 定位 | Agent 之间的通信与协作，和 A2A 是同一个问题 |
| 形态 | REST over HTTP |
| 现状 | 2025-08 并入 A2A，停止独立开发 |

A2A 在 ACP 之后一个月发布（2025-04），两者都在 Linux Foundation 下，解决的问题高度重合。

## 并入 A2A

- ACP 团队**停止 ACP 的主动开发**，把技术和经验贡献给 A2A
- IBM 加入 A2A 的技术指导委员会（当时由 Kate Blair 代表）
- BeeAI 平台**改用 A2A**：用 `A2AServer` 适配器把 BeeAI 的 Agent 暴露成 A2A Agent，用 `A2AAgent` 调用外部的 A2A Agent
- 提供了从 ACP 迁移到 A2A 的指南（BeeAI 平台仓库中的 `acp-a2a-migration-guide`）

## 读旧资料时注意

2025 年上半年大量"MCP vs A2A vs ACP"的对比文章，里面的 ACP 指的是这个 IBM 的协议。它已经不再演进，选型时不必再考虑；现在单独说"ACP"，本站指的是编辑器和编码 Agent 之间的 Agent Client Protocol，见 [ACP 辨析](../../../overview/acp-disambiguation/)。

## 来源

- [LF AI & Data：ACP Joins Forces with A2A](https://lfaidata.foundation/?p=7689)
- [IBM Research：Agent Communication Protocol](https://research.ibm.com/projects/agent-communication-protocol)
