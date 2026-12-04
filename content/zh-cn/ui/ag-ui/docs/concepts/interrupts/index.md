---
title: "中断"
linkTitle: "中断"
weight: 80
date: 2026-12-02
description: >
  Agent User Interaction Protocol 中人在回路（human-in-the-loop）的暂停与恢复。
---

Agent 有时需要暂停：在执行敏感操作前获得人工批准，请求结构化输入，或等待带外策略决策。AG-UI 将其暴露为**感知中断的运行生命周期**——一种终端模型，其中运行以中断结果结束，而客户端携带每个中断的响应启动一个新的运行。

## 生命周期 {#lifecycle}

```mermaid
sequenceDiagram
  participant Agent
  participant Client as 客户端应用

  Note over Agent,Client: 运行 1 开始
  Agent-->>Client: RunStarted (runId: r1)
  Agent-->>Client: ...ToolCall* / TextMessage* / StateSnapshot...
  Note over Agent,Client: Agent 需要用户输入——先发出快照，然后中断
  Agent-->>Client: RunFinished { outcome: { type: "interrupt", interrupts: [...] } }

  Note over Agent,Client: 用户处理中断
  Client-->>Agent: RunAgentInput { threadId, resume: [{interruptId, status, payload?}, ...] }

  Note over Agent,Client: 运行 2 开始；resume[].interruptId 指回运行 1 的中断
  Agent-->>Client: RunStarted (runId: r2)
  Agent-->>Client: ...continue / ToolCallResult / ...
  Agent-->>Client: RunFinished { outcome: { type: "success" }, result }
```

## 运行结果 {#run-outcomes}

`RunFinished` 携带一个可选的 `outcome` 字段——这是一个可辨识联合，变体特定的数据嵌套在其内部：

* **省略** — 旧版/向后兼容。视为正常完成。尚未了解中断的既有 AG-UI 客户端仍会发出这种形状，新的读取方应当接受它。
* `{ type: "success" }` — 运行正常完成。可选的 `result` 为了向后兼容仍留在事件根部。
* `{ type: "interrupt", interrupts: [...] }` — 运行因等待用户输入而暂停。`interrupts` 是一个非空数组，它位于 outcome 内部，因此会随需要它的变体一起传递。

```typescript
type RunFinishedOutcome =
  | { type: "success" }
  | { type: "interrupt"; interrupts: Interrupt[] }

type RunFinishedEvent = {
  type: "RUN_FINISHED"
  threadId: string
  runId: string
  result?: unknown
  outcome?: RunFinishedOutcome
}
```

因为 `outcome` 是可选的，一个从未听说过中断的旧生产者（没有 `outcome` 字段）在新的 schema 下仍然能通过 `RunFinished` 事件的校验——客户端只需在关心感知中断的变体时才检查 `outcome`。

## Interrupt 类型 {#the-interrupt-type}

```typescript
type Interrupt = {
  id: string
  reason: string
  message?: string
  toolCallId?: string
  responseSchema?: JsonSchema
  expiresAt?: string
  metadata?: Record<string, any>
  subagentRunId?: string
}
```

