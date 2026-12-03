---
title: "Agent UI 协议"
linkTitle: "UI"
weight: 50
menu:
  main:
    weight: 50
    pre: <i class='fas fa-paper-plane'></i>
date: 2026-12-01
cascade:
- type: "docs"
description: >
  Agent 与用户界面之间的协议：AG-UI、A2UI、MCP Apps 的对比与选型
---

Agent 的结果不只有文字。它要把执行过程实时展示给用户，有时还要给出表单、图表、地图这样的交互界面，并接收用户的操作。围绕这件事，目前有三个主流的开放协议：

| 协议 | 发起方 | 一句话 |
|---|---|---|
| [AG-UI](ag-ui/) | CopilotKit | Agent 运行过程的**事件管道**：文本流、工具调用、状态、中断 |
| [A2UI](a2ui/) | Google | **声明式 UI 描述**：Agent 发 JSON，宿主用自己的原生组件渲染 |
| [MCP Apps](mcp-apps/) | MCP 官方扩展（MCP-UI + Anthropic + OpenAI） | **完整的 Web 应用**：MCP Server 提供 HTML，宿主放进沙箱 iframe |

## 它们不在同一层

最常见的误解是把三者当成竞争关系。实际上 AG-UI 是传输层，A2UI 和 MCP Apps 是"界面内容"的两种形态，它们可以叠加使用：

```mermaid
flowchart TB
    subgraph Content["界面内容：画什么"]
        direction LR
        A2UI["A2UI<br/>声明式 JSON<br/>宿主原生组件渲染"]
        MA["MCP Apps<br/>HTML / JS<br/>沙箱 iframe 渲染"]
        CU["前端预置组件<br/>（AG-UI 前端工具 / 工具渲染）"]
    end
    subgraph Transport["运行时连接：怎么传、怎么交互"]
        AGUI["AG-UI 事件流<br/>文本、工具调用、状态、推理、中断"]
    end
    subgraph Source["来源"]
        direction LR
        Agent["Agent 框架<br/>LangGraph、ADK、CrewAI …"]
        MCP["MCP Server"]
        Remote["远程 Agent（A2A）"]
    end
    Agent --> AGUI
    MCP -- "ui:// 资源" --> MA
    MCP -- "application/a2ui+json 资源" --> A2UI
    Remote -- "A2UI Extension" --> A2UI
    AGUI --> A2UI
    AGUI --> MA
    AGUI --> CU
    Content --> User(["用户"])
```

- **AG-UI** 解决的是"Agent 正在做什么"如何实时到达前端：流式文字、工具调用进度、共享状态、人工审批。它本身**不定义** UI 长什么样
- **A2UI** 和 **MCP Apps** 回答的是"给用户看一个什么样的界面"，区别在于界面由谁来实现：A2UI 由宿主用自己的组件实现，MCP Apps 由 Server 自带一个网页
- A2UI v1.0 规范把 AG-UI 列为标准传输绑定；AG-UI 的集成列表也同时支持 A2UI 和 MCP Apps

## 对比

| 维度 | AG-UI | A2UI | MCP Apps |
|---|---|---|---|
| 定位 | 用户交互协议（运行时） | 生成式 UI 规范（声明式） | MCP 扩展（嵌入式 Web 应用） |
| Agent 发送的内容 | 31 种类型化事件 | JSON 消息：组件列表 + 数据模型 | 工具结果；界面是预先声明的 HTML 资源 |
| UI 由谁实现 | 前端开发者预先写好 | 宿主的原生组件（按 catalog） | MCP Server 开发者写的 HTML/JS |
| 视觉一致性 | 高（全是自己的组件） | 高（宿主组件 + 宿主设计系统） | 中，靠 CSS 变量向宿主主题靠拢 |
| 表达能力 | 受限于预置组件 | 受限于 catalog | 几乎不受限，能跑 Three.js、地图、编辑器 |
| 复杂客户端逻辑 | 前端自己写 | 有限：客户端函数、校验、双向绑定 | 完全支持 |
| 安全机制 | 不执行外来代码 | 只传数据；只能用 catalog 中的组件 | 沙箱 iframe + CSP + 可审计消息 + 预声明审查 |
| 跨平台 | 任意客户端（Web、终端、Slack…） | Web、Flutter、SwiftUI、Compose | 只限能运行 iframe 的宿主 |
| 谁能生成界面 | 只有前端预置的 | LLM 在 catalog 范围内动态组合 | Server 开发者预先写好，数据动态填充 |
| 与 MCP 的关系 | 集成列表中支持 MCP、MCP Apps | 可作为 MCP 资源（`application/a2ui+json`） | 本身就是 MCP 扩展 |
| 与 A2A 的关系 | 有 A2A 中间件 | 有 A2UI Extension，远程 Agent 可下发 UI | 无直接关系 |
| 当前版本 | 1.0（2026） | 1.0（2026-11） | Stable 2026-01-26 |
| 主要支持方 | LangChain、CrewAI、Microsoft、Google ADK、AWS 等 | Google（Gemini、Opal）、Flutter、Atlassian、ByteDance 等 | Claude、ChatGPT、VS Code、Microsoft 365 Copilot、Goose 等 |

