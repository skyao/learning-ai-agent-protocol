---
title: "AI Agent 协议总览"
linkTitle: "总览"
weight: 5
menu:
  main:
    weight: 5
    pre: <i class='fas fa-paper-plane'></i>
date: 2026-12-04
cascade:
- type: "docs"
description: >
  AI Agent 协议逐个介绍、分层、治理归属和命名辨析
---

## 一句话

AI Agent 协议是在回答同一个问题：**一个 Agent 要和谁打交道，用什么格式说话。** 它要用工具和数据，要和别的 Agent 协作，要把过程展示给用户，要在编辑器里干活，要被别人找到并证明自己是谁，还要能付钱。每一类对象都长出了自己的协议。

## 全景图

```mermaid
flowchart TB
    User(["用户"])
    Dev(["开发者"])
    subgraph UI["用户界面"]
        direction LR
        AGUI["AG-UI<br/>运行过程的事件流"]
        A2UI["A2UI / MCP Apps<br/>界面内容"]
        MX["Matrix<br/>IM 会话"]
    end
    Editor["编辑器 / IDE"]
    Agent["AI Agent"]
    Skills["Agent Skills / AGENTS.md<br/>能力与项目说明（文件）"]
    Tools["工具与数据"]
    Other["其他 Agent"]
    subgraph ID["发现与身份"]
        direction LR
        ANS["ANS"]
        AGNTCY["AGNTCY"]
        ANP["ANP"]
    end
    subgraph Pay["支付与商业"]
        direction LR
        AP2["AP2"]
        UCP["UCP"]
        ACPc["Agentic Commerce Protocol"]
        X402["x402"]
    end
    User --> UI --> Agent
    Dev --> Editor -- "ACP（Agent Client Protocol）" --> Agent
    Skills -. "加载" .-> Agent
    Agent -- "MCP" --> Tools
    Agent -- "A2A" --> Other
    Agent -. "被发现、证明身份" .-> ID
    Agent -. "下单、付款" .-> Pay
```

## 协议一览

| 层 | 协议 | 发起方 | 现在由谁托管 | 本站 |
|---|---|---|---|---|
| 工具与数据 | **MCP** | Anthropic | AAIF（Linux Foundation） | [MCP](../mcp/) |
| Agent 之间 | **A2A** | Google | AAIF（Linux Foundation） | [A2A](../a2a/) |
| 能力打包 | **Agent Skills**、**AGENTS.md** | Anthropic、OpenAI | AAIF | [Skills](../skills/) |
| 编辑器 | **ACP**（Agent Client Protocol） | Zed | Zed 与 JetBrains | [ACP](../acp/) |
| 用户界面 | **AG-UI**、**A2UI**、**MCP Apps**、**Matrix** | CopilotKit、Google、MCP 社区、Matrix.org Foundation | 各自不同 | [UI](../ui/) |
| 发现与身份 | **ANP**、**AGNTCY**、**ANS** | 开源社区、Cisco、社区 | W3C 社区组、Linux Foundation、Linux Foundation | [身份](../identity/) |
| 支付与商业 | **AP2**、**UCP**、**Agentic Commerce Protocol**、**x402** | Google、Google 与零售商、OpenAI 与 Stripe、Coinbase | FIDO Alliance、厂商理事会、OpenAI 与 Stripe、x402 Foundation（Linux Foundation） | [支付](../payment/) |

每个协议的详细介绍见[逐个介绍](protocols/)，托管关系的细节和依据见[治理归属](governance/)。

## 三个先记住的结论

1. **它们大多不竞争，而是分层**：MCP 管"Agent 用工具"，A2A 管"Agent 找 Agent"，AG-UI 管"Agent 给人看"，ACP 管"编辑器驱动 Agent"。一个真实系统往往同时用好几个。见[协议分层](layers/)
2. **治理在快速向中立基金会集中**：2025-12 成立的 Agentic AI Foundation（AAIF，隶属 Linux Foundation）一年内托管了 10 个项目，包括 MCP、A2A、AGENTS.md、Agent Skills；支付领域则分散在 FIDO Alliance、x402 Foundation 和厂商联盟。见[治理归属](governance/)
3. **名字会撞**："ACP"至少指四个不同的东西，读资料时先确认是哪一个。见[ACP 辨析](acp-disambiguation/)

## 阅读顺序

1. [逐个介绍](protocols/)：16 个协议逐个说明：是什么、连接谁、怎么工作、核心概念、当前版本、什么时候用
2. [协议分层](layers/)：按交互对象把协议分成七层，每层回答什么问题，一次完整的任务里各协议在哪里出现
3. [治理归属](governance/)：各协议的发起方、托管组织、时间线，以及选型时怎么看治理
4. [ACP 辨析](acp-disambiguation/)：Agent Communication Protocol、Agent Client Protocol、Agentic Commerce Protocol、Agent Connect Protocol

读完总览，按需要进入各协议的章节。如果只关心一件事：

| 你要做的 | 先读 |
|---|---|
| 让 Agent 调用内部系统、数据库、API | [MCP](../mcp/) |
| 多个 Agent 分工协作，或调用别家的 Agent | [A2A](../a2a/) |
| 给 Agent 做 Web 前端 | [AG-UI](../ui/ag-ui/)，再看 [UI 总览](../ui/) |
| 把 Agent 放进 IM、群聊 | [Matrix](../ui/matrix/) |
| 在编辑器里接入编码 Agent | [ACP](../acp/) |
| 把团队经验沉淀给 Agent | [Skills](../skills/) |
| Agent 购物、付款 | [支付](../payment/) |
