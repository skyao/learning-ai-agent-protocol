---
title: "Agent 接入 Matrix"
linkTitle: "Agent 接入"
weight: 30
date: 2026-12-03
description: >
  Agent 以什么身份进入房间：普通客户端 Bot 还是 AppService；加密、流式输出、交互式消息、Bot 标识的现状
---

> 依据：[Application Service API v1.19](https://spec.matrix.org/v1.19/application-service-api/)、[matrix-spec-proposals](https://github.com/matrix-org/matrix-spec-proposals) 中各 MSC 的页面、[baibot](https://github.com/etkecc/baibot)、[mautrix-go PR #473](https://github.com/mautrix/go/pull/473)，2026-12 查阅。

## 两种接入方式

在 Matrix 里，Agent 就是一个房间成员，和人没有区别。它通过两种方式拿到这个身份：

| | 普通客户端 Bot | AppService |
|---|---|---|
| 身份 | 一个普通账号，用户名密码或令牌登录 | 在 homeserver 上注册的服务，**托管一批虚拟用户** |
| 收消息 | 自己调 `/sync` 长轮询 | homeserver 主动 **推送** 事务给它 |
| 能看到什么 | 只有自己加入的房间 | 自己命名空间内的用户、别名、房间相关的所有事件 |
| 一个进程管几个 Agent | 一个账号一个 | 任意多个（`@agent-*:corp.cn`） |
| 需要服务器管理员 | 不需要 | 需要（注册文件要配到 homeserver） |
| 加密 | 成熟：SDK 自带 | 难：相关提案还没合并（见下文） |
| 适合 | 单个 Agent、接入别人的服务器 | **Agent 网关**：自己部署 homeserver，统一托管所有 Agent |

阿里 AgentTeams 两种都用：控制器是 AppService，负责建号和在 Worker 被 @ 时唤醒它；消息收发则由每个 Agent 运行时自带的 Matrix 频道完成，相当于每个 Agent 一个普通客户端账号（见 [AgentTeams 案例](../agentteams/#agent-怎么接入-matrix)）。本站推荐的架构是：**一个 Agent 网关作为 AppService，托管所有 Agent 账号并代为收发**，Agent 侧不需要 Matrix 客户端。

## AppService

### 注册文件

```yaml
id: agent-gateway
url: http://gateway:9000            # homeserver 推送事件的地址
as_token: <网关调 homeserver 用的令牌>
hs_token: <homeserver 调网关用的令牌>
sender_localpart: agent-gateway     # 网关自己的主账号 @agent-gateway:corp.cn
namespaces:
  users:
    - exclusive: true
      regex: "@agent-.*:corp\\.cn"  # 这些用户归网关管，别人不能注册
  aliases: []
  rooms: []
rate_limited: false                  # 虚拟用户是否受频率限制
receive_ephemeral: true              # 接收输入状态、已读（v1.13 起）
```

- `exclusive: true`：这个命名空间独占，普通用户不能注册 `@agent-xxx`
- `as_token`、`id` 在每个 AppService 之间必须唯一

### 收事件：homeserver 推送

```text
PUT /_matrix/app/v1/transactions/{txnId}
Authorization: Bearer <hs_token>
{ "events": [ … ], "ephemeral": [ … ] }
```

- homeserver 把命名空间相关的事件批量推给网关。重试时**不能**改动同一个事务 ID 里的事件，网关按 `txnId` 去重
- `ephemeral` 只在 `receive_ephemeral` 打开时出现，目前只有 `m.presence`、`m.typing`、`m.receipt` 三种。用户的私有已读回执只会推给命名空间内的用户
- 健康检查：`POST /_matrix/app/v1/ping`（v1.7 起）

### 发事件：以虚拟用户身份

网关用 `as_token` 调普通的 Client-Server API，加上 `user_id` 参数，就能**以任意命名空间内的用户身份**操作：

```text
PUT /_matrix/client/v3/rooms/{roomId}/send/m.room.message/{txnId}?user_id=@agent-ppt:corp.cn
Authorization: Bearer <as_token>
```

规范称之为身份断言（identity assertion），`user_id` 必须落在命名空间内。v1.17 起还可以带 `device_id`。

## 加密

如果房间开了端到端加密，Agent 必须能解密才能读懂消息。

| 方式 | 现状 |
|---|---|
| 普通客户端 Bot | **可行**。mautrix（Go / Python）、matrix-rust-sdk 等都带加密支持。要妥善保存设备密钥和加密存储：AI Bot 项目里常见的"无法解密"问题，多半是换了令牌或删掉了存储目录 |
| AppService | **困难**。AppService 处理加密需要接收 to-device 消息、为虚拟用户管理设备。相关提案 MSC3202（加密 AppService）、MSC4203（to-device 推给 AppService）截至 2026 年仍未合并 |

实际建议：

- **自建 homeserver、只给内部使用的 Agent 房间可以不开加密**。数据本来就在自己的服务器上，Agent 网关本来就要读明文
- 必须加密的房间，让 Agent 以普通客户端 Bot 的方式接入，或使用已经自行实现了 AppService 加密的 SDK（如 mautrix 系列的桥接器）
- 记住：**端到端加密防不了房间里的 Agent**。Agent 能解密，网关和它背后的模型服务就能看到内容

## 流式输出：没有标准做法

LLM 逐字输出是 Agent 对话的基本体验，但 Matrix 里没有对应机制：

- 消息事件是永久的、不可变的
- 客户端不能发自定义的临时事件（MSC2477 从 2020 年开放至今；2026-11-11 有评审建议关闭，理由是它的用途可以由已合并的粘性事件 MSC4354 实现）

现有的几种做法：

| 做法 | 效果 | 代价 | 现状 |
|---|---|---|---|
| **输入状态 + 最终消息** | 用户看到"正在输入…"，完成后一次性出现整段回复 | 没有逐字效果 | **主流做法**。baibot、matrix-chatgpt-bot 等都是这样 |
| **用编辑模拟** | 先发一条，之后每隔一段时间 `m.replace` 编辑 | 每次编辑都是永久事件，一条回复几十上百个事件；可能触发频率限制；加密房间每次编辑都要重新加密 | 规范允许，但没有任何频率约定；没找到主流 Bot 这样做 |
| **MSC4471：流式临时更新** | 消息事件的增量更新走临时通道，不进事件图，最终状态再落盘 | — | **提案阶段**（2026-05 提出，2026-12-04 仍开放，需要实现；2026-05 作者在 matrix-rust-sdk 提过一个实现 PR，后来关闭、未合并）。作者明确说主要为 AI / LLM 场景设计 |
| **粘性事件（MSC4354）** | 带 `sticky.duration_ms`（最长约 1 小时）的普通事件，在有效期内保证送达每个成员的客户端，同步有断档也不会丢；可以由客户端发送，可扩展 | 仍是**永久事件**，会进入事件图，不适合逐 token 发送 | 2026-10-20 提案通过，规范正文 2026-11-20 合入主分支，将随下一个规范版本发布。设计目标是 MatrixRTC 通话成员状态和实时位置共享，**不是**为 LLM 流式设计；适合表达"某个 Agent 正在处理"这类短时状态 |
| **Beeper 的 beeperstream** | 用 to-device 事件传流式内容 | 只有 Beeper 生态支持 | mautrix-go 已合并（2026-03），MSC4471 以它为参考 |
| **旁路通道（AG-UI）** | 支持 AG-UI 的客户端另开一条连接收实时流，最终消息仍写进房间 | 只有自己的客户端能看到流，Element 等只看到输入状态和最终消息 | 本站推荐，见[与 AG-UI 联合](../with-ag-ui/) |

## 交互式消息

按钮、表单、卡片这类交互，Matrix 规范里同样**没有**：

| 东西 | 现状 |
|---|---|
| 投票 | MSC3381 已通过，Element 已实现，但依赖可扩展事件，**未进规范** |
| 可扩展事件（MSC1767，消息由多种内容块组合） | 提案已通过，但需要新的房间版本，**被阻塞** |
| Widget（在房间里嵌入网页） | Widget API v2 仍在评审，**不在规范里**；Element 支持 Widget，但没有标准文档 |
| 按钮、表单 | 没有找到相关提案 |

所以 Agent 要用户做选择（审批、选项）时，只有这几条路：

- 纯文本："回复'同意'或'拒绝'"，网关解析回复内容
- 表情回应：👍 同意、👎 拒绝
- 在消息里加**自定义字段**（如 `com.example.agui.interrupt`），自己的客户端渲染成按钮，其他客户端看到纯文本 `body`

## Bot 标识

规范里**没有**"这是 Bot / AI"的账号标志。现有的约定：

- 消息用 `m.notice`（规范的本意就是"程序发出的通知"），但它同时意味着"不能被自动回复"，多 Agent 协作时要权衡，见[三个场景](../scenarios/#防止-agent-互相刷屏)
- 扩展资料（MSC4133，自定义键值资料字段）已经进入规范，可以放一个自定义字段表示身份，但还没有通用约定
- 用户 ID 前缀（`@agent-*`）和显示名

## 服务端选型

| 实现 | 现状（2026） | 备注 |
|---|---|---|
| Synapse | Element 维护，主力实现 | 功能最全，AppService 支持最成熟 |
| Tuwunel | 活跃，conduwuit 的官方继任者 | Rust 实现，轻量；阿里 AgentTeams 用它 |
| Continuwuity | 社区维护，约 1500 个服务器在运行 | 同属 conduwuit 系 |
| Dendrite | **仅安全维护** | 不支持滑动同步和 OAuth，Element X 用不了 |
