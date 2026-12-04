---
title: "文本消息"
linkTitle: "文本消息"
weight: 190
date: 2026-12-02
description: >
  从 Agent 到用户的流式对话文本——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前尚无任何 SDK
> 实现它。当前发布版本是
> [1.0](../../../1.0/)；草案改动了什么，见[关键变更](../../changelog/)。

文本消息就是对话本身：用户读到的文字。生产者每生成一条消息就流式发送它，这样 UI 可以在文本到达时即渲染，而不必等消息完成。

## 用户交互模型 {#user-interaction-model}

文本消息通常渲染为聊天记录，每条消息随其内容流式到达而逐步出现。协议不强制任何特定的呈现方式——消费者 MAY 缓冲整条消息后再显示，也可以逐 token 渲染。

## 事件 {#events}

文本消息遵循[流式模式](../../basic/patterns/streaming/)，通过 `messageId` 匹配。该模式的规则——内容之前先开启、运行结束之前关闭、不得重新开启已开启的 id——按其原文适用。

### `TEXT_MESSAGE_START`

开启一条消息。

```json
{
  "type": "TEXT_MESSAGE_START",
  "messageId": "msg-1",
  "role": "assistant"
}
```

* `role` 是 OPTIONAL 的；role 缺失表示 `assistant`。role 可取的值为[模式](../../schema/#textmessagerole)所定义。
* `name` 是 OPTIONAL 的，用于在 role 内标识说话者，供区分多个说话者的生产者使用。

### `TEXT_MESSAGE_CONTENT`

扩展已开启的消息。`delta` 携带消息文本的下一段；各增量按到达顺序拼接。

```json
{
  "type": "TEXT_MESSAGE_CONTENT",
  "messageId": "msg-1",
  "delta": "Hello, world."
}
```

### `TEXT_MESSAGE_END`

关闭消息。已关闭的消息是关闭的，而非封缄的：生产者 MAY 用新的 `TEXT_MESSAGE_START` 重新开启同一个 `messageId`，消息继续，后续内容追加到已有的内容之后。重新开启的 `TEXT_MESSAGE_START` MUST 与它重新开启的消息一致——相同的所有者、相同的 `role`、相同的 `name`；消息已确立的值继续有效，消费者不必检测不一致。稍后的 [`MESSAGES_SNAPSHOT`](../state/) 也可以整体重述该消息。任何事件都无法做到的是以其他任何方式改变已关闭消息的内容。

> [!NOTE]
>
> 在一次运行内，不同所有者下的重新开启正是[子代理规则](../subagents/)已经拒绝的归属不匹配。跨运行时，消费者的所有权跟踪已经重置，这就是不要求检测跨运行不匹配的原因——无论哪种情况，生产者的义务都相同。

### `TEXT_MESSAGE_CHUNK`

紧凑写法。消费者 MUST 按[流式模式](../../basic/patterns/streaming/#the-chunked-form)的规定将分块展开为上述三种事件，包括首分块要求和冲突重复规则。

## 消息流 {#message-flow}

```mermaid
sequenceDiagram
    participant Agent
    participant Client
    participant UI

    Agent->>Client: TEXT_MESSAGE_START (msg-1, assistant)
    Client->>UI: 新消息出现
    loop 流式传输
        Agent->>Client: TEXT_MESSAGE_CONTENT (delta)
        Client->>UI: 文本增长
    end
    Agent->>Client: TEXT_MESSAGE_END (msg-1)
    Client->>UI: 消息完成
```

## 数据类型 {#data-types}

事件形状由[模式参考](../../schema/)定义：
[`TextMessageStartEvent`](../../schema/#textmessagestartevent)、[`TextMessageContentEvent`](../../schema/#textmessagecontentevent)、[`TextMessageEndEvent`](../../schema/#textmessageendevent)、
[`TextMessageChunkEvent`](../../schema/#textmessagechunkevent)。组装后的消息按 role 以 [`AssistantMessage`](../../schema/#assistantmessage)、[`UserMessage`](../../schema/#usermessage)、[`SystemMessage`](../../schema/#systemmessage) 或 [`DeveloperMessage`](../../schema/#developermessage) 出现在对话历史中。

一条消息的任意事件上的元数据，按[元数据规则](../../basic/metadata/)合并进该消息：逐 key 进行，最后写入者胜出。

## 错误处理 {#error-handling}

对未开启的 `messageId` 发送 `TEXT_MESSAGE_CONTENT` 或 `TEXT_MESSAGE_END`，或对已开启的 `messageId` 发送 `TEXT_MESSAGE_START`，都是格式错误的序列，对运行是致命的。运行结束时仍处于打开状态的消息同样是违规。这些是[流式模式](../../basic/patterns/streaming/)的规则；文本消息的任何内容都不会使其放宽。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/events/text-messages)
