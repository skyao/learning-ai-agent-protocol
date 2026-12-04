---
title: "Meta 事件"
linkTitle: "Meta 事件"
weight: 30
date: 2026-12-02
description: >
  独立于 Agent 运行的注解与信号。
---

> 独立于 Agent 运行的注解与信号


## 摘要 {#summary}

### 问题陈述 {#problem-statement}

目前，AG-UI 事件与 Agent 运行紧密耦合。对于用户反馈、注解或外部信号，尚无一种标准化的方式将它们附加到事件流上，使其独立于 Agent 的执行生命周期。

### 动机 {#motivation}

我们为 AG-UI 扩展了 **MetaEvents**，这是一类新的事件，可以在事件流的任意位置出现，独立于 Agent 运行。MetaEvents 提供了一种将注解、信号或反馈附加到序列化流上的方式。它们可能来自用户、客户端或外部系统，而不是来自 Agent。示例包括对消息点赞或点踩等反应。

## 状态 {#status}

* **状态**：草案
* **作者**：Markus Ecker ([mail@mme.xyz](mailto:mail@mme.xyz))

## 详细规范 {#detailed-specification}

### 概览 {#overview}

本提案引入：

* 用于旁带注解的新 **MetaEvent** 类型
* 可以出现在流中任意位置的事件
* 对用户反馈、标签和外部注解的支持
* 可扩展的负载结构，用于应用特定数据

## 新类型：MetaEvent {#new-type-metaevent}

```typescript
type MetaEvent = BaseEvent & {
  type: EventType.META
  /**
   * Application-defined type of the meta event.
   * Examples: "thumbs_up", "thumbs_down", "tag", "note"
   */
  metaType: string

  /**
   * Application-defined payload.
   * May reference other entities (e.g., messageId) or contain freeform data.
   */
  payload: Record<string, unknown>
}
```

### 关键特性 {#key-characteristics}

* **独立于运行**：MetaEvents 不绑定任何特定的运行生命周期
* **位置灵活**：可以出现在运行之前、之间或之后
* **来源多样**：可能来自用户、客户端或外部系统
* **可扩展**：应用定义自己的 metaType 值和负载模式

## 实现示例 {#implementation-examples}

### 用户反馈 {#user-feedback}

**点赞：**

```json
{
  "id": "evt_123",
  "ts": 1714063982000,
  "type": "META",
  "metaType": "thumbs_up",
  "payload": {
    "messageId": "msg_456",
    "userId": "user_789"
  }
}
```

**带原因的点踩：**

```json
{
  "id": "evt_124",
  "ts": 1714063985000,
  "type": "META",
  "metaType": "thumbs_down",
  "payload": {
    "messageId": "msg_456",
    "userId": "user_789",
    "reason": "inaccurate",
    "comment": "The calculation seems incorrect"
  }
}
```

### 注解 {#annotations}

**用户备注：**

```json
{
  "id": "evt_789",
  "ts": 1714064001000,
  "type": "META",
  "metaType": "note",
  "payload": {
    "text": "Important question to revisit",
    "relatedRunId": "run_001",
    "author": "user_123"
  }
}
```

**标签分配：**

```json
{
  "id": "evt_890",
  "ts": 1714064100000,
  "type": "META",
  "metaType": "tag",
  "payload": {
    "tags": ["important", "follow-up"],
    "threadId": "thread_001"
  }
}
```

### 外部系统事件 {#external-system-events}

**分析事件：**

```json
{
  "id": "evt_901",
  "ts": 1714064200000,
  "type": "META",
  "metaType": "analytics",
  "payload": {
    "event": "conversation_shared",
    "properties": {
      "shareMethod": "link",
      "recipientCount": 3
    }
  }
}
```

**审核标记：**

```json
{
  "id": "evt_902",
  "ts": 1714064300000,
  "type": "META",
  "metaType": "moderation",
  "payload": {
    "action": "flag",
    "messageId": "msg_999",
    "category": "inappropriate_content",
    "confidence": 0.95
  }
}
```

## 常见的 Meta 事件类型 {#common-meta-event-types}

虽然应用可以定义自己的类型，但以下类型较为常用：

| MetaType | 描述 | 典型负载 |
| - | - | - |
| `thumbs_up` | 正面反馈 | `{ messageId, userId }` |
| `thumbs_down` | 负面反馈 | `{ messageId, userId, reason? }` |
| `note` | 用户注解 | `{ text, relatedId?, author }` |
| `tag` | 分类 | `{ tags[], targetId }` |
| `bookmark` | 稍后保存 | `{ messageId, userId }` |
| `copy` | 内容已复制 | `{ messageId, content }` |
| `share` | 内容已分享 | `{ messageId, method }` |
| `rating` | 数值评分 | `{ messageId, rating, maxRating }` |

## 用例 {#use-cases}

### 用户反馈收集 {#user-feedback-collection}

捕获用户对 Agent 响应的反应，用于质量改进。

### 对话注解 {#conversation-annotation}

允许用户为对话的重要部分添加备注、标签或书签。

### 分析与跟踪 {#analytics-and-tracking}

在不影响 Agent 执行的情况下记录用户交互和行为。

### 内容审核 {#content-moderation}

标记内容以供外部审核系统审查。

### 协作功能 {#collaborative-features}

使多个用户能够对共享对话进行注解或评论。

### 审计追踪 {#audit-trail}

创建所有交互的完整记录，而不仅仅是 Agent 响应。

## 实现考量 {#implementation-considerations}

### 客户端 SDK 变更 {#client-sdk-changes}

TypeScript SDK：

* `@ag-ui/core` 中新增 `MetaEvent` 类型
* 常用 meta 事件类型的辅助函数
* MetaEvent 过滤与查询工具

Python SDK：

* `MetaEvent` 类实现
* 常用类型的 meta 事件构建器
* 事件流过滤能力

## 测试策略 {#testing-strategy}

* MetaEvent 创建与验证的单元测试
* 混合事件流的集成测试
* 高吞吐 meta 事件的性能测试
* 负载验证的安全测试

## 参考资料 {#references}

* [AG-UI 事件文档](../../concepts/events/)
* [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
* [CQRS Pattern](https://martinfowler.com/bliki/CQRS.html)

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/drafts/meta-events)
