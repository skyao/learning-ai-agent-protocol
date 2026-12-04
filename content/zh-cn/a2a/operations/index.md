---
title: "A2A 操作与绑定"
linkTitle: "操作与绑定"
weight: 50
date: 2026-12-04
description: >
  11 个操作在 JSON-RPC、gRPC、REST 下的名字，请求参数，错误码，版本协商与服务参数
---

## 11 个操作

| 操作 | JSON-RPC 方法 | gRPC 方法 | REST 端点 | 返回 |
|---|---|---|---|---|
| 发送消息 | `SendMessage` | `SendMessage` | `POST /message:send` | Task 或 Message |
| 流式发送消息 | `SendStreamingMessage` | `SendStreamingMessage` | `POST /message:stream` | StreamResponse 流 |
| 查询任务 | `GetTask` | `GetTask` | `GET /tasks/{id}` | Task |
| 列出任务 | `ListTasks` | `ListTasks` | `GET /tasks` | 任务列表 + 分页 |
| 取消任务 | `CancelTask` | `CancelTask` | `POST /tasks/{id}:cancel` | Task |
| 订阅任务 | `SubscribeToTask` | `SubscribeToTask` | `POST /tasks/{id}:subscribe`（见下方说明） | StreamResponse 流 |
| 创建推送配置 | `CreateTaskPushNotificationConfig` | 同左 | `POST /tasks/{id}/pushNotificationConfigs` | 推送配置 |
| 查询推送配置 | `GetTaskPushNotificationConfig` | 同左 | `GET /tasks/{id}/pushNotificationConfigs/{configId}` | 推送配置 |
| 列出推送配置 | `ListTaskPushNotificationConfigs` | 同左 | `GET /tasks/{id}/pushNotificationConfigs` | 配置列表 |
| 删除推送配置 | `DeleteTaskPushNotificationConfig` | 同左 | `DELETE /tasks/{id}/pushNotificationConfigs/{configId}` | 空 |
| 获取扩展 Agent Card | `GetExtendedAgentCard` | `GetExtendedAgentCard` | `GET /extendedAgentCard` | AgentCard |

几点说明：

- 1.0 起 JSON-RPC 方法名用 **PascalCase**，和 gRPC 一致。0.3 写作 `message/send`、`tasks/get` 这种，见[版本与治理](../versions/)
- 获取**公开** Agent Card 不是 A2A 操作，就是普通的 `GET /.well-known/agent-card.json`，见 [Agent Card](../agent-card/)
- 多租户时 REST 路径前面加 `/{tenant}`，如 `POST /{tenant}/message:send`；JSON-RPC 和 gRPC 在请求里带 `tenant` 字段
- **订阅任务的 HTTP 方法**：规范正文（5.3 和 11.3 节）写的是 `POST /tasks/{id}:subscribe`，但 `a2a.proto` 里的 HTTP 注解是 `GET`。两处不一致，以实际使用的 SDK 为准

## 三种绑定

| | JSON-RPC | gRPC | HTTP+JSON（REST） |
|---|---|---|---|
| Agent Card 里的标识 | `JSONRPC` | `GRPC` | `HTTP+JSON` |
| 传输 | JSON-RPC 2.0 over HTTP(S)，所有方法 POST 到同一个地址 | HTTP/2 上的 gRPC | 资源风格的 URL |
| Content-Type | `application/json` | Protobuf | 推荐 `application/a2a+json`（1.0.1 起） |
| 流式 | SSE（`text/event-stream`） | gRPC 服务端流 | SSE |
| 服务参数 | HTTP 头 | gRPC metadata | HTTP 头 |

一个 Agent 支持多种绑定时，**功能、行为、错误处理、认证方式都必须等价**。客户端按 Agent Card 里 `supportedInterfaces` 的顺序选第一个自己支持的。

还可以有**自定义绑定**（比如 WebSocket），用一个 URI 作为 `protocolBinding` 的值，绑定规范要说明数据类型、服务参数、错误码、流式怎么映射。

### 同一个请求，三种写法

JSON-RPC：

```http
POST /rpc HTTP/1.1
Content-Type: application/json
A2A-Version: 1.0

{"jsonrpc": "2.0", "id": 1, "method": "SendMessage",
 "params": {"message": {"messageId": "msg-1", "role": "ROLE_USER",
                        "parts": [{"text": "今天天气怎么样？"}]}}}
```

REST：

```http
POST /message:send HTTP/1.1
Content-Type: application/a2a+json
A2A-Version: 1.0

{"message": {"messageId": "msg-1", "role": "ROLE_USER",
             "parts": [{"text": "今天天气怎么样？"}]}}
```

gRPC：调用 `lf.a2a.v1.A2AService/SendMessage`，请求是 `SendMessageRequest` 消息，`A2A-Version` 放在 metadata 里。

## 请求参数

### SendMessageRequest

| 字段 | 说明 |
|---|---|
| `message` | 必填，要发的消息 |
| `configuration` | 可选，见下表 |
| `metadata` | 可选，任意键值 |
| `tenant` | 可选，多租户时使用 |

### SendMessageConfiguration

