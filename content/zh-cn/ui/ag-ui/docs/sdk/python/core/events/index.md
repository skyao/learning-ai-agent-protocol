---
title: "事件"
linkTitle: "事件"
weight: 30
date: 2026-12-02
description: >
  Agent 用户交互协议 Python SDK 中使用的事件文档。
---

> Agent 用户交互协议 Python SDK 中使用的事件文档


Agent 用户交互协议 Python SDK 采用基于流的、以事件驱动的架构。事件是 Agent 与前端之间通信的基本单位。本节记录事件类型及其属性。

## EventType 枚举 {#eventtype-enum}

`from ag_ui.core import EventType`

`EventType` 枚举定义了系统中所有可能的事件类型：

```python
class EventType(str, Enum):
    TEXT_MESSAGE_START = "TEXT_MESSAGE_START"
    TEXT_MESSAGE_CONTENT = "TEXT_MESSAGE_CONTENT"
    TEXT_MESSAGE_END = "TEXT_MESSAGE_END"
    TOOL_CALL_START = "TOOL_CALL_START"
    TOOL_CALL_ARGS = "TOOL_CALL_ARGS"
    TOOL_CALL_END = "TOOL_CALL_END"
    TOOL_CALL_RESULT = "TOOL_CALL_RESULT"
    STATE_SNAPSHOT = "STATE_SNAPSHOT"
    STATE_DELTA = "STATE_DELTA"
    MESSAGES_SNAPSHOT = "MESSAGES_SNAPSHOT"
    ACTIVITY_SNAPSHOT = "ACTIVITY_SNAPSHOT"
    ACTIVITY_DELTA = "ACTIVITY_DELTA"
    RAW = "RAW"
    CUSTOM = "CUSTOM"
    RUN_STARTED = "RUN_STARTED"
    RUN_FINISHED = "RUN_FINISHED"
    RUN_ERROR = "RUN_ERROR"
    STEP_STARTED = "STEP_STARTED"
    STEP_FINISHED = "STEP_FINISHED"
    REASONING_START = "REASONING_START"
    REASONING_MESSAGE_START = "REASONING_MESSAGE_START"
    REASONING_MESSAGE_CONTENT = "REASONING_MESSAGE_CONTENT"
    REASONING_MESSAGE_END = "REASONING_MESSAGE_END"
    REASONING_MESSAGE_CHUNK = "REASONING_MESSAGE_CHUNK"
    REASONING_END = "REASONING_END"
    REASONING_ENCRYPTED_VALUE = "REASONING_ENCRYPTED_VALUE"
    SUBAGENT_STARTED = "SUBAGENT_STARTED"
    SUBAGENT_FINISHED = "SUBAGENT_FINISHED"
    SUBAGENT_ERROR = "SUBAGENT_ERROR"
```

## BaseEvent

`from ag_ui.core import BaseEvent`

所有事件都继承自 `BaseEvent` 类，该类提供所有事件类型共享的公共属性。

```python
class BaseEvent(ConfiguredBaseModel):
    type: EventType
    timestamp: Optional[int] = None
    raw_event: Optional[Any] = None
    metadata: Optional[Dict[str, Any]] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `type` | `EventType` | 事件类型（联合类型的鉴别字段） |
| `timestamp` | `Optional[int]` | 事件创建时的时间戳 |
| `raw_event` | `Optional[Any]` | 如果此事件经过转换，则为原始事件数据 |
| `metadata` | `Optional[Dict[str, Any]]` | 附加到事件上的额外信息 |

`metadata` 按键开放：任意 JSON 值都允许出现在某个键下，包括 `None`。对象可以缺失，但存在的对象绝不为 `None`——显式的 `null` 会被读回为缺失，因此简单的 `model_dump_json()` 可以往返保持一致。`EventEncoder` 使用 `exclude_none=True`，因此缺失的对象会从传输中省略，而不是输出为 `null`。`ag-ui` 键保留给 AG-UI 自用。

## 生命周期事件 {#lifecycle-events}

这些事件表示 Agent 运行的生命周期。

### RunStartedEvent

`from ag_ui.core import RunStartedEvent`

表示 Agent 运行的开始。

```python
class RunStartedEvent(BaseEvent):
    type: Literal[EventType.RUN_STARTED]
    thread_id: str
    run_id: str
    parent_run_id: Optional[str] = None
    input: Optional[RunAgentInput] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `thread_id` | `str` | 会话线程的 ID |
