---
title: "传输"
linkTitle: "传输"
weight: 30
date: 2026-12-02
description: >
  AG-UI 客户端传输抽象与 HTTP 事件流。
---

> AG-UI 客户端传输抽象与 HTTP 事件流

## 传输 {#transport}

`AGUI.Client` 通过 `IAGUITransport` 把聊天客户端与线上协议分离。
`AGUIChatClient` 构建 `RunAgentInput`，将其传给传输层，
并消费得到的 AG-UI `BaseEvent` 流。

```csharp
using AGUI.Abstractions;
using AGUI.Client;
```

## IAGUITransport

`IAGUITransport` 只有一个方法：

```csharp
public interface IAGUITransport
{
    IAsyncEnumerable<BaseEvent> SendAsync(
        RunAgentInput input,
        CancellationToken cancellationToken);
}
```

输入包含 AG-UI 线程 id、run id、消息历史、工具、状态、
上下文、转发属性，以及用于中断运行的恢复条目。输出
是[事件参考](../../abstractions/events/)中描述的有序 AG-UI 事件流。

## HTTP 传输 {#http-transport}

`AGUIChatClientOptions(HttpClient, endpoint)` 构造函数会在内部创建
内置的 HTTP 传输：

```csharp
using AGUI.Client;
using Microsoft.Extensions.AI;

using HttpClient httpClient = new();
IChatClient client = new AGUIChatClient(new(httpClient, "https://api.example.com/agent"));
```

内置传输以 HTTP `POST` 发送请求，请求体是序列化后的
`RunAgentInput`。响应按 Server-Sent Events 读取，每个
SSE 项都会被反序列化为 `BaseEvent`。

> [!NOTE]
>
> `AGUIHttpTransport` 是 `AGUIChatClientOptions(HttpClient, endpoint)`
> 构造函数使用的内置 HTTP+SSE 实现。大多数应用
> 不需要直接实例化传输。

## 自定义传输 {#custom-transports}

当你想在没有服务端的情况下测试，或使用
不同的传输时，实现 `IAGUITransport`。然后把实现传给 `AGUIChatClient`。

```csharp
using System.Runtime.CompilerServices;
using AGUI.Abstractions;
using AGUI.Client;
using Microsoft.Extensions.AI;

public sealed class InMemoryAGUITransport : IAGUITransport
{
    public List<RunAgentInput> Requests { get; } = [];

    public async IAsyncEnumerable<BaseEvent> SendAsync(
        RunAgentInput input,
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        Requests.Add(input);
        await Task.Yield();

        string threadId = string.IsNullOrEmpty(input.ThreadId) ? "thread_1" : input.ThreadId;
        string runId = string.IsNullOrEmpty(input.RunId) ? "run_1" : input.RunId;

        yield return new RunStartedEvent { ThreadId = threadId, RunId = runId, ProtocolVersion = AGUIProtocol.Version };
        yield return new TextMessageStartEvent { MessageId = "msg_1", Role = AGUIRoles.Assistant };
        yield return new TextMessageContentEvent { MessageId = "msg_1", Delta = "Hello from AG-UI" };
        yield return new TextMessageEndEvent { MessageId = "msg_1" };
        yield return new RunFinishedEvent { ThreadId = threadId, RunId = runId };
    }
}

IAGUITransport transport = new InMemoryAGUITransport();
IChatClient client = new AGUIChatClient(new() { Transport = transport });
```

## 事件转换 {#event-conversion}

传输层返回 AG-UI 协议事件。随后 `AGUIChatClient` 把它们转换成
`ChatResponseUpdate` 值：

* `RUN_STARTED` 建立 AG-UI 线程 id 和 run id。
* 文本消息事件变成流式文本更新。
* 工具调用事件变成 MEAI 函数调用内容。
* 中断结果变成 `ToolApprovalRequestContent` 或
  `InterruptRequestContent`。
* `RUN_ERROR` 变成 `ErrorContent` 更新。它的 `message` 映射到
  `ErrorContent.Message`，可选的 `code` 映射到
  `ErrorContent.ErrorCode`。当事件携带部分 `usage` 时，客户端
  还会发出 `UsageContent` 更新，以便 `ChatResponse.Usage` 包含失败前
  消耗的 token。

每个更新上的 `ResponseId` 对应 AG-UI 的 run id。客户端在产出更新前
会清除 `ConversationId`，这样调用方就会继续向无状态的 AG-UI 服务端
发送完整消息历史。

## 取消 {#cancellation}

`SendAsync` 接收调用方的 `CancellationToken`。自定义传输应在
发送请求和生产事件的过程中观察它：

```csharp
public async IAsyncEnumerable<BaseEvent> SendAsync(
    RunAgentInput input,
    [EnumeratorCancellation] CancellationToken cancellationToken)
{
    cancellationToken.ThrowIfCancellationRequested();

    await Task.Delay(TimeSpan.FromMilliseconds(10), cancellationToken);
    yield return new RunStartedEvent
    {
        ThreadId = input.ThreadId,
        RunId = input.RunId,
        ProtocolVersion = AGUIProtocol.Version,
    };

    cancellationToken.ThrowIfCancellationRequested();
    yield return new RunFinishedEvent { ThreadId = input.ThreadId, RunId = input.RunId };
}
```

## 相关参考 {#related-references}

* [AGUIChatClient](../chat-client/)
* [事件](../../abstractions/events/)
* [核心协议类型](../../abstractions/types/)

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/dotnet/client/transport)
