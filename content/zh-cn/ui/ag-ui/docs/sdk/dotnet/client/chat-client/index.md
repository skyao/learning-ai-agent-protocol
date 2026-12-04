---
title: "AGUIChatClient"
linkTitle: "聊天客户端"
weight: 20
date: 2026-12-02
description: >
  用于消费 AG-UI 端点的 IChatClient 实现。
---

> 用于消费 AG-UI 端点的 IChatClient 实现

## AGUIChatClient

`AGUIChatClient` 是面向 AG-UI 的 `IChatClient` 实现。它把
`ChatMessage` 值和 `ChatOptions` 转换成 `RunAgentInput`，把该输入
发送到 AG-UI 端点，再把返回的事件流转换成
`ChatResponseUpdate` 值。

```csharp
using AGUI.Client;
using Microsoft.Extensions.AI;
```

> [!NOTE]
>
> .NET 客户端没有定义与 `AbstractAgent` 等价的类型。集成
> 点是 `Microsoft.Extensions.AI.IChatClient`。

## 构造 {#construction}

从 `AGUIChatClientOptions` 创建客户端。最简单的方式使用
`HttpClient` 和 AG-UI 端点 URL 构建内置的 HTTP 传输：

```csharp
using AGUI.Client;
using Microsoft.Extensions.AI;

HttpClient httpClient = new();
IChatClient client = new AGUIChatClient(new(httpClient, "https://api.example.com/agent"));
```

`AGUIChatClient` 只有一个构造函数，接收 `AGUIChatClientOptions`：

```csharp
new AGUIChatClient(AGUIChatClientOptions options);
```

`AGUIChatClientOptions` 承载传输以及可选的序列化器设置：

```csharp
public sealed class AGUIChatClientOptions
{
    public AGUIChatClientOptions();
    public AGUIChatClientOptions(HttpClient httpClient, string endpoint); // builds the HTTP transport
    public required IAGUITransport Transport { get; init; }
    public JsonSerializerOptions? JsonSerializerOptions { get; init; }
}
```

当你需要为测试或替代线上协议使用自定义传输时，直接设置
`Transport`。参见[传输](../transport/)。
配置的 `JsonSerializerOptions` 也会在转换 MEAI 消息
内容时使用，包括 `AIContent.AdditionalProperties` 中的自定义 CLR 值。

## 流式响应 {#streaming-responses}

`GetStreamingResponseAsync` 把 AG-UI 输出作为 MEAI
`ChatResponseUpdate` 对象流式返回：

```csharp
using AGUI.Client;
using Microsoft.Extensions.AI;

using HttpClient httpClient = new();
IChatClient client = new AGUIChatClient(new(httpClient, "https://api.example.com/agent"));

List<ChatMessage> messages =
[
    new(ChatRole.User, "Explain AG-UI in one paragraph"),
];

await foreach (ChatResponseUpdate update in client.GetStreamingResponseAsync(
    messages,
    options: null,
    cancellationToken: CancellationToken.None))
{
    if (!string.IsNullOrEmpty(update.Text))
    {
        Console.Write(update.Text);
    }
}
```

在内部，客户端把 AG-UI 事件流转换回
`ChatResponseUpdate` 对象。文本事件变成文本增量，工具调用事件
变成 MEAI 工具调用内容，生命周期事件仍可通过
`RawRepresentation` 获取。

## 非流式响应 {#non-streaming-responses}

`GetResponseAsync` 也已实现。它消费流式响应并
返回最终的 `ChatResponse`：

```csharp
ChatResponse response = await client.GetResponseAsync(
    messages,
    cancellationToken: CancellationToken.None);

Console.WriteLine(response.Text);
```

## 无状态与 ConversationId {#statelessness-and-conversationid}

`AGUIChatClient` 是无状态的。它在每一轮发送完整的消息历史，
并且从不在返回的更新上暴露 `ConversationId`。

这是有意为之。在 `Microsoft.Extensions.AI` 中，非空的 `ConversationId`
表示由服务管理的对话。Agent 包装器随后可能只在下一次请求中发送
新的消息增量。而在与无状态的 AG-UI 服务端通信时，这会导致历史被截断。

请改用以下标识符：

* `ChatResponseUpdate.ResponseId` 是 AG-UI 的 run id。
* `update.RawRepresentation as RunStartedEvent` 暴露来自 `RUN_STARTED` 事件的
  AG-UI `ThreadId` 和 `RunId`。
* `update.AdditionalProperties["agui_thread_id"]` 也在 `RUN_STARTED` 更新上
  包含解析后的 AG-UI 线程 id。

```csharp
using AGUI.Abstractions;
using Microsoft.Extensions.AI;

static (string? ThreadId, string? RunId) GetAGUIIds(
    IEnumerable<ChatResponseUpdate> updates)
{
    RunStartedEvent? started = updates
        .Select(update => update.RawRepresentation)
        .OfType<RunStartedEvent>()
        .FirstOrDefault();

    return (started?.ThreadId, started?.RunId);
}
```

