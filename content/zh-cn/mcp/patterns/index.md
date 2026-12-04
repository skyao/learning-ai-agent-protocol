---
title: "MCP 消息模式"
linkTitle: "消息模式"
weight: 40
date: 2026-12-04
description: >
  请求响应、进度、取消、多轮往返请求（MRTR）、subscriptions/listen 订阅
---

## 三种模式

所有交互都由 Client 发起：Client 发请求和通知，Server 用响应回答，响应前可以先发几条和这个请求相关的通知。**Server 不发请求。**

规范定义了三种消息模式，所有核心功能都由它们组成：

| 模式 | 流程 | 用在 |
|---|---|---|
| 请求响应 | Client 请求 → （进度通知）→ 结果或错误 | 几乎所有操作 |
| **多轮往返请求（MRTR）** | Client 请求 → Server 回"还需要输入" → Client 带着输入重发 → 结果 | Server 需要向用户要信息 |
| 订阅 | Client 发 `subscriptions/listen` → 一直开着的通知流 | 列表变化、资源更新 |

每种传输都承载全部三种模式。以后新增模式也只用请求、响应、通知来表达，传输不用改。

## 请求响应

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: 请求
    Server-->>Client: notifications/progress（可选）
    Server-->>Client: 结果或错误
```

### 进度

Client 想收到进度，就在请求的 `_meta` 里放一个 `progressToken`（字符串或整数，在所有进行中的请求里唯一）：

```json
{"jsonrpc": "2.0", "id": 1, "method": "tools/call",
 "params": {"name": "build", "arguments": {}, "_meta": {"progressToken": "abc123"}}}
```

Server **可以**发进度通知：

```json
{"jsonrpc": "2.0", "method": "notifications/progress",
 "params": {"progressToken": "abc123", "progress": 50, "total": 100, "message": "正在编译..."}}
```

- `progress` 每次必须递增，即使不知道 `total`；两者都可以是小数
- Server 可以完全不发，也可以自己决定频率
- 请求完成后不能再发
- 两端都应该限流，防止刷屏

### 取消

Client 可以取消进行中的请求，方式取决于传输：

| 传输 | 取消方式 |
|---|---|
| Streamable HTTP | 关闭这个请求的 SSE 响应流，不需要发通知 |
| stdio | 发 `notifications/cancelled`，带上 `requestId` 和可选的 `reason` |

```json
{"jsonrpc": "2.0", "method": "notifications/cancelled",
 "params": {"requestId": "123", "reason": "用户取消"}}
```

- Server 收到后应该停止处理、释放资源、不再发响应
- Server 可以忽略取消：请求未知、已经完成、或者无法取消
- 取消可能在响应发出之后才到，两端都要能处理这种竞争；Client 应该忽略取消之后才到的响应
- **Server 只在一种情况下发 `notifications/cancelled`**：关闭一个 `subscriptions/listen` 订阅

### 超时

所有请求都应该设超时，超时就按上面的方式取消。收到进度通知时可以重置计时，但应该始终有一个最大超时，防止对方行为异常。SDK 应该允许按请求设置超时。

## 多轮往返请求（MRTR）

Multi Round-Trip Requests，`2026-07-28` 新增，**替代了 Server 主动发请求的旧做法**。这是破坏性变更。

旧版里，Server 处理 `tools/call` 时如果需要用户确认，会反过来向 Client 发一个 `elicitation/create` 请求，等 Client 回复后再继续。这要求连接一直开着、双向通信，还要求同一个 Server 实例处理到底。MRTR 把它改成：**Server 直接结束这次请求，告诉 Client 需要什么；Client 收集好之后重发原请求。**

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as Client
    participant S as Server
    C->>S: tools/call（id: 1）
    Note over S: 需要用户确认
    S-->>C: InputRequiredResult（id: 1）<br/>inputRequests + requestState
    Note over C,S: 第一次请求到此结束
    C->>U: 显示表单
    U-->>C: 填写
    C->>S: tools/call（id: 2）<br/>原参数 + inputResponses + requestState
    Note over S: 从 requestState 恢复上下文，完成执行
    S-->>C: 结果（id: 2）
```

两次请求完全独立，处理重发的可以是另一个 Server 实例。

### 三个类型

**InputRequiredResult**：`resultType: "input_required"` 的结果。

| 字段 | 说明 |
|---|---|
| `inputRequests` | 可选。Server 需要 Client 完成的请求，键是 Server 起的名字，值是一个 `elicitation/create`、`sampling/createMessage` 或 `roots/list` 请求 |
| `requestState` | 可选。只有 Server 能理解的不透明字符串，Client 原样带回 |

