---
title: "接入对象"
linkTitle: "接入对象"
weight: 10
date: 2026-12-02
description: >
  pi、DeepSeek Harness、LangGraph 和 mini-agent 各自的对外接口、是否支持 AG-UI，以及选择的接入方式
---

> 资料来源：[pi RPC Mode（1.5.2）](https://unpkg.com/@earendil-works/pi-coding-agent@1.5.2/docs/rpc.md)、[pi 文档站](https://pi.dev/docs/latest/rpc)、[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)、[The New Stack](https://thenewstack.io/deepseek-harness-open-source-plugins/)、[ag-ui-langgraph（Python）](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/langgraph/python)、[PyPI ag-ui-langgraph](https://pypi.org/project/ag-ui-langgraph/)、[CopilotKit LangGraph 文档](https://docs.copilotkit.ai/langgraph)，2026-12 查阅。

## 总览：按协议分类

网关的南向适配器按**协议**划分，而不是按具体 Agent 划分：

| 适配器 | 适用的 Agent | demo 里的示例 |
|---|---|---|
| AG-UI 适配器 | 原生支持 AG-UI 的 Agent | LangGraph、mini-agent |
| ACP 适配器 | 支持 ACP 的 Agent | DeepSeek Harness |
| pi RPC 适配器 | pi（它有 ACP 表达不了的能力，单独写） | pi |
| 以后可加 | A2A、OpenAI Responses 等 | — |

| | pi | DeepSeek Harness | LangGraph | mini-agent |
|---|---|---|---|---|
| 原生 AG-UI | 否 | 否（官方文档未提及） | 是，`ag-ui-langgraph` | 是 |
| 原生 ACP | 否（社区有 [pi-acp](https://github.com/DxTa/pi-acp)） | 是，`--profile acp` | 否 | 否 |
| 自己保存会话 | 是，能读回 | 是，能读回（`session/load`） | 是（checkpointer），**AG-UI 下无法读回** | 否 |

## pi：RPC 模式

启动：`pi --mode rpc`（可加 `--provider`、`--model`、`--session-dir`、`--no-session`）。

- **帧格式**：严格 JSONL，只按 LF 切分。**不能用 Node 的 `readline`**，它还会按 U+2028 / U+2029 切
- **命令**（stdin）：带可选 `id`，响应 `{"type":"response","id",...,"success"}` 原样带回 `id`
- **事件**（stdout）：会话事件，没有 `id`
- **扩展 UI 子协议**：扩展调用 `ctx.ui.confirm()` 等时，pi 发 `extension_ui_request`，**阻塞等待**客户端回 `extension_ui_response`
- 退出：关闭 stdin

| 类别 | 命令 / 事件 |
|---|---|
| 对话 | `prompt`（运行中必须带 `streamingBehavior: steer/followUp`）、`steer`、`follow_up`、`abort`、`clear_queue` |
| 流式 | `message_update` 内的 `text_*`、`thinking_*`、`toolcall_*` |
| 工具执行 | `tool_execution_start / update / end` |
| 生命周期 | `agent_start`、`turn_start/end`、`agent_end`、**`agent_settled`** |
| 后台过程 | `compaction_*`、`auto_retry_*`、`queue_update` |
| 状态 | `get_state`、`get_session_stats`、`set_model`、`set_thinking_level` |
| 会话 | `get_messages`、`switch_session`、`new_session`、`fork`、`clone`、`get_tree` |
| 附件 | `images: [{type:"image", data:<base64>, mimeType}]` |

**选择：走原生 RPC。** 插话、排队、扩展对话框、上下文压缩、会话树这些能力，经过 ACP 转一道会损失。

## DeepSeek Harness：ACP

dsh 是插件化（Cordis）的 Agent 运行时，通过 profile 选择对外形态：

| profile | 形态 |
|---|---|
| `web` | 自带 Web UI（127.0.0.1:3080），内部协议**未公开** |
| `headless` | 一次性任务 |
| `sdk` | stdio JSON-RPC，官方 TS / Python SDK 的底层；审批走 `approval/request`，提问走 `user-questions/request` |
| `sdk-minimal` | 同上，但完全放权、没有审批 |
| `acp` | stdio ACP 服务端（官方定位"仅用于自动化"） |

**选择：先走 ACP，必要时换 SDK。** ACP 有公开稳定的规范（见 [ACP 笔记](../../../../acp/)），写成通用 ACP 适配器后任何 ACP Agent 都能接；dsh 处于开发者预览期，SDK 的通知名称官方文档里没有核实到。

## LangGraph：原生 AG-UI

用 `ag-ui-langgraph`（Python，CopilotKit 维护）把一个编译好的 graph 暴露成 AG-UI 端点：

```python
from fastapi import FastAPI
from ag_ui_langgraph import LangGraphAgent, add_langgraph_fastapi_endpoint

app = FastAPI()
agent = LangGraphAgent(
    name="research",
    graph=graph,                       # 编译时必须带 checkpointer
    emit_interrupt_outcome=True,       # 用标准的 RUN_FINISHED.outcome 表达中断
    emit_raw_events=False,             # RAW 默认开启，体积大
    subagent_visibility="attributed",  # 子图输出 SUBAGENT_* 事件
)
add_langgraph_fastapi_endpoint(app, agent, "/agent")
```

和接入相关的事实：

| 方面 | 行为 |
|---|---|
| checkpointer | **必须有**：它通过 `graph.aget_state()` 读线程状态，没有 checkpointer 会报错。开发用 `MemorySaver`，demo 用持久化的 SQLite / Postgres saver |
| threadId | 映射为 LangGraph 的 `thread_id` |
| 收到的 `messages` | 按消息 id 只追加新的；同 id 但内容不同的用户消息视为**编辑**，从之前的 checkpoint 分叉重跑（time travel） |
| 状态 | `RunAgentInput.state` 的键并入 graph 状态；输出 `STATE_SNAPSHOT`（按 graph 输出 schema 过滤），**不发 `STATE_DELTA`** |
| 中断 | 默认发旧式的 `CUSTOM { name: "on_interrupt" }` + 不带 outcome 的 `RUN_FINISHED`；开 `emit_interrupt_outcome` 后发标准 interrupt outcome。恢复优先用 `RunAgentInput.resume` |
| 前端工具 | `RunAgentInput.tools` 原生支持，放进 `state["tools"]` 和 `state["copilotkit"]["actions"]`，模型节点 `bind_tools` 即可 |
| 事件 | `STEP_*`（每个节点）、`TEXT_MESSAGE_*`、`TOOL_CALL_*`、`REASONING_*`、`STATE_SNAPSHOT`、`RAW`、`SUBAGENT_*`（attributed 模式） |
| 读回历史 | AG-UI 1.0 没有"获取历史"的标准请求，网关无法向它要历史 |

最后一行决定了它的历史模式是 `mirror`：上下文由 LangGraph 保存，网关保存一份用于显示的镜像。见 [网关配置](../gateway-config/)。

**选择：一个带工具、带人工审批、带子图的研究助手 graph**，让原生的前端工具、中断、子 Agent 事件都能出现。

## mini-agent：最小无状态 AG-UI Agent

demo 自带的一个几十行的 TS 服务：收到 `RunAgentInput`，把 `messages` 直接交给大模型 API，把流式输出编码成 AG-UI 事件返回。它**不保存任何东西**。

它在 demo 里的作用：

- 展示一个原生 AG-UI Agent 最少要做什么（对照 [架构](../../architecture/) 里的 `run(input)`）
- 作为 `gateway` 历史模式的示例：每次都由网关带上完整历史
- 作为 M1 的第一个接入对象，最快跑通整条链路

## 必须注意的风险

- **执行能力**：pi、dsh 都能跑 shell、改文件。每个会话一个独立工作目录；给别人用必须放进容器或沙箱
- **dsh 的数据上传**：使用 DeepSeek 官方 API 时，会话日志上传**默认开启**，要显式关闭
- **版本漂移**：pi 各版本 RPC 文档有差异；dsh 声明会有不兼容变更；`ag-ui-langgraph` 是 0.1.x。适配器要锁定版本

## 待核实

- pi：`message-types.md`（消息结构）、扩展里拦截工具调用的写法、`tool_execution_update.partialResult` 的语义
- dsh：ACP 实现实际支持的能力（`session/load`、`plan`、`mcpServers`、图片）
- LangGraph：`ag-ui-langgraph` 是否在运行开始时发 `MESSAGES_SNAPSHOT`（源码里有引用，未确认发送位置）；是否发 `ACTIVITY_*`
