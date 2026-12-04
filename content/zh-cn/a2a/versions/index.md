---
title: "A2A 版本与治理"
linkTitle: "版本与治理"
weight: 85
date: 2026-12-04
description: >
  版本历史、0.3 到 1.0 的破坏性变更、技术指导委员会、SDK 与工具、采用情况
---

> 版本日期取自仓库 CHANGELOG.md；治理取自 GOVERNANCE.md；采用情况取自 Linux Foundation 的新闻稿。2026-12-04 核实。

## 时间线

```mermaid
timeline
    2025-04-09 : Google 发布 A2A，50 多家合作伙伴
    2025-05 ~ 07 : 0.2.x：gRPC 和 REST 定义、扩展、多传输声明、Card 里必填协议版本
    2025-06-23 : 捐给 Linux Foundation
    2025-07-30 : 0.3.0：Card 签名、mTLS、扩展 Card 方法，well-known 改为 agent-card.json
    2025-08 : IBM 的 Agent Communication Protocol 并入
    2026-03-12 : 1.0.0：第一个稳定版，大量破坏性变更
    2026-04-09 : LF 宣布支持组织超过 150 家
    2026-05-26 : 1.0.1：只修 bug
```

| 版本 | 日期 | 要点 |
|---|---|---|
| 0.1.0、0.2.0 | 2025 年上半年 | 初始规范 |
| 0.2.1 | 2025-05-27 | 认证后扩展 Card 的开关；`referenceTaskIds` |
| 0.2.2 | 2025-06-09 | 对齐 JSON-RPC 2.0（破坏性）；规范加入 gRPC 和 REST 定义；扩展机制；`iconUrl` |
| 0.2.4、0.2.5 | 2025-06-30 | Agent Card 声明多种传输；Card 必填协议版本（破坏性）；一个任务支持多个推送配置（破坏性） |
| 0.2.6 | 2025-07-17 | gRPC JSON 名称调整 |
| 0.3.0 | 2025-07-30 | Well-known 路径改为 `agent-card.json`（破坏性）；获取扩展 Card 的方法；Card 签名；mTLS、OAuth 元数据 URL、技能级认证要求；Transport 枚举 |
| **1.0.0** | **2026-03-12** | 见下文 |
| 1.0.1 | 2026-05-26 | HTTP 绑定推荐 `application/a2a+json`；错误相关修正；TaskStatus 取值修正 |

规范页面同时保留 0.3.0、0.2.6、0.1.0 的旧版本可供查阅。

## 1.0 改了什么

官方 "What's New in v1.0" 把 1.0 归纳为四个主题：协议成熟与标准化、类型安全与清晰、开发者体验、企业级特性。对读旧资料、升级旧代码最有用的是下面这些破坏性变更。

### 方法名

| 0.3 | 1.0 |
|---|---|
| `message/send` | `SendMessage` |
| `message/stream` | `SendStreamingMessage` |
| `tasks/get` | `GetTask` |
| — | `ListTasks`（新增） |
| `tasks/cancel` | `CancelTask` |
| `tasks/resubscribe` | `SubscribeToTask` |
| `tasks/pushNotificationConfig/set`、`get`、`list`、`delete` | `CreateTaskPushNotificationConfig`、`GetTaskPushNotificationConfig`、`ListTaskPushNotificationConfigs`、`DeleteTaskPushNotificationConfig` |
| `agent/getAuthenticatedExtendedCard` | `GetExtendedAgentCard` |

### 数据格式

| 变更 | 0.3 | 1.0 |
|---|---|---|
| 枚举值 | `"completed"`、`"input-required"`、`"user"` | `"TASK_STATE_COMPLETED"`、`"TASK_STATE_INPUT_REQUIRED"`、`"ROLE_USER"` |
| 多态 | `kind` 字段区分类型 | 去掉 `kind`，用 JSON 成员名区分 |
| 文件 Part | `file.mimeType` 等 | `mediaType`、`filename`、`raw` / `url` |
| ID | 复合 ID，如 `tasks/{taskId}/pushNotificationConfigs/{configId}` | 简单 ID，`taskId` 和 `id` 分开 |
| 拼写 | 混用 cancelled / canceled | 统一为美式 `canceled` |
| 状态事件 | `TaskStatusUpdateEvent.final` | 删除 |
| 推送配置 | `TaskPushNotificationConfig` 和 `PushNotificationConfig` 两个类型 | 合并为一个 |
| proto 包名 | 不带前缀 | 加了 LF 前缀，现为 `lf.a2a.v1` |
| REST 路径 | 带 `/v1` | 去掉 `/v1` |

