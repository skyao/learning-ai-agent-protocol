---
title: "事件"
linkTitle: "事件"
weight: 30
date: 2026-12-02
description: >
  理解 Agent User Interaction Protocol 中的事件。
---

Agent User Interaction Protocol 采用流式的事件驱动架构。事件是 Agent 与前端之间通信的基本单元，实现实时、结构化的交互。

## 事件类型概览 {#event-types-overview}

协议中的事件按用途分类：

| 类别 | 说明 |
| - | - |
| 生命周期事件 | 监控 Agent 运行的进展 |
| 文本消息事件 | 处理流式文本内容 |
| 工具调用事件 | 管理 Agent 的工具执行 |
| 状态管理事件 | 在 Agent 与 UI 之间同步状态 |
| 活动事件 | 表示正在进行的活动进度 |
| 子代理事件 | 跟踪子代理并归属其输出 |
| 特殊事件 | 支持自定义功能 |
| 草稿事件 | 开发中的拟议事件 |

## 基础事件属性 {#base-event-properties}

所有事件共享一组通用的基础属性：

| 属性 | 说明 |
| - | - |
| `type` | 具体的事件类型标识符 |
| `timestamp` | 可选的时间戳，表示事件创建的时间 |
| `rawEvent` | 可选字段，若事件经过转换，保存原始事件数据 |
| `metadata` | 可选的附加信息，附着在事件上 |

### 元数据 {#metadata}

`metadata` 是一个可选的、按 key 开放的对象，用于向事件附加额外信息——token 用量、trace id、finish reason。它在基础事件上声明一次，因此每种事件类型都携带它。

消费者会把事件的元数据逐 key 合并进该事件所构建的消息，最后写入者胜出。正因如此，生产者可以在消息的最后一个事件上发送 token 用量，而不必事先知道它。

完整规则见[元数据](../metadata/)：保留的 `ag-ui` key、哪些事件会合并哪些不会、工具调用如何各自携带元数据，以及该对象在不同传输上的行为。

大多数事件还接受一个可选的 `subagentRunId`，用于标识产生该事件的子代理。没有该字段的事件属于父 Agent。见[子代理](../subagents/)。

## 生命周期事件 {#lifecycle-events}

这些事件表示一次 Agent 运行的生命周期。典型的 Agent 运行遵循可预测的模式：以 `RunStarted` 事件开始，中间可能包含多个可选的 `StepStarted`/`StepFinished` 对，并以 `RunFinished` 事件（成功）或 `RunError` 事件（失败）结束。

生命周期事件为 Agent 运行提供了关键的结构，使前端能够跟踪进度、恰当地管理 UI 状态并优雅地处理错误。它们建立了一致的框架来理解操作何时开始与结束，从而可以实现加载指示器、进度跟踪和错误恢复机制等功能。

```mermaid
sequenceDiagram
    participant Agent
    participant Client

    Note over Agent,Client: 运行开始
    Agent->>Client: RunStarted

    opt 步骤发送是可选的
        Note over Agent,Client: 步骤执行
        Agent->>Client: StepStarted
        Agent->>Client: StepFinished
    end

    Note over Agent,Client: 运行完成
    alt
        Agent->>Client: RunFinished
    else
        Agent->>Client: RunError
    end
```

`RunStarted` 以及 `RunFinished` 或 `RunError` 二者之一是必需的，它们构成了 Agent 运行的边界。步骤事件是可选的，一次运行中可以出现多次，从而支持结构化、可观察的进度跟踪。

### RunStarted

标志一次 Agent 运行的开始。

`RunStarted` 事件是 Agent 开始处理请求时发出的第一个事件。它建立一个由唯一 `runId` 标识的新执行上下文。该事件是前端初始化进度指示器或加载状态等 UI 元素的标记，同时也提供了关键标识符，可用于把后续事件关联到这次特定的运行。

