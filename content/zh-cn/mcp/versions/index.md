---
title: "MCP 版本与治理"
linkTitle: "版本与治理"
weight: 85
date: 2026-12-04
description: >
  版本历史，2026-07-28 的破坏性变更，旧版的 initialize 握手，废弃策略，发布周期，维护者结构，AAIF，SDK 分级
---

> 版本内容取自各版本的 `changelog.mdx`；治理取自 `docs/community/` 和 `MAINTAINERS.md`（2026-12-01 更新）；事件日期取自官方博客。2026-12-04 核实。

## 版本号规则

规范版本号是一个日期，格式 `YYYY-MM-DD`，表示**最后一次做出不兼容变更的日期**。只要改动保持向后兼容，版本号就不变。

一个版本有三种状态：Draft（草案，未就绪）、Current（当前版本，可以继续接收兼容的修改）、Final（已定稿，不再修改）。2026-12-04 的 Current 是 `2026-07-28`。

## 时间线

```mermaid
timeline
    2024-11-25 : Anthropic 发布 MCP，规范版本 2024-11-05
    2025-03-26 : OAuth 授权框架、Streamable HTTP、工具注解
    2025-06-18 : 结构化输出、Elicitation、Server 成为 OAuth 资源服务器
    2025-07-31 : 发布新的治理模型
    2025-09-08 : MCP Registry 预览版上线
    2025-11-25 : 一周年版本：URL Elicitation、Tasks（实验）、CIMD、图标
    2025-12-09 : 捐给 Linux Foundation 下的 AAIF
    2026-01-26 : 第一个官方扩展 MCP Apps 发布
    2026-07-28 : 无状态核心、MRTR、扩展框架、废弃策略
```

| 版本 | 主要变化 |
|---|---|
| `2024-11-05` | 首个版本：工具、资源、提示词、Sampling、Roots；stdio 和 HTTP+SSE 两种传输；`initialize` 握手 |
| `2025-03-26` | 基于 OAuth 2.1 的授权框架；**Streamable HTTP** 替代 HTTP+SSE；JSON-RPC 批处理；**工具注解**（只读、破坏性等）；音频内容 |
| `2025-06-18` | 去掉批处理；**结构化工具输出**（`outputSchema`、`structuredContent`）；MCP Server 归类为 OAuth 资源服务器（RFC 9728），Client 必须实现 RFC 8707；**Elicitation**；工具结果里的**资源链接**；HTTP 下必须带 `MCP-Protocol-Version` 头；`title` 字段 |
| `2025-11-25` | 支持 OpenID Connect Discovery；**图标**；`WWW-Authenticate` 增量 scope 授权；工具名规范；**URL 模式 Elicitation**；Sampling 支持工具调用；**CIMD** 成为推荐的客户端注册方式；**Tasks**（实验）；JSON Schema 默认 2020-12 |
| **`2026-07-28`** | 见下文 |

## `2026-07-28` 改了什么

官方博客的说法：MCP 从"双向有状态协议"变成"请求响应式的无状态协议"，这是开发者呼声最高的改动之一，为了让 Server 更可靠、更好扩展。

### 主要变更（多为破坏性）

| 变更 | 以前 | 现在 | SEP |
|---|---|---|---|
| 握手 | `initialize` / `notifications/initialized` 协商版本和能力 | 去掉；每个请求的 `_meta` 带版本、能力、客户端信息 | 2575 |
| 发现 | 握手的响应里 | 新增 `server/discover`，Server 必须实现 | 2575 |
| 会话 | Streamable HTTP 的 `Mcp-Session-Id` | 去掉；需要状态用显式句柄 | 2567 |
| Server 发请求 | Server 在流上发 `elicitation/create` 等 | **MRTR**：Server 返回 `InputRequiredResult`，Client 重发 | 2322 |
| 结果类型 | 无 | 所有结果必须带 `resultType` | 2322 |
| 订阅 | `resources/subscribe`、HTTP GET 流 | `subscriptions/listen` 一个长请求 | 2575 |
| 续传 | `Last-Event-ID` | 去掉；流断了就用新 ID 重发 | 2575 |
| 其他方法 | `ping`、`logging/setLevel`、`notifications/roots/list_changed` | 去掉 | 2575 |
| Tasks | 核心规范的实验功能 | 移到官方扩展，并重新设计 | 2663 |

