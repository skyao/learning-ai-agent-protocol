---
title: "协议分层"
linkTitle: "分层"
weight: 10
date: 2026-12-04
description: >
  按交互对象划分：工具与数据、Agent 之间、用户界面、编辑器、能力打包、发现与身份、支付商业
---

## 分层的依据：Agent 在和谁打交道

按技术栈（传输层、应用层）给这些协议分层不太好用，因为它们几乎都跑在 HTTP 或 stdio 上的 JSON 里。更有用的分法是看**协议两端是谁**：

| 层 | 协议两端 | 主要协议 | 回答的问题 |
|---|---|---|---|
| 工具与数据 | Agent ↔ 工具、数据源 | MCP | Agent 怎么发现并调用外部能力 |
| Agent 之间 | Agent ↔ Agent | A2A | 怎么把一个任务委托给另一个 Agent，并跟踪结果 |
| 用户界面 | 用户（前端、IM）↔ Agent | AG-UI、A2UI、MCP Apps、Matrix | Agent 的过程和结果怎么实时到达用户，用户怎么回应 |
| 编辑器 | 编辑器 ↔ 编码 Agent | ACP（Agent Client Protocol） | 编辑器怎么驱动 Agent、审批它对文件和终端的操作 |
| 能力打包 | 文件 → Agent | Agent Skills、AGENTS.md | 怎么用文件把流程、脚本、项目约定交给 Agent |
| 发现与身份 | Agent ↔ 目录、证书体系 | ANS、AGNTCY、ANP | 怎么找到一个 Agent，怎么确认它是谁 |
| 支付与商业 | Agent ↔ 商家、支付网络 | AP2、UCP、Agentic Commerce Protocol、x402 | Agent 代表用户买东西时，怎么下单、授权、付款 |

```mermaid
flowchart LR
    subgraph Human["人"]
        U["用户"]
        D["开发者"]
    end
    subgraph Front["面向人"]
        L3["用户界面<br/>AG-UI · A2UI · MCP Apps · Matrix"]
        L4["编辑器<br/>ACP"]
    end
    A["Agent"]
    subgraph Back["面向能力"]
        L1["工具与数据<br/>MCP"]
        L5["能力打包<br/>Agent Skills · AGENTS.md"]
    end
    subgraph Peer["面向其他 Agent 与外部世界"]
        L2["Agent 之间<br/>A2A"]
        L6["发现与身份<br/>ANS · AGNTCY · ANP"]
        L7["支付与商业<br/>AP2 · UCP · ACP（商业）· x402"]
    end
    U --> L3 --> A
    D --> L4 --> A
    A --> L1
    L5 -.-> A
    A --> L2
    A -.-> L6
    A -.-> L7
```

## 各层要点

### 工具与数据：MCP

- Agent（MCP 客户端）连接 MCP Server，Server 暴露工具、资源和提示词
- 解决的是 "M 个 Agent × N 个系统" 的集成问题：每个系统写一次 Server，所有 Agent 都能用
- 调用是**细粒度**的：一次工具调用，一个结果

### Agent 之间：A2A

- 一个 Agent 把**整个任务**委托给另一个 Agent，对方是黑盒，有自己的模型和工具
- 核心概念是 Task：有状态机（进行中、需要输入、完成、失败……）和产物（Artifact），适合长时间运行
- 用 Agent Card 描述自己的能力，供发现

**MCP 和 A2A 的区别**：MCP 的对面是"工具"，调用方掌控过程；A2A 的对面是"另一个 Agent"，调用方只交代目标、拿结果。

### 用户界面：AG-UI、A2UI、MCP Apps、Matrix

这一层又分两个子层，见本站 [UI 总览](../../ui/)：

| 子层 | 协议 | 作用 |
|---|---|---|
| 运行时连接 | AG-UI | 一次 Agent 运行的事件流：逐字输出、工具调用、状态、中断 |
| 界面内容 | A2UI、MCP Apps | 给用户看什么界面：A2UI 是声明式 JSON，MCP Apps 是沙箱里的网页 |
| 会话与 IM | Matrix | 多人、多 Agent、持久的会话；和 AG-UI 的分工见 [分工与选型](../../ui/matrix/division/) |

