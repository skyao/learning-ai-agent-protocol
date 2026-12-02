---
title: "事件流"
linkTitle: "事件流"
weight: 170
date: 2026-12-02
description: >
  八个事件族，以及每一族由谁响应——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前尚无任何 SDK
> 实现它。当前发布版本是
> [1.0](../../1.0/)；草案改动了什么，见[关键变更](../changelog/)。

生产者要说的一切都以事件形式到达，分为八个族。每个族绑定一种[事件模式](../basic/patterns/)，并加入自己的规则；每一族都面向消费者的不同部分：

| 族 | 事件 | 模式 | 消费者 |
| - | - | - | - |
| [运行与步骤](./lifecycle/) | `RUN_STARTED` · `RUN_FINISHED` · `RUN_ERROR` · `STEP_STARTED` · `STEP_FINISHED` | lifecycle | 客户端自身 |
| [文本消息](./text-messages/) | `TEXT_MESSAGE_*` | streaming | UI |
| [工具调用](./tool-calls/) | `TOOL_CALL_*` | streaming | 应用 |
| [推理](./reasoning/) | `REASONING_*` | streaming | UI |
| [状态](./state/) | `STATE_SNAPSHOT` · `STATE_DELTA` · `MESSAGES_SNAPSHOT` | snapshot–delta | 应用存储 |
| [活动](./activity/) | `ACTIVITY_SNAPSHOT` · `ACTIVITY_DELTA` | snapshot–delta | UI |
| [子代理](./subagents/) | `SUBAGENT_STARTED` · `SUBAGENT_FINISHED` · `SUBAGENT_ERROR` | lifecycle | 客户端自身 |
| [透传](./passthrough/) | `RAW` · `CUSTOM` | standalone | 应用，需选择启用 |

这些族共包含三十一种事件类型，列举于[事件模型](../basic/)，其形状定义于[模式](../schema/)。对生产者而言只有运行生命周期是必需的——其他每一族都是它在有内容可表达时才发出的特性。消费者 MUST 接受所有这些事件：来自某个消费者用不上的族的事件，仍然是格式良好的事件，而不是[无法识别的材料](../basic/processing/)。

> [card] [运行与步骤](./lifecycle/)
>
> 运行何时开始与结束，以及步骤如何标记它的各个阶段。

> [card] [文本消息](./text-messages/)
>
> 对话本身，在生成过程中流式传输。

> [card] [工具调用](./tool-calls/)
>
> Agent 提议，应用处置。

> [card] [推理](./reasoning/)
>
> 模型的思考，流式传输，以及使其往返的加密产物。

> [card] [状态](./state/)
>
> 共享状态与对话，整体替换与增量修正。

> [card] [活动](./activity/)
>
> UI 在对话记录之外渲染的结构化进度。

> [card] [子代理](./subagents/)
>
> 归属、所有权、嵌套，以及委派的工作如何终止。

> [card] [原始事件与自定义事件](./passthrough/)
>
> 逃生通道，及其限度。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/events)
