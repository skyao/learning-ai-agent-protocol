---
title: "中断与恢复"
linkTitle: "中断与恢复"
weight: 110
date: 2026-12-02
description: >
  一次运行如何向外部索要东西，以及下一次运行如何给出答案——1.0。
---

一次运行有时需要只有外部世界才能提供的东西——一个批准、一份凭据、一个选择。协议没有从消费者到生产者的运行中途通道，因此运行不会等待：它会结束，说明自己在等待什么，而从中继续的运行携带答案。

## 中断 {#interrupting}

一次需要外部输入的运行以 `RUN_FINISHED` 结束，其 `outcome` 为中断结果，携带一个或多个 `Interrupt` 对象——至少一个，因为一个没有任何可回答内容的中断结果会让消费者无事可做。

* 生产者 MUST NOT 把被中断的运行报告为成功：中断结果是结束一次为*询问*而停下的运行的唯一符合规范的方式——生产者在那里指明它在等待什么，恢复条目对其进行回答。一次通过调用[前端工具](../../../events/tool-calls/#frontend-tools)而停下的运行是另一条常规路径：它以成功结束，在成功结果的 `pendingToolCallIds` 中指明未获回答的调用，答案则搭乘下一次输入的消息。一次因为*被要求*而停下的运行两者都不是：它以[取消结果](../../../events/lifecycle/#cancelled-runs)结束，且不索要任何东西。
* 每个中断的 `id` MUST 在运行内唯一；恢复条目通过这个 id 回答它。
* 中断的 `reason` 是开放字符串——协议不试图对 Agent 可能需要输入的每一种原因进行分类。`message` 是给回答者看的人类可读提示；`toolCallId` 指明批准所涉及的工具调用；`responseSchema` 描述答案的预期形态，以不透明方式携带，以便消费者据此构建表单。
* 在子代理内部引发的中断 MAY 携带该子代理的 `subagentRunId`；[子代理规则](../../../events/subagents/)管辖归属以及随之而来的挂起结果。

被中断的运行是已关闭的运行。[运行生命周期](../../../events/lifecycle/)关于已关闭运行的一切规定都适用——包括它允许的唯一一次迟到到达：一个报告关闭之后才浮现的失败的 `RUN_ERROR`——而继续意味着一次新的运行。

## 恢复 {#resuming}

继续的那次运行在其输入的 `resume` 列表中携带答案，每个被回答的中断对应一个 `ResumeEntry`：

* 每个条目的 `interruptId` MUST 指明被继续的运行中的一个中断——即线程上最近一次被中断的运行。
* 条目的 `status` 说明中断是被回答还是被放弃；`payload` 携带 Agent 所索要的答案，可以是任意 JSON 值；`metadata` 是关于响应的信封信息，不属于答案本身。
* 恢复列表 MUST 覆盖被继续运行的每一个中断：每一个都被回答，或由一个状态为放弃的条目显式放弃。省略不等于放弃。覆盖是*消费者*要执行的规则：消费者持有关闭的 `RUN_FINISHED` 所投递的中断，并由它组装恢复列表，因此它是唯一始终能判断列表是否完整的参与者。消费者 MUST 在运行开始之前——在发送任何东西之前——拒绝让某个中断未被覆盖的恢复输入，并且 MUST NOT 在没有对应条目时悄悄越过某个中断。生产者不被要求检查这一点，也不需要为符合规范而保留被中断运行的任何东西；当有缺陷的消费者仍然发送不完整列表时它怎么做，属于下文所述的错误处理。一个被放弃的中断对 Agent 的工作意味着什么，是生产者自己的事务。
* `expiresAt` 刻意不受格式约束，因此某个中断*是否*已过期，是作出判断的消费者自己的解读——参考实现把它读作日期，并将当前时间或更早视为已过期。规则依附于判断，而不是依附于模式拒绝规定的某种解析：消费者判定为已过期的中断不能再被*回答*——消费者在运行开始前拒绝解析它的恢复条目，如同拒绝未被覆盖的中断一样。它仍然可以被——而且，由于覆盖是强制的，必须被——放弃，这正是线程越过一个无人及时回答的中断的方式。
* 线程和状态在间隙之间保持连续：恢复的运行携带相同的 `threadId`、累积的消息，以及被中断运行留下的状态，与任何[顺序运行](../../../events/lifecycle/)完全一致。
* Token 用量不跨越间隙：恢复运行的 `usage` [只覆盖](../../../events/lifecycle/#token-usage)它自己发起的模型调用。被中断的运行已经在中断它的 `RUN_FINISHED` 上报告了自己的用量。

收到恢复条目的生产者把它们当作自己为之停下的答案。该列表是消费者关于已决定事项的完整陈述，生产者照此接受：它不被要求记住先前运行的中断、将列表与之对比，或为此在运行之间保留任何状态。一个不跨越间隙携带任何东西的生产者也是符合规范的。

然而，消费者规则的两类违规仍可能到达生产者。以下内容是生产者针对它们的错误处理，而不是允许发送它们。

* **无法识别的条目**——指明了一个生产者未曾引发的中断：运行 SHOULD 在没有该条目的情况下继续，生产者 SHOULD 给出警告，而不是因为一个它从未索要的答案让运行失败。

* **未被覆盖的中断**——生产者能够判断其仍然开启且没有对应条目，因为它保留了被中断运行的检查点，或者因为消息中携带了一个受批准门控的工具调用，既没有结果也没有回答它的条目。
  生产者 MUST NOT 凭借一个缺失的条目执行被中断的动作，并且 MUST NOT 把省略视为放弃——丢弃该调用并给出警告、以成功结束，会让一个有缺陷的消费者放弃无人决定放弃的东西，而这正是覆盖规则所要防止的结果。一旦察觉，生产者就让该中断保持开启。它 MAY 在运行开始前拒绝该输入，如同任何无效输入（以 `RUN_ERROR` 开始的流，或传输自身对请求的拒绝）；或者它 MAY 执行已覆盖条目所允许的部分，并再次以中断结果结束，携带仍然开启的中断，让消费者获得另一次回答它的机会。无论哪种方式，只要生产者知道某个中断仍然开启且未获回答，运行 MUST NOT 以成功结束。无法判断的生产者——上述无状态情形——在此没有义务，因为它没有什么可察觉的。

## 消息流 {#message-flow}

```mermaid
sequenceDiagram
    participant User
    participant Application
    participant Agent

    Application->>Agent: RunAgentInput (runId: "run-1")
    Agent->>Application: RUN_STARTED
    Agent->>Application: TOOL_CALL_START ("transfer_funds") …
    Agent->>Application: RUN_FINISHED (outcome: interrupt,<br/>id: "int-1", toolCallId, responseSchema)
    Application->>User: 渲染审批界面
    User->>Application: 批准
    Application->>Agent: RunAgentInput (runId: "run-2",<br/>resume: [{interruptId: "int-1", payload}])
    Agent->>Application: RUN_STARTED … RUN_FINISHED
```

## 数据类型 {#data-types}

[`RunFinishedInterruptOutcome`](../../../schema/#runfinishedinterruptoutcome)、[`Interrupt`](../../../schema/#interrupt) 和 [`ResumeEntry`](../../../schema/#resumeentry) 由[模式参考](../../../schema/)定义。`expiresAt` 存在时，按惯例携带 ISO 8601 时间戳；模式刻意不约束其格式。

## 错误处理 {#error-handling}

携带中断的成功结果是模式已经拒绝的矛盾——成功结果是封闭的。一次并不继续被中断运行的运行上的恢复列表不回答任何东西；生产者将其条目视为无法识别，如上所述。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/basic/patterns/interrupt-resume)