### 编辑器：ACP

- 编辑器把编码 Agent 作为子进程启动，通过 stdio 上的 JSON-RPC 交互，相当于 Agent 领域的 LSP
- 和 AG-UI 的区别：ACP 面向编辑器，包含文件读写、终端、权限请求这些编辑器特有的能力；AG-UI 面向通用的应用前端

### 能力打包：Agent Skills、AGENTS.md

- 不是网络协议，而是**文件约定**：一个文件夹（`SKILL.md` 加脚本、资料）或一个 Markdown 文件
- Agent 按需加载，相当于给 Agent 的"操作手册"
- 和 MCP 的区别：MCP 提供**能调用的能力**，Skills 提供**怎么做事的知识**；一个 Skill 里经常会写"用某个 MCP 工具做某事"

### 发现与身份：ANS、AGNTCY、ANP

- **ANS**（Agent Name Service）：基于 DNS 和证书给 Agent 可验证的身份和名字
- **AGNTCY**：Cisco 发起的多 Agent 基础设施，包括 Agent 目录服务等
- **ANP**（Agent Network Protocol）：开源社区发起，基于 W3C DID 的去中心化 Agent 网络
- 这一层还没有收敛，几个项目定位有重叠，也在互相对接（例如 AGNTCY 的目录服务支持验证 ANS 身份）

### 支付与商业：AP2、UCP、Agentic Commerce Protocol、x402

| 协议 | 解决的问题 |
|---|---|
| AP2 | 用户怎么**授权** Agent 付款：用可验证的授权凭证（mandate）证明"这是用户真实的意图" |
| UCP | 商家怎么把商品目录、购物车、结账统一暴露给各家 Agent |
| Agentic Commerce Protocol | Agent 平台（如 ChatGPT）和商家之间的结账接口 |
| x402 | 用 HTTP 402 状态码让 Agent 按次付费（主要是稳定币） |

## 一次任务里，协议出现在哪里

以"用户在网页上让 Agent 做一份竞品分析报告并订购一份付费数据"为例：

```mermaid
sequenceDiagram
    participant U as 用户（网页）
    participant A as 主 Agent
    participant S as Skills
    participant M as MCP Server
    participant R as 研究 Agent
    participant P as 数据商家
    U->>A: AG-UI：发起运行
    S-->>A: 加载"竞品分析"Skill
    A->>M: MCP：查内部 CRM 数据
    A->>R: A2A：委托"调研公开资料"任务
    R-->>A: A2A：任务完成 + 产物
    A-->>U: AG-UI：中断，请求付款审批
    U->>A: AG-UI：恢复运行，批准
    A->>P: AP2 授权凭证 + 商家结账接口（UCP 等）
    P-->>A: 数据
    A-->>U: AG-UI：逐字输出报告 + 产物
```

如果用户在团队群里提出这个任务，前端那一段会换成 Matrix 房间（加或不加 AG-UI）；如果是开发者在编辑器里让 Agent 写代码，就换成 ACP。中间 Agent 一侧用的 MCP、A2A、Skills 不变。

## 容易混淆的几对

| 容易混的 | 区别 |
|---|---|
| MCP vs A2A | 对面是工具还是 Agent；细粒度调用还是委托整个任务 |
| MCP vs Agent Skills | 提供能力还是提供知识；运行中的服务还是静态文件 |
| AG-UI vs A2UI | 怎么传（事件流）还是画什么（界面描述），可以叠加 |
| AG-UI vs ACP | 通用应用前端还是编辑器 |
| AG-UI vs Matrix | 一次运行的实时通道还是一段持久的多方会话 |
| A2A vs Matrix | Agent 间的程序化委托还是人也能看见、参与的房间对话 |
| 各种 ACP | 见 [ACP 辨析](../acp-disambiguation/) |