| 字段 | 说明 |
|---|---|
| `acceptedOutputModes` | 客户端能接受的输出媒体类型，如 `["text/plain", "application/pdf"]` |
| `taskPushNotificationConfig` | 随请求一起注册推送通知，省一次调用 |
| `historyLength` | 返回多少条历史：不填为服务端默认（可能是全部），`0` 不返回，大于 0 返回最近 N 条 |
| `returnImmediately` | 是否立即返回，默认 `false`（阻塞），见[任务生命周期](../tasks/#阻塞与非阻塞) |

### ListTasks 的过滤和分页

| 参数 | 说明 |
|---|---|
| `contextId` | 只看某个会话的任务 |
| `status` | 只看某个状态的任务 |
| `statusTimestampAfter` | 只看这个时间之后更新过的 |
| `pageSize`、`pageToken` | 游标分页；响应里 `nextPageToken` 总会出现，最后一页是空字符串 |
| `historyLength` | 每个任务带多少条历史 |
| `includeArtifacts` | 默认 `false`，此时响应里**完全没有** `artifacts` 字段 |

结果按最后更新时间倒序，并且**只返回当前认证身份能看到的任务**。

## 服务参数与版本协商

服务参数是和具体操作无关的横向参数，在 HTTP 绑定里是请求头，在 gRPC 里是 metadata：

| 名字 | 作用 | 例子 |
|---|---|---|
| `A2A-Version` | 客户端使用的协议版本，只写 `主版本.次版本` | `1.0` |
| `A2A-Extensions` | 这次请求想启用的扩展 URI，逗号分隔 | `https://example.com/ext/geo/v1` |

版本规则：

- 客户端**必须**在每个请求里带 `A2A-Version`；也可以放在查询参数里
- 服务端按请求的版本语义处理；不支持就返回 `VersionNotSupportedError`
- **不带或为空时，按 0.3 处理**。这是为了兼容 0.3 的老客户端
- 补丁版本号（如 1.0.1 的 `.1`）不影响兼容性，不出现在请求、响应和 Agent Card 里
- 一个 Agent 可以在同一或不同 URL 上同时暴露多个版本的接口，每个接口在 Agent Card 里声明自己的 `protocolVersion`
- 需要新特性的客户端应该明确请求新版本，不要自动降级，以免悄悄丢掉功能

## 错误

### A2A 专有错误

| 错误 | JSON-RPC | gRPC | HTTP | 什么时候 |
|---|---|---|---|---|
| `TaskNotFoundError` | -32001 | `NOT_FOUND` | 404 | 任务不存在、无权访问、或已过期清理 |
| `TaskNotCancelableError` | -32002 | `FAILED_PRECONDITION` | 400 | 任务已在终态，不能取消 |
| `PushNotificationNotSupportedError` | -32003 | `FAILED_PRECONDITION` | 400 | Agent 不支持推送通知 |
| `UnsupportedOperationError` | -32004 | `FAILED_PRECONDITION` | 400 | 不支持该操作，如不支持流式；或对终态任务发消息、订阅 |
| `ContentTypeNotSupportedError` | -32005 | `INVALID_ARGUMENT` | 400 | 消息里的媒体类型不支持 |
| `InvalidAgentResponseError` | -32006 | `INTERNAL` | 500 | Agent 的响应不符合规范 |
| `ExtendedAgentCardNotConfiguredError` | -32007 | `FAILED_PRECONDITION` | 400 | 声明支持扩展 Agent Card 但没配置 |
| `ExtensionSupportRequiredError` | -32008 | `FAILED_PRECONDITION` | 400 | Agent 要求的扩展（`required: true`）客户端没声明 |
| `VersionNotSupportedError` | -32009 | `FAILED_PRECONDITION` | 400 | 不支持请求的协议版本 |

### 通用错误

| 类别 | HTTP | gRPC | JSON-RPC |
|---|---|---|---|
| 认证失败 | 401 | `UNAUTHENTICATED` | 自定义 |
| 无权限 | 403 | `PERMISSION_DENIED` | 自定义 |
| 参数错误 | 400 | `INVALID_ARGUMENT` | -32602 |
| 系统错误 | 500 / 503 | `INTERNAL` / `UNAVAILABLE` | -32603 |

两条安全要求：

- **不能泄露无权访问的资源是否存在**：服务端不应区分"不存在"和"无权访问"，都返回 not found
- 错误详情可以带一个对象数组，每个对象有 `@type`，推荐用 `google.rpc` 的标准类型，如 `ErrorInfo`、`BadRequest`

## 能力检查

客户端应该先看 Agent Card 再调用可选功能。没有声明对应能力时，服务端必须返回错误：

| Agent Card 里没声明 | 调用了 | 返回 |
|---|---|---|
| `capabilities.streaming` | `SendStreamingMessage`、`SubscribeToTask` | `UnsupportedOperationError` |
| `capabilities.pushNotifications` | 四个推送配置操作 | `PushNotificationNotSupportedError` |
| `capabilities.extendedAgentCard` | `GetExtendedAgentCard` | `UnsupportedOperationError` |

## 幂等性

| 操作 | 幂等 |
|---|---|
| 查询类（GetTask、ListTasks、GetExtendedAgentCard） | 天然幂等 |
| SendMessage | **可以**幂等：Agent 可以用 `messageId` 识别重复消息 |
| CancelTask | 幂等；任务已取消且已清理时，可能返回 `TaskNotFoundError` |