### 次要变更

- 能力里新增 `extensions` 字段，扩展正式成为规范的一部分
- `_meta` 里保留 `traceparent`、`tracestate`、`baggage` 给 OpenTelemetry
- `tools/list` 应该按确定的顺序返回
- Streamable HTTP 必须带 `Mcp-Method`、`Mcp-Name` 头；新增 `x-mcp-header` 把工具参数放进头
- 列表和读取结果必须带 `ttlMs` 和 `cacheScope`
- 资源不存在的错误码从 `-32002` 改为 `-32602`
- 授权：校验 `iss`（RFC 9207）；动态注册必须指定 `application_type`；客户端凭证和授权服务器绑定
- `inputSchema`、`outputSchema` 允许任意 JSON Schema 2020-12 关键字，`structuredContent` 允许任意 JSON 值
- 去掉 `notifications/elicitation/complete` 和 `elicitationId`
- 错误码分配政策：`-32020` 到 `-32099` 保留给规范

### 废弃

| 功能 | 废弃于 | 替代 | 最早删除 |
|---|---|---|---|
| Roots | `2026-07-28` | 工具参数、资源 URI、Server 配置 | 2027-07-28 及以后的第一个版本 |
| Sampling | `2026-07-28` | 直接调用 LLM 提供商的 API | 同上 |
| Logging | `2026-07-28` | stdio 写 `stderr`；OpenTelemetry | 同上 |
| 动态客户端注册（DCR） | `2026-07-28` | Client ID Metadata Documents | 同上 |
| `includeContext` 的 `thisServer`、`allServers` | `2025-11-25` | 不填或用 `none` | 随 Sampling 一起 |
| HTTP+SSE 传输 | `2025-03-26` | Streamable HTTP | SEP-2596 定稿后三个月 |

**读资料时的判断方法**：看到 `initialize`、`Mcp-Session-Id`、Server 发 `sampling/createMessage` 请求、`resources/subscribe`、`ping`，就是 `2025-11-25` 或更早的写法。

### SDK 和迁移

TypeScript、Python、Go、C# 四个 SDK 在发布当天跟进，附有破坏性变更的迁移说明。发布前约一个半月，Tier 1 SDK 先发了支持冻结规范的 beta 版。

## 旧版的握手（`2025-11-25` 及以前）

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: initialize（protocolVersion、capabilities、clientInfo）
    Server-->>Client: protocolVersion、capabilities、serverInfo、instructions
    Client--)Server: notifications/initialized
    Note over Client,Server: 会话建立，之后的请求依赖这次协商的结果
    Client->>Server: tools/list、tools/call ...
    Server->>Client: sampling/createMessage（Server 主动发请求）
    Client-->>Server: 结果
    Note over Client,Server: HTTP 下会话由 Mcp-Session-Id 标识
