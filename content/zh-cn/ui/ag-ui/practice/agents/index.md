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
| 以后可加 | A2A、各家私有协议等，见下文 [网关和 Agent 之间的协议](#网关和-agent-之间的协议) | — |

| | pi | DeepSeek Harness | LangGraph | mini-agent |
|---|---|---|---|---|
| 原生 AG-UI | 否 | 否（官方文档未提及） | 是，`ag-ui-langgraph` | 是 |
| 原生 ACP | 否（社区有 pi-acp 适配器，ACP 官方 Agent 列表收录的是 [svkozak/pi-acp](https://github.com/svkozak/pi-acp)） | 是，`--profile acp` | 否 | 否 |
| 自己保存会话 | 是，能读回 | 是，能读回（`session/load`） | 是（checkpointer），**AG-UI 下无法读回** | 否 |

## 网关和 Agent 之间的协议

AG-UI 只是网关南向可能遇到的协议之一。Agent 对外暴露的接口大致分六类，网关为每一类写一个适配器：

| 类别 | 协议 / 接口 | 典型 Agent | 传输 | 对网关的适合程度 |
|---|---|---|---|---|
| 面向用户界面 | AG-UI | LangGraph、ADK、Strands、Mastra、MS Agent Framework 等，见 [采用情况](../../adoption/) | HTTP + SSE | 最合适，只需归一化 |
| 面向编辑器 | ACP | Gemini CLI、Goose、OpenCode、Kimi CLI、Qwen Code、Cursor、GitHub Copilot 等；Claude Agent、Codex CLI、pi 经适配器（见下文） | stdio JSON-RPC（远程传输仍是草案） | 适合本地运行的编码类 Agent |
| Agent 之间 | A2A | ADK 等框架发布的 Agent、云平台托管的 Agent、企业内部服务化的 Agent | JSON-RPC、gRPC、HTTP+JSON 三种绑定，流式用 SSE | 适合远程、跨团队部署的 Agent |
| 各家私有 | pi RPC、Codex `app-server`、OpenCode server 等 | 各自的 Agent | stdio JSONL / JSON-RPC、HTTP + SSE | 能力最全，但每家一个适配器 |
| 无头 CLI 流 | `claude -p --output-format stream-json`、`codex exec --json` | CLI 类编码 Agent | 子进程 stdout JSONL | 接入简单，交互能力弱 |
| 平台 API | LangChain Agent Protocol（LangGraph Platform / LangSmith Deployment 实现其超集）；OpenAI 兼容接口 | 部署在平台上的 Agent；包装成"模型"的 Agent | HTTP + SSE | 能对话，审批、状态等表达有限 |

MCP 不在表里：Agent 可以被包成 MCP 工具，但那是"把 Agent 当工具调用"，没有会话和流式交互的语义，不适合做对话通道。

### ACP 只用于 IDE 吗？

ACP 的设计目标是**编辑器 ⇄ 编码 Agent**，名字里的 Client 原本指 Zed、JetBrains 这类编辑器。但协议本身只规定"客户端 ⇄ Agent"之间的会话、流式更新、工具调用和权限请求，并不绑定 IDE。官方的客户端列表里已经有大量非 IDE 的客户端：

- Web / 桌面应用、移动端、Telegram / Discord / 飞书 / 企业微信机器人、notebook（marimo）
- 框架集成：LangChain Deep Agents ACP、Mastra 的 `@mastra/acp`（把外部 ACP Agent 包成工具或子 Agent）
- 桥接器：[acp-to-agui](https://github.com/namanrajpal/acp-to-agui)（把 ACP Agent 以 AG-UI 事件经 SSE 暴露给 Web 前端，和本网关的 ACP 适配器做的是同一件事）、[a2acode](https://github.com/kanywst/a2acode)（把 ACP Agent 以 A2A 协议暴露，`session/request_permission` 转成 A2A 的 `input-required`）、ACP Remote（WebSocket 远程传输）

所以网关扮演 ACP 的"客户端"角色是正当用法。需要注意的地方：

1. **不声明 IDE 色彩的能力。** `fs/*`、`terminal/*` 假定客户端掌管工作区。网关不声明它们，让 Agent 自己读写文件
2. **语义偏编码。** 工具的 `kind`（read、edit、execute……）、diff 内容，对编码 Agent 正合适，对业务类 Agent 就不太自然
3. **只能本地部署。** 规范里目前只定义了 stdio。Streamable HTTP / WebSocket 远程传输的 RFD 在 2026-04-22 进入 Draft，Rust SDK 2.0.0 已带实验实现。在它稳定之前，Agent 要和网关在同一台机器或同一个容器里，一个会话一个子进程
4. **性价比高。** 一个 ACP 适配器能接一整批编码 Agent，官方列表已有五十多个

几个常见 Agent 的 ACP 接入方式（以官方 Agent 列表为准，名称变化较快）：

| Agent | ACP 接入 | 备注 |
|---|---|---|
| Claude Code（Claude Agent） | 适配器 [zed-industries/claude-agent-acp](https://github.com/zed-industries/claude-agent-acp) | 早期叫 `claude-code-acp`，已改名 |
| Codex CLI | 适配器 [agentclientprotocol/codex-acp](https://github.com/agentclientprotocol/codex-acp) | 早期在 `zed-industries` 下，已迁到 ACP 组织 |
| pi | 社区适配器 [svkozak/pi-acp](https://github.com/svkozak/pi-acp) | 官方列表收录的是这一个 |
| Gemini CLI | 原生 | ACP 的第一个集成；启动参数在不同版本里出现过 `--experimental-acp` 和 `--acp` |
| Goose | 原生 | `goose acp` |

### A2A 为什么值得作为下一个适配器

企业里服务化、跨团队的 Agent 大多会走 A2A。它和 AG-UI 的概念对得上：

| A2A | AG-UI |
|---|---|
| `SendStreamingMessage` 的流式更新 | `TEXT_MESSAGE_*`、`ACTIVITY_*` |
| Task 状态 `WORKING` | 运行中 |
| `INPUT_REQUIRED`、`AUTH_REQUIRED`（规范注释称为"中断态"） | `RUN_FINISHED { outcome: interrupt }`，回答后带 `resume` 续跑 |
| `COMPLETED` / `FAILED` / `CANCELED` / `REJECTED`（终止态） | `RUN_FINISHED` / `RUN_ERROR` |
| `CancelTask` | 停止按钮 |
| `SubscribeToTask` | 断线重连 |
| Artifact | 消息或活动 |

AG-UI 官方也有 A2A 中间件（`@ag-ui/a2a-middleware`，较新的 CopilotKit 版本用 `@ag-ui/a2a`），可以参考它的映射方式。

### 各家私有协议与无头 CLI 流

- **Codex `app-server`**：JSON-RPC 2.0（省略 `"jsonrpc"` 字段），默认 stdio，WebSocket 是实验功能。模型是 thread → turn → item，客户端 `thread/start`、`turn/start`，收 `turn/started`、`item/*`、`turn/completed` 等通知。可以用 `codex app-server generate-ts` 生成当前版本的类型
- **OpenCode server**：`opencode serve` 启动无头 HTTP 服务，提供 OpenAPI 3.1 规范和 SSE 事件流（路径随版本不同）
- **`claude -p` 流式 JSON**：`--output-format stream-json`（加 `--include-partial-messages` 得到逐 token 事件），`--input-format stream-json` 从 stdin 逐行读入用户消息。输入格式的文档较少
- **`codex exec --json`**：stdout 输出 `thread.started`、`turn.*`、`item.*`、`error` 等 JSONL 事件，一次执行一个任务，用 `resume` 续接

同一个 Agent 常常有多种接入方式，例如 Codex 既有 `app-server`，也有 ACP 适配器 codex-acp；pi 既有 RPC 模式，也有社区的 pi-acp。选择原则：**标准协议够用就用标准协议，需要独有能力时才写私有适配器**。demo 里 pi 走 RPC 而不是 pi-acp，就是因为要用插话、分支、扩展对话框这些 ACP 表达不了的能力。

### 新 Agent 接入的优先级

1. **原生 AG-UI**：只需归一化
2. **A2A**：远程、跨团队的 Agent
3. **ACP**：本地运行的编码类 Agent
4. **私有协议**：独有能力值得时才写专用适配器
5. **平台 API、OpenAI 兼容接口、无头 CLI 流**：兜底，只提供基本对话，其余能力全部置灰

> 资料来源：[ACP Agent 列表](https://agentclientprotocol.com/overview/agents)、[ACP 客户端列表](https://agentclientprotocol.com/overview/clients)、[ACP 传输工作组](https://agentclientprotocol.com/announcements/transports-working-group)、[ACP 远程传输 RFD](https://agentclientprotocol.com/rfds/streamable-http-websocket-transport)、[A2A a2a.proto](https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto)、[A2A v1.0 构建指南](https://aaif.io/blog/a2a-v1-0-a-builder-s-guide-part-1-discovery-tasks-and-clients)、[CopilotKit A2A 文档](https://docs.copilotkit.ai/a2a-protocol)、[Codex App Server](https://developers.openai.com/codex/app-server)、[Codex 非交互模式](https://developers.openai.com/codex/noninteractive)、[OpenCode Server](https://opencode.ai/docs/server/)、[Claude Code 无头模式](https://code.claude.com/docs/en/headless)、[LangChain Agent Protocol](https://github.com/langchain-ai/agent-protocol)，2026-12 查阅。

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
- OpenCode server：SSE 事件流的路径，不同版本的文档分别写作 `/event` 和 `/global/event`，以安装版本的 `/doc` 为准
- `claude -p --input-format stream-json`：stdin 的消息格式文档很少（已有 GitHub issue 指出），以官方 headless 文档的示例为准，实测确认
- `codex exec --json`：第三方文档里的事件名（`turn/started` 风格）和官方文档（`thread.started`、`item.*` 风格）不一致，以官方和实测为准
- ACP 远程传输：RFD 在 2026-04-22 进入 Draft，之后的进展未确认
- A2A：`AUTH_REQUIRED` 在 `a2a.proto` 注释里是中断态，但 Google Gemini Enterprise 的文档说认证走带外、不算中断，以规范正文为准
