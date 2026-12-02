---
title: "pi 适配器"
linkTitle: "pi 适配器"
weight: 40
date: 2026-12-02
description: >
  把 pi RPC 模式的命令与事件翻译成 AG-UI：映射表、ID 策略、时序和边界情况
---

> 资料来源：[pi RPC Mode（1.5.2）](https://unpkg.com/@earendil-works/pi-coding-agent@1.5.2/docs/rpc.md)、[RPC Commands](https://unpkg.com/@earendil-works/pi-coding-agent@1.5.2/docs/rpc-commands.md)、[RPC Extension UI](https://unpkg.com/@earendil-works/pi-coding-agent@1.5.2/docs/rpc-extension-ui.md)，2026-12 查阅。pi 版本间协议有差异，适配器要锁定版本。

## 进程与帧

```text
pi --mode rpc --session-dir workspaces/<threadId>/.pi --provider <p> --model <m>
   工作目录 = workspaces/<threadId>
```

- 一个 thread 一个 pi 进程；空闲超时后关闭 stdin 回收，再次使用时重启并 `switch_session` 到原会话文件
- stdout 自己按 `\n` 切分（去掉可选的 `\r`），**不要用 `readline`**
- 先开始读事件，再发 `prompt`
- 命令都带 `id`，用 `Map<id, resolver>` 匹配响应；事件没有 `id`，进入事件翻译

## 输入方向：AG-UI → pi

| AG-UI 输入 | pi 命令 |
|---|---|
| 新 run，`messages` 末尾有新 user 消息 | `prompt { message, images? }` |
| 新 run，带 `resume` | `extension_ui_response`（按 interruptId 找到 pi 的请求 id） |
| `state` 中模型 / 思考强度与当前不同 | 先 `set_model` / `set_thinking_level`，再 `prompt` |
| 控制接口 steer | `prompt { streamingBehavior: "steer" }` 或 `steer` |
| 控制接口 follow-up | `follow_up` |
| 控制接口 stop | `clear_queue`，然后 `abort` |
| user 消息里的 `ImagePart`（`source.type = "data"`） | `images: [{ type: "image", data, mimeType }]` |
| `context` | 拼成一段前置文本加到 `message` 前面 |

"新的 user 消息"怎么判断：网关记住每个 thread 已转发过的最后一个用户消息 id，`messages` 里排在它之后的 user 消息才是新的。正常情况下只有一条。

`prompt` 的响应里有 `disposition`：

| disposition | 含义 | 网关处理 |
|---|---|---|
| `started` | 开始了一次运行 | 等 `agent_settled` |
| `queued` | 被排队（运行中） | 发 `CUSTOM { name: "demo:queued" }` |
| `handled` | 被扩展命令消费，**不会**有运行 | 直接 `RUN_FINISHED`，不要等 `agent_settled` |

## 输出方向：pi → AG-UI

| pi 事件 | AG-UI 事件 | 说明 |
|---|---|---|
| （`prompt` 被接受） | `RUN_STARTED` | 网关在收到请求时就发，不等 `agent_start` |
| `turn_start` | `STEP_STARTED { stepName: "turn-<n>" }` | |
| `turn_end` | `STEP_FINISHED` | |
| `message_start`（role user） | `TEXT_MESSAGE_START/CONTENT/END`（role user） | 插话、排队消息被真正送进上下文时出现 |
| `message_start`（role assistant） | 不发 | 只记录 pi 的消息，用于生成 ID |
| `text_start` | `TEXT_MESSAGE_START { role: "assistant" }` | |
| `text_delta` | `TEXT_MESSAGE_CONTENT { delta }` | 空 delta 丢弃（AG-UI 要求非空） |
| `text_end` | `TEXT_MESSAGE_END` | `content` 与累积不一致时，标记需要校准 |
| `thinking_start/delta/end` | `REASONING_START` + `REASONING_MESSAGE_START` / `CONTENT` / `REASONING_MESSAGE_END` + `REASONING_END` | |
| `toolcall_start` | `TOOL_CALL_START { toolCallId: id, toolCallName, parentMessageId }` | |
| `toolcall_delta` | `TOOL_CALL_ARGS { delta }` | pi 给的就是参数的序列化片段，原样转 |
| `toolcall_end` | `TOOL_CALL_END` | |
| `tool_execution_start` | `ACTIVITY_SNAPSHOT { activityType: "TOOL_PROGRESS", content: {status: "running"} }` | messageId 用 `act-<toolCallId>` |
| `tool_execution_update` | `ACTIVITY_SNAPSHOT`（整体替换） | `partialResult` 语义未确认，先按整体替换处理最安全 |
| `tool_execution_end` | `TOOL_CALL_RESULT { messageId, toolCallId, content }` + 进度活动置为完成 | `isError` 时 content 带错误信息，`metadata.isError = true` |
| `bash_execution_update` | `ACTIVITY_DELTA`（追加输出） | 仅用户在界面里直接执行 bash 时 |
| `message_end` | 不发流式事件；必要时补 `MESSAGES_SNAPSHOT` | 最终版本，用于校准 |
| `agent_end` | **不发** | 后面可能还有重试、压缩、排队消息 |
| `agent_settled` | `RUN_FINISHED { outcome: { type: "success" } }` | `aborted: true` 时在 `metadata` 标明 |
| `compaction_start` / `compaction_end` | `ACTIVITY_SNAPSHOT { activityType: "COMPACTION" }` | 显示"正在压缩上下文"，结束后显示节省了多少 token |
| `auto_retry_start` / `auto_retry_end` | `ACTIVITY_SNAPSHOT { activityType: "RETRY" }` | 最终失败时还要发 `RUN_ERROR` |
| `queue_update` | `STATE_DELTA`（`/queue`） | |
| `thinking_level_changed` | `STATE_DELTA`（`/agent/thinkingLevel`） | |
| `session_info_changed` | `CUSTOM { name: "demo:session_renamed" }` | 会话列表更新标题 |
| `extension_ui_request`（confirm / select / input / editor） | 中断，见 [交互](../interaction/) | |
| `extension_ui_request`（notify / setStatus / setWidget） | `ACTIVITY_SNAPSHOT { activityType: "NOTICE" / "STATUS" / "WIDGET" }` | 不需要回复 |
| `extension_error` | `CUSTOM { name: "demo:extension_error" }` | 不终止运行 |
| 进程意外退出 | `RUN_ERROR { code: "AGENT_CRASHED" }` | |

每个原生事件在 `forwardedProps["demo:trace"]` 打开时，额外以 `RAW { source: "pi", event }` 发出。

## ID 策略

AG-UI 的 ID 都是不透明字符串，但同一实体在流式事件和快照里必须一致，否则前端会出现重复消息。

| AG-UI ID | 生成方式 |
|---|---|
| `threadId` | 网关生成，和 pi 会话文件一一对应 |
| `runId` | 网关生成，每次 run 新的 |
| 文本 / 推理消息的 `messageId` | `<pi 消息 id>:<contentIndex>`。pi 一条助手消息里可能有多个文本块、穿插工具调用，按块拆成多条 AG-UI 消息 |
| `toolCallId` | 直接用 pi 的工具调用 `id` |
| tool 结果消息的 `messageId` | `tool:<toolCallId>` |
| 活动消息的 `messageId` | `act-<toolCallId>`、`compaction-<n>` 等，不能和文本消息重名 |

把 pi 历史转成 `MESSAGES_SNAPSHOT` 时用同一套规则，这样流式结果和快照能对上。

## 一次完整运行

```mermaid
sequenceDiagram
    participant C as 前端
    participant G as 网关
    participant P as pi
    C->>G: POST /api/agui/pi（RunAgentInput，runId=r1）
    G->>P: {"id":"c1","type":"prompt","message":"给 utils 加单测"}
    G-->>C: RUN_STARTED
    P-->>G: response c1（disposition: started）
    P-->>G: agent_start、turn_start
    G-->>C: STEP_STARTED(turn-1)
    P-->>G: message_update: thinking_start / delta / end
    G-->>C: REASONING_*
    P-->>G: message_update: toolcall_start / delta / end（read）
    G-->>C: TOOL_CALL_START / ARGS / END
    P-->>G: tool_execution_start / end
    G-->>C: ACTIVITY_SNAPSHOT（运行中 → 完成）+ TOOL_CALL_RESULT
    P-->>G: turn_end、turn_start
    G-->>C: STEP_FINISHED、STEP_STARTED(turn-2)
    P-->>G: message_update: text_start / delta… / end
    G-->>C: TEXT_MESSAGE_START / CONTENT… / END
    P-->>G: turn_end、agent_end
    G-->>C: STEP_FINISHED（agent_end 不转发）
    P-->>G: agent_settled
    G-->>C: STATE_DELTA（token / 费用）、RUN_FINISHED(success)
```

## 边界情况

- **`agent_end` ≠ 结束**：一定等 `agent_settled`。旧版本 pi 没有这个事件，要么升级，要么用 `get_state.isStreaming` 轮询兜底
- **配对保证**：中途被 abort 或出错时，已打开的 `TEXT_MESSAGE` / `TOOL_CALL` / `REASONING` 要先补发 End，再发 `RUN_FINISHED` 或 `RUN_ERROR`。这一点在内部事件编码层统一处理
- **流式结果与最终版本不一致**：`text_end.content`、`toolcall_end.toolCall`、`message_end.message` 都是最终版本。不一致时（极少见），在 `RUN_FINISHED` 前补一个 `MESSAGES_SNAPSHOT`
- **工具调用产生了但没执行**：比如被审批拒绝、运行被中止。`TOOL_CALL_END` 之后没有 `tool_execution_*`，网关要补一个表示"未执行"的 `TOOL_CALL_RESULT`，否则前端的工具卡片会一直转圈
- **运行中又来一个 run**：返回 `RUN_ERROR(THREAD_BUSY)`，不要转成 `prompt`。运行中的输入只走插话接口