| 属性 | 说明 |
| - | - |
| `threadId` | 对话线程的 ID |
| `runId` | Agent 运行的 ID |
| `parentRunId` | （可选）用于分支/时间旅行的血缘指针。若存在，指向同一线程中的先前运行，形成类似 git 的仅追加日志 |
| `input` | （可选）本次运行发送给 Agent 的确切输入载荷。可以省略历史中已存在的消息；`compactEvents()` 会对其进行规范化 |

### RunFinished

标志一次 Agent 运行的结束。每次运行都以 `RunFinished` 或 `RunError` 终止。

`RunFinished` 有一个可选的 `outcome` 判别联合：

* **省略**——尚未采用中断感知生命周期的旧版生产者。按正常完成处理。
* `outcome: { type: "success" }`——运行正常完成。可选的 `result` 为向后兼容保留在事件根上。
* `outcome: { type: "interrupt", interrupts: [...] }`——运行因等待人类输入而暂停。非空的 `interrupts` 数组位于 outcome 变体内部。客户端通过启动一次新的运行来恢复，其 `RunAgentInput` 包含一个 `resume` 数组，用于处理每一个未解决的中断。

> [!NOTE]
>
> 关于完整的中断生命周期——`Interrupt` 类型、约定规则、错误处理、原因分类以及完整示例——见[中断](../interrupts/)。

### RunError

标志 Agent 运行期间发生错误。

`RunError` 事件表示 Agent 遇到了无法恢复的错误，导致运行提前终止。该事件提供出错原因的信息，使前端能够显示适当的错误消息，并可能提供恢复选项。在 `RunError` 事件之后，本次运行不会再有任何处理发生。

| 属性 | 说明 |
| - | - |
| `message` | 错误消息 |
| `code` | 可选的错误码 |

### StepStarted

标志 Agent 运行中某个步骤的开始。

`StepStarted` 事件表示 Agent 正在开始某个特定的子任务或处理阶段。步骤提供了 Agent 进展的细粒度可见性，使 UI 中能够更精确地跟踪和反馈。步骤是可选的，但对于需要拆分为可观察阶段的复杂操作，强烈建议使用。`stepName` 可以是当前正在执行的节点或函数的名称。

| 属性 | 说明 |
| - | - |
| `stepName` | 步骤名称 |

### StepFinished

标志 Agent 运行中某个步骤的完成。

`StepFinished` 事件表示 Agent 已完成某个特定的子任务或阶段。与对应的 `StepStarted` 事件配对使用时，它为一项离散工作创建了有界上下文。前端可以利用这些事件更新进度指示器、显示完成动画，或展示该步骤特有的结果。`stepName` 必须与对应的 `StepStarted` 事件匹配，才能正确配对步骤的开始与结束。

| 属性 | 说明 |
| - | - |
| `stepName` | 步骤名称 |

## 文本消息事件 {#text-message-events}

这些事件表示对话中文本消息的生命周期。文本消息事件遵循流式模式，内容增量投递。一条消息以 `TextMessageStart` 事件开始，随后是一个或多个 `TextMessageContent` 事件，在文本分块可用时立即投递，最后以 `TextMessageEnd` 事件结束。

这种流式方式使消息内容在生成时即可实时显示，相比等待整条消息完成后才展示，能带来更迅捷的用户体验。

```mermaid
sequenceDiagram
    participant Agent
    participant Client

    Note over Agent,Client: 消息开始
    Agent->>Client: TextMessageStart

    loop 内容流式传输
        Agent->>Client: TextMessageContent
    end

    Note over Agent,Client: 消息完成
    Agent->>Client: TextMessageEnd
```

每个 `TextMessageContent` 事件都包含一个 `delta` 字段，携带一段文本分块。前端应按接收顺序拼接这些增量，以构建完整消息。`messageId` 属性关联所有相关事件，使前端能够将内容分块归入正确的消息。

### TextMessageStart

标志一条文本消息的开始。

`TextMessageStart` 事件在对话中初始化一条新的文本消息。它建立一个唯一的 `messageId`，后续的内容分块和结束事件将引用该 ID。该事件使前端能够为即将到来的消息准备 UI，例如创建一个带加载指示器的新消息气泡。`role` 属性标识消息是来自助手，还是来自对话中可能存在的其他参与者。

