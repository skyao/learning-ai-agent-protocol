---
title: "场景 1：纯文本一问一答"
linkTitle: "纯文本一问一答"
weight: 10
date: 2026-12-02
description: >
  用户发一句文本、Agent 回一段文本，用到 AG-UI 的哪些功能；也是所有其他场景的骨架
---

> 依据：[Architecture](https://docs.ag-ui.com/concepts/architecture)、[Events](https://docs.ag-ui.com/concepts/events)、[Messages](https://docs.ag-ui.com/concepts/messages)、[Core Types](https://docs.ag-ui.com/sdk/js/core/types)，以及本站[架构](../../architecture/)、[事件](../../events/)、[消息](../../messages/)三页的整理。

## 场景

用户在输入框里打"你好，介绍一下你自己"，回车。Agent 逐字流式地回一段文字。没有工具、没有思考过程、没有状态。

## 用到的功能

| 功能 | 方向 | 必须？ | 作用 |
|---|---|---|---|
| `RunAgentInput` | 前端 → Agent | 必须 | 一次运行的请求体 |
| `threadId` | 请求 | 必须 | 这次对话属于哪个会话 |
| `runId` | 请求 | 必须 | 这一次运行的 ID，由前端生成，同一会话内不重复 |
| `messages`（一条 `user` 消息） | 请求 | 必须 | 用户说的话 |
| `tools` / `context` / `forwardedProps` | 请求 | 字段要有，内容为空 | 这个场景用不到：`[]`、`[]`、`{}` |
| `state` | 请求 | 可省略 | 没有共享状态就不传 |
| `RUN_STARTED` | Agent → 前端 | 必须 | 运行开始：前端显示"思考中"、启用停止按钮 |
| `TEXT_MESSAGE_START` | Agent → 前端 | 必须（或用 Chunk） | 新开一条 `assistant` 消息气泡 |
| `TEXT_MESSAGE_CONTENT` | Agent → 前端 | 必须（或用 Chunk） | 把一段 `delta` 追加到气泡里，出现多次 |
| `TEXT_MESSAGE_END` | Agent → 前端 | 必须（或用 Chunk） | 这条消息写完了 |
| `RUN_FINISHED` | Agent → 前端 | 必须（失败时换成 `RUN_ERROR`） | 运行结束：收起"思考中"、恢复输入框 |

一共 **1 个请求 + 5 种事件**。AG-UI 的 31 种事件里，这个场景只用 5 种，剩下的都是在它上面叠加的。

## 整体时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant F as 前端（AG-UI Client）
    participant A as Agent
    U->>F: 输入"你好，介绍一下你自己"，回车
    Note over F: 本地先把 user 消息加入列表并显示<br/>生成 runId
    F->>A: POST RunAgentInput<br/>threadId=t1, runId=r1, messages=[user]
    A-->>F: RUN_STARTED（t1, r1）
    Note over F: 显示"思考中"，输入框禁用，出现停止按钮
    A-->>F: TEXT_MESSAGE_START（messageId=m2, role=assistant）
    Note over F: 新建一个空的 assistant 气泡
    loop 模型每吐出一段
        A-->>F: TEXT_MESSAGE_CONTENT（m2, delta="…"）
        Note over F: 追加到气泡
    end
    A-->>F: TEXT_MESSAGE_END（m2）
    A-->>F: RUN_FINISHED（t1, r1, outcome=success）
    Note over F: 收起"思考中"，输入框恢复
```

## 第一步：前端发请求

前端做三件事：

1. **自己生成 user 消息的 `id`**，并立刻把它显示在列表里。Agent 不会把用户消息再发回来，前端不用等
2. **生成一个新的 `runId`**；`threadId` 第一次对话时新生成，之后沿用
3. POST 请求体，`Accept: text/event-stream`

```json
{
  "threadId": "t1",
  "runId": "r1",
  "messages": [
    { "id": "m1", "role": "user", "content": "你好，介绍一下你自己" }
  ],
  "tools": [],
  "context": [],
  "forwardedProps": {}
}
```

- `content` 是普通字符串。发图片时才用 `ContentPart` 数组（场景 11）
- `state` 省略即可。AG-UI 的约定是"缺省就是缺省"，不要写成 `"state": null` 来表示没有
- `tools` 只放**前端**工具。Agent 自己有没有后端工具，和这里无关

## 第二步：Agent 返回事件流

用 HTTP + SSE 时，线上的字节大致如下，每个事件一行 `data:`，空行分隔：

```text
data: {"type":"RUN_STARTED","threadId":"t1","runId":"r1"}

data: {"type":"TEXT_MESSAGE_START","messageId":"m2","role":"assistant"}

data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"m2","delta":"你好！我是"}

data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"m2","delta":"一个 AI 助手，"}

data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"m2","delta":"可以回答问题、写代码。"}

data: {"type":"TEXT_MESSAGE_END","messageId":"m2"}

data: {"type":"RUN_FINISHED","threadId":"t1","runId":"r1","outcome":{"type":"success"}}