### Agent Card

| 变更 | 说明 |
|---|---|
| 接口声明 | `supportedInterfaces` 数组，每个接口单独声明 `protocolBinding` 和 `protocolVersion` |
| 扩展 Card 开关 | 顶层 `supportsExtendedAgentCard` → `capabilities.extendedAgentCard` |
| OAuth | 删除 Implicit、Password 流程；新增 Device Code；Authorization Code 加 `pkceRequired` |

### 新增

- `ListTasks`：按会话、状态、时间过滤，游标分页
- 多租户：请求里的 `tenant` 字段，REST 路径前缀 `/{tenant}`
- 版本协商：`A2A-Version` 头，不带时按 0.3 处理，SDK 可以同时支持新旧版本
- 规范结构：数据模型、抽象操作、协议绑定三层分离；`a2a.proto` 成为唯一规范性定义
- 错误：完整的错误分类，以及到三种绑定的映射

**读资料时的判断方法**：看到 `message/send`、`"kind": "text"`、`"state": "completed"`、`agent.json`，就是 0.3 或更早的写法。

## 治理

| 项 | 内容 |
|---|---|
| 发起 | Google，2025-04-09 在 Google Developers Blog 发布 |
| 托管 | 2025-06-23 在 Open Source Summit North America 宣布成为 Linux Foundation 项目，GitHub 组织 `a2aproject`；之后成为 Agentic AI Foundation（AAIF）的项目之一，见[治理归属](../../overview/governance/) |
| 许可 | Apache 2.0 |
| 技术决策 | 技术指导委员会（TSC），9 个席位 |

TSC 成员（GOVERNANCE.md）：

| 公司 | 代表 |
|---|---|
| Google | Todd Segal |
| Microsoft | Darrel Miller |
| Cisco | Luca Muscariello |
| AWS | Abhimanyu Siwach |
| Salesforce | Stephen Petschulat |
| ServiceNow | Sugandh Rakha |
| SAP | Sivakumar N. |
| IBM | Stefano Maestri |
| Bloomberg | Vinay Ramesh |

- 启动阶段每家成员组织指派一名有投票权的代表；新组织加入需要 TSC 多数票通过
- 项目启动 18 个月后转入"稳定状态"，组成方式由 TSC 决定
- 会议原则上公开；表决需过半数成员出席
- 2025-08 IBM 加入 TSC 时，LF AI & Data 的博客写的是 Kate Blair 代表 IBM；现在 GOVERNANCE.md 里的 IBM 代表是 Stefano Maestri

## SDK 与工具

| 类别 | 仓库 |
|---|---|
| SDK | `a2a-python`、`a2a-go`、`a2a-java`、`a2a-js`、`a2a-dotnet`、`a2a-rs`（Rust） |
| 规范 | `A2A`（规范、proto、文档站源码） |
| 示例 | `a2a-samples`（含示例扩展） |
| 检查工具 | `a2a-inspector`：验证一个 A2A Agent 是否符合规范 |
| 兼容性测试 | `a2a-tck`（Technology Compatibility Kit） |
| 集成测试 | `a2a-itk`：SDK 之间的集成测试 |

LF 2026-04 的新闻稿说有"5 种生产可用的语言"，官方 SDK 页面列了 6 种（含 Rust）。

## 采用情况

来自 Linux Foundation 2026-04-09 的新闻稿"A2A Protocol Surpasses 150 Organizations"：

- 支持组织超过 150 家（2025-04 发布时 50 多家）；规范仓库超过 2.2 万星
- 云平台：Microsoft 把 A2A 集成进 Azure AI Foundry 和 Copilot Studio；AWS 在 Amazon Bedrock AgentCore Runtime 中支持
- 框架：LangGraph、CrewAI 等
- 支付：AP2（Agent Payments Protocol）作为 A2A 的扩展，新闻稿称有 60 多家组织支持
- 行业：供应链、金融服务、保险、IT 运维已有生产使用

上面的云平台和框架支持是新闻稿的说法，本站没有逐一到各家文档核实。