| 属性 | 说明 |
| - | - |
| `messageId` | 消息的唯一标识符 |
| `role` | 消息发送者的角色（"developer"、"system"、"assistant"、"user"、"tool"） |

### TextMessageContent

表示流式文本消息中的一段内容。

`TextMessageContent` 事件在消息文本可用时增量投递。每个事件在 `delta` 属性中包含一小段文本，应追加到此前接收的分块之后。这些事件的流式特性使内容能够实时显示，带来更迅速、更吸引人的用户体验。实现应高效处理这些事件，确保文本渲染流畅，没有可见的延迟或闪烁。

| 属性 | 说明 |
| - | - |
| `messageId` | 与 `TextMessageStart` 中的 ID 匹配 |
| `delta` | 文本内容分块（非空） |

### TextMessageEnd

标志一条文本消息的结束。

`TextMessageEnd` 事件标记一条流式文本消息的完成。收到该事件后，前端便知道消息已经完整，不会再有内容追加。这使 UI 能够最终确定渲染、移除加载指示器，并可能触发消息完成后应执行的操作，例如启用回复控件或自动滚动以确保完整消息可见。

| 属性 | 说明 |
| - | - |
| `messageId` | 与 `TextMessageStart` 中的 ID 匹配 |

### TextMessageChunk

便捷事件，会自动展开为 Start → Content → End。

`TextMessageChunk` 事件让你可以省略显式的 `TextMessageStart` 和 `TextMessageEnd` 事件。客户端流转换器会把分块展开为标准三件套：

* 一条消息的第一个分块必须包含 `messageId`，并会发出 `TextMessageStart`（未提供时 role 默认为 `assistant`）。
* 每个带 `delta` 的分块会为当前 `messageId` 发出一个 `TextMessageContent`。
* 当流切换到新的 message ID 或流完成时，会自动发出 `TextMessageEnd`。

| 属性 | 说明 |
| - | - |
| `messageId` | 可选的消息唯一标识符；在消息的第一个分块上必需 |
| `role` | 可选的发送者角色（"developer"、"system"、"assistant"、"user"） |
| `delta` | 可选的消息文本内容 |

## 工具调用事件 {#tool-call-events}

这些事件表示 Agent 发起工具调用的生命周期。工具调用遵循与文本消息类似的流式模式。当 Agent 需要使用某个工具时，它会发出 `ToolCallStart` 事件，随后是一个或多个 `ToolCallArgs` 事件，流式传输传给该工具的参数，最后以 `ToolCallEnd` 事件结束。

这种流式方式使前端能够实时展示工具执行情况，让 Agent 的操作透明可见，并即时反馈正在调用哪些工具、使用了哪些参数。

```mermaid
sequenceDiagram
    participant Agent
    participant Client

    Note over Agent,Client: 工具调用开始
    Agent->>Client: ToolCallStart

    loop 参数流式传输
        Agent->>Client: ToolCallArgs
    end

    Note over Agent,Client: 工具调用完成
    Agent->>Client: ToolCallEnd

    Note over Agent,Client: 工具执行结果
    Agent->>Client: ToolCallResult
```

每个 `ToolCallArgs` 事件都包含一个 `delta` 字段，携带一段参数。前端应按接收顺序拼接这些增量，以构建完整的参数对象。`toolCallId` 属性关联所有相关事件，使前端能够将参数分块归入正确的工具调用。

### ToolCallStart

标志一次工具调用的开始。

`ToolCallStart` 事件表示 Agent 正在调用某个工具来执行特定功能。该事件提供被调用工具的名称，并建立一个唯一的 `toolCallId`，本次工具调用的后续事件将引用该 ID。前端可以利用该事件向用户展示工具使用情况，例如显示某个操作正在进行的提示。可选的 `parentMessageId` 允许把工具调用关联到对话中的特定消息，为使用该工具的原因提供上下文。

| 属性 | 说明 |
| - | - |
| `toolCallId` | 工具调用的唯一标识符 |
| `toolCallName` | 被调用工具的名称 |
| `parentMessageId` | 可选的父消息 ID |

