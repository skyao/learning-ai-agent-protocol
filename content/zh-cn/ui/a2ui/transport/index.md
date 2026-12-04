---
title: "A2UI 传输与集成"
linkTitle: "传输与集成"
weight: 60
date: 2026-12-04
description: >
  A2UI 的传输要求，在 AG-UI、A2A、MCP 上的绑定，以及与 MCP Apps 的三种组合方式
---

> 资料来源：[A2UI v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)、[A2UI + MCP Apps](https://developers.googleblog.com/en/a2ui-and-mcp-apps/)（2026-06-17）、[A2UI v0.9](https://developers.googleblog.com/a2ui-v0-9-generative-ui/)，2026-12-04 用 [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) 仓库的规范源文件（2026-12-04 的 main 分支）核对。

## 传输无关

A2UI 不规定传输方式，只要求传输层提供：

- 可靠、有序的投递
- 消息分帧：JSONL 换行、WebSocket 帧或 SSE 事件
- 支持 metadata（用于能力声明和数据模型同步）
- 可选的回传通道（渲染器 → Agent）

两种交互形态：

| 形态 | 例子 | 方式 |
|---|---|---|
| 请求—响应 | HTTP POST / REST | Agent 在响应里返回消息；渲染器再 POST 回应 |
| 双向流 | WebSocket、gRPC、SSE | 两个方向异步收发 |

典型的流是 JSONL，一行一条消息，每条都带 `"version"`。

## 传输绑定

| 绑定 | 说明 |
|---|---|
| **AG-UI** | 规范称之为 Agent ↔ 用户交互的**标准传输绑定**；任何 AG-UI Agent 可以通过 AG-UI 中间件驱动 A2UI |
| **A2A** | 通过 A2UI Extension 把 A2UI 映射到 A2A 协议上，远程 Agent 可以把 UI 交给调用方渲染 |
| **MCP** | 通过工具调用、工具输出或资源订阅承载 A2UI |
| SSE + JSON-RPC、WebSocket、REST | 通用传输；REST 不支持流式 |

CopilotKit 提供了 A2UI 模板：`npx copilotkit@latest create my-app --framework a2ui`。

## 与 MCP Apps 的关系

两者是不同的渲染模型：

| | MCP Apps | A2UI |
|---|---|---|
| 形式 | 在沙箱 iframe 中运行一个完整的 Web 应用 | JSON 描述 + 宿主原生组件 |
| 优点 | 创作自由度高，能写复杂的客户端逻辑 | 安全、与宿主风格一致、性能好 |
| 缺点 | 风格割裂，性能和安全封装有门槛 | 受限于目录中的组件，复杂客户端逻辑难做 |

Google 与 MCP Apps 的共同作者一起给出了三种组合方式：

```mermaid
flowchart LR
    subgraph P1["① A2UI over MCP"]
        M1["MCP Server"] -- "resource: application/a2ui+json<br/>a2ui://config-panel" --> H1["Host 原生渲染<br/>不用 iframe"]
    end
    subgraph P2["② MCP App 嵌在 A2UI 组件里"]
        A2["A2UI surface"] --> F2["iframe 包装组件<br/>运行 MCP App"]
        F2 <-- "A2UI action /<br/>updateDataModel 同步状态" --> A2
    end
    subgraph P3["③ A2UI 跑在 MCP App 里"]
        F3["MCP App（iframe）"] --> R3["自带 A2UI 渲染器"]
    end
```

1. **A2UI over MCP**：MCP Server 返回 MIME 类型为 `application/a2ui+json`、URI 为 `a2ui://...` 的资源。静态 UI 用 `resources/read`，动态 UI 用 `tools/call`。宿主直接用原生组件渲染，绕过 iframe。
2. **MCP App 嵌在 A2UI 组件里**：A2UI 中定义一个 iframe 包装组件来运行 MCP App，MCP App 的状态通过 A2UI 的 action 和数据模型更新与原生组件同步。官方示例是一个 Pong 游戏。
3. **A2UI 跑在 MCP App 里**：MCP App 的包里自带 A2UI 渲染器。适合只支持基础 iframe 容器的宿主。A2UI 1.0 的 Web 和 Flutter 渲染器都能在 MCP Apps 中运行。

几种承载方式的生成能力不同：

| 承载 | 生成能力 |
|---|---|
| MCP Resource | 静态 |
| MCP Tool | 模板化，动态程度受工具参数限制 |
| A2A | 在目录范围内完全由 Agent 生成 |

Google 表示正在考虑为 A2UI 做一个正式的 MCP 扩展（GitHub discussion #1676）。示例代码在仓库的 `samples/community/mcp/` 下。