两者至少要有一个。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "input_required",
    "inputRequests": {
      "github_login": {
        "method": "elicitation/create",
        "params": {
          "mode": "form",
          "message": "请提供你的 GitHub 用户名",
          "requestedSchema": {
            "type": "object",
            "properties": {"name": {"type": "string"}},
            "required": ["name"]
          }
        }
      }
    },
    "requestState": "AEAD-protected blob"
  }
}
```

**InputResponses**：Client 重发时放在请求参数里，键和 `inputRequests` 对应，值是相应的结果：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": {"location": "New York"},
    "inputResponses": {
      "github_login": {"action": "accept", "content": {"name": "octocat"}}
    },
    "requestState": "AEAD-protected blob"
  }
}
```

### 哪些请求可以用

只有三个：`tools/call`、`resources/read`、`prompts/get`。其他请求 Server 不得返回 `InputRequiredResult`。

### Server 的规则

- 不能要求 Client 没声明的能力。比如 Client 没声明 `elicitation`，就不能在 `inputRequests` 里放 `elicitation/create`
- 不能假定 Client 一定会满足请求或一定会重发
- 可以多次返回 `InputRequiredResult`，反复追问直到信息齐全
- 重发时信息不全，**应该**再返回一个 `InputRequiredResult` 要缺的部分，而不是报错
- 不认识的多余字段应该忽略

### Client 的规则

- 有 `inputRequests` 就必须先准备好输入再重发；没有就可以立即重发
- 有 `requestState` 就必须原样带回，**不得解析、修改**；没有就不能带
- 重发的 JSON-RPC `id` 必须和原请求不同
- `inputRequests` 和 `requestState` 只用于这一次重发，不能用到并行的其他请求上

### `requestState` 的安全

`requestState` 经过 Client，恶意 Client 可以篡改它，所以：

- Server **必须**把它当作攻击者可控的输入
- 如果它影响授权、资源访问或业务逻辑，**必须**做完整性保护（HMAC 或 AEAD），校验失败就拒绝
- 防重放：在受保护的内容里放入认证主体、较短的过期时间、原请求的标识（方法名加关键参数的摘要），收到时逐项核对
- 这些措施只能限制重放窗口，不能保证只用一次。必须只用一次的场景（比如一次性兑换）要在服务端自己保证

## 订阅

`subscriptions/listen` 打开一个长期的通知流，**替代了**旧版的 `resources/subscribe`、`resources/unsubscribe` 和 Streamable HTTP 的 GET 端点。它本身仍然是一次请求响应，只是响应是一个持续的通知流，状态属于这次请求，不属于底层连接。

### 打开

Client 在 `notifications` 里说明要哪些通知，Server **不得**发 Client 没要的类型：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "subscriptions/listen",
  "params": {
    "notifications": {
      "toolsListChanged": true,
      "resourceSubscriptions": ["file:///project/config.json"]
    }
  }
}
```

| 字段 | 收到的通知 |
|---|---|
| `toolsListChanged` | `notifications/tools/list_changed` |
| `promptsListChanged` | `notifications/prompts/list_changed` |
| `resourcesListChanged` | `notifications/resources/list_changed` |
| `resourceSubscriptions` | 这些 URI 的 `notifications/resources/updated` |

### 确认和投递

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: subscriptions/listen（id: 1）
    Server-->>Client: notifications/subscriptions/acknowledged<br/>（subscriptionId: 1，实际接受的类型）
    Note over Client,Server: 流一直开着
    Server-->>Client: notifications/tools/list_changed（subscriptionId: 1）
    Server-->>Client: notifications/resources/updated（subscriptionId: 1）
    Note over Client,Server: Client 关闭，或 Server 结束
    Server-->>Client: 响应 id: 1（resultType: complete）表示正常结束
```

- 第一条消息**必须**是 `notifications/subscriptions/acknowledged`，里面的 `notifications` 是 Server 实际同意的子集，不支持的类型会被去掉。Client 应该对比自己要的和实际给的
- 流上每条消息的 `_meta` 都带 `io.modelcontextprotocol/subscriptionId`，值就是 `subscriptions/listen` 请求的 JSON-RPC `id`
- 一个 Client 可以同时开多个订阅，靠 `subscriptionId` 区分。stdio 上所有消息共用一条通道，必须靠它

### 结束

| 谁结束 | 怎么做 |
|---|---|
| Client | HTTP：关闭 SSE 流；stdio：发 `notifications/cancelled` 引用订阅请求的 ID |
| Server（如关机） | 应该先回一个正常的响应（`resultType: "complete"`，带 `subscriptionId`）表示优雅结束，再关流 |
| 传输断开 | HTTP 超时、TCP 断开、stdio 进程退出 |

收到正常结束的响应，说明订阅是干净地关闭的；没收到响应流就断了，说明是意外断开，Client 可以重连。Server 不保留跨连接的订阅状态，重连后必须重新发 `subscriptions/listen`。

### 收到通知之后

通知只说"变了"，不带新内容。Client 收到 `list_changed` 后重新调对应的 `list`，收到 `resources/updated` 后重新 `resources/read`。通知同时会让缓存失效，见[缓存](../server-features/#缓存)。