### ToolCallArgs

表示工具调用的一段参数数据。

`ToolCallArgs` 事件在工具参数可用时增量投递。每个事件在 `delta` 属性中包含一段参数数据。这些增量通常是 JSON 片段，组合起来构成工具的完整参数对象。对于构建完整参数可能耗时较长的复杂工具调用，流式传输参数尤其有价值。前端可以逐步向用户展示这些参数，让用户了解究竟向工具传递了哪些参数。

| 属性 | 说明 |
| - | - |
| `toolCallId` | 与 `ToolCallStart` 中的 ID 匹配 |
| `delta` | 参数数据分块 |

### ToolCallEnd

标志一次工具调用的结束。

`ToolCallEnd` 事件标记工具调用的完成。收到该事件后，前端便知道所有参数都已传输完毕，工具执行正在进行或已经完成。这使 UI 能够最终确定工具调用的展示，并为可能的结果做准备。在工具执行结果单独返回的系统中，该事件表示 Agent 已完成对工具及其参数的指定，正在等待或已经收到结果。

| 属性 | 说明 |
| - | - |
| `toolCallId` | 与 `ToolCallStart` 中的 ID 匹配 |

### ToolCallResult

提供工具调用执行的结果。

`ToolCallResult` 事件投递先前由 Agent 调用的工具的输出或结果。该事件在工具由系统执行之后发送，包含工具生成的实际输出。与工具调用指定过程的流式模式（start、args、end）不同，结果作为完整单元投递，因为工具执行通常产生完整输出。前端可以利用该事件向用户展示工具结果、将其追加到对话历史，或基于工具输出触发后续操作。

| 属性 | 说明 |
| - | - |
| `messageId` | 该结果所属的对话消息 ID |
| `toolCallId` | 与对应 `ToolCallStart` 事件中的 ID 匹配 |
| `content` | 工具执行的实际结果/输出内容 |
| `role` | 可选的角色的标识符，工具结果通常为 "tool" |

### ToolCallChunk

便捷事件，会自动展开为 Start → Args → End。

`ToolCallChunk` 事件让你可以省略显式的 `ToolCallStart` 和 `ToolCallEnd` 事件。客户端流转换器会把分块展开为标准工具调用三件套：

* 一次工具调用的第一个分块必须包含 `toolCallId` 和 `toolCallName`，并会发出 `ToolCallStart`（同时传递任何 `parentMessageId`）。
* 每个带 `delta` 的分块会为当前 `toolCallId` 发出一个 `ToolCallArgs`。
* 当流切换到新的 `toolCallId` 或流完成时，会自动发出 `ToolCallEnd`。

| 属性 | 说明 |
| - | - |
| `toolCallId` | 在后续分块上可选；在工具调用的第一个分块上必需 |
| `toolCallName` | 在后续分块上可选；在工具调用的第一个分块上必需 |
| `parentMessageId` | 可选的父消息 ID |
| `delta` | 可选的参数数据分块（通常是 JSON 片段） |

## 状态管理事件 {#state-management-events}

这些事件用于管理 Agent 状态并与前端同步。协议中的状态管理遵循高效的快照-增量模式：初始或低频发送完整的状态快照，而持续变化则使用增量更新。

这种方式兼顾完整性与效率：快照确保前端拥有完整的状态上下文，增量则尽量减少频繁更新的数据传输。二者结合，使前端能够维持准确的 Agent 状态表示，而无需不必要的数据传输。

```mermaid
sequenceDiagram
    participant Agent
    participant Client

    Note over Agent,Client: 初始状态传输
    Agent->>Client: StateSnapshot

    Note over Agent,Client: 增量更新
    loop 状态随时间变化
        Agent->>Client: StateDelta
        Agent->>Client: StateDelta
    end

    Note over Agent,Client: 偶尔全量刷新
    Agent->>Client: StateSnapshot

    loop 更多增量更新
        Agent->>Client: StateDelta
    end

    Note over Agent,Client: 消息历史更新
    Agent->>Client: MessagesSnapshot
```

