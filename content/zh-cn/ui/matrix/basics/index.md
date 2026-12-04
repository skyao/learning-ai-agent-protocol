---
title: "Matrix 基础"
linkTitle: "基础"
weight: 10
date: 2026-12-03
description: >
  概念总览与模型图；homeserver 与联邦、房间、事件、消息与对话、收发 API、成员与权限、Spaces、加密，以及 Matrix 2.0 的进展
---

> 依据：[Matrix Specification v1.19](https://spec.matrix.org/v1.19/)（Client-Server API、Rooms、Changelog），2026-12 查阅。

## 概念总览

先看全貌，后面各节再逐个展开。

### 模型图

```mermaid
erDiagram
    HOMESERVER ||--o{ USER : "托管账号"
    HOMESERVER ||--o{ APPSERVICE : "注册"
    HOMESERVER }o--o{ HOMESERVER : "联邦同步房间"
    HOMESERVER ||--o{ MEDIA : "媒体仓库存放 mxc://"
    APPSERVICE ||--o{ USER : "命名空间内的虚拟用户"
    USER ||--o{ DEVICE : "每次登录一个设备"
    DEVICE ||--|| ACCESS_TOKEN : "持有"
    USER ||--o{ ACCOUNT_DATA : "私有数据 m.direct m.tag"
    USER ||--|| PROFILE : "显示名 头像"
    USER ||--o{ MEMBERSHIP : "在各房间的成员状态"
    ROOM ||--o{ MEMBERSHIP : "m.room.member"
    ROOM ||--|| ROOM_STATE : "当前状态"
    ROOM ||--|| TIMELINE : "一条只追加的时间线"
    ROOM ||--o{ ALIAS : "#name:server"
    SPACE ||--o{ ROOM : "m.space.child"
    ROOM_STATE ||--o{ STATE_EVENT : "type + state_key 取最新"
    TIMELINE ||--o{ EVENT : "按顺序排列"
    EVENT ||--o| STATE_EVENT : "带 state_key 时"
    EVENT ||--o| MESSAGE : "m.room.message"
    EVENT ||--o{ EVENT : "m.relates_to 关联"
    MESSAGE }o--o| MEDIA : "m.file 等引用"
    THREAD ||--|| MESSAGE : "以一条根消息为起点"
    TIMELINE ||--o{ THREAD : "包含"
    ROOM ||--o{ EPHEMERAL : "输入状态 已读回执"
    DEVICE ||--o{ TO_DEVICE : "设备间消息 密钥分发"
```

图里的关系可以这样读：

- **服务器层**：homeserver 托管用户和媒体，注册 AppService，彼此之间通过联邦同步房间
- **身份层**：一个用户有多个设备，每个设备有自己的访问令牌和加密密钥；用户还有个人资料和私有的账号数据
- **房间层**：房间 = 成员 + 当前状态 + 一条时间线。Space 是组织房间的房间
- **事件层**：时间线由事件组成。带 `state_key` 的是状态事件，`m.room.message` 是消息，事件之间可以通过 `m.relates_to` 关联（回复、线程、编辑、表情回应、引用）
- **旁路**：临时事件（输入状态、已读）和设备间消息不进时间线

事件的分类：

```mermaid
flowchart TD
    E["事件 event"]
    E --> TL["时间线事件<br/>永久保存，有 event_id"]
    E --> EP["临时事件<br/>不进时间线"]
    E --> TDM["设备间消息 to-device<br/>点对点发给某个设备"]
    TL --> ME["消息事件<br/>只追加"]
    TL --> SE["状态事件<br/>有 state_key，新的覆盖旧的"]
    ME --> M1["m.room.message<br/>msgtype：m.text m.notice m.emote<br/>m.image m.file m.audio m.video"]
    ME --> M2["m.reaction 表情回应"]
    ME --> M3["m.room.redaction 删除"]
    ME --> M4["m.room.encrypted 加密后的事件"]
    SE --> S1["m.room.create 创建、房间版本"]
    SE --> S2["m.room.member 成员"]
    SE --> S3["m.room.power_levels 权限"]
    SE --> S4["m.room.join_rules 加入规则"]
    SE --> S5["m.room.name / topic / avatar"]
    SE --> S6["m.room.encryption 开启加密"]
    SE --> S7["m.space.child / parent"]
    SE --> S8["自定义，如 com.example.task"]
    EP --> P1["m.typing 输入状态"]
    EP --> P2["m.receipt 已读回执"]
    EP --> P3["m.presence 在线状态"]
    TDM --> D1["m.room_key 等<br/>加密密钥分发、设备验证"]
```

### 概念清单

| 层 | 概念 | 一句话 | 标识 / 例子 |
|---|---|---|---|
| 服务器 | **Homeserver** | 用户所属的服务器，保存房间副本，客户端只和它说话 | `example.org` |
| 服务器 | **联邦** | 服务器之间同步房间（Server-Server API），可以关闭 | — |
| 服务器 | **AppService** | 向 homeserver 注册的服务，接收命名空间内的事件推送，可以代表虚拟用户发消息 | 注册文件里的 `namespaces` |
| 服务器 | **媒体仓库** | 存放文件，消息里只放地址 | `mxc://example.org/abc` |
| 身份 | **用户** | 一个账号，人和 Agent 没有区别 | `@alice:example.org` |
| 身份 | **设备** | 一次登录；加密密钥按设备管理 | `device_id` |
| 身份 | **访问令牌** | 调用 API 的凭证，绑定一个设备 | `access_token` |
| 身份 | **个人资料** | 显示名、头像 | `displayname`、`avatar_url` |
| 身份 | **账号数据** | 只有自己能看到的数据，分全局和按房间 | `m.direct`（哪些是私聊）、`m.tag`（收藏等标签）、`m.push_rules` |
| 房间 | **房间** | 一群成员共享的状态和时间线，就是"对话" | `!opaque:example.org` |
| 房间 | **别名** | 房间的可读名字，可以改指向 | `#team:example.org` |
| 房间 | **房间版本** | 决定房间的算法规则（事件格式、权限判定），创建时确定 | 默认 `12` |
| 房间 | **成员状态** | 每个用户在房间里的状态 | `invite`、`join`、`knock`、`leave`、`ban` |
| 房间 | **权限等级** | 数字等级，规定谁能发什么事件 | `m.room.power_levels` |
| 房间 | **加入规则** | 谁能加入 | `public`、`invite`、`knock`、`restricted` |
| 房间 | **Space** | 组织其他房间的特殊房间 | 房间类型 `m.space` |
| 房间 | **私聊** | 协议上就是普通房间，客户端按 `m.direct` 显示成私聊 | 邀请时带 `is_direct` |
| 事件 | **事件** | 房间里发生的一切 | `$event_id` |
| 事件 | **时间线** | 房间里的事件序列，只追加 | `/sync`、`/messages` |
| 事件 | **状态** | 按 `type` + `state_key` 取最新值得到的房间当前状态 | `/state` |
| 事件 | **消息** | `m.room.message` 事件，用 `msgtype` 分类 | `m.text`、`m.notice`、`m.file` |
| 事件 | **关联** | 事件指向另一个事件，放在 `m.relates_to` | 回复、线程 `m.thread`、编辑 `m.replace`、表情回应 `m.annotation`、引用 `m.reference` |
| 事件 | **线程** | 以一条根消息为起点的子对话，不能嵌套 | `rel_type: m.thread` |
| 事件 | **删除** | 抹掉事件内容，事件本身保留 | `m.room.redaction` |
| 事件 | **提及** | 显式声明提到了谁 | `m.mentions` |
| 临时 | **输入状态** | 谁正在输入，带超时 | `m.typing` |
| 临时 | **已读回执** | 谁读到了哪条 | `m.receipt` |
| 临时 | **在线状态** | 在线、离线、忙碌 | `m.presence` |
| 加密 | **端到端加密** | 消息内容用 Megolm 加密，服务器只看到元数据 | `m.room.encryption`、`m.room.encrypted` |
| 加密 | **设备间消息** | 点对点发给某个设备，主要用来分发密钥 | to-device，如 `m.room_key` |
| 同步 | **同步令牌** | `/sync` 的增量位置 | `since=s72594_…` |
| 同步 | **事务 ID** | 客户端生成，保证发送幂等 | `txnId` |
| 通知 | **推送规则 / 推送器** | 哪些事件要通知；通知发到哪里（手机推送网关） | `m.push_rules`、`/pushers` |

后面各节按"服务器、房间、事件、收发、成员与权限、Spaces、加密"的顺序展开；消息和关联的细节见[即时通讯功能](../messaging/)，AppService 见 [Agent 接入](../bots/)。

## 架构：用户、homeserver、联邦

```mermaid
flowchart LR
    subgraph S1["example.org"]
        A["@alice:example.org<br/>客户端"] --> HS1["homeserver"]
    end
    subgraph S2["corp.cn"]
        B["@bob:corp.cn<br/>客户端"] --> HS2["homeserver"]
        Bot["@agent-ppt:corp.cn<br/>Agent"] --> HS2
    end
    HS1 <-- "Server-Server API<br/>（联邦）" --> HS2
```

- **用户 ID**：`@本地名:服务器名`。用户属于某个 homeserver，在那里登录
- **客户端只和自己的 homeserver 说话**（Client-Server API）
- **服务器之间同步房间**（Server-Server API，即联邦）。一个房间没有"所属服务器"，每个有成员参与的服务器都保存一份完整副本
- 企业内部只部署一个 homeserver、关闭联邦也完全可以，这是 Agent 场景最常见的部署方式

## 房间

房间是 Matrix 里唯一的"空间"概念。单聊、群聊、频道、甚至 Space（房间的目录）都是房间：

| 概念 | 在 Matrix 里 |
|---|---|
| 单聊 | 只有两个成员的房间（客户端用 `m.direct` 账户数据标记哪些房间是单聊） |
| 群聊 | 多个成员的房间 |
| 频道 / 话题 | 房间内的**线程**（thread），或独立的房间 |
| 团队 / 工作区 | **Space**：一种特殊房间，用来组织其他房间 |

每个房间有一个 ID（`!opaque:server`），可以有别名（`#team:example.org`）。

## 事件

房间里发生的一切都是事件：消息、成员变化、改名、权限修改。

```json
{
  "event_id": "$Kx7…",
  "type": "m.room.message",
  "room_id": "!abc:example.org",
  "sender": "@alice:example.org",
  "origin_server_ts": 1764720000000,
  "content": { "msgtype": "m.text", "body": "帮我生成一份 PPT" },
  "unsigned": { "age": 1234 }
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `event_id` | 是 | 服务器分配，全局唯一 |
| `type` | 是 | 事件类型，`m.` 前缀留给规范 |
| `room_id` | 是 | 在 `/sync` 返回里省略（已经按房间分组） |
| `sender` | 是 | 发送者 |
| `origin_server_ts` | 是 | 发送方服务器的时间戳 |
| `content` | 是 | 内容，结构由 `type` 决定 |
| `state_key` | 仅状态事件 | 有它就是状态事件 |
| `unsigned` | 否 | 服务器附加的信息，如 `age`、`transaction_id`、`m.relations`（聚合的关联事件） |

几条硬约束：

- 一个完整事件**不能超过 65536 字节**；`type` 和 `state_key` 不超过 255 字节
- 规范提醒：不能假设事件内容带齐了预期的字段和类型，接收方要校验
- **自定义事件类型**应当按 Java 包名的方式命名，如 `com.example.agent.run`

### 三种事件

| 种类 | 特点 | 例子 |
|---|---|---|
| **消息事件**（timeline） | 一次性的，按时间顺序追加到时间线，永久保存 | `m.room.message`、`m.reaction` |
| **状态事件**（state） | 以 `type` + `state_key` 为键，**新的覆盖旧的**，构成房间的当前状态 | `m.room.member`（`state_key` 是用户 ID）、`m.room.name`、`m.room.power_levels` |
| **临时事件**（ephemeral） | 不进时间线、不永久保存 | `m.typing`（谁在输入）、`m.receipt`（已读） |

状态事件很适合表达"某个东西的当前值"：比如以运行 ID 作 `state_key` 的自定义状态事件，可以表示"这次 Agent 运行现在的进度"，新值自动覆盖旧值。

**客户端不能发送自定义的临时事件**。规范里的临时事件只有输入状态、已读等几种；用户自定义临时事件的提案 MSC2477 自 2020 年起一直没有合并，2026-11 有评审建议用已合并的**粘性事件**（MSC4354）代替它。粘性事件是带有效期（最长约 1 小时）、保证送达的普通事件，规范正文已在 2026-11-20 合入主分支，标为 v1.20 新增。这对"流式输出"有直接影响，见 [Agent 接入](../bots/#流式输出没有标准做法)。

## 消息与对话

### 消息：事件的一种

Matrix 的基本单位是事件，"消息"只是其中一种：`type` 为 `m.room.message`，再用 `msgtype` 分成 `m.text`、`m.notice`、`m.emote`、`m.image`、`m.file` 等。

| 项 | 内容 |
|---|---|
| 消息 ID | `event_id`，由**服务器**分配。客户端发送时只带一个 `txnId`，用来保证重发不重复 |
| 发送者 | `sender`，每条消息都有 |
| 时间 | `origin_server_ts` |
| 不可变 | 发出后不能修改。编辑是再发一条 `m.replace` 事件，删除是 redaction（抹掉内容，事件本身保留） |

和 LLM、AG-UI 里的"消息"相比，**Matrix 没有角色（role）**：

- 没有 `user`、`assistant`、`system`、`tool` 之分，只有发送者是谁
- 人和 Agent 在协议层一样，都是普通用户。要区分只能靠约定：Agent 发 `m.notice`、AppService 命名空间内的账号（如 `@agent_*`）、客户端按账号判断
- 把房间历史转成 LLM 上下文时，网关要自己映射：Agent 自己发的消息作为 `assistant`，其他人的作为 `user`；多人时把发送者的名字放进内容

### 对话：房间就是对话

协议里没有叫"对话"或"会话"的对象：

| 你想要的 | Matrix 里对应的 |
|---|---|
| 一段对话、一个会话 | **房间**：成员 + 状态 + 一条持久的时间线 |
| 私聊 | 也是房间，协议上没有特殊类型。邀请时带 `is_direct`，客户端把它记进账号数据 `m.direct`，于是显示成私聊 |
| 对话里的子话题 | **线程**，以一条根消息为起点，不能嵌套 |
| 对话列表 | 客户端用 `/sync` 拿到已加入的房间，按最近活动排序得到。协议里没有"会话列表"对象 |
| 对话分组 | **Space** |
| 翻历史 | `/messages` 往回分页；`/context` 取某条消息前后的内容 |

### 和 AG-UI 的对应

| AG-UI | Matrix | 说明 |
|---|---|---|
| `threadId`（对话） | 房间，或房间里的一个线程 | 见[与 AG-UI 联合](../with-ag-ui/) |
| `messageId` | `event_id` | AG-UI 的 ID 由客户端或 Agent 生成，Matrix 的由服务器分配，网关要维护对照表 |
| `role` | 没有，按 `sender` 推断 | 见上 |
| `runId`（一次运行） | 没有 | 房间里只看得到运行的结果，即最终回复 |
| `MESSAGES_SNAPSHOT` 整体替换消息 | 不行，时间线只追加 | 改动只能通过编辑、删除事件表达 |

一句话：**消息是有发送者、没有角色、不可变的事件；对话就是房间（子话题用线程）；私聊和会话列表都是客户端层面的约定。**

## 收发

### 发送

```text
PUT /_matrix/client/v3/rooms/{roomId}/send/{eventType}/{txnId}
{ "msgtype": "m.text", "body": "你好" }
→ { "event_id": "$Kx7…" }
```

`txnId` 由客户端生成，同一个访问令牌下唯一。服务器据此做**幂等**：网络重试不会发出两条消息。

状态事件用 `PUT /rooms/{roomId}/state/{eventType}/{stateKey}`。

### 接收：`/sync`

```text
GET /_matrix/client/v3/sync?since=s72594_4483_1934&timeout=30000&filter=…
```

- **长轮询**：没有新事件时服务器挂起请求，直到有新事件或超时
- 返回每个房间的新时间线事件、状态变化、临时事件（输入、已读），以及下一次请求用的 `since`
- 第一次不带 `since` 是全量同步，之后都是增量

Matrix 2.0 规划的"简化滑动同步"（MSC4186）按需只同步可见房间，Element X 依赖它。提案已在 2026-06-29 通过，但规范正文还没写（标记为 spec-pr-missing），所以 v1.19 里没有。

## 成员与权限

### 成员状态

`m.room.member` 是状态事件，`state_key` 是用户 ID，`membership` 取值：

| 值 | 含义 |
|---|---|
| `invite` | 被邀请 |
| `join` | 已加入 |
| `knock` | 申请加入 |
| `leave` | 已离开或被踢 |
| `ban` | 被封禁 |

房间的加入规则（`m.room.join_rules`）：`public`、`invite`、`knock`、`restricted`（某个 Space 的成员可以直接加入）、`knock_restricted`。

### 权限等级

`m.room.power_levels` 给每个用户一个数字等级，再规定每种操作需要的等级：

| 键 | 默认值 | 含义 |
|---|---|---|
| `users` | — | 每个用户的等级 |
| `users_default` | 0 | 没列出的用户的等级 |
| `events` | — | 每种事件类型需要的等级 |
| `events_default` | 0 | 发送消息事件的默认要求 |
| `state_default` | 50 | 发送状态事件的默认要求 |
| `invite` / `kick` / `ban` / `redact` | 0 / 50 / 50 / 50 | 邀请、踢人、封禁、撤回别人消息 |

对 Agent 的影响：普通成员（等级 0）能发消息，但**默认不能发状态事件**。想让 Agent 用自定义状态事件表达运行进度，要么给它更高的等级，要么在 `events` 里为这个事件类型单独降低要求。

权限只管"能发什么事件"，不管"能访问什么数据"。阿里 AgentCore 的文章特别强调了这一点："加入同一个协作房间，并不意味着共享全部数据与工具权限"。

## Spaces

Space（v1.2 起）是房间类型为 `m.space` 的房间，用来组织其他房间：

- `m.space.child`（在 Space 里，`state_key` 是子房间 ID，`content.via` 是可以加入的服务器列表）
- `m.space.parent`（在子房间里，指回 Space）
- `GET /hierarchy` 深度优先列出整棵树
- Space 本身不用来聊天：规范建议把 `events_default` 设得很高，禁止发普通消息

用途：一个团队、一个项目对应一个 Space，下面挂若干房间。

## 端到端加密

- 房间可以开启加密（`m.room.encryption` 状态事件）。之后消息内容用 Megolm 加密，服务器只能看到元数据
- **关联关系（`m.relates_to`）必须放在明文部分**，这样服务器才能做回复、线程、编辑的聚合
- 加密一旦开启就不能关闭

对 Agent 的影响：Agent 要读懂消息，就必须是一个**能解密的客户端**，持有自己的设备密钥。也就是说，Agent 网关一定能看到明文；端到端加密能防的是服务器运营方，防不了房间里的 Agent。Bot 处理加密的实际难度见 [Agent 接入](../bots/#加密)。

## 版本

| 版本 | 时间 | 与本笔记相关的变化 |
|---|---|---|
| v1.2 | 2022 | Spaces |
| v1.4 | 2022 | 线程、编辑、线程化已读回执 |
| v1.7 | 2023 | 表情回应（annotation）、`m.mentions` 改版 |
| v1.13 | 2024 | AppService 可以接收临时事件（输入、已读） |
| v1.17 | — | 移除基于消息正文匹配提及的旧推送规则 |
| v1.18 | 2026-03-25 | OAuth 2.0 相关的账户管理、设备授权；邀请屏蔽；Policy Servers |
| v1.19 | 2026-07-08 | 共同房间查询、加密历史共享、图片包 |

OAuth 2.0 登录（Matrix 2.0 的"下一代认证"）已在规范中。滑动同步和 MatrixRTC（新的音视频通话）截至 v1.19 还不在规范里。
