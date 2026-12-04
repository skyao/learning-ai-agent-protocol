---
title: "ACP 提示轮次"
linkTitle: "提示轮次"
weight: 50
date: 2026-12-04
description: >
  session/prompt、session/update 的全部更新类型、停止原因、取消和内容块
---

> 资料来源：[Prompt Turn](https://agentclientprotocol.com/protocol/v1/prompt-turn)、[Content](https://agentclientprotocol.com/protocol/v1/content)，2026-12-04 用规范仓库 [agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) 的 `docs/` 源文件核对。

> v2 的变化：`session/prompt` 的响应只确认"消息已插入对话"（返回 `messageId`），一轮的进度和结束改由 `state_update` 通知报告，停止原因也挪到那里。见 [v2](../v2/#最大的变化提示不再占有整轮)。

## 一轮的样子

```mermaid
sequenceDiagram
    actor U as 用户
    participant C as 编辑器
    participant A as Agent
    U->>C: 输入"给登录接口加单元测试"
    C->>A: session/prompt（sessionId, prompt）
    A--)C: session/update: plan（3 个步骤）
    A--)C: session/update: agent_thought_chunk
    A--)C: session/update: tool_call（读取 auth.ts，kind=read）
    A->>C: fs/read_text_file
    C-->>A: content
    A--)C: session/update: tool_call_update（completed）
    A--)C: session/update: tool_call（新建测试文件，kind=edit，diff）
    A->>C: session/request_permission
    C->>U: 显示 diff，询问是否允许
    U->>C: 允许
    C-->>A: selected: allow_once
    A--)C: session/update: tool_call_update（completed）
    A--)C: session/update: agent_message_chunk（"已添加 3 个测试……"）
    A-->>C: stopReason: end_turn
```

## session/prompt

```json
{
  "method": "session/prompt",
  "params": {
    "sessionId": "sess_abc123",
    "prompt": [
      { "type": "text", "text": "给登录接口加单元测试" },
      { "type": "resource_link", "uri": "file:///home/user/project/src/auth.ts", "name": "auth.ts" }
    ]
  }
}
```

客户端必须遵守 Agent 声明的 `promptCapabilities`（例如没声明 `image` 就不能发图片）。这个请求会一直等到整轮结束才返回，结果只有一个停止原因：

| stopReason | 含义 |
|---|---|
| `end_turn` | 模型完成，不再请求工具 |
| `max_tokens` | 达到 token 上限 |
| `max_turn_requests` | 一轮中模型请求次数过多 |
| `refusal` | Agent 拒绝继续 |
| `cancelled` | 客户端取消了这一轮 |

## session/update

过程中的一切都通过 `session/update` 通知推给编辑器，`sessionUpdate` 字段区分类型：

| 类别 | sessionUpdate | 说明 |
|---|---|---|
| 消息 | `user_message_chunk` | 用户消息片段（主要用于 `session/load` 重放历史） |
| | `agent_message_chunk` | Agent 回复片段 |
| | `agent_thought_chunk` | Agent 思考过程片段 |
| 工具 | `tool_call` / `tool_call_update` | 见 [工具调用](../tool-calls/) |
| 计划 | `plan` | 完整的执行计划 |
| | `plan_update` / `plan_removed` | 按 `planId` 管理多个计划（需要客户端 `plan` 能力） |
| 会话状态 | `available_commands_update` | 可用的斜杠命令 |
| | `current_mode_update` | 当前模式变化 |
| | `config_option_update` | 配置项变化 |
| | `session_info_update` | 会话信息（如标题）变化 |
| | `usage_update` | token 用量：`used`、`size`（必填），可选 `cost`（`amount` + `currency`，如 `USD` 或 `credits`） |
| 通知 | `notice` | 提示信息：`severity`（`info` / `warning` / `error`）、`title`、`description`；不重放，error 级别也不会让请求失败 |
| 压缩 | `compaction_update` / `compaction_summary_chunk` | 上下文压缩进度：`compactionId`、`status`（`in_progress` / `completed` / `failed` / `cancelled`）、`summary` |
| 子 Agent | `subagent_update`、`session_message`、`session_message_chunk` | 需要客户端 `subagents` 能力 |

消息片段可以带 `messageId`，相同 ID 属于同一条消息。

## 取消

```mermaid
sequenceDiagram
    participant C as 编辑器
    participant A as Agent
    C->>A: session/prompt
    A--)C: session/update …
    A->>C: session/request_permission（等待中）
    Note over C: 用户点击"停止"
    C--)A: session/cancel（通知）
    C-->>A: request_permission 的结果：cancelled
    Note over C: 把未完成的工具调用标为 cancelled
    A->>A: 停止模型和工具，捕获中断异常
    A-->>C: session/prompt 结果：stopReason=cancelled
```

- `session/cancel` 是**通知**，只带 `sessionId`
- 客户端必须用 `cancelled` 回应所有挂起的权限请求，应把未完成的工具调用标为已取消
- Agent 必须以 `stopReason: "cancelled"` 正常返回 `session/prompt`，而**不是**返回一个错误

## 内容块

ACP 的 `ContentBlock` 是 MCP（2025-06-18）内容块的超集，Agent 可以把 MCP 工具的输出原样转发。

| type | 主要字段 | 支持要求 |
|---|---|---|
| `text` | `text`、`annotations` | 基线，所有 Agent 必须支持；客户端应按 Markdown 渲染 |
| `resource_link` | `uri`、`name`（必填），`mimeType`、`title`、`description`、`size` | 基线 |
| `resource` | 内嵌资源：`{uri, text}` 或 `{uri, blob}` | 需要 `embeddedContext`；这是附带上下文（如 @ 引用文件）的首选方式 |
| `image` | `data`（base64）、`mimeType`、`uri`（ACP 新增，可选） | 需要 `image` |
| `audio` | `data`、`mimeType` | 需要 `audio` |

`resource_link` 只给引用，Agent 自己去读；`resource` 直接把内容带上，能包含编辑器中**尚未保存**的修改。