快照与增量的组合使前端能够高效跟踪 Agent 状态的变化，同时确保一致性。快照作为同步点，把状态重置到已知基线，而增量在快照之间提供轻量更新。

### StateSnapshot

提供 Agent 状态的完整快照。

`StateSnapshot` 事件投递 Agent 当前状态的全面表示。该事件通常在交互开始时或需要同步时发送。它包含与前端相关的所有状态变量，使前端能够完全重建其内部表示。前端应以该快照的内容替换现有状态模型，而不是尝试与先前的状态合并。

| 属性 | 说明 |
| - | - |
| `snapshot` | 完整状态快照 |

### StateDelta

使用 JSON Patch 提供 Agent 状态的局部更新。

`StateDelta` 事件以 JSON Patch 操作（如 RFC 6902 所定义）的形式包含 Agent 状态的增量更新。每个增量表示要应用到当前状态模型的特定变化。这种方式在带宽上更高效，只发送发生变化的内容而不是整个状态。前端应按顺序应用这些补丁，以维持准确的状态表示。如果前端在应用补丁后检测到不一致，可以请求新的 `StateSnapshot`。

| 属性 | 说明 |
| - | - |
| `delta` | JSON Patch 操作数组（RFC 6902） |

### MessagesSnapshot

提供对话中所有消息的快照。

`MessagesSnapshot` 事件投递当前对话中完整的消息历史。与一般状态快照不同，它专门聚焦于对话记录。该事件适用于初始化聊天历史、在连接中断后同步，或在用户加入进行中的对话时提供全面视图。前端应使用它来建立或刷新向用户展示的对话上下文。

| 属性 | 说明 |
| - | - |
| `messages` | 消息对象数组 |

`activity` 和 `reasoning` 消息在 `MessagesSnapshot` 中是全有或全无的。如果快照携带该角色的任何消息，那么它就是该角色的完整集合：其中重复的条目会替换客户端的副本，而被省略的条目会被移除。如果它一条都没有，则快照对该角色不置一词，客户端保留已有的消息。

这两种角色默认都属于客户端侧，因此省略它们是安全的。活动消息从不回传给 Agent——它们会被从 `RunAgentInput` 中剥离——而推理通常只以流式的 `Reasoning` 事件形式存在。既不跟踪二者的后端只需在快照中省略它们，客户端持有的内容不会丢失。

## 活动事件 {#activity-events}

活动事件暴露发生在聊天消息之间的、结构化的进行中活动更新。它们遵循与状态系统相同的快照/增量模式，使 UI 能够立即渲染完整的活动视图，然后在有新信息时增量更新。

活动消息与其他所有消息占用相同的 id 空间，因此其 `messageId` 不得被文本消息或推理消息复用，反之亦然。它们携带不同形态的 `content`——活动是结构化对象，文本和推理是字符串——因此共享 id 没有一致的含义。如果客户端收到某个 id 下的文本或推理消息，而该 id 已被活动消息占用，应保持活动消息不变，而不是覆盖它。

### ActivitySnapshot

投递活动消息的完整快照。

| 属性 | 说明 |
| - | - |
| `messageId` | 该事件所更新的 `ActivityMessage` 标识符 |
| `activityType` | 活动判别字段（例如 `"PLAN"`、`"SEARCH"`） |
| `content` | 表示完整活动状态的结构化 JSON 载荷 |
| `replace` | 可选。默认为 `true`。当为 `false` 时，如果消息已存在则忽略该快照 |

前端应创建新的 `ActivityMessage`，或用快照提供的载荷替换现有消息。

### ActivityDelta

使用 JSON Patch 操作对现有活动应用增量更新。

| 属性 | 说明 |
| - | - |
| `messageId` | 目标活动消息的标识符 |
| `activityType` | 活动判别字段（与最近一次快照的值一致） |
| `patch` | 要应用到活动数据的 RFC 6902 JSON Patch 操作数组 |

活动增量应按顺序应用到此前已同步的活动内容上。如果应用检测到偏差，可以请求或发出新的 `ActivitySnapshot` 以重新同步。

