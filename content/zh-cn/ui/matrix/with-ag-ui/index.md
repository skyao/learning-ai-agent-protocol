---
title: "Matrix 与 AG-UI 联合"
linkTitle: "与 AG-UI 联合"
weight: 40
date: 2026-12-03
description: >
  Matrix 记录会话，AG-UI 传输运行：架构、入口、字段映射、流式、工具与进度、中断、产物、历史、加密
---

这一页是[分工与选型](../division/)中**模式 3（Matrix 为主干，AG-UI 增强）**的详细设计，是本站的设计，不是任何一方的规范。凡是 `com.example.*`、`app:` 前缀的字段都是本站约定，实际使用时换成自己的命名空间。两个协议本身的规则分别见 [Matrix 基础](../basics/)、[即时通讯功能](../messaging/) 和 [AG-UI](../../ag-ui/)。

## 分工原则

> **Matrix 是会话的事实记录，AG-UI 是一次运行的实时通道。**

| 问题 | 归谁 | 原因 |
|---|---|---|
| 谁说了什么、按什么顺序 | Matrix | 持久、多端同步、所有客户端都能看 |
| 用户消息、Agent 的最终回复 | Matrix | 同上 |
| 产物文件 | Matrix（媒体仓库 + `m.file`） | 同上 |
| 逐字输出 | AG-UI | Matrix 没有标准的流式机制 |
| 工具调用过程、推理、进度、子 Agent 详情 | AG-UI | Matrix 没有对应概念 |
| 审批、提问 | 两边都有 | 问题和回答要留在房间里；运行的暂停和恢复走 AG-UI 的 interrupt / resume |
| "Agent 正在处理" | Matrix 输入状态 + AG-UI 运行状态 | 前者给所有客户端看，后者给自己的客户端看 |

推论：

- **不用自己的客户端，也能和 Agent 正常对话**。用 Element 的人看到"正在输入"和最终回复，体验和主流 Matrix AI Bot 一样
- **用自己的客户端，体验更好**：逐字输出、工具卡片、进度、审批按钮，全来自 AG-UI
- **刷新、换设备、离线回来**：会话从 Matrix 同步；过程细节需要的话从网关的事件存储回放（AG-UI 本身不负责持久化）

## 架构

```mermaid
flowchart TB
    subgraph C["客户端"]
        Web["自己的 Web 应用<br/>Matrix SDK + AG-UI 客户端"]
        El["Element / 手机客户端"]
    end
    HS["Homeserver"]
    subgraph GW["Agent 网关"]
        AS["Matrix 侧<br/>AppService：托管 @agent-* 账号<br/>收事件、发消息、输入状态"]
        Core["运行管理<br/>触发判断、上下文组装、<br/>去重、排队、事件存储"]
        AGUI["AG-UI 端点<br/>给自己的 Web 应用"]
        Ad["Agent 适配器<br/>AG-UI / ACP / A2A / pi RPC"]
        AS --- Core
        AGUI --- Core
        Core --- Ad
    end
    Agents["各种 Agent"]
    Web -- "Matrix：发消息、同步" --> HS
    El -- "Matrix" --> HS
    HS -- "推送事务" --> AS
    AS -- "以 @agent-xxx 身份发消息" --> HS
    Web -- "AG-UI：POST RunAgentInput / SSE" --> AGUI
    Ad --> Agents
```

右半部分（运行管理 + 适配器）就是本站 [AG-UI 实践：多 Agent 对话网关](../../ag-ui/practice/) 里的网关。加上 Matrix 之后，它多了一个"北向入口"：除了自己 Web 应用的 AG-UI 请求，房间里的消息也会触发运行。

## 两个入口，一次运行

一条用户消息可以从两个方向进来：

| 入口 | 谁用 | 流程 |
|---|---|---|
| **A：AG-UI 入口** | 自己的 Web 应用 | 客户端先把消息发进 Matrix，再 POST `RunAgentInput` 驱动运行，收实时流 |
| **B：Matrix 入口** | Element 等任意客户端 | 用户只发 Matrix 消息，网关从 AppService 推送里看到后自己发起运行，只往房间写结果 |

两个入口最终都是**同一种运行**，差别只在"有没有一个 AG-UI 客户端在听"。

