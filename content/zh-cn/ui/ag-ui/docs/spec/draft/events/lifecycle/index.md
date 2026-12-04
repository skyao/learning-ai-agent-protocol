---
title: "运行与步骤"
linkTitle: "运行与步骤"
weight: 180
date: 2026-12-02
description: >
  一次运行何时开始与结束、其间可能发生什么，以及步骤如何标记它的各个阶段——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前尚无任何 SDK
> 实现它。当前发布版本是
> [1.0](../../../1.0/)；草案改动了什么，见[关键变更](../../changelog/)。

消费者发送一个 [`RunAgentInput`](../../basic/run-input/)；生产者以承载一次或多次运行的事件流作为回答——所请求的运行，可能前面还有重放的历史。本页说明一次运行何时开始与结束，以及这些边界意味着什么；运行*内部*的顺序规则属于[事件模式](../../basic/patterns/)。

## 运行 {#the-run}

一个流 MUST 以 `RUN_STARTED` 或 `RUN_ERROR` 开始。生产者 MUST NOT 先发出任何其他事件，消费者 MUST 将以其他任何事件开头的流视为协议违规。之所以允许 `RUN_ERROR` 出现在最前，是因为运行可能在开始之前就失败——一个无法到达 Agent 的传输有失败要报告，却没有运行可供其报告。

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

