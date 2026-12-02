---
title: "实践：多 Agent 对话网关"
linkTitle: "实践"
weight: 80
date: 2026-12-02
description: >
  用一个真实 demo 学 AG-UI：Web 前端统一讲 AG-UI，网关按协议适配 pi、DeepSeek Harness、LangGraph 等不同 Agent
---

## 目标

做一个 demo 应用：用户在网页上和 Agent 对话，后端可以接入多种 Agent。

核心原则：**Web 到网关统一用 AG-UI，接入差异在网关里抹平。**

- 前端只理解一套契约：AG-UI + 网关约定 + 控制接口
- 网关按 Agent 讲的**协议**写适配器：原生 AG-UI、ACP、pi RPC，以后还可以加别的
- 每个 Agent 的能力和历史保存方式由**网关配置**声明；前端按能力把不支持的功能置灰并说明原因

## 为什么 Agent 不原生支持 AG-UI，也值得用 AG-UI

Web 和网关之间总得有一套协议，只能在"自己定义"和"用 AG-UI"之间选：

- 运行生命周期、流式、工具调用、推理、审批、共享状态、子 Agent，AG-UI 都已经规定好了，自己定义很难一开始就设计对
- 前端 SDK（`@ag-ui/client`）、编码器、调试工具可以直接用
- 原生支持 AG-UI 的 Agent（LangGraph、ADK、Strands、Mastra、MS Agent Framework 等）接进来几乎只需要做归一化

网关统一的是**表达方式**，统一不了**能力**。比如 dsh 经 ACP 接入就没有运行中插话。所以"体验一致"的准确意思是：同一个概念在所有 Agent 下长得一样、行为一样；不支持的功能明确置灰，而不是假装支持。

## 接入的 Agent

| Agent | 协议 | 原生 AG-UI | 历史由谁保存 | 在 demo 里的作用 |
|---|---|---|---|---|
| pi coding agent | pi RPC（stdio JSONL） | 否 | Agent | 能力最全的私有协议示例 |
| DeepSeek Harness | ACP（stdio JSON-RPC） | 否 | Agent | 标准协议示例，一个适配器服务所有 ACP Agent |
| LangGraph | 原生 AG-UI（`ag-ui-langgraph`） | 是 | Agent，但无法读回，网关保存镜像 | **原生 AG-UI 示例**：归一化 + 透传 |
| mini-agent（demo 自带） | 原生 AG-UI | 是 | 网关 | 最小的无状态 AG-UI Agent，演示网关保存历史 |

详见 [接入对象](agents/)。

```mermaid
flowchart LR
    Web["Web 前端<br/>React + @ag-ui/client"]
    GW["AG-UI 网关<br/>Node/TS"]
    PI["pi<br/>--mode rpc"]
    DSH["dsh<br/>--profile acp"]
    LG["LangGraph<br/>ag-ui-langgraph"]
    MINI["mini-agent<br/>无状态"]
    Web -- "AG-UI + 控制接口" --> GW
    GW -- "pi RPC" --> PI
    GW -- "ACP" --> DSH
    GW -- "AG-UI" --> LG
    GW -- "AG-UI" --> MINI
```

## 阅读顺序

1. [接入对象](agents/)：各 Agent 的接口，以及为什么这样选接入方式
2. [架构](architecture/)：分层、网关模块、接口、运行状态机
3. [网关配置](gateway-config/)：能力声明、置灰规则、三种历史模式
4. [功能覆盖](feature-map/)：AG-UI 每个功能在 demo 里用在哪
5. [pi 适配器](pi-adapter/)：pi RPC → AG-UI
6. [ACP 适配器](acp-adapter/)：ACP → AG-UI，以 dsh 为例
7. [AG-UI 适配器](agui-adapter/)：原生 AG-UI Agent 的归一化，以 LangGraph 为例
8. [交互](interaction/)：中断审批、前端工具、插话、停止、子 Agent 对比模式
9. [状态与会话](state-and-sessions/)：共享状态、消息历史、重连、分支
10. [前端](frontend/)：事件 reducer、能力置灰、协议观察面板

## 里程碑

| 里程碑 | 做什么 | 学到的 AG-UI |
|---|---|---|
| M0 骨架 | 网关跑通 SSE，返回写死的事件流；`/api/agents` 返回配置的能力；前端连接并显示 | `RunAgentInput`、`run()`、SSE 编码、`RUN_STARTED/FINISHED` |
| M1 mini-agent | 最小无状态 AG-UI Agent + AG-UI 适配器 + 网关历史存储 | 原生 AG-UI 的样子、无状态请求、`MESSAGES_SNAPSHOT` |
| M2 pi 对话 | pi 适配器：流式文本、推理、工具卡片、停止、报错 | `TEXT_MESSAGE_*`、`REASONING_*`、`TOOL_CALL_*`、`STEP_*`、`RUN_ERROR` |
| M3 状态与历史 | 状态栏、刷新后恢复、切换模型 | `STATE_SNAPSHOT/DELTA`、读写共享状态 |
| M4 过程与审批 | 工具进度、压缩 / 重试提示、pi 扩展对话框 → 审批 | `ACTIVITY_*`、interrupt / resume |
| M5 LangGraph | AG-UI 适配器的归一化：状态命名空间、旧版中断事件转换、镜像历史；原生的前端工具和中断 | 中间件思路、`CUSTOM` 归一化、原生前端工具 |
| M6 dsh | ACP 适配器；权限请求 → 审批；执行计划 | `*_CHUNK`、`ACTIVITY`（PLAN） |
| M7 进阶交互 | 插话、图片输入、分支、编辑消息、能力置灰 | 多模态、`parentRunId`、`CUSTOM` |
| M8 对比模式 | 一个问题同时发给任选的几个 Agent | `SUBAGENT_*`、`subagentRunId` |
| M9 可选 | Protobuf、事件持久化与压缩、生成式 UI | 序列化、`compactEvents`、A2UI |

M1 先做 mini-agent：它是原生 AG-UI，网关几乎只需转发，能最快把整条链路跑通，同时把"网关保存历史"这条路径做出来。