## 控制度与自由度

CopilotKit 把生成式 UI 分为三种模式，正好对应三者的典型用法：

| 模式 | 控制度 | 自由度 | 做法 | 对应 |
|---|---|---|---|---|
| 受控 | 高 | 低 | 前端预先写好组件，Agent 只决定何时显示、传什么参数 | AG-UI 前端工具 / 工具渲染 |
| 声明式 | 中 | 中 | Agent 输出 UI 描述，宿主按自己的设计系统渲染 | A2UI |
| 开放 | 低 | 高 | Agent 一侧提供完整的 Web 应用 | MCP Apps |

越往下，Agent（或 Server）对界面的掌控越多，宿主的掌控越少，对安全隔离的要求也越高。

## 怎么选

```mermaid
flowchart TD
    Q0{"你在构建什么？"}
    Q0 -- "自己的应用前端<br/>接自己的 Agent 后端" --> AGUI["用 AG-UI 做运行时连接"]
    Q0 -- "MCP Server<br/>想在 Claude / ChatGPT 等宿主里展示界面" --> Q1
    Q0 -- "远程 Agent<br/>要把界面交给调用方渲染" --> A2UI1["用 A2UI（over A2A）"]

    AGUI --> Q2{"需要 Agent 动态生成界面吗？"}
    Q2 -- "不需要，固定几种卡片 / 表单" --> CU["AG-UI 前端工具<br/>前端预置组件"]
    Q2 -- "需要，界面由 Agent 组合" --> Q3

    Q1{"界面需要复杂交互或<br/>特殊渲染吗？<br/>（3D、地图、编辑器、游戏）"}
    Q1 -- "需要" --> MA["MCP Apps"]
    Q1 -- "不需要，表单 / 卡片 / 列表即可" --> Q4{"宿主支持 A2UI 吗？"}
    Q4 -- "支持" --> A2UI2["A2UI over MCP<br/>原生渲染，风格一致"]
    Q4 -- "只支持 MCP Apps" --> A2UI3["MCP Apps<br/>（可在其中内嵌 A2UI 渲染器）"]

    Q3{"要跨平台（移动端原生）<br/>或强调安全与风格一致？"}
    Q3 -- "是" --> A2UI4["A2UI（经 AG-UI 传输）"]
    Q3 -- "否，且需要复杂客户端逻辑" --> MA2["MCP Apps（经 AG-UI 挂载）"]
```

### 用一句话概括

- **只要把 Agent 接到自己的前端**：AG-UI。它几乎是必选项，因为流式文本、工具调用、状态同步、人工审批这些基础能力都在这一层
- **界面主要是表单、卡片、列表，要求安全、风格统一、跨平台**：A2UI
- **界面需要真正的应用级交互**（3D、地图、复杂编辑器、游戏），或者要在 Claude、ChatGPT 这类第三方宿主里展示：MCP Apps
- **三者经常一起用**：AG-UI 做管道，A2UI 承担大多数常规界面，少数复杂场景用 MCP Apps 补足

### 几种常见组合

| 场景 | 组合 |
|---|---|
| 企业内部 Agent 应用（Web + 移动端） | AG-UI + A2UI |
| 给 Claude / ChatGPT 用户提供带界面的工具 | MCP Apps（宿主支持时可用 A2UI over MCP） |
| 多 Agent 系统中，子 Agent 要给用户展示界面 | A2A + A2UI，由前端经 AG-UI 渲染 |
| 常规界面用原生组件，个别复杂组件用网页 | A2UI 中内嵌 iframe 组件运行 MCP App |
| 只支持 iframe 的宿主，又想要原生风格的声明式界面 | MCP App 内自带 A2UI 渲染器 |

后两种组合来自 Google 与 MCP Apps 共同作者合写的文章，详见 [A2UI 传输与集成](a2ui/transport/)。

> 注：对比表中"视觉一致性""表达能力"等是根据各协议的设计做的归纳，不是官方给出的评分；选型流程图是本笔记的建议，不是官方规范。

## 另一层：IM（Matrix）

上面三个协议都假设"一个用户、一个前端、一个 Agent"。如果 Agent 要进入**多人的、持久的会话**（和同事的群聊、跨设备的历史、离线消息），还需要一个 IM 层。[Matrix](matrix/) 是开放的去中心化 IM 协议：Agent 作为房间成员和人一起聊天，Matrix 负责会话记录、成员、权限和多端同步，AG-UI 负责一次运行的实时过程。阿里的 AgentTeams 就是这样做的。

| 层 | 协议 | 管什么 |
|---|---|---|
| 会话 | Matrix | 谁在房间里、说了什么、持久化、多端同步、群聊 |
| 运行 | AG-UI | 一次 Agent 运行的流式过程、工具、状态、中断 |
| 界面内容 | A2UI / MCP Apps | 给用户看什么样的界面 |
