---
title: "Matrix 基础"
linkTitle: "基础"
weight: 10
date: 2026-12-03
description: >
  homeserver 与联邦、房间、事件、收发 API、成员与权限、Spaces、加密，以及 Matrix 2.0 的进展
---

> 依据：[Matrix Specification v1.19](https://spec.matrix.org/v1.19/)（Client-Server API、Rooms、Changelog），2026-12 查阅。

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

**客户端不能发送自定义的临时事件**。规范里的临时事件只有输入状态、已读等几种；用户自定义临时事件的提案 MSC2477 自 2020 年起一直没有合并。这对"流式输出"有直接影响，见 [Agent 接入](../bots/#流式输出没有标准做法)。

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

Matrix 2.0 规划的"简化滑动同步"（MSC4186）按需只同步可见房间，Element X 依赖它。截至 v1.19，它还没有进入规范的变更日志。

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
