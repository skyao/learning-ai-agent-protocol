---
title: "交互：审批、前端工具、插话、停止与对比模式"
linkTitle: "交互"
weight: 60
date: 2026-12-02
description: >
  阻塞式的 Agent 请求怎么变成 AG-UI 的 interrupt / resume，前端工具、运行中插话、停止和子 Agent 对比模式的设计
---

这一页是 demo 里最难、也最能体会 AG-UI 设计的部分。核心矛盾只有一个：

> pi 和 dsh 遇到需要人决定的事，会**挂起等待**；AG-UI 则要求**结束当前运行**，之后用新运行恢复。

网关的做法是：**进程继续挂起，HTTP 运行先结束**。Agent 进程的生命周期由网关托管，和 HTTP 连接无关。

## 1. 审批与提问 → interrupt

### 原生请求到 Interrupt 的映射

| 原生请求 | `reason` | `responseSchema` | 回复给 Agent |
|---|---|---|---|
| pi `confirm`（审批门扩展发出，带 toolCallId） | `tool_call` | `{approved: boolean}` | `{confirmed: approved}` |
| pi `confirm`（其他扩展） | `confirmation` | `{approved: boolean}` | 同上 |
| pi `select` | `input_required` | `{value: enum[options]}` | `{value}` |
| pi `input` | `input_required` | `{value: string}` | `{value}` |
| pi `editor` | `input_required` | `{value: string}`，`metadata: {"demo:multiline": true, prefill}` | `{value}` |
| ACP `session/request_permission` | `tool_call`（带 toolCallId） | `{optionId: enum[optionIds]}`，`metadata.options` 带名称和 kind | `outcome: selected, optionId` |
| 用户点"取消" | — | resume `status: "cancelled"` | pi：`{cancelled: true}`；ACP：`outcome: cancelled` |

`interrupt.id` 由网关生成，内部记录它和原生请求 id（pi 的 uuid、ACP 的 JSON-RPC id）的对应关系。

### pi 的审批从哪来

pi 本身不会在执行工具前询问用户，审批需要靠扩展实现。demo 自带一个"审批门"扩展：拦截 `bash`、`write`、`edit` 这类工具调用，调用 `ctx.ui.confirm()` 询问，被拒绝就阻止执行。为了让网关知道这是哪个工具调用的审批，扩展把 `toolCallId` 放进确认消息里，网关解析出来后填到 `interrupt.toolCallId`，前端就能把审批框挂在对应的工具卡片上。

> 扩展拦截工具调用的具体钩子写法需要对照 pi 的扩展文档和示例实现。

### 时序

```mermaid
sequenceDiagram
    actor U as 用户
    participant C as 前端
    participant G as 网关
    participant P as pi
    C->>G: run r1（"删掉 tmp 目录"）
    G-->>C: RUN_STARTED、TOOL_CALL_START/ARGS/END（bash: rm -rf tmp）
    P-->>G: extension_ui_request（confirm, id=u1, timeout=120s）
    Note over G: 记录 int-1 ↔ u1；pi 进程保持挂起
    G-->>C: STATE_SNAPSHOT、MESSAGES_SNAPSHOT（恢复点）
    G-->>C: RUN_FINISHED（interrupt: int-1, reason=tool_call, toolCallId, expiresAt）
    C->>U: 在工具卡片上显示审批框
    U->>C: 批准
    C->>G: run r2（resume: int-1 resolved {approved:true}）
    G->>P: extension_ui_response（id=u1, confirmed=true）
    G-->>C: RUN_STARTED
    P-->>G: tool_execution_start / end
    G-->>C: TOOL_CALL_RESULT（原 toolCallId）
    P-->>G: …agent_settled
    G-->>C: RUN_FINISHED（success）
```

r2 里**不再重发**工具调用的 Start / Args / End，直接对原 `toolCallId` 发 `TOOL_CALL_RESULT`，这和 AG-UI 规范的示例完全一致。

### 契约规则在网关里的落实

