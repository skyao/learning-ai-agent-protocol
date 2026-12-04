---
title: "MCP 扩展"
linkTitle: "扩展"
weight: 80
date: 2026-12-04
description: >
  扩展的标识、协商、生命周期（Experimental、Beta、Stable）；官方扩展 MCP Apps、Tasks、Skills、Events、Server Cards 和认证扩展
---

## 是什么

扩展是核心规范之外的**可选**功能，适合三类东西：模块化的（如某种认证方式）、特定领域的、实验性的（先孵化，成熟后可能并入核心）。

扩展在 `2026-07-28` 才正式写进规范。在此之前很多 SDK 已经在 `initialize` 握手里用 `capabilities.extensions` 协商扩展，只是没进 Schema。

## 标识和协商

扩展标识的格式是 `{厂商前缀}/{扩展名}`，规则和 [`_meta` 键名](../architecture/#_meta-的键名规则)一样，但前缀必须有：

- 官方扩展：`io.modelcontextprotocol/`，如 `io.modelcontextprotocol/tasks`
- 第三方扩展：用自己拥有的域名反写，如 `com.example/my-extension`

两端都在能力的 `extensions` 字段里声明，值是这个扩展的设置对象（空对象表示支持、没有额外设置）：

```json
// Client：每个请求的 _meta 里
{"io.modelcontextprotocol/clientCapabilities": {
  "extensions": {"io.modelcontextprotocol/ui": {"mimeTypes": ["text/html;profile=mcp-app"]}}
}}

// Server：server/discover 的结果里
{"capabilities": {"tools": {}, "extensions": {"io.modelcontextprotocol/tasks": {}}}}
```

**扩展默认全部关闭**，两端都声明才启用。一方支持、另一方不支持时，支持的一方要么回到核心协议的行为，要么（扩展是必需的）报错拒绝。比如带 UI 的工具，对不支持 MCP Apps 的 Client 也要返回有意义的文本结果。

## 生命周期

| 阶段 | 允许的改动 | 谁批准改动 | 怎么进入 | 实现方能指望什么 |
|---|---|---|---|---|
| **Experimental** | 随时任意改，不通知 | 扩展维护者 | 扩展维护者加入，或建一个 `experimental-ext-` 仓库 | 什么都不能指望 |
| **Beta** | 任意改，但破坏性变更应该很少 | 扩展维护者 | 一份 Extensions Track SEP | 欢迎实际使用，破坏性变更有记录 |
| **Stable** | 只能随核心协议的新版本改 | 扩展维护者 | 第二份 Extensions Track SEP | 在一个协议版本内行为固定 |

```mermaid
flowchart LR
    E["Experimental"] --> B["Beta"]
    B --> S["Stable"]
    B -->|"Standards Track SEP"| C["并入核心规范"]
    S -->|"Standards Track SEP"| C
```

- 必须经过 Beta，除非核心维护者投票豁免
- 进入 Beta 前，至少要在一个官方 SDK 里有参考实现
- 进入 Stable 需要两个独立的、能互通的实现（一个 Client 端、一个 Server 端）和一致性测试场景
- 阶段变化，标识不变。破坏性变更通常也不换标识，只有新旧行为必须在同一个协议版本里共存时才换（如加 `-v2`）
- Experimental 和 Beta 的破坏性变更应该在设置对象里递增 `revision` 字符串，对方不认识这个 revision 就不应该启用
- 扩展并入核心后，对声明新版本的请求，这个功能就是核心行为；对旧版本，仍按扩展的最后一版

官方扩展放在 GitHub 组织 `modelcontextprotocol` 下以 `ext-` 开头的仓库里，按阶段分目录 `specification/experimental/`、`beta/`、`stable/`，退役或并入核心的移到 `archived/`。

## 官方扩展一览

| 扩展 | 标识 | 阶段 | 做什么 |
|---|---|---|---|
| [MCP Apps](#mcp-apps) | `io.modelcontextprotocol/ui` | Stable | Server 提供交互式 HTML 界面，嵌在对话里显示 |
| [Tasks](#tasks) | `io.modelcontextprotocol/tasks` | Beta，目标是并入核心 | 长时间运行的操作：轮询、中途输入、持久的句柄 |
| [Skills over MCP](#skills-over-mcp) | `io.modelcontextprotocol/skills` | Beta | 通过 MCP 发现和读取 Agent Skills |
| [Events](#events) | `io.modelcontextprotocol/events` | Beta | 订阅上游系统的事件，轮询、推送或 Webhook 接收 |
| [Server Cards](#server-cards) | `io.modelcontextprotocol/server-card` | Beta | 连接之前通过 HTTP 发现 Server 的元数据 |
| [OAuth Client Credentials](#认证扩展) | `io.modelcontextprotocol/oauth-client-credentials` | Stable | 机器对机器认证 |
| [Enterprise-Managed Authorization](#认证扩展) | `io.modelcontextprotocol/enterprise-managed-authorization` | Stable | 通过企业 IdP 集中控制访问 |

阶段取自 2026-12-04 的官方扩展总览页。

## MCP Apps

让 Server 给工具配一个**可交互的 HTML 界面**（图表、表单、视频播放器），Host 把它嵌在对话里显示，界面和 Host 之间通过 postMessage 通信，还能回头调用 Server 的工具。2025-11 提出，2026-01 发布，是第一个官方扩展。

本站有专门的一章：[MCP Apps](../../ui/mcp-apps/)。

## Tasks

`2025-11-25` 里 Tasks 是核心规范的实验功能，`2026-07-28` 移出核心、重新设计成扩展。

解决的问题：有些操作要几分钟甚至几小时（CI、批处理、人工审批），一直开着连接等不现实。Tasks 让 Server **返回一个持久的任务句柄**，Client 轮询拿结果。

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: tools/call（声明了 tasks 扩展）
    Server-->>Client: CreateTaskResult（resultType: "task"，taskId，status: working）
    loop 轮询
        Client->>Server: tasks/get（taskId）
        Server-->>Client: status: working
    end
    Client->>Server: tasks/get
    Server-->>Client: status: input_required + inputRequests
    Client->>Server: tasks/update（taskId，inputResponses）
    Server-->>Client: 确认
    Client->>Server: tasks/get
    Server-->>Client: status: completed + result
```

| 状态 | 含义 |
|---|---|
| `working` | 进行中 |
| `input_required` | 需要 Client 输入，见 `inputRequests` |
| `completed` | 完成，`result` 是原请求同步执行时本该返回的结果 |
| `failed` | 失败，`error` 是 JSON-RPC 错误 |
| `cancelled` | 已取消 |

后三个是终态。

要点：

- **由 Server 决定**是否创建任务。Client 只要在能力里声明一次，就要准备好接收普通结果或 `CreateTaskResult` 两种形状，不需要每个请求单独打开
- `CreateTaskResult` 带 `taskId`、初始状态、`ttlMs`、`pollIntervalMs`。Server 必须先把任务持久化再返回
- 任务中途要输入时，不再是 Server 发请求，而是状态变为 `input_required`，Client 用 `tasks/update` 提交
- `tasks/cancel` 是协作式的：Server 确认收到，但不保证停止，任务仍可能以别的终态结束
- 可以用 `subscriptions/listen` 订阅 `notifications/tasks`，每条通知带完整的任务状态，省掉轮询
- Client 应该持久保存 taskId，崩溃重启后继续轮询

和 `2025-11-25` 版的区别：去掉了阻塞的 `tasks/result`，改为 `tasks/get` 轮询；新增 `tasks/update`；去掉 `tasks/list`；Server 可以不经 Client 逐个请求同意就返回任务。

和 A2A 的 Task 对比：A2A 的核心就是有状态任务，还有多轮对话（contextId）、产物（Artifact）、推送通知；MCP 的 Tasks 只是把"一次工具调用"变成可轮询的异步操作，结果仍是原请求的结果。见 [A2A 任务生命周期](../../a2a/tasks/)。

## Skills over MCP

让 Server 分发 [Agent Skills](../../skills/)：一个 Skill 是一个目录，有 `SKILL.md` 和可选的辅助文件。这样流程说明和它所描述的服务放在一起，由服务方维护。

- Server 必须同时声明 `resources` 能力和这个扩展，并实现 `skills/list`、`skills/get`
- `skills/list` 返回每个 Skill 的 `SKILL.md` URI（如 `skill://code-review/SKILL.md`）、frontmatter（`name`、`description`）和文件清单（带 `sha256` 摘要和大小）
- 文件内容通过普通的 `resources/read` 读取；设置 `directoryRead: true` 时还支持 `resources/directory/read`
- 读 `SKILL.md` **不等于**启用 Skill。Host 要走自己的加载流程：校验内容、必要时让用户批准，再放进模型上下文

## Events

MCP 是"有人问才答"的。但 Agent 越来越需要对"没人问的时候发生的事"做反应：新邮件、仓库推送、线上事故。

为什么现有通知不够：`list_changed`、`resources/updated` 没有参数也没有负载（说不出"服务 X 出现了 P1 事故"）；只能在打开的订阅流上收，断线就收不到；没有游标，断线期间的事件全丢了。

Events 的流程：`events/list` 发现事件类型（每种有 `inputSchema`、`payloadSchema` 和支持的投递方式）→ 带参数订阅 → 每个事件带 `eventId`、`name`、`timestamp`、`data`、`cursor` → Client 保存游标，断线后带游标恢复，Server 无法从该位置继续时返回 `truncated: true`。

| 投递方式 | 方法 | 怎么做 | 适合 |
|---|---|---|---|
| 轮询 | `events/poll` | Client 按 Server 建议的间隔来取，Server 不保存每个 Client 的状态 | 无状态、Serverless 的 Server |
| 推送 | `events/stream` | Client 开一个长请求，Server 用通知推 | 本地 stdio Server、一直在线的 Client |
| Webhook | `events/subscribe` | Client 注册 HTTPS 回调，Server POST 签名的事件，订阅有 TTL 要续期 | 远程 Server、无法保持连接的 Client |

## Server Cards

`server/discover` 要先知道连哪里才能调。Server Cards 提供**连接之前**的发现：一份描述 Server 的结构化文档（可用的传输、协议版本、连接指引），通过 HTTP 的 well-known 位置发布，用于 IDE 自动配置、爬取域名建立索引。由 Server Card 工作组维护，详细格式在独立仓库里。

和 A2A 的 Agent Card 思路相同。

## 认证扩展

放在 `ext-auth` 仓库，都已 Stable：

| 扩展 | 场景 |
|---|---|
| **OAuth Client Credentials** | 没有人参与：后台服务、守护进程、CI/CD、服务间集成。用 OAuth 2.0 client credentials 流程 |
| **Enterprise-Managed Authorization**（EMA） | 企业员工通过公司的 IdP 访问 MCP Server，组织统一执行访问策略，不用每个 Server 单独授权。基于 ID-JAG（Identity Assertion JWT Authorization Grant） |

普通的"用户交互式授权"用核心规范即可，见[授权与安全](../authorization/)。

## 实验中的扩展

在 `experimental-ext-` 仓库里，可能变化或消失：

| 仓库 | 内容 |
|---|---|
| `experimental-ext-interceptors` | 拦截、校验、改写工具调用和资源读取等操作 |
| `experimental-ext-variants` | 一个 Server 暴露自己的几个变体，供 Client 选择 |
| `experimental-ext-tool-annotations` | 新的工具注解草案：动作元数据和信任 |
| `experimental-ext-file-uploads` | 在 Client 和工具之间带外传文件 |
| `experimental-ext-filesystems` | 资源的列目录、搜索、写入等操作 |

## 支持情况

官方维护一张社区更新的 Client 支持矩阵（2026-12-04 的版本，节选）：

| Client | MCP Apps | Skills | Tasks | 其他 |
|---|---|---|---|---|
| Claude（网页版） | ✓ | ✓ | ✓ | |
| Claude Desktop | ✓ | | | |
| Claude Code | | ✓ | ✓ | |
| VS Code GitHub Copilot | ✓ | ✓ | | |
| ChatGPT | ✓ | 部分 | | Events（Webhook） |
| Cursor、Goose、Microsoft 365 Copilot | ✓ | | | |
| Glean | ✓ | ✓ | ✓ | Enterprise Auth |

SDK 可以自主决定支持哪些扩展，支持扩展不是协议一致性的要求。
