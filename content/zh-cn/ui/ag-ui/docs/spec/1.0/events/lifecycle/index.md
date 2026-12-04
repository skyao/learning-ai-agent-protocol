---
title: "运行与步骤"
linkTitle: "运行与步骤"
weight: 180
date: 2026-12-02
description: >
  一次运行何时开始与结束、其间可能发生什么，以及步骤如何标记它的各个阶段——1.0。
---

消费者发送一个 [`RunAgentInput`](../../basic/run-input/)；生产者以携带一次或多次运行的事件流作答——所请求的那次运行，前面可能还有重放的历史。本页说明一次运行何时开始与结束，以及这些边界意味着什么；运行*内部*的排序规则属于[事件模式](../../basic/patterns/)。

## 运行 {#the-run}

流 MUST 以 `RUN_STARTED` 或 `RUN_ERROR` 开始。生产者 MUST NOT 先发出任何其他事件，消费者 MUST 把以任何其他事件开头的流视为协议违规。之所以允许 `RUN_ERROR` 首先出现，是因为运行可能在开始之前就失败——一个无法到达 Agent 的传输有失败要报告，却没有可供报告该失败的运行。

```mermaid
stateDiagram-v2
    [*] --> Active: RUN_STARTED
    [*] --> Failed: RUN_ERROR
    Active --> Closed: RUN_FINISHED
    Active --> Failed: RUN_ERROR
    Closed --> Active: RUN_STARTED（一次新的运行）
    Closed --> Failed: RUN_ERROR（延迟失败）
    Failed --> Active: RUN_STARTED（一次新的运行）
```

### `RUN_STARTED`