```

逐个看：

| 事件 | 关键字段 | 规则 |
|---|---|---|
| `RUN_STARTED` | `threadId`、`runId` | 必须是流里的**第一个**事件；两个 ID 与请求一致 |
| `TEXT_MESSAGE_START` | `messageId`、`role` | `messageId` 由 **Agent** 生成；纯文本回复的 `role` 是 `assistant` |
| `TEXT_MESSAGE_CONTENT` | `messageId`、`delta` | `delta` **不能是空字符串**；按到达顺序拼接 |
| `TEXT_MESSAGE_END` | `messageId` | 关闭这条消息；之后不能再往这个 `messageId` 追加 |
| `RUN_FINISHED` | `threadId`、`runId`、`outcome?` | 必须是**最后一个**事件；`outcome` 省略也视为成功（兼容旧 producer） |

### 谁生成哪个 ID

```mermaid
flowchart LR
    subgraph FE["前端生成"]
        T["threadId<br/>会话"]
        R["runId<br/>每次运行"]
        M1["user 消息 id"]
    end
    subgraph AG["Agent 生成"]
        M2["assistant 消息 messageId"]
    end
```

所有 ID 都是不透明字符串，前端不要解析它们的格式。

### 偷懒写法：`TEXT_MESSAGE_CHUNK`

如果 Agent 拿到的模型输出没有明确的"开始 / 结束"边界（很多 SDK 只给一串文本片段），可以只发 Chunk：

```text
data: {"type":"RUN_STARTED","threadId":"t1","runId":"r1"}
data: {"type":"TEXT_MESSAGE_CHUNK","messageId":"m2","role":"assistant","delta":"你好！我是"}
data: {"type":"TEXT_MESSAGE_CHUNK","messageId":"m2","delta":"一个 AI 助手。"}
data: {"type":"RUN_FINISHED","threadId":"t1","runId":"r1"}
```

客户端 SDK 会把它展开成 START → CONTENT… → END：第一个 Chunk 产生 START，后续带 `delta` 的产生 CONTENT，切换到新 `messageId` 或流结束时自动补 END。**前端看到的仍然是三段式事件**，所以前端代码只需要处理三段式。

什么时候用哪种：

| Agent 侧情况 | 用 |
|---|---|
| 知道一条消息何时开始、何时结束（大多数框架都知道） | `START` / `CONTENT` / `END` |
| 只有一串片段，懒得自己维护起止 | `CHUNK` |

### 另一种偷懒：一次性快照

[架构](../../architecture/#核心接口runinput)页里那个最小示例不流式，直接用 `MESSAGES_SNAPSHOT` 把整段回复一次给出。这样也合法，但用户看不到逐字输出，而且快照是**整个历史**，不是"追加一条"。只适合 demo 或回复本来就不流式的 Agent。正常对话用文本消息事件。

## 第三步：前端处理事件

前端的核心是一个按事件类型分派的 reducer：

```typescript
function onEvent(ev: BaseEvent) {
  switch (ev.type) {
    case "RUN_STARTED":
      ui.running = true                       // "思考中"、停止按钮
      break
    case "TEXT_MESSAGE_START":
      messages.push({ id: ev.messageId, role: ev.role, content: "" })
      break
    case "TEXT_MESSAGE_CONTENT":
      find(ev.messageId).content += ev.delta  // 按 messageId 找，不要假设是最后一条
      break
    case "TEXT_MESSAGE_END":
      find(ev.messageId).done = true          // 可以在这里做 Markdown 最终渲染
      break
    case "RUN_FINISHED":
      ui.running = false
      break
    case "RUN_ERROR":
      ui.running = false
      ui.error = ev.message
      break
    default:
      // 不认识的事件忽略，不要报错：Agent 可能发 STEP_*、REASONING_* 等
  }
}
```

两条要点：

- **按 `messageId` 找消息**，不要"往最后一条追加"。到后面的场景里，一次运行会有多条消息、工具调用和推理交错出现
- **不认识的事件直接忽略**。即使前端只做了纯文本，Agent 也可能顺手发 `STEP_STARTED`、`REASONING_*`、带 token 用量的 `metadata`，忽略它们不影响对话

用官方 TS SDK 的 `HttpAgent` 时，SSE 解析、Chunk 展开、消息累积都已经做好，前端主要写的就是上面这段分派。

## 第二轮怎么发

用户接着问"你能做什么"。AG-UI 的请求是**无状态**的：每次运行都带上完整的消息历史。

```json
{
  "threadId": "t1",
  "runId": "r2",
  "messages": [
    { "id": "m1", "role": "user",      "content": "你好，介绍一下你自己" },
    { "id": "m2", "role": "assistant", "content": "你好！我是一个 AI 助手，可以回答问题、写代码。" },
    { "id": "m3", "role": "user",      "content": "你能做什么" }
  ],
  "tools": [],
  "context": [],
  "forwardedProps": {}
}
```

- `threadId` **不变**，`runId` **换新的**
- 上一轮流式拼出来的 assistant 消息，用 Agent 给的 `messageId`（`m2`）原样放进历史
- Agent 也可以自己在服务端按 `threadId` 存历史、只看最后一条；但协议层面的默认约定是前端发全量。具体由前后端约定，本站[实践](../../practice/gateway-config/#三种历史模式)里的网关就把这件事做成了可配置

```mermaid
flowchart LR
    subgraph Thread["threadId = t1"]
        direction LR
        R1["run r1<br/>发：[m1]<br/>收：m2"] --> R2["run r2<br/>发：[m1, m2, m3]<br/>收：m4"] --> R3["run r3<br/>发：[m1 … m5]<br/>收：m6"]
    end