```

版本协商只在握手时做一次：Client 提出它支持的最新版本，Server 支持就用，不支持就回一个它支持的版本，Client 不接受就断开。能力也只在握手时交换一次。

新旧两代怎么互通见[传输：和旧版本互通](../transports/#和旧版本互通)。

## 规范的演进流程

### SEP

规范的修改要通过 **SEP**（Specification Enhancement Proposal）提出。`2026-07-28` 起，SEP 是仓库 `seps/` 目录下的 Markdown 文件，编号取自 PR 号，需要一位维护者做"赞助人"（sponsor），状态用 PR 标签管理。类型有 Standards Track（改核心）、Extensions Track（扩展）等。

### 功能生命周期和废弃策略

`2026-07-28` 首次正式采用（SEP-2596）：

| 状态 | 含义 | 实现方怎么做 |
|---|---|---|
| Active | 当前规范的一部分 | 按规范实现 |
| Deprecated | 仍在规范里，但计划删除，有迁移路径 | 新实现不要用；现有实现在最早删除日期前迁移 |
| Removed | 已从草案删除，下一版不再有 | 不要依赖 |

废弃窗口**至少 12 个月**。最早删除日期只表示"可以删了"，实际删不删由核心维护者在准备发布时决定。Tier 1 SDK 有义务把废弃信息暴露给开发者。

### 发布周期

规范**每六个月发布一次**，通常在三月和九月的最后一个星期二。每个版本有八个月的周期：

| 距发布 | 里程碑 |
|---|---|
| 8 个月 | 开始规划，核心维护者提出路线图 |
| 6 个月 | 核心维护者开始评审 SEP |
| 2.5 个月 | 软冻结：范围确定，纳入的 SEP 必须已定稿 |
| 1.5 个月 | Tier 1 SDK 发布 beta |
| 1 个月 | 硬冻结：只修关键问题 |
| 0 | 发布规范、发布说明、迁移指南和 SDK 就绪情况 |

`MAINTAINERS.md` 里已经列出下一个版本 **2027-03-30** 的发布经理。

### 路线图（2026-08-22 更新）

五个优先方向：

1. **Agent 消息原语**：服务端主动的事件（Webhook、频道），让 Tasks 成熟并入核心，梳理 Tasks、订阅、进度怎么配合
2. **HTTP 原生的传输统一**：本地 Server 也走 Streamable HTTP 风格，统一成一种传输
3. **Agent 身份与企业安全**：DPoP（RFC 9449）、Workload Identity Federation、ID-JAG、令牌交换，参与 IETF OAuth 和 WIMSE 工作组
4. **改进原语**：统一工具结果的格式（现在同一份输出可以有多种形式，Server 不知道 Client 会把哪种给模型）；**渐进式发现**，避免一个有一百个工具的 Server 在用户提问前就占满上下文
5. **SDK 开发体验**：易用性和规范一致性

## 治理

### 托管

| 项 | 内容 |
|---|---|
| 发起 | Anthropic，2024-11-25 |
| 治理模型 | 2025-07-31 发布 |
| 托管 | 2025-12-09 捐给 **Agentic AI Foundation（AAIF）**，Linux Foundation 下的定向基金，由 Anthropic、Block、OpenAI 共同创立，Google、Microsoft、AWS、Cloudflare、Bloomberg 支持。创始项目还有 Block 的 goose 和 OpenAI 的 AGENTS.md |
| 分工 | AAIF 理事会管战略投资、预算、成员和新项目审批；**技术方向和日常运作由 MCP 自己的维护者决定**，基金会不干预 |
| 许可 | 代码和规范 Apache 2.0；文档（规范除外）CC BY 4.0 |

AAIF 的整体情况见[治理归属](../../overview/governance/)。

### 维护者结构

| 角色 | 职责 |
|---|---|
| **Lead Maintainers**（BDFL） | 最终决定权，可以否决任何决定；任免核心维护者 |
| **Core Maintainers** | 规范和项目的整体方向；以多数票否决维护者的决定，解决争议，任免维护者 |
| **Maintainers** | 各自负责 SDK、文档、工作组等，独立决策 |

三者合称 **MCP Steering Group**。核心维护者每两周开会表决提案，每三到六个月争取线下见面一次。修改治理结构只能由 Lead Maintainer 提出，需三分之二核心维护者同意。

现任（`MAINTAINERS.md`，2026-12-01）：

- Lead Maintainers：David Soria Parra、Den Delimarsky
- Core Maintainers：Caitie McCaffrey、Clare Liguori、Kurtis Van Gent、Nick Cooper、Paul Carleton、Peter Alexander
- 荣誉（Emeritus）：共同发明人 Justin Spahr-Summers 等

协作通过两种小组：**Interest Group** 讨论和明确问题，**Working Group** 产出 SEP 和实现（如 Server Card、Skills over MCP、Triggers & Events、Agents 工作组）。

## SDK

| 分级 | SDK |
|---|---|
| **Tier 1**（完整支持） | TypeScript、Python、C#、Go、Rust、Ruby |
| **Tier 2**（承诺完整支持） | Java |
| **Tier 3**（实验或部分实现） | Swift、PHP、Kotlin |

- Tier 1 必须实现所有非实验功能，包括 Sampling、Elicitation 这类可选能力；扩展（如 Tasks、MCP Apps）不要求
- 分级靠一致性测试：Tier 1 任何一项一致性测试失败就降到 Tier 2；失败超过 20% 降到 Tier 3
- 各 SDK 自己决定什么时候支持新规范版本，用之前查一下

规模：2025-12 官方称每月 SDK 下载量超过 9700 万、活跃 Server 一万个；2026-07 称 Tier 1 SDK 每月下载接近五亿，TypeScript 和 Python SDK 累计下载都超过 10 亿。

官方工具还有 **MCP Inspector**（调试 Server 的可视化工具）和一致性测试套件。
