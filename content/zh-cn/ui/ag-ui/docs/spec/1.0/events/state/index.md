---
title: "状态"
linkTitle: "状态"
weight: 220
date: 2026-12-02
description: >
  共享状态与对话本身：整体替换，以补丁修订——1.0。
---

状态是 Agent 与应用保持同步的值——一个计划、一张表单、一份正在构建的文档。它通过[快照–增量模式](../../basic/patterns/snapshots/)传输；本页补充状态特有的内容，以及对话自身快照的内容。

## 事件 {#events}

### `STATE_SNAPSHOT`

整体替换 Agent 状态。在增量无法表达变更，或需要重新同步消费者时发送。消费者 MUST 用 `snapshot` 替换其状态——不进行合并。

### `STATE_DELTA`

以 RFC 6902 补丁修订当前状态。基线是消费者的当前状态：在一次运行开始时，是输入中的 `state`；此后，则是该运行自身的快照和增量所形成的结果。[模式](../../basic/patterns/snapshots/)关于补丁的一切规定——原子应用、开放操作、失败处理、重新同步——原样适用。

### `MESSAGES_SNAPSHOT`

生产者拥有的完整消息集合，按顺序排列。

它是对话范围的，而不是简单的覆盖，因为消费者可能持有生产者不跟踪的、属于自己的消息。协调方式如下：

* 快照中的一条消息会替换消费者具有相同 id 的副本——*就地*替换：对于已经持有的消息，消费者保留其现有位置。消费者从未见过的快照消息会按快照顺序追加。因此，快照的顺序只对消费者首次遇到的消息具有权威性；它不会重排消费者已经拥有的内容。
* 消费者持有但*不在*快照中的消息会被丢弃——生产者正在声明完整集合——但生产者无法知道的客户端专属材料**除外**：[活动](../activity/)消息，它们从不传给生产者；以及推理消息，大多数生产者不跟踪它们。
* 这一例外是按 role 的，且会自我撤销：一个自身携带任何活动消息的快照，即是在声明完整的活动集合，消费者不在其中的活动消息会像其他内容一样被丢弃。同样的规则适用于推理消息。

由于是对话范围的，该快照自身不携带 `subagentRunId`；它通过其所包含的消息确立每条消息的所有权。

## 跨运行行为 {#cross-run-behaviour}

在线程上，状态会跨运行持续存在，直到某个事件替换它，而下一次运行的输入会把它作为起始值带回——这个循环让双方保持一致。消息以同样的方式累积；`MESSAGES_SNAPSHOT` 是生产者直接重述该累积结果的方式。

## 消息流程 {#message-flow}

```mermaid
sequenceDiagram
    participant Agent
    participant Application

    Agent->>Application: STATE_SNAPSHOT {"draft": {"sections": []}}
    Agent->>Application: STATE_DELTA (add /draft/sections/0)
    Agent->>Application: STATE_DELTA (replace /draft/sections/0/status)
    Agent->>Application: RUN_FINISHED
    Application->>Agent: 下一次 RunAgentInput（state：当前值）
```

## 数据类型 {#data-types}

[`StateSnapshotEvent`](../../schema/#statesnapshotevent)、[`StateDeltaEvent`](../../schema/#statedeltaevent) 和 [`MessagesSnapshotEvent`](../../schema/#messagessnapshotevent) 由[模式参考](../../schema/)定义，其中 [`State`](../../schema/#state) 被有意设为不受约束——可以是任何 JSON 值，而不仅是对象——增量则定义为 [`JsonPatch`](../../schema/#jsonpatch)。

## 错误处理 {#error-handling}

结构上格式错误的补丁是致命的；格式良好但应用失败的补丁会被告警并跳过，依据[模式](../../basic/patterns/snapshots/#when-a-patch-does-not-apply)。

## 安全考量 {#security-considerations}

状态事件是对应用状态的远程写入。应用 MUST 在依据状态中的内容行动之前验证它读到的内容——渲染它、执行它、因它而授予任何权限——与验证任何其他跨越信任边界的输入完全一样。反过来，生产者 SHOULD NOT 在状态中放入机密：它在每次运行时都会经由消费者往返。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/events/state)
