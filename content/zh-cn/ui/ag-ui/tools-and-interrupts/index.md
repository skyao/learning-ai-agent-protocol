---
title: "AG-UI 工具与中断"
linkTitle: "工具与中断"
weight: 60
date: 2026-12-01
description: >
  前端定义的工具、工具调用生命周期，以及基于 interrupt / resume 的人在回路
---

> 资料来源：[Tools](https://docs.ag-ui.com/concepts/tools)、[Interrupts](https://docs.ag-ui.com/concepts/interrupts)，2026-12 查阅。

## 两类工具

| | 后端工具 | 前端工具 |
|---|---|---|
| 定义在哪 | Agent 后端配置 | 客户端，通过 `RunAgentInput.tools` 传给 Agent |
| 谁执行 | Agent | 前端 |
| 例子 | 查数据库、调 API | 弹确认框、修改页面、读浏览器里的数据 |

前端工具是 AG-UI 的特色：Agent 可以"调用"前端的能力，比如让界面跳转、高亮某个元素、弹出表单。

工具定义：

```json
{
  "name": "confirmAction",
  "description": "请用户确认一个操作",
  "parameters": {
    "type": "object",
    "properties": { "action": { "type": "string" } },
    "required": ["action"]
  }
}
```

## 前端工具调用流程

1. Agent 发出 `TOOL_CALL_START` → 若干 `TOOL_CALL_ARGS`（参数 JSON 片段）→ `TOOL_CALL_END`
2. 前端拼接参数、执行工具
3. 前端把结果作为 `tool` 消息，放进下一次运行的 `messages` 送回 Agent：

```json
{ "id": "result-789", "role": "tool", "content": "true", "toolCallId": "tool-123" }
```

执行失败时加上 `error` 字段，这是协议表达客户端工具失败的方式。

## 人在回路：interrupt / resume

需要人审批或补充信息时，Agent 不是挂起连接等待，而是**结束当前运行**并声明中断；客户端收集用户决定后，**发起一个新运行**来恢复。

```mermaid
sequenceDiagram
    actor U as 用户
    participant C as 前端（AG-UI Client）
    participant A as Agent
    C->>A: 运行 r1：POST RunAgentInput（threadId=t1, runId=r1）
    A-->>C: RUN_STARTED
    A-->>C: 工具调用 / 文本消息 ...
    A-->>C: STATE_SNAPSHOT + MESSAGES_SNAPSHOT（恢复所需的状态）
    A-->>C: RUN_FINISHED（outcome: interrupt, interrupts=[int-1]）
    Note over A: 运行 r1 结束，连接不保持
    C->>U: 展示 interrupt.message，按 responseSchema 收集回答
    U->>C: 批准 / 拒绝 / 修改参数
    C->>A: 运行 r2：POST RunAgentInput（threadId=t1, runId=r2, resume=[int-1: resolved]）
    A-->>C: RUN_STARTED
    A-->>C: TOOL_CALL_RESULT（原 toolCallId）
    A-->>C: RUN_FINISHED（outcome: success）
```

### Interrupt 对象

```typescript
type Interrupt = {
  id: string
  reason: string             // 必填
  message?: string           // 给用户看的说明
  toolCallId?: string
  responseSchema?: JsonSchema  // 期望用户返回的数据结构
  expiresAt?: string         // ISO-8601，过期后恢复会报错
  metadata?: Record<string, any>
  subagentRunId?: string
}
```

`reason` 的核心取值：

| reason | 含义 |
|---|---|
| `tool_call` | 某个工具调用需要批准，必须带 `toolCallId` |
| `input_required` | 需要用户补充输入，应带 `responseSchema` |
| `confirmation` | 是 / 否确认，与工具无关 |

自定义原因用命名空间，如 `langgraph:database_modification`；客户端遇到不认识的原因不能报错。

### Resume

```typescript
resume?: Array<{
  interruptId: string
  status: "resolved" | "cancelled"
  payload?: any              // 用户的回答，按 responseSchema 校验
  metadata?: Record<string, any>  // 信封信息，如签名、路由键，不是回答本身
}>
```

- `resolved`：用户作了回应。**拒绝也是一种回应**，放在 payload 里（如 `{approved: false}`），而不是用 status 表示
- `cancelled`：用户没给出有意义的输入，省略 payload

### 契约规则

1. 恢复必须使用被中断运行的同一个 `threadId`
2. 每个 `interruptId` 必须对应上次 `interrupts[]` 中的某个 `id`
3. 一个 `resume` 数组必须覆盖**所有**未决中断，不支持部分恢复
4. 线程有未决中断时，任何新的运行都必须带 `resume`，否则 Agent 返回 `RUN_ERROR`
5. 重放同一个 resume 必须是安全的（幂等）
6. payload 不符合 `responseSchema`、已过 `expiresAt`、payload 缺失或错误，都返回 `RUN_ERROR`，不能静默失败
7. 中断前，Agent 必须发出恢复所需的 `STATE_SNAPSHOT` 和 `MESSAGES_SNAPSHOT`

### 示例：发邮件前审批

```json
{
  "type": "RUN_FINISHED", "threadId": "thread-1", "runId": "run-1",
  "outcome": {
    "type": "interrupt",
    "interrupts": [{
      "id": "int-abc123",
      "reason": "tool_call",
      "message": "Send email to a@b.com with subject 'Hi'?",
      "toolCallId": "tc-001",
      "responseSchema": {
        "type": "object",
        "properties": { "approved": { "type": "boolean" } },
        "required": ["approved"]
      }
    }]
  }
}
```

客户端恢复：

```json
{
  "threadId": "thread-1", "runId": "run-2",
  "resume": [{ "interruptId": "int-abc123", "status": "resolved", "payload": { "approved": true } }],
  "messages": [], "tools": [], "context": [], "forwardedProps": {}
}
```

Agent 在 run-2 中**不再重发**工具调用的 Start / Args / End，而是直接针对原 `toolCallId: "tc-001"` 发出 `TOOL_CALL_RESULT`，然后以 success 结束。

官方推荐的"批准并修改参数"的 responseSchema：

```json
{
  "type": "object",
  "properties": {
    "approved":   { "type": "boolean" },
    "editedArgs": { "type": "object", "description": "完整替换工具参数，不做合并" }
  },
  "required": ["approved"]
}
```

带 `metadata: { "ag-ui:tool-execution": "server" }` 的工具由服务端执行，客户端不得自行合成它的结果。

### 框架支持

- LangGraph（`@ag-ui/langgraph`、`ag-ui-langgraph`）：支持 resume；输出结构化 interrupt outcome 需要显式开启 `emitInterruptOutcome` / `emit_interrupt_outcome`
- AWS Strands（`@ag-ui/aws-strands`）：通过 `RUN_FINISHED.outcome` 转发中断
