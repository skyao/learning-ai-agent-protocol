---
title: "MCP 介绍"
linkTitle: "介绍"
weight: 10
date: 2026-12-04
description: >
  MCP 解决什么问题，Host / Client / Server 三个角色，设计原则，以及和函数调用、A2A、AG-UI 的关系
---

## 解决什么问题

大模型本身只能处理对话里给它的文本。要让它查数据库、读代码仓库、调内部 API、操作 SaaS，就得把这些系统"接"进来。没有统一协议时，每个 AI 应用都要给每个系统单独写一套集成：

```mermaid
flowchart LR
    subgraph before["没有 MCP：M × N 个集成"]
        A1["Claude"] --- S1["GitHub"]
        A1 --- S2["数据库"]
        A1 --- S3["Slack"]
        A2["IDE"] --- S1
        A2 --- S2
        A2 --- S3
    end
    subgraph after["有 MCP：M + N"]
        B1["Claude<br/>（MCP 客户端）"] --- P(("MCP"))
        B2["IDE<br/>（MCP 客户端）"] --- P
        P --- T1["GitHub<br/>MCP Server"]
        P --- T2["数据库<br/>MCP Server"]
        P --- T3["Slack<br/>MCP Server"]
    end
```

规范第一段的说法：MCP 是一个开放协议，让 LLM 应用和外部数据源、工具无缝集成，"为 LLM 连接它需要的上下文提供标准方式"。

规范说 MCP 借鉴了 **LSP（Language Server Protocol）**：LSP 让一种编程语言的支持写一次就能用在所有编辑器里，MCP 让一个系统的接入写一次就能用在所有 AI 应用里。

## 三个角色

```mermaid
flowchart LR
    subgraph host["Host（宿主应用进程）"]
        H["Host<br/>管理连接、权限、用户同意<br/>汇总上下文给模型"]
        C1["Client 1"]
        C2["Client 2"]
        C3["Client 3"]
        H --> C1
        H --> C2
        H --> C3
    end
    C1 --> S1["Server 1<br/>文件与 Git（本地）"]
    C2 --> S2["Server 2<br/>数据库（本地）"]
    C3 --> S3["Server 3<br/>外部 API（远程）"]
```

