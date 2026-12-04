---
title: "A2A 更新的投递：轮询、流式、推送"
linkTitle: "更新的投递"
weight: 60
date: 2026-12-04
description: >
  客户端怎么知道任务有了进展：轮询 GetTask、SSE 流式、Webhook 推送通知
---

## 三种方式

| | 轮询 | 流式 | 推送通知 |
|---|---|---|---|
| 操作 | `GetTask` | `SendStreamingMessage`、`SubscribeToTask` | 四个推送配置操作，加上 Agent 主动 POST |
| 连接 | 客户端反复请求 | 客户端保持一个长连接 | 客户端不保持连接，要有一个能被访问到的 HTTP 端点 |
| 延迟 | 高 | 低 | 低 |
| 需要声明的能力 | 无 | `capabilities.streaming` | `capabilities.pushNotifications` |
| 适合 | 简单集成、更新不频繁、客户端在防火墙后 | 交互式应用、实时看板 | 服务器之间、很长的任务、事件驱动架构 |

三种可以组合：用流式拿实时进度，同时注册一个推送通知兜底，断线后再用 `GetTask` 拿最终结果。

## 流式

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 远程 Agent
    C->>S: POST /message:stream
    S-->>C: data: {"task": {... "state": "TASK_STATE_WORKING"}}
    S-->>C: data: {"artifactUpdate": {... 第 1 块}}
    S-->>C: data: {"artifactUpdate": {... "append": true, "lastChunk": true}}
    S-->>C: data: {"statusUpdate": {... "state": "TASK_STATE_COMPLETED"}}
    Note over C,S: 任务进入终态，流关闭
```

规则：

- **流的形状只有两种**：要么只有一条 Message 然后立刻关闭；要么先是一个 Task，然后是零个或多个状态更新和产物更新，直到任务进入终态或中断态时关闭
- 事件**必须按产生的顺序**投递，不能重排
- 关闭前**可以**再发一次完整的 Task 快照
- 同一个任务可以有**多个并发的流**（多个客户端、或同一客户端重连）。每个流收到相同的事件、相同的顺序；关闭一个流不影响别的流，**任务的生命周期独立于任何一个流**

### 断线重连：SubscribeToTask

断线后用 `SubscribeToTask` 重新接上。规范要求流的**第一个事件必须是当前完整的 Task**，这样在"查询任务"和"开始订阅"之间不会漏掉信息。对已在终态的任务订阅，返回 `UnsupportedOperationError`，这时直接 `GetTask` 即可。

注意：断线期间的**状态消息**可能收不到，消息不是可靠的投递机制；产物和最终状态在 Task 里，不会丢。

## 推送通知

客户端给某个任务注册一个 Webhook，任务有变化时 Agent 主动 POST 过去。

### 注册

可以单独调用 `CreateTaskPushNotificationConfig`，也可以在 `SendMessage` 的 `configuration.taskPushNotificationConfig` 里顺带注册。配置字段：

| 字段 | 说明 |
|---|---|
| `url` | 必填，Webhook 地址 |
| `id` | 配置 ID；一个任务可以有多个推送配置 |
| `taskId` | 所属任务 |
| `token` | 客户端生成的令牌，Agent 回调时带上，用于校验 |
| `authentication` | Agent 回调时用的认证：`scheme`（如 `Bearer`）和 `credentials` |
| `tenant` | 多租户时使用 |

### 回调的格式

**不管 Agent 用的是哪种绑定**，Webhook 回调都是普通 HTTP POST，正文是一个 StreamResponse，和流式事件的格式相同：

```http
POST https://client.example.com/a2a/webhook
Authorization: Bearer <credentials>
Content-Type: application/a2a+json

{"statusUpdate": {"taskId": "t1", "contextId": "c1",
                  "status": {"state": "TASK_STATE_COMPLETED"}}}
```

### 投递保证

| 一方 | 要求 |
|---|---|
| Agent | 每个配置**至少投递一次**；可以指数退避重试；超时建议 10–30 秒；连续失败若干次后可以停止 |
| 客户端 | 返回 2xx 表示收到；**按幂等处理**，因为可能重复投递；校验任务 ID 是自己预期的 |

"至少一次"意味着客户端要能处理重复；推送可能失败或停止，所以关键结果最终还是要用 `GetTask` 确认。

### 安全

推送通知让 Agent 去请求客户端给的任意 URL，这是 SSRF（服务端请求伪造）的经典入口。规范 13.2 节的要求：

- Agent **应该**校验 Webhook URL：拒绝私网地址（127/8、10/8、172.16/12、192.168/16）、localhost 和链路本地地址，必要时用白名单
- Agent 回调时**必须**带上配置里的认证信息；客户端**必须**校验
- Webhook 应该用 HTTPS；令牌当作密钥保管、定期轮换，每个配置用独立的令牌
- 客户端应该对 Webhook 做限流，防止被刷

## 怎么选

```mermaid
flowchart TD
    Q1{"客户端能保持长连接，<br/>而且 Agent 支持流式？"}
    Q1 -- 是 --> S["流式：SendStreamingMessage<br/>断线用 SubscribeToTask 接回"]
    Q1 -- 否 --> Q2{"客户端有能被访问到的 HTTP 端点，<br/>而且 Agent 支持推送？"}
    Q2 -- 是 --> P["推送通知<br/>收到终态后用 GetTask 确认"]
    Q2 -- 否 --> G["非阻塞发送 + 轮询 GetTask<br/>任务很短时直接用阻塞模式"]
```

## 和 AG-UI 对照

| | A2A 流式 | AG-UI |
|---|---|---|
| 粒度 | 任务状态和产物块 | 逐字输出、工具调用、推理、共享状态 |
| 给谁看 | 另一个程序（客户端 Agent） | 人看的前端 |
| 断线后 | `SubscribeToTask` 先给完整 Task；`GetTask` 随时可查 | 依赖后端保存状态，用快照事件重建 |
| 离线通知 | 有：推送通知 | 没有，见 [AG-UI 事件：任务完成后的产物](../../ui/ag-ui/events/#任务完成后的产物没有专门事件用现有事件组合) |
