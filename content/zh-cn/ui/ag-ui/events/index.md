---
title: "AG-UI 事件"
linkTitle: "事件"
weight: 30
date: 2026-12-01
description: >
  AG-UI 1.0 的 8 个事件家族、31 种事件类型及其字段，以及怎么用现有事件通知任务产物
---

> 资料来源：[Events](https://docs.ag-ui.com/concepts/events)、[Spec draft: basic](https://docs.ag-ui.com/spec/draft/basic)、[Subagents](https://docs.ag-ui.com/concepts/subagents)，2026-12 查阅。
>
> 注意：官方 Architecture 页面仍写着"16 种标准事件"，那是早期版本的数字。1.0 README 和规范均为 **31 种**，以此为准。

## 总览

| 家族 | 数量 | 事件类型 |
|---|---|---|
| 运行与步骤 | 5 | `RUN_STARTED` `RUN_FINISHED` `RUN_ERROR` `STEP_STARTED` `STEP_FINISHED` |
| 文本消息 | 4 | `TEXT_MESSAGE_START` `TEXT_MESSAGE_CONTENT` `TEXT_MESSAGE_END` `TEXT_MESSAGE_CHUNK` |
| 工具调用 | 5 | `TOOL_CALL_START` `TOOL_CALL_ARGS` `TOOL_CALL_END` `TOOL_CALL_CHUNK` `TOOL_CALL_RESULT` |
| 推理 | 7 | `REASONING_START` `REASONING_END` `REASONING_MESSAGE_START` `REASONING_MESSAGE_CONTENT` `REASONING_MESSAGE_END` `REASONING_MESSAGE_CHUNK` `REASONING_ENCRYPTED_VALUE` |
| 状态 | 3 | `STATE_SNAPSHOT` `STATE_DELTA` `MESSAGES_SNAPSHOT` |
| 活动 | 2 | `ACTIVITY_SNAPSHOT` `ACTIVITY_DELTA` |
| 子 Agent | 3 | `SUBAGENT_STARTED` `SUBAGENT_FINISHED` `SUBAGENT_ERROR` |
| 透传 | 2 | `RAW` `CUSTOM` |

## 三种模式

记住三种模式，31 种事件就不难理解：

1. **开始—内容—结束**（Start / Content / End）：用于流式文本和工具调用参数。Start 打开一个流，Content（或 Args）携带片段，End 关闭。片段按 `messageId` / `toolCallId` 归组、按到达顺序拼接。
2. **快照—增量**（Snapshot / Delta）：用于状态和活动。Snapshot 给出完整值，Delta 用 JSON Patch 给出增量。
3. **生命周期**（Started / Finished / Error）：用于运行、步骤和子 Agent。

另外，`*_CHUNK` 是便利事件：一个 Chunk 流会被展开成对应的 Start → Content → End，producer 不必自己管理开始和结束。

## 公共字段（BaseEvent）

```typescript
interface BaseEvent {
  type: EventType            // 必填，事件类型
  timestamp?: number         // 仅供参考，consumer 不得（MUST NOT）据此排序
  rawEvent?: any             // 由其他格式转换而来时，保留原始事件
  metadata?: Record<string, any>  // 如 token 用量、trace ID、结束原因
  subagentRunId?: string     // 大多数事件可带，标明由哪个子 Agent 产生
}
```

- `metadata` 会按键合并到该事件所构建的消息上，后写覆盖先写；`ag-ui` 这个键是保留的
- **"缺省即缺省"**：可选字段没有值时必须省略，不能写成 `null`；但必填字段的值可以是 `null`（如 `STATE_SNAPSHOT.snapshot`）
- 所有 ID（`threadId`、`runId`、`messageId`、`toolCallId`、`subagentRunId`）都是不透明字符串
- 事件应按收到的顺序处理

## 一个完整的事件流示例

用户问"北京天气怎么样"，Agent 调用一个后端工具后回答。下面是示意，只列出关键字段：

```mermaid
sequenceDiagram
    participant C as 前端（AG-UI Client）
    participant A as Agent
    C->>A: POST RunAgentInput（threadId=t1, runId=r1, messages）
    A-->>C: RUN_STARTED（threadId=t1, runId=r1）
    A-->>C: STEP_STARTED（stepName=plan）
    rect rgba(100, 150, 240, 0.12)
    Note over C,A: 工具调用：开始—参数—结束
    A-->>C: TOOL_CALL_START（toolCallId=tc1, toolCallName=get_weather）
    A-->>C: TOOL_CALL_ARGS（delta='{"city":'）
    A-->>C: TOOL_CALL_ARGS（delta='"北京"}'）
    A-->>C: TOOL_CALL_END（toolCallId=tc1）
    A-->>C: TOOL_CALL_RESULT（toolCallId=tc1, content='{"temp":3,"sky":"晴"}'）
    end
    A-->>C: STEP_FINISHED（stepName=plan）
    rect rgba(100, 200, 120, 0.12)
    Note over C,A: 文本消息：开始—内容—结束
    A-->>C: TEXT_MESSAGE_START（messageId=m3, role=assistant）
    A-->>C: TEXT_MESSAGE_CONTENT（delta="北京今天晴，"）
    A-->>C: TEXT_MESSAGE_CONTENT（delta="气温 3°C。"）
    A-->>C: TEXT_MESSAGE_END（messageId=m3）
    end
    A-->>C: RUN_FINISHED（outcome: success）
```

## 1. 运行与步骤

一次运行以 `RUN_STARTED` 开始，以 `RUN_FINISHED`（成功）或 `RUN_ERROR`（失败）结束，这两端是必须的。中间可以有若干对 `STEP_STARTED` / `STEP_FINISHED`。

| 事件 | 字段 |
|---|---|
| `RUN_STARTED` | `threadId`、`runId`、`parentRunId?`（谱系指针，用于分支 / 时间回溯）、`input?`（本次运行的完整输入，可省略已在历史中的消息） |
| `RUN_FINISHED` | `threadId`、`runId`、`result?`（任意结果）、`outcome?` |
| `RUN_ERROR` | `message`、`code?`。之后该运行不再有任何事件 |
| `STEP_STARTED` | `stepName`，例如图中的节点名或正在执行的函数名 |
| `STEP_FINISHED` | `stepName`，必须与对应的 `STEP_STARTED` 一致 |

`RUN_FINISHED.outcome` 是一个可辨识联合：

- 省略：旧版 producer，视为正常完成
- `{ type: "success" }`：成功
- `{ type: "interrupt", interrupts: [...] }`：运行暂停，等待人的输入。客户端用带 `resume` 的新运行来恢复，详见 [工具与中断](../tools-and-interrupts/)

## 2. 文本消息

| 事件 | 字段 |
|---|---|
| `TEXT_MESSAGE_START` | `messageId`、`role`（`developer` / `system` / `assistant` / `user` / `tool`） |
| `TEXT_MESSAGE_CONTENT` | `messageId`、`delta`（非空文本片段） |
| `TEXT_MESSAGE_END` | `messageId` |
| `TEXT_MESSAGE_CHUNK` | `messageId?`（第一个 chunk 必填）、`role?`（默认 `assistant`）、`delta?` |

`TEXT_MESSAGE_CHUNK` 的展开规则：第一个 chunk 产生 START；每个带 `delta` 的 chunk 产生 CONTENT；当流切换到新的 `messageId` 或结束时，自动产生 END。

## 3. 工具调用

| 事件 | 字段 |
|---|---|
| `TOOL_CALL_START` | `toolCallId`、`toolCallName`、`parentMessageId?`（所属的 assistant 消息） |
| `TOOL_CALL_ARGS` | `toolCallId`、`delta`（参数片段，通常是 JSON 的一部分） |
| `TOOL_CALL_END` | `toolCallId` |
| `TOOL_CALL_CHUNK` | `toolCallId?` / `toolCallName?`（第一个 chunk 必填）、`parentMessageId?`、`delta?` |
| `TOOL_CALL_RESULT` | `messageId`（结果所属的 tool 消息）、`toolCallId`、`content`、`role?`（通常是 `tool`）。整体一次性发送，不流式 |

参数是流式的：前端可以边收边展示"Agent 正在填写的参数"。

## 4. 推理

用来展示推理过程的**摘要**等信号，而不是暴露原始思维链；同时支持加密推理，以便在多轮之间携带模型的推理状态（参考了 OpenAI 的 encrypted reasoning items 和 Gemini 的 thought signatures）。

| 事件 | 字段 |
|---|---|
| `REASONING_START` | `messageId` |
| `REASONING_MESSAGE_START` | `messageId`、`role`（`reasoning`） |
| `REASONING_MESSAGE_CONTENT` | `messageId`、`delta`（非空） |
| `REASONING_MESSAGE_END` | `messageId` |
| `REASONING_MESSAGE_CHUNK` | `messageId`、`delta`（空字符串表示关闭该消息） |
| `REASONING_END` | `messageId` |
| `REASONING_ENCRYPTED_VALUE` | `subtype`（`message` / `tool-call`）、`entityId`（消息或工具调用的 ID）、`encryptedValue`。客户端原样保存、原样回传 |

顺序：`REASONING_START` → `REASONING_MESSAGE_START` → `REASONING_MESSAGE_CONTENT`… → `REASONING_MESSAGE_END` → `REASONING_END`。

旧的 `THINKING_*` 事件已废弃，对应关系：`THINKING_START` → `REASONING_START`，`THINKING_TEXT_MESSAGE_*` → `REASONING_MESSAGE_*`，`THINKING_END` → `REASONING_END`。

## 5. 状态

| 事件 | 字段 | 语义 |
|---|---|---|
| `STATE_SNAPSHOT` | `snapshot` | 完整状态，前端**替换**而不是合并 |
| `STATE_DELTA` | `delta`（RFC 6902 JSON Patch 操作数组） | 按顺序应用；发现不一致可以请求新的快照 |
| `MESSAGES_SNAPSHOT` | `messages` | 完整消息历史，用于初始化、断线重连、新用户加入 |

`MESSAGES_SNAPSHOT` 中的 `activity` 和 `reasoning` 消息按角色"全有或全无"：快照里出现了某个角色的消息，就代表该角色的全部消息；一条都没有，客户端保留自己已有的。详见 [状态](../state/)。

## 6. 活动

活动是夹在聊天消息之间的**结构化进行中更新**，比如"正在搜索…""执行计划第 2/5 步"。它采用快照—增量模式，产生 `role: "activity"` 的消息，只在前端显示，**永远不会回传给 Agent**。

| 事件 | 字段 |
|---|---|
| `ACTIVITY_SNAPSHOT` | `messageId`、`activityType`（如 `PLAN`、`SEARCH`）、`content`（完整的结构化内容）、`replace?`（默认 `true`；为 `false` 时若消息已存在则忽略） |
| `ACTIVITY_DELTA` | `messageId`、`activityType`、`patch`（JSON Patch 数组） |

活动消息的 `messageId` 不能与文本或推理消息重用。

## 7. 子 Agent

子 Agent 事件解决的是**归属**（这个事件是谁产生的），不是编排；调度仍由 Agent 框架负责。

| 事件 | 字段 |
|---|---|
| `SUBAGENT_STARTED` | `subagentRunId`、`name`（子 Agent 的类型名，用于显示）、`description?`、`parentSubagentRunId?`（嵌套）、`parentToolCallId?`（由哪个工具调用派生）、`parentMessageId?` |
| `SUBAGENT_FINISHED` | `subagentRunId`、`result?`、`outcome?`（`{type:"success"}` 或 `{type:"suspended", interruptIds?}`） |
| `SUBAGENT_ERROR` | `subagentRunId`、`message`、`code?` |

- `subagentRunId` 标识**一次调用**，不是可复用的子 Agent 定义；子 Agent 的种类看 `name`
- 大多数事件可以带 `subagentRunId`，不带则属于父 Agent；`RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`、`MESSAGES_SNAPSHOT` 不能带
- 子 Agent 可以嵌套，也可以并发
- 状态仍然是每个运行一份；状态事件上的 `subagentRunId` 只表示来源，不存在"子 Agent 私有状态"
- 子 Agent 等待中断时以 `outcome: {type:"suspended"}` 结束，整个运行以 interrupt 结束
- 兼容性：老客户端不认识这三个生命周期事件；只加 `subagentRunId` 属性是安全的

## 8. 透传

| 事件 | 字段 | 用途 |
|---|---|---|
| `RAW` | `event`（原样保留）、`source?` | 承载来自外部系统的原始事件 |
| `CUSTOM` | `name`、`value` | 应用自定义事件，是协议正式的扩展点，团队应自行文档化 |

## 草案中的事件

- `META_EVENT`（草案）：`metaType`（如 `thumbs_up`、`tag`）、`payload`，可以出现在流的任何位置，作为旁路注解，例如用户反馈

## 任务完成后的产物：没有专门事件，用现有事件组合

AG-UI 没有"产物生成"这类事件，也不负责保存任务元数据。它只规定事件怎么传，持久化由后端自己做。所以要分成三件事来看：

| 要做的事 | AG-UI 能不能做 | 由谁负责 |
|---|---|---|
| 保存产物文件和任务元数据（taskId、状态、发起人、产物列表） | 不能 | 后端的任务服务、对象存储，或 A2A |
| 运行过程中告诉前端"产物生成了" | 能，用现有事件组合 | AG-UI |
| 发起人不在线时也能收到通知 | 不能，事件只发给当前连着这次运行的前端 | Matrix 或其他通知渠道 |

这和 [分工与选型](../../matrix/division/#任务与产物放在哪里) 里的原则一致：**任务和产物的权威记录放在任务服务（或 A2A）里，AG-UI 和 Matrix 只放副本和通知。** A2A 有现成的 Task 状态和 `TaskArtifactUpdateEvent`，语义上正好对应"任务完成并生成产物"。

### 可以用的事件

| 事件 | 怎么用 | 局限 |
|---|---|---|
| `RUN_FINISHED.result` | 运行结束时附上产物清单，可以是任意 JSON | 只在这次运行的事件流里出现，发出去就没了 |
| `STATE_SNAPSHOT` / `STATE_DELTA` | 把产物引用写进共享状态，如 `state.artifacts[]`，前端可以一直显示 | 状态是会话级的"当前值"，没有历史，也不保证持久化 |
| `ACTIVITY_SNAPSHOT` | 在消息列表里插一张"已生成 竞品分析.pdf"卡片，`activityType` 自定，如 `ARTIFACT` | 只在前端显示，不回传给 Agent，不是存储 |
| `TOOL_CALL_RESULT` | 产物由某个工具生成（如 `generate_report`）时，结果里带上产物引用，会进入消息历史，Agent 后续能看到 | 语义是"工具结果"，不是"任务产物" |
| `SUBAGENT_FINISHED.result` | 产物由子 Agent 生成时，在子 Agent 结束时带上 | 同 `RUN_FINISHED.result`，不持久 |
| `CUSTOM` | 自定义 `artifact.created` 之类的事件 | 不是标准，前端要自己约定、自己处理 |

断线重连后能不能看到产物，取决于后端有没有把状态和消息存下来，再用 `STATE_SNAPSHOT`、`MESSAGES_SNAPSHOT` 发回去。

### 推荐做法：先保存，再推送引用，必要时兜底通知

```mermaid
sequenceDiagram
    participant U as 发起人（前端）
    participant A as Agent 后端
    participant S as 任务服务 / 对象存储
    participant M as Matrix 等通知渠道
    A->>S: 1. 保存产物文件，写入任务元数据
    S-->>A: artifactId、uri
    A-->>U: 2. STATE_DELTA：artifacts 里加一条引用
    A-->>U: ACTIVITY_SNAPSHOT：产物卡片（可选）
    A-->>U: RUN_FINISHED：result 带 taskId 和产物 ID
    A->>M: 3. 发起人可能不在线时，发消息带上 taskId 和链接
```

事件里只带引用，不带文件本身：

```json
{"type": "STATE_DELTA", "delta": [
  {"op": "add", "path": "/artifacts/-", "value": {
    "artifactId": "art_123", "taskId": "task_42",
    "name": "竞品分析.pdf", "mimeType": "application/pdf",
    "uri": "https://files.example.com/art_123", "size": 482113
  }}
]}
{"type": "ACTIVITY_SNAPSHOT", "messageId": "act_7", "activityType": "ARTIFACT",
 "content": {"artifactId": "art_123", "name": "竞品分析.pdf", "uri": "https://files.example.com/art_123"}}
{"type": "RUN_FINISHED", "threadId": "t1", "runId": "r9", "outcome": {"type": "success"},
 "result": {"taskId": "task_42", "status": "completed", "artifacts": ["art_123"]}}
```

要点：

- **顺序**：先写进任务服务，再发事件。否则前端拿到的引用可能指向还不存在的记录
- **状态和结果各管一头**：`STATE_DELTA` 让产物在会话里一直可见，`RUN_FINISHED.result` 告诉调用方"这次运行产出了什么"，程序化的调用方只看后者就够了
- **字段自定**：`artifacts` 的结构不是 AG-UI 规定的，团队应当文档化；可以参考 A2A Artifact 的字段（`artifactId`、`name`、`parts`），以后接 A2A 时少一层转换
