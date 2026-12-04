---
title: "子代理"
linkTitle: "子代理"
weight: 110
date: 2026-12-02
description: >
  将一次运行的输出归属到产生它的子代理。
---

许多 Agent 框架允许 Agent 将工作委派给子 Agent——主管分派研究任务、工具即 Agent（agents-as-tools）模式中一次工具调用*就是*一个嵌套 Agent，或者规划器并行分派子任务。

对前端而言，这一切都以单个事件流的形式到达。没有额外信息，就无法分辨哪条消息是由哪个子代理产生的，于是三个并发的研究者会渲染成一堵无法区分的文字墙。

AG-UI 的子代理支持恰好解决这个问题，且仅此而已：它**将每个事件归属**到产生它的子代理，并报告子代理何时开始和停止。它不负责编排、调度或定义子代理——那完全由框架负责。

## `subagentRunId` 标识的是一次调用，而不是一个定义 {#subagentrunid-identifies-an-invocation-not-a-definition}

这是最重要、也最容易弄错的一点。

`subagentRunId` 是子代理**某一次调用的不透明句柄**。将同一个子代理运行两次，你会得到两个不同的值。它不是可复用子代理定义的稳定标识符，也不是名称。

与顶层运行的对称性可以使这一区别更清晰：

| 顶层 | 子代理 |
| - | - |
| `agentId` — 一个已配置、可复用的 Agent | 子代理的 `name` — 一个可复用的子代理类型 |
| `runId` — 一次调用的生命周期 | `subagentRunId` — 一次嵌套调用的生命周期 |

因此：

