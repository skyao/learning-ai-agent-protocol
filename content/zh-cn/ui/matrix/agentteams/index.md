---
title: "阿里 AgentTeams 案例"
linkTitle: "AgentTeams 案例"
weight: 60
date: 2026-12-03
description: >
  阿里 AgentScope 团队开源的多 Agent 协作系统：人和 Agent 在 Matrix 房间里协作，任务、权限、凭证、文件放在 Matrix 之外
---

> 依据：[agentscope-ai/AgentTeams](https://github.com/agentscope-ai/AgentTeams) README 与发布记录、[阿里云 AgentTeams 产品页](https://www.aliyun.com/product/agentteams)、[What Does Alibaba Cloud's Agent Infra Look Like](https://www.alibabacloud.com/blog/what-does-alibaba-clouds-agent-infra-look-like_603177)（2026-05-26）、[AgentTeams 深度解析](https://www.cnblogs.com/itech/p/23206961)（博客园 iTech，2026-10-06）、[阿里云 AgentCore 多 Agent 协作架构及实践](https://www.cnblogs.com/alisystemsoftware/p/23577216)（阿里云云原生，2026-11-06），2026-12 查阅；另在仓库源码（提交 `74de68f`，2026-12-02）中检索了 AG-UI、A2A 的使用情况。

## 是什么

| 项 | 内容 |
|---|---|
| 名称 | AgentTeams |
| 出品 | AgentScope 团队（`agentscope-ai`，阿里） |
| 开源 | [agentscope-ai/AgentTeams](https://github.com/agentscope-ai/AgentTeams)，Apache-2.0 |
| 定位 | "An open-source Collaborative Multi-Agent OS for transparent, human-in-the-loop task coordination via Matrix rooms" |
| 时间 | 2026-03 开源；截至 2026-11-30 最新版本 v1.2.9 |
| 云产品 | 阿里云"多智能体治理与协作平台 AgentTeams"，公测 |
| 实现语言 | Go（据 iTech 文章，未在仓库页面确认） |

阿里云博客说 AgentTeams 的管理层基于开源项目 HiClaw 实现。另外，阿里云 AgentCore 的协作功能和 AgentTeams 的设计高度一致（Matrix 房间、Leader/Worker、Team/Task），但没有资料说明两者是同一个产品。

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

## 为什么选 Matrix

README 给出的理由：

- **零配置 IM**："Built-in Matrix server means no bot applications, no API approvals, no waiting"
- **私有、不锁定**："Matrix is a decentralized, open protocol... No vendor lock-in, no data harvesting"
- **默认人在回路**："Every Matrix room includes you... Jump in anytime. No black boxes"

iTech 文章还引用了一句"No hidden agent-to-agent calls"，并分析 IM 天然提供了可见性、人工介入和现成的客户端生态。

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

- AgentTeams 与阿里云 AgentCore 的关系；HiClaw 是否就是它开源时用的旧名
- 实现语言；仓库创建日期（iTech 说 2026-02-21，README 的记录从 2026-03-04 开始）
- 云产品当前是邀请测试（2026-05 博客）还是公测（产品页，无日期）
- 是否使用自定义事件类型承载任务状态
- 阿里云 AgentCore 的 AG-UI 接入如何与 Matrix 房间对应（开源版没有 AG-UI，已确认）
