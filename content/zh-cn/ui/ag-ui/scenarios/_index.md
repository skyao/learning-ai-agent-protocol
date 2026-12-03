---
title: "场景用法"
linkTitle: "场景用法"
weight: 75
date: 2026-12-02
description: >
  按场景学 AG-UI：用户想做什么，就该用哪些事件和字段
---

前面几页是按**机制**组织的（事件、消息、状态、工具……），适合查字段。这一节反过来，按**场景**组织：先说用户想做什么，再说这件事用到 AG-UI 的哪些功能、哪些是必须的、哪些可以不用。

## 场景与功能对照

第 1 个场景是所有场景的骨架，后面的场景都在它上面叠加事件和字段。

| # | 场景 | 新用到的功能 | 详解 |
|---|---|---|---|
| 1 | 用户发一句文本，Agent 回一段文本；连续多轮；出错、停止 | `RunAgentInput`（`threadId`、`runId`、`messages`）、`RUN_STARTED` / `RUN_FINISHED` / `RUN_ERROR`、`TEXT_MESSAGE_START` / `CONTENT` / `END`；停止靠断开连接 | [纯文本一问一答](text-chat/) |
| 2 | 用户下达一个任务（如生成 PPT），要看到任务、状态、进度和产物 | 后端工具调用（`TOOL_CALL_*`）、`ACTIVITY_SNAPSHOT` / `DELTA`（任务卡片）、`TOOL_CALL_RESULT`（产物交给 Agent）、文本消息（告诉用户） | [任务与产物](task/) |
| 3 | 主 Agent 拆分子任务，每个子任务交给一个子 Agent；看子任务列表和进展，点进去看详情，和子 Agent 对话 | `SUBAGENT_STARTED` / `FINISHED` / `ERROR`、`subagentRunId`、`SUBTASKS` 活动、子 Agent 中断 / 恢复；用户主动介入靠约定 | [子任务与子 Agent](subagents/) |
| 4 | 展示"思考过程" | `REASONING_*` | 待写 |
| 5 | Agent 调用后端工具（查天气、搜索），不需要任务卡片 | `TOOL_CALL_START` / `ARGS` / `END`、`TOOL_CALL_RESULT` | 待写（场景 2 已覆盖大部分） |
| 6 | 展示执行计划、步骤 | `STEP_*`、`ACTIVITY_SNAPSHOT`（`PLAN`） | 待写 |
| 7 | Agent 让前端做事（弹窗、改页面、读剪贴板） | `RunAgentInput.tools`、前端回填 `tool` 消息再发起新运行 | 待写 |
| 8 | 有副作用的操作要用户批准、Agent 向用户提问 | `RUN_FINISHED.outcome: interrupt`、`RunAgentInput.resume` | 待写（场景 3 已用到） |
| 9 | 用户和 Agent 一起编辑同一份数据（表单、文档、购物车） | `RunAgentInput.state`、`STATE_SNAPSHOT` / `STATE_DELTA` | 待写 |
| 10 | 打开历史会话、刷新页面、断线重连 | `MESSAGES_SNAPSHOT` | 待写 |
| 11 | 发图片、文件 | `ContentPart` 多模态消息 | 待写 |
| 12 | 重新生成、从某条消息分叉 | `parentRunId` | 待写 |
| 13 | 展示卡片、表单等富界面 | 前端工具渲染、A2UI、`CUSTOM` | 待写 |

## 怎么读

- 先把[场景 1](text-chat/) 吃透：后面所有场景都是在"一次 run = 一个请求 + 一条事件流"这个骨架上加事件、加字段
- 每个场景都回答三个问题：**请求里放什么**、**事件流里出现什么**、**前端拿到事件后做什么**
- 字段的完整定义仍以[事件](../events/)、[消息](../messages/)、[架构](../architecture/)几页为准，这里只讲"什么时候用"
