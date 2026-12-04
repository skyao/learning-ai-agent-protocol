---
title: "子代理"
linkTitle: "子代理"
weight: 240
date: 2026-12-02
description: >
  归属、所有权、嵌套、并行执行、状态与终止——1.0。
---

一个 Agent 可以把一次运行的一部分委派给另一个 Agent。被委派者产生的一切都在同一条流中传输，因此消费者需要知道哪些工作属于谁，而无需重放运行。

## 归属 {#attribution}

`subagentRunId` 标识子代理的一次调用。子代理产生的事件携带它；父 Agent 产生的事件不携带。`subagentRunId` 缺失意味着父 Agent，并且 MUST NOT 拼写为 `null`。

一个 id 标识的是一次*调用*，而不是一个 Agent。生产者 MUST NOT 在一次运行内把同一个 `subagentRunId` 复用于第二次调用，即使是同一个子代理——第二次调用会获得自己的 id。当一个被挂起的调用被继续时，id MAY 在后续运行中重新出现。

哪些事件可以携带归属是一个结构性问题，由[模式](../../schema/#attributable)回答。把独立事件——`STEP_*`、`CUSTOM`、`RAW`、状态事件——上的标记读作来源信息：它记录的是谁产生了该事件，而不是生产者拥有该事件所触及内容的私有副本。

## 生命周期 {#lifecycle}

`SUBAGENT_STARTED` 宣告一次调用，`SUBAGENT_FINISHED` 关闭它，`SUBAGENT_ERROR` 报告它失败了。三者都携带它们所涉及的 `subagentRunId`，生产者 MUST NOT 省略它。

* 宣告一次调用的生产者 MUST 在任何归属于它的事件之前完成宣告。
* 生产者 MUST NOT 宣告一次 id 已经处于活动状态的调用。
* 生产者 MUST NOT 复用在本次运行中已经结束的调用的 id。
* 生产者宣告的每一次调用 MUST 在运行结束前由 `SUBAGENT_FINISHED` 或 `SUBAGENT_ERROR` 关闭。

生产者 MAY 在不宣告任何内容的情况下为事件附加归属。这样的流告诉消费者哪些工作属于一起，但不告诉一次调用何时开始或结束，消费者 MUST 接受它：`subagentRunId` 本身就有意义，而要求生命周期事件会使分组无法用于那些无法报告它的生产者。能够报告生命周期的生产者 SHOULD 报告，因为这样消费者就能把一次调用展示为正在运行，而不是从恰好到达的事件中推断。

`SUBAGENT_ERROR` 结束的是调用，而不是运行。父 Agent MAY 处理失败的子代理并继续；这就是它不是 `RUN_ERROR` 的原因。

子代理的模型调用属于该运行：没有子代理事件携带 token 用量，运行的终止事件[报告](../lifecycle/#token-usage)整个运行的用量，包括子代理。

`SUBAGENT_FINISHED` 报告该段为何结束。outcome 缺失意味着成功。挂起 outcome 意味着该调用已暂停，等待外部输入——对本条流而言是终止，但对调用而言不是，后续运行 MAY 以相同 id 继续它。生产者 MUST NOT 发送模式未描述的 outcome 值，并且 MUST NOT 把中断 id 附加到成功 outcome 上。

## 所有权 {#ownership}

归属不是建议性的。一旦某个实体在某个所有者之下被开启，继续它的每个事件 MUST 就该所有者保持一致。

* `TEXT_MESSAGE_CONTENT` 或 `TEXT_MESSAGE_END` MUST NOT 携带与开启该消息的 `TEXT_MESSAGE_START` 不一致的 `subagentRunId`。它 MAY 省略该标记：未加标记的续接会继续开启者所拥有的内容，只给开启者加标记的生产者仍然符合规范。
* 同样的规则适用于推理消息、相对于其 `TOOL_CALL_START` 的工具调用，以及相对于开启它们的快照的活动消息。
* `STEP_FINISHED` MUST 携带与其所关闭的 `STEP_STARTED` 相同的归属。步骤是按所有者的：父 Agent 和子代理 MAY 各自同时打开一个同名步骤，并各自关闭自己的那一个。

消费者 MUST 拒绝标记与其开启者不一致的续接。接受它会把一个生产者的内容追加到另一个生产者的消息中，而任何消费者事后都无法检测到这一点。不携带标记的续接不是不一致，MUST 被接受。

工具调用继承持有它的消息的归属。生产者 MUST NOT 把一次工具调用归属给一个所有者，而承载它的消息却归属于另一个所有者。

## 嵌套与并行 {#nesting-and-parallelism}

子代理 MAY 自己再进行委派。`SUBAGENT_STARTED` 上的 `parentSubagentRunId` 命名催生本次调用的那次调用；缺失意味着它由父 Agent 直接催生。生产者 MUST NOT 命名一次尚未在本次运行中宣告的父调用。

各次调用 MAY 并行运行，它们的事件 MAY 任意交错。每次调用的实体分别跟踪，因此两个子代理 MAY 同时流式传输消息。消费者 MUST NOT 假定一次调用的事件是连续的，也 MUST NOT 因为一次调用结束就关闭另一次调用的实体。

## 状态 {#state}

状态是运行范围的。子代理发送的 `STATE_SNAPSHOT` 或 `STATE_DELTA` 会更新运行的状态，与父 Agent 发送的完全一样，消费者 MUST 以这种方式应用它。

状态事件上的 `subagentRunId` 是来源信息：它记录是哪个调用产生了该更新。MUST NOT 将其读作子代理拥有自己的私有状态，消费者 MUST NOT 因为更新由子代理发送就把它扣留于运行的状态之外。本协议中没有按子代理区分的状态。

## 终止 {#termination}

一次调用仍处于活动状态时，运行 MUST NOT 结束。生产者在还有调用打开的情况下走到工作末尾，就是一个缺陷：要么该调用已结束但未被报告，要么它没有结束、运行也尚未结束。

`RUN_ERROR` 结束一切。当运行出错时，消费者 MUST 把每一个打开的调用视为已放弃，并且 MUST NOT 期望收到其中任何一个的关闭事件。

当一次运行以中断 outcome 结束时，它所携带的中断 MAY 带有归属。标记了 `subagentRunId` 的中断是在该调用内部引发的；未加标记的中断属于父 Agent。因后代发生中断而被挂起的调用不拥有自己的中断，因此挂起 outcome MAY 完全不携带中断 id。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/events/subagents)
