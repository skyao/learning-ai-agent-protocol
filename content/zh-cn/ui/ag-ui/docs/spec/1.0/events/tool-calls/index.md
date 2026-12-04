---
title: "工具调用"
linkTitle: "工具调用"
weight: 200
date: 2026-12-02
description: >
  Agent 如何提出一次调用、流式传输其参数，并接收其结果——1.0。
---

工具调用是 Agent 请求完成某件事。当该工具是应用在其[运行输入](../../basic/run-input/)中声明过的工具时，由应用执行它——这使工具调用成为协议人类参与循环（human-in-the-loop）的核心：Agent 提出，应用处置。

## 用户交互模型 {#user-interaction-model}

应用通常会在工具调用流式传输时将其呈现出来——一张标明工具名称、参数逐渐填充的卡片——并且对于有副作用的工具，在执行前询问用户。协议不强制任何特定的交互模型，但请参见下文的[安全考量](#security-considerations)。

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

* `toolCallName` 命名被调用的工具。
* `parentMessageId` 是 OPTIONAL 的，把该调用附加到承载它的助手消息上。当父消息归属于某个子代理时，该调用 MUST 与这一归属一致——工具调用属于承载它的消息（参见[子代理](../subagents/)）。

### `TOOL_CALL_ARGS`

扩展已打开的调用。`delta` 携带调用参数的下一段；拼接后的各 delta 构成调用的参数字文本，按惯例是一个 JSON 文档——但协议将其作为文本携带，并不对其做校验，这是有意为之：提供商会发出格式错误的参数字符串，由应用决定如何处理，胜过让传输杀死整个运行。

消费者 MUST NOT 在 `TOOL_CALL_END` 之前依据参数采取行动：在调用关闭之前，这些文本只是生产者正在发送内容的前缀，而不是内容本身。

### `TOOL_CALL_END`

关闭调用。参数文本已经完整——关闭确立的是完整性，而不是有效性。执行该工具的一方会解析它，如何处理无法解析的文本是应用的决定，而不是协议违规。

已关闭的调用，与已关闭的消息一样，MAY 通过携带相同 `toolCallId` 的新 `TOOL_CALL_START` 重新开启，后续参数会追加。重新开启的 start MUST 与它所重新开启的调用一致——相同的 `toolCallName`、相同的 `parentMessageId`、相同的所有者。不要求消费者检测不一致，而且与[重新开启的文本消息](../text-messages/#text_message_end)不同，协议不保证错过该违规的消费者最终持有两个值中的哪一个。

### `TOOL_CALL_CHUNK`

紧凑写法。消费者 MUST 按[流式模式](../../basic/patterns/streaming/#the-chunked-form)的规定展开分块：首分块 MUST 携带 `toolCallId` 和 `toolCallName`，而后续分块以冲突的值重复 `toolCallName` 或 `parentMessageId` 是致命的。

### `TOOL_CALL_RESULT`

携带一次调用的结果。它本身就是一条消息——一条带有自己 `messageId` 的工具消息——并且不会重新开启它所应答的调用。

```json
{
  "type": "TOOL_CALL_RESULT",
  "messageId": "msg-2",
  "toolCallId": "call-1",
  "content": "3 results found."
}
```

结果 MAY 在其调用所在的同一次运行中到达——即由 Agent 执行的工具——也可能根本不在流中出现：由客户端执行的工具，其结果会作为下一次运行输入中的一条工具消息返回给生产者。

#### 结果内容 {#result-content}

`content` MUST 是字符串，或 [`ContentPart`](../../schema/#contentpart) 的有序列表——与[用户消息](../../basic/run-input/#messages)携带的部件相同：`text`、`image`、`audio`、`video` 和 `document`，每个媒体部件都带有一个 `source`，可以是内联数据、URL 或[提供商文件句柄](../../basic/run-input/#provider-file-handles)。该事件生成的工具消息具有完全相同的形状，因此结果可以原样进入下一次运行的 `messages`。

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

* 返回结构化数据的工具——比如一个 JSON 对象——会把它序列化为字符串形式或放入一个 `text` 部件。协议没有 JSON 部件：每个提供商都接受以文本形式给出的工具结果，而带类型的对象无论如何都必须在提供商边界处变成文本。
* 部件未建模的任何内容——搜索命中的来源与标题、文档的文件名——都搭载在部件的 `metadata` 中。协议不定义提供商特定的结果块（启用引用的搜索结果、浏览器状态）；需要这些的生产者会把它映射到这些部件上，或作为透传内容携带。
* 把输出上传到模型提供商的工具——例如一份生成后存放在提供商文件存储中的报告——会返回句柄作为 `file` 来源，而不是重新发送字节；[相同的规则](../../basic/run-input/#provider-file-handles)与输入时一样适用，渲染该结果的消费者会把句柄视为不透明。
* 生产者收到其模型无法接受的部件时——向纯文本模型发送图像、向不接受工具结果中音频的提供商发送音频、由另一个提供商签发的文件句柄——MUST NOT 因此使运行失败。它会丢弃该部件并继续，正如[运行输入规则](../../basic/run-input/#messages)对用户内容已经说明的那样，并且它 MUST 仍然应答该调用：每个部件都被丢弃的结果以空字符串应答，因为一次未获应答的工具调用是大多数模型会直接拒绝的。
* 只能持有字符串的消费者——渲染器、存储、旧式桥接——会把部件列表渲染为其 `text` 部件按顺序拼接，并忽略其余部分。这样做是有损的，SHOULD 予以宣告，正如任何降级一样（[版本管理](../../basic/versioning/)）。
* 内容部件出现之前的对端不发送 `protocolVersion`；知道自己在与这样的对端通信的生产者，MAY 在发出结果前以同样的方式扁平化它，并且当扁平化丢弃了某个部件时 MUST 发出警告。它 MUST NOT 在被丢弃部件的位置放入占位符：降级是重塑，而不是凭空创造。

## 前端工具 {#frontend-tools}

[运行输入](../../basic/run-input/#tools)中的 `tools` 列表属于应用：Agent 提出调用，应用执行它。协议没有从消费者到生产者的运行中途通道，因此答案只能跨越运行边界——这决定了往返的形态：

* 调用前端工具的生产者 MUST NOT 应答它：不发送 `TOOL_CALL_RESULT`，也不捏造工具消息。结果应由应用产生。
* 生产者在调用未获应答的情况下结束运行。它 MUST 使用成功 outcome 或省略 outcome，并且 MUST NOT 把该运行报告为已中断——并且一旦不再有依赖该结果的事情可做，它 SHOULD 及时结束。一次运行 MAY 留下多个未获应答的前端调用；应用会一次性全部应答。
* 成功 outcome 的 `pendingToolCallIds` 按调用发起的顺序指明未获应答的调用。当一次运行留下待处理调用时，生产者 SHOULD 发送它；发送时，该列表 MUST 恰好包含该运行发起且未以 `TOOL_CALL_RESULT` 应答的工具调用。仅凭 `RUN_FINISHED` 无法说明一次运行是否给应用留下了工作：当该列表缺失或为空时，需要知道的消费者会从流中推导——推导出该运行发起且未收到结果的每一次工具调用——并且 MUST NOT 把缺失读作“没有待处理项”。在被中断的运行上，待处理调用以同样的方式推导；中断 outcome 不携带它们。
* 运行结束后，应用处置每一个未获应答的前端调用——执行它，或拒绝它，遵循其自身规则所要求的任何同意流程。要继续的线程 MUST 先应答其中每一个：下一次运行的 `messages` 携带每次调用对应的一条工具消息，以 `toolCallId` 为键——失败也是一种应答，即一条设置了 `error` 的工具消息，而用户拒绝的调用则通过说明拒绝来应答。工具消息的 `content` 是字符串或部件列表，与 [`TOOL_CALL_RESULT`](#result-content) 上完全一样：产生截图或选取文件的前端工具会用媒体部件应答，而不是对它的描述。未获应答的调用会让 Agent 停在思考中途，而带有悬空调用的历史是许多模型会直接拒绝的。放弃该线程不应答任何内容，也不违反任何规则——该规则约束的是继续，与恢复覆盖的方式相同。

这与[中断](../../basic/patterns/interrupt-resume/)是不同的往返：中断是生产者显式停下来询问，由恢复条目应答；前端工具调用则搭乘普通的消息循环，由对话历史应答。

> [!NOTE]
>
> 因前端工具调用而停止的运行是一次已完成的运行，而不是被中断的运行，也不是第三种结束方式。outcome 报告生产者对运行为何结束所知道的情况，而在这里，生产者不知道它是否在等待：前端工具往往是一种终端效果——渲染图表、导航、高亮——其结果是否会启动另一次运行，是应用的决定，由应用针对该工具的规则作出。因此生产者说出它确实知道的事——运行已完成，而这些调用未获应答——作为成功 outcome 上的细节，这样，剥离该字段的较旧消费者仍会读到一次成功运行，并像以往一样推导出待处理调用。

生产者 SHOULD 只调用已声明列表中的前端工具；命名输入未声明工具的一次调用本身并不构成协议违规——如何处理它由消费者决定。生产者自己的工具在 Agent 侧执行，从不需要声明，并通过 `TOOL_CALL_RESULT` 在流内应答。

## 消息流程 {#message-flow}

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

事件形状由[模式参考](../../schema/)定义：[`ToolCallStartEvent`](../../schema/#toolcallstartevent)、[`ToolCallArgsEvent`](../../schema/#toolcallargsevent)、[`ToolCallEndEvent`](../../schema/#toolcallendevent)、[`ToolCallChunkEvent`](../../schema/#toolcallchunkevent)、[`ToolCallResultEvent`](../../schema/#toolcallresultevent)。在对话历史中，调用以 [`AssistantMessage`](../../schema/#assistantmessage) 上的 [`ToolCall`](../../schema/#toolcall) 形式出现，结果则以 [`ToolMessage`](../../schema/#toolmessage) 形式出现，其内容是字符串或 [`ContentPart`](../../schema/#contentpart) 的列表。声明的工具是 [`RunAgentInput`](../../schema/#runagentinput) 上的 [`Tool`](../../schema/#tool) 对象。

这些部件按它们是什么来命名——`TextPart`、`ImagePart`——而不是按它们传输的方向命名，因为同一个部件既会在用户消息中进入模型，也会在工具结果中从流中输出。`ReasoningPart`、`ToolCallPart` 和 `AssistantPart` 这些名称保留给后续的次版本，届时助手消息也会携带部件；目前没有任何内容定义它们，生产者 MUST NOT 发出它们。

## 错误处理 {#error-handling}

[流式模式](../../basic/patterns/streaming/)的序列规则原样适用：继续或关闭一个未打开的调用，或重新开启一个已打开的调用，都是致命的。运行结束时仍有调用保持打开，是违规。

## 安全考量 {#security-considerations}

工具调用是协议最大的攻击面，因为它们把模型输出变成了行动。

* 参数由模型生成，MUST 被视为不可信输入：在声明了工具参数模式的情况下，依该模式进行校验；未声明时，像对待任何不可信载荷一样仔细审查；并且绝不未转义地插入 shell 命令、查询或标记中。
* 应用 SHOULD 在执行有副作用的工具调用之前获得用户同意，并且 MUST NOT 把未经用户批准的调用表示为已获批准。
* 工具结果是来自工具获取之处的数据。消费者 MUST NOT 把结果内的文本视为协议材料，或视为携带用户权威的指令。
* 命名了未声明工具的调用，SHOULD NOT 在没有像对待新工具那样进行同等审查的情况下执行。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/events/tool-calls)
