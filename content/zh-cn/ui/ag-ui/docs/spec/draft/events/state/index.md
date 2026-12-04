---
title: "状态"
linkTitle: "状态"
weight: 220
date: 2026-12-02
description: >
  共享状态与对话本身：整体替换，以补丁修正——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前尚无任何 SDK
> 实现它。当前发布版本是
> [1.0](../../../1.0/)；草案改动了什么，见[关键变更](../../changelog/)。

状态是 Agent 与应用保持同步的值——一份计划、一张表单、一份撰写中的文档。它通过[快照–增量模式](../../basic/patterns/snapshots/)传递；本页补充状态以及对话自身快照所特有的内容。

## 事件 {#events}

### `STATE_SNAPSHOT`

整体替换 Agent 状态。在增量无法表达变更时发送，或用于重新同步消费者。消费者 MUST 用 `snapshot` 替换其状态——不做合并。

### `STATE_DELTA`

用 RFC 6902 补丁修正当前状态。基线是消费者的当前状态：在一次运行的开始，是输入的 `state`；此后，则是该运行自身的快照与增量把它变成的样子。[模式](../../basic/patterns/snapshots/)关于补丁的一切——原子应用、开放操作、失败处理、重新同步——原样适用。

### `MESSAGES_SNAPSHOT`

生产者拥有的完整消息集合，按顺序排列。

它是对话范围的，而不是简单的覆盖，因为消费者可能持有生产者并不跟踪的自己的消息。协调规则：

* 快照中的消息以相同 id 替换消费者的副本——*就地*替换：消费者为它已持有的消息保留既有位置。消费者从未见过的快照消息按快照顺序追加。因此，快照的顺序只对消费者第一次遇到的消息具有权威性；它不会重排消费者已有的内容。
* 消费者持有但*不在*快照中的消息会被丢弃——生产者是在声明完整集合——**但**生产者无法知道的仅客户端材料除外：[活动](../activity/)消息，它们从不会传往生产者；以及推理消息，大多数生产者并不跟踪。
* 例外按 role 生效且会自我撤销：若快照本身携带任何活动消息，则它是在声明完整活动集合，不在其中的消费者活动消息会像其他任何东西一样被丢弃。同样的规则适用于推理消息。

由于是对话范围的，该快照不携带自己的 `subagentRunId`；它通过所包含的消息确立每条消息的归属。

## 跨运行行为 {#cross-run-behaviour}

状态在线程上跨运行持续存在，直到某个事件替换它，而下一次运行的输入会将其作为起始值带回——这一循环使双方保持一致。消息以同样方式累积；`MESSAGES_SNAPSHOT` 是生产者直接重述该累积内容的方式。

## 消息流 {#message-flow}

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

[`StateSnapshotEvent`](../../schema/#statesnapshotevent)、[`StateDeltaEvent`](../../schema/#statedeltaevent) 和 [`MessagesSnapshotEvent`](../../schema/#messagessnapshotevent) 由[模式参考](../../schema/)定义，其中 [`State`](../../schema/#state) 有意不加约束——可以是任意 JSON 值，而不只是对象——增量则为 [`JsonPatch`](../../schema/#jsonpatch)。

## 错误处理 {#error-handling}

结构上格式错误的补丁是致命的；格式良好但应用失败的补丁会伴随警告被跳过，依据[模式](../../basic/patterns/snapshots/#when-a-patch-does-not-apply)。

## 安全考虑 {#security-considerations}

状态事件是对应用状态的远程写入。应用在依据状态行动之前（渲染它、执行它、因它而授予任何权限），MUST 校验它从状态中读到的内容，正如它会校验任何其他跨越信任边界的输入一样。反过来，生产者 SHOULD NOT 把秘密放进状态：它在每一次运行时都会通过消费者往返。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/events/state)