* **应该**按 `subagentRunId` 来索引瞬态 UI 状态——可折叠分组、加载指示器、进度行。
* **不要**按 `subagentRunId` 持久化任何东西，并期望它在后续运行中有意义；也不要将同一子代理的两次调用视为共享同一个值。当你想表达“这是哪种类型的子代理”时，请使用 `name`。
* **一个例外**：以 `outcome: { type: "suspended" }` 结束的子代理**可以**在恢复运行时复用其 id。能够将恢复的工作与挂起的调用关联起来的生产者应当这样做，而客户端必须将稍后的 `SubagentStarted` 视为一次延续（等待中 → 运行中），绝不可视为重复。无法关联的生产者会铸造一个新 id——此时客户端的等待状态会通过它所应答的中断 id 来消解，而不是通过 id 复用（参见 [挂起](#suspension)）。

> [!NOTE]
>
> 在预发布构建中，该字段曾被称为 `subagentId`。由于旧名称暗示这是一个可复用定义，它已被重命名。如果你使用的 `canary` 构建仍在使用 `subagentId`，其值的含义相同——只是名称变了。

## 生命周期事件 {#lifecycle-events}

三个事件括起子代理的活动。

```mermaid
sequenceDiagram
    participant Agent
    participant Client

    Note over Agent,Client: 子代理开始
    Agent->>Client: SubagentStarted

    Note over Agent,Client: 归属输出
    Agent->>Client: TextMessageStart / Content / End
    Agent->>Client: ToolCallStart / Args / End

    Note over Agent,Client: 子代理结束
    alt 成功
        Agent->>Client: SubagentFinished
    else 失败
        Agent->>Client: SubagentError
    end
```

### SubagentStarted

宣告一次新的子代理调用，并给它一个 UI 可以显示的名称。

| 属性 | 说明 |
| - | - |
| `subagentRunId` | 本次调用的不透明 id。必填 |
| `name` | 子代理声明的类型或名称，用于显示。必填 |
| `description` | 可选的人类可读描述 |
| `parentSubagentRunId` | 可选——当子代理嵌套时，表示外层子代理 |
| `parentToolCallId` | 可选——产生此子代理的工具调用 |
| `parentMessageId` | 可选——持有该工具调用的消息 |

`parentToolCallId` 和 `parentMessageId` 是为工具即 Agent 模式而存在的。它们让客户端可以将子代理与创建它的调用关联起来——例如在工具调用卡片内部渲染子代理的输出——而无需检查 `rawEvent`。

### SubagentFinished

结束本次运行中子代理调用的流片段。

| 属性 | 说明 |
| - | - |
| `subagentRunId` | 与 `SubagentStarted` 中的 id 一致。必填 |
| `result` | 可选的完成 payload，对应 `RunFinished.result` |
| `outcome` | 可选的有类型结果，对应 `RunFinished.outcome`：`{ type: "success" }` 或 `{ type: "suspended", interruptIds?: [...] }`。省略表示成功 |

#### 挂起 {#suspension}

子代理可以在任务中途暂停，等待外部输入——比如在其内部发起的人工批准。此时运行会以中断结果结束（参见 [中断](../interrupts/)），并且由于每个已启动的子代理都会在 `RunFinished` 之前关闭，暂停的子代理仍会发出 `SubagentFinished`——但带有 `outcome: { type: "suspended" }`，因此 UI 可以渲染“等待中”而不是“已完成”。`interruptIds` 命名了此子代理直接拥有的运行级中断（每个这样的 `Interrupt` 也携带指回的 `subagentRunId`）；对于因*后代*中断而挂起的祖先，它可能为空或被省略。

挂起是 `subagentRunId` 可以有意跨越多次运行的一种情况——且两侧承担不同的义务：

* **客户端必须接受**后续运行中复用某个挂起调用 id 的 `SubagentStarted`，并将其视为一次*延续*——将现有分组从等待中转回运行中，绝不可渲染重复项。
* **生产者应尽可能复用 id**，只要它们能将恢复的工作与挂起的调用关联起来。LangGraph 集成就是这样做的：它的 id 派生自检查点任务标识，该标识在暂停后仍然保留。复用正是客户端能够无缝延续分组的原因。
* **无法关联的生产者会铸造新 id**，这也是有效的。客户端的等待状态不会悬空：挂起结果的 `interruptIds` 以及客户端自己发送的恢复条目会标识哪些批准已被应答，因此即使旧 id 下没有延续到来，等待徽标也会据此消解。

### SubagentError

将子代理调用标记为失败。

| 属性 | 说明 |
| - | - |
| `subagentRunId` | 与 `SubagentStarted` 中的 id 一致。必填 |
| `message` | 人类可读的错误消息。必填 |
| `code` | 可选的错误码 |

## 归属 {#attribution}

除生命周期事件之外，大多数事件都可以携带一个可选的 `subagentRunId`，表明是谁产生了它们。

没有 `subagentRunId` 的事件属于父 Agent。归属是增量式的：一个从不设置该字段的流的行为与子代理出现之前完全相同。

归属也可以独立成立。生产者可以给事件打标记，而从不发出 `SubagentStarted` / `SubagentFinished`——这足以让 UI 按生产者对输出分组，而无需承诺报告生命周期。客户端必须接受一个从未被宣告过的标识符；参见 [客户端强制执行的规则](#rules-clients-enforce)。

**可以携带归属的事件：** 文本消息家族、工具调用家族、活动事件、推理家族、步骤事件、状态事件，以及 `Raw`/`Custom`。

**不能携带的事件：** `RunStarted`、`RunFinished`、`RunError`——它们描述整个运行——以及 `MessagesSnapshot`，它改为按消息携带归属，因为一份快照会混合来自多个生产者的消息。

### 归属是来源信息，而不是所有权 {#attribution-is-provenance-not-ownership}

这一区别在状态事件上最为重要，因此值得明确说明。

`StateSnapshot` 和 `StateDelta` 是可归属的。对它们的归属记录了**是哪个子代理产生了该更新**——并不意味着该子代理拥有自己的状态。AG-UI 状态是运行作用域的：整个运行只有一个状态文档，带归属的快照或增量仍然会应用到那一个文档上。该标记是可以呈现的来源信息（“研究者更新了共享暂存区”），而不是独立的作用域。

这正是归属在其他独立事件上所承载的含义。没有人会将带归属的 `Custom` 事件理解为子代理拥有私有的自定义事件，状态也是如此。

> [!WARNING]
>
> 不存在按子代理的状态这种东西。如果你给一个快照附加归属，并期望父级的状态保持不变，它不会——该快照会像任何快照一样替换运行的状态。如果你需要将各子代理的数据分开保存，请在运行状态内使用不同的键。

请注意，生产者从来没有*义务*为状态附加归属。有些生产者并不这样做：例如 LangGraph 集成在子代理活动期间不发出状态，因为它的状态是一个共享文档，而委派过程中的快照会携带不完整的视图。这是生产者侧的合理选择，而不是协议要求。

### 归属会转移到消息上 {#attribution-transfers-to-messages}

当带归属的事件创建一条消息时，`subagentRunId` 会转移到该消息上。这使得渲染层可以按子代理对对话分组，而无需重放事件流——消息本身携带其来源，并在多轮对话和快照之间保持这一信息。

### 工具结果携带自己的归属 {#tool-results-carry-their-own-attribution}

`ToolCallResult` 的归属独立于它所应答的调用，这是有意为之而非疏漏：*执行*工具调用的一方可能与*请求*它的子代理不同。前端执行的工具，或代表子代理运行调用的主管，都会产生一个所有者并非调用者的结果。继承调用者的归属会错误地报告这些情况，因此每个结果都声明自己的归属。

## 嵌套与并发 {#nesting-and-concurrency}

子代理可以嵌套。`SubagentStarted` 上的 `parentSubagentRunId` 将一个子代理链接到它的外层子代理；没有父链接的子代理直接属于本次运行。

子代理还会**并发**运行，而正是这种情况区分了可用的实现与看似合理的实现。当三个子代理同时流式输出时，它们的事件交错在一起，归属是唯一能区分它们的东西。具体而言：

* 两个子代理可能同时拥有打开的文本消息。客户端必须独立跟踪每一条，而不是假定同一时间只有一条打开的消息。
* 子代理的 `SubagentFinished` 只关闭该子代理自己的打开流，绝不会关闭兄弟或父级的流。
* 父级可能先于其子级完成。因此 `parentSubagentRunId` 可能指向一个已经完成的子代理，这是有效的。

### 并发与分块简写 {#concurrency-and-the-chunk-shorthand}

`TextMessageChunk` / `ToolCallChunk` / `ReasoningMessageChunk` 事件是一种简写：客户端自行合成 START/CONTENT/END 边界，而省略 id 的分块意味着“与前一个相同”。在并发场景下，“前一个”只在**每个子代理内部**有意义——因此该简写会在发送子代理自己的流内解析它，而不是跨整个运行解析。

实际的后果是生产者需要遵守的一条规则：一个既不带 id 也不带 `subagentRunId` 的分块，如果有父级的同类打开流，则解析到父级的打开流——未打标记即表示父级——否则解析到该类型唯一的打开流。当多个子代理的流都可能声称拥有它时，就没有可供解析的依据，客户端会拒绝它而不是猜测。**并发流式输出时，请为每个分块附加归属**，或重复 id。

## 客户端强制执行的规则 {#rules-clients-enforce}

以下每条规则都*以相关事件存在为前提*。仅归属本身就是子代理支持的一种完整、有效的用法，因此这里没有任何内容要求流必须发送生命周期事件。

* `SubagentFinished` 和 `SubagentError` 命名一个当前活动的子代理，且同一子代理在一次运行中不会被启动两次。生命周期事件携带其 schema 必需字段（三者皆需 `subagentRunId`，`SubagentStarted` 需 `name`，`SubagentError` 需 `message`）——即使是绕过线级 schema 校验的进程内生产者，客户端也会强制执行这一点。
* 延续和关闭事件与其实体创建时所属的所有者一致。由一个子代理打开的文本消息不能由另一个子代理延续。
* 所有权也通过重放历史来确立：`MessagesSnapshot` 中的一条消息（以及它携带的每个工具调用）归其携带的 `subagentRunId` 所有——缺失则归父级——后续以不同所有者重新打开该 id 的事件会被拒绝，就像冲突的第二个打开者一样。
* 工具调用属于其 `parentMessageId` 所指的助手消息。`ToolCall` 本身不携带归属字段，因此一个显式 `subagentRunId` 与该消息所有者不一致的 `ToolCallStart` 无法被忠实表示，会被拒绝；未打标记的工具调用继承父消息的所有者。
* 步骤的作用域限定于打开它们的 Agent：子代理不能关闭父级的步骤，也不能关闭兄弟的步骤。
* 每个已启动的子代理都会在 `RunFinished` 之前关闭。

以下几项被有意**不**强制执行，因为协议不要求它们：

* **用于归属的 `subagentRunId` 不必已被启动过。** 不带生命周期事件的归属是一种受支持的模式，因此客户端不得将未宣告的标识符视为错误。UI 应按它看到的任何 id 分组，并在没有 `name` 时回退到 id。
* `parentSubagentRunId` 只需指向一个已*启动*的子代理，而不必是仍处于活动状态的——父级先于其子级完成是正当的。
* 归属于已完成的子代理的事件会被接受。延续事件即使在其所属子代理完成后，仍会携带该子代理的标记。
* 关闭只要求在 `RunFinished` 之前完成，而不要求在 `RunError` 之前完成。未关闭的子代理是被中止运行的预期形态。
* 带归属的状态事件会被接受。生产者选择在委派过程中不发出它们，是生产者侧的决定，而不是规则——参见 [归属是来源信息，而不是所有权](#attribution-is-provenance-not-ownership)。

## 兼容性 {#compatibility}

> [!WARNING]
>
> **较旧的客户端会直接拒绝生命周期事件。** 归属是增量式的且安全的——`subagentRunId` 是一个未知的*字段*，客户端可以容忍——但 `SubagentStarted`、`SubagentFinished` 和 `SubagentError` 是未知的*事件类型*，而早于子代理支持的客户端会在解码时、任何应用代码运行之前就失败。无法在客户端侧将它们过滤掉。
>
> 如果你的某些消费者早于子代理支持，生产者不得向它们发出生命周期事件。

两个方向并不对称，因此值得分别说明。

### 新 Agent 与旧客户端通信 {#a-new-agent-talking-to-an-older-client}

生命周期事件会破坏兼容性，因此发出它们必须是**生产者的选择启用项**。因此，支持子代理的集成会暴露一个启用标志，默认关闭——在 LangGraph 集成中它是 `subagent_visibility`：

```python
agent = LangGraphAgent(
    name="my-agent",
    graph=graph,
    subagent_visibility="attributed",
)
```

该值命名了客户端所看到的内容。`"inline"`（默认）不发出生命周期事件，也不发出 `subagentRunId`，且与子代理相关的任何内容都不会到达 `MessagesSnapshot`——流与子代理支持出现之前完全一样，包括子代理自己的文本作为父级的工作到达。`"attributed"` 发出本文档所述的完整表面。`"hidden"` 完全抑制子代理的内部流：客户端只看到父级产生子代理的工具调用、它的结果，以及父级自己的回复。当所有消费者都足够新时，再打开 `"attributed"`。

仅归属是更安全的中间步骤，因为不知道该字段的客户端会忽略它。想要分组但不破坏兼容性的生产者可以为事件附加归属，并完全跳过生命周期。

### 新客户端与旧 Agent 通信 {#a-new-client-talking-to-an-older-agent}

这会自动处理。TypeScript 客户端会根据 Agent 报告的版本插入一个兼容性垫片，并且它在**两个**方向上都起作用。

* **客户端 → Agent。** 该垫片会从发出的输入消息中剥离 `subagentRunId`，因此较旧的 Agent 永远不会收到它无法解释的归属信息。这是关键的一半：重放的消息历史，或由较新客户端写入的已存储线程，确实可能携带该字段。
* **Agent → 客户端。** 该垫片还会丢弃 `SubagentStarted`、`SubagentFinished` 和 `SubagentError`，并从每个剩余事件中剥离 `subagentRunId`（包括 `MessagesSnapshot` 消息和 `RunStarted` 输入回显）。这是防御性规范化而非转换——一个报告子代理之前版本的 Agent 本来就不应发出其中任何一个，因此它真正防范的是混合或代理的管道。

第二个方向的后果值得了解：位于该垫片之后的消费者看到的是**扁平化、无归属的流**，即使上游确实附加了归属。如果你希望归属到达你的 UI，Agent 必须报告一个支持子代理的版本。

## 支持情况 {#support}

| SDK | 状态 |
| - | - |
| TypeScript | 事件、归属、校验、订阅者钩子、protobuf |
| Python | 事件与归属 |
| .NET | 事件、归属、校验、protobuf |

二进制 protobuf 传输在 TypeScript 和 .NET 上都携带子代理归属，二者由同一 schema 生成，因此带子代理归属的流可以跨语言往返而不丢失信息。

### 已知限制 {#known-limitations}

* **Protobuf 仅覆盖事件类型的一个子集。** 36 种事件类型中有 19 种具有 protobuf 映射：全部三种子代理事件，加上文本消息、工具调用 start/args/end、状态、步骤和运行家族，以及 `MessagesSnapshot`、`Raw` 和 `Custom`。其余类型完全无法编码——而其中若干携带归属：`ToolCallResult`、推理家族和活动事件。分块简写也无法编码：`TextMessageChunk` 和 `ToolCallChunk` 有携带 `subagent_run_id` 的消息定义，但没有可选中它们的 `EventType` 枚举项，而 `ReasoningMessageChunk` 根本没有 proto 消息。所有这些都早于子代理支持。
* **.NET 在来自不同子代理的并行工具调用中会丢失第二个所有者。** 将一次运行转换为 `Microsoft.Extensions.AI` 消息时，会把连续的工具调用合并为一条 `ChatMessage`，而 AG-UI 是按消息归属的，因此只有第一个所有者得以保留。这是一个当前限制，而不是固有的冲突——提供方的约束是相邻性，而交错同样能满足该约束并保留归属。

## 另请参阅 {#see-also}

* [事件](../events/) — 完整的事件目录，包括子代理事件
* [消息](../messages/) — 归属如何出现在消息上
* [状态](../state/) — 状态为何是运行作用域的

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/subagents)
