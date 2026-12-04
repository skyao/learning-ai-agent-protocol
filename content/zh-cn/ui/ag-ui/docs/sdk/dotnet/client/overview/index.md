---
title: "概述"
linkTitle: "客户端概览"
weight: 10
date: 2026-12-02
description: >
  客户端包概览，介绍 AGUI.Client 如何把 AG-UI 端点适配为标准的 IChatClient。
---

> 客户端包概览

## AGUI.Client

AG-UI .NET 客户端 SDK 把 AG-UI 端点适配为标准的
`Microsoft.Extensions.AI.IChatClient` 抽象。`AGUI.Client` 没有引入新的
Agent 基类，而是让 .NET 应用像使用其他任何聊天模型一样使用 AG-UI 服务端。

```bash
dotnet add package AGUI.Client
```

> [!NOTE]
>
> 如果你已经在使用 `Microsoft.Extensions.AI`，那么 AG-UI 服务端不过是另一个
> `IChatClient`。

## AGUIChatClient

`AGUIChatClient` 是这个包中的主要类型。它封装 AG-UI 的
HTTP+SSE 端点，并同时暴露 `IChatClient` 的 `GetStreamingResponseAsync` 和
`GetResponseAsync`。

* [构造](../chat-client/#construction) - 从 `HttpClient`
  和端点创建客户端，或从自定义传输创建
* [流式响应](../chat-client/#streaming-responses) - 把
  AG-UI 事件作为 `ChatResponseUpdate` 值消费
* [无状态行为](../chat-client/#statelessness-and-conversationid) -
  每一轮都发送完整消息历史
* [线程连续性](../chat-client/#thread-continuity) - 从之前的
  运行中保持稳定的线程或分支
* [中断与审批](../chat-client/#interrupts-and-approvals) -
  使用标准 MEAI 内容类型处理服务端暂停

> [card] [AGUIChatClient 参考](../chat-client/)
>
> 通过 Microsoft.Extensions.AI 的 IChatClient API 消费 AG-UI 端点

## 传输 {#transport}

客户端包包含一个小的传输抽象，用于发送
`RunAgentInput` 请求并接收 AG-UI 事件流。默认路径
使用 HTTP POST 和 Server-Sent Events；自定义传输适用于测试或
非 HTTP 环境。

* [IAGUITransport](../transport/#iaguitransport) - `AGUIChatClient`
  使用的传输接口
* [HTTP 传输](../transport/#http-transport) - 内置的
  HTTP+SSE 行为
* [自定义传输](../transport/#custom-transports) - 接入
  内存中或其他线上协议

> [card] [传输参考](../transport/)
>
> 理解 AG-UI 客户端传输契约与 HTTP 事件流

## 设计上无状态 {#stateless-by-design}

从 .NET 客户端的角度看，AG-UI 端点是无状态的。每个请求
都会发送完整的消息历史，返回的 `ChatResponseUpdate` 对象不会
暴露 `ConversationId`。更新通过 `ResponseId` 关联，它映射
到 AG-UI 的 run id。AG-UI 线程 id 可以从 `RUN_STARTED`
事件获取，也可以读取 `AdditionalProperties["agui_thread_id"]`。

关于线上传输的协议类型，请参阅
[.NET 事件参考](../../abstractions/events/)。

## 客户端验证 {#client-verification}

客户端测试保护 `Microsoft.Extensions.AI` 与
AG-UI 之间的转换。它们验证 `ChatMessage` 历史会变成 AG-UI 消息，
`ChatOptions.Tools` 会变成 AG-UI 工具，调用方提供的 AG-UI 上下文、
转发属性以及恢复载荷都会被保留，并且 `RUN_ERROR`
事件会变成 MEAI 的 `ErrorContent` 更新。

它们还保护无状态对话契约：线程和运行
标识符通过 AG-UI 字段保留，返回的更新会清除
`ConversationId`，服务端工具调用会被标记为信息性内容，这样
.NET 客户端就不会在本地执行它们。

```bash
cd sdks/dotnet
dotnet test tests/AGUI.Client.UnitTests/
dotnet test tests/AGUI.CrossLanguage.IntegrationTests/
```

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/dotnet/client/overview)
