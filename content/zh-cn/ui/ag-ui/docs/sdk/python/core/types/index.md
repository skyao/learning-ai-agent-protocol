---
title: "类型"
linkTitle: "类型"
weight: 20
date: 2026-12-02
description: >
  Agent 用户交互协议 Python SDK 中使用的核心类型文档。
---

> Agent 用户交互协议 Python SDK 中使用的核心类型文档


Agent 用户交互协议 Python SDK 建立在一组核心类型之上，这些类型代表了整个系统中使用的基础结构。本页记录这些类型及其属性。

## RunAgentInput

`from ag_ui.core import RunAgentInput`

运行 Agent 的输入参数。在 HTTP API 中，这是 `POST` 请求的请求体。

`tools` 包含客户端为本次运行提供的工具。后端定义的工具应保留在后端 Agent 或框架配置中，并可以通过 Agent 能力单独公布。

```python
class RunAgentInput(ConfiguredBaseModel):
    thread_id: str
    run_id: str
    parent_run_id: Optional[str] = None
    state: Any = None  # optional: absent means "no state"; a bare null reads as absent
    messages: List[Message]
    tools: List[Tool]
    context: List[Context]
    forwarded_props: Any
    resume: Optional[List[ResumeEntry]] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `thread_id` | `str` | 会话线程的 ID |
| `run_id` | `str` | 当前运行的 ID |
| `parent_run_id` | `Optional[str]` | （可选）派生本次运行的父运行 ID |
| `state` | `Any` | （可选）Agent 的当前状态；缺失表示“无状态”，裸 `null` 也按缺失读取 |
| `messages` | `List[Message]` | 会话中的消息列表 |
| `tools` | `List[Tool]` | 本次运行可用的、由客户端提供的工具 |
| `context` | `List[Context]` | 提供给 Agent 的上下文对象列表 |
| `forwarded_props` | `Any` | 转发给 Agent 的附加属性 |
| `resume` | `Optional[List[ResumeEntry]]` | 用于恢复以中断结果结束的运行，按中断逐项给出的响应 |

## ResumeEntry

`from ag_ui.core import ResumeEntry`

`RunAgentInput.resume` 中按中断逐项给出的响应，用于回应上一次运行中的某个中断。完整的恢复约定参见[中断](../../../../concepts/interrupts/#resuming-a-run)。

```python
class ResumeEntry(GeneratedBaseModel):
    interrupt_id: str
    status: ResumeStatus  # "resolved" | "cancelled"
    payload: Optional[Any] = None
    metadata: Optional[Metadata] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `interrupt_id` | `str` | 本条记录所对应的中断 ID |
| `status` | `ResumeStatus` | 用户已响应则为 `"resolved"`，放弃则为 `"cancelled"` |
| `payload` | `Optional[Any]` | 响应本身，会依据中断的 `response_schema` 进行校验 |
| `metadata` | `Optional[Dict[str, Any]]` | 关于该响应的信封数据——签名、路由键——绝不是答案本身 |

