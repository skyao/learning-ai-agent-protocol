---
title: "阿里 AgentTeams 案例"
linkTitle: "AgentTeams 案例"
weight: 60
date: 2026-12-03
description: >
  阿里 AgentScope 团队开源的多 Agent 协作系统：人和 Agent 在 Matrix 房间里协作，任务、权限、凭证、文件放在 Matrix 之外
---

> 依据：[agentscope-ai/AgentTeams](https://github.com/agentscope-ai/AgentTeams) README 与发布记录、[阿里云 AgentTeams 产品页](https://www.aliyun.com/product/agentteams)、[What Does Alibaba Cloud's Agent Infra Look Like](https://www.alibabacloud.com/blog/what-does-alibaba-clouds-agent-infra-look-like_603177)（2026-05-26）、[AgentTeams 深度解析](https://www.cnblogs.com/itech/p/23206961)（博客园 iTech，2026-10-06）、[阿里云 AgentCore 多 Agent 协作架构及实践](https://www.cnblogs.com/alisystemsoftware/p/23577216)（阿里云云原生，2026-11-06），2026-12 查阅；另在仓库源码（提交 `74de68f`，2026-12-02）中检索了 AG-UI、A2A 的使用情况，并阅读了仓库内的设计文档和发布博客。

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
| 加入 | 发布记录提到 Leader 和 Worker 在收到邀请后显式加入团队房间；接入方式用了 Matrix AppService 和人类用户的 SSO |
| 任务模型（AgentCore 文章） | Task：整体任务（目标、团队、验收要求）；SubTask：分工（谁做什么、依赖、状态）；Result：交付（产物、版本、评审意见） |
| 凭证 | Worker 只拿 consumer token，真实的 API Key、GitHub PAT 留在网关 |
| 文件 | MinIO 共享文件系统，Matrix 消息里只放引用 |
| 外部 IM | 内置 Matrix 省掉了钉钉、飞书的接入成本；同时也能通过关联 Leader Agent 的机器人从钉钉、飞书、企业微信访问 |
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
| 不用自己做 IM 和客户端，省掉钉钉、飞书的接入和审批 | 现成的 homeserver（Tuwunel）和客户端（Element、FluffyChat） |
| 开放、可自托管、可联邦 | 开放协议，联邦 |
| 不同运行时的 Agent 在一起协作 | 房间不关心成员是什么实现 |
| 共享上下文、按需唤醒 | 群聊上下文 + 只响应 @ |

同时它也清楚 Matrix 的边界：文件放 MinIO，凭证放 Higress 网关，任务状态放任务服务，见下一节。

iTech 文章的分析与此一致：IM 天然提供可见性、人工介入和现成的客户端生态。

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
| Agent 接入 | AppService | AppService（Agent 网关） |
| Agent 之间协作 | 房间里的对话，Manager 协调；不用 A2A | 同样以房间对话为主；可叠加 AG-UI 子 Agent、A2A |
| 任务状态 | 独立的任务服务 | 状态事件或任务服务；AG-UI 活动消息给自己的客户端 |
| 富前端 | 开源版没有，只用 Matrix 客户端；AgentCore 列出了 AG-UI 接入 | Matrix + AG-UI 双通道，见[与 AG-UI 联合](../with-ag-ui/) |
| 文件 | MinIO，消息里放引用 | Matrix 媒体仓库（`m.file`） |
| 凭证与工具 | Higress 网关托管 MCP 和凭证 | 网关与工具侧控制，不由房间决定 |

资料里没有说明 AgentTeams 怎么处理流式输出、自定义事件类型和端到端加密。

## 待核实

- AgentTeams 与阿里云 AgentCore 的关系
- 仓库创建日期（iTech 说 2026-02-21，README 的记录从 2026-03-04 开始，发布博客日期是 2026-02-27）
- 云产品当前是邀请测试（2026-05 博客）还是公测（产品页，无日期）
- 是否使用自定义事件类型承载任务状态
- 阿里云 AgentCore 的 AG-UI 接入如何与 Matrix 房间对应（开源版没有 AG-UI，已确认）
