---
title: "对接钉钉、飞书"
linkTitle: "对接钉钉、飞书"
weight: 55
date: 2026-12-06
description: >
  人和 Agent 共用的 IM 系统怎么对接钉钉、飞书：先看机器人接口的限制，再比较三种方案，推荐在平台层做一个 AppService 适配器，按群选择入口模式或镜像模式
---

本页是本站的设计，不是哪个产品的现成做法。钉钉、飞书的接口限制已对照两个平台的官方文档核实（2026-12），依据见文末。

## 问题

前面的设计里，人和 Agent 都是 Matrix 房间的成员。但企业里大多数人每天用的是钉钉、飞书，不会为了找 Agent 再装一个 Element。所以需要回答：钉钉、飞书里的人怎么参与进来？

[阿里 AgentTeams](../agentteams/#接入钉钉飞书) 回避了这个问题：每个 Agent 在自己的运行时上另开一个钉钉频道，把钉钉当作需求入口，协作过程仍然只在 Matrix 里，钉钉用户看不到。本页给出一个不回避的方案。

## 约束：钉钉、飞书只开放机器人接口

钉钉、飞书都不支持 Matrix 协议，也不是开放协议。第三方只能以"机器人"或"应用"的身份接入，没法像 Matrix 客户端那样代表用户收发全部消息；飞书允许经用户授权后以用户身份发消息，但接收仍然以机器人能看到的为限。Matrix 社区也没有成熟的钉钉、飞书桥接器：mautrix 系列覆盖 Discord、Telegram、Slack、WhatsApp 等，中国平台只有社区维护的 QQ、微信桥。

机器人接口有几条硬限制，它们决定了方案的上限：

| 限制 | 钉钉 | 飞书 |
|---|---|---|
| 机器人在群里能收到什么 | **只收到 @ 机器人的消息**。官方原文："当用户@群机器人或与机器人发送单聊消息时，钉钉会通过机器人开发者的HTTPS服务地址，把消息内容发送出去"。单聊不受限 | 按权限分级：`im:message.group_at_msg` 或 `im:message.group_at_msg:readonly` 只收 @ 机器人的消息；`im:message.group_msg`（"获取群组中所有消息"，官方标为**敏感权限**）收全部用户消息，不含其他机器人；`im:message.group_msg.include_bot:read` 再加上其他机器人的消息 |
| 群里不能收的消息类型 | 群成员 @ 机器人时，不支持接收语音、文件、视频 | — |
| 以谁的身份发消息 | 机器人：群发接口以 `robotCode` 发送，只支持企业内部应用机器人 | 默认是机器人（`tenant_access_token`）。**也可以以用户身份发送**：用 `user_access_token`，同时申请 `im:message` 和 `im:message.send_as_user` |
| 发送频率 | 有限流错误码，文档未给出具体数值 | 同一用户 5 QPS；同一群组内所有机器人共享 5 QPS |
| 流式输出 | AI 卡片支持流式更新，需要开通卡片相关权限并创建卡片模板 | 卡片可以更新 |
| 卡片按钮回调 | Stream 模式注册卡片回调，topic 固定为 `/v1.0/card/instances/callback` | 回调 `card.action.trigger`（官方建议用新版，不用 `card.action.trigger_v1`），须在 3 秒内响应，可在响应里更新卡片 |
| 连接方式 | Stream 模式：WebSocket 长连接，不需要公网 IP；可同时监听机器人回调（topic `/v1.0/im/bot/messages/get`）、事件订阅和卡片回调 | 事件和回调都可以用长连接接收，仅限企业自建应用 |

由此得出两个结论：

- **从 Matrix 发到钉钉的消息，只能由机器人代发**，显示成"张三：……"。**飞书可以部分做到 puppeting**，也就是以用户本人身份发消息：用户授权后，适配器用他的 `user_access_token` 代发；没授权的人仍由机器人代发
- **钉钉群做不到完整的双向镜像**，因为机器人看不到没有 @ 它的消息；飞书群申请到敏感权限 `im:message.group_msg` 后可以做到。如果群里还有别的机器人，要用 `im:message.group_msg.include_bot:read` 才能收到它们的消息

## 三种方案

| | A. 每个 Agent 各开机器人 | B. 平台适配器，入口模式 | C. 平台适配器，镜像模式 |
|---|---|---|---|
| 做法 | Agent 运行时同时开 Matrix 和钉钉、飞书频道（AgentTeams 的做法） | 外部消息经适配器进入平台，路由给对应的 Agent 或任务房间；结果再发回原会话 | 外部群和一个 Matrix 房间绑定，消息双向同步；外部用户成为 Matrix 虚拟用户（经典 Matrix 桥） |
| Agent 要做什么 | 每个运行时都要实现钉钉、飞书频道，还要自己记住回复路由 | 不用做任何事 | 不用做任何事 |
| 申请和审批 | 每个 Agent 一个应用，审批次数等于 Agent 数量 | 每个平台一个应用 | 每个平台一个应用；飞书还要加一项敏感权限 |
| 外部用户能看到什么 | 只有自己和机器人的对话 | 自己请求的结果、需要回答的问题、进度摘要 | 群里的完整讨论（飞书可以；钉钉只能做到 @ 的部分） |
| 权限、审计、身份 | 分散在各个 Agent 里 | 集中在平台 | 集中在平台 |
| 适合的场景 | 少量 Agent、快速试用 | 钉钉群；只想"找 Agent 办事"的人 | 飞书群里人和 Agent 要一起讨论 |

方案 A 把 IM 接入的成本压给了每个 Agent 运行时，而且回复路由要靠提示词让 LLM 记住（AgentTeams 的 `replyRoute` 就是这样）。这既不可靠，也没法统一审计。

B 和 C 用的是同一个适配器，区别只在每个外部群绑定哪种模式。所以推荐：**做一个适配器，同时支持两种模式**。

## 推荐方案：外部 IM 适配器

```mermaid
flowchart LR
    subgraph Ext["钉钉 / 飞书"]
        DG["钉钉群<br/>（入口模式）"]
        FG["飞书群<br/>（镜像模式）"]
        DM["单聊"]
    end
    AD["外部 IM 适配器<br/>Matrix AppService<br/>每个平台一个机器人"]
    subgraph MX["我们的 IM（Matrix）"]
        R1["任务房间"]
        R2["绑定房间<br/>飞书用户 = 虚拟用户"]
    end
    GW["Agent 网关<br/>（AppService）"]
    DG <--> AD
    FG <--> AD
    DM <--> AD
    AD <--> R1
    AD <--> R2
    R1 <--> GW
    R2 <--> GW
```

它和本站已有的设计一致：[Agent 网关](../bots/)是一个 AppService，外部 IM 适配器是另一个 AppService，Agent 只认 Matrix 房间。适配器本质上就是一个 Matrix 桥，只是针对钉钉、飞书的限制做了调整。

### 身份映射

- 外部用户映射成适配器命名空间下的虚拟用户，例如 `@feishu_<union_id>:corp.cn`、`@dingtalk_<unionid>:corp.cn`
- 如果企业的统一身份（SSO、通讯录）已经同时覆盖了我们的 IM 和钉钉、飞书，就把虚拟用户**关联到这个人的真实 Matrix 账号**。这样他在 Element 和在飞书里是同一个人，权限只算一份
- 权限一律按我们平台的身份判断，不能因为"机器人收到了这条消息"就放行。[房间决定谁能看到什么对话，不决定谁能用什么工具](../scenarios/)，这条原则对外部用户同样适用

### 外部用户怎么 @ 某个 Agent

每个平台只有一个机器人，外部用户没法直接 @ 某一个 Agent。有三种做法，可以组合使用：

| 做法 | 例子 | 说明 |
|---|---|---|
| 消息里指定 Agent | `@助手 /ppt 做个周报` 或 `@助手 让 ppt 做个周报` | 适配器解析后转成对应 Agent 的 `m.mentions` |
| 群默认 Agent | 绑定时给群配置一个默认 Agent，比如协调者 | 没有指定时交给它 |
| 重要 Agent 单独开机器人 | 少数常用 Agent 有自己的钉钉、飞书机器人 | 审批成本可以接受时才这样做 |

### 两种模式

| | 入口模式 | 镜像模式 |
|---|---|---|
| 外部 → Matrix | 收到 @ 消息后，以虚拟用户身份发进任务房间；需要时新建任务房间 | 群里每条消息都以虚拟用户身份发进绑定房间 |
| Matrix → 外部 | 只回发最终结果、需要外部用户回答的问题、进度摘要 | 房间里的消息全部同步过去：已授权的飞书用户以本人身份发送，其他人和 Agent 由机器人代发并带上发送者名字 |
| 回复路由 | **由适配器记录**：任务房间关联到来源会话，不交给 LLM 记 | 房间和外部群一一绑定，路由天然确定 |
| 默认用于 | 钉钉群；没有审批敏感权限的飞书群；所有单聊 | 已开通 `im:message.group_msg` 的飞书群 |

镜像模式下，Matrix 房间里人和 Agent 的讨论外部群都能看到，外部用户也能像房间成员一样插话；入口模式下，外部用户看到的是"提需求，收结果"。

### 内容映射

| Matrix | 钉钉、飞书 |
|---|---|
| 文本、Markdown | Markdown 消息；两个平台支持的语法子集不同，要降级处理 |
| Agent 逐字输出 | 一张卡片持续更新（钉钉 AI 卡片、飞书卡片更新），结束时定稿；不要逐条发消息 |
| 审批、提问 | 带按钮的交互卡片；按钮回调（钉钉 `/v1.0/card/instances/callback`，飞书 `card.action.trigger`）转成 Matrix 里的回复。飞书要求 3 秒内响应，所以先回一个"已收到"，再异步处理 |
| `m.file`、`m.image` | 上传到对方平台的文件接口；文件过大或权限不够时，改发我们平台的链接 |
| 回复、线程 | 尽量映射到对方的引用回复；映射不了就在正文里引用 |
| 编辑、撤回 | 能更新卡片就更新卡片，否则补发一条更正消息 |
| 输入状态 | 对方没有对应能力时，用卡片上的"处理中"状态代替 |

流式输出的来源有两种：Agent 网关如果把 [AG-UI 事件](../with-ag-ui/)也推给适配器，就能做逐字更新；否则只能在 Matrix 的最终回复到达时一次性写入卡片。

### 状态与可靠性

适配器自己保存这些数据，放在数据库里，不放在 Agent 的上下文里：

| 数据 | 用途 |
|---|---|
| 外部群 ↔ Matrix 房间绑定，以及模式 | 路由 |
| 外部消息 ID ↔ Matrix 事件 ID | 去重、编辑、回复、撤回 |
| 来源会话 ↔ 任务房间 | 入口模式下把结果发回原会话 |
| 外部用户 ↔ Matrix 用户 | 身份映射 |
| 卡片 ID ↔ Agent 运行 | 流式更新、定稿 |

Stream 长连接断线后要重连；homeserver 会重推 AppService 事务，所以要按事件 ID 去重。

## 和 AgentTeams 的差别

| | AgentTeams | 本站方案 |
|---|---|---|
| 谁接钉钉、飞书 | 每个 Agent 运行时 | 平台的一个适配器 |
| 回复路由 | 提示词要求 LLM 传 `replyRoute` | 适配器的数据表 |
| 外部用户能否看到协作过程 | 不能 | 镜像模式下可以（飞书） |
| 新增一个 Agent 的成本 | 再开一个机器人并配置 | 零 |
| 身份和审计 | 分散 | 集中在平台 |

## 代价与风险

- **要自己开发和维护适配器**，大约相当于一个中等规模的 Matrix 桥。可以用 mautrix-go 的 bridgev2 框架，社区的 QQ、微信桥就是基于 mautrix-go 实现的
- **飞书敏感权限能否通过审批取决于企业内部**，所以入口模式是保底，镜像模式是增强
- **机器人代发的消息不是本人发的**，外部群里的发言归属要靠前缀显示，审计时以 Matrix 侧记录为准。飞书的用户身份发送可以缓解，但要逐个用户授权，`user_access_token` 约两小时过期需要刷新，`im:message.send_as_user` 属于需要申请的高级权限
- **发送频率有限**：飞书同一群组内所有机器人共享 5 QPS，镜像模式下房间很活跃或 Agent 流式更新太频繁时会被限流，需要合并消息、降低卡片更新频率
- **两个平台的接口和权限会变**，要把平台相关代码和路由、身份、状态这些通用部分分开

## 依据

以下于 2026-12 查阅。

**钉钉官方文档**（钉钉帮助中心的 Markdown 版，内容与开放平台一致）：

- [接收消息](https://help.dingtalk.io/zh/open/development/receive-message.md)：群聊只推送 @ 机器人的消息；群聊和人与人会话中不支持接收语音、文件、视频
- [服务端 Stream 模式](https://help.dingtalk.io/zh/open/development/introduction-to-stream-mode.md)：机器人回调 topic `/v1.0/im/bot/messages/get`，卡片回调 topic `/v1.0/card/instances/callback`
- [机器人发送群聊消息](https://help.dingtalk.io/zh/open/development/the-robot-sends-a-group-message.md)：以 `robotCode` 发送，支持企业内部应用机器人
- AI 卡片流式更新所需权限：[AgentTeams 钉钉渠道配置指南（阿里云）](https://help.aliyun.com/zh/document_detail/3042538.html)、[钉钉机器人部署指引（阿里云）](https://help.aliyun.com/zh/beebot/intelligent-dialogue-robot-tongyi-version/dingtalk-robot-deployment-guidelines)

**飞书官方文档**：

- [接收消息事件 `im.message.receive_v1`](https://open.feishu.cn/document/server-docs/im-v1/message/events/receive?lang=zh-CN)：群消息的四档权限；`im:message.group_msg` 标为敏感权限
- [发送消息](https://open.feishu.cn/document/server-docs/im-v1/message/create?lang=zh-CN)：支持 `tenant_access_token` 或 `user_access_token`；用户身份发送需要 `im:message` 和 `im:message.send_as_user`；限频 5 QPS
- [卡片回传交互回调](https://open.feishu.cn/document/feishu-cards/card-callback-communication?lang=zh-CN)、[处理卡片回调](https://open.feishu.cn/document/uAjLw4CM/ukzMukzMukzM/feishu-cards/handle-card-callbacks?lang=zh-CN)：`card.action.trigger`，3 秒内响应
- [使用长连接接收回调](https://open.feishu.cn/document/event-subscription-guide/callback-subscription/step-1-choose-a-subscription-mode/configure-callback-request-address?lang=zh-CN)：仅支持企业自建应用

**Matrix 桥接器现状**：[Matrix.org 桥接器列表](https://matrix.org/ecosystem/bridges/wechat/)、[matrix-qq](https://github.com/duo/matrix-qq)、[mautrix](https://github.com/mautrix)

## 待核实

- 飞书 `im:message.group_msg` 的审批流程：官方事件文档只标注为敏感权限，"需企业管理员审批"来自第三方文章（[CSDN](https://damodev.csdn.net/6a433b5e10ee7a33f2846543.html)）；官方权限列表页是前端渲染，未能读取
- 飞书 `im:message.send_as_user` 的申请条件，以及在外部群、外部用户场景下是否可用（据飞书外部群文档的检索摘要，该权限在外部场景下不支持，未读到原文）
- 钉钉 AI 卡片流式更新的官方接口和权限名称（目前依据阿里云集成文档）