```

## 出错和停止

这两件事在最简单的对话里也会遇到，所以放在场景 1 一起讲。

### 出错：`RUN_ERROR`

模型超时、限流、Agent 崩溃时，Agent 发 `RUN_ERROR` 代替 `RUN_FINISHED`：

```text
data: {"type":"RUN_STARTED","threadId":"t1","runId":"r1"}
data: {"type":"TEXT_MESSAGE_START","messageId":"m2","role":"assistant"}
data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"m2","delta":"你好！我是"}
data: {"type":"RUN_ERROR","message":"upstream model timeout","code":"MODEL_TIMEOUT"}
```

- `RUN_ERROR` 之后这个运行**不会再有任何事件**，连 `TEXT_MESSAGE_END` 也不会补
- 前端要自己处理"写了一半的气泡"：保留并标记为未完成，或者删掉，按产品决定
- `code` 是可选的，取值由 Agent 自己定义，协议不规定

另一种失败是连接本身断了（网络中断、HTTP 500），根本收不到 `RUN_ERROR`。前端在流意外结束、又没收到 `RUN_FINISHED` / `RUN_ERROR` 时，也要按失败处理。

### 停止：断开连接

AG-UI **没有"取消"事件**，也没有取消请求。用户点停止，前端直接中止这次 HTTP 请求（`HttpAgent` 用 `abortRun()`，底层是 `AbortController`）。Agent 侧感知到连接断开后停止生成。

停止后，已经收到的部分文字怎么处理，同样由前端决定；下一轮把它当作普通 assistant 消息放进历史即可。

## 状态机

把上面所有情况合起来，前端看到的一次运行只有这几种走法：

```mermaid
stateDiagram-v2
    [*] --> 请求中: POST RunAgentInput
    请求中 --> 运行中: RUN_STARTED
    请求中 --> 失败: 连接失败 / HTTP 错误
    运行中 --> 输出文本: TEXT_MESSAGE_START
    输出文本 --> 输出文本: TEXT_MESSAGE_CONTENT
    输出文本 --> 运行中: TEXT_MESSAGE_END
    运行中 --> 完成: RUN_FINISHED
    运行中 --> 失败: RUN_ERROR / 连接断开
    输出文本 --> 失败: RUN_ERROR / 连接断开
    运行中 --> 已停止: 用户点停止（abort）
    输出文本 --> 已停止: 用户点停止（abort）
    完成 --> [*]
    失败 --> [*]
    已停止 --> [*]
```

## 这个场景没用到的功能

| 功能 | 什么时候才需要 |
|---|---|
| `STEP_*` | 想显示"Agent 正在执行哪一步"（场景 6） |
| `REASONING_*` | 模型有思考过程，想折叠展示（场景 4） |
| `TOOL_CALL_*` | Agent 要调用工具（场景 2、5、7） |
| `STATE_*`、`RunAgentInput.state` | 前端和 Agent 要共享一份数据（场景 9） |
| `MESSAGES_SNAPSHOT` | 打开历史会话、断线重连（场景 10） |
| `RUN_FINISHED.outcome: interrupt`、`resume` | 需要用户审批或回答（场景 8） |
| `parentRunId` | 重新生成、分叉（场景 12） |
| `ACTIVITY_*` | 任务卡片、进度展示（场景 2） |
| `SUBAGENT_*` | 拆分子任务交给子 Agent（场景 3） |
| `CUSTOM`、`RAW` | 自定义扩展、透传原始事件 |

## 小结

- 一次对话 = **一个 POST 请求 + 一条事件流**，流以 `RUN_STARTED` 开头、以 `RUN_FINISHED` 或 `RUN_ERROR` 结尾
- 文字用 `TEXT_MESSAGE_START / CONTENT / END` 三段式流式输出；Agent 不想管边界就发 `CHUNK`，前端看到的一样
- 前端生成 `threadId`、`runId`、user 消息 ID；Agent 生成 assistant 消息 ID
- 多轮对话：同一 `threadId`、新 `runId`、带完整历史
- 停止靠断开连接，不是事件；出错靠 `RUN_ERROR`，之后不再有事件
- 前端忽略不认识的事件，这样同一份前端代码可以对接功能更多的 Agent
