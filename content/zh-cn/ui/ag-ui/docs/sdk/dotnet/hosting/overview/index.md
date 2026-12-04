---
title: "概述"
linkTitle: "服务端概览"
weight: 10
date: 2026-12-02
description: >
  服务端适配器包概览，介绍 AGUI.Server 如何把 IChatClient 流转换为 AG-UI 事件。
---

> 服务端适配器包概览

## AGUI.Server

`AGUI.Server` 是 AG-UI 的 .NET 服务端适配器。它把
`Microsoft.Extensions.AI.IChatClient` 流转换为 AG-UI 协议事件，因此你可以
把任何聊天客户端暴露为 AG-UI 端点，该端点接受 `RunAgentInput` 并向
前端 UI 流式发送 AG-UI 事件。

```bash
dotnet add package AGUI.Server
```

## 核心理念 {#the-core-idea}

你不需要学习新的 Agent 编程模型。你托管的是一个 `IChatClient`。

这个包把 AG-UI 请求体适配为 `Microsoft.Extensions.AI`
消息和选项，调用你的聊天客户端，然后把流式返回的
`ChatResponseUpdate` 值转换回 AG-UI 协议事件。

## 依赖项 {#what-it-depends-on}

`AGUI.Server` 有意保持精简：

* 来自 `AGUI.Abstractions` 的 [AG-UI 协议类型](../../abstractions/events/)
* `Microsoft.Extensions.AI.Abstractions`

它与框架无关：不依赖 ASP.NET Core 或任何 Web
框架。你可以把适配器托管在自己选择的 Web 框架中（示例和文档使用
ASP.NET Core）。它也不依赖 .NET AG-UI 客户端包。服务端和客户端包
共享协议类型，但保持独立。

> [!NOTE]
>
> 服务端包的目标框架为 `net10.0`、`net9.0` 和 `net8.0`。

## 托管层负责的内容 {#what-the-hosting-layer-handles}

托管层为你处理协议细节：

* 把 `RunAgentInput.Messages` 转换为 `ChatMessage` 值
* 把 `RunAgentInput.Resume` 转换为 MEAI 的审批和中断响应
  内容，将 payload——以及对于非工具中断，元数据——带到
  `InterruptResponseContent` 上
* 在 `ChatOptions` 上安装客户端声明的工具
* 把原始输入存储在
  `ChatOptions.AdditionalProperties[AGUIConstants.RunAgentInputKey]` 下
* 发出 `RUN_STARTED` 和终止性的 `RUN_FINISHED` 结果
* 把文本、推理、工具调用、工具结果、状态、原始事件和
  中断映射为 AG-UI 事件
* 把结果作为 Server-Sent Events 流式发送

## 验证与框架归属 {#verification-and-framework-ownership}

服务端测试验证 `RunAgentInput` 会变成 `ChatMessage` 和
`ChatOptions`，恢复载荷会变成标准 MEAI 响应内容，生命周期
事件会被发出，流式 `ChatResponseUpdate` 值会变成预期的文本、
推理、工具、状态、原始、自定义和中断事件。原始
AG-UI 事件（包括 `RUN_ERROR`）在通过
`ChatResponseUpdate.RawRepresentation` 提供时会透传。

```bash
cd sdks/dotnet
dotnet test tests/AGUI.Server.UnitTests/
dotnet test tests/AGUI.Hosting.AspNetCore.IntegrationTests/
```

SDK 负责共享的 AG-UI 与 `Microsoft.Extensions.AI` 桥接。
框架特定的映射归属于使用该框架的一方。例如，
Microsoft Agent Framework 可以使用 `AGUI.Server` 完成通用桥接，然后
通过 `AGUIStreamOptions` 或原始 AG-UI 事件映射它自己的工作流、步骤和
Agent 事件。

## 服务端与客户端配合使用 {#server-and-client-together}

在构建 AG-UI 服务端时使用 `AGUI.Server`。当 .NET 代码需要把
AG-UI 端点作为 `IChatClient` 消费时，使用
[AGUI.Client](../../client/overview/)。

> [card] [端点](../endpoints/)
>
> 构建标准的 ASP.NET Core AG-UI 端点

> [card] [可扩展性](../extensibility/)
>
> 使用 AGUIStreamOptions 自定义流转换

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/dotnet/hosting/overview)
