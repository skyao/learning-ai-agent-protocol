---
title: "迁移到 1.0"
linkTitle: "迁移到 1.0"
weight: 30
date: 2026-12-02
description: >
  迁移到 AG-UI 1.0 时，应用或集成按 SDK 分别有哪些变化——以及哪些不变。
---

AG-UI 1.0 是第一个有规范支撑的版本：[schema](../spec/1.0/schema/) 是唯一的事实来源，每个 SDK 的协议类型都由它生成，过去只存在于 TypeScript 客户端中的行为规则也已被[记录成文](../spec/1.0/)。变化的大部分是增量的。本页讲的是其余部分——按 SDK 划分，哪些地方你必须改动，哪些可以自行继续工作。

协议层面的变化列在规范的 [Key Changes](../spec/1.0/changelog/) 中；本页不再重复它们，而是说明每一项对你现有代码意味着什么。

## 哪些保持不变 {#what-keeps-working}

**0.x 的 Agent 可以继续与 1.0 客户端配合工作。** TypeScript 客户端带有一个始终启用的兼容边界，会转换它在传入流中遇到的已退役形态——五个 `THINKING_*` 事件会变成对应的 `REASONING_*`，遗留的 `binary` 内容部分会变成其媒体类型所指的媒体部分，历史上被接受的整字段可选 `null` 会在校验前变为缺失。每一次入站转换都会给出警告。这些兼容层（shim）及其替代方案和过期时间记录在 [`DEPRECATIONS.md`](https://github.com/ag-ui-protocol/ag-ui/blob/main/DEPRECATIONS.md) 中。它们的过期日期是暂定的——为每个 shim 编写之日起十二个月，如果 1.0 发布推迟，则重新设定——此后已退役的形态将完全停止工作。

**1.0 的 Agent 可以继续与 0.x 客户端配合工作。** 1.0 新增的一切——`RUN_FINISHED.outcome`、子代理事件、`protocolVersion`、活动事件——要么是可选的，要么是新的事件类型，而版本字段出现之前的客户端会忽略它不认识的内容。

**线上格式相同。** 基于 SSE 的 JSON 和 protobuf 绑定在分帧上没有变化。你今天发送的字段名就是 1.0 读取的字段名，本页列出的例外除外。

***

## 生产者：声明你的版本 {#producers-declare-your-version}

1.0 的生产者必须在 `RUN_STARTED` 上声明它所使用的协议版本（参见[版本管理](../spec/1.0/basic/versioning/)）。该字段在 schema 中是可选的，因为它的缺失正是识别 1.0 之前生产者的方式。这意味着，当你自己构造事件时，没有 SDK 会替你添加它。请使用 SDK 的常量，绝不要手写字符串，也绝不要从 `RunAgentInput.protocolVersion` 回显版本：声明表达的是生产者自己的版本。

**Python：** 在构造事件时传入 `protocol_version`。

```python
from ag_ui.core import PROTOCOL_VERSION, RunStartedEvent

RunStartedEvent(
    thread_id=input.thread_id,
    run_id=input.run_id,
    protocol_version=PROTOCOL_VERSION,
)
```

**TypeScript：** 在 `RUN_STARTED` 对象上设置 `protocolVersion`。

```ts
import { EventType, PROTOCOL_VERSION, type RunStartedEvent } from "@ag-ui/core";

const runStarted: RunStartedEvent = {
  type: EventType.RUN_STARTED,
  threadId: input.threadId,
  runId: input.runId,
  protocolVersion: PROTOCOL_VERSION,
};
```

**.NET：** `AGUI.Server` 在转换 `ChatResponseUpdate` 流时会为你构建 `RUN_STARTED`，该事件携带 `AGUIProtocol.Version`。无需额外添加任何内容。如果你自己发出 `RunStartedEvent`（作为某个更新项的 `RawRepresentation`），它会原样透传，因此你需要自行设置该字段：

```csharp
new RunStartedEvent
{
    ThreadId = threadId,
    RunId = runId,
    ProtocolVersion = AGUIProtocol.Version,
};
```

**中间件和代理**在透传生产者的 `RUN_STARTED` 时必须保持其 `protocolVersion` 不变。不要添加、覆盖或删除它。声明表达的是该流所使用的版本，因此转发者报告的是原始生产者的版本。只有将流转换为另一版本的层，才声明它所发出的版本。

***

## TypeScript

TypeScript SDK 的变化是三者中最大的，因为协议的行为过去就是在这里定义的。

### 省略整个可选 null 字段 {#omit-whole-optional-null-fields}

可选协议字段必须缺失，而不是 `null`，包括 `rawEvent`、`RUN_FINISHED.result` 和 `forwardedProps`。`EventEncoder` 和出站 HTTP 输入会在传输前省略这些字段。内存中的 Agent 也应发出规范形态。

对于一组固定的整字段可选 `null`，较旧的生产者仍然兼容。在校验之前，客户端会将每个字段转换为缺失字段，并在每次运行中按字段警告一次，涉及：任意事件上的 `rawEvent` 和 `subagentRunId`，`RUN_STARTED.parentRunId`、`RUN_STARTED.input`、`RUN_FINISHED.result`、`RUN_FINISHED.outcome.pendingToolCallIds`、`RUN_FINISHED.usage[]` 中的 `provider`、`reasoningTokens`、`cachedInputTokens` 和 `cacheWriteInputTokens`、`RUN_ERROR.usage`、`SUBAGENT_FINISHED.result`、`TOOL_CALL_RESULT.role`、恢复条目的 `payload`、媒体部分的 `metadata`（`image`、`audio`、`video`、`document`）、工具的 `parameters`，以及 `RunAgentInput.forwardedProps`。这适用于内存中的运行、重连、SSE 和 protobuf，包括嵌入事件中的消息和输入回显。订阅者收到的是规范化后的事件：例如，旧的 `RUN_FINISHED.result: null` 会变成缺失的结果。这是客户端的容错，而不是协议变更：生产者仍必须省略这些字段。

直接进行 schema 校验仍然是严格的，不会调用客户端的事件兼容边界。接受旧版 `RunAgentInput` 值的请求处理器必须在调用 `RunAgentInputSchema.parse` 之前在本地省略历史上被接受的可选 null：`forwardedProps`、`tools[].parameters`、`resume[].payload`，以及 `messages[].content[]` 中 image/audio/video/document 部分的 `metadata`。不要递归地从应用数据中剥离 null，也不要从已经拒绝 null 的字段中移除 null。CopilotKit 共享的 run/connect 请求解析器将此作为本地兼容例外处理；AG-UI 不暴露公开的请求规范化辅助函数。现有的 `RunAgentInput.state: null` 解析器容错仍然会产生 `undefined`。

此兼容性仅限于上面列出的字段。事件或消息的 `metadata: null` 仍然无效，其他可选 null 也一样，例如 `TEXT_MESSAGE_START.name`、`RUN_ERROR.code`、`usage[].model`、`RunAgentInput.parentRunId`，以及嵌套在消息中的 `subagentRunId: null`。必需的 JSON 载荷（如 `CUSTOM.value`）以及 state、metadata 或其他应用数据中的 null 值仍然有效并被保留。

### zod 是 `@ag-ui/core` 的可选 peer 依赖 {#zod-is-an-optional-peer-dependency-of-ag-uicore}

`@ag-ui/core` 的主入口只有类型和常量，从不加载 zod。校验器位于子路径上，导入它们需要 zod（`3.25.18` 或更新版本，或任意 `4.x`）：

```ts
// 之前
import { EventSchemas, UserMessageSchema, EventType } from "@ag-ui/core";

// 之后
import { EventType } from "@ag-ui/core";
import { EventSchemas, UserMessageSchema } from "@ag-ui/core/schemas";
```

```bash
npm install @ag-ui/core          # 仅类型——无需安装其他内容
npm install @ag-ui/core zod      # 如果你使用校验器
```

所有校验器都已迁移，包括历史别名（`EventSchemas`、`*InputPartSchema` 名称、`OptionalMetadataSchema`）和能力 schema。`@ag-ui/client` 也不再重新导出它们——它重新导出 core 的主入口，而它们不在其中。`@ag-ui/client` 自身仍然需要 zod，因为它的强制执行阶段会用它做校验。它将 zod 作为 peer 依赖（`@ag-ui/encoder` 和 `@ag-ui/proto` 也是如此），因此请同时安装 zod：

```bash
npm install @ag-ui/client zod
```

### 未知材料不再进入你的代码 {#unknown-material-no-longer-reaches-your-code}

客户端在中间件之后只有唯一的强制执行阶段，覆盖所有路径。类型无法识别的事件会被丢弃并给出警告。已知事件上的未知属性会被剥离，并给出指名其路径的警告。协议定义字段上的*格式错误*的值——本该是字符串却给了数字——会使运行失败，这一点与以往相同。

如果你曾在订阅者中读取事件上的非标准属性，那么它在订阅者看到之前就已经消失了。额外数据的正式通道是 `metadata`，它在每个事件和消息上都按键开放，且永远不会被剥离。

这同样适用于你发送的内容：`RunAgentInput` 上的未知键会在传输前被剥离。为此目的而存在的字段是 `forwardedProps`，它会将任意 JSON 原样传给 Agent。

### 1.0 中更严格的行为 {#behaviour-that-is-stricter-in-10}

客户端过去执行较宽松、或只在一条路径上执行的两条规则，现在在所有地方生效。每一条都会把原本静默成功的事情变成失败的运行。

**推理的开启/关闭纪律会被校验。** `REASONING_MESSAGE_CONTENT` 或 `REASONING_MESSAGE_END` 指向一条从未开启的消息、推理区间未开启就被关闭、以及运行结束时仍有区间或消息处于打开状态，都会使运行失败。孤立片段和重复开启在 1.0 之前对 `THINKING_*` 就会被拒绝；在 `RUN_FINISHED` 时仍有区间或消息未关闭导致运行失败是新行为，与文本消息和工具调用的既有行为一致。区间和推理消息是独立的命名空间——与 `THINKING_*` 不同，推理消息不必位于某个区间内，而 `REASONING_START` 的 id 也不会开启一条推理消息。

**强制执行保证在所有路径上成立。** 未知材料被剥离*并*给出警告，已知字段的格式错误值则是致命的——现在在安装中间件时、以及通过 protobuf 绑定时也是如此，而不仅是普通 SSE 路径。过去在这些路径上静默消失的材料——例如中间件链中展开的某个分块上的未识别属性、穿过 protobuf 解码器的未知消息角色或补丁操作——现在会一路传到强制执行阶段，并在被丢弃的位置被报告。

**`RUN_ERROR` 保持不变，这是有意为之。** 生产者发送的 `RUN_ERROR` 是格式良好的流——Agent 诚实地报告其运行失败并不构成协议违规——因此客户端会接受它：事件被投递给 `onRunErrorEvent`，流继续，`runAgent()` 正常 resolve，与 0.x 完全一致。`RUN_ERROR` 之后的 `RUN_STARTED` 会在同一流中开始新的运行，该运行产生的一切都会被应用。如果你需要在运行报告自身失败时得到一个被拒绝的 promise，请从你自己的 `onRunErrorEvent` 订阅者中抛出；客户端不会替你做这件事。

### 从公开 API 中退役 {#retired-from-the-public-api}

* 五个 `THINKING_*` 事件——枚举成员、类型、schema、工厂函数。请发出 `REASONING_*`；传入的 `THINKING_*` 流仍会由上述边界转换。
* `BinaryInputContent`（`{ type: "binary" }`）。请使用带 `source` 的媒体部分——`image`、`audio`、`video`、`document`。传入的遗留部分仍会被转换。
* `@ag-ui/client` 中的 `stripUnknown` 和 `StripResult`。它们是强制执行阶段的内部实现。

### 重命名与类型变更 {#renames-and-type-changes}

* `SubAgentInfo` → `SubagentInfo`，以及 `AgentCapabilities` 上的 `multiAgent.subAgents` → `subagents`。线上键随之变化，且没有别名：仍然携带 `subAgents` 的声明会将该键视为未知。协议在各处都将该词拼写为一个单词（`subagentRunId`）。
* 在 TypeScript 类型上，`RunAgentInput.tools` 和 `.context` 是非可选的。线上缺失仍表示空；SDK 将其呈现为 `[]`，因此下游无需再做收窄。
* `AbstractAgent.maxVersion` 已弃用，改用 `maxProtocolVersion`。对旧名称的覆盖仍然有效，并且每个进程警告一次。
* 内容部分按其本身命名，而不是按方向命名：`InputContent` → `ContentPart`，`TextInputContent` → `TextPart`，`ImageInputContent` → `ImagePart`（audio、video、document 同理），`InputContentSource` → `PartSource`，`InputContentDataSource` → `DataSource`，`InputContentUrlSource` → `UrlSource`，并带有匹配的 `...Schema` 校验器。旧名称作为相同类型和校验器的弃用别名导出，因此不会有任何东西被破坏；线上的 `type` 值不变。
* `PartSource` 有第三个分支 `FileSource`（`type: "file"`）：模型提供方为已上传到它的字节签发的一个句柄。对 `source.type` 做穷举 switch 的代码需要为它增加一个分支。绝不要将其 `value` 当作 URL；如果你的 Agent 无法将该句柄交给它的提供方，就像处理模型无法接受的部分一样，跳过该部分并给出警告。
* `ToolMessage.content` 和 `ToolCallResultEvent.content` 是 `string | ContentPart[]`，与 `UserMessage.content` 一直以来的类型相同。把工具结果直接传入字符串位置的代码需要先做收窄；`@ag-ui/core` 的 `contentToText()` 会返回拼接后的文本部分，`contentHasMedia()` 则说明这种展平是否会丢失内容。遗留的 `ActionExecutionResult` 桥接会以这种方式展平并给出警告。
* 每个内容部分都有一个可选的 `id`，`TextPart` 具有媒体部分早已有的可选 `metadata`。
* 能力上的 `execution.maxIterations` 和 `maxExecutionTime` 会按 JavaScript 安全范围内的非负整数进行校验。

### 新增内容，值得了解 {#new-and-worth-knowing}

客户端会在每个 `RunAgentInput` 上声明 `protocolVersion: "1.0"`，并在 `RUN_STARTED` 上读取生产者的回应，当生产者使用的版本更新或无法解释时给出警告。将 `maxProtocolVersion` 固定为低于此客户端包自身版本的值会省略该字段，以照顾解析器会拒绝未知成员的对方。

Protobuf 解码会合并单值消息字段的重复出现，包括嵌套消息、元数据和运行输入。后面的标量值胜出，重复列表项按顺序追加，缺失字段保留其先前的值。TypeScript 和 .NET 遵循相同的 protobuf 合并规则。

***

## Python

Python SDK 是生产者侧的：它定义 Agent 发出内容的形态。变化较窄，但其中一项会影响任何解析其输出的人。

### 缺失字段被省略，绝不为 `null` {#absent-fields-are-omitted-never-null}

没有值的字段会从 JSON 中省略，而不是写成 `null`。这在 1.0 之前、`ag-ui-protocol` 0.1.20 中就已发布，因此只有当你从更早的版本迁移时它才是一个迁移步骤——但它是最有可能影响任何解析 Agent 输出之代码的变化。使用 `if payload["parentMessageId"] is None` 或类似写法的读取方需要改为 `"parentMessageId" not in payload`。*作为值*的 `null`——元数据键下、状态快照内、JSON Patch 的 `add: null`——会被原样保留；只有代表整个缺失字段的 `null` 才会消失。

### 生成的模型取代手写模型 {#generated-models-replace-the-hand-written-ones}

`ag_ui.core` 保留它导出的每个名称，除了下面退役和重命名的那些，现在从生成的源码重新导出，构造方式不变：蛇形命名（snake\_case）关键字参数，线上使用别名。有三处行为不同：

* 单值字面量（`type`、固定的 `role`）会默认为其唯一合法值；你不再需要显式写出它们。
* 带 schema 默认值的字段（文本消息上的 `role`、补丁上的 `replace`）在缺失时解析为 `None`，而不是物化的默认值。
* JSON Patch 操作会解析为类型化操作模型。线上形式完全相同。

校验仍然和以前一样宽容：未知键被保留，pydantic 的默认强制转换生效。严格的契约是规范的[测试夹具语料库](../spec/1.0/schema-files/)，而不是 SDK 模型。

### 将 JSON Patch 条目作为对象读取 {#read-json-patch-entries-as-objects}

`StateDeltaEvent.delta` 和 `ActivityDeltaEvent.patch` 中的条目是类型化操作模型，即使你用字典构造事件也是如此。请将 `patch["path"]` 和 `patch.get("op")` 之类的字典读取替换为 `patch.path` 和 `patch.op`。通过线上发送的 JSON 不变。

如果某个补丁库或其他现有代码需要字典，请用 `model_dump(by_alias=True)` 转换每个操作。保持启用别名可以保留 move 和 copy 操作上的 `from` 等线上键。

```python
from ag_ui.core import StateDeltaEvent

event = StateDeltaEvent(delta=[{"op": "replace", "path": "/count", "value": 1}])
operation = event.delta[0]
assert operation.path == "/count"  # 之前：event.delta[0]["path"]
assert operation.op == "replace"  # 之前：event.delta[0].get("op")

patches = [operation.model_dump(by_alias=True) for operation in event.delta]
assert patches == [{"op": "replace", "path": "/count", "value": 1}]
```

同时支持旧版 SDK 字典和 1.0 模型的适配器可以保持字典条目不变，仅当条目是模型时才调用 `model_dump(by_alias=True)`。

### 已退役 {#retired}

* `ag_ui.core`、`ag_ui.core.types` 和 `ag_ui.core.events` 中的 `MetadataMixin`。生成的协议模型已携带其元数据字段，因此这个独立辅助类不再导出。请移除该导入；对于继承了它的自定义模型，请继承 `ag_ui.core.types` 中的 `ConfiguredBaseModel` 并声明 `metadata: Optional[Metadata] = None`，同时从 `typing` 导入 `Optional`、从 `ag_ui.core` 导入 `Metadata`。
* `THINKING_*` 事件。请发出 `REASONING_*`。没有生产者侧的 shim；TypeScript 客户端会在它那一侧转换旧流。
* 作为*部分*的 `BinaryInputContent`：`ContentPart` 没有 `binary` 成员，携带它的消息会在 `RunAgentInput` 校验时被拒绝。该类本身在一个发布周期内仍可从 `ag_ui.core` 导入（参见 `DEPRECATIONS.md`），因此针对 0.x 编写的适配器仍然可以导入，其遗留分支只是永远不会运行；SDK 永远不会构造它。请使用媒体部分。

### 已重命名 {#renamed}

* `SubAgentInfo` → `SubagentInfo`；`MultiAgentCapabilities.sub_agents` → `subagents`（线上键 `subagents`）。`SubAgentInfo` 在一个发布周期内仍作为同一类的别名导出；旧字段和线上键则不再保留。
* `ExecutionCapabilities.max_iterations` 和 `max_execution_time` 现在会拒绝负值。
* 内容部分按其本身命名，而不是按方向命名：`InputContent` → `ContentPart`，`TextInputContent` → `TextPart`，`ImageInputContent` → `ImagePart`（audio、video、document 同理），`InputContentSource` → `PartSource`，`InputContentDataSource` → `DataSource`，`InputContentUrlSource` → `UrlSource`。旧名称仍从 `ag_ui.core` 作为相同类的别名导出。
* `PartSource` 有第三个分支 `FileSource`（`type="file"`）：模型提供方为已上传到它的字节签发的一个句柄。基于源类分支的代码需要为它增加一个分支。绝不要将其 `value` 当作 URL；如果你的 Agent 无法将该句柄交给它的提供方，就像处理模型无法接受的部分一样，跳过该部分并给出警告。
* `ToolMessage.content` 和 `ToolCallResultEvent.content` 是 `Union[str, List[ContentPart]]`，与 `UserMessage.content` 一直以来的类型相同。把工具结果当作 `str` 处理的代码需要先做收窄。每个部分都有一个可选的 `id`，`TextPart` 具有媒体部分早已有的可选 `metadata`。

***

## .NET

.NET SDK 的跨度最大，因为它是最后一个仍在手写协议类型的 SDK，而且它获得了另外两个 SDK 已有的特性。

### 生成的模型取代约 60 个手写类 {#generated-models-replace-60-hand-written-classes}

消费者看到的外表与从前相同，减去 schema 退役的内容：相同的 sealed 类、相同的 `[JsonPropertyName]` 线上名称、缺失成员在写入时省略。.NET 对未识别材料的宽容度不变——未知属性会被跳过，正如 `System.Text.Json` 一直以来的行为——因此不要期待并不存在的严格性。

有一处行为比以前更宽容：SDK 没有对应模型的某种事件*类型*现在会被两个流读取器跳过并给出追踪警告，而不是结束流。单独解码单个未知事件时仍会抛出 `AGUIUnknownEventTypeException`。

### 子代理 {#subagents}

`SUBAGENT_STARTED`、`SUBAGENT_FINISHED` 和 `SUBAGENT_ERROR` 具有模型、JSON 处理和 protobuf 映射器。`SubagentRunId` 是可携带归属信息的事件上的属性——不在基础事件上——因此按事件类型做 switch 的消费者需从具体类型读取它。[子代理规则](../spec/1.0/events/subagents/)规定了消费者必须如何处理它。

### 已退役 {#retired-1}

* `AGUIBinaryInputContent`、其类型常量及其转换器分支。跨越 Microsoft.Extensions.AI 边界的 `DataContent` 或 `UriContent` 会变成其媒体类型所指的媒体部分，文件名放在该部分的元数据中。.NET 没有中间件层，也没有任何东西会转换传入的遗留部分：`{ "type": "binary" }` 部分是一个未知判别符，转换器会抛出 `JsonException`，导致整条消息的反序列化失败——以及携带它的快照或运行输入的反序列化失败。仍在发出遗留部分的生产者必须先升级，1.0 的 .NET 消费者才能读取它。

### 重命名与类型变更 {#renames-and-type-changes-1}

* `SubAgentInfo` → `SubagentInfo`；`MultiAgentCapabilities.SubAgents` → `Subagents`（线上键 `subagents`）。没有别名；旧键会被跳过。
* `AgentCapabilities.Custom` 和 `IdentityCapabilities.Metadata` 是 `JsonElement?` 而不是 `IDictionary<string, object?>?`。请使用 `JsonSerializer.SerializeToElement(...)` 构建它们。
* `ExecutionCapabilities.MaxIterations` 和 `MaxExecutionTime` 是 `long?` 而不是 `int?`。
* `Tool.Parameters` 和 `RunAgentInput.ForwardedProperties`（线上键 `forwardedProps`）是可空的 `JsonElement?`，如 schema 所述；消息的 `Id` 是始终写入的非空字符串。
* `AGUIUserContent` → `AGUIContent`：字符串或部分的联合不再只属于用户消息。`AGUIToolMessage.Content` 和 `ToolCallResultEvent.Content` 是 `AGUIContent` 而不是 `string`；字符串仍可隐式赋值，读回时使用 `Content.Value as string` 或遍历其部分。部分类保留其 `AGUI...InputContent` 名称，尽管 schema 已将它们重命名为 `...Part`。每个部分都有一个可选的 `Id`，`AGUITextInputContent` 具有媒体部分早已有的可选 `Metadata`。
* `AGUIInputContentSource` 有第三个子类 `AGUIInputContentFileSource`（`type: "file"`，常量 `AGUIInputContentSourceTypes.File`）：模型提供方为已上传到它的字节签发的一个句柄，带有可选的 `Provider` 和 `MimeType`。对源层次结构做 `switch` 的代码需要为它增加一个分支。绝不要将其 `Value` 当作 URL；如果你的 Agent 无法将该句柄交给它的提供方，就像处理模型无法接受的部分一样，跳过该部分并给出警告。

### AOT

在提前编译（ahead-of-time compilation）下，源生成的序列化器上下文是唯一的解析器。工具结果按其运行时类型序列化，上下文未注册的类型的结果会抛出 `NotSupportedException`。`int` 在 1.0 中被显式注册——它此前只是偶然存在。

***

## 下一步该看什么 {#where-to-look-next}

* [Key Changes](../spec/1.0/changelog/) 页面，了解协议层面的差异，并附有指向规范的链接。
* [Capabilities](../spec/1.0/basic/capabilities/)，了解一项声明在被规范之后现在要求什么。
* [版本管理与兼容性](../spec/1.0/basic/versioning/)，了解 1.0 的对等方如何与旧版本通信。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/migrating-to-1-0)