> [!WARNING]
>
> 不要把 `ConversationId` 当作 AG-UI 的对话状态。每一轮都传递完整的消息
> 历史，并使用 AG-UI 的线程/运行 id 进行线上层级的关联。

## 线程连续性 {#thread-continuity}

要维持稳定的 AG-UI 线程，请在多轮之间复用同一个 `ChatOptions` 实例。
客户端会把解析后的线程 id 固定到该 options 实例上，而不会
设置 `ConversationId`。

若需要显式继续或分支，请通过 `ChatOptions.RawRepresentationFactory` 设置
`RunAgentInput.ThreadId` 和 `RunAgentInput.ParentRunId`。
这是 AG-UI 原生的线上字段控制方式：

```csharp
using AGUI.Abstractions;
using Microsoft.Extensions.AI;

List<ChatResponseUpdate> firstTurn = [];
await foreach (ChatResponseUpdate update in client.GetStreamingResponseAsync(
    [new ChatMessage(ChatRole.User, "Hello, tell me about serialization")],
    cancellationToken: CancellationToken.None))
{
    firstTurn.Add(update);
    Console.Write(update.Text);
}

RunStartedEvent? runStarted = firstTurn
    .Select(update => update.RawRepresentation)
    .OfType<RunStartedEvent>()
    .FirstOrDefault();

ChatOptions followUpOptions = new()
{
    RawRepresentationFactory = _ => new RunAgentInput
    {
        ThreadId = runStarted?.ThreadId ?? string.Empty,
        ParentRunId = runStarted?.RunId,
    },
};

await foreach (ChatResponseUpdate update in client.GetStreamingResponseAsync(
    [new ChatMessage(ChatRole.User, "Tell me more about event compaction")],
    followUpOptions,
    CancellationToken.None))
{
    Console.Write(update.Text);
}
```

> [!TIP]
>
> 当你希望下一个请求从之前的运行分支出时，使用 `ParentRunId`。
> 如果只需要在同一线程上继续，可以省略它。

## 中断与审批 {#interrupts-and-approvals}

当 AG-UI 服务端以中断结果结束一次运行时，客户端
会把该暂停呈现为 MEAI 内容：

* 工具调用审批变成 `ToolApprovalRequestContent`。
* 其他中断变成 `InterruptRequestContent`。

调用方追加一条响应消息并发送下一个请求。客户端
从最新消息中提取 `ToolApprovalResponseContent` 和 `InterruptResponseContent`，
并把它们作为 `RunAgentInput.Resume` 发送。

```csharp
using AGUI.Abstractions;
using Microsoft.Extensions.AI;

List<ChatMessage> messages =
[
    new(ChatRole.User, "Delete the generated files"),
];

ChatResponse firstResponse = await client.GetResponseAsync(
    messages,
    cancellationToken: CancellationToken.None);

ToolApprovalRequestContent? approval = firstResponse.Messages
    .SelectMany(message => message.Contents)
    .OfType<ToolApprovalRequestContent>()
    .FirstOrDefault();

if (approval?.ToolCall is FunctionCallContent toolCall)
{
    messages.AddRange(firstResponse.Messages);
    messages.Add(new ChatMessage(ChatRole.User,
    [
        new ToolApprovalResponseContent(approval.RequestId, approved: true, toolCall),
    ]));

    ChatResponse resumed = await client.GetResponseAsync(
        messages,
        cancellationToken: CancellationToken.None);

    Console.WriteLine(resumed.Text);
}
```

对于非工具中断，使用 `InterruptResponseContent` 作出响应：

```csharp
using System.Text.Json;
using AGUI.Abstractions;
using Microsoft.Extensions.AI;

static ChatMessage CreateInterruptResponse(InterruptRequestContent request)
{
    using JsonDocument payload = JsonDocument.Parse("""{"approved":true}""");

    return new ChatMessage(ChatRole.User,
    [
        new InterruptResponseContent(request.RequestId)
        {
            Payload = payload.RootElement.Clone(),
        },
    ]);
}
```

`InterruptResponseContent.Metadata` 可选地携带关于响应的
信封数据——证明该决定未被篡改的签名、路由键
——这与 `Payload` 不同，后者是 Agent 所请求的答案。客户端
会把它复制到恢复条目的 `metadata` 上，托管层会在
`InterruptResponseContent` 上把它交还给服务端管道；参见
[元数据](../../../../concepts/metadata/#resume-entries)。

```csharp
new InterruptResponseContent(request.RequestId)
{
    Payload = payload.RootElement.Clone(),
    Metadata = JsonDocument.Parse(
        """{"definitionId":"review-plan","key":"afterModel-review"}""")
        .RootElement.Clone(),
}
```

## 相关参考 {#related-references}

* [传输](../transport/)
* [事件](../../abstractions/events/)
* [核心协议类型](../../abstractions/types/)

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/dotnet/client/chat-client)