## 特殊事件 {#special-events}

特殊事件通过允许系统特定功能以及与外部系统集成，为协议提供了灵活性。这些事件不遵循其他事件类型的标准生命周期或流式模式，而是服务于专门用途。

### Raw

用于透传来自外部系统的事件。

`Raw` 事件充当来自外部系统或来源的事件的容器，这些事件本身并不原生遵循 Agent UI Protocol。该事件类型通过把其他基于事件的系统的事件包装为标准格式，实现与它们的互操作。被包裹的事件数据以原始形式保存在 `event` 属性中，可选的 `source` 属性标识其来源系统。前端可以利用这些信息恰当地处理外部事件，无论是直接处理还是委托给系统特定的处理器。

| 属性 | 说明 |
| - | - |
| `event` | 原始事件数据 |
| `source` | 可选的来源标识符 |

### Custom

用于应用特定的自定义事件。

`Custom` 事件提供了扩展机制，用于实现标准事件类型未覆盖的功能。与作为透传容器的 `Raw` 事件不同，`Custom` 事件明确属于协议的一部分，但语义由应用定义。`name` 属性标识具体的自定义事件类型，`value` 属性包含关联数据。这种机制允许在不修改正式规范的情况下扩展协议。团队应记录自己的自定义事件，以确保前端与 Agent 之间实现一致。

| 属性 | 说明 |
| - | - |
| `name` | 自定义事件的名称 |
| `value` | 与该事件关联的值 |

## 推理事件 {#reasoning-events}

推理事件支持 LLM 推理的可见性与连续性，在保持隐私的同时实现思维链推理。这些事件让 Agent 能够呈现推理信号（例如摘要），并支持加密推理条目跨轮次携带状态——尤其是在 `store:false` 或零数据保留策略下——而不暴露原始思维链。