| AG-UI 规则 | 网关实现 |
|---|---|
| 中断前发恢复所需的 `STATE_SNAPSHOT` 和 `MESSAGES_SNAPSHOT` | 进入 Interrupted 前固定补发 |
| resume 必须覆盖全部未决中断 | 原生请求在 50ms 内连续到达时合并成一批 interrupt；resume 不全 → `RUN_ERROR(RESUME_INVALID)` |
| 有未决中断时新 run 必须带 resume | 否则 `RUN_ERROR(RESUME_REQUIRED)` |
| 重放 resume 要幂等 | 已回复过的原生请求 id 不再写入 |
| payload 按 `responseSchema` 校验 | 用 Ajv 校验，不通过 → `RUN_ERROR(RESUME_INVALID)` |
| 过期返回错误 | `expiresAt` = 请求到达时间 + pi 的 `timeout` − 安全余量 |

### 过期以后

pi 的对话框超时后会**自动按拒绝处理并继续运行**。此时前端没有连接在这个 run 上：

- 网关把 thread 状态改回 Running，后续事件进入缓冲
- 前端如果还拿着旧 interrupt 来 resume，返回 `RUN_ERROR(INTERRUPT_EXPIRED)`
- 前端收到这个错误后调用 `/api/threads/:id/stream` 重新挂上

## 2. 前端工具

AG-UI 的前端工具：前端在 `RunAgentInput.tools` 里声明工具 → Agent 发出对它的工具调用 → 运行结束 → 前端执行 → 下一次运行用 `role: "tool"` 的消息把结果带回去。

demo 准备三个前端工具：

| 工具 | 前端做什么 |
|---|---|
| `ask_user_choice` | 弹出带按钮的选择卡片（和 `select` 中断对照：一个是 Agent 主动调用的工具，一个是扩展发起的阻塞请求） |
| `open_preview` | 在右侧面板打开文件预览或 diff |
| `get_selection` | 返回用户在预览面板里选中的文本 |

原生 AG-UI Agent（LangGraph、mini-agent）直接认识 `RunAgentInput.tools`，网关原样转发即可，这是原生支持的最大好处。pi 和 dsh 不认识，得想办法把这些工具"装进" Agent：

| Agent | 怎么装进去 | 调用时 |
|---|---|---|
| LangGraph | 原生：`ag-ui-langgraph` 把 `tools` 放进 graph 状态，模型节点 `bind_tools` | Agent 发 `TOOL_CALL_*` 后结束 run，标准流程 |
| dsh | 网关实现一个 MCP 服务，在 ACP `session/new` 的 `mcpServers` 里提供给 dsh | dsh 调用 MCP 工具 → 网关挂起这次 MCP 调用 |
| pi | demo 的 pi 扩展注册这几个工具，工具执行时请求网关的内部接口并等待结果 | 扩展的请求被网关挂起 |

挂起之后的流程两边一样，和中断几乎相同：

```mermaid
sequenceDiagram
    participant C as 前端
    participant G as 网关
    participant A as Agent
    C->>G: run r1（tools=[ask_user_choice, …]）
    A->>G: 调用 ask_user_choice（MCP 或扩展请求）
    Note over G: 挂起，记录 toolCallId
    G-->>C: TOOL_CALL_START/ARGS/END（ask_user_choice）
    G-->>C: RUN_FINISHED（success）
    Note over C: 前端执行工具：显示选项，用户点选
    C->>G: run r2（messages 末尾：role=tool, toolCallId, content）
    G->>A: 返回工具结果
    G-->>C: RUN_STARTED … RUN_FINISHED
```

几个细节：

- 前端没在本次 `tools` 里声明的工具，网关直接给 Agent 返回错误结果，不挂起
- Agent 自己也会把这次调用报告成普通的工具调用（ACP `tool_call`、pi `toolcall_*`），网关按工具名识别出前端工具，**只发一次** `TOOL_CALL_*`，并且不发 `TOOL_CALL_RESULT`，因为结果由前端产生
- 执行失败时，tool 消息带 `error` 字段，网关转成工具错误返回给 Agent

## 3. 运行中插话