| `run_id` | `str` | Agent 运行的 ID |
| `parent_run_id` | `Optional[str]` | （可选）用于分支/时间旅行的谱系指针。如果存在，则指向同一线程中先前的一次运行 |
| `input` | `Optional[RunAgentInput]` | （可选）本次运行发送给 Agent 的确切输入负载。可以省略历史中已有的消息 |

### TokenUsage

`from ag_ui.core import TokenUsage`

携带在终止运行事件上的可复用、仅含数值的 token 使用量摘要。它有意只包含**提供方/模型**标签和 token 数量——不含提示词、补全内容、消息或标识符。计数遵循协议的[计量规则](../../../../spec/1.0/events/lifecycle/#token-usage)：输入和输出计数是总量，缓存和推理计数是其中的一部分，绝不额外累加。

```python
class TokenUsage(ConfiguredBaseModel):
    provider: Optional[str] = None
    model: Optional[str] = None
    input_tokens: Optional[int] = None
    output_tokens: Optional[int] = None
    total_tokens: Optional[int] = None
    reasoning_tokens: Optional[int] = None
    cached_input_tokens: Optional[int] = None
    cache_write_input_tokens: Optional[int] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `provider` | `Optional[str]` | 报告该使用量的提供方（例如 `openai`） |
| `model` | `Optional[str]` | 产生该使用量的模型 |
| `input_tokens` | `Optional[int]` | 所有输入 token，包含缓存读取和写入 |
| `output_tokens` | `Optional[int]` | 所有输出 token，包含推理 |
| `total_tokens` | `Optional[int]` | `input_tokens` 加上 `output_tokens` |
| `reasoning_tokens` | `Optional[int]` | 用于推理的输出 token；属于 `output_tokens` 的一部分 |
| `cached_input_tokens` | `Optional[int]` | 从提示词缓存读取的输入 token；属于 `input_tokens` 的一部分 |
| `cache_write_input_tokens` | `Optional[int]` | 写入提示词缓存的输入 token；属于 `input_tokens` 的一部分 |

### RunFinishedEvent

`from ag_ui.core import RunFinishedEvent`

表示 Agent 运行成功完成。

```python
class RunFinishedEvent(BaseEvent):
    type: Literal[EventType.RUN_FINISHED]
    thread_id: str
    run_id: str
    result: Optional[Any] = None
    usage: Optional[List[TokenUsage]] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `thread_id` | `str` | 会话线程的 ID |
| `run_id` | `str` | Agent 运行的 ID |
| `result` | `Optional[Any]` | Agent 运行的结果数据 |
| `usage` | `Optional[List[TokenUsage]]` | 本次运行按（提供方，模型）给出的 token 使用量（若已报告） |

### RunErrorEvent

`from ag_ui.core import RunErrorEvent`

表示 Agent 运行期间发生的错误。

```python
class RunErrorEvent(BaseEvent):
    type: Literal[EventType.RUN_ERROR]
    message: str
    code: Optional[str] = None
    usage: Optional[List[TokenUsage]] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message` | `str` | 错误消息 |
| `code` | `Optional[str]` | 错误代码 |
| `usage` | `Optional[List[TokenUsage]]` | 已完成模型调用产生的部分 token 使用量 |

### StepStartedEvent

`from ag_ui.core import StepStartedEvent`

表示 Agent 运行中某个步骤的开始。

```python
class StepStartedEvent(BaseEvent):
    type: Literal[EventType.STEP_STARTED]
    step_name: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `step_name` | `str` | 步骤名称 |

### StepFinishedEvent

`from ag_ui.core import StepFinishedEvent`

表示 Agent 运行中某个步骤的完成。

```python
class StepFinishedEvent(BaseEvent):
    type: Literal[EventType.STEP_FINISHED]
    step_name: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `step_name` | `str` | 步骤名称 |

## 文本消息事件 {#text-message-events}

这些事件表示会话中文本消息的生命周期。

### TextMessageStartEvent

`from ag_ui.core import TextMessageStartEvent`

表示文本消息的开始。

```python
class TextMessageStartEvent(BaseEvent):
    type: Literal[EventType.TEXT_MESSAGE_START]
    message_id: str
    role: Literal["assistant"]
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 消息的唯一标识符 |
| `role` | `Literal["assistant"]` | 角色始终为 "assistant" |

### TextMessageContentEvent

`from ag_ui.core import TextMessageContentEvent`

表示流式文本消息中的一段内容。

```python
class TextMessageContentEvent(BaseEvent):
    type: Literal[EventType.TEXT_MESSAGE_CONTENT]
    message_id: str
    delta: str  # Non-empty string

    def model_post_init(self, __context):
        if len(self.delta) == 0:
            raise ValueError("Delta must not be an empty string")
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 与 TextMessageStartEvent 中的 ID 匹配 |
| `delta` | `str` | 文本内容分块（非空） |

### TextMessageEndEvent

`from ag_ui.core import TextMessageEndEvent`

表示文本消息的结束。

```python
class TextMessageEndEvent(BaseEvent):
    type: Literal[EventType.TEXT_MESSAGE_END]
    message_id: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 与 TextMessageStartEvent 中的 ID 匹配 |

## 工具调用事件 {#tool-call-events}

这些事件表示 Agent 所发起工具调用的生命周期。

### ToolCallStartEvent

`from ag_ui.core import ToolCallStartEvent`

表示工具调用的开始。

```python
class ToolCallStartEvent(BaseEvent):
    type: Literal[EventType.TOOL_CALL_START]
    tool_call_id: str
    tool_call_name: str
    parent_message_id: Optional[str] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `tool_call_id` | `str` | 工具调用的唯一标识符 |
| `tool_call_name` | `str` | 被调用工具的名称 |
| `parent_message_id` | `Optional[str]` | 父消息的 ID |

### ToolCallArgsEvent

`from ag_ui.core import ToolCallArgsEvent`

表示工具调用的一段参数数据。

```python
class ToolCallArgsEvent(BaseEvent):
    type: Literal[EventType.TOOL_CALL_ARGS]
    tool_call_id: str
    delta: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `tool_call_id` | `str` | 与 ToolCallStartEvent 中的 ID 匹配 |
| `delta` | `str` | 参数数据分块 |

### ToolCallEndEvent

`from ag_ui.core import ToolCallEndEvent`

表示工具调用的结束。

```python
class ToolCallEndEvent(BaseEvent):
    type: Literal[EventType.TOOL_CALL_END]
    tool_call_id: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `tool_call_id` | `str` | 与 ToolCallStartEvent 中的 ID 匹配 |

### ToolCallResultEvent

`from ag_ui.core import ToolCallResultEvent`

提供工具调用执行的结果。

```python
class ToolCallResultEvent(BaseEvent):
    message_id: str
    type: Literal[EventType.TOOL_CALL_RESULT]
    tool_call_id: str
    content: str
    role: Optional[Literal["tool"]] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 此结果所属会话消息的 ID |
| `tool_call_id` | `str` | 与相应的 ToolCallStartEvent 中的 ID 匹配 |
| `content` | `str` | 工具执行的实际结果/输出内容 |
| `role` | `Optional[Literal["tool"]]` | 可选的角色标识符，工具结果通常为 "tool" |

## 状态管理事件 {#state-management-events}

这些事件用于管理 Agent 状态。

### StateSnapshotEvent

`from ag_ui.core import StateSnapshotEvent`

提供 Agent 状态的完整快照。

```python
class StateSnapshotEvent(BaseEvent):
    type: Literal[EventType.STATE_SNAPSHOT]
    snapshot: State
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `snapshot` | `State` | 完整的状态快照 |

### StateDeltaEvent

`from ag_ui.core import StateDeltaEvent`

使用 JSON Patch 提供 Agent 状态的部分更新。

```python
class StateDeltaEvent(BaseEvent):
    type: Literal[EventType.STATE_DELTA]
    delta: List[Any]  # JSON Patch (RFC 6902)
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `delta` | `List[Any]` | JSON Patch 操作数组 |

### MessagesSnapshotEvent

`from ag_ui.core import MessagesSnapshotEvent`

提供会话中所有消息的快照。

```python
class MessagesSnapshotEvent(BaseEvent):
    type: Literal[EventType.MESSAGES_SNAPSHOT]
    messages: List[Message]
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `messages` | `List[Message]` | 消息对象数组 |

### ActivitySnapshotEvent

`from ag_ui.core import ActivitySnapshotEvent`

传递活动消息的完整快照。

```python
class ActivitySnapshotEvent(BaseEvent):
    type: Literal[EventType.ACTIVITY_SNAPSHOT]
    message_id: str
    activity_type: str
    content: Any
    replace: bool = True
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 目标 `ActivityMessage` 的标识符 |
| `activity_type` | `str` | 活动鉴别符，例如 `"PLAN"` 或 `"SEARCH"` |
| `content` | `Any` | 描述完整活动状态的结构化负载 |
| `replace` | `bool`（默认 `True`） | 当为 `False` 时，如果已存在具有相同 ID 的消息，则忽略该快照 |

### ActivityDeltaEvent

`from ag_ui.core import ActivityDeltaEvent`

使用 JSON Patch 提供对活动快照的增量更新。

```python
class ActivityDeltaEvent(BaseEvent):
    type: Literal[EventType.ACTIVITY_DELTA]
    message_id: str
    activity_type: str
    patch: List[Any]
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 目标 `ActivityMessage` 的标识符 |
| `activity_type` | `str` | 与最近一次快照对应的活动鉴别符 |
| `patch` | `List[Any]` | 应用于结构化活动内容的 JSON Patch 操作 |

## 特殊事件 {#special-events}

### RawEvent

`from ag_ui.core import RawEvent`

用于透传来自外部系统的事件。

```python
class RawEvent(BaseEvent):
    type: Literal[EventType.RAW]
    event: Any
    source: Optional[str] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `event` | `Any` | 原始事件数据 |
| `source` | `Optional[str]` | 事件来源 |

### CustomEvent

`from ag_ui.core import CustomEvent`

用于应用特定的自定义事件。

```python
class CustomEvent(BaseEvent):
    type: Literal[EventType.CUSTOM]
    name: str
    value: Any
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `name` | `str` | 自定义事件的名称 |
| `value` | `Any` | 与该事件关联的值 |

## 推理事件 {#reasoning-events}

这些事件表示 Agent 内推理/思考过程的生命周期。推理事件允许 Agent 将内部思考过程暴露给前端，创建以 `"reasoning"` 角色持久保存在消息历史中的 `ReasoningMessage` 对象。

### ReasoningStartEvent

`from ag_ui.core import ReasoningStartEvent`

表示推理阶段的开始。这是一个透传事件，会通知订阅者，但不会创建消息。

```python
class ReasoningStartEvent(BaseEvent):
    type: Literal[EventType.REASONING_START]
    message_id: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 推理阶段的标识符 |

### ReasoningMessageStartEvent

`from ag_ui.core import ReasoningMessageStartEvent`

表示推理消息的开始。在消息历史中创建一个新的 `ReasoningMessage`。

```python
class ReasoningMessageStartEvent(BaseEvent):
    type: Literal[EventType.REASONING_MESSAGE_START]
    message_id: str
    role: Literal["reasoning"]
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 消息的唯一标识符 |
| `role` | `Literal["reasoning"]` | 角色始终为 "reasoning" |

### ReasoningMessageContentEvent

`from ag_ui.core import ReasoningMessageContentEvent`

表示流式推理消息中的一段内容。

```python
class ReasoningMessageContentEvent(BaseEvent):
    type: Literal[EventType.REASONING_MESSAGE_CONTENT]
    message_id: str
    delta: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 与 ReasoningMessageStartEvent 中的 ID 匹配 |
| `delta` | `str` | 推理内容分块 |

### ReasoningMessageEndEvent

`from ag_ui.core import ReasoningMessageEndEvent`

表示推理消息的结束。

```python
class ReasoningMessageEndEvent(BaseEvent):
    type: Literal[EventType.REASONING_MESSAGE_END]
    message_id: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 与 ReasoningMessageStartEvent 中的 ID 匹配 |

### ReasoningMessageChunkEvent

`from ag_ui.core import ReasoningMessageChunkEvent`

用于整条推理消息的便利事件，无需手动发出 `ReasoningMessageStart`/`ReasoningMessageEnd`。

```python
class ReasoningMessageChunkEvent(BaseEvent):
    type: Literal[EventType.REASONING_MESSAGE_CHUNK]
    message_id: Optional[str] = None  # required on first chunk for a message
    delta: Optional[str] = None
```

行为

* 便利性：某些消费者（例如 JS/TS 客户端）会自动将分块事件展开为标准的开始/内容/结束序列。
* 首个分块要求：给定消息的第一个分块必须包含 `message_id`。
* 流式传输：具有相同 `message_id` 的后续分块对应内容片段；在执行展开的客户端中，完成会触发隐式结束。

### ReasoningEndEvent

`from ag_ui.core import ReasoningEndEvent`

表示推理阶段的结束。这是一个透传事件，会通知订阅者，但不会修改消息。

```python
class ReasoningEndEvent(BaseEvent):
    type: Literal[EventType.REASONING_END]
    message_id: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `message_id` | `str` | 推理阶段的标识符 |

### ReasoningEncryptedValueEvent

`from ag_ui.core import ReasoningEncryptedValueEvent`

将加密值附加到消息或工具调用。发出此事件时，它会按 `entity_id` 找到引用的实体，并设置其 `encrypted_value` 字段。

```python
ReasoningEncryptedValueSubtype = Literal["tool-call", "message"]

class ReasoningEncryptedValueEvent(BaseEvent):
    type: Literal[EventType.REASONING_ENCRYPTED_VALUE]
    subtype: ReasoningEncryptedValueSubtype
    entity_id: str
    encrypted_value: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `subtype` | `ReasoningEncryptedValueSubtype` | 该值所属实体的类型 |
| `entity_id` | `str` | 要附加该值的工具调用或消息 ID |
| `encrypted_value` | `str` | 要附加到实体的加密值 |

## 子代理事件 {#subagent-events}

这些事件报告 Agent 将工作委派给子代理，因此前端可以把输出归因到产生它的子代理。归因本身通过大多数其他事件类型上的可选 `subagent_run_id` 传递。

`subagent_run_id` 标识的是**一次调用**，而不是可复用的子代理定义——同一个子代理运行两次会产生两个不同的值。完整模型参见[子代理](../../../../concepts/subagents/)。

在 Python 中字段名为 snake\_case，在传输时会序列化为 camelCase，因此 `subagent_run_id` 在 JSON 中显示为 `subagentRunId`。

### SubagentStartedEvent

`from ag_ui.core import SubagentStartedEvent`

宣布一次新的子代理调用，并为其命名以供显示。

```python
class SubagentStartedEvent(BaseEvent):
    type: Literal[EventType.SUBAGENT_STARTED]
    subagent_run_id: str
    name: str
    description: Optional[str] = None
    parent_subagent_run_id: Optional[str] = None
    parent_tool_call_id: Optional[str] = None
    parent_message_id: Optional[str] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `subagent_run_id` | `str` | 本次调用的不透明标识符 |
| `name` | `str` | 声明的子代理名称或类型，用于显示 |
| `description` | `str` | 可选描述 |
| `parent_subagent_run_id` | `str` | 嵌套时可选的外层子代理 |
| `parent_tool_call_id` | `str` | 可选，派生此子代理的工具调用 |
| `parent_message_id` | `str` | 可选，持有该工具调用的消息 |

### SubagentFinishedEvent

`from ag_ui.core import SubagentFinishedEvent`

将一次子代理调用标记为已完成。

```python
class SubagentFinishedEvent(BaseEvent):
    type: Literal[EventType.SUBAGENT_FINISHED]
    subagent_run_id: str
    result: Optional[Any] = None
    outcome: Optional[SubagentFinishedOutcome] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `subagent_run_id` | `str` | 与 `SubagentStartedEvent` 中的 id 匹配 |
| `result` | `Any` | 可选负载，对应 `RunFinishedEvent.result` |
| `outcome` | `Optional[SubagentFinishedOutcome]` | `SubagentFinishedSuccessOutcome` 与 `SubagentFinishedSuspendedOutcome`（带可选 `interrupt_ids`）的鉴别联合；`None` 表示成功（旧式读法）。Suspended 表示子代理已设检查点，等待外部输入；`interrupt_ids` 指明哪些运行级中断的应答可恢复它。 |

### SubagentErrorEvent

`from ag_ui.core import SubagentErrorEvent`

将一次子代理调用标记为失败。

```python
class SubagentErrorEvent(BaseEvent):
    type: Literal[EventType.SUBAGENT_ERROR]
    subagent_run_id: str
    message: str
    code: Optional[str] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `subagent_run_id` | `str` | 与 `SubagentStartedEvent` 中的 id 匹配 |
| `message` | `str` | 人类可读的错误消息 |
| `code` | `str` | 可选的错误代码 |

### 其他事件上的归因 {#attribution-on-other-events}

大多数事件类型都接受可选的 `subagent_run_id`。不带该字段的事件属于父 Agent，因此从不设置该字段的流的行为与子代理出现之前完全一致。

`RunStartedEvent`、`RunFinishedEvent` 和 `RunErrorEvent` 不可归因——它们描述的是整个运行。`MessagesSnapshotEvent` 则改为按消息携带归因。

`StateSnapshotEvent` 和 `StateDeltaEvent` 可以归因，但它们的归因是来源信息而非所有权——它记录是哪个子代理产生了更新。状态仍以运行为作用域，因此带归因的快照或增量与不带归因的一样，都会应用到该运行唯一的状态文档上。

## 已弃用的事件 {#deprecated-events}

> [!WARNING]
>
> `THINKING_*` 事件已弃用，并将在 1.0.0 版本中移除。新实现应改用
> `REASONING_*` 事件。

### 思考事件（已弃用） {#thinking-events-deprecated}

以下事件类型已弃用：

| 已弃用事件 | 替代项 |
| - | - |
| `THINKING_START` | `REASONING_START` |
| `THINKING_END` | `REASONING_END` |
| `THINKING_TEXT_MESSAGE_START` | `REASONING_MESSAGE_START` |
| `THINKING_TEXT_MESSAGE_CONTENT` | `REASONING_MESSAGE_CONTENT` |
| `THINKING_TEXT_MESSAGE_END` | `REASONING_MESSAGE_END` |

详细的迁移指导参见[推理迁移](../../../../concepts/reasoning/#migration-from-thinking-events)。

## 事件鉴别 {#event-discrimination}

`from ag_ui.core import Event`

SDK 使用 Pydantic 的鉴别联合进行事件校验：

```python
Event = Annotated[
    Union[
        TextMessageStartEvent,
        TextMessageContentEvent,
        TextMessageEndEvent,
        ToolCallStartEvent,
        ToolCallArgsEvent,
        ToolCallEndEvent,
        ToolCallResultEvent,
        StateSnapshotEvent,
        StateDeltaEvent,
        MessagesSnapshotEvent,
        ActivitySnapshotEvent,
        ActivityDeltaEvent,
        RawEvent,
        CustomEvent,
        RunStartedEvent,
        RunFinishedEvent,
        RunErrorEvent,
        StepStartedEvent,
        StepFinishedEvent,
        ReasoningStartEvent,
        ReasoningMessageStartEvent,
        ReasoningMessageContentEvent,
        ReasoningMessageEndEvent,
        ReasoningMessageChunkEvent,
        ReasoningEndEvent,
        ReasoningEncryptedValueEvent,
    ],
    Field(discriminator="type")
]
```

这允许在运行时校验事件，并在开发时进行类型检查。

### TextMessageChunkEvent

用于整条文本消息的便利事件，无需手动发出 `TextMessageStart`/`TextMessageEnd`。

```python
from ag_ui.core import TextMessageChunkEvent

class TextMessageChunkEvent(BaseEvent):
    type: Literal[EventType.TEXT_MESSAGE_CHUNK]
    message_id: Optional[str] = None  # required on first chunk for a message
    role: Optional[TextMessageRole] = None  # defaults to "assistant" in JS client
    delta: Optional[str] = None
```

行为

* 便利性：某些消费者（例如 JS/TS 客户端）会自动将分块事件展开为标准的开始/内容/结束序列，使生产者在使用分块时可以省略显式的开始/结束事件。
* 首个分块要求：给定消息的第一个分块必须包含 `message_id`。
* 流式传输：具有相同 `message_id` 的后续分块对应内容片段；在执行展开的客户端中，完成会触发隐式结束。

### ToolCallChunkEvent

用于工具调用的便利事件，无需手动发出 `ToolCallStart`/`ToolCallEnd`。

```python
from ag_ui.core import ToolCallChunkEvent

class ToolCallChunkEvent(BaseEvent):
    type: Literal[EventType.TOOL_CALL_CHUNK]
    tool_call_id: Optional[str] = None      # required on first chunk
    tool_call_name: Optional[str] = None    # required on first chunk
    parent_message_id: Optional[str] = None
    delta: Optional[str] = None
```

行为

* 便利性：消费者可以将分块序列展开为标准的开始/参数/结束三件套（JS/TS 客户端会自动执行此操作）。
* 首个分块要求：在第一个分块上同时包含 `tool_call_id` 和 `tool_call_name`。
* 流式传输：具有相同 `tool_call_id` 的后续分块对应参数片段；在执行展开的客户端中，完成会触发隐式结束。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/python/core/events)
