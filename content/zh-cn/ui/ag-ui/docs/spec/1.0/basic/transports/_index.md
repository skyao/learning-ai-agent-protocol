---
title: "传输"
linkTitle: "传输"
weight: 120
date: 2026-12-02
description: >
  传输必须提供什么才能承载 AG-UI，以及标准绑定——1.0。
---

协议语义在每种传输上都完全相同。传输是一种**绑定**：它定义[运行输入](../run-input/)如何投递、事件如何分帧和编码，以及流如何终止或失败。它不定义事件的含义——[事件模式](../patterns/)和[处理模型](../processing/)在每种绑定上都相同。

## 绑定契约 {#the-binding-contract}

绑定 MUST 提供：

* **有序、完整地投递**一次运行的事件，按生产者发出的顺序。协议的顺序就是到达顺序；一种可能重排或丢弃事件的传输，若无恢复这两者的层，便无法承载 AG-UI。
* **投递开启交换的 `RunAgentInput`**，且先于任何事件。一个继续承载[更多运行](../../events/lifecycle/#several-runs-on-one-stream)的流——即重放一个线程——不会为它们投递进一步的输入：那些运行是生产者对历史的重述，每个 `RUN_STARTED` MAY 携带自己的 `input` 回显。
* **一个消费者能区别于截断的终止信号**：在终止事件之后干净结束的流是已关闭的运行，而没有终止事件就断掉的连接是被截断的运行。
* **一条针对被拒绝输入的错误路径**——结构无效的 `RunAgentInput` 在 `RUN_STARTED` 之前、在流之外被拒绝。

认证和授权是绑定与应用的属性，而不是协议的属性：AG-UI 不定义任何凭据，绑定携带其通道所用的任何东西（HTTP 认证、环境中的进程身份，或者什么都没有）。

## 标准绑定 {#standard-bindings}

1. [HTTP + Server-Sent Events](./http-sse/)：运行输入是一次 HTTP POST；事件以携带 JSON 的 SSE 帧流式返回。
2. [HTTP + Protobuf](./http-protobuf/)：同样的 POST，通过内容协商得到由长度前缀 protobuf 帧组成的二进制响应。

两种绑定共享请求那一半；它们只在响应编码上不同，由内容协商选择。一个使用 HTTP 的实现 MUST 支持 SSE 绑定；protobuf 绑定是 OPTIONAL 的。

## 截断 {#truncation}

消费者的流若在没有终止事件的情况下结束，就是一次被截断的运行：生产者可能仍在继续，但这个消费者永远不会看到其余部分。被截断的运行没有结果。消费者 MUST NOT 为它合成 `RUN_FINISHED`，并且 MUST NOT 报告它已成功；运行在中断之前投递的一切仍然是已投递的。除此之外是否以及如何呈现截断——让运行保持未解决，或抛出一个合成失败——是消费者自己的事务；重新运行是一次带有新 `runId` 的新运行。

## 自定义传输 {#custom-transports}

实现 MAY 通过其他通道承载 AG-UI——WebSocket、消息总线、进程内管道。自定义传输 MUST 保留事件模型、事件模式和处理规则，并且 MUST 满足上述绑定契约。它 SHOULD 记录其分帧、输入投递以及终止和错误信号，以促进互操作性。

承载 JSON 的自定义传输 SHOULD 完全像 SSE 绑定那样分帧——每帧一个事件对象——而不是发明新的信封：SSE 绑定的分帧就是协议的 JSON 分帧，只有它的 HTTP 机制是 HTTP 特有的。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/basic/transports)
