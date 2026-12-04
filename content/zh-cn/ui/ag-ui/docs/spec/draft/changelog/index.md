---
title: "关键变更"
linkTitle: "关键变更"
weight: 20
date: 2026-12-02
description: >
  草案相对于 1.0 改动了什么，以及 1.0 相对于 0.x 系列改动了什么——草案。
---

> [!WARNING]
>
> **草案。** 这是下一个 AG-UI 版本（1.1）的工作草案。它仍可能变化，
> 目前还没有任何 SDK 实现它。当前发布版本是
> [1.0](../../1.0/)；草案改动了什么，见[关键变更](./)。

本页先列出草案相对于 [1.0](../../1.0/) 的改动，然后列出 1.0 相对于协议 0.x 系列所做的行为变更，面向熟悉更早版本、只想要差异而非通读全文的审阅者。它是信息性的：所链接的页面才是规范。

## 1.1 中的变更 {#changes-in-11}

自 1.0 以来的变更在此累积。每个条目都会链接做出该变更的 pull request 及其所改变的章节；该章节本身带有“1.1 新增”徽标，因此可以从两端找到一项变更。

1.1 是次要版本，因此它只做新增：按照[版本管理规则](../basic/versioning/)，下面每个条目 MUST 对 1.0 对端是安全的。