AG-UI 1.0 一个 thread 同时只有一个 run，没有"运行中追加输入"的标准事件。demo 的设计：

- 输入框在运行中变成两个按钮：**插话**（steer，在当前轮工具执行完后送进去）和**排队**（follow-up，等 Agent 完全停下后再送）
- 两者都调用控制接口 `POST /api/threads/:id/steer`，**不**发新 run
- Agent 的后续输出继续走**当前这条** SSE 流
- 排队状态：pi `queue_update` → `STATE_DELTA`（`/queue`），前端在输入框上方显示待发送的消息
- 消息真正进入上下文时，pi 会发 `message_start`（role user），网关转成 role 为 user 的 `TEXT_MESSAGE_*`，前端把它从排队区移到对话流里

dsh（ACP）和 LangGraph 的 `steer` 能力为 false，这两个按钮**置灰**，悬停显示原因（见 [网关配置](../gateway-config/)）。

## 4. 停止

- 停止按钮调用 `POST /api/threads/:id/stop`：pi 先 `clear_queue` 再 `abort`；ACP 发 `session/cancel`
- 被清掉的排队消息通过 `CUSTOM { name: "demo:queue_cleared", value: [...] }` 发给前端，前端放回输入框
- Agent 停下后：pi `agent_settled(aborted)`、ACP `stopReason: cancelled` → `RUN_FINISHED`，`metadata.aborted = true`
- **关闭 SSE 不等于停止**。`HttpAgent.abortRun()` 只断开连接，网关不会因此中止 Agent。用户刷新页面后，任务继续跑，可以重新挂上

## 5. 子 Agent：对比模式

`/api/agui/duo` 是一个虚拟 Agent：同一个问题同时发给用户选的几个 Agent（`forwardedProps["demo:agents"]`，例如 pi 和 dsh），输出在一个 run 里并排显示。这是练习 AG-UI 子 Agent 事件的场景。注意 AG-UI 的子 Agent 事件只表达**归属**，编排由网关自己做。

```mermaid
sequenceDiagram
    participant C as 前端
    participant G as 网关（duo）
    participant P as pi
    participant D as dsh
    C->>G: run r1
    G-->>C: RUN_STARTED
    G-->>C: SUBAGENT_STARTED（sa-1, name=pi）
    G-->>C: SUBAGENT_STARTED（sa-2, name=dsh）
    par 并发
        P-->>G: 事件…
        G-->>C: TEXT_MESSAGE_* / TOOL_CALL_*（subagentRunId=sa-1）
    and
        D-->>G: 事件…
        G-->>C: TEXT_MESSAGE_CHUNK / TOOL_CALL_CHUNK（subagentRunId=sa-2）
    end
    G-->>C: SUBAGENT_FINISHED（sa-1, success）
    G-->>C: SUBAGENT_FINISHED（sa-2, success）
    G-->>C: RUN_FINISHED
```

设计要点：

- 两个 Agent 各用一份工作目录的副本，避免同时改同一批文件
- 某个子 Agent 需要审批时：它以 `SUBAGENT_FINISHED { outcome: { type: "suspended", interruptIds } }` 结束，interrupt 带上 `subagentRunId`。网关等另一个子 Agent 也结束或挂起后，整个 run 以 interrupt 结束
- resume 后，被挂起的那个子 Agent 用**同一个** `subagentRunId` 重新宣告 `SUBAGENT_STARTED`，表示接续。1.1 草案规定：producer 能对应上时应当（SHOULD）复用该 ID，客户端必须（MUST）把复用当作接续；同一次运行内已结束的 ID 才不能再用
- `MESSAGES_SNAPSHOT` **事件本身**不带 `subagentRunId`，但快照里的**每条消息**可以带：带归属的事件生成消息时，`subagentRunId` 会转到消息上，跨轮次、跨快照保留。AssistantMessage 的 `name` 字段（`"pi"` / `"dsh"`）可以额外用于显示
- 状态仍然只有一份：`/agents/pi`、`/agents/dsh` 两个分支各放一个 Agent 的状态
