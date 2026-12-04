---
title: "调试"
linkTitle: "调试"
weight: 20
date: 2026-12-02
description: >
  关于调试 Agent User Interaction Protocol（AG-UI）集成的全面指南。
---

> 关于调试 Agent User Interaction Protocol（AG-UI）集成的全面指南


调试基于 Agent 的应用可能颇具挑战，尤其是在处理像 AG-UI 这样实时、事件驱动的协议时。本指南向你介绍 AG-UI Dojo，这是一个用于学习、测试和调试 AG-UI 实现的强大工具。

## AG-UI Dojo {#the-ag-ui-dojo}

AG-UI Dojo 是将 AG-UI 带到新界面的最佳方式，也是学习协议基础能力的绝佳资源。它提供了一个结构化的环境，你可以在其中测试并验证 AG-UI 协议的每个组件。

### 什么是 Dojo？ {#what-is-the-dojo}

Dojo 由一系列“hello world”规模的演示组成，涵盖 AG-UI 提供的不同构建块。每个演示：

1. 展示某项具体 AG-UI 能力的实际运行
2. 并排呈现用户可见的交互与底层代码
3. 让你测试并验证自己的实现

### 将 Dojo 用作实现检查清单 {#using-the-dojo-as-an-implementation-checklist}

在将 AG-UI 带到新界面或平台时，你可以把 Dojo 当作一份全面的“待办清单”：

1. 逐个完成每个演示
2. 在你的环境中实现并测试每个 AG-UI 构建块
3. 当所有演示在你的实现中都能正确运行时，你就可以确信，功能完整的 copilot 和 Agent 原生应用能够建立在你新的界面上

这种有条不紊的方法可确保你覆盖了完整 AG-UI 实现所需的全部功能。

### 将 Dojo 用作学习资源 {#using-the-dojo-as-a-learning-resource}

对于刚接触 AG-UI 的开发者，Dojo 是一个交互式学习资源：

* 每一项都演示某项具体的 AG-UI 能力
* 你可以看到从用户视角来看交互是什么样子
* 底层代码同时展示，帮助你理解其工作原理
* 递增的复杂度有助于从基础到高级特性逐步建立理解

### 常见调试模式 {#common-debugging-patterns}

使用 Dojo 调试你的 AG-UI 实现时，请留意以下模式：

1. **事件顺序问题**：确认事件按正确顺序发出，并且嵌套正确（例如，`TEXT_MESSAGE_START` 在 `TEXT_MESSAGE_CONTENT` 之前）

2. **数据格式问题**：确保你的事件负载与每种事件类型预期的结构相符

3. **传输层调试**：检查你所选的传输机制（SSE、WebSocket 等）是否正确投递事件

4. **状态同步**：确认状态更新通过快照和增量被正确应用

5. **工具执行**：验证工具调用和响应是否被正确格式化与处理

## Dojo 入门 {#getting-started-with-the-dojo}

要开始使用 AG-UI Dojo：

1. 从 [github.com/ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) 克隆仓库
2. 按照 README 中的设置说明操作
3. 按顺序开始逐个完成演示
4. 使用提供的测试用例验证你的实现

Dojo 的结构化方法使其成为学习 AG-UI 以及确保你的实现满足所有要求的宝贵资源。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/tutorials/debugging)