打开运行。它携带运行的标识符；生产者自己的 `protocolVersion` 声明，依据[版本管理规则](../../basic/versioning/#version-negotiation)；并且 MAY 回显该运行启动时所用的输入，这样没有发出该请求的消费者仍能看到 Agent 被要求了什么。`parentRunId` 指明催生本次运行的那次运行，适用于一个 Agent 把另一个 Agent 作为独立运行调用、而不是作为一次运行中的[子代理](../subagents/)调用的情况。

### `RUN_FINISHED`

关闭一次没有失败的运行，并报告它如何结束：

* 它的 `outcome` 区分已完成的运行、因等待外部输入而中断的运行，以及在完成前被停止的运行；outcome 缺失意味着成功。中断 outcome 及其后续内容在[中断与恢复](../../basic/patterns/interrupt-resume/)中规定；取消 outcome 在[下文](#cancelled-runs)规定。outcome 报告的是生产者对运行为何结束所知道的情况：一次因[前端工具调用](../tool-calls/#frontend-tools)而停止的运行是一次已完成的运行，其成功 outcome MAY 在 `pendingToolCallIds` 中指明它未予应答的调用，因为应用在此类调用之后是否继续该线程是应用的决定，而不是生产者的。
* 生产者 MUST NOT 发送模式未描述的 outcome 值。
* `result` 是 OPTIONAL 的，携带运行的返回值（如果有）。
* `usage` 是 OPTIONAL 的，报告 token 用量，每个提供商和模型一个条目，依据[下文的核算方式](#token-usage)。只需要总量的消费者会在各条目间求和。

消费者无法识别的 outcome 与其他任何无法识别的材料一样，会按同样的条件被剥离。剥离一个可选字段会使其缺失，而 outcome 缺失意味着成功——因此，消费者不必区分一次已完成的运行和一次因该消费者发布之后才命名的原因而结束的运行。

> [!NOTE]
>
> 这限定了 outcome 集合能有用增长的范围。在后续版本中添加的终止状态会以一次成功运行的形式到达较旧的消费者，因此一个需要较旧消费者*注意到*新结束方式的版本，不能只通过 `outcome` 来表达——它需要一个那些消费者已视为有意义的载体。这也是下文的取消 outcome 在 1.0 中就被命名、而不是留待以后的原因：如果之后才添加，一次被取消的运行会以已完成运行的形式到达每一个 1.0 消费者。

### 被取消的运行 {#cancelled-runs}

一次运行可以在完成前被有意停止——由它为之运行的人、由应用自己的代码、由生产者强制执行的某个限制。它没有失败，也不是在等待任何东西，但它同样没有完成，而无法把它与已完成运行区分开的消费者会把部分工作呈现为全部。取消 outcome 命名了这种结束。

* 生产者在完成前停止一次运行，且原因不是失败时，MUST 以携带取消 outcome 的 `RUN_FINISHED` 关闭它。它 MUST NOT 把被停止的运行报告为成功——既不能使用成功 outcome，也不能通过省略 outcome 的方式。
* 对已关闭运行成立的一切在这里同样成立。生产者 MUST 在取消该运行的 `RUN_FINISHED` 之前，关闭该运行所开启的一切——消息、工具调用、步骤、子代理——与在成功运行的 `RUN_FINISHED` 之前完全一样。关闭一次工具调用确立的是其参数文本已完整，而不是其有效，因此一次在参数中途被截断的调用会像任何其他调用一样关闭，如何处理无法解析的参数是应用的决定，依据[工具调用规则](../tool-calls/#tool_call_end)。生产者若无法按序关闭——停止操作拆毁了它下面的流——则改为报告 `RUN_ERROR`：那次运行没有干净地结束，而 `RUN_ERROR` 正是为没有干净结束的运行准备的事件。
* 被取消的运行没有返回值：`result` SHOULD 缺失。`usage` MAY 报告停止前已累积的 token。
* 被取消的运行不等待任何东西。它的 outcome 不携带中断，该线程上的下一次运行是普通的新运行，而不是恢复。
* 消费者 MUST NOT 把被取消的运行呈现为已成功，也 MUST NOT 把它呈现为已失败——用户要求的停止不是要展示给他们的错误。该运行在停止前交付的一切仍然视为已交付，与 `RUN_ERROR` 之后一样。除此之外如何呈现这次停止，是消费者自己的事。

取消是生产者对它所运行的一次运行的报告。放弃一条流——关闭连接、停止读取——的消费者拥有的是一次[被截断的运行](../../basic/transports/#truncation)，而不是被取消的运行：对于它从未收到结束事件的运行，它 MUST NOT 合成 `RUN_FINISHED`，无论是否取消。

### `RUN_ERROR`

结束一次失败的运行。`message` 说明出了什么问题，供人阅读；`code` 是 OPTIONAL 的且机器可读，是一个开放字符串，协议没有为它定义任何词汇；`usage` MAY 报告失败前已累积的 token，采用与 `RUN_FINISHED` 上相同的[核算方式](#token-usage)。

`RUN_ERROR` 是一个格式良好的事件：生产者是在报告自己的失败，而不是发送消费者应当拒绝的内容。把一次运行视为失败，意味着消费者 MUST 向应用代码呈现该失败，并且 MUST NOT 把该运行报告为已成功。它并不规定如何呈现——启动该运行的那个调用是抛出异常、以失败结果解析，还是通过回调报告，都是实现自己的事，两个符合规范的消费者可以有所不同。

### Token 用量 {#token-usage}

`RUN_FINISHED` 和 `RUN_ERROR` 上的 `usage` 报告该运行的模型调用所耗费的用量，每个提供商和模型一个 [`TokenUsage`](../../schema/#tokenusage) 条目。提供商的计数方式各不相同——一家把缓存的提示 token 折算进输入计数，另一家把它与输入计数并列报告，第三家把推理 token 与其余输出分开报告——因此协议固定一种核算方式，由生产者换算进去。每个计数要么是一个总量，要么是其中被命名的部分：

* `inputTokens` 是该调用被计费的每一个提示 token：无论是否缓存、无论是否写入缓存、无论是否为文本。`outputTokens` 是每一个生成的 token，包括推理。
* `cachedInputTokens`（缓存读取）、`cacheWriteInputTokens`（缓存写入）和 `reasoningTokens` 是这些总量的一部分，绝不是对它们的追加。两个缓存计数互不重叠。如果生产者的提供商把这些之一报告在一个较小的总量之外，生产者 MUST 在发出条目之前把它加进总量；如果提供商的报告已经包含它，则 MUST NOT 再加一次。
* `totalTokens` 是 `inputTokens` 加上 `outputTokens`。生产者 MAY 计算它，而不是复制提供商的总量，并且 MUST NOT 复制一个计数方式不同的提供商总量。
* 计数缺失意味着提供商没有报告它；零意味着提供商报告了零。生产者 MUST NOT 为它没有数据的计数发出零，消费者 MUST NOT 把缺失的计数读作零。

运行是核算的边界：

* 用量覆盖运行内进行的每一次模型调用，包括其[子代理](../subagents/)进行的调用：子代理事件不携带自己的用量，子代理的调用属于该运行。
* 作为独立运行被调用的 Agent——由 `parentRunId` 指明——在自己的终止事件上报告自己的用量，催生它的运行 MUST NOT 把该用量包含在自己的用量中。
* [恢复](../../basic/patterns/interrupt-resume/)一次被中断运行的那些运行，只报告它自己进行的调用。被中断的运行已经报告了自己的用量，而想要一个线程总量的消费者会对该线程的各次运行求和。

在这种核算方式下，只需要总量的消费者会对各条目与各次运行的 `totalTokens` 求和，而计算成本的消费者则拥有按各自费率对缓存读取、缓存写入和推理定价所需的每个部分，且不会对其中任何一项重复计数。

### 运行关闭之后 {#after-a-run-closes}

一次运行以 `RUN_FINISHED` 或 `RUN_ERROR` 结束，之后它便关闭了。一旦运行关闭：

* 生产者 MUST NOT 为该运行再发出任何事件，下文列出的两个事件除外。
* 生产者 MAY 发出 `RUN_STARTED`，在同一条流上开始一次新运行。
* 生产者 MAY 在 `RUN_FINISHED` 之后发出 `RUN_ERROR`，报告在该运行报告成功之后才浮现的失败——比如刷新时的传输错误。在这种情况下，消费者 MUST 把该运行视为失败。
* 生产者 MUST NOT 在 `RUN_ERROR` 之后发出任何内容，`RUN_STARTED` 除外。

消费者 MUST 拒绝在运行关闭之后到达的任何其他事件。

### 一个流上的多次运行 {#several-runs-on-one-stream}

单条流 MAY 依次携带多次运行——重放的线程是常见情形。生产者 MUST 在开启下一次运行之前关闭当前运行：在一次运行仍处于活动状态时发出 `RUN_STARTED` 是违规。

在一条流内的多次运行之间，消息会累积，[状态](../state/)会持续存在，除非某个事件替换了它。重述历史的生产者——所重放的线程内容已由消费者的输入携带——MUST 以快照的形式重述：`MESSAGES_SNAPSHOT` 按 id 协调，`STATE_SNAPSHOT` 则替换，因此消费者已经持有的重述是幂等的。对消费者已经拥有的消息重新流式传输，会向其追加内容，而不是重述它，这就是流式三元组只用于新内容的原因。

运行范围的跟踪——打开的消息、打开的工具调用、打开的步骤、活动的子代理——不会跨越边界：`RUN_FINISHED` 要求该运行所开启的一切都已关闭，而 `RUN_ERROR` 会随运行一起结束任何仍处于打开状态的东西。新运行开始时没有任何东西处于打开状态。

## 步骤 {#steps}

步骤标记运行的各个阶段，供展示进度的 UI 使用。`STEP_STARTED` 开启一个步骤，`STEP_FINISHED` 关闭它，通过 `stepName` 匹配。

* 生产者 MUST NOT 开启一个名称已经打开的步骤，也 MUST NOT 结束一个从未被开启的步骤。
* 生产者开启的每个步骤 MUST 在运行结束之前关闭。
* 步骤 MAY 相互重叠，也可以与运行中的任何其他内容重叠；步骤是覆盖流中一段区间的标签，而不是容器。

## 数据类型 {#data-types}

事件形状由[模式参考](../../schema/)定义：[`RunStartedEvent`](../../schema/#runstartedevent)、[`RunFinishedEvent`](../../schema/#runfinishedevent)（连同 [`RunFinishedOutcome`](../../schema/#runfinishedoutcome)）、[`RunErrorEvent`](../../schema/#runerrorevent)、[`StepStartedEvent`](../../schema/#stepstartedevent)、[`StepFinishedEvent`](../../schema/#stepfinishedevent) 以及 [`TokenUsage`](../../schema/#tokenusage)。

## 错误处理 {#error-handling}

有两种不同的情况会让一次运行糟糕地结束，消费者要把它们区分开。

**消费者拒绝的流**是它检测到的协议违规：本页中生产者 MUST NOT 做的一切，在消费者看到时都是致命的——`RUN_STARTED` 之前的事件、关闭之后除两个被允许事件之外的任何事件、嵌套的 `RUN_STARTED`、不平衡的步骤，或在 `RUN_FINISHED` 时仍然打开的任何内容。生产者有过错，这条流不可信。

**用 `RUN_ERROR` 报告自身失败的运行**则相反：一个符合规范的生产者在说它的工作没有成功。这条流是格式良好的，消费者接受它，依据上面的规则。

消费者 MUST NOT 把其中一种呈现为另一种。无论哪种失败运行，都会保留它在失败前交付的一切——`RUN_ERROR` 说明的是运行没有完成，而不是它的事件没有发生。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/events/lifecycle)
