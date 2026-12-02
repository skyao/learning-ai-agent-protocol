---
title: "状态与会话"
linkTitle: "状态与会话"
weight: 70
date: 2026-12-02
description: >
  共享状态的结构与读写、消息历史以谁为准、断线重连、会话分支
---

## 共享状态

### 结构

```json
{
  "agent": {
    "id": "pi",
    "model": { "provider": "anthropic", "id": "claude-sonnet-5-5" },
    "thinkingLevel": "medium",
    "mode": null
  },
  "available": {
    "models": [{ "provider": "anthropic", "id": "claude-sonnet-5-5" }],
    "thinkingLevels": ["off", "low", "medium", "high"]
  },
  "queue": { "steering": [], "followUp": [] },
  "usage": {
    "tokens": { "input": 12030, "output": 1880, "cacheRead": 9000, "total": 22910 },
    "cost": 0.042,
    "context": { "tokens": 22910, "window": 200000, "percent": 11.5 }
  },
  "session": { "name": "给 utils 加单测", "compacting": false },
  "workspace": { "cwd": "workspaces/t-123" }
}
```

| 字段 | pi 来源 | dsh（ACP）来源 |
|---|---|---|
| `agent.model`、`agent.thinkingLevel` | `get_state` | — |
| `agent.mode` | — | `current_mode_update` |
| `available` | `get_available_models`、`get_available_thinking_levels` | `session/new` 返回的模式与配置项 |
| `queue` | `queue_update` | — |
| `usage` | `get_session_stats`（每次 `turn_end` 后拉一次） | — |
| `session` | `session_info_changed`、`compaction_*` | — |

不放进状态的：API key、文件内容、工具结果。状态会在每次 run 时被前端完整送回，越小越好，而且 AG-UI 明确要求不要放敏感数据。

### 网关怎么产生快照和增量

- 每个 thread 在网关内存里保留一份"当前状态"
- 每次 run 开始时发一次 `STATE_SNAPSHOT`，建立基线
- 之后原生事件更新内存状态，用 `fast-json-patch` 的 `compare(old, new)` 算出 patch，发 `STATE_DELTA`
- 遇到中断、重连时重新发 `STATE_SNAPSHOT`

### 读写：前端改状态 → Agent 生效

AG-UI 的状态是双向的：前端可以改状态，下一次 run 通过 `RunAgentInput.state` 送回去。demo 用这个机制切换模型：

```mermaid
sequenceDiagram
    participant C as 前端
    participant G as 网关
    participant P as pi
    Note over C: 用户在状态栏把模型切到 B<br/>本地状态 agent.model = B
    C->>G: run（state.agent.model = B, messages 末尾是新问题）
    G->>G: 与内存状态比较：model A → B
    G->>P: set_model（B）
    P-->>G: 成功
    G-->>C: RUN_STARTED、STATE_SNAPSHOT（model = B）
    G->>P: prompt（新问题）
```

规则：

- 只有 `agent.model`、`agent.thinkingLevel`、`agent.mode` 这几个字段是前端**可写**的，其他字段前端写了也忽略，以网关为准
- 设置失败（比如模型不存在）时，`STATE_SNAPSHOT` 发回真实值，再发一个 `CUSTOM { name: "demo:config_rejected" }` 说明原因
- 也可以不等发消息就立即生效：前端发一个不带新消息的 run，网关只应用配置，发 `STATE_SNAPSHOT` 后立刻 `RUN_FINISHED`。这能练到"运行不一定有消息"这一点

## 消息历史以谁为准

由每个 Agent 的历史模式决定（`agent` / `mirror` / `gateway`），详见 [网关配置](../gateway-config/)。下面是 `agent` 模式（pi、dsh）的细节：

| 场景 | 处理 |
|---|---|
| 正常发消息 | 只取 `messages` 里新的 user 消息（tool 消息用于前端工具）；前端传来的其余历史忽略 |
| 打开历史会话 | 网关调用 pi `get_messages` / ACP `session/load`，转成 `MESSAGES_SNAPSHOT` |
| 中断前 | 发一次 `MESSAGES_SNAPSHOT` 作为恢复点 |
| 上下文压缩后 | pi 的 `get_messages` 不包含压缩前的历史，但前端已经显示过的消息不应该消失，所以压缩后**不**发快照；只用活动消息提示"已压缩" |

pi 消息 → AG-UI 消息的转换规则（需要对照 pi 的 `message-types.md` 核实字段）：

| pi | AG-UI |
|---|---|
| user 消息（文本 + 图片） | `UserMessage`，图片转 `ImagePart { source: { type: "data" } }` |
| assistant 消息的每个 text 块 | 一条 `AssistantMessage`，id 为 `<pi 消息 id>:<contentIndex>` |
| assistant 消息的 thinking 块 | `ReasoningMessage` |
| assistant 消息的 toolCall 块 | 挂在前一条 `AssistantMessage` 的 `toolCalls` 上；如果没有前一条文本，就生成一条 content 为空的 `AssistantMessage` |
| 工具结果 | `ToolMessage { toolCallId, content, error? }` |

ID 规则和流式时完全一致（见 [pi 适配器](../pi-adapter/)），保证快照能覆盖流式结果，而不是多出一份。

## 断线重连

AG-UI 1.0 没有标准的"重新挂上正在进行的运行"的接口，demo 用控制接口实现：

1. 网关给每个 thread 维护事件环形缓冲，每个 AG-UI 事件带递增序号，序号放在 SSE 的 `id:` 字段里
2. 前端断线后调用 `GET /api/threads/:id/stream?after=<最后收到的序号>`
3. 缓冲里还能找到这个序号：从下一个事件开始补发，然后接上实时事件
4. 找不到（缓冲已经滚动掉）：先发 `MESSAGES_SNAPSHOT` + `STATE_SNAPSHOT`，再接实时事件
5. thread 处于 Interrupted：补发快照和最近一次的 `RUN_FINISHED(interrupt)`，前端重新显示审批框

前端处理补发的事件时用的是同一个 reducer，不需要额外逻辑。这也是 AG-UI 事件"可重放"的好处。

## 会话分支

pi 的会话是一棵树，可以从某条用户消息分出一个新会话。映射到 AG-UI：

- 用户在某条消息上点"从这里分支"→ `POST /api/threads/:id/fork { messageId }`
- 网关找到对应的 pi 条目（`get_fork_messages` 返回 `entryId` 和文本），调用 `fork`
- 分出的新会话作为**新 thread**，记录 `parent_thread_id`
- 新 thread 的第一个 run 带 `parentRunId` = 原 thread 中被分支的那个 run，前端据此在会话列表里画出分支关系
- 分支后先发 `MESSAGES_SNAPSHOT`（截止到分支点的历史），pi 的 `fork` 会返回那条用户消息的文本，前端把它放回输入框

"重新生成最后一条回复"也走同一条路：从最后一条用户消息分支，然后直接重发。

dsh：ACP 没有 fork，分支按钮置灰。`gateway` 模式的 Agent（mini-agent）由网关自己实现分支：复制截止到分支点的消息到新 thread。

## 事件持久化（M7）

- 每个 run 的 AG-UI 事件追加写入 `runs/<threadId>/<runId>.jsonl`
- 回放历史运行时，用 SDK 的 `compactEvents()` 压缩：合并文本片段、工具调用、连续的状态增量
- 归档用 JSON，不用 Protobuf（Protobuf 的 `metadata` 是 `Struct`，大整数会丢精度）