### 入口 A：自己的客户端

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant W as Web 应用
    participant HS as Homeserver
    participant G as Agent 网关
    participant A as Agent
    U->>W: 输入"帮我生成一份 PPT"
    W->>HS: send m.room.message<br/>（带 com.example.agui.client: true）
    HS-->>W: event_id = $u1
    HS-->>G: 推送 $u1（AppService）
    Note over G: 看到 agui.client 标记：<br/>等待 AG-UI 请求，不自行触发
    W->>G: POST RunAgentInput<br/>threadId = 房间, messages 末尾 id = $u1<br/>forwardedProps.app:matrix = {roomId, eventId}
    Note over G: 校验 $u1 确实在房间里、<br/>发送者是当前登录用户
    G->>HS: typing（@agent-ppt）
    G->>A: 运行
    A-->>G: AG-UI 事件流
    G-->>W: RUN_STARTED / TEXT_MESSAGE_* / TOOL_CALL_* / ACTIVITY_* …
    Note over W: 逐字显示、工具卡片、进度
    G->>HS: send 最终回复（@agent-ppt）<br/>带 com.example.agui: {runId, messageId}
    HS-->>W: 同步到 $a1
    Note over W: 用 $a1 替换本地的流式气泡
    G-->>W: RUN_FINISHED
```

关键点：

- **消息先进 Matrix，再驱动运行**。这样不管运行成不成功，用户的话都留在房间里，所有成员都看得到
- **`messages` 里用户消息的 `id` 就用 Matrix 的 `event_id`**。AG-UI 的 ID 是不透明字符串，直接复用最省事
- **防止重复触发**：网关会同时收到 AppService 推送和 AG-UI 请求。客户端在消息里加 `com.example.agui.client: true`，网关的 Matrix 入口看到就不自己触发；如果几秒内没等到 AG-UI 请求（比如页面关了），再按入口 B 兜底
- **校验**：网关不能相信 `forwardedProps` 里的 `eventId`，要确认这条事件在房间里，且发送者是 AG-UI 请求的认证用户
- **最终回复带上 AG-UI 的 `runId` 和 `messageId`**，客户端据此把正在流式显示的气泡和同步下来的 Matrix 事件对上，避免出现两条一样的回复

### 入口 B：任意 Matrix 客户端

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户（Element）
    participant HS as Homeserver
    participant G as Agent 网关
    participant A as Agent
    U->>HS: "@PPT助手 帮我生成一份 PPT"（m.mentions）
    HS-->>G: 推送事件
    Note over G: 触发判断：提及了 @agent-ppt
    G->>HS: 已读回执 + typing
    G->>A: 运行（没有 AG-UI 客户端在听）
    loop 长任务
        G->>HS: 每 ~20 秒续发 typing
    end
    G->>HS: 最终回复（m.in_reply_to → 用户消息）
    G->>HS: 产物：m.file（mxc://…）
```

入口 B 里，AG-UI 的过程事件没有人消费，网关只把需要留在房间里的东西写进 Matrix（见下面的映射表）。网关仍然可以把事件存下来，供之后在自己的客户端里回放。

### 别人发起的运行，能不能实时看

群聊里，A 用自己的客户端发起了运行，B 也在用自己的客户端看这个房间，B 能不能看到逐字输出？

AG-UI 没有"旁观一次运行"的标准接口（`connect()` 在 SDK 里没有定义语义）。做法是本站约定：

- 网关在运行开始时往房间里写一个**状态事件** `com.example.agent.run`，`state_key` 是 `runId`，内容是状态和进度
- B 的客户端看到后，可以连到网关的旁观接口（如 `GET /agui/runs/{runId}/events`，返回同样的 AG-UI 事件流）
- 不支持的客户端忽略这个状态事件，不影响聊天

## 字段映射

### 会话与消息

