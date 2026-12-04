---
title: "活动"
linkTitle: "活动"
weight: 230
date: 2026-12-02
description: >
  由 UI 渲染为自身部件的结构化进度，保留在消息序列中——1.0。
---

活动是并非对话内容的结构化进度——正在进行的搜索、逐步填充的清单、由 UI 渲染为自身部件的某个步骤。它以消息的形式实体化，从而在序列中保留自己的位置，但其内容是对象，而不是文本。

## 事件 {#events}

活动绑定[快照–增量模式](../../basic/patterns/snapshots/)，以每条活动消息为范围，并通过 `messageId` 匹配。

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
* 对于消费者尚未见过的 `messageId`，快照会创建活动消息，其序列位置在到达时点。
* 对于已存在的活动，快照会替换其内容和 `activityType`。`replace` 是 OPTIONAL 的；缺失意味着执行替换，且该含义是规范性的。显式的 `replace: false` 要求消费者保持现有消息原样——内容和 `activityType` 都是；快照自身的值仅在其创建消息时适用。这不是合并。
* 替换替换的是*内容*，而不是迄今累积的元数据——元数据仍按[元数据规则](../../basic/metadata/)继续合并。归属是例外：替换性快照会重新铸造该活动，因此消息的 `subagentRunId` 变为快照自身的值，包括变为缺失。
* 对于已存在的活动，`replace: false` 的快照不会重新铸造所有权：已确立的所有者保持不变，而快照自身的归属 MUST 与其一致。生产者的义务与[子代理规则](../subagents/)对流派生续接所施加的义务相同；消费者的义务则有意更弱——已确立的所有者保持不变，消费者不必拒绝这种不一致，而流式续接的不匹配则必须被拒绝。

### `ACTIVITY_DELTA`

以针对某条活动消息内容的 RFC 6902 补丁修订该内容。增量的 `activityType` 会替换消息的 `activityType`——增量 MAY 改变它所修订活动的类型，而不打算这样做的增量 MUST 重复当前类型，因为该字段是必需的。

* 生产者 MUST NOT 为一条它未通过快照创建的活动消息发送增量——快照是[模式](../../basic/patterns/snapshots/)所要求的基线。
* 命名了不存在的消息、或命名了非活动消息的增量会被跳过；消费者 SHOULD 呈现警告，并且 MUST NOT 使运行失败。
* 打补丁后的结果 MUST 仍是对象：按模式，`content` 就是对象，生产者 MUST NOT 发送其应用结果会使其变成其他东西的补丁——比如根替换。不要求消费者检测这种违规。
* 补丁失败处理属于[模式](../../basic/patterns/snapshots/#when-a-patch-does-not-apply)的范畴，并通过同一 `messageId` 的新快照重新同步。

## 对话中的活动消息 {#activity-messages-in-the-conversation}

活动消息以固定 role `activity` 出现在历史中。它是供消费者渲染的材料，而不是 Agent 从中恢复的对话：消费者 MUST 在[运行输入](../../basic/run-input/)中发送的 `messages` 里剥离活动消息。活动消息如何挺过 `MESSAGES_SNAPSHOT`，在该[事件](../state/#messages_snapshot)的说明中规定。

## 消息流程 {#message-flow}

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

[`ActivitySnapshotEvent`](../../schema/#activitysnapshotevent)、[`ActivityDeltaEvent`](../../schema/#activitydeltaevent) 和 [`ActivityMessage`](../../schema/#activitymessage) 由[模式参考](../../schema/)定义。[`ActivityMessage`](../../schema/#activitymessage) 独立存在，而不是组合基础消息，因为它的内容是对象而不是字符串。

## 错误处理 {#error-handling}

格式错误的活动事件作为格式错误的已知值是致命的。两种被容忍的失败——针对缺失消息或非活动消息的增量，以及格式良好但无法应用的补丁——会告警并跳过，如上所述；两者都会让生产者与消费者可能对该活动产生分歧，而生产者下一次的快照会修复这一点。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/events/activity)
