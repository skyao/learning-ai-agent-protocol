---
title: "HTTP + Server-Sent Events"
linkTitle: "HTTP + SSE"
weight: 130
date: 2026-12-02
description: >
  默认绑定：一个携带运行输入的 POST，一个承载运行的 text/event-stream——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前还没有 SDK 实现它。当前发布版是
> [1.0](../../../../1.0/)；关于草案改动了什么，参见[关键变更](../../../changelog/)。

默认绑定。应用把运行输入 POST 到 Agent 的
端点；响应是一个
[Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
流，承载该运行。

## 请求 {#request}

* 客户端向 Agent 端点发送 `POST`。主体是
  [`RunAgentInput`](../../run-input/)，即单个 JSON 对象，
  UTF-8 编码，带有 `Content-Type: application/json`。
* 客户端发送 `Accept: text/event-stream`（当其也能消费
  [protobuf 媒体类型](../http-protobuf/)时一并加上）。

## 响应 {#response}

* 成功开始的运行以 `200` 和 `Content-Type: text/event-stream` 应答。
* 每个 SSE 事件的 `data` 载荷恰好是一个协议事件，表示为 JSON
  对象——绝不多于一个，绝不是片段。多行 `data:` 字段
  按 SSE 规定拼接。
* 生产者必须用 LF（`\n`）行尾为流分帧。SSE
  语法也允许 CR 和 CRLF，但此绑定固定为每个
  消费者都已知能解析的那一种形式；消费者可以额外接受完整
  语法。
* 消费者必须忽略 `data` 以外的 SSE 字段（`event:`、`id:`、
  `retry:`），并且必须容忍 SSE 注释行（`: keep-alive`），生产者可以
  以任意频率发送它们。
* 生产者在最后一个运行的终止事件之后关闭响应体。
  一次 POST 携带一个请求；不过一个响应可以承载
  [多个运行](../../../events/lifecycle/#several-runs-on-one-stream)，
  当生产者在所请求运行之前重放线程历史时——按照
  [绑定契约](../#the-binding-contract)，不会为这些运行传输更多输入。

## 错误 {#errors}

* 在运行开始前被拒绝的输入——畸形 JSON、验证失败、
  认证被拒——是 HTTP 错误状态，没有事件流。该运行从未
  开始。
* 流打开后的失败在流内以 `RUN_ERROR` 传输。HTTP
  状态已经发送，无法更改；消费者不得仅凭 `200`
  推断成功。
* 没有终止事件就断开的连接是
  [被截断的运行](../#truncation)。

## 不支持恢复 {#no-resumption}

该绑定没有流恢复：不使用 SSE 的 `Last-Event-ID` 机制，
断开的流无法重新进入。重新运行是一次带有新 `runId` 的新运行，
其输入携带消费者保留的任何内容。

## 示例 {#example}

```
POST /agent HTTP/1.1
Content-Type: application/json
Accept: text/event-stream

{"threadId":"thr-1","runId":"run-1","messages":[…]}

HTTP/1.1 200 OK
Content-Type: text/event-stream

data: {"type":"RUN_STARTED","threadId":"thr-1","runId":"run-1"}

data: {"type":"TEXT_MESSAGE_START","messageId":"msg-1","role":"assistant"}

data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"msg-1","delta":"Hello."}

data: {"type":"TEXT_MESSAGE_END","messageId":"msg-1"}

data: {"type":"RUN_FINISHED","threadId":"thr-1","runId":"run-1"}
```

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/basic/transports/http-sse)
