---
title: "概述"
linkTitle: "概述"
weight: 10
date: 2026-12-02
description: >
  关于编码 Agent 用户交互协议事件的文档。
---

> 关于编码 Agent 用户交互协议事件的文档

```bash
pip install ag-ui-protocol
```

## 事件编码器 {#event-encoder}

Agent 用户交互协议使用流式方式将事件从 Agent 发送到客户端。`EventEncoder` 类提供将事件编码为可通过 HTTP 发送的格式的功能。

## EventEncoder

`from ag_ui.encoder import EventEncoder`

`EventEncoder` 类负责将 `BaseEvent` 对象编码为可传输给客户端的字符串表示。

```python
from ag_ui.core import BaseEvent
from ag_ui.encoder import EventEncoder

# Initialize the encoder
encoder = EventEncoder()

# Encode an event
encoded_event = encoder.encode(event)
```

### 用法 {#usage}

`EventEncoder` 通常用于 HTTP 处理器中，将事件对象转换为数据流。当前实现将事件编码为 Server-Sent Events（SSE），客户端可以使用 EventSource API 消费。

### 方法 {#methods}

#### `__init__(accept: str = None)`

创建一个新的编码器实例。

| 参数 | 类型 | 描述 |
| - | - | - |
| `accept` | `str`（可选） | 客户端接受的内容类型 |

#### `encode(event: BaseEvent) -> str`

将事件编码为字符串表示。

| 参数 | 类型 | 描述 |
| - | - | - |
| `event` | `BaseEvent` | 要编码的事件 |

**返回**：以 SSE 格式表示事件的字符串。

### 示例 {#example}

```python
from ag_ui.core import TextMessageContentEvent, EventType
from ag_ui.encoder import EventEncoder

# Create an event
event = TextMessageContentEvent(
    type=EventType.TEXT_MESSAGE_CONTENT,
    message_id="msg_123",
    delta="Hello, world!"
)

# Initialize the encoder
encoder = EventEncoder()

# Encode the event
encoded_event = encoder.encode(event)
print(encoded_event)
# Output: data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"msg_123","delta":"Hello, world!"}\n\n
```

### 实现细节 {#implementation-details}

在内部，编码器将事件转换为 JSON，并按以下结构将其格式化为 Server-Sent Events：

```
data: {json-serialized event}\n\n
```

这种格式允许客户端接收连续的事件流，并在事件到达时进行处理。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/python/encoder/overview)
