---
title: "事件模式"
linkTitle: "事件模式"
weight: 80
date: 2026-12-02
description: >
  生产者把事件组合成流的方式——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前还没有 SDK 实现它。当前发布版是
> [1.0](../../../1.0/)；关于草案改动了什么，参见[关键变更](../../changelog/)。

本页定义核心协议的事件模式：生产者把事件组合成流的方式。每一种
[传输](../transports/)都承载所有这些模式；
传输之间的区别仅在于事件如何分帧和投递。

协议的方向是固定的。事件从生产者流向消费者；
消费者在每次交换中只发言一次，即发送开启该次交换的
[运行输入](../run-input/)。生产者不得
要求消费者在运行中途发送任何消息——需要外部输入的运行会结束，答案在下一次运行时到达：通过中断及其
恢复条目，或者通过一个
[前端工具调用](../../events/tool-calls/#frontend-tools)留待
未答复，并在下一次输入的消息中答复。

## 流式传输 {#streaming}

长值分片到达：一个 `*_START` 开启一项，内容
事件扩展它，一个 `*_END` 关闭它——或者用分块简写把
这三者压缩起来。文本消息、工具调用和推理消息都以这种方式流式传输。

```mermaid
sequenceDiagram
    participant Producer
    participant Consumer
    Producer->>Consumer: *_START (id)
    Producer->>Consumer: 内容 (id, delta) ×N
    Producer->>Consumer: *_END (id)
```

参见[流式消息](./streaming/)。

## 快照与增量 {#snapshot-and-delta}

会演进的值——Agent 状态、活动、对话本身——以
替换整体的快照和修正的增量来承载，增量以 RFC 6902 JSON Patch 表示。

```mermaid
sequenceDiagram
    participant Producer
    participant Consumer
    Producer->>Consumer: *_SNAPSHOT（完整值）
    Producer->>Consumer: *_DELTA（一个补丁） ×N
    Producer->>Consumer: *_SNAPSHOT（重新同步）
```

参见[快照与增量](./snapshots/)。

## 中断与恢复 {#interrupt-and-resume}

需要外部某种东西——一次批准、一个缺失的值——的运行
以中断结果结束，而从中继续的运行会在其输入中携带
答案。

```mermaid
sequenceDiagram
    participant Application
    participant Agent
    Application->>Agent: RunAgentInput
    Agent->>Application: … 事件 …
    Agent->>Application: RUN_FINISHED (outcome: interrupt)
    Note over Application: 收集答案
    Application->>Agent: RunAgentInput (resume: answers)
    Agent->>Application: RUN_STARTED …
```

参见[中断与恢复](./interrupt-resume/)。

## 新增模式 {#adding-patterns}

所有协议特性都由这些模式构建。新增模式的协议修订
在本页定义它。传输无需改动即可承载新模式，因为模式完全以事件和
运行输入来表达。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/basic/patterns)
