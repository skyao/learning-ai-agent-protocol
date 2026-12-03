---
title: "场景 2：任务与产物"
linkTitle: "任务与产物"
weight: 20
date: 2026-12-02
description: >
  用户让 Agent 生成一个 PPT：前端要看到任务出现、状态、进度，完成后告诉用户有产物。用工具调用、活动消息和文本消息组合实现
---

> 依据：[Events](https://docs.ag-ui.com/concepts/events)、[Spec draft: Activity](https://docs.ag-ui.com/spec/draft/events/activity)、[Spec draft: Tool calls](https://docs.ag-ui.com/spec/draft/events/tool-calls)、[Spec draft: Passthrough](https://docs.ag-ui.com/spec/draft/events/passthrough)、[Spec draft: Transports](https://docs.ag-ui.com/spec/draft/basic/transports)、[Capabilities](https://docs.ag-ui.com/concepts/capabilities)，2026-12 查阅。`activityType: "TASK"` 和任务内容的结构是本站的约定，协议没有规定。

## 场景

前面聊了一阵产品规划，用户说："根据前面的讨论，生成一份 PPT。"前端要做到：

1. 出现一个明确的**任务**（任务卡片）
2. 卡片上能看到**状态**（排队、进行中、完成、失败）和**进展**（百分比、当前步骤）
3. 完成后，告诉用户**有产物**（`Q4 产品规划.pptx`），可以预览、下载

## 先说结论：AG-UI 没有"任务"和"产物"

A2A 里有 Task、Artifact 这样的一等概念，AG-UI 没有。官方文档和 1.1 草案都没有任务、产物或后台任务的定义。在 AG-UI 里要用三样东西**组合**出来：

| 要表达的 | 用什么 | 给谁看 |
|---|---|---|
| Agent 决定做这件事、参数是什么、结果是什么 | 后端工具调用：`TOOL_CALL_START` / `ARGS` / `END` + `TOOL_CALL_RESULT` | **Agent**（进入消息历史，下一轮还记得） |
| 任务卡片：状态、进度、步骤、产物链接 | 活动消息：`ACTIVITY_SNAPSHOT` + `ACTIVITY_DELTA` | **用户**（只在前端，不会送回 Agent） |
| "PPT 已经生成好了" | 文本消息：`TEXT_MESSAGE_*` | 两边都看 |

为什么要两套（工具调用 + 活动）而不是一套：

- **活动消息不会送回 Agent**。规范要求客户端发 `RunAgentInput.messages` 时剥掉所有 `activity` 消息。如果产物只放在活动里，下一轮用户说"把第三页改一下"，Agent 不知道指的是哪个文件
- **工具结果没有进度**。`TOOL_CALL_RESULT` 只能一次性发送，没有"进行到 40%"的中间态

所以：工具调用是给 Agent 的账本，活动是给用户的看板，两者用 `toolCallId` 关联。

## 用到的功能

在[场景 1](../text-chat/) 的骨架（`RUN_*`、`TEXT_MESSAGE_*`）上新增：

| 功能 | 在这个场景里的作用 |
|---|---|
| `TOOL_CALL_START` / `ARGS` / `END` | Agent 调用 `generate_ppt`；参数流式到达时，前端可以显示"正在准备任务" |
| `ACTIVITY_SNAPSHOT` | **任务出现**：在时间线上插入一张任务卡片，带初始状态 |
| `ACTIVITY_DELTA` | **状态和进度变化**：用 JSON Patch 改卡片上的字段 |
| `TOOL_CALL_RESULT` | **把产物告诉 Agent**：产物 ID、文件名、页数等，进入历史 |
| `TEXT_MESSAGE_*` | **把产物告诉用户**：自然语言总结 |

可选：`STEP_STARTED` / `STEP_FINISHED`（见[后面](#step_-要不要用)）。

## 整体时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant F as 前端
    participant A as Agent
    participant S as 文件存储
    U->>F: "根据前面的讨论，生成一份 PPT"
    F->>A: POST RunAgentInput（messages = 完整历史）
    A-->>F: RUN_STARTED
    A-->>F: TEXT_MESSAGE_*（m2："好的，我来生成。"）
    rect rgba(100, 150, 240, 0.12)
    Note over F,A: Agent 侧：工具调用
    A-->>F: TOOL_CALL_START（tc1, generate_ppt, parentMessageId=m2）
    A-->>F: TOOL_CALL_ARGS…（标题、大纲）
    A-->>F: TOOL_CALL_END（tc1）
    end
    rect rgba(100, 200, 120, 0.12)
    Note over F,A: 用户侧：任务卡片
    A-->>F: ACTIVITY_SNAPSHOT（task-tc1, TASK, status=running, 0%）
    Note over F: 任务卡片出现
    loop 每完成一步 / 每几页
        A-->>F: ACTIVITY_DELTA（progress、steps、message）
        Note over F: 进度条、步骤更新
    end
    A->>S: 保存 .pptx
    S-->>A: 产物 ID、下载地址
    A-->>F: ACTIVITY_DELTA（status=completed, artifacts += [pptx]）
    Note over F: 卡片变为"已完成"，出现产物
    end
    A-->>F: TOOL_CALL_RESULT（tc1, content = 产物元数据）
    A-->>F: TEXT_MESSAGE_*（m4："已生成《Q4 产品规划》，共 8 页…"）
    A-->>F: RUN_FINISHED（success）
```

## 第一步：任务出现

Agent 调用工具后，立刻发一个活动快照，在时间线上插入任务卡片：

```text
data: {"type":"TOOL_CALL_START","toolCallId":"tc1","toolCallName":"generate_ppt","parentMessageId":"m2"}
data: {"type":"TOOL_CALL_ARGS","toolCallId":"tc1","delta":"{\"title\":\"Q4 产品规划\",\"outline\":[…]}"}
data: {"type":"TOOL_CALL_END","toolCallId":"tc1"}
data: {"type":"ACTIVITY_SNAPSHOT","messageId":"task-tc1","activityType":"TASK","content":{…}}
```

`content` 的结构协议不管，由前后端约定。本站约定的任务内容：

```json
{
  "taskId": "task_7f3",
  "toolCallId": "tc1",
  "title": "生成 PPT：Q4 产品规划",
  "status": "running",
  "progress": 0,
  "message": "正在整理大纲",
  "steps": [
    { "name": "整理大纲", "status": "running" },
    { "name": "生成页面", "status": "pending" },
    { "name": "排版导出", "status": "pending" }
  ],
  "artifacts": []
}
```

几条规则：

- **`messageId` 和其他消息共用一个 ID 空间**，不能和文本消息、工具结果撞车。用 `task-<toolCallId>` 这类前缀最省事
- **`toolCallId` 写进 `content`**。协议没有把活动和工具调用关联起来的字段，只能自己放
- `activityType` 是开放字符串，官方示例有 `PLAN`、`SEARCH`。前端按它选择渲染组件：`TASK` 渲染任务卡片
- 快照对一个不存在的 `messageId` 会**新建**活动消息；对已存在的默认**整体替换**（`replace` 默认为 `true`）

## 第二步：状态和进度

之后每次进展都发一个 `ACTIVITY_DELTA`，`patch` 是作用在 `content` 上的 JSON Patch（RFC 6902）：

```text
data: {"type":"ACTIVITY_DELTA","messageId":"task-tc1","activityType":"TASK","patch":[
  {"op":"replace","path":"/steps/0/status","value":"done"},
  {"op":"replace","path":"/steps/1/status","value":"running"},
  {"op":"replace","path":"/progress","value":0.4},
  {"op":"replace","path":"/message","value":"正在生成第 3/8 页"}]}
```

- **每个 delta 都要带上 `activityType`**。它是必填字段，而且会覆盖消息的类型，所以不想改类型就重复写 `"TASK"`
- **先有快照才能发 delta**。delta 指向不存在的消息时，前端跳过它、记一条警告，不能让整个运行失败
- patch 应用失败（比如路径不存在），Agent 可以对同一个 `messageId` 再发一次完整快照来校准
- 更新太频繁没有意义，按"步骤完成"或"每几页"发一次即可；状态变化少、内容又小时，每次直接发快照也可以

任务状态这样流转（状态值是本站约定）：

```mermaid
stateDiagram-v2
    [*] --> queued: ACTIVITY_SNAPSHOT
    [*] --> running: ACTIVITY_SNAPSHOT
    queued --> running: DELTA
    running --> running: DELTA（进度、步骤）
    running --> completed: DELTA（附产物）
    running --> failed: DELTA（附错误）
    running --> cancelled: 用户停止
    running --> interrupted: 运行结束但任务未结束（前端推断）
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
    interrupted --> [*]
```

## 第三步：完成与产物

### 文件本身不走事件流

PPT 是二进制文件，不应该塞进 AG-UI 事件。Agent 把文件存到自己的存储（对象存储、文件服务），事件里只放**产物元数据**：

```json
{
  "id": "art_91",
  "name": "Q4 产品规划.pptx",
  "mimeType": "application/vnd.openxmlformats-officedocument.presentationml.presentation",
  "size": 482133,
  "url": "/api/artifacts/art_91",
  "previewUrl": "/api/artifacts/art_91/preview"
}
```

`url` 指向应用自己的下载接口（带鉴权），或者短期有效的签名地址。不要放长期有效的公开链接。

### 告诉用户：卡片变成"已完成"

```text
data: {"type":"ACTIVITY_DELTA","messageId":"task-tc1","activityType":"TASK","patch":[
  {"op":"replace","path":"/status","value":"completed"},
  {"op":"replace","path":"/progress","value":1},
  {"op":"replace","path":"/steps/2/status","value":"done"},
  {"op":"replace","path":"/message","value":"已完成，共 8 页"},
  {"op":"add","path":"/artifacts/-","value":{"id":"art_91","name":"Q4 产品规划.pptx", "…":"…"}}]}
```

前端在卡片上显示文件图标、预览和下载按钮。

### 告诉 Agent：工具结果

```text
data: {"type":"TOOL_CALL_RESULT","messageId":"m3","toolCallId":"tc1","role":"tool",
       "content":"{\"status\":\"completed\",\"artifacts\":[{\"id\":\"art_91\",\"name\":\"Q4 产品规划.pptx\",\"slides\":8}]}"}
```

- `content` 是字符串。结构化数据要序列化成 JSON 字符串，协议没有专门的 JSON 类型
- 这条 `tool` 消息会进入历史，下一轮用户说"把第三页改一下"，Agent 能从历史里找到 `art_91`
- 结果里只放 Agent 需要的信息（ID、文件名、页数），不用放下载地址

### 再用一句话总结

```text
data: {"type":"TEXT_MESSAGE_START","messageId":"m4","role":"assistant"}
data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"m4","delta":"已生成《Q4 产品规划》，共 8 页，涵盖目标、路线图和资源需求。"}
data: {"type":"TEXT_MESSAGE_END","messageId":"m4"}
data: {"type":"RUN_FINISHED","threadId":"t1","runId":"r5","outcome":{"type":"success"}}
```

到这里，三个需求都满足了：卡片出现（任务产生）→ 卡片更新（状态、进展）→ 卡片显示文件 + 文字总结（产物）。

## 前端怎么处理

在场景 1 的 reducer 上加两个分支，再加一点渲染规则：

```typescript
import { applyPatch } from "fast-json-patch"

case "ACTIVITY_SNAPSHOT": {
  const existing = find(ev.messageId)
  if (existing && ev.replace === false) break          // replace=false：已存在就忽略
  upsert({ id: ev.messageId, role: "activity",
           activityType: ev.activityType, content: ev.content })
  break
}
case "ACTIVITY_DELTA": {
  const msg = find(ev.messageId)
  if (!msg || msg.role !== "activity") { console.warn("unknown activity", ev); break }
  msg.content = applyPatch(structuredClone(msg.content), ev.patch).newDocument
  msg.activityType = ev.activityType
  break
}
case "RUN_FINISHED":
case "RUN_ERROR":
  ui.running = false
  markUnfinishedTasks(currentRunId, "interrupted")      // 见"失败、停止与中断"
  break
```

渲染时：

| 规则 | 原因 |
|---|---|
| 按 `activityType` 选组件：`TASK` → 任务卡片，不认识的类型不显示或显示通用卡片 | `activityType` 是开放字符串 |
| 有 `TASK` 活动引用了某个 `toolCallId`，就**隐藏**这个工具调用的原始卡片 | 否则用户会看到两张卡：一张原始工具调用，一张任务卡 |
| 卡片位置就是活动消息在消息列表里的位置 | 活动和普通消息同在一个列表里，自然出现在对话中间 |
| 可选：侧边栏"产物"面板，汇总本会话所有 `TASK` 活动的 `artifacts` | 产物多了以后，用户不用回翻对话 |
| 发下一轮请求时，`messages` 里**去掉所有 activity 消息** | 规范要求；用官方 SDK 时由它处理 |

## 失败、停止与中断

| 情况 | Agent 发什么 | 前端看到 |
|---|---|---|
| 任务失败，Agent 本身正常（比如模板渲染出错） | `ACTIVITY_DELTA`：`status=failed`、`error`；`TOOL_CALL_RESULT` 的 `content` 里写明失败原因；然后用文本解释，`RUN_FINISHED` 正常结束 | 卡片显示失败原因，Agent 给出说明或建议重试 |
| Agent 本身出错 | `RUN_ERROR`，之后不再有任何事件 | 卡片停在"进行中"，没有人会再更新它 |
| 用户点停止 | 无（前端断开连接） | 同上 |
| 网络断开 | 无 | 同上 |

后三种情况，卡片都会**永远停在"进行中"**。所以前端要有一条规则：**运行结束时（无论怎么结束），这次运行里仍是 `running` 的任务，一律标成"已中断"**。这是前端的推断，不是 Agent 发的事件。

区分"任务失败"和"运行失败"：任务失败是业务结果，Agent 还能继续说话、建议重试，用 `failed` + 正常的 `RUN_FINISHED`；`RUN_ERROR` 只用于 Agent 自己出了问题。1.1 草案给 `TOOL_CALL_RESULT` 加了 `error` 字段专门表示工具失败，但还没有 SDK 实现，1.0 下先写进 `content`。

**只取消这一个任务、不停止整个运行**：AG-UI 里没有这样的消息，客户端能做的只有断开整个运行。真需要单独取消，得走应用自己的接口（比如 `POST /api/tasks/{id}/cancel`），然后由 Agent 发 delta 把卡片改成 `cancelled`。

## 任务很长怎么办

上面的做法有一个前提：**任务在一次运行内完成**，连接一直开着。生成一份 PPT 通常一两分钟，这没问题。如果任务要跑十几分钟，或者用户会关掉页面、过会儿再回来看，就要考虑断线。

协议在这方面的现状：

- 连接断了、又没收到 `RUN_FINISHED` / `RUN_ERROR`，规范叫"截断的运行"（truncated run），**没有结果**；客户端不能自己补一个 `RUN_FINISHED`
- **没有标准的重连续传机制**。Capabilities 里有 `transport.resumable`（"通过序号恢复中断的流"），但没有定义序号机制；TS SDK 的 `AbstractAgent.connect()` 默认抛出未实现错误，语义没有文档
- 重新发起只能是一次**新运行**（新的 `runId`）

所以分两种做法：

```mermaid
flowchart TD
    Q{"任务能在一次运行内完成吗？<br/>（几分钟内，用户会一直开着页面）"}
    Q -- "能" --> A["做法 A：运行内任务<br/>本页上面的写法"]
    Q -- "不能" --> B["做法 B：后台任务<br/>运行只负责创建，进度走应用自己的通道"]
    A --> A1["断线后：重新打开会话时<br/>用 MESSAGES_SNAPSHOT 拿回最新卡片"]
    B --> B1["任务完成后：服务端把结果<br/>写进会话历史"]
```

### 做法 A：运行内任务（推荐先用这个）

- 就是本页前面的写法
- 断线后，用户重新打开会话时，服务端发 `MESSAGES_SNAPSHOT`（场景 10）。快照可以带 `activity` 消息，规则是"全有或全无"：带了就代表全部活动消息，没带就保留客户端已有的。所以服务端要**保存活动消息的最新内容**，才能在快照里还原卡片
- 断线期间的实时进度拿不回来，只能拿到断线时（或任务结束时）的状态

### 做法 B：后台任务

以下是本站的建议，协议没有规定：

1. 工具立即返回 `{"taskId":"task_7f3","status":"queued"}` 作为 `TOOL_CALL_RESULT`，Agent 说一句"已开始生成，完成后会通知你"，运行正常结束
2. 任务卡片照样用 `ACTIVITY_SNAPSHOT` 创建，状态是 `queued` 或 `running`。前端**不要**把它标成"已中断"：在 `content` 里加一个 `"background": true`，前端看到就跳过中断规则
3. 后续进度走**应用自己的通道**（`GET /api/tasks/{id}` 轮询，或单独的 SSE / WebSocket），前端收到后按同样的结构更新卡片
4. 任务完成后，服务端把结果**写进会话历史**（比如追加一条 `tool` 或 `assistant` 消息，带产物 ID），这样下一轮 Agent 才知道产物存在。另一种做法是给 Agent 一个 `get_task_status` 工具，让它自己查

做法 B 的代价是：任务状态有一部分不在 AG-UI 里。只有确实需要时再用。

## 其他做法，以及为什么不作为首选

| 做法 | 适合 | 不作为首选的原因 |
|---|---|---|
| 把任务列表放进共享状态（`STATE_SNAPSHOT` / `STATE_DELTA`，场景 9） | Agent 需要读、改任务列表；或者任务面板独立于对话时间线 | 状态每次请求都会完整发给 Agent；一个会话只有一份状态，任务多了会膨胀；而且任务不会出现在对话的对应位置 |
| `CUSTOM` 事件，比如 `com.example.artifact-created` | 额外触发一个提示框、通知 | `CUSTOM` 是一次性的，不会进入消息列表，`MESSAGES_SNAPSHOT` 里没有它，刷新就没了。可以叠加使用，不能当主通道 |
| `STEP_*` 当进度 | 通用的"Agent 在做什么"提示、可观测性 | 只有名字，没有百分比、没有结构化内容，也不在消息列表里 |
| 子 Agent（`SUBAGENT_*`，场景 3） | PPT 由一个专门的 Agent 生成，它自己也会说话、调工具 | 是在本页的做法上叠加：子 Agent 的事件带 `subagentRunId`，任务卡片照样用活动消息 |
| 1.1 草案：`TOOL_CALL_RESULT` 的 `content` 用 `document` 类型的 `ContentPart` | 把文件内容交给**模型**读 | 文件是给模型看的，不是给用户下载的；而且还没有 SDK 实现 |

### `STEP_*` 要不要用

不是必须的。它适合表达"Agent 的运行现在处于哪个阶段"，比如图里的节点名。任务卡片上的步骤用活动内容里的 `steps` 表达更合适：有状态、有结构，而且能进消息列表。两者可以同时发，`STEP_*` 交给通用的状态栏或调试面板。

## 小结

- AG-UI 没有任务和产物的概念。用**工具调用**（给 Agent 的账本）+ **活动消息**（给用户的看板）+ **文本消息**（总结）组合实现
- 任务出现 = `ACTIVITY_SNAPSHOT`；状态和进度 = `ACTIVITY_DELTA`（JSON Patch，每次都带 `activityType`）；产物 = delta 里加 `artifacts` + `TOOL_CALL_RESULT` 里写产物 ID
- 文件不走事件流，只传元数据和下载地址
- 活动消息不会送回 Agent，所以产物 ID 必须同时出现在工具结果里
- 运行结束时仍在进行中的任务，前端要标成"已中断"
- 一次运行内能完成的任务用做法 A；需要后台运行的任务，进度要走应用自己的通道，这一部分协议不管
