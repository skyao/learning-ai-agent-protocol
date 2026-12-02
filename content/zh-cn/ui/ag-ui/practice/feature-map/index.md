---
title: "AG-UI 功能覆盖"
linkTitle: "功能覆盖"
weight: 30
date: 2026-12-02
description: >
  AG-UI 的每个功能在 demo 里用在哪个场景、由各 Agent 的哪个原生事件驱动
---

这一页是 demo 的"学习地图"：AG-UI 的 8 个事件家族和其他机制，分别在哪个场景里练到。"原生"列指 LangGraph（`ag-ui-langgraph`）和 mini-agent，这一列里写"透传"的，表示网关只改写 ID、做校验和命名归一化。

## 事件

| AG-UI | demo 场景 | pi | dsh（ACP） | 原生（LangGraph） |
|---|---|---|---|---|
| `RUN_STARTED` / `RUN_FINISHED` | 每次发送消息；"思考中"指示、停止按钮 | `prompt` 被接受 / `agent_settled` | `session/prompt` 发出 / 返回 | 透传 |
| `RUN_FINISHED.outcome: interrupt` | 审批、提问 | `extension_ui_request`（对话框类） | `session/request_permission` | `interrupt()`，开 `emit_interrupt_outcome`；旧式 `on_interrupt` 由网关转换 |
| `RUN_ERROR` | 模型报错、重试耗尽、进程崩溃、协议违规 | 错误 stopReason、`auto_retry_end.finalError`、进程退出 | JSON-RPC 错误 | 透传，code 归一化 |
| `STEP_STARTED` / `STEP_FINISHED` | 步骤进度 | `turn_start` / `turn_end` | 无 | 每个 graph 节点 |
| `TEXT_MESSAGE_START/CONTENT/END` | 助手回复逐字显示；插话的用户消息 | `text_*`；`message_start`（role user） | — | 透传 |
| `TEXT_MESSAGE_CHUNK` | 没有起止边界的流 | — | `agent_message_chunk` | mini-agent 用 Chunk |
| `TOOL_CALL_START/ARGS/END` | 工具卡片，参数边生成边显示 | `toolcall_*` | — | 透传 |
| `TOOL_CALL_CHUNK` | 一次性给出完整工具调用 | — | `tool_call` | — |
| `TOOL_CALL_RESULT` | 工具结果 | `tool_execution_end` | `tool_call_update`（completed / failed） | 透传 |
| `REASONING_*` | 可折叠的"思考过程" | `thinking_*` | `agent_thought_chunk` | 透传（模型支持时） |
| `REASONING_ENCRYPTED_VALUE` | 多轮携带加密推理 | 不用 | 不用 | 透传，`gateway` 模式下由网关随历史保存 |
| `STATE_SNAPSHOT` / `STATE_DELTA` | 状态栏；Agent 自己的状态 | `get_state`、`get_session_stats`、`queue_update` | `current_mode_update`、`config_option_update` | `STATE_SNAPSHOT` 改写为 `/agentState` 下的 `STATE_DELTA` |
| `MESSAGES_SNAPSHOT` | 打开会话、刷新、重连、分支、中断前恢复点 | `get_messages` | `session/load` | 网关镜像 / 网关历史 |
| `ACTIVITY_SNAPSHOT` / `ACTIVITY_DELTA` | 工具进度、压缩、重试、执行计划、通知 | `tool_execution_update`、`compaction_*`、`auto_retry_*`、`setStatus` | `plan`、`tool_call_update`（in_progress） | 有则按词表映射 |
| `SUBAGENT_*` + `subagentRunId` | 对比模式；Agent 内部的子 Agent | 网关编排 | 网关编排 | `research` 子图（`subagent_visibility="attributed"`） |
| `RAW` | 协议观察面板对照原生事件 | 所有原生事件 | 所有 ACP 消息 | Agent 自带 `RAW`，默认丢弃 |
| `CUSTOM` | 排队回执、会话改名、扩展错误、斜杠命令 | `disposition`、`session_info_changed`、`extension_error` | `available_commands_update` | 按配置映射，未知的丢弃 |

## 其他机制

| AG-UI 机制 | demo 场景 | 里程碑 |
|---|---|---|
| `RunAgentInput.messages` | 按历史模式组装：`agent` / `mirror` 只发新消息，`gateway` 发完整历史 | M1 |
| `RunAgentInput.state`（读写状态） | 前端改模型 / 思考强度，网关应用到 Agent；原生 Agent 只收到 `/agentState` | M3 |
| `RunAgentInput.resume` | 审批、提问的回答 | M4 |
| `RunAgentInput.tools`（前端工具） | 原生 Agent 直接转发；pi 用扩展、ACP 用 MCP 桥 | M5 / M7 |
| `RunAgentInput.context` | 前端选中的文件、页面信息 | M7 |
| `RunAgentInput.forwardedProps` | 网关自用参数（`demo:trace`、`demo:agents`），按白名单转发 | M1 |
| 多模态 `ContentPart` | 粘贴截图提问（能力 `images`） | M7 |
| 同 id 消息编辑 | LangGraph 从 checkpoint 分叉重跑；mini-agent 由网关改写历史 | M5 / M7 |
| `parentRunId` | 分支、重新生成 | M7 |
| `metadata` | `RUN_FINISHED.metadata` 带 token 用量、耗时、原始错误码 | M3 |
| Protobuf 传输 | 观察面板切换编码，对比体积 | M9 |
| 事件持久化与 `compactEvents` | `mirror` 模式累积镜像；运行回放 | M5 / M9 |
| 生成式 UI（A2UI） | `ag-ui-langgraph` 自带 A2UI 工具支持，可作为扩展练习 | M9 |

## 刻意不用的

- `META_EVENT`：仍是 1.1 草案，没有 SDK 实现
- dsh 侧的 `STEP_*`：ACP 没有"轮"的边界，硬造没有意义
