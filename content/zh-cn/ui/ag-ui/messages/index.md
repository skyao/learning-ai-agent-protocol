---
title: "AG-UI 消息"
linkTitle: "消息"
weight: 40
date: 2026-12-01
description: >
  AG-UI 的 7 种消息角色、多模态内容和工具调用表示
---

> 资料来源：[Messages](https://docs.ag-ui.com/concepts/messages)、[Core Types](https://docs.ag-ui.com/sdk/js/core/types)，2026-12 查阅。

事件是"过程"，消息是"结果"。流式事件最终会累积成消息，消息历史在下一次运行时通过 `RunAgentInput.messages` 送回 Agent。

## 消息角色

| 角色 | 类型 | 主要字段 | 说明 |
|---|---|---|---|
| `user` | UserMessage | `content: string \| ContentPart[]`、`name?` | 支持多模态 |
| `assistant` | AssistantMessage | `content?`、`name?`、`toolCalls?`、`encryptedContent?` | 可以只有工具调用、没有文本 |
| `system` | SystemMessage | `content`、`name?` | |
| `developer` | DeveloperMessage | `content`、`name?` | 开发 / 调试用 |
| `tool` | ToolMessage | `content`、`toolCallId`、`error?`、`encryptedValue?` | 工具结果；`error` 表示执行失败 |
| `reasoning` | ReasoningMessage | `content`、`encryptedValue?` | 推理摘要，**会**在后续轮次送回 Agent |
| `activity` | ActivityMessage | `activityType`、`content: Record<string, any>` | 只在前端显示，**不会**送回 Agent |

所有消息都有 `id` 和可选的 `metadata`。

## 多模态内容

`UserMessage.content` 可以是字符串，也可以是 `ContentPart` 数组：

```typescript
type ContentPart = TextPart | ImagePart | AudioPart | VideoPart | DocumentPart

type TextPart = { type: "text"; text: string }
// ImagePart / AudioPart / VideoPart / DocumentPart:
//   { type: "image" | "audio" | "video" | "document"; source: PartSource; metadata? }

type PartSource =
  | { type: "data"; value: string; mimeType: string }      // 内联数据（如 base64）
  | { type: "url";  value: string; mimeType?: string }     // URL
  | { type: "file"; value: string; provider?: string; mimeType?: string }
    // 模型提供方签发的文件句柄，不透明，客户端不去获取
```

## 工具调用的表示

与 OpenAI 的格式几乎一致，方便和各家模型 API 互转：

```typescript
interface ToolCall {
  id: string
  type: "function"
  function: { name: string; arguments: string }  // arguments 是 JSON 字符串
}
```

一轮完整的工具调用在消息历史中表现为：

```json
[
  { "id": "msg_1", "role": "user", "content": "24 乘以 7 是多少？" },
  { "id": "msg_2", "role": "assistant", "content": "我来算一下。",
    "toolCalls": [{ "id": "call_1", "type": "function",
      "function": { "name": "calculate", "arguments": "{\"expression\":\"24 * 7\"}" } }] },
  { "id": "msg_3", "role": "tool", "content": "168", "toolCallId": "call_1" },
  { "id": "msg_4", "role": "assistant", "content": "24 × 7 = 168。" }
]
```

## 消息同步

两条路：

- **流式**：`TEXT_MESSAGE_*`、`TOOL_CALL_*`、`REASONING_MESSAGE_*` 事件逐步构建消息
- **快照**：`MESSAGES_SNAPSHOT` 一次性给出完整历史，用于初始化、断线后重同步、重大变化后校准