关于启发这一设计的加密推理条目底层概念，见 [OpenAI ZTR 文档](https://developers.openai.com/cookbook/examples/responses_api/reasoning_items/#encrypted-reasoning-items)、[OpenAI store 参数文档](https://platform.openai.com/docs/api-reference/responses/create#responses_create-store)以及 [Gemini Thought Signatures](https://ai.google.dev/gemini-api/docs/thought-signatures)。

关于隐私考量、合规指引和实现示例等完整文档，见[推理](../reasoning/)。

```mermaid
sequenceDiagram
    participant Agent
    participant Client

    Note over Agent,Client: 推理开始
    Agent->>Client: ReasoningStart

    Note over Agent,Client: 流式传输推理内容
    Agent->>Client: ReasoningMessageStart
    Agent->>Client: ReasoningMessageContent
    Agent->>Client: ReasoningMessageEnd

    Note over Agent,Client: 推理完成
    Agent->>Client: ReasoningEnd
```

### ReasoningStart

标记推理的开始。

`ReasoningStart` 事件表示 Agent 正在开始一个推理过程。它建立一个由唯一 `messageId` 标识的推理上下文。

| 属性 | 说明 |
| - | - |
| `messageId` | 本次推理的唯一标识符 |

### ReasoningMessageStart

标志一条推理消息的开始。

`ReasoningMessageStart` 事件开始一条流式推理消息。该消息将包含应展示给用户的可见推理部分（例如摘要或部分思维链）。

| 属性 | 说明 |
| - | - |
| `messageId` | 消息的唯一标识符 |
| `role` | 推理消息的角色（`"reasoning"`） |

### ReasoningMessageContent

表示流式推理消息中的一段内容。

`ReasoningMessageContent` 事件向客户端投递增量推理内容。具有相同 `messageId` 的多个内容事件应拼接起来，形成完整的可见推理。

| 属性 | 说明 |
| - | - |
| `messageId` | 与 ReasoningMessageStart 中的 ID 匹配 |
| `delta` | 推理内容分块（非空字符串） |

### ReasoningMessageEnd

标志一条推理消息的结束。

`ReasoningMessageEnd` 事件表示指定推理消息的所有内容都已发送。客户端应最终确定表示该推理消息的所有 UI。

| 属性 | 说明 |
| - | - |
| `messageId` | 与 ReasoningMessageStart 中的 ID 匹配 |

### ReasoningMessageChunk

用于自动开始/关闭推理消息的便捷事件。

`ReasoningMessageChunk` 事件通过自动管理消息生命周期简化实现。带有 `messageId` 的第一个分块会隐式开始消息。空的 `delta` 或下一个非推理事件会隐式关闭消息。

| 属性 | 说明 |
| - | - |
| `messageId` | 消息 ID（第一个事件必须非空） |
| `delta` | 推理内容分块（空字符串关闭消息） |

### ReasoningEnd

标记推理的结束。

`ReasoningEnd` 事件表示 Agent 已完成给定上下文的推理过程。在该事件之后，不应再期待具有相同 `messageId` 的推理事件。

| 属性 | 说明 |
| - | - |
| `messageId` | 本次推理的唯一标识符 |

### ReasoningEncryptedValue

将加密的思维链推理附加到消息或工具调用。

`ReasoningEncryptedValue` 事件携带加密的推理内容，表示 LLM 与特定实体相关的内部思维链。这使 Agent 能够在跨对话轮次中保持推理状态，而不向客户端暴露原始内容。客户端以不透明方式存储并转发这些加密值——只有 Agent（或获得授权的后端）能够解密它们。

| 属性 | 说明 |
| - | - |
| `subtype` | 实体类型：`"message"` 或 `"tool-call"` |
| `entityId` | 该推理所属的消息或工具调用 ID |
| `encryptedValue` | 加密的思维链内容数据块 |

使用场景：

* **消息推理**：将加密推理附加到 `AssistantMessage` 或 `ReasoningMessage`，为后续轮次保留上下文
* **工具调用推理**：将加密推理附加到工具调用，记录 Agent 为何选择特定参数或如何解读结果

## 子代理事件 {#subagent-events}

子代理事件让 Agent 能够报告它已将工作委派给子 Agent，从而使前端可以分辨哪段输出由哪个子代理产生。没有这些事件时，三个并发流式传输的子代理会以一个无法区分的流到达。

归属信息由大多数其他事件上的可选 `subagentRunId` 携带；以下三个事件界定子代理的活动范围，并为其提供可显示的名称。

`subagentRunId` 标识的是**一次调用**，而不是可复用的子代理定义——运行同一个子代理两次会得到两个不同的值。完整模型（包括嵌套、并发以及客户端执行的规则）见[子代理](../subagents/)。

```mermaid
sequenceDiagram
    participant Agent
    participant Client

    Note over Agent,Client: 子代理开始
    Agent->>Client: SubagentStarted

    Note over Agent,Client: 归属输出
    Agent->>Client: TextMessageStart / Content / End

    Note over Agent,Client: 子代理结束
    alt 成功
        Agent->>Client: SubagentFinished
    else 失败
        Agent->>Client: SubagentError
    end
```

### SubagentStarted

宣布一次新的子代理调用。

| 属性 | 说明 |
| - | - |
| `subagentRunId` | 本次调用的不透明标识符 |
| `name` | 子代理声明的名称或类型，用于展示 |
| `description` | 可选的人类可读描述 |
| `parentSubagentRunId` | 可选的所属子代理，用于子代理嵌套的场景 |
| `parentToolCallId` | 可选的、生成了该子代理的工具调用 |
| `parentMessageId` | 可选的、持有该工具调用的消息 |

### SubagentFinished

将一次子代理调用标记为完成。

| 属性 | 说明 |
| - | - |
| `subagentRunId` | 与 SubagentStarted 中的 ID 匹配 |
| `result` | 可选的完成载荷，与 `RunFinished.result` 对应 |
| `outcome` | 可选的判别联合：`{ type: "success" }` 或 `{ type: "suspended", interruptIds?: string[] }`。省略表示成功（旧版解读）。`suspended` 表示子代理在执行中途被检查点保存，等待外部输入——此时运行会以中断结果结束，`interruptIds` 指出哪些运行级中断的答案可恢复该子代理。 |

### SubagentError

将一次子代理调用标记为失败。

| 属性 | 说明 |
| - | - |
| `subagentRunId` | 与 SubagentStarted 中的 ID 匹配 |
| `message` | 人类可读的错误消息 |
| `code` | 可选的错误码 |

> [!NOTE]
>
> `StateSnapshot` 和 `StateDelta` 可以携带归属信息，但其归属是**来源标识，而非所有权**：它记录的是哪个子代理产生了该更新。状态仍然以运行为作用域，带归属的快照或增量会像无归属的一样应用到该运行唯一的那个状态文档上。不存在按子代理划分的状态。

## 已废弃事件 {#deprecated-events}

> [!WARNING]
>
> 以下事件已废弃，将在 1.0.0 版本中移除。请改用对应的推理事件。

### Thinking 事件（已废弃） {#thinking-events-deprecated}

`THINKING_*` 事件已由 `REASONING_*` 事件取代：

| 废弃事件 | 替代 |
| - | - |
| `THINKING_START` | `REASONING_START` |
| `THINKING_END` | `REASONING_END` |
| `THINKING_TEXT_MESSAGE_START` | `REASONING_MESSAGE_START` |
| `THINKING_TEXT_MESSAGE_CONTENT` | `REASONING_MESSAGE_CONTENT` |
| `THINKING_TEXT_MESSAGE_END` | `REASONING_MESSAGE_END` |

详细的迁移指引见[推理迁移](../reasoning/#migration-from-thinking-events)。

## 草稿事件 {#draft-events}

这些事件目前处于草稿状态，最终确定前可能发生变化。它们代表正在积极开发和讨论中的协议扩展提议。

### Meta 事件 {#meta-events}

草稿

[查看提议](../../drafts/meta-events/)

Meta 事件提供独立于 Agent 运行的注解和信号，例如用户反馈或外部系统事件。

#### MetaEvent

一种可在流中任意位置出现的旁路注解事件。

| 属性 | 说明 |
| - | - |
| `metaType` | 应用定义的类型（例如 "thumbs\_up"、"tag"） |
| `payload` | 应用定义的载荷 |

### 修改后的生命周期事件 {#modified-lifecycle-events}

草稿

[查看规范](../interrupts/)

对现有生命周期事件的扩展，以支持中断和分支。

#### RunFinished（扩展） {#runfinished-extended}

`RunFinished` 事件新增字段，以支持中断感知的工作流。

| 属性 | 说明 |
| - | - |
| `outcome` | 可选的判别联合：`{ type: "success" }` 或 `{ type: "interrupt", interrupts: [...] }`。旧版生产者会省略。 |
| `result` | 可选。自由形式的完成载荷。为与旧版生产者向后兼容而位于事件根上；可与任何 outcome 共存。 |

关于血缘和输入捕获，见[序列化](../serialization/)。

#### RunStarted（扩展） {#runstarted-extended}

`RunStarted` 事件新增字段，以支持分支和输入跟踪。

| 属性 | 说明 |
| - | - |
| `parentRunId` | 可选：用于分支/时间旅行的父运行 ID |
| `input` | 可选：本次运行的确切 Agent 输入 |

## 事件流模式 {#event-flow-patterns}

协议中的事件通常遵循特定模式：

1. **Start-Content-End 模式**：用于流式内容（文本消息、工具调用）
   * `Start` 事件启动流
   * `Content` 事件投递数据分块
   * `End` 事件标志完成

2. **Snapshot-Delta 模式**：用于状态同步
   * `Snapshot` 提供完整状态
   * `Delta` 事件提供增量更新

3. **生命周期模式**：用于监控 Agent 运行
   * `Started` 事件标志开始
   * `Finished`/`Error` 事件标志结束

## 实现注意事项 {#implementation-considerations}

实现事件处理器时：

* 应按接收顺序处理事件
* 具有相同 ID（例如 `messageId`、`toolCallId`）的事件属于同一个逻辑流
* 实现应能容忍乱序投递
* 自定义事件应遵循既有模式以保持一致

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/events)
