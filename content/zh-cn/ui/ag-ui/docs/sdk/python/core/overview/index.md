---
title: "概述"
linkTitle: "概述"
weight: 10
date: 2026-12-02
description: >
  Agent 用户交互协议 SDK 的核心概念。
---

> Agent 用户交互协议 SDK 的核心概念

```bash
pip install ag-ui-protocol
```

## ag\_ui.core

Agent 用户交互协议 SDK 采用基于流的、以事件驱动的架构，并配有强类型的数据结构。这个包提供了连接 Agent 系统所需的基础。

```python
from ag_ui.core import ...
```

## 类型 {#types}

表示系统构建块的核心数据结构：

* [RunAgentInput](../types/#runagentinput) - 运行 Agent 的输入参数
* [Message](../types/#message-types) - 用户与助手的通信以及工具使用
* [Context](../types/#context) - 提供给 Agent 的上下文信息
* [Tool](../types/#tool) - 定义 Agent 可以调用的函数
* [State](../types/#state) - Agent 状态管理

> [card] [类型参考](../types/)
>
> ag\_ui.core 包中所有类型的完整文档

## 事件 {#events}

驱动 Agent 与前端之间通信的事件：

* [生命周期事件](../events/#lifecycle-events) - 运行与步骤跟踪
* [文本消息事件](../events/#text-message-events) - 助手消息流式传输
* [工具调用事件](../events/#tool-call-events) - 函数调用生命周期
* [状态管理事件](../events/#state-management-events) - Agent 状态更新
* [特殊事件](../events/#special-events) - 原始事件与自定义事件

> [card] [事件参考](../events/)
>
> ag\_ui.core 包中所有事件的完整文档

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/python/core/overview)
