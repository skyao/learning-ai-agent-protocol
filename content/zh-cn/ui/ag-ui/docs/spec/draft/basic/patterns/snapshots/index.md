---
title: "快照与增量"
linkTitle: "快照与增量"
weight: 100
date: 2026-12-02
description: >
  演变中的值如何传输：整体替换、以 JSON Patch 修正——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前还没有 SDK 实现它。当前发布版是
> [1.0](../../../../1.0/)；关于草案改动了什么，参见[关键变更](../../../changelog/)。

生产者报告的内容有些不是文本流，而是会演变的值：
Agent 的状态、活动的内容、对话本身。
它们以**快照**（替换）和**增量**（修正）的形式传输。

有三个族使用该模式：
[状态](../../../events/state/)（`STATE_SNAPSHOT`、`STATE_DELTA`，以及用于对话的
`MESSAGES_SNAPSHOT`）和
[活动](../../../events/activity/)（`ACTIVITY_SNAPSHOT`、
`ACTIVITY_DELTA`）。本页说明它们共享的内容；各族页面说明
各自替换和修正什么。

## 快照 {#snapshots}

快照携带完整的值。消费者必须用快照的内容替换自己的副本——
快照不是合并——除非快照本身通过其族定义的某个字段
选择退出（[活动](../../../events/activity/)的 `replace: false` 是唯一的情况）。
在它之前的任何增量都已作废：该快照，无论被应用还是被拒绝，
都是新的基线时刻。

生产者可以在任何时候发送快照，并且应当在无法保证
消费者的基线与自己的基线一致时发送——在错误之后、
在增量无法表达的内容之后，或在继续旧线程的
运行开始时。

## 增量 {#deltas}

增量修正当前值，表示为
[RFC 6902](https://datatracker.ietf.org/doc/html/rfc6902) JSON Patch：一个按顺序原子应用的操作数组——如果任何操作失败，
文档保持原样。

* 增量针对消费者的当前值应用：最近一次快照
  经此后每个增量修正后的结果。对于状态，运行起始的值是
  输入中的 `state`，或者当输入
  [未携带任何状态](../../run-input/#state)时为空对象。
* 生产者不得为它未给消费者提供基线的值发送增量。什么算作基线
  由各族自行决定——状态从输入中就有基线，活动只有在
  其第一个快照之后才有。
* 补丁操作有意是开放对象：模式如此标记它们，而
  RFC 6902 未定义的成员是协议合法材料，
  [处理模型](../../processing/)不得剥离。

## 当补丁无法应用时 {#when-a-patch-does-not-apply}

结构有效并不意味着补丁可以应用：一个格式良好的操作可能
指向不存在的路径，而 RFC 6902 把这一点留给应用者。
一个畸形的*操作*——补丁不是数组、操作缺少必需成员或携带类型错误的成员——是
畸形的已知值，和其他畸形值一样致命。一个 `op` 命名了 RFC 6902
未定义内容的操作不是畸形，而是无法识别——它是
在此消费者发布之后新增的判别联合成员——
[处理模型](../../processing/)的列表规则适用：
该元素会从补丁中丢弃并给出警告，运行继续。一个
格式良好但无法应用的补丁又不同：

* 消费者不得保留部分应用的结果——RFC 6902 的应用
  是原子的。
* 消费者必须暴露该失败——给出一条警告，指明什么
  失败以及为什么失败，足以诊断——并且可以继续使用其先前的
  值，而不是让运行失败。
* 失败的 `test` 操作属于同一种情况：补丁无法应用，
  消费者保留其先前的值。

从那时起，消费者的值可能已经与生产者的值产生分歧。得知这一点、
或无法排除这一点的生产者，应当用快照重新同步；
消费者必须采纳下一个快照，而不管它在之前跳过了什么——
正是这一点使恢复成为可能。

## 消息流 {#message-flow}

```mermaid
sequenceDiagram
    participant Producer
    participant Consumer

    Producer->>Consumer: STATE_SNAPSHOT {"items": []}
    Producer->>Consumer: STATE_DELTA add /items/0
    Producer->>Consumer: STATE_DELTA replace /items/0/status
    Note over Consumer: 增量应用失败 → 警告，保留先前值
    Producer->>Consumer: STATE_SNAPSHOT（重新同步）
```

## 数据类型 {#data-types}

补丁的形状——[`JsonPatch`](../../../schema/#jsonpatch)、它的操作、[`JsonPointer`](../../../schema/#jsonpointer)——由
[模式参考](../../../schema/)参照 RFC 6902 定义。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/basic/patterns/snapshots)
