---
title: "ACP 辨析"
linkTitle: "ACP 辨析"
weight: 30
date: 2026-12-04
description: >
  Agent Communication Protocol、Agent Client Protocol、Agentic Commerce Protocol、Agent Connect Protocol 的区别
---

## 一句话

"ACP"至少是**四个**不同协议的缩写，来自四个不同的组织，解决四个不同的问题。2026 年还在活跃的是 Agent Client Protocol（编辑器）和 Agentic Commerce Protocol（购物）；IBM 的 Agent Communication Protocol 已经并入 A2A。

## 对比

| | Agent Communication Protocol | Agent Client Protocol | Agentic Commerce Protocol | Agent Connect Protocol |
|---|---|---|---|---|
| 发起方 | IBM Research（BeeAI 项目） | Zed Industries | OpenAI 与 Stripe | AGNTCY（Cisco 发起） |
| 发布 | 2025-03 | 2025-08-27 | 2025-09-29 | 2025 |
| 连接的两端 | Agent ↔ Agent | 编辑器 ↔ 编码 Agent | Agent 平台 ↔ 商家 | 调用方 ↔ 远程 Agent |
| 解决的问题 | Agent 之间通信和协作 | 编辑器驱动编码 Agent，审批文件和终端操作 | Agent 代用户在商家那里结账 | 用统一接口调用、配置远程 Agent |
| 技术形态 | REST over HTTP | JSON-RPC 2.0 over stdio | REST 结账接口 | REST，用 OpenAPI 定义 |
| 相当于 | A2A 的竞品 | Agent 领域的 LSP | 电商结账 API 标准 | 远程 Agent 的调用接口 |
| 现状 | **2025-08 并入 A2A**，停止独立开发，提供迁移指南 | 活跃：v1 稳定，v2 Preview；Zed 与 JetBrains 维护 | 活跃：最新 API 版本 2026-01-30；ChatGPT 结账使用 | AGNTCY 文档仍在提供，热度远不如前两者 |
| 本站 | [A2A 前史](../../a2a/history/) | [ACP](../../acp/) | [支付](../../payment/) | [AGNTCY](../../identity/agntcy/) |

```mermaid
flowchart LR
    subgraph C1["Agent Communication Protocol（IBM）"]
        direction LR
        a1["Agent"] <-- "REST" --> a2["Agent"]
    end
    subgraph C2["Agent Client Protocol（Zed）"]
        direction LR
        e["编辑器"] <-- "JSON-RPC / stdio" --> c["编码 Agent"]
    end
    subgraph C3["Agentic Commerce Protocol（OpenAI、Stripe）"]
        direction LR
        p["Agent 平台<br/>（如 ChatGPT）"] <-- "结账 API" --> m["商家"]
    end
    subgraph C4["Agent Connect Protocol（AGNTCY）"]
        direction LR
        k["调用方"] <-- "REST / OpenAPI" --> r["远程 Agent"]
    end
    C1 -. "2025-08 并入" .-> A2A["A2A"]
```

## 怎么分辨

读到"ACP"时，看上下文里的关键词：

| 出现这些词 | 是哪个 |
|---|---|
| Zed、JetBrains、Neovim、编辑器、IDE、`session/prompt`、stdio、编码 Agent | **Agent Client Protocol** |
| 结账、checkout、商家、Stripe、ChatGPT Instant Checkout、商品 feed | **Agentic Commerce Protocol** |
| IBM、BeeAI、Agent 之间、和 A2A 比较、2025 年上半年的文章 | **Agent Communication Protocol** |
| AGNTCY、Cisco、Internet of Agents、OASF、Agent 目录 | **Agent Connect Protocol** |

还有一些名字相近、但缩写不同或很小众的，不要混进来：Agent Control Protocol（学术论文里的治理规范）、Agent Network Protocol（ANP，见[身份](../../identity/anp/)）。

## 为什么会撞名

2025 年是 Agent 协议的爆发年，几个月内各家几乎同时发布协议，"Agent + C + Protocol"是最顺手的名字。实际影响：

- **搜索资料时容易拿错文档**：2025 年上半年的"ACP vs A2A vs MCP"对比文章，说的都是 IBM 的 Agent Communication Protocol，和现在的 Agent Client Protocol 无关
- **写文档时建议写全称**，或者第一次出现时注明，例如"ACP（Agent Client Protocol）"

本站的约定：单独写"ACP"时指 **Agent Client Protocol**（即 [ACP 章节](../../acp/)）；其他三个总是写全称。

## 来源

- IBM 的 Agent Communication Protocol：[IBM Research 项目页](https://research.ibm.com/projects/agent-communication-protocol)、[LF AI & Data：ACP 并入 A2A](https://lfaidata.foundation/?p=7689)（2025-08）
- Agent Client Protocol：[agentclientprotocol.com](https://agentclientprotocol.com/)
- Agentic Commerce Protocol：[agenticcommerce.dev](https://agenticcommerce.dev/)、[变更日志](https://agenticcommerce.dev/docs/changelog)
- Agent Connect Protocol：[AGNTCY 文档](https://docs.agntcy.org/pages/connect.html)
