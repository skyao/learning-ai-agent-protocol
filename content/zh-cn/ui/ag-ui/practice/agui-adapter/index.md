---
title: "AG-UI 适配器（LangGraph 示例）"
linkTitle: "AG-UI 适配器"
weight: 55
date: 2026-12-02
description: >
  原生 AG-UI Agent 为什么不能直接透传，网关要做哪些归一化：以 LangGraph（ag-ui-langgraph）和 mini-agent 为例
---

> 资料来源：[ag-ui-langgraph（Python README 与 agent.py）](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/langgraph/python)、[@ag-ui/langgraph（TS）](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/langgraph/typescript)、[CopilotKit：LangGraph 前端工具](https://docs.copilotkit.ai/langgraph/frontend-tools)、[CopilotKit：LangGraph 人在回路](https://docs.copilotkit.ai/langgraph/human-in-the-loop)，2026-12 查阅。`ag-ui-langgraph` 当前为 0.1.x。

## 为什么不能直接透传

原生 AG-UI Agent 讲的协议和前端一样，看起来把请求转过去、把事件转回来就行。实际上网关仍然要做这些事：

| 问题 | 不处理的后果 |
|---|---|
| 历史模式 | 前端带来的完整 `messages` 原样转发，对 `gateway` 模式没问题，对 `mirror` 模式是浪费；而且 `mirror` 模式下网关要从事件里累积镜像 |
| 状态命名冲突 | Agent 的 `STATE_SNAPSHOT` 是它自己的状态，会覆盖网关的 state schema（模型、用量、排队……） |
| 约定层词表 | Agent 的 `CUSTOM` 名称、`activityType` 是它自己定的，前端不认识 |
| 版本与选项差异 | 例如旧式中断事件、默认开启的 `RAW` |
| 身份与安全 | 用户身份注入、`forwardedProps` 过滤、threadId 映射 |

所以 AG-UI 适配器是一个 **AG-UI → AG-UI 的中间件**：把 Agent 的事件解码成内部事件，再经约定层重新编码。这也是 AG-UI 中间件思路的直接练习。

## 输入方向

```mermaid
flowchart LR
    In["前端的 RunAgentInput"]
    subgraph Conn["AG-UI 适配器"]
        M["messages<br/>按历史模式组装"]
        S["state<br/>只取 /agentState"]
        T["tools<br/>能力允许时原样转发"]
        F["forwardedProps<br/>只保留白名单"]
        R["resume<br/>interruptId 映射回 Agent 的 id"]
        ID["threadId / runId<br/>映射"]
    end
    Out["发给 Agent 的 RunAgentInput"]
    In --> M & S & T & F & R & ID --> Out
```

| 字段 | 处理 |
|---|---|
| `threadId` | 网关 thread 和 Agent thread 一一对应。LangGraph 会把它作为 checkpointer 的 `thread_id`，所以 demo 直接用同一个值 |
| `runId` | 网关生成新的，记录对应关系 |
| `messages` | `mirror`：只发新消息（`ag-ui-langgraph` 按 id 追加，发多了也不会重复，但没必要）；`gateway`：发完整历史 |
| `state` | 只取 `/agentState` 子树发给 Agent，网关自己的字段不外泄 |
| `tools` | 原样转发。这是原生 AG-UI 最省事的地方：前端工具不需要像 pi、dsh 那样另造桥 |
| `context` | 原样转发 |
| `forwardedProps` | 只保留白名单内的键；`demo:*` 是网关自用的，不转发 |
| `resume` | interruptId 映射回 Agent 发出时的原始 id |

## 输出方向

大部分事件只需要改写 ID 和校验，然后原样转发。需要归一化的部分：

| Agent 事件 | 归一化 |
|---|---|
| `RUN_STARTED` / `RUN_FINISHED` / `RUN_ERROR` | 换成网关的 threadId / runId；原 `RUN_ERROR.code` 放进 `metadata`，对外统一为 `AGENT_ERROR` |
| `STATE_SNAPSHOT { snapshot }` | 改写为 `STATE_DELTA [{ op: "replace", path: "/agentState", value: snapshot }]`，不覆盖网关的其他状态 |
| `STATE_DELTA` | 每个操作的 `path` 加上 `/agentState` 前缀 |
| `MESSAGES_SNAPSHOT` | `mirror` 模式下以它为准更新镜像，再转发 |
| `CUSTOM { name: "on_interrupt" }` + 不带 outcome 的 `RUN_FINISHED` | 旧式中断：合成标准的 `RUN_FINISHED { outcome: interrupt }`，`reason` 用 `langgraph:interrupt`，原始值放进 `metadata` |
| 其他 `CUSTOM` | 按配置映射到约定层的名称；不认识的丢弃并记日志 |
| `ACTIVITY_*` | `activityType` 按配置映射到约定层的取值 |
| `RAW` | 按 `dropRaw` 丢弃；开了 `demo:trace` 时保留给观察面板 |
| `STEP_*` | LangGraph 每个节点一个步骤，原样转发；前端把它们显示成节点进度 |
| `SUBAGENT_*` | 原样转发。对比模式下这个 Agent 本身就是一个子 Agent 时，要处理嵌套：内层事件的 `parentSubagentRunId` 指向外层 |

## LangGraph 示例 Agent

一个"研究助手" graph，专门设计成能触发原生 AG-UI 的各项功能：

```mermaid
flowchart LR
    S((开始)) --> P["plan<br/>拆解问题"]
    P --> R["research 子图<br/>搜索 + 摘要"]
    R --> A{"需要发布报告？"}
    A -- 是 --> H["approve<br/>interrupt() 请用户确认"]
    H --> W["write<br/>生成报告"]
    A -- 否 --> W
    W --> E((结束))
```

| 设计 | 触发的 AG-UI 功能 |
|---|---|
| 每个节点 | `STEP_STARTED/FINISHED` |
| `plan` 节点把计划写进 graph 状态 | `STATE_SNAPSHOT` → 网关改写到 `/agentState/plan`，前端在"执行计划"标签页渲染 |
| `research` 子图，`subagent_visibility="attributed"` | `SUBAGENT_*` |
| 模型节点 `bind_tools(state["tools"])` | 原生前端工具：例如调用前端的 `ask_user_choice` 让用户选研究方向 |
| `approve` 节点调用 `interrupt()`，`emit_interrupt_outcome=True` | 标准 interrupt / resume；resume 的 payload 通过 `Command(resume=...)` 回到节点 |
| 用户编辑之前的问题（同 id、新内容） | `ag-ui-langgraph` 从更早的 checkpoint 分叉重跑，对应 `editMessage` 能力 |
| 持久化 checkpointer（SQLite） | 网关重启、Agent 重启后上下文都还在，配合网关的镜像历史 |

和 resume 相关的细节：`ag-ui-langgraph` 把用户取消转成 `{"__agui_cancelled__": true, ...}`，把一次回复多个中断转成 `{"__agui_resume_map__": {...}}`，graph 里的 `interrupt()` 返回值要处理这两种情况。

## mini-agent

最小的原生 AG-UI Agent，用来对照"一个 AG-UI Agent 最少要做什么"：

```typescript
app.post("/agent", async (c) => {
  const input = RunAgentInputSchema.parse(await c.req.json())
  const enc = new EventEncoder({ accept: c.req.header("accept") })
  return streamSSE(c, async (s) => {
    const send = (e: BaseEvent) => s.write(enc.encode(e))
    send({ type: EventType.RUN_STARTED, threadId: input.threadId, runId: input.runId })
    const messageId = crypto.randomUUID()
    for await (const delta of llm.stream(toLlmMessages(input.messages), input.tools)) {
      send({ type: EventType.TEXT_MESSAGE_CHUNK, messageId, delta })   // 用 Chunk，省去 Start / End
    }
    send({ type: EventType.RUN_FINISHED, threadId: input.threadId, runId: input.runId })
  })
})
```

它不保存任何东西，每次都靠 `messages` 拿到完整上下文，所以在网关里配置为 `history: gateway`。后续可以逐步给它加上工具调用、前端工具、状态，作为对照练习。

## 待核实

- `ag-ui-langgraph` 是否、何时发 `MESSAGES_SNAPSHOT`；是否发 `ACTIVITY_*`（源码里只看到类型和注释）
- `ag-ui-langgraph` 的能力声明（源码里有 `get_capabilities`，返回状态快照 / 增量等信息）是否通过 HTTP 暴露，能否用于网关的能力探测
- mini-agent 代码里 `EventEncoder`、`RunAgentInputSchema` 的确切导出位置，以实际的 SDK 版本为准
