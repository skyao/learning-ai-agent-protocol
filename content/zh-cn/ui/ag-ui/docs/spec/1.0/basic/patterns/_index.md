---
title: "事件模式"
linkTitle: "事件模式"
weight: 80
date: 2026-12-02
description: >
  生产者把事件组合成流的方式——1.0。
---

本页定义核心协议的事件模式：生产者把事件组合成流的方式。每一种[传输](../transports/)都承载所有这些模式；传输之间的差别仅在于事件如何分帧、如何投递。

协议的方向是固定的。事件从生产者流向消费者；消费者在每次交换中只发言一次，即发送开启这次交换的[运行输入](../run-input/)。生产者 MUST NOT 要求消费者在运行中途发送任何消息——一次需要外部输入的运行会结束，答案在下次运行中到达：通过中断及其恢复条目，或者通过一个未获回答的[前端工具调用](../../events/tool-calls/#frontend-tools)，在下一次输入的消息中被回答。

## 流式传输 {#streaming}

长值一次到达一片：一个 `*_START` 开启一个条目，内容事件扩展它，一个 `*_END` 关闭它——或者分块简写把这三者压缩在一起。文本消息、工具调用和推理消息都以这种方式流式传输。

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

会演进的值——Agent 状态、活动、对话本身——以快照和增量承载：快照执行替换，增量执行修订，增量以 RFC 6902 JSON Patch 表示。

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

一次需要外部事物的运行——一个批准、一个缺失的值——以中断结果结束，而从中继续的运行在其输入中携带答案。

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

## 添加模式 {#adding-patterns}

所有协议特性都由这些模式构建。添加模式的协议修订在本页定义它。传输无需改动即可承载新模式，因为模式完全以事件和运行输入来表达。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/basic/patterns)