| Matrix | AG-UI | 说明 |
|---|---|---|
| 房间 `room_id` | `threadId` | 单聊、普通群聊：一个房间一个会话 |
| 线程根 `$root` | `threadId` | 群聊里按任务开线程时：一个线程一个会话（见[三个场景](../scenarios/)） |
| `event_id` | 消息 `id` | 直接复用 |
| 人发的 `m.room.message` | `role: "user"`，`name` = 显示名或用户 ID | **群聊必须带 `name`**，否则 Agent 分不清谁说的 |
| 本 Agent 发的消息 | `role: "assistant"` | |
| 其他 Agent 发的消息 | `role: "user"`，`name` = 那个 Agent | 对当前 Agent 来说，别的 Agent 也是"对话的另一方" |
| `m.image` / `m.file` | 多模态 `ContentPart`（`url` 来源，网关先把 `mxc://` 换成 Agent 能访问的地址） | |
| 回复 `m.in_reply_to` | 用户消息的 `content` 前面加一行引用说明 | AG-UI 消息没有回复关系，只能放进文本 |
| 编辑 `m.replace` | 用最新内容替换历史里的那条消息 | 和 AG-UI 实践中"同 id 消息编辑"一致 |
| 撤回 | 从历史中删除 | |
| 输入状态、已读、表情回应 | 不传给 Agent | 噪声 |

### 运行过程：AG-UI 事件写不写进房间

