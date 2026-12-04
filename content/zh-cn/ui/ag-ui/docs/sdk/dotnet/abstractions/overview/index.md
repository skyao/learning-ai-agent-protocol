---
title: "概述"
linkTitle: "概述"
weight: 10
date: 2026-12-02
description: >
  AG-UI .NET SDK 中的协议类型。
---

> AG-UI .NET SDK 中的协议类型

## AGUI.Abstractions

`AGUI.Abstractions` 是 AG-UI .NET SDK 的协议类型包。它定义了 AG-UI 客户端和服务端共享的事件、消息、工具、上下文、能力、中断和序列化类型。

```bash
dotnet add package AGUI.Abstractions
```

该包对 HTTP、ASP.NET Core 或特定的 Agent 运行时不做任何假设。它是 `@ag-ui/core` 的 .NET 兄弟包：为事件流和请求负载提供稳定的传输类型。

> [!NOTE]
>
> `AGUI.Abstractions` 面向 `net10.0`、`net9.0`、`net8.0`、
> `netstandard2.0` 和 `net472`。它与 AOT 兼容：可序列化的协议类型注册在
> 源生成的 `AGUIJsonSerializerContext` 中。

## SDK 包 {#sdk-packages}

.NET SDK 被拆分为多个小包，以便协议类型、传输格式、客户端代码和服务端代码可以独立采用。

| 包 | 用途 |
| - | - |
| `AGUI.Abstractions` | 协议事件、消息、工具、能力、中断和 JSON 序列化。 |
| `AGUI.Formatting` | 事件流格式化器抽象和 Server-Sent Events 支持。 |
| `AGUI.Protobuf` | Protobuf 事件流格式化和二进制协议支持。 |
| `AGUI.Client` | 用于消费 AG-UI 端点的 HTTP 客户端和 `IChatClient` 实现。 |
| `AGUI.Server` | 从 `ChatResponseUpdate` 流到 AG-UI 事件的、与框架无关的适配器。 |

## 传输格式与一致性 {#wire-formats-and-parity}

基于 Server-Sent Events 的 JSON 是全保真的事件流。`AGUI.Formatting` 定义了事件流格式化器契约和 SSE 支持。`AGUI.Protobuf` 为共享 proto 模式支持的协议子集增加了二进制事件流格式化。

协议一致性从 `AGUI.Abstractions` 开始。当 TypeScript 参考 SDK 新增或更改某个传输类型时，相应的 .NET 事件、消息、工具或能力类型应随 `AGUIJsonSerializerContext` 和兼容性测试夹具一起更新。每当协议变更新增或更改 .NET 类型时，公共 API 跟踪文件也应更新。

```bash
cd sdks/dotnet
dotnet test tests/AGUI.Abstractions.UnitTests/
dotnet test tests/AGUI.Formatting.UnitTests/
dotnet test tests/AGUI.Protobuf.UnitTests/
```

## 类型 {#types}

表示协议构建块的核心数据结构：

* [RunAgentInput](../types/#runagentinput) - 运行 Agent 的输入负载
* [消息类型](../types/#message-types) - 会话、工具、活动和推理消息
* [AGUIContext](../types/#context) - 提供给 Agent 的上下文信息
* [AGUITool](../types/#tool) - 带 JSON Schema 参数的工具定义
* [AgentCapabilities](../types/#agentcapabilities) - 结构化的能力声明

> [card] [类型参考](../types/)
>
> `AGUI.Abstractions` 中协议类型的完整文档

> [card] [多模态输入](../multimodal-inputs/)
>
> 用于文本、图像、音频、视频、文档和二进制输入的用户消息内容片段

## 事件 {#events}

事件驱动 Agent 与前端之间的通信：

* [生命周期事件](../events/#lifecycle-events) - 运行与步骤跟踪
* [文本消息事件](../events/#text-message-events) - 助手消息流式传输
* [工具调用事件](../events/#tool-call-events) - 函数调用生命周期
* [状态管理事件](../events/#state-management-events) - Agent 状态和消息快照
* [推理事件](../events/#reasoning-events) - 推理流支持
* [活动事件](../events/#activity-events) - 结构化进度与瞬态 UI 状态
* [特殊事件](../events/#special-events) - 原始事件与自定义事件

> [card] [事件参考](../events/)
>
> `AGUI.Abstractions` 中所有事件类型的完整文档

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/dotnet/abstractions/overview)
