---
title: "HTTP + Server-Sent Events"
linkTitle: "HTTP + SSE"
weight: 130
date: 2026-12-02
description: >
  默认绑定：一次携带运行输入的 POST，一个承载本次运行的 text/event-stream——1.0。
---

默认绑定。应用把运行输入 POST 到 Agent 的端点；响应是一个承载该运行的 [Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html) 流。

## 请求 {#request}

* 客户端向 Agent 端点发送 `POST`。主体是作为单个 JSON 对象的 [`RunAgentInput`](../../run-input/)，UTF-8 编码，`Content-Type: application/json`。
* 客户端发送 `Accept: text/event-stream`（当它也能消费该绑定时，追加 [protobuf 媒体类型](../http-protobuf/)）。

## 响应 {#response}

* 一次开始的运行以 `200` 和 `Content-Type: text/event-stream` 作答。
* 每个 SSE 事件的 `data` 载荷恰好是一个协议事件的 JSON 对象——绝不多于一个，也绝不是片段。多行 `data:` 字段按 SSE 的规定拼接。
* 生产者 MUST 用 LF（`\n`）行尾为流分帧。SSE 语法也允许 CR 和 CRLF，但此绑定固定为每个消费者都已知能解析的那一种形式；消费者 MAY 额外接受完整语法。
* 消费者 MUST 忽略 `data` 之外的 SSE 字段（`event:`、`id:`、`retry:`），并且 MUST 容忍 SSE 注释行（`: keep-alive`），生产者 MAY 以任意频率发送它们。
* 生产者在最后一次运行的终止事件之后关闭响应体。一次 POST 承载一个请求；当生产者在所请求运行之前重放线程历史时，一个响应 MAY 仍然承载[多次运行](../../../events/lifecycle/#several-runs-on-one-stream)——按照[绑定契约](../#the-binding-contract)，不会为这些运行传输进一步的输入。

## 错误 {#errors}

* 在运行开始前被拒绝的输入——格式错误的 JSON、验证失败、认证被拒——是一个没有事件流的 HTTP 错误状态。运行从未开始。
* 流开启之后的失败在流内以 `RUN_ERROR` 传输。HTTP 状态已经发出，无法更改；消费者 MUST NOT 仅凭 `200` 就推断成功。
* 在没有终止事件的情况下断开的连接是一次[被截断的运行](../#truncation)。

## 无恢复 {#no-resumption}

该绑定没有流恢复：SSE 的 `Last-Event-ID` 机制不被使用，断开的流无法重新进入。重新运行是一次带有新 `runId` 的新运行，其输入携带消费者所保留的任何内容。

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

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/basic/transports/http-sse)
