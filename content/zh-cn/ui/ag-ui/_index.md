---
title: "AG-UI"
linkTitle: "AG-UI"
weight: 10
date: 2026-12-04
description: >
  AG-UI（Agent–User Interaction Protocol）：把 Agent 运行过程以类型化事件流推送给前端的开放协议
---

## 一句话

AG-UI 定义了"一次请求进去，一条有序的类型化事件流出来"：客户端 POST 一个 `RunAgentInput`，Agent 以事件流返回文本、工具调用、推理、共享状态和进度。它不规定 UI 长什么样，只规定 Agent 与前端之间的**运行时连接**。

## 在协议栈中的位置

| 交互对象 | 协议 |
|---|---|
| Agent ↔ 工具与数据 | MCP |
| Agent ↔ Agent | A2A |
| **Agent ↔ 用户（应用）** | **AG-UI** |

AG-UI 官方文档自己就是这样定位的。A2UI、MCP Apps 这类生成式 UI 规范负责"画什么"，AG-UI 负责"怎么传、怎么交互"，二者互补，见 [AG-UI 与生成式 UI](generative-ui/)。

## 基本信息

| 项 | 内容 |
|---|---|
| 起源 | CopilotKit 与 LangChain、CrewAI 的合作，2025-05 发布 |
| 当前版本 | **1.0**（2026-09-17 发布，稳定，由 JSON Schema 定义）；1.1 处于草案阶段 |
| 向后兼容 | TypeScript 客户端带兼容层，能接收 0.x 的旧事件（如 `THINKING_*` 自动转成 `REASONING_*`）；这些兼容层统一在 **2027-09-17** 到期，之后可能移除，见仓库 `DEPRECATIONS.md` |
| 社区 SDK | Kotlin、Go、Java、Dart、Rust、Ruby、C++、Swift |
| 事件 | 8 个家族共 31 种事件类型 |
| 传输 | 不强制；官方客户端支持 HTTP + SSE、HTTP + Protobuf 二进制 |
| 一方 SDK | TypeScript、Python、.NET |
| 许可 | MIT |
| 仓库 | [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) |
| 文档 | [docs.ag-ui.com](https://docs.ag-ui.com/) |

> 2026-12-04 复查：对照仓库 `ag-ui-protocol/ag-ui`（2026-12-04 的 main 分支）。官方文档和规范最后一次修改在 2026-11-17，早于本站 2026-12-02 的译文，译文无需更新；1.0 和 1.1 草案的 Schema 都是 31 种事件，和本站一致。

## 阅读顺序

1. [介绍](introduction/)：为什么需要 AG-UI，生态支持情况
2. [采用情况](adoption/)：哪些框架、云平台、商业产品原生支持 AG-UI，逐项附证据
3. [架构](architecture/)：`run(input)` 接口、`RunAgentInput`、`HttpAgent`、传输
4. [事件](events/)：31 种事件逐个说明，这是协议的核心
5. [消息](messages/)：消息类型与多模态内容
6. [状态](state/)：共享状态、JSON Patch、事件流的序列化与压缩
7. [工具与中断](tools-and-interrupts/)：前端工具、人在回路（human-in-the-loop）
8. [AG-UI 与生成式 UI](generative-ui/)：与 A2UI、MCP Apps 的关系
9. [场景用法](scenarios/)：按场景学，用户要做什么就用哪些事件和字段，从最简单的纯文本一问一答开始
10. [实践：多 Agent 对话网关](practice/)：Web 统一讲 AG-UI，网关用适配器接入 pi、DeepSeek Harness、LangGraph，把上面的概念全部用一遍
11. [参考资料](reference/)
12. [官方文档全文翻译](docs/)：docs.ag-ui.com 全部页面的中文翻译，按官方结构组织
