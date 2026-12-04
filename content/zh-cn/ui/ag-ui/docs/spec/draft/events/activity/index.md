---
title: "活动"
linkTitle: "活动"
weight: 230
date: 2026-12-02
description: >
  UI 以自己的小部件渲染的结构化进度，保留在消息序列中——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前尚无任何 SDK
> 实现它。当前发布版本是
> [1.0](../../../1.0/)；草案改动了什么，见[关键变更](../../changelog/)。

活动是非对话内容的结构化进度——一次正在运行的搜索、一份逐步填写的清单、一个由 UI 以自己小部件渲染的步骤。它以消息的形式物化，从而保持其在序列中的位置，但其内容是对象，而不是文本。

## 事件 {#events}

活动绑定[快照–增量模式](../../basic/patterns/snapshots/)，作用域为每条活动消息，通过 `messageId` 匹配。

### `ACTIVITY_SNAPSHOT`

创建或替换一条活动消息。

```json
{
  "type": "ACTIVITY_SNAPSHOT",
  "messageId": "act-1",
  "activityType": "web_search",
  "content": { "query": "…", "found": 3 }
}
```

* `activityType` 是开放字符串：其集合由生产者定义，而非协议。消费者 MUST 容忍它不认识的类型。
* 对消费者尚未见过的 `messageId` 的快照会创建该活动消息，其序列位置在到达点处。
* 对已有活动的快照会替换其内容和 `activityType`。`replace` 是 OPTIONAL 的；缺失表示替换，且该含义是规范性的。显式的 `replace: false` 要求消费者保持现有消息原样——内容*和* `activityType`；快照自身的值只在其创建该消息时适用。这不是合并。
* 替换替换的是*内容*，而不是迄今累积的元数据——元数据继续按[元数据规则](../../basic/metadata/)合并。归属是例外：替换性快照会重新创建该活动，因此消息的 `subagentRunId` 变为快照自己的，包括变为缺失。
* 对已有活动的 `replace: false` 快照不会重新确立所有权：已确立的所有者继续有效，而快照自身的归属 MUST 与之一致。生产者的义务与[子代理规则](../subagents/)加在流式续传上的义务相同；消费者的义务则有意更弱——已确立的所有者继续有效，消费者不必拒绝不一致，而流式续传的不匹配必须被拒绝。

### `ACTIVITY_DELTA`

用针对某条活动消息内容的 RFC 6902 补丁修正它。增量的 `activityType` 替换消息的类型——增量 MAY 为其修正的活动重新指定类型，而不打算这样做的增量 MUST 重复当前类型，因为该字段是必需的。

* 生产者 MUST NOT 为它未以快照创建的活动消息发送增量——快照是[模式](../../basic/patterns/snapshots/)所要求的基线。
* 指名不存在消息的增量，或指名非活动消息的增量，会被跳过；消费者 SHOULD 呈现警告，并且 MUST NOT 使运行失败。
* 补丁结果 MUST 仍是对象：按模式 `content` 就是对象，生产者 MUST NOT 发送一个其应用会使其变成其他东西的补丁——比如根替换。消费者不必检测该违规。
* 补丁失败处理属于[模式](../../basic/patterns/snapshots/#when-a-patch-does-not-apply)的范畴，通过同一 `messageId` 的新快照重新同步。

## 对话中的活动消息 {#activity-messages-in-the-conversation}

活动消息以固定 role `activity` 出现在历史中。它是供消费者渲染的材料，而不是 Agent 从中恢复的对话：消费者 MUST 在其发送于[运行输入](../../basic/run-input/)的 `messages` 中剥离活动消息。活动消息如何在 `MESSAGES_SNAPSHOT` 中存续，在该[事件](../state/#messages_snapshot)处规定。

## 消息流 {#message-flow}

```mermaid
sequenceDiagram
    participant Agent
    participant UI

    Agent->>UI: ACTIVITY_SNAPSHOT (act-1, "web_search", {query, found: 0})
    Note over UI: 搜索组件出现
    Agent->>UI: ACTIVITY_DELTA (act-1, replace /found → 3)
    Agent->>UI: ACTIVITY_DELTA (act-1, add /results/0 …)
    Note over UI: 组件在原位更新
```

## 数据类型 {#data-types}

[`ActivitySnapshotEvent`](../../schema/#activitysnapshotevent)、[`ActivityDeltaEvent`](../../schema/#activitydeltaevent) 和 [`ActivityMessage`](../../schema/#activitymessage) 由[模式参考](../../schema/)定义。[`ActivityMessage`](../../schema/#activitymessage) 独立存在而非组合基础消息，因为其内容是对象而不是字符串。

## 错误处理 {#error-handling}

格式错误的活动事件作为格式错误的已知值是致命的。两种被容忍的失败——针对缺失或非活动消息的增量，以及格式良好但无法应用的补丁——如上所述警告并跳过；二者都可能使生产者与消费者对该活动产生分歧，由生产者的下一次快照修复。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/events/activity)