| 字段 | 用途 |
| - | - |
| `id` | 跨中断、恢复、幂等性和审计的关联键。 |
| `reason` | 分类路由提示——参见 [原因分类](#reason-taxonomy)。 |
| `message` | 人类可读的提示。通用的兜底 UI 内容。 |
| `toolCallId` | 将中断绑定到先前的 `ToolCall*` 序列。 |
| `responseSchema` | 用于期望的 `resume.payload` 的 JSON Schema。 |
| `expiresAt` | 可选的 ISO-8601 TTL。过期的恢复会产生 `RunError`。 |
| `metadata` | 自由形式的框架特定数据。 |
| `subagentRunId` | 其工作引发了此中断的子代理——根级中断则缺失。归属信息按中断存放，因为一次运行可以携带来自多个子代理的中断。同时发出子代理生命周期事件的生产者还会以 `outcome: { type: "suspended" }` 关闭子代理——生命周期事件仍是可选的，因此这里的归属信息本身即可独立成立（参见 [子代理](../subagents/#suspension)）。 |

## 恢复运行 {#resuming-a-run}

同一线程上的下一个 `RunAgentInput` 携带一个 `resume` 数组：

```typescript
type RunAgentInput = {
  // ... existing fields
  resume?: Array<{
    interruptId: string
    status: "resolved" | "cancelled"
    payload?: any
    metadata?: Record<string, any>
  }>
}
```

* `resolved` — 用户已响应。`payload` 携带响应，并依据中断的 `responseSchema` 进行校验。拒绝在 payload 内部表达（例如 `{ approved: false }`），而不是作为单独的状态。
* `cancelled` — 用户放弃且未提供有意义的输入。`payload` 应省略。
* `metadata` — 关于响应的可选信封数据（例如证明人工决策未被篡改的签名，或路由键），与 `payload` 相对，后者是 Agent 所请求并将据以行动的答案。按键开放；键下允许任何 JSON 值，包括 `null`。对象本身要么缺失，要么是对象，永远不为 `null`。`ag-ui` 键保留给 AG-UI 自身使用。两种状态均允许。

## 契约规则 {#contract-rules}

1. **同一线程。** 恢复请求必须使用与被中断运行相同的 `threadId`。
2. **恢复关联。** `resume[].interruptId` 必须引用被中断运行的 `interrupts[]` 中的某个 `id`。`parentRunId` 是正交的——它保留其现有的 AG-UI 分支/时间旅行语义。
3. **覆盖所有未决中断。** 单个 `resume` 数组必须处理被中断运行中的每一个未决中断。不支持部分恢复。
4. **未决中断阻止新输入。** 如果线程存在未解决的中断，该线程上的任何 `RunAgentInput` 都必须包含处理它们的 `resume`。收到不符合约定输入的 Agent 必须发出 `RunError`。
5. **幂等性。** 具有相同 `(threadId, interruptId, status, payload)` 的恢复必须可安全重放。
6. **Payload 校验。** 如果中断声明了 `responseSchema`，Agent 可以校验对应的恢复 `payload`，并在不匹配时发出 `RunError`。客户端应在提交前进行校验。
7. **过期强制执行。** 客户端不得在中断的 `expiresAt` 之后提交恢复。过期的恢复会产生 `RunError`。
8. **优雅处理。** Agent 应通过 `RunError` 处理缺失或无效的恢复 payload，而不是静默失败。

## 中断边界处的状态 {#state-at-the-interrupt-boundary}

在中断发生的时刻，Agent 必须在携带该中断的 `RunFinished` 事件**之前**，通过 `StateSnapshot` 和 `MessagesSnapshot` 事件发出恢复所需的任何状态。

这条规则使协议与恢复模式无关：重放式延续（从消息 + 状态重建上下文）和检查点式延续（恢复被挂起的协程）在恢复时都必须产生相同的可观察行为。框架原生的检查点是一种实现优化，而不是协议契约。

## 错误处理 {#error-handling}

`RunError` 是唯一的错误事件。`outcome` 枚举不携带 `"error"` 值。会产生 `RunError` 的中断特定错误条件：

* 恢复在中断的 `expiresAt` 之后到达。
* 恢复 payload 未通过其 `responseSchema` 的校验。
* 恢复引用了 Agent 无法关联的 `interruptId`。
* 恢复未能处理每一个未决中断（违反规则 3）。
* 在存在未决中断的线程上，`RunAgentInput` 省略了 `resume`（违反规则 4）。

## 原因分类 {#reason-taxonomy}

`reason` 是必需的字符串。一小组核心值由规范定义；任何其他字符串都是有效的扩展。

### 核心值 {#core-values}

| 值 | 语义 | 典型伴随字段 |
| - | - | - |
| `tool_call` | 绑定到等待决策的特定工具调用的中断。 | 必须设置 `toolCallId`。 |
| `input_required` | Agent 需要结构化输入才能继续。 | 应设置 `responseSchema`。 |
| `confirmation` | 不绑定到工具的独立是/否决策。 | `responseSchema` 可选；默认为布尔值。 |

### 自定义原因 {#custom-reasons}

任何其他字符串都是有效的。Agent 应将自定义原因命名为 `<framework>:<name>` 形式（例如 `langgraph:database_modification`、`mastra:workflow_suspend`）。`core:` 前缀保留给未来的规范新增内容。

### 客户端路由 {#client-routing}

* 客户端应针对已知核心值进行分支，以提供专门的 UI。
* 对于未知原因，客户端不得报错。应基于 `message`、`responseSchema` 和 `metadata` 进行渲染。

## 工具绑定的中断 {#tool-bound-interrupts}

当中断携带 `reason: "tool_call"` 和 `toolCallId` 时，工具调用及其解决跨越两次运行。完整的审计轨迹为：

1. 被中断运行中的 `ToolCallArgs`（Agent 的提议）。
2. 恢复运行中的 `RunAgentInput.resume` payload（用户决策与编辑）。
3. 恢复运行中的 `ToolCallResult`（实际执行结果）。

Agent **不会**在恢复的运行中重新发出 `ToolCallStart`/`ToolCallArgs`/`ToolCallEnd`——它会针对原始 `toolCallId` 发出 `ToolCallResult`。

### 服务端拥有的工具执行 {#server-owned-tool-execution}

生产者可以用 `metadata: { "ag-ui:tool-execution": "server" }` 标记工具绑定的中断，以明确标识服务端拥有的工具。客户端在 `resume` 中发送用户的批准或拒绝，且不得根据该决策合成工具结果消息。服务端针对原始 `toolCallId` 提供实际执行结果。.NET 适配器会为原生工具批准请求发出此标记。

在持久化或恢复未决中断时请保留此元数据。它的缺失并不确立工具所有权；现有的前端完成契约保持不变。该标记向客户端描述执行所有权，并不是授权凭据：服务端仍必须校验决策，并拒绝客户端为服务端拥有的工具提供的结果。

### 带编辑的批准 {#approve-with-edits}

对于支持带编辑批准的工具绑定中断，推荐的 `responseSchema` 模式如下：

```json
{
  "type": "object",
  "properties": {
    "approved": { "type": "boolean" },
    "editedArgs": {
      "type": "object",
      "description": "Full replacement of the tool args. Not merged."
    }
  },
  "required": ["approved"]
}
```

`editedArgs` 是完全替换，而不是部分合并。它在 schema 中的存在是**能力信号**，表明客户端可以提供编辑 UI。

## 示例 {#examples}

### 最小工具批准 {#minimal-tool-approval}

Agent 在提议 `sendEmail` 后中断：

```json
{
  "type": "RUN_FINISHED",
  "threadId": "thread-1",
  "runId": "run-1",
  "outcome": {
    "type": "interrupt",
    "interrupts": [
      {
        "id": "int-abc123",
        "reason": "tool_call",
        "message": "Send email to a@b.com with subject 'Hi'?",
        "toolCallId": "tc-001",
        "responseSchema": {
          "type": "object",
          "properties": { "approved": { "type": "boolean" } },
          "required": ["approved"]
        }
      }
    ]
  }
}
```

客户端提交恢复：

```json
{
  "threadId": "thread-1",
  "runId": "run-2",
  "resume": [
    {
      "interruptId": "int-abc123",
      "status": "resolved",
      "payload": { "approved": true }
    }
  ]
}
```

Agent 在 `run-2` 中继续，针对 `tc-001` 发出 `ToolCallResult`，然后发出 `RunFinished { outcome: { type: "success" } }`。

### 带编辑的批准（完整审计） {#approve-with-edits-full-audit}

```json
{
  "type": "RUN_FINISHED",
  "threadId": "thread-2",
  "runId": "run-10",
  "outcome": {
    "type": "interrupt",
    "interrupts": [
      {
        "id": "int-email-edit",
        "reason": "tool_call",
        "message": "Send email to a@b.com? You can edit the body before approving.",
        "toolCallId": "tc-42",
        "responseSchema": {
          "type": "object",
          "properties": {
            "approved": { "type": "boolean" },
            "editedArgs": {
              "type": "object",
              "properties": {
                "to": { "type": "string", "format": "email" },
                "subject": { "type": "string" },
                "body": { "type": "string" }
              }
            }
          },
          "required": ["approved"]
        },
        "metadata": {
          "langgraph": {
            "checkpointId": "ckpt-xyz",
            "nodeId": "tool_executor"
          }
        }
      }
    ]
  }
}
```

客户端带编辑的恢复：

```json
{
  "threadId": "thread-2",
  "runId": "run-11",
  "resume": [
    {
      "interruptId": "int-email-edit",
      "status": "resolved",
      "payload": {
        "approved": true,
        "editedArgs": {
          "to": "a@b.com",
          "subject": "Hi",
          "body": "Hi (revised per my note)"
        }
      }
    }
  ]
}
```

`tc-42` 的审计轨迹：

* `run-10` 的 `ToolCallArgs` — 原始提议。
* `run-11` 的 `RunAgentInput.resume[0].payload.editedArgs` — 用户编辑。
* `run-11` 的 `ToolCallResult` — 实际结果。

### 并行中断 {#parallel-interrupts}

```json
{
  "type": "RUN_FINISHED",
  "threadId": "thread-3",
  "runId": "run-20",
  "outcome": {
    "type": "interrupt",
    "interrupts": [
      {
        "id": "i-1",
        "reason": "tool_call",
        "toolCallId": "tc-a",
        "message": "Approve sendEmail to x@y.com?"
      },
      {
        "id": "i-2",
        "reason": "tool_call",
        "toolCallId": "tc-b",
        "message": "Approve sendEmail to y@z.com?"
      },
      {
        "id": "i-3",
        "reason": "tool_call",
        "toolCallId": "tc-c",
        "message": "Approve sendEmail to z@w.com?"
      }
    ]
  }
}
```

客户端批准两个，取消一个：

```json
{
  "threadId": "thread-3",
  "runId": "run-21",
  "resume": [
    {
      "interruptId": "i-1",
      "status": "resolved",
      "payload": { "approved": true }
    },
    {
      "interruptId": "i-2",
      "status": "resolved",
      "payload": { "approved": true }
    },
    { "interruptId": "i-3", "status": "cancelled" }
  ]
}
```

在 `run-21` 中，Agent 为 `tc-a` 和 `tc-b` 发出 `ToolCallResult`，并将 `tc-c` 视为未执行。

### 非工具输入请求 {#non-tool-input-request}

```json
{
  "type": "RUN_FINISHED",
  "threadId": "thread-4",
  "runId": "run-30",
  "outcome": {
    "type": "interrupt",
    "interrupts": [
      {
        "id": "int-form",
        "reason": "input_required",
        "message": "Please provide the quarterly filing details.",
        "responseSchema": {
          "type": "object",
          "properties": {
            "quarter": { "type": "string", "enum": ["Q1", "Q2", "Q3", "Q4"] },
            "year": { "type": "integer", "minimum": 2000 },
            "revenue": { "type": "number" }
          },
          "required": ["quarter", "year", "revenue"]
        },
        "expiresAt": "2026-04-20T17:00:00Z"
      }
    ]
  }
}
```

客户端响应：

```json
{
  "threadId": "thread-4",
  "runId": "run-31",
  "resume": [
    {
      "interruptId": "int-form",
      "status": "resolved",
      "payload": { "quarter": "Q1", "year": 2026, "revenue": 4200000 }
    }
  ]
}
```

## 框架集成 {#framework-integrations}

| 框架 | 包 | 中断支持 |
| - | - | - |
| LangGraph | `@ag-ui/langgraph` / `ag-ui-langgraph` | ✅ 接受 `RunAgentInput.resume[]`。可以发出 `RunFinishedEvent.outcome = {type:"interrupt"}` — 通过 `emitInterruptOutcome` / `emit_interrupt_outcome` 选择启用（默认关闭；通过 `command.resume` 恢复的旧版客户端一旦看到结构化结果就会停止恢复）。默认发出旧版 `CustomEvent(name="on_interrupt")`；可通过 `enableLegacyOnInterruptEvent: false` 禁用。提供子类钩子用于自定义 HITL 转换。 |
| AWS Strands | `@ag-ui/aws-strands` | ✅ 通过 `RunFinishedEvent.outcome` 转发原生 Strands 中断。 |

## 相关内容 {#related}

* [事件](../events/) — `RunFinished` 如何融入更广泛的事件流。
* [能力](../capabilities/) — Agent 声明的 `humanInTheLoop.interrupts` 和 `humanInTheLoop.approveWithEdits` 标志。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/interrupts)