若要查看完整的文本差异，请在[仓库](https://github.com/ag-ui-protocol/ag-ui)的检出目录中运行
`git diff --no-index docs/spec/1.0 docs/spec/draft`。

### 主要变更 {#major-changes}

暂无。

### 次要变更 {#minor-changes}

1. **`encryptedValueType`。** 每个携带 `encryptedValue` 的地方——
   `REASONING_ENCRYPTED_VALUE` 事件、消息和工具调用——也都可以携带生产者对该值属于何种产物的命名，这样重放历史的生产者就能恢复正确的提供商块（比如 Anthropic 的 thinking 签名或 `redacted_thinking` 块）。值由生产者定义；消费者随值一起存储并返回该类型，且从不读取它。它是可选的，因此 1.0 对端会带着警告将其剥离，运行继续
   （[推理](../events/reasoning/#encryptedvaluetype)，
   [#2888](https://github.com/ag-ui-protocol/ag-ui/pull/2888)）。

2. **流式工具结果可以表明失败。** `TOOL_CALL_RESULT` 携带 `ToolMessage` 早已具备的可选 `error`，这样消费者就能在运行仍在流式传输时把失败的调用显示为失败，而不必等待 `MESSAGES_SNAPSHOT`。字符串会把该工具调用标记为失败——生产者 MUST NOT 发送空字符串，而收到空字符串的消费者仍会读取为失败——消费者会把它复制到该事件创建的工具消息上；`error` 缺失并不证明成功。后续快照会重述同一个 `error`，除非它纠正了结果。`content` 仍应告诉模型发生了什么，因为丢弃该字段的对端只保留 `content` 所说的内容。它是可选的，因此遵循自身处理模型的 1.0 对端会将其剥离，运行继续——在 JSON 线格式上会发出警告，在 protobuf 上则静默进行；宽松的对端可以保留它，也可以在不发出警告的情况下丢弃它
   （[工具调用](../events/tool-calls/#error)，
   [#3232](https://github.com/ag-ui-protocol/ag-ui/pull/3232)）。

### 模式变更 {#schema-changes}

1. 可选的 `encryptedValueType`（字符串）出现在 `ReasoningEncryptedValueEvent`
   上、每个携带 `encryptedValue` 的消息类型上，以及 `ToolCall` 上。
   Protobuf 为 `Message`、`ReasoningEncryptedValueEvent` 和 `ToolCall`
   追加 `encrypted_value_type`；没有现有字段编号发生变化
   （[#2888](https://github.com/ag-ui-protocol/ag-ui/pull/2888)）。

2. 可选的 `error`（字符串）出现在 `ToolCallResultEvent` 上。Protobuf
   为 `ToolCallResultEvent` 追加 `error`；没有现有字段编号发生变化。
   `ToolMessage.error` 保持不变
   （[#3232](https://github.com/ag-ui-protocol/ag-ui/pull/3232)）。

## 1.0 中的变更 {#changes-in-10}

### 主要变更 {#major-changes-1}

1. **规范本身已经存在。** 0.x 定义了形态；行为则存在于
   TypeScript 客户端中。这些页面上的规则——顺序、未知与格式错误的区分、
   警告、归属——现在都是规范性的，以
   [BCP 14](https://datatracker.ietf.org/doc/html/bcp14) 语言书写，其中
   [模式](../schema/)对结构具有权威性，而本文档对行为具有权威性。

2. **运行会报告其结束方式。** `RUN_FINISHED` 携带一个可选的
   `outcome`：缺省或 success 表示成功，interrupt 结果携带该运行正在等待的内容，而
   [取消结果](../events/lifecycle/#cancelled-runs)标记一个在完成之前被有意停止的运行。随之而来的是 `Interrupt`、
   [运行输入](../basic/run-input/)上的恢复条目，以及
   [中断–恢复模式](../basic/patterns/interrupt-resume/)。
   在 outcome 出现之前编写的每个生产者都已经符合规范。

3. **子代理。** 被委派的工作通过 `subagentRunId` 归属到能够携带它的那些事件上，
   并可选地由 `SUBAGENT_STARTED` 宣告、由 `SUBAGENT_FINISHED` 或 `SUBAGENT_ERROR` 关闭，同时遵循
   [关于所有权、嵌套、并行与终止的规则](../events/subagents/)。

4. **推理取代思考。** 0.x 的 `THINKING_*` 事件被弃用，
   改用[推理家族](../events/reasoning/)：跨度、
   通过 `messageId` 匹配的流式推理消息，以及
   用于由消费者存储并原样返回、不予读取的提供商产物的 `REASONING_ENCRYPTED_VALUE`。被弃用的形态在
   [兼容性边界](../basic/versioning/#retired-shapes)处被转换，而不是被丢弃。

5. **活动事件。** `ACTIVITY_SNAPSHOT` 和 `ACTIVITY_DELTA` 以消息的形式携带
   [结构化进度](../events/activity/)，
   其内容是一个对象，并通过 JSON Patch 修订。

6. **未知与格式错误的区分，成为规范。** 无法识别的事件、字段和
   联合成员会一直保留到强制执行阶段，该阶段会丢弃未知事件并剥离未知成员，同时发出警告；而格式错误的已知
   值则是致命的。在转换器获得机会之前，不会移除任何内容，并且两种传输都汇入同一条
   [处理管线](../basic/processing/)，该文档还说明了
   管线对分块字段唯一获准的收窄。

7. **分块形式有规则。** 第一个分块 MUST 携带开启所需的内容
   （文本的 `messageId` 和角色语义，工具调用的 `toolCallId` 和
   `toolCallName`）；后续分块 MAY 省略它们；延续分块若以冲突的值
   重复某个开启字段，则是致命的
   （[流式模式](../basic/patterns/streaming/)）。

8. **二进制线格式。** [HTTP + Protobuf 绑定](../basic/transports/http-protobuf/)
   已被规定——通过媒体类型协商、4 字节长度前缀帧、
   由同一模式生成，并通过共享字节语料固定跨实现的一致性。

9. **能力进入模式。** SDK 曾以三份手写副本携带的 `AgentCapabilities` 声明，
   现在只在模式中定义一次，并为每个 SDK 生成。其语义已被明确：
   省略意味着未声明，声明是信息性的，流具有权威性，而检索被有意留给实现
   （[能力](../basic/capabilities/)）。子代理列表
   拼写为 `subagents`，与 `subagentRunId` 匹配；早期的 `subAgents`
   键不会被读取。

10. **工具结果携带内容部件。** `TOOL_CALL_RESULT.content` 及其所创建的工具消息
    接受一个字符串，或一个与用户消息所携带部件相同的有序列表，
    因此工具可以返回文档、图像或搜索结果，而无需将其编码为字符串
    （[工具调用](../events/tool-calls/#result-content)）。为此，
    这些部件被重命名——`InputContent` → `ContentPart`、`TextInputContent` →
    `TextPart`、`ImageInputContent` → `ImagePart` 等等，`InputContentSource`
    → `PartSource`，以及 `DataSource` 和 `UrlSource`——因为一个按方向命名的部件，
    在它反向传输的那一刻就名不副实了。线格式没有变化：每个 `type` 值都相同，
    只有定义名称和锚点移动，并且 SDK 将旧名称保留为别名。每个部件都获得
    一个可选的 `id`，文本部件获得媒体部件早已具备的 `metadata`。
    `ReasoningPart`、`ToolCallPart` 和 `AssistantPart` 保留给助手消息也
    携带部件的那个版本。

### 次要变更 {#minor-changes-1}

1. 运行输入上的 `tools` 和 `context` 是可选的：缺失与空表示相同含义
   （[运行输入](../basic/run-input/)）。
2. 元数据合并语义成为规范：按 key、最后写入胜出、不递归、按家族设定
   合并目标；`ag-ui` 键被保留
   （[元数据](../basic/metadata/)）。
3. 缺失就是缺失：可选字段会被省略，绝不使用 `null`
   （[事件模型](../basic/#absent-means-absent)）。
4. `RUN_FINISHED` 和 `RUN_ERROR` MAY 携带按提供商的 token 用量，统一
   核算：输入和输出计数是总量，缓存 token 和推理 token 是其中的一部分，
   缓存读取与缓存写入分别报告，并且用量遵循运行边界——子代理的调用计入，
   子运行和恢复运行的调用不计入
   （[运行与步骤](../events/lifecycle/#token-usage)）。
5. 因前端工具调用而停止的运行以成功结束，绝不会以中断结束，并且成功结果 MAY
   在 `pendingToolCallIds` 中列出它未回答的调用
   （[工具调用](../events/tool-calls/#frontend-tools)）。
6. 输入消息 MAY 携带多模态内容部件（文本、图像、音频、视频、文档），
   可通过 URL、内联数据或提供商文件句柄提供——`file` 源是 1.0 新增的，
   用于已上传到模型提供商的字节（[运行输入](../basic/run-input/#provider-file-handles)）。
7. `TOOL_CALL_RESULT` 本身是一条消息，不会重新开启它所回答的调用
   （[工具调用](../events/tool-calls/)）。
8. `RUN_FINISHED` 之后迟到的 `RUN_ERROR` 被允许，用于报告在成功已报告之后
   才浮现的失败（[运行与步骤](../events/lifecycle/)）。
9. 消费者会把它拒绝的流与报告自身失败的运行区分开，并且“将该运行视为
   失败”已被定义：将其呈现出来，绝不报告成功，API 形态留给实现
   （[运行与步骤](../events/lifecycle/#error-handling)）。
10. 协议版本带内传输：消费者在 `RunAgentInput.protocolVersion` 上声明自己的版本，
    生产者在 `RUN_STARTED.protocolVersion` 上以自己的版本作答，而缺失则标识一个版本化之前的对端
    （[版本管理](../basic/versioning/#version-negotiation)）。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/changelog)