| 角色 | 是什么 | 职责 |
|---|---|---|
| **Host** | 用户直接使用的 AI 应用，如 Claude Desktop、IDE、编码 Agent | 创建和管理多个 Client；控制连接权限；执行安全策略和用户同意；对接 LLM；把各 Server 的上下文汇总起来 |
| **Client** | Host 内部的连接器，**一个 Client 只连一个 Server** | 每个请求都带上协议版本和能力；转发消息；管理订阅；在不同 Server 之间保持安全边界 |
| **Server** | 提供能力的服务，可以是本地进程，也可以是远程服务 | 通过工具、资源、提示词暴露能力；需要用户输入时在响应里提出（见 [MRTR](../patterns/#多轮往返请求mrtr)）；遵守安全约束 |

几个容易混淆的点：

- "MCP 客户端"严格说是 Host 里的一个连接器，平时说"Claude 是 MCP 客户端"指的是 Host
- Server 不一定是"服务器"，最常见的形态是 Host 启动的一个本地子进程（stdio 传输）
- Host 和 Client 之间的事（怎么把工具交给模型、怎么让用户确认）不在协议范围内，规范只定义 Client 和 Server 之间的消息

## 设计原则

规范"架构"一节列了四条，都围绕 Server：

| 原则 | 含义 |
|---|---|
| Server 应该**非常容易写** | 复杂的编排放在 Host，Server 只做一件明确的事，接口简单 |
| Server 应该**高度可组合** | 每个 Server 独立提供一项能力，多个 Server 可以自由组合 |
| Server **看不到整个对话，也看不到其他 Server** | Server 只拿到必要的上下文；完整对话留在 Host；跨 Server 的交互由 Host 控制 |
| 功能可以**逐步增加** | 核心协议只定义最少的必需功能，其余通过能力协商按需启用，两端可以各自演进 |

第三条是 MCP 安全模型的基础：Host 是唯一看得到全局的一方，也是唯一能代表用户做决定的一方。

## 协议提供什么

| 类别 | 内容 | 本站 |
|---|---|---|
| Server 功能 | **工具**（模型决定调用）、**资源**（应用决定附加）、**提示词**（用户选择使用） | [Server 功能](../server-features/) |
| Client 功能 | **Elicitation**：Server 通过 Client 向用户要信息。Roots、Sampling 已废弃 | [Client 功能](../client-features/) |
| 通用机制 | 进度、取消、订阅、补全、分页、缓存、错误 | [消息模式](../patterns/)、[Server 功能](../server-features/#通用机制) |
| 授权 | HTTP 传输下基于 OAuth 2.1 | [授权与安全](../authorization/) |
| 扩展 | 可选的附加能力，两端都声明支持才启用 | [扩展](../extensions/) |

## 安全原则

协议能让模型访问任意数据、执行任意代码，规范把安全放在开头，列了三条原则：

1. **用户同意与控制**：用户必须明确同意并理解所有数据访问和操作，并保留控制权
2. **数据隐私**：Host 把用户数据交给 Server 之前必须得到用户同意；未经同意不得把资源数据转发到别处
3. **工具安全**：工具等于执行任意代码，必须谨慎对待；**工具的描述和注解应视为不可信**，除非来自可信的 Server；调用任何工具前必须得到用户同意

协议本身无法强制这些原则，规范要求实现方在应用层做好同意流程、访问控制和文档说明。具体攻击和防护见[授权与安全](../authorization/#常见攻击与防护)。

## 和其他协议的关系

### 和模型的函数调用（Function Calling）

各家模型 API 都有函数调用：开发者在请求里列出函数定义，模型返回要调用哪个函数、参数是什么。MCP 不替代它，而是**在它之上**：

| | 函数调用 | MCP |
|---|---|---|
| 定义在哪 | 应用代码里，每次请求附带 | MCP Server 里，Client 用 `tools/list` 发现 |
| 谁执行 | 应用自己执行 | Client 发 `tools/call`，Server 执行 |
| 复用 | 绑定在一个应用里 | 一个 Server 可以给任何 MCP Host 用 |

典型的 Host 做法：用 `tools/list` 拿到工具定义，转成模型 API 的函数定义；模型决定调用时，再转成 `tools/call` 发给 Server。

### 和 A2A

| | MCP | A2A |
|---|---|---|
| 对面是谁 | 工具、数据源 | 另一个 Agent |
| 调用方式 | 调用方指定调哪个工具、传什么参数 | 调用方交代目标，对方自己决定怎么做 |
| 对面是否透明 | 工具定义、参数 Schema 都公开 | 对方是黑盒，不暴露内部的模型、工具和记忆 |
| 长任务 | 核心是请求响应；长任务用 [Tasks 扩展](../extensions/#tasks) | 核心就是有状态的 Task |

两者可以叠加：一个 A2A 远程 Agent 内部用 MCP 调工具。见 [A2A 介绍](../../a2a/introduction/)。

### 和 AG-UI、MCP Apps

AG-UI 定义的是 Agent 后端和用户前端之间的事件流，MCP 不管这一段。MCP 的官方扩展 [MCP Apps](../../ui/mcp-apps/) 让 MCP Server 提供可交互的 HTML 界面，由 Host 嵌在对话里显示，是"工具自带 UI"的思路。

### 和 Agent Skills

Agent Skills 用文件（`SKILL.md` 加脚本和参考资料）给 Agent 提供流程知识。MCP 的 [Skills 扩展](../extensions/#skills-over-mcp)让 Server 通过资源分发 Skills，使流程说明和它描述的服务放在一起。见 [Agent Skills](../../skills/)。

## 不在协议范围内的事

- **模型怎么选工具、怎么用结果**：由 Host 和模型决定
- **用户界面**：工具怎么展示、确认框长什么样，协议不规定（规范只要求"应该"有人在回路中能拒绝调用）
- **Server 内部怎么实现**：比如工具背后是 SQL 还是 HTTP API
- **Server 的发现和分发**：规范本身不定义，由[注册表](../registry/)和各家市场补位