开启运行。它携带该运行的标识符；生产者自己的 `protocolVersion` 声明，依据[版本管理规则](../../basic/versioning/#version-negotiation)；并且 MAY 回显启动该运行所用的输入，这样没有发起该请求的消费者仍能看到 Agent 被问了什么。当某个 Agent 将另一个 Agent 作为独立运行（而非同一运行内的[子代理](../subagents/)）调用时，`parentRunId` 指明催生此运行的那次运行。

### `RUN_FINISHED`

关闭一个未失败的运行，并报告它是如何结束的：

* 它的 `outcome` 区分已完成的运行、等待外部输入而被中断的运行，以及尚未完成即被停止的运行；outcome 缺失表示成功。中断 outcome 及其后续内容在[中断与恢复](../../basic/patterns/interrupt-resume/)中规定；取消 outcome 在[下文](#cancelled-runs)规定。outcome 报告的是生产者对运行结束原因所知道的内容：停在[前端工具调用](../tool-calls/#frontend-tools)上的运行是一次已完成的运行，其成功 outcome MAY 在 `pendingToolCallIds` 中指明它留下未应答的调用，因为应用在此类调用之后是否继续该线程，是应用的决定，而不是生产者的。
* 生产者 MUST NOT 发送模式未描述的 outcome 值。
* `result` 是 OPTIONAL 的，携带运行的返回值（如果有）。
* `usage` 是 OPTIONAL 的，报告 token 用量，每个提供商和模型一条，遵循[下文](#token-usage)的计账方式。只想看总量的消费者对各条目求和即可。

消费者不认识的 outcome 与其他任何东西一样属于无法识别的材料，并按同样的条件被剥离。剥离一个可选字段会使其缺失，而缺失的 outcome 表示成功——因此，消费者不必区分一次已完成的运行和一次因该消费者发布之后才命名的原因而结束的运行。

> [!NOTE]
>
> 这限定了 outcome 集合能有用增长的空间。后续版本新增的终止状态到达旧消费者时会表现为成功的运行，因此若某个版本需要旧消费者*注意到*新的结束方式，就不能只通过 `outcome` 表达——它需要一个那些消费者已经视为重要的载体。这也是下文中的取消 outcome 在 1.0 中就被命名、而非留待以后的原因：若事后添加，一次被取消的运行会在每个 1.0 消费者那里表现为已完成的运行。

### 取消的运行 {#cancelled-runs}

运行可以在完成之前被有意停止——被它所服务的人、被应用自己的代码、被生产者强制执行的某个限制。它没有失败，也不是在等待什么，但它同样没有完成，而无法将其与已完成运行区分开的消费者会把部分工作呈现为全部。取消 outcome 为这种结束命名。

* 生产者在完成之前停止运行，且原因不是失败时，MUST 以携带取消 outcome 的 `RUN_FINISHED` 关闭它。它 MUST NOT 把被停止的运行报告为成功——既不能用成功 outcome，也不能通过省略 outcome 做到。
* 对已关闭运行成立的一切在此同样成立。生产者 MUST 在取消它的 `RUN_FINISHED` 之前，关闭该运行所开启的一切——消息、工具调用、步骤、子代理，与在成功结束的 `RUN_FINISHED` 之前完全一样。关闭工具调用确立的是其参数文本已完整，而不是其有效，因此一个在参数中途被截断的调用与其他调用一样关闭，而如何处理无法解析的参数是应用的决定，依据[工具调用规则](../tool-calls/#tool_call_end)。如果生产者无法按顺序关闭——停止操作把其下的流拆掉了——则改为报告 `RUN_ERROR`：那次运行没有干净地结束，而 `RUN_ERROR` 正是为没有干净结束的运行准备的事件。
* 取消的运行没有返回值：`result` SHOULD 缺失。`usage` MAY 报告停止之前累积的 token。
* 取消的运行不等待任何东西。它的 outcome 不携带任何中断，线程上的下一次运行是普通的新运行，而不是恢复。
* 消费者 MUST NOT 将取消的运行呈现为已成功，也 MUST NOT 将其呈现为已失败——用户要求的停止不是要展示给他们的错误。运行在停止前交付的一切仍然保持已交付，与 `RUN_ERROR` 之后一样。除此之外如何呈现这次停止，是消费者自己的事。

取消是生产者对其正在运行的某次运行所作的报告。放弃一个流的消费者——关闭连接、停止读取——得到的是[被截断的运行](../../basic/transports/#truncation)，而不是被取消的运行：对于从未收到结束事件的运行，它 MUST NOT 合成 `RUN_FINISHED`，无论是否为取消。

### `RUN_ERROR`

结束一次失败的运行。`message` 说明出了什么问题，供人阅读；`code` 是 OPTIONAL 的、机器可读的开放字符串，协议未为其定义任何词汇；`usage` MAY 报告失败之前累积的 token，计账方式与 `RUN_FINISHED` 上的[计账](#token-usage)相同。

`RUN_ERROR` 是一个格式良好的事件：生产者报告的是它自己的失败，而不是发送消费者应当拒绝的东西。将运行视为失败意味着消费者 MUST 把该失败呈现给应用代码，并且 MUST NOT 将该运行报告为已成功。它并不规定方式——启动该运行的调用是抛出异常、以失败结果完成，还是通过回调报告，属于实现自己的事，两个符合规范的消费者可以有所不同。

### Token 用量 {#token-usage}

`RUN_FINISHED` 和 `RUN_ERROR` 上的 `usage` 报告该运行的模型调用所产生的费用，每个提供商和模型一条 [`TokenUsage`](../../schema/#tokenusage) 条目。提供商的计数方式各不相同——有的把缓存的提示 token 折入输入计数，有的在其旁单独报告，还有的把推理 token 与其余输出分开报告——因此协议固定一种计账方式，由生产者换算进来。每个计数要么是一个总量，要么是其中一个具名部分：

* `inputTokens` 是该调用被计费的每一个提示 token：无论是否缓存、是否写入缓存、是否文本。`outputTokens` 是生成的每一个 token，包括推理。
* `cachedInputTokens`（缓存读取）、`cacheWriteInputTokens`（缓存写入）和 `reasoningTokens` 是这些总量的一部分，绝不是附加于其上。两个缓存计数互不重叠。若生产者的提供商在较小的总量之外单独报告其中之一，生产者 MUST 在发出条目之前将其加进总量；若生产者的提供商已经包含它，则 MUST NOT 再次添加。
* `totalTokens` 是 `inputTokens` 加 `outputTokens`。生产者 MAY 计算它，而不是照抄提供商的总量，并且 MUST NOT 照抄一个计数方式不同的提供商总量。
* 计数缺失表示提供商未报告它；零表示提供商报告了零。生产者 MUST NOT 为它没有数据的计数发出零，消费者 MUST NOT 将缺失的计数读作零。

运行是计账的边界：

* 用量覆盖运行内进行的每一次模型调用，包括其[子代理](../subagents/)进行的调用：子代理事件不携带自己的用量，子代理的调用就是该运行的调用。
* 作为独立运行被调用的 Agent——由 `parentRunId` 指明——在自己的终止事件上报告自己的用量，催生它的运行 MUST NOT 把该用量包含进自己的用量。
* [恢复](../../basic/patterns/interrupt-resume/)被中断运行的那次运行只报告它自己进行的调用。被中断的运行已经报告了自己的用量，想要某个线程总量的消费者对该线程的各次运行求和。

在这种计账方式下，只想要总量的消费者对各条目和运行的 `totalTokens` 求和，而计算成本的消费者则拥有所需的一切部分，可按各自的费率分别为缓存读取、缓存写入和推理定价，而不重复计算其中任何一项。

### 运行关闭之后 {#after-a-run-closes}

运行以 `RUN_FINISHED` 或 `RUN_ERROR` 结束，之后它便关闭。一旦运行已关闭：

* 生产者 MUST NOT 再为该运行发出任何事件，除了下文指明的两种。
* 生产者 MAY 发出 `RUN_STARTED`，在同一条流上开始新的运行。
* 生产者 MAY 在 `RUN_FINISHED` 之后发出 `RUN_ERROR`，报告在运行报告成功之后才显现的失败——比如刷新时的传输错误。在这种情况下，消费者 MUST 将该运行视为失败。
* 生产者 MUST NOT 在 `RUN_ERROR` 之后发出任何东西，除了 `RUN_STARTED`。

消费者 MUST 拒绝运行关闭之后到达的任何其他事件。

### 一条流上的多次运行 {#several-runs-on-one-stream}

单条流 MAY 依次承载多次运行——重放的线程是常见情形。生产者 MUST 在开启下一次运行之前关闭当前运行：在运行仍处于活动状态时发出 `RUN_STARTED` 是违规的。

在一条流内的各次运行之间，消息会累积，[状态](../state/)会持续存在，除非某事件替换它。生产者重述历史——重放一个线程，而消费者的输入已经携带了其材料——MUST 以快照的形式重述：`MESSAGES_SNAPSHOT` 按 id 协调，`STATE_SNAPSHOT` 替换，因此消费者已持有的重述是幂等的。对流式重传一条消费者已有的消息会追加到它，而不是重述它，这就是流式三元组只用于新材料的原因。

运行作用域的跟踪——打开的消息、打开的工具调用、打开的步骤、活动的子代理——不跨越边界：`RUN_FINISHED` 要求该运行开启的一切都已关闭，而 `RUN_ERROR` 会随运行一起结束仍然打开的一切。新运行开始时没有任何打开项。

## 步骤 {#steps}

步骤标记运行的各个阶段，供展示进度的 UI 使用。`STEP_STARTED` 开启一个步骤，`STEP_FINISHED` 关闭它，通过 `stepName` 匹配。

* 生产者 MUST NOT 开启一个名称已经开启的步骤，也 MUST NOT 结束一个从未开启的步骤。
* 生产者开启的每个步骤 MUST 在运行结束之前关闭。
* 步骤 MAY 相互重叠，也可以与运行中的其他任何东西重叠；步骤是流上一段区间的标签，而不是容器。

## 数据类型 {#data-types}

事件形状由[模式参考](../../schema/)定义：
[`RunStartedEvent`](../../schema/#runstartedevent)、[`RunFinishedEvent`](../../schema/#runfinishedevent)（含 [`RunFinishedOutcome`](../../schema/#runfinishedoutcome)）、
[`RunErrorEvent`](../../schema/#runerrorevent)、[`StepStartedEvent`](../../schema/#stepstartedevent)、[`StepFinishedEvent`](../../schema/#stepfinishedevent)，以及 [`TokenUsage`](../../schema/#tokenusage)。

## 错误处理 {#error-handling}

有两种不同的事情会让运行糟糕地结束，消费者要将它们区分开。

一个**被消费者拒绝的流**是它检测到的协议违规：本页中生产者 MUST NOT 做的一切，在消费者看到时都是致命的——`RUN_STARTED` 之前的事件、关闭之后除两种允许事件之外的任何事件、嵌套的 `RUN_STARTED`、不配对的步骤，或任何在 `RUN_FINISHED` 时仍处于打开状态的东西。生产者有错，该流不可信。

一次**通过 `RUN_ERROR` 报告自身失败的运行**则相反：一个符合规范的生产者说它的工作没有成功。该流格式良好，消费者按上述规则接受它。

消费者 MUST NOT 将二者之一呈现为另一个。任何一种失败运行都保留它在失败之前交付的一切——`RUN_ERROR` 说的是运行没有完成，而不是它的事件没有发生。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/events/lifecycle)
