---
title: "快照与增量"
linkTitle: "快照与增量"
weight: 100
date: 2026-12-02
description: >
  演进中的值如何传输：整体替换，通过 JSON Patch 修订——1.0。
---

生产者报告的内容有些并不是文本流，而是一个会演进的值：Agent 的状态、一个活动的内容、对话本身。它们以**快照**和**增量**传输：前者执行替换，后者执行修订。

有三个族使用该模式：[状态](../../../events/state/)（`STATE_SNAPSHOT`、`STATE_DELTA`，以及用于对话的 `MESSAGES_SNAPSHOT`）和[活动](../../../events/activity/)（`ACTIVITY_SNAPSHOT`、`ACTIVITY_DELTA`）。本页陈述它们共同的部分；各族页面陈述各自替换和修订什么。

## 快照 {#snapshots}

快照携带整个值。消费者 MUST 用自己的副本替换为快照的内容——快照不是合并——除非快照本身通过其所属族定义的字段选择退出（[活动](../../../events/activity/)的 `replace: false` 是唯一一例）。此前所有增量都已作废：快照无论被应用还是被拒绝，都是新的基准时刻。

生产者 MAY 在任何时候发送快照，并 SHOULD 在无法保证消费者的基准与其自身一致时发送——在错误之后、在增量无法表达的内容之后，或在继续一个旧线程的运行开始时。

## 增量 {#deltas}

增量修订当前值，表示为 [RFC 6902](https://datatracker.ietf.org/doc/html/rfc6902) JSON Patch：一组按顺序、原子地应用的操作——只要有任一操作失败，文档就保持原样。

* 增量针对消费者的当前值应用：即最近一次快照经此后每个增量修订后的结果。对于状态，运行开始时的值是输入的 `state`，或者当输入[未携带](../../run-input/#state)时为空对象。
* 生产者 MUST NOT 为它未曾给过消费者基准的值发送增量。什么算作基准是各族自己的事务——状态从输入中获得基准，活动则只有在其第一个快照之后才有。
* 补丁操作刻意是开放对象：模式如此标记它们，RFC 6902 未定义的成员是协议合法材料，[处理模型](../../processing/) MUST NOT 将其剥离。

## 当补丁无法应用时 {#when-a-patch-does-not-apply}

结构有效并不意味着补丁可应用：一个格式良好的操作可能指向不存在的路径，RFC 6902 把这一点留给应用者处理。格式错误的*操作*——补丁不是数组、操作缺少必需成员或携带了类型错误的成员——是格式错误的已知值，与任何其他此类情况一样是致命的。一个其 `op` 命名了 RFC 6902 未定义内容的操作不是格式错误，而是无法识别——这是在本消费者发布之后新增的可辨识联合成员——[处理模型](../../processing/)的列表规则适用于它：该元素从补丁中丢弃并给出警告，运行继续存活。格式良好但无法应用的补丁又是另一种情况：

* 消费者 MUST NOT 保留部分应用的结果——RFC 6902 的应用是原子的。
* 消费者 MUST 暴露该失败——给出一个警告，指明什么失败了以及为什么，足以诊断——并且 MAY 保留先前的值继续，而不是让运行失败。
* 失败的 `test` 操作属于同一情形：补丁无法应用，消费者保留其先前的值。

从那一刻起，消费者的值可能已与生产者的值分叉。得知这一点或无法排除这一点的生产者 SHOULD 用快照重新同步；消费者 MUST 采纳下一个快照，无论此前跳过了什么——正是这一点使恢复成为可能。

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

补丁的形态——[`JsonPatch`](../../../schema/#jsonpatch)、它的操作、[`JsonPointer`](../../../schema/#jsonpointer)——由[模式参考](../../../schema/)通过引用 RFC 6902 定义。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/basic/patterns/snapshots)