`metadata` 遵循协议中其他所有位置元数据的相同约定：键开放，任意 JSON 值都允许出现在某个键下，包括 `None`；对象本身可以缺失或在传输中是映射，但绝不为 `null`；`ag-ui` 键保留。恢复条目是请求字段，因此不会向其中合并任何内容；参见[元数据](../../../../concepts/metadata/#resume-entries)。

## 消息类型 {#message-types}

SDK 包含若干消息类型，用于表示系统中不同种类的消息。

> [!NOTE]
>
> 每种消息类型都携带一个可选的 `metadata` 对象（`Optional[Dict[str,
>     Any]]`），`ToolCall` 也是如此。为简洁起见，下面的按类型表格中省略了它们。它
> 按需键开放——任意 JSON 值都允许出现在某个键下，包括 `None`——对象本身可以缺
> 失，但绝不为 `None`。`ag-ui` 键保留给 AG-UI 自用。消息从事件构建时会累积元
> 数据，工具调用事件则会累积到工具调用本身；合并规则参见[元数据](../../../../concepts/metadata/)。

### Role

`from ag_ui.core import Role`

表示消息发送者可能具有的角色。

```python
Role = Literal["developer", "system", "assistant", "user", "tool", "activity", "reasoning"]
```

### DeveloperMessage

`from ag_ui.core import DeveloperMessage`

表示来自开发者的消息。

```python
class DeveloperMessage(BaseMessage):
    role: Literal["developer"]
    content: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `str` | 消息的唯一标识符 |
| `role` | `Literal["developer"]` | 消息发送者的角色，固定为 "developer" |
| `content` | `str` | 消息的文本内容（必填） |
| `name` | `Optional[str]` | 发送者的可选名称 |

### SystemMessage

`from ag_ui.core import SystemMessage`

表示系统消息。

```python
class SystemMessage(BaseMessage):
    role: Literal["system"]
    content: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `str` | 消息的唯一标识符 |
| `role` | `Literal["system"]` | 消息发送者的角色，固定为 "system" |
| `content` | `str` | 消息的文本内容（必填） |
| `name` | `Optional[str]` | 发送者的可选名称 |

### AssistantMessage

`from ag_ui.core import AssistantMessage`

表示来自助手的消息。

```python
class AssistantMessage(BaseMessage):
    role: Literal["assistant"]
    content: Optional[str] = None
    tool_calls: Optional[List[ToolCall]] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `str` | 消息的唯一标识符 |
| `role` | `Literal["assistant"]` | 消息发送者的角色，固定为 "assistant" |
| `content` | `Optional[str]` | 消息的文本内容 |
| `name` | `Optional[str]` | 发送者的名称 |
| `tool_calls` | `Optional[List[ToolCall]]` | 该消息中发起的工具调用 |

### UserMessage

`from ag_ui.core import UserMessage`

表示来自用户的消息。

```python
class UserMessage(BaseMessage):
    role: Literal["user"]
    content: Union[str, List["ContentPart"]]
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `str` | 消息的唯一标识符 |
| `role` | `Literal["user"]` | 消息发送者的角色，固定为 "user" |
| `content` | `Union[str, List["ContentPart"]]` | 纯文本字符串，或有序的多模态片段列表 |
| `name` | `Optional[str]` | 发送者的可选名称 |

### PartSource

表示非文本片段是如何提供的。

```python
PartSource = Annotated[
    Union[DataSource, UrlSource, FileSource],
    Field(discriminator="type"),
]

class DataSource(ConfiguredBaseModel):
    type: Literal["data"]
    value: str
    mime_type: str

class UrlSource(ConfiguredBaseModel):
    type: Literal["url"]
    value: str
    mime_type: Optional[str] = None

class FileSource(ConfiguredBaseModel):
    type: Literal["file"]
    value: str  # the handle, exactly as the provider issued it
    provider: Optional[str] = None  # who issued it, e.g. "openai", "anthropic", "google"
    mime_type: Optional[str] = None
```

`FileSource` 指向已经存在于模型提供方那里的字节——OpenAI 或 Anthropic 的文件 ID、Gemini 的文件 URI。不会获取任何内容，`value` 是不透明的：Agent 将它交给自己的提供方，或丢弃该片段，绝不会把它当作 URL 处理。

### TextPart

表示用户消息或工具结果中的文本片段。

```python
class TextPart(ConfiguredBaseModel):
    type: Literal["text"]
    id: Optional[str] = None
    text: str
    metadata: Optional[Any] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `type` | `Literal["text"]` | 标识片段类型 |
| `id` | `Optional[str]` | 在其消息内标识该片段 |
| `text` | `str` | 文本内容 |
| `metadata` | `Optional[Any]` | 关于该片段的额外信息，例如搜索命中的来源和标题 |

### BinaryInputContent

表示二进制数据，例如图像、音频或文件。

```python
class BinaryInputContent(ConfiguredBaseModel):
    type: Literal["binary"]
    mime_type: str
    id: Optional[str] = None
    url: Optional[str] = None
    data: Optional[str] = None
    filename: Optional[str] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `type` | `Literal["binary"]` | 标识片段类型 |
| `mime_type` | `str` | MIME 类型，例如 `"image/png"` |
| `id` | `Optional[str]` | 对先前上传内容的引用 |
| `url` | `Optional[str]` | 可获取该内容的远程 URL |
| `data` | `Optional[str]` | Base64 编码的内容 |
| `filename` | `Optional[str]` | 可选的文件名提示 |

> **校验：** `id`、`url` 或 `data` 中必须至少提供一个。
>
> **已弃用：** `BinaryInputContent` 仍作为临时兼容模型提供。请优先使用下面的按模态划分的片段。

### ImagePart / AudioPart / VideoPart / DocumentPart

```python
class ImagePart(ConfiguredBaseModel):
    type: Literal["image"]
    id: Optional[str] = None
    source: PartSource
    metadata: Optional[Any] = None

class AudioPart(ConfiguredBaseModel):
    type: Literal["audio"]
    id: Optional[str] = None
    source: PartSource
    metadata: Optional[Any] = None

class VideoPart(ConfiguredBaseModel):
    type: Literal["video"]
    id: Optional[str] = None
    source: PartSource
    metadata: Optional[Any] = None

class DocumentPart(ConfiguredBaseModel):
    type: Literal["document"]
    id: Optional[str] = None
    source: PartSource
    metadata: Optional[Any] = None
```

### ToolMessage

`from ag_ui.core import ToolMessage`

表示来自工具的消息。

```python
class ToolMessage(ConfiguredBaseModel):
    id: str
    role: Literal["tool"]
    content: Union[str, List[ContentPart]]
    tool_call_id: str
    error: Optional[str] = None
    encrypted_value: Optional[str] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `str` | 消息的唯一标识符 |
| `content` | `str` | 消息的文本内容 |
| `role` | `Literal["tool"]` | 消息发送者的角色，固定为 "tool" |
| `tool_call_id` | `str` | 该消息所响应的工具调用 ID |
| `error` | `Optional[str]` | 工具调用失败时的错误消息 |
| `encrypted_value` | `Optional[str]` | 通过签名附加的可选加密值 |

### ActivityMessage

`from ag_ui.core import ActivityMessage`

表示聊天消息之间发出的结构化活动进度。

```python
class ActivityMessage(ConfiguredBaseModel):
    id: str
    role: Literal["activity"]
    activity_type: str
    content: Dict[str, Any]
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `str` | 活动消息的唯一标识符 |
| `role` | `Literal["activity"]` | 固定鉴别符，将该消息标识为活动 |
| `activity_type` | `str` | 用于选择渲染器的活动鉴别符 |
| `content` | `Dict[str, Any]` | 表示活动状态的结构化负载 |

### ReasoningMessage

`from ag_ui.core import ReasoningMessage`

表示来自 Agent 内部思考过程的推理/思考消息。

```python
class ReasoningMessage(ConfiguredBaseModel):
    id: str
    role: Literal["reasoning"]
    content: str
    encrypted_value: Optional[str] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `str` | 推理消息的唯一标识符 |
| `role` | `Literal["reasoning"]` | 固定鉴别符，标识推理角色 |
| `content` | `str` | 推理/思考内容 |
| `encrypted_value` | `Optional[str]` | 通过签名附加的可选加密值 |

### Message

`from ag_ui.core import Message`

表示系统中任意类型消息的联合类型。

```python
Message = Annotated[
    Union[
        DeveloperMessage,
        SystemMessage,
        AssistantMessage,
        UserMessage,
        ToolMessage,
        ActivityMessage,
        ReasoningMessage,
    ],
    Field(discriminator="role")
]
```

### ToolCall

`from ag_ui.core import ToolCall`

表示 Agent 发起的工具调用。

```python
class ToolCall(ConfiguredBaseModel):
    id: str
    type: Literal["function"]
    function: FunctionCall
    encrypted_value: Optional[str] = None
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `id` | `str` | 工具调用的唯一标识符 |
| `type` | `Literal["function"]` | 工具调用的类型，始终为 "function" |
| `function` | `FunctionCall` | 关于被调用函数的详细信息 |
| `encrypted_value` | `Optional[str]` | 通过签名附加的可选加密值 |

#### FunctionCall

`from ag_ui.core import FunctionCall`

表示工具调用中的函数名和参数。

```python
class FunctionCall(ConfiguredBaseModel):
    name: str
    arguments: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `name` | `str` | 要调用的函数名称 |
| `arguments` | `str` | 函数参数的 JSON 编码字符串 |

## Context

`from ag_ui.core import Context`

表示提供给 Agent 的一条上下文信息。

```python
class Context(ConfiguredBaseModel):
    description: str
    value: str
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `description` | `str` | 对该上下文所代表内容的描述 |
| `value` | `str` | 实际的上下文值 |

## Tool

`from ag_ui.core import Tool`

定义 Agent 可以调用的工具。

```python
class Tool(ConfiguredBaseModel):
    name: str
    description: str
    parameters: Any  # JSON Schema
```

| 属性 | 类型 | 描述 |
| - | - | - |
| `name` | `str` | 工具名称 |
| `description` | `str` | 工具功能的描述 |
| `parameters` | `Any` | 定义工具参数的 JSON Schema |

## State

`from ag_ui.core import State`

表示 Agent 在执行期间的状态。

```python
State = Any
```

状态类型是灵活的，可以保存 Agent 实现所需的任何数据结构。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/python/core/types)
