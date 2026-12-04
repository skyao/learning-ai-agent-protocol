---
title: "工具调用"
linkTitle: "工具调用"
weight: 200
date: 2026-12-02
description: >
  Agent 如何提议一次调用、流式传输其参数，并接收其结果——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前尚无任何 SDK
> 实现它。当前发布版本是
> [1.0](../../../1.0/)；草案改动了什么，见[关键变更](../../changelog/)。

工具调用是 Agent 请求完成某件事。当该工具是应用在其[运行输入](../../basic/run-input/)中声明过的工具时，由应用执行它——这使工具调用成为协议的人机协同核心：Agent 提议，应用处置。

## 用户交互模型 {#user-interaction-model}

应用通常会在工具调用流式到达时将其呈现出来——一张标明工具、参数逐步填入的卡片——并且对于有副作用的工具，在执行前询问用户。协议不强制任何特定的交互模型，但请参见下文[安全考虑](#security-considerations)。

## 事件 {#events}

工具调用遵循[流式模式](../../basic/patterns/streaming/)，通过 `toolCallId` 匹配。

### `TOOL_CALL_START`

开启一次调用。

```json
{
  "type": "TOOL_CALL_START",
  "toolCallId": "call-1",
  "toolCallName": "search",
  "parentMessageId": "msg-1"
}
```

* `toolCallName` 指明被调用的工具。
* `parentMessageId` 是 OPTIONAL 的，将调用附加到承载它的助手消息上。当父消息归属于某个子代理时，该调用 MUST 与该归属一致——工具调用属于承载它的消息（见[子代理](../subagents/)）。

### `TOOL_CALL_ARGS`

扩展已开启的调用。`delta` 携带调用参数的下一段；拼接后的各增量构成调用的参数文本，按惯例是一个 JSON 文档——但协议将其作为文本承载，不做校验，这是有意为之：提供商会发出格式错误的参数字符串，由应用决定如何处理，胜过让传输终止整个运行。

消费者 MUST NOT 在 `TOOL_CALL_END` 之前对参数采取行动：在调用关闭之前，该文本只是生产者正在发送的内容的前缀，而不是内容本身。

### `TOOL_CALL_END`

关闭调用。参数文本已完整——关闭确立的是完整性，而不是有效性。执行该工具的一方负责解析它，而如何处理无法解析的文本是应用的决定，不是协议违规。

已关闭的调用与已关闭的消息一样，MAY 由具有相同 `toolCallId` 的新 `TOOL_CALL_START` 重新开启，后续参数会追加。重新开启的开始事件 MUST 与它重新开启的调用一致——相同的 `toolCallName`、相同的 `parentMessageId`、相同的所有者。消费者不必检测不一致，而且与[重新开启的文本消息](../text-messages/#text_message_end)不同，协议对错过违规的消费者最终持有两个值中的哪一个不作任何承诺。

### `TOOL_CALL_CHUNK`

紧凑写法。消费者 MUST 按[流式模式](../../basic/patterns/streaming/#the-chunked-form)的规定展开分块：首个分块 MUST 携带 `toolCallId` 和 `toolCallName`，而后续分块重复 `toolCallName` 或 `parentMessageId` 却给出冲突值是致命的。

### `TOOL_CALL_RESULT`

携带调用的结果。它本身就是一条消息——一条带有自己 `messageId` 的工具消息——并不重新开启它所应答的调用。

```json
{
  "type": "TOOL_CALL_RESULT",
  "messageId": "msg-2",
  "toolCallId": "call-1",
  "content": "3 results found."
}
```

结果 MAY 与其调用在同一次运行中到达——由 Agent 执行的工具——也可能根本不在流中出现：由客户端执行的工具，其结果以下一次运行输入中的工具消息形式返回给生产者。

#### 结果内容 {#result-content}

`content` MUST 是字符串或 [`ContentPart`](../../schema/#contentpart) 的有序列表——与[用户消息](../../basic/run-input/#messages)携带的是同样的部分：`text`、`image`、`audio`、`video` 和 `document`，每个媒体部分都有一个 `source`，其为内联数据、URL 或[提供商文件句柄](../../basic/run-input/#provider-file-handles)。该事件创建的工具消息具有完全相同的形状，因此结果可以原样进入下一次运行的 `messages`。

```json
{
  "type": "TOOL_CALL_RESULT",
  "messageId": "msg-2",
  "toolCallId": "call-1",
  "content": [
    { "type": "text", "text": "Invoice INV-2291 attached." },
    {
      "type": "document",
      "source": { "type": "url", "value": "https://example.com/INV-2291.pdf", "mimeType": "application/pdf" },
      "metadata": { "title": "INV-2291" }
    }
  ]
}
```

* 返回结构化数据的工具——比如一个 JSON 对象——将其序列化进字符串形式或某个 `text` 部分。协议没有 JSON 部分：每个提供商都接受文本形式的工具结果，而类型化对象无论如何都必须在提供商边界变成文本。
* 部分未建模的任何内容——搜索结果条目的来源和标题、文档的文件名——都放在该部分的 `metadata` 中。协议不定义提供商特定的结果块（启用引用的搜索结果、浏览器状态）；需要这类内容的生产者将其映射到这些部分上，或作为透传携带。
* 将输出上传到模型提供商的工具——一份生成后存放在提供商文件存储中的报告——返回 `file` 来源的句柄，而不是重发字节；适用与输入相同的[规则](../../basic/run-input/#provider-file-handles)，渲染该结果的消费者将句柄视为不透明。
* 生产者拿到其模型无法接受的部分——给纯文本模型的图像、给不接受工具结果中音频的提供商的音频、由另一提供商签发的文件句柄——MUST NOT 因此让运行失败。它丢弃该部分并继续，正如[运行输入规则](../../basic/run-input/#messages)对用户内容已经说明的那样，并且它 MUST 仍然应答该调用：如果结果的所有部分都被丢弃，则以空字符串应答，因为未应答的工具调用是大多数模型会直接拒绝的。
* 只能持有字符串的消费者——渲染器、存储、遗留桥接——将部分列表按其 `text` 部分顺序拼接后渲染，并忽略其余部分。这样做是有损的，SHOULD 予以告知，如同任何降级一样（[版本管理](../../basic/versioning/)）。
* 内容部分出现之前的对端不发送 `protocolVersion`；知道自己在与此类对端通信的生产者 MAY 在发出结果之前以同样方式扁平化它，并且当扁平化丢弃了某个部分时 MUST 发出警告。它 MUST NOT 在丢弃部分的位置放占位符：降级是重新塑形，而不是凭空发明。

#### `error`

[1.1 新增 · #3232](https://github.com/ag-ui-protocol/ag-ui/pull/3232)

工具消息可以通过 [`ToolMessage.error`](../../schema/#toolmessage) 表明其工具失败了。创建该消息的事件无法做到这一点，因此渲染流的消费者没有办法把一次失败的调用显示为失败，直到某个 `MESSAGES_SNAPSHOT` 重述该消息——通常是在运行之后，对用户所观看的一切而言已经太迟。`TOOL_CALL_RESULT` 上的 `error` 将该值携带在事件上。

```json
{
  "type": "TOOL_CALL_RESULT",
  "messageId": "msg-2",
  "toolCallId": "call-1",
  "content": "Error: weather service timed out after 10s",
  "error": "weather service timed out after 10s"
}
```

* `error` 中的字符串将结果标记为失败——是工具调用的失败，而不是运行的失败，运行的 outcome 不受影响。生产者 MUST NOT 发送空的 `error`：它所复制到的 `ToolMessage.error` 从未说明空值意味着什么，而且某些序列化器会丢弃空字符串。当工具没有给出原因时，生产者 SHOULD 用文字说明这一点。
* 无论如何收到了空 `error` 的消费者，仍将该调用视为失败，原因未给出，并且 SHOULD 警告。模式有意接受空字符串，这样生产者的缺陷只代价一次警告，而不是整个运行。越过事件之后缺陷不会自愈：复制到工具消息上后，空 `error` 意味着未定义任何东西，这就是生产者 MUST NOT 发送它、以及警告为何重要的原因。
* `error` 缺失表示生产者在此事件上没有报告失败——而不是调用成功了。1.1 之前的生产者没有字段可发，而稍后的 `MESSAGES_SNAPSHOT` 仍可能将该调用标记为失败。消费者 MUST NOT 将缺失视为成功的证明。
* `error` 与 `content` 并排传递，绝不取代它，因此部分结果可以在失败中存活。`content` 仍然是模型被告知的关于该调用的内容，生产者 SHOULD 让它描述这次失败。丢弃 `error` 的对端，只有在生产者这样做了的情况下才保留解释；而该标志无论如何都已消失（[版本管理](../../basic/versioning/)）。
* 从流构建消息的消费者 MUST 将 `error` 原样复制到该事件创建的工具消息上——包括空字符串。
* 重述该工具消息的生产者——比如在 `MESSAGES_SNAPSHOT` 中——MUST 携带它在事件上发送的 `error`，除非它是在更正该结果。更正后的结果以新内容以及当前适用的 `error`（或没有）重述该消息。无论哪种方式，快照都会替换消费者对该消息的副本，正如 [`MESSAGES_SNAPSHOT`](../state/#messages_snapshot) 一贯所做的那样，因此较早的 `error` 不会比一次丢弃它的更正活得更久。
* 遵循其处理模型的 1.0 消费者会剥离 `error`，运行继续。在 JSON 线路上，该模型建议在剥离时发出警告；protobuf 解码会静默跳过其构建版本早于该字段的字段（[HTTP protobuf](../../basic/transports/http-protobuf/)）。宽松解析的消费者则可能保留该字段，也可能一声不响地丢弃它，因此生产者不能指望那条警告。知道对端较旧的生产者 MAY 不在事件上发送 `error`；该降级是有损的，并且 MUST 按[版本管理规则](../../basic/versioning/)发出警告。这样的生产者 SHOULD 在它重述的任何工具消息上设置 `error`，那是该对端仍能看到失败的地方。

## 前端工具 {#frontend-tools}

[运行输入](../../basic/run-input/#tools)中的 `tools` 列表属于应用：Agent 提议调用，应用执行它。协议没有从消费者到运行中途的通道，因此应答只能跨越运行边界——这赋予了往返以形状：

* 调用前端工具的生产者 MUST NOT 应答它：没有 `TOOL_CALL_RESULT`，没有伪造的工具消息。结果应由应用产生。
* 生产者在调用未应答的情况下结束运行。它 MUST 使用成功 outcome，或不用 outcome，并且 MUST NOT 将运行报告为已中断——而且一旦不再剩下任何不依赖该结果的事情，它 SHOULD 及时结束。一次运行 MAY 留下多个前端调用未应答；应用一次性全部应答。
* 成功 outcome 的 `pendingToolCallIds` 按调用发起的顺序指明未应答的调用。一次运行留下待处理调用时，生产者 SHOULD 发送它；发送时，该列表 MUST 恰好包含该运行发起且未以 `TOOL_CALL_RESULT` 应答的工具调用。仅凭 `RUN_FINISHED` 并不能说明运行是否给应用留下了工作：当列表缺失或为空时，需要知道这一点的消费者从流中推导——该运行发起的、未收到任何结果的每一个工具调用——并且 MUST NOT 把缺失读作“没有待处理”。在中断的运行上，待处理调用以同样方式推导；中断 outcome 不携带它们。
* 运行结束后，应用处置每一个未应答的前端调用——执行它，或拒绝它，并遵循其自身规则所要求的任何同意程序。继续的线程 MUST 先应答其中每一个：下一次运行的 `messages` 为每个调用携带一条工具消息，以 `toolCallId` 为键——失败也是一种应答，即一条设置了 `error` 的工具消息，而用户拒绝的调用则通过说明这一点来应答。工具消息的 `content` 是字符串或部分列表，与 [`TOOL_CALL_RESULT`](#result-content) 上完全一样：产生截图或选取了文件的前端工具以媒体部分作答，而不是对它的描述。未应答的调用会让 Agent 停在思考中途，而带有悬空调用的历史是许多模型会直接拒绝的。放弃线程则不应答任何东西，也不违反任何东西——该规则约束的是继续，与恢复覆盖的方式相同。

这与[中断](../../basic/patterns/interrupt-resume/)是不同的往返：中断是生产者显式停下来提问，由恢复条目作答；前端工具调用则走普通的消息循环，由对话历史作答。

> [!NOTE]
>
> 停在一次前端工具调用上的运行是一次已完成的运行，而不是被中断的运行，它也不是第三种结束方式。outcome 报告生产者对运行结束原因所知道的内容，而在这里生产者并不知道自己是否在等待：前端工具通常是终端效果——渲染图表、导航、高亮——其结果是否启动另一次运行是应用的决定，由应用针对该工具的规则作出。因此生产者说出它确实知道的事情——运行已完成，这些调用未应答——作为成功 outcome 上的细节，在那里，剥离该字段的旧消费者仍会读到一次成功的运行，并一如既往地推导出待处理调用。

生产者 SHOULD 只调用所声明列表中的前端工具；调用一个输入未声明的工具本身并不构成协议违规——如何处理它是消费者的决定。生产者自己的工具由 Agent 一侧执行，从不需要声明，并通过 `TOOL_CALL_RESULT` 在流内应答。

## 消息流 {#message-flow}

由客户端执行的工具跨越两次运行：

```mermaid
sequenceDiagram
    participant Agent
    participant Application

    Agent->>Application: TOOL_CALL_START (call-1, "confirm_order")
    Agent->>Application: TOOL_CALL_ARGS (…)
    Agent->>Application: TOOL_CALL_END
    Agent->>Application: RUN_FINISHED
    Note over Application: 执行工具<br/>（在需要时征得用户同意）
    Application->>Agent: 下一次 RunAgentInput（messages 包含工具结果）
```

## 数据类型 {#data-types}

事件形状由[模式参考](../../schema/)定义：
[`ToolCallStartEvent`](../../schema/#toolcallstartevent)、[`ToolCallArgsEvent`](../../schema/#toolcallargsevent)、[`ToolCallEndEvent`](../../schema/#toolcallendevent)、
[`ToolCallChunkEvent`](../../schema/#toolcallchunkevent)、[`ToolCallResultEvent`](../../schema/#toolcallresultevent)。在对话历史中，调用以 [`AssistantMessage`](../../schema/#assistantmessage) 上的 [`ToolCall`](../../schema/#toolcall) 出现，结果则以 [`ToolMessage`](../../schema/#toolmessage) 出现，其内容是字符串或 [`ContentPart`](../../schema/#contentpart) 列表。声明的工具是 [`RunAgentInput`](../../schema/#runagentinput) 上的 [`Tool`](../../schema/#tool) 对象。

这些部分的命名依据是它们是什么——`TextPart`、`ImagePart`——而不是它们传播的方向，因为同一个部分既会在用户消息内进入模型，也会在工具结果内从流中出来。`ReasoningPart`、`ToolCallPart` 和 `AssistantPart` 这些名称保留给后续次版本，届时助手消息也携带部分；目前没有任何东西定义它们，生产者 MUST NOT 发出它们。

## 错误处理 {#error-handling}

[流式模式](../../basic/patterns/streaming/)的序列规则原样适用：继续或关闭一个未开启的调用，或重新开启一个已开启的调用，都是致命的。运行结束时仍处于打开状态的调用是违规。

## 安全考虑 {#security-considerations}

工具调用是协议中最大的攻击面，因为它们把模型输出变成行动。

* 参数由模型生成，MUST 被视为不可信输入：在声明了参数模式时，按其校验；未声明时，像对待任何不可信载荷一样仔细审查；并且绝不未经转义地插入 shell 命令、查询或标记。
* 应用 SHOULD 在执行有副作用的工具调用之前获得用户同意，并且 MUST NOT 把未经用户批准的调用表现为已获批准。
* 工具结果是来自工具获取它们之处任何地方的数据。消费者 MUST NOT 将结果中的文本视为协议材料，或视为携带用户授权的指令。
* 对未声明工具的调用，SHOULD NOT 在未经过新工具将受到的同样审查的情况下执行。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/events/tool-calls)
