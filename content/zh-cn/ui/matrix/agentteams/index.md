---
title: "阿里 AgentTeams 案例"
linkTitle: "AgentTeams 案例"
weight: 60
date: 2026-12-03
description: >
  阿里 AgentScope 团队开源的多 Agent 协作系统：人和 Agent 在 Matrix 房间里协作，任务、权限、凭证、文件放在 Matrix 之外
---

> 依据：[agentscope-ai/AgentTeams](https://github.com/agentscope-ai/AgentTeams) README 与发布记录、[阿里云 AgentTeams 产品页](https://www.aliyun.com/product/agentteams)、[What Does Alibaba Cloud's Agent Infra Look Like](https://www.alibabacloud.com/blog/what-does-alibaba-clouds-agent-infra-look-like_603177)（2026-05-26）、[AgentTeams 深度解析](https://www.cnblogs.com/itech/p/23206961)（博客园 iTech，2026-10-06）、[阿里云 AgentCore 多 Agent 协作架构及实践](https://www.cnblogs.com/alisystemsoftware/p/23577216)（阿里云云原生，2026-11-06），2026-12 查阅；另在仓库源码（提交 `74de68f`，2026-12-02）中检索了 AG-UI、A2A 的使用情况，并阅读了仓库内的设计文档和发布博客；"Agent 怎么接入 Matrix""接入钉钉、飞书"两节依据提交 `9f87023`（2026-12-06）的源码和文档。

## 是什么

| 项 | 内容 |
|---|---|
| 名称 | AgentTeams |
| 出品 | AgentScope 团队（`agentscope-ai`，阿里） |
| 开源 | [agentscope-ai/AgentTeams](https://github.com/agentscope-ai/AgentTeams)，Apache-2.0 |
| 定位 | "An open-source Collaborative Multi-Agent OS for transparent, human-in-the-loop task coordination via Matrix rooms" |
| 时间 | 2026-02-27 以 HiClaw 之名发布（仓库内发布博客）；v1.2.0-beta.1（2026-07）完成更名为 AgentTeams；截至 2026-11-30 最新版本 v1.2.9 |
| 云产品 | 阿里云"多智能体治理与协作平台 AgentTeams"，公测 |
| 实现语言 | 控制器 `agentteams-controller` 用 Go；Manager 和 Worker 侧的库、运行时用 Python（据源码，约 670 个 Go 文件、340 个 Python 文件） |

HiClaw 是它的旧名：仓库里的发布博客标题就是"HiClaw：OpenClaw 超进化……"，README 也说 v1.2.0-beta.1 "完成了从已停用的前代产品的公开更名"。阿里云博客说 AgentTeams 的管理层基于 HiClaw 实现，指的就是这一点。另外，阿里云 AgentCore 的协作功能和 AgentTeams 的设计高度一致（Matrix 房间、Leader/Worker、Team/Task），但没有资料说明两者是同一个产品。

**它没有发明新协议**，用的是标准 Matrix：自托管的 Tuwunel 做 homeserver，Element Web 做浏览器客户端，手机上可以用任何 Matrix 客户端。

## 结构

```mermaid
flowchart TB
    subgraph IM["Matrix（Tuwunel）"]
        R1["房间：你 + Manager + 相关 Worker"]
        R2["房间：Worker Alice"]
    end
    Human["人<br/>Element / 任意 Matrix 客户端<br/>钉钉、飞书、企业微信（经 Leader 的机器人）"]
    Mgr["Manager / Leader Agent<br/>理解意图、拆分任务、监控进度"]
    Wk["Worker Agents<br/>执行"]
    subgraph Outside["Matrix 之外"]
        Task["任务服务<br/>Task / SubTask / Result<br/>状态机、权限校验"]
        GW["Higress 网关<br/>托管 MCP Server 和真实凭证"]
        FS["MinIO 共享存储<br/>文件"]
        Obs["可观测性<br/>OpenTelemetry、AgentLoop"]
        Id["AgentIdentity<br/>企业账号 ↔ Matrix 身份"]
    end
    Human --- IM
    Mgr --- IM
    Wk --- IM
    Mgr --- Task
    Wk --- GW
    Wk --- FS
```

| 方面 | 做法 |
|---|---|
| 房间 | 每个房间都有用户、Manager 和相关 Worker；每个 Worker 也有自己的房间 |
| 角色 | Manager（Leader）负责意图理解、任务拆分、进度监控；Worker 执行。人可以是配置团队的管理员，也可以是判断和验收结果的负责人 |
| 加入 | 发布记录提到 Leader 和 Worker 在收到邀请后显式加入团队房间；人类用户用 SSO 登录。Agent 怎么收发消息见[下一节](#agent-怎么接入-matrix) |
| 任务模型（AgentCore 文章） | Task：整体任务（目标、团队、验收要求）；SubTask：分工（谁做什么、依赖、状态）；Result：交付（产物、版本、评审意见） |
| 凭证 | Worker 只拿 consumer token，真实的 API Key、GitHub PAT 留在网关 |
| 文件 | MinIO 共享文件系统，Matrix 消息里只放引用 |
| 外部 IM | 内置 Matrix 省掉了钉钉、飞书的接入成本；同时也能通过关联 Leader Agent 的机器人从钉钉、飞书、企业微信访问。不是桥接，见[接入钉钉、飞书](#接入钉钉飞书) |
| 前端接入（AgentCore） | Web 协作客户端、钉钉、飞书、企业微信，以及 **AG-UI 协议接入** |

## 用了哪些协议：Matrix，没有 AG-UI 和 A2A

在开源仓库最新代码（提交 `74de68f`，2026-12-02）里全文检索的结果：

| 检索内容 | 结果 |
|---|---|
| `ag-ui`、`agui`、`ag_ui`、`@ag-ui`、`copilotkit` | 没有 |
| `A2A` | 没有 |
| SSE（`text/event-stream`） | 只在探测 MCP 网关的代码（`agentteams-controller/internal/server/gateway_mcp_probe.go`）和可观测性示例里模拟的模型接口中出现，和 AG-UI 无关 |
| Matrix | 大量使用：同步、群组、历史、已读回执，如 `shared/lib/group_matrix.py`、`shared/lib/worker_matrix_history.py` |

所以开源版的人机交互**完全走 Matrix**：人用 Element 或其他 Matrix 客户端，Manager 和 Worker 是房间成员，前端没有逐字输出、工具卡片这类过程展示，相当于[分工与选型](../division/)里的**模式 2（只用 Matrix）**。Agent 之间也不用 A2A，而是靠房间里的对话加上 Manager 的任务流来协作。

阿里云 AgentCore 的文章在前端接入方式里列出了"AG-UI 协议接入"，但没有说明它接的是单个 Agent 还是整个团队、一次运行怎么对应到 Matrix 房间，也没有说明 AgentCore 和开源 AgentTeams 是否是同一套实现。如果它确实把两者一起用，会接近模式 3 或模式 4，这只是推测。

| | Matrix | AG-UI | A2A |
|---|---|---|---|
| 开源 AgentTeams | 用（核心） | 没用 | 没用 |
| 阿里云 AgentCore | 用 | 列出了"AG-UI 协议接入"，细节未公开 | 资料里没提 |

## 为什么选 Matrix：官方说明

官方说明有三处，都在仓库里。

### 设计文档：不用自研 RPC 总线

[`docs/zh-cn/design/k8s-native-orchestration.md`](https://github.com/agentscope-ai/AgentTeams/blob/main/docs/zh-cn/design/k8s-native-orchestration.md) 第 3.4 节"通信层：Matrix 协议"（英文版在 `docs/design/` 下的同名文件）。原文："AgentTeams 用 Matrix，而不是自研 RPC 总线"，并给出下表：

| 关注点 | 为什么选 Matrix（原文） |
|---|---|
| 透明性 | Agent 流量在房间里可见；人类可实时旁观 |
| 人类介入 | 同一 IM 客户端；随时 @mention 任意 Agent |
| 开放协议 | 联邦设计；更少锁定 |
| 审计 | 持久历史 |
| 客户端 | Element、FluffyChat、移动端 |

注意比较对象：不是"Matrix 还是钉钉、飞书"，而是"Matrix 还是 Agent 之间自建一条 RPC 总线"。选 Matrix 的核心是**让 Agent 之间的通信本身就是人能看、能插话的群聊**。

### README：面向用户的说法

[README](https://github.com/agentscope-ai/AgentTeams/blob/main/README.md)（[中文版](https://github.com/agentscope-ai/AgentTeams/blob/main/README.zh-CN.md)）：

- **零配置 IM**："Built-in Matrix server means no bot applications, no API approvals, no waiting"；中文版："不需要申请飞书/钉钉机器人，不需要等待审批"
- **私有、不锁定**："Matrix is a decentralized, open protocol. Host it yourself, federate with others if you want. No vendor lock-in, no data harvesting"
- **默认人在回路**："Every Matrix room includes you, the Manager, and the relevant Workers. Watch everything. Jump in anytime. No black boxes"
- **没有隐藏调用**："No hidden agent-to-agent calls. Everything is visible and intervenable."
- **多运行时同房协作**：OpenClaw、QwenPaw、Hermes 等不同运行时的 Worker "所有运行时都通过 Matrix 房间通信——完全可见、随时可干预"

### 发布博客：协作架构

[`blog/zh-cn/agentteams-announcement.md`](https://github.com/agentscope-ai/AgentTeams/blob/main/blog/zh-cn/agentteams-announcement.md)（2026-02-27，当时名为 HiClaw）：

- **Supervisor 加 Swarm**：Manager 居中协调是 Supervisor 架构，"但因为基于 Matrix 群聊房间协作，它同时也具备了 Swarm（蜂群）架构的特点"
- **共享上下文**："每个 Agent 都能看到群聊房间里的完整上下文"，不需要重复沟通
- **防惊群**："Agent 只有被 @ 的时候才会触发 LLM 调用"，成本可控
- **中间产物不进房间**：文件、代码片段走 MinIO 共享文件系统，"不会发到群聊里导致上下文膨胀"
- 体验上"就像在微信群里和一群同事协作"

### 归纳

| 好处 | 对应的 Matrix 能力 |
|---|---|
| 协作过程可见、可审计 | 房间时间线，持久历史 |
| 人随时介入、纠正某个 Agent | 人和 Agent 是平等的房间成员；`m.mentions` |
| 不用自己做 IM 和客户端，省掉钉钉、飞书的接入和审批 | 现成的 homeserver（Tuwunel）和客户端（Element、FluffyChat）；这是替代钉钉、飞书，不是接入它们，见下文澄清 |
| 开放、可自托管、可联邦 | 开放协议，联邦 |
| 不同运行时的 Agent 在一起协作 | 房间不关心成员是什么实现 |
| 共享上下文、按需唤醒 | 群聊上下文 + 只响应 @ |

同时它也清楚 Matrix 的边界：文件放 MinIO，凭证放 Higress 网关，任务状态放任务服务，见 [Matrix 只管通信](#matrix-只管通信)。

iTech 文章的分析与此一致：IM 天然提供可见性、人工介入和现成的客户端生态。

### 澄清："Matrix 生态"不包括钉钉、飞书

官方资料多次把 Matrix 生态和钉钉、飞书放在一起讲，容易让人以为钉钉、飞书是通过 Matrix 接进来的。其实**钉钉、飞书都不支持 Matrix 协议**：它们是封闭的私有 IM，不提供 Matrix 联邦或客户端接入；Matrix 社区也没有成熟的钉钉、飞书桥接器。mautrix 系列覆盖 Discord、Telegram、Slack、WhatsApp 等，中国平台只有社区维护的 QQ（[matrix-qq](https://github.com/duo/matrix-qq)）、微信桥（见 [Matrix.org 桥接器列表](https://matrix.org/ecosystem/bridges/wechat/)）。

资料里其实是两种不同的说法：

**说法一：用 Matrix 代替钉钉、飞书**（README）

> 使用 Element IM 客户端+Tuwunel IM 服务器（均基于 Matrix 实时通信协议）：节省钉钉、飞书 IM 的接入和企业内的审批成本……同时支持以 OpenClaw 原生的方式接入 IM。

意思是：不想申请钉钉、飞书机器人的话，用内置的 Matrix 和 Element 就能直接开始用。这里的"客户端生态"只指 Matrix 客户端（Element、FluffyChat）。后半句"以 OpenClaw 原生的方式接入 IM"，指的是在运行时上另开一个频道，和 Matrix 无关，见[接入钉钉、飞书](#接入钉钉飞书)。

**说法二：Matrix 作为统一通信层，"一次接入，处处可用"**（[`blog/zh-cn/agentteams-1.0.4-release.md`](https://github.com/agentscope-ai/AgentTeams/blob/main/blog/zh-cn/agentteams-1.0.4-release.md)，HiClaw 1.0.4 发布博客）

博客先把"OpenClaw 支持十几种消息渠道 —— Discord、Telegram、Slack、飞书、钉钉、微信……"列为新运行时接入的痛点，然后说 Worker "只需要实现 Matrix Channel —— 一个协议，搞定所有渠道"，就能"复用 Manager 支持的所有 Channel 生态"。这里有两处含糊：

- 架构图里 Manager 下面画的是 Discord、Telegram、Slack，并标注"通过桥接"，没有画飞书、钉钉；这三个平台正好都有成熟的 mautrix 桥
- 开源仓库里没有部署任何 Matrix 桥接器。实际做法是：Worker 只说 Matrix；Manager（OpenClaw）另外挂着飞书、钉钉等频道，负责接需求、发通知。"复用 Manager 的 Channel 生态"的真实含义是**由 Manager 在两边中转**，不是让钉钉消息经过 Matrix 协议流转

**源码说得很直白。** 代码和提示词把钉钉、飞书一律称为 non-Matrix channel：

- `plugins/teamharness/skills/team/file-sharing/SKILL.md`："DingTalk, Feishu, WeChat, and other non-Matrix requester channels do not receive TeamHarness `artifact publish_file` room files"。Matrix 房间里的文件卡片到不了钉钉，只能在回复里写 `shared/...` 路径
- `plugins/teamharness/skills/team/communication/SKILL.md`：给钉钉、飞书的报告不要把文件说成聊天附件或文件卡片
- `plugins/teamharness/prompts/team/TEAMS.md`：钉钉、飞书只能做来源频道，任务房间必须是 Matrix 房间

| 宣传说法 | 实际情况 |
|---|---|
| 利用 Matrix 生态，对接各种 IM 客户端 | 只限 Matrix 客户端（Element、FluffyChat 等） |
| 能从钉钉、飞书访问 | 靠 OpenClaw、QwenPaw 的原生频道插件，与 Matrix 协议无关 |
| Worker 实现 Matrix 就能获得十几种渠道 | 靠 Manager 挂多个频道再中转；博客图中的"桥接"在开源仓库里没有实现 |

Matrix 在这里解决的是 **Agent 之间、Agent 和人之间的协作面**；钉钉、飞书是另外接上的入口。两者是并列关系，不是在 Matrix 协议之上的包含关系。

## Agent 怎么接入 Matrix

一个常见的疑问：只用 Matrix，难道每个 Agent 都要自己支持 Matrix 协议？

答案是 Agent 确实直接说 Matrix，但这件事**由 Agent 运行时（Harness）的"Matrix 频道"层负责，LLM 和业务逻辑感知不到**。AgentTeams 不自己实现 Agent，而是托管现成的运行时（OpenClaw、QwenPaw、Hermes）。这些运行时本来就把"接入 IM"做成可插拔的频道，和接 Telegram、Slack 一样，Matrix 只是其中一个。频道层把房间消息转成运行时内部的用户输入，再把 LLM 的回复发回房间。

### 三条接入路径

| 方式 | 用于 | 做法 | 源码位置 |
|---|---|---|---|
| 运行时自带的 Matrix 频道 + 配置投影 | OpenClaw（托管镜像默认） | 用 OpenClaw 上游的 `extensions/matrix` 频道；AgentTeams 只把契约写进 `openclaw.json` 的 `channels.matrix`，"纯文件投影"，不调用 `openclaw`、不访问网络 | `plugins/agentteams-matrix/adapters/openclaw/`；控制器侧 `buildMatrixChannelConfig`（`agentteams-controller/internal/agentconfig/generator.go`） |
| Harness 原生 Matrix 频道 | QwenPaw、Hermes | 在各自的 Harness 仓库里实现 | `agentteams-harness-qwenpaw/adapters/matrix`、`agentteams-harness-hermes/plugins/platforms/matrix` |
| Matrix sidecar | OpenClaw 可选路径 | 共享的 Python Matrix 核心作为独立进程，负责 sync、E2EE、历史、mentions、媒体；运行时通过 Unix socket 上的简单协议和它通信 | `plugins/agentteams-matrix/core/`（`sidecar.py`、`transport.py` 等）；OpenClaw 侧插件在 `agentteams-harness-openclaw` |

插件 README 说明，sidecar 插件源码已移到 OpenClaw Harness 仓库，"托管镜像默认仍使用原生 Matrix"。

### 运行时无关的契约

`plugins/agentteams-matrix/contract.yaml` 描述一个 Agent 的 Matrix 接入参数，作为唯一的真实来源；各运行时的适配器只负责把它转换成自己的配置格式，"不重新声明传输行为"：

```yaml
matrix:
  homeserver: https://matrix.agentteams.local
  user_id: "@agentteams-worker:agentteams.local"
  access_token_ref: agentteams/matrix/access-token   # 只引用，不放密钥
  rooms: ["!operations:agentteams.local"]
  allow_from: ["@operator:agentteams.local"]          # 私聊白名单
  group_allow_from: ["@operator:agentteams.local"]    # 群聊白名单
  require_mention: true                               # 只响应 @
  history_limit: 50
  history_mode: mention-buffer
```

在 OpenClaw 上，`require_mention` 投影为每个房间的 `groups.<room>.requireMention`，`rooms` 投影为 `autoJoin: "allowlist"` 加 `autoJoinAllowlist`。发布博客说的"只有被 @ 才触发 LLM 调用"，落到实现上就是这一项配置。

### sidecar 协议

sidecar 让运行时不必内嵌 Matrix 客户端：Unix socket 权限为 0600，每行一个 JSON；首帧握手时协议版本必须一致，否则断开且不回退到原生 Matrix；一个 Agent 只有一个 sidecar、同时只允许一个连接；Matrix 凭证不经过这个协议。

```
{"type":"hello","protocol":1,"agent":"worker-a","capabilities":["text","media","e2ee","threads"]}
{"type":"inbound","event_id":"$…","room_id":"!…","sender":"@…","text":"…","media":[],"mentions":[],"thread_root":null,"ts":0}
{"type":"outbound","room_id":"!…","text":"…","reply_to":null,"kind":"final","media":[]}
{"type":"typing","room_id":"!…","state":"start"}
{"type":"ack","event_id":"$…"}
{"type":"error","code":"…","message":"…"}
```

对运行时来说，它只需要"收一条文本、发一条文本"。

### 控制器的 AppService：建号和唤醒，不转发消息

Go 控制器可以以 Matrix Application Service 身份运行（`MatrixAppServiceEnabled`），但它的职责只有两项：

- **建账号**：AppService 模式下用 `EnsureAppServiceUser` 为 Worker 和 Manager 创建 Matrix 用户，不需要密码（`internal/service/provisioner.go`）
- **唤醒**：homeserver 通过 `PUT /transactions` 把事件推给控制器（`internal/server/appservice_handler.go`），控制器发现某个休眠的 Worker 被 @ 了，就把它从 Sleeping 改为 Running

消息的收发仍然由各 Worker 容器里运行时自己的 Matrix 客户端（或 sidecar）完成，控制器不做消息中转。

```mermaid
flowchart LR
    H["人<br/>Element"] --- HS["Tuwunel<br/>homeserver"]
    HS --- OC["OpenClaw Worker<br/>内置 Matrix 频道"]
    HS --- QP["QwenPaw / Hermes Worker<br/>Harness 原生频道"]
    HS --- SC["Matrix sidecar"]
    SC -- "JSON over Unix socket" --- RT["其他运行时"]
    HS -- "AppService 推送" --> C["agentteams-controller<br/>建号、@ 时唤醒休眠 Worker"]
```

这条路线能走通，前提是主流个人 Agent 运行时已经把 IM 接入做成了插件。它不需要在 Matrix 和 Agent 之间再加一层协议翻译（例如 A2A）。

## 接入钉钉、飞书

**钉钉、飞书不是桥接进 Matrix 的，而是 Agent 运行时上和 Matrix 并列的另一个 IM 频道。** 钉钉、飞书里的人直接和 Leader 或 Worker 的机器人对话，这些消息不进入 Matrix 房间，钉钉用户也不会被映射成 Matrix 用户。仓库里没有 mautrix 这类 Matrix 桥接器。

### 原理：运行时多开一个频道

同一个 Agent 可以同时启用 `matrix` 和 `dingtalk` 两个频道（以 OpenClaw 为例）：

```json
"channels": {
  "matrix":   { "enabled": true, "homeserver": "...", "...": "..." },
  "dingtalk": { "enabled": true, "clientId": "appKey", "clientSecret": "...",
                "robotCode": "...", "dmPolicy": "allowlist", "groupPolicy": "allowlist" }
}
```

钉钉机器人用 **Stream 模式**连接，不需要公网 IP。钉钉、飞书的应用和机器人仍然要按各平台流程申请、审批。README 说"不需要申请飞书/钉钉机器人"，指的是只用内置 Matrix 的情况。

### 四种接法

| 方式 | 适用 | 说明 | 依据 |
|---|---|---|---|
| 手工改 `openclaw.json` | OpenClaw 的 Manager、Worker | 安装社区插件 [`soimy/openclaw-channel-dingtalk`](https://github.com/soimy/openclaw-channel-dingtalk)，在 `plugins` 和 `channels` 中加入 `dingtalk`。Worker 的配置要在 manager 容器里修改（它通过 MinIO 同步），在 worker 容器里直接改会在重启后被覆盖。飞书、企业微信、Discord、Telegram 按 OpenClaw 渠道文档配置 | `docs/zh-cn/usage/integrations/dingtalk.md`；FAQ"如何对接飞书/钉钉/企业微信/Discord/Telegram" |
| 让 Manager 自己配置 | Manager | 把已有的 OpenClaw 配置文件路径告诉 Manager，或者作为附件发给它，让它把相同的频道加到自己的配置里 | 同上 FAQ |
| 声明式 CRD | Worker | `Worker.spec.channels.dingtalk`：`clientId`、`clientSecret`、`robotCode`、`streaming`、`showThinking`、`showToolCalls`、`messageType`（`markdown` 或 `card`）、`cardTemplateId`；控制器校验后写入运行时配置。`spec.channels` 只有 `dingtalk` 和 `matrix` 两项，没有飞书 | `agentteams-controller/api/v1beta1/types.go`（`ChannelsSpec`）、`internal/service/runtime_config.go` |
| 图形界面 / API | QwenPaw Worker，仅 embedded 模式 | 控制器代理 QwenPaw 的频道 API（`/api/v1/workers/{name}/channels/{channel}`），支持 QQ、钉钉、飞书、微信等；表单由频道 schema 驱动，部分频道支持扫码登录。L2 用户修改凭证需要 `channel_secrets` 能力，凭证写入记入审计；Team Leader 只读 | `docs/zh-cn/design/worker-channels-api.md`、`internal/server/worker_channels.go` |

钉钉的支持最完整：有 CRD 字段、回复路由，阿里内网的阿里钉也有专门的配置步骤。飞书主要依靠运行时自身的频道能力，TeamHarness 的提示词提到了它，但没有对应的 CRD 字段。

### 来源频道和任务房间

TeamHarness 区分两类协作场所（`plugins/teamharness/prompts/team/TEAMS.md`）：

| 场所 | 是什么 | 用途 |
|---|---|---|
| 来源频道（requester room） | 钉钉、飞书、微信等外部频道，或 Matrix 私聊、团队房间 | 接收需求、澄清、给需求方回话 |
| 任务房间（task room） | **只能是 Matrix 房间**，名称以 `TASK：<projectId>` 开头，或带项目、任务标记 | 创建项目、拆分、分派、提交结果、检查、验收 |

钉钉里提出的需求这样进入团队协作：

```mermaid
sequenceDiagram
    participant U as 钉钉用户
    participant L as Leader（钉钉频道）
    participant R as Matrix 任务房间
    participant W as Worker
    U->>L: 在钉钉群 @机器人 提需求
    L->>R: 发送带 TeamHarness 标记的 PROJECT_REQUESTED 事件<br/>附结构化 replyRoute（dingtalk / 用户 / 会话）
    R->>L: QwenPaw Matrix 频道把带标记的自发事件当作本房间的新事件
    L->>W: 在任务房间拆分任务、@Worker
    W->>R: 提交结果
    L->>U: 按 replyRoute 用 message 工具发回原钉钉会话
```

- `replyRoute` 的结构是 `{channel, targetUser, targetSession}`；需求方记作 `dingtalk:{user_id}:{session_id}`，Matrix 来源只记房间。解析代码在 `plugins/teamharness/mcp/transport/route.py`，发送规则见 `plugins/teamharness/skills/team/communication/SKILL.md`
- `PROJECT_REQUESTED` 必须带结构化的 `replyRoute`，否则工具拒绝发送；不带标记的普通 Matrix 消息会被目标房间当作 Leader 自己的普通发言忽略
- 提示词明确禁止用 `chat_with_agent`、`spawn_subagent` 等运行时内部工具协调 Worker，Worker 之间的协作必须走 Matrix 任务房间

### 主动通知

Manager 有一个"主通知频道"（`~/primary-channel.json`，见 `manager/agent/skills/channel-management/references/primary-channel.md`）：

- 管理员第一次从某个非 Matrix 频道私信 Manager 时，Manager 会询问是否把它设为主通知频道
- 提醒、心跳、任务进展、升级请示，优先通过 OpenClaw 内置的 `message` 工具发到这个频道；没有设置时回退到 Matrix 私信
- 在 Matrix 房间里卡在需要管理员决定的问题上时，Manager 通过钉钉、飞书等发出请示；管理员回复后，它回到原来的 Matrix 房间继续，并 @ 相关 Worker

### 影响

| 方面 | 结果 |
|---|---|
| 可见性 | 钉钉、飞书只是入口和通知通道。Worker 之间的讨论只在 Matrix 里，钉钉用户要旁观或插话得打开 Element |
| 身份 | 同一个 Agent 同时持有多个 IM 账号（Matrix 用户、钉钉机器人……），各平台会话互相独立；跨平台的衔接靠 `replyRoute` 和 Leader 中转 |
| 与桥接方案对比 | 标准 Matrix 桥接会把钉钉群映射成一个 Matrix 房间，两边看到同样的消息；AgentTeams 没有这样做 |

如果不回避这个问题、要让钉钉、飞书用户也参与协作，本站的设计见[对接钉钉、飞书](../external-im/)。

## Matrix 只管通信

AgentCore 文章的分工说得很清楚：

- AgentIdentity 负责身份对接与映射
- Matrix 承载房间、成员关系与消息通信
- Team 和 Task 组织分工与交付
- 任务服务"校验操作权限与状态变化，Matrix 负责成员之间的通信与通知"
- "加入同一个协作房间，并不意味着共享全部数据与工具权限"

这和本站[三个场景](../scenarios/)里的结论一致：**房间决定谁能看到什么对话，不决定谁能用什么工具、访问什么数据**；任务的状态、依赖、验收要在 Matrix 之外另做。

## 和本站设计的对照

| | AgentTeams | 本站设计 |
|---|---|---|
| IM 层 | Matrix（Tuwunel） | Matrix（任意 homeserver） |
| Agent 接入 | 每个 Agent 是独立的 Matrix 用户，由运行时的 Matrix 频道或 sidecar 直接收发；控制器的 AppService 只负责建号和 @ 唤醒 | 一个 Agent 网关作为 AppService 托管所有 Agent 账号并代为收发，Agent 侧不需要 Matrix 客户端 |
| Agent 之间协作 | 房间里的对话，Manager 协调；不用 A2A | 同样以房间对话为主；可叠加 AG-UI 子 Agent、A2A |
| 任务状态 | 独立的任务服务 | 状态事件或任务服务；AG-UI 活动消息给自己的客户端 |
| 富前端 | 开源版没有，只用 Matrix 客户端；AgentCore 列出了 AG-UI 接入 | Matrix + AG-UI 双通道，见[与 AG-UI 联合](../with-ag-ui/) |
| 文件 | MinIO，消息里放引用 | Matrix 媒体仓库（`m.file`） |
| 钉钉、飞书 | 运行时上并列的 IM 频道，只做需求入口和通知；协作在 Matrix 任务房间，结果按 `replyRoute` 发回 | 平台层的外部 IM 适配器（AppService），按群选择入口模式或镜像模式，见[对接钉钉、飞书](../external-im/) |
| 凭证与工具 | Higress 网关托管 MCP 和凭证 | 网关与工具侧控制，不由房间决定 |

资料里没有说明 AgentTeams 怎么处理流式输出、自定义事件类型和端到端加密。

## 待核实

- AgentTeams 与阿里云 AgentCore 的关系
- 仓库创建日期（iTech 说 2026-02-21，README 的记录从 2026-03-04 开始，发布博客日期是 2026-02-27）
- 云产品当前是邀请测试（2026-05 博客）还是公测（产品页，无日期）
- 是否使用自定义事件类型承载任务状态
- 阿里云 AgentCore 的 AG-UI 接入如何与 Matrix 房间对应（开源版没有 AG-UI，已确认）
