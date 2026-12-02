---
title: "事件流"
linkTitle: "事件流"
weight: 170
date: 2026-12-02
description: >
  八个事件家族，以及各自由谁消费——1.0。
---

生产者要表达的一切都以事件的形式到达，分为八个家族。每个家族绑定一种[事件模式](../basic/patterns/)，并加入自己的规则；每个家族针对消费者的不同部分：

| 家族 | 事件 | 模式 | 消费者 |
| - | - | - | - |
| [运行与步骤](./lifecycle/) | `RUN_STARTED` · `RUN_FINISHED` · `RUN_ERROR` · `STEP_STARTED` · `STEP_FINISHED` | lifecycle | 客户端自身 |
| [文本消息](./text-messages/) | `TEXT_MESSAGE_*` | streaming | UI |
| [工具调用](./tool-calls/) | `TOOL_CALL_*` | streaming | 应用 |
| [推理](./reasoning/) | `REASONING_*` | streaming | UI |
| [状态](./state/) | `STATE_SNAPSHOT` · `STATE_DELTA` · `MESSAGES_SNAPSHOT` | snapshot–delta | 应用的状态存储 |
| [活动](./activity/) | `ACTIVITY_SNAPSHOT` · `ACTIVITY_DELTA` | snapshot–delta | UI |
| [子代理](./subagents/) | `SUBAGENT_STARTED` · `SUBAGENT_FINISHED` · `SUBAGENT_ERROR` | lifecycle | 客户端自身 |
| [透传](./passthrough/) | `RAW` · `CUSTOM` | standalone | 应用（需显式启用） |

这些家族共包含的三十一种事件类型在[事件模型](../basic/)中列举，其形状由[模式](../schema/)定义。只有运行生命周期对生产者是必需的——其他每个家族都是生产者在有内容要表达时才发出的特性。消费者 MUST 接受它们全部：来自消费者用不上的家族的事件仍然是格式良好的事件，而不是[无法识别的材料](../basic/processing/)。

> [card] [运行与步骤](./lifecycle/)
>
> 一次运行何时开始与结束，以及步骤如何标记它的各个阶段。

> [card] [文本消息](./text-messages/)
>
> 对话本身，在生成时即被流式传输。

> [card] [工具调用](./tool-calls/)
>
> Agent 提出，应用处置。

> [card] [推理](./reasoning/)
>
> 模型的思考，以流式传输，以及携带其往返的加密产物。

> [card] [状态](./state/)
>
> 共享状态与对话，被整体替换和修订。

> [card] [活动](./activity/)
>
> UI 在对话记录之外渲染的结构化进度。

> [card] [子代理](./subagents/)
>
> 归属、所有权、嵌套，以及被委派的工作如何终止。

> [card] [原始事件与自定义事件](./passthrough/)
>
> 逃生通道，及其限制。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/events)