| AG-UI 事件 | 给自己的客户端 | 写进 Matrix 房间 |
|---|---|---|
| `RUN_STARTED` | 是 | 输入状态开始；可选：`com.example.agent.run` 状态事件 |
| `TEXT_MESSAGE_*` | 逐字显示 | `TEXT_MESSAGE_END` 后写一条 `m.room.message`，Markdown 转 HTML |
| `REASONING_*` | 可折叠显示 | **不写** |
| `TOOL_CALL_*` / `TOOL_CALL_RESULT` | 工具卡片 | 默认不写；需要留痕时在最终回复里加 `com.example.agui.trace` 摘要（注意单个事件 64 KB 上限） |
| `ACTIVITY_*`（进度、任务卡片） | 卡片 | 可选：更新 `com.example.agent.run` 状态事件（覆盖式，不会堆积）；或在消息上用表情回应 ⏳ / ✅ |
| `STATE_*` | 状态栏 | 不写 |
| `SUBAGENT_*` | 子任务列表、详情 | 视设计而定，见[三个场景](../scenarios/#场景-3多人与多-agent-群聊) |
| `RUN_FINISHED` | 是 | 输入状态结束 |
| `RUN_FINISHED`（interrupt） | 审批按钮 | **写**：一条带问题的消息（见下文） |
| `RUN_ERROR` | 错误提示 | 写一条 `m.notice` 说明失败（不要把内部错误细节写进房间） |

### 一条 Agent 回复在房间里的样子

```json
{
  "type": "m.room.message",
  "sender": "@agent-ppt:corp.cn",
  "content": {
    "msgtype": "m.text",
    "body": "已生成《Q4 产品规划》，共 8 页。",
    "format": "org.matrix.custom.html",
    "formatted_body": "已生成《Q4 产品规划》，共 <b>8</b> 页。",
    "m.mentions": { "user_ids": ["@alice:corp.cn"] },
    "m.relates_to": { "m.in_reply_to": { "event_id": "$u1" } },
    "com.example.agui": { "runId": "r5", "messageId": "m4", "agent": "ppt" }
  }
}
```

- `body` 是任何客户端都能显示的纯文本
- `m.mentions` 提醒发起人；`m.in_reply_to` 指向触发它的消息
- `com.example.agui` 让自己的客户端把这条消息和 AG-UI 的运行、流式气泡、过程回放对上

## 中断：审批与提问

Agent 要审批或提问时（AG-UI `RUN_FINISHED.outcome: interrupt`），问题必须**留在房间里**：审批是会话的一部分，别的成员、别的设备都要看得到。

```mermaid
sequenceDiagram
    autonumber
    participant W as Web 应用
    participant HS as Homeserver
    participant G as 网关
    participant El as Element 用户
    G->>HS: @agent 发消息："将向 3 位客户发送邮件，是否继续？回复'同意'或'拒绝'"<br/>com.example.agui.interrupt = {interruptId, responseSchema, responders}
    G-->>W: RUN_FINISHED（interrupt）
    Note over W: 渲染成按钮
    alt 在 Web 应用里点"同意"
        W->>HS: 回复消息 body "同意"<br/>com.example.agui.resume = {interruptId, status: answered, payload}
    else 在 Element 里回复
        El->>HS: 回复消息 body "同意"
    end
    HS-->>G: 推送回复
    Note over G: 结构化字段优先；没有就解析文本；<br/>校验回答者是否有权
    G->>G: 新运行，resume = [...]
```

- **问题消息**：`body` 写给所有客户端看的纯文本说明；`com.example.agui.interrupt` 放 interrupt 的 ID、期望的回答结构，供自己的客户端渲染按钮
- **回答**：是对问题消息的**回复**（`m.in_reply_to`）。自己的客户端额外带结构化的 `com.example.agui.resume`；Element 用户只能回复文字，网关做宽松解析（"同意"、"好"、"拒绝"），解析不了就再问一次
- **谁有权回答**：群聊里不是谁都能批准。默认只有发起这次运行的人；可以在 `responders` 里列出允许的用户，或者要求一定的权限等级
- **表情回应也可以当回答**：在问题消息上 👍 / 👎，适合简单的是非题
- 回答到达后，网关发起带 `resume` 的新运行。AG-UI 要求 `resume` 覆盖上一次运行的**全部** interrupt；有多个问题时，网关等全部回答（或超时标记为 `abandoned`）再续跑

## 产物

场景"生成 PPT"在 Matrix 里很自然：

1. Agent 生成文件，网关上传到 homeserver 媒体仓库，拿到 `mxc://` 地址
2. 以 Agent 身份发 `m.file`（图片用 `m.image`），所有客户端都能下载
3. AG-UI 那边照常：`TASK` 活动里的 `artifacts` 可以直接放 `mxc://` 地址和对应的 `event_id`

这比纯 AG-UI 方案省事：文件的存储、鉴权、多端访问都由 Matrix 负责。

## 历史：发给 Agent 的上下文从哪来

AG-UI 默认每次运行发完整历史。有了 Matrix，历史的来源有三种，和[网关配置的三种历史模式](../../ag-ui/practice/gateway-config/#三种历史模式)对应：

| 来源 | 做法 | 优缺点 |
|---|---|---|
| **从房间重建** | 网关读房间（或线程）最近 N 条消息，按上面的映射表转成 AG-UI 消息 | 简单，所有人说的话都在；但只有文本，Agent 自己的工具调用和推理细节丢了 |
| **Agent 自己保存** | 网关只发新消息，Agent 按 `threadId` 自己维护完整上下文 | Agent 记得自己做过什么；但房间里别人后来说的话、编辑、撤回要另外同步给它 |
| **网关保存** | 网关存完整的 AG-UI 消息（含工具调用），用 Matrix 事件 ID 和房间时间线对齐 | 最完整；实现最重 |

单聊用"从房间重建"或"Agent 自己保存"都可以；群聊推荐"网关保存"或"从房间重建 + 网关补充本 Agent 的工具调用"。

**群聊里上下文要有边界**：大房间的历史可能有几千条，不能全发。常见的边界是：线程内全部消息；或主时间线上最近 N 条 / 最近 T 分钟；再加上触发消息所回复的那条。

## 加密房间

- 网关要作为能解密的客户端加入房间（见 [Agent 接入](../bots/#加密)）
- 解密后的内容会进入 AG-UI 事件流、网关存储和模型服务。如果房间之所以加密，是为了让服务器运营方看不到内容，那么 Agent 网关和模型服务也必须在可信范围内
- 网关往房间写的消息也要加密，自定义字段（`com.example.agui`）会一起被加密，只有 `m.relates_to` 是明文

## 小结

- Matrix 记录会话：用户消息、Agent 回复、问题与回答、产物文件
- AG-UI 传输运行：逐字输出、推理、工具调用、进度、子 Agent，只给支持它的客户端
- 两个入口：自己的客户端先发 Matrix 消息再用 AG-UI 驱动运行；任意客户端只发 Matrix 消息，由网关触发。用消息里的标记和超时兜底去重
- `event_id` 直接作为 AG-UI 消息 ID；群聊里用户消息必须带 `name`
- 审批和提问写进房间，回答是对问题的回复，结构化字段和文本解析两条路都要支持，并校验谁有权回答
