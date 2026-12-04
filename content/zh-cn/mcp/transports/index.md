---
title: "MCP 传输"
linkTitle: "传输"
weight: 30
date: 2026-12-04
description: >
  stdio 和 Streamable HTTP：消息怎么分帧、HTTP 头怎么镜像请求字段、怎么取消，以及怎么和旧版本互通
---

## 传输只管投递

规范把传输称为**绑定（binding）**：它只规定消息怎么分帧、怎么投递、请求元数据放在哪、怎么取消。消息的含义和[消息模式](../patterns/)在所有传输上都一样。

| 传输 | 形态 | 用在哪 |
|---|---|---|
| **stdio** | Client 启动 Server 子进程，通过标准输入输出传换行分隔的 JSON-RPC | 本地 Server |
| **Streamable HTTP** | 每条消息是一个发往单一 MCP 端点的 HTTP POST；响应是一个 JSON 对象，或者一个只属于这个请求的 SSE 流 | 远程 Server |
| 自定义 | 必须保持 JSON-RPC 格式、消息模式和每个请求的元数据模型 | 跑在 Unix socket、TCP 等字节流上的，**应该**直接复用 stdio 的分帧 |
| HTTP+SSE（`2024-11-05`） | 一个 SSE 端点加一个 POST 端点 | **已废弃**，只为兼容旧 Server 保留 |

所有传输都只有两个方向：Client 发请求和通知，Server 发响应和通知。

## stdio

```mermaid
sequenceDiagram
    participant Client
    participant Server as Server 子进程
    Client->>Server: 启动子进程
    Client->>Server: stdin：请求（一行一条）
    Server-->>Client: stdout：与请求相关的通知（progress 等）
    Server-->>Client: stdout：响应（按 id 对应）
    Server-->>Client: stdout：订阅的通知（带 subscriptionId）
    Server--)Client: stderr：日志（可选）
    Client->>Server: 关闭 stdin
    Server-->>Client: 退出
```

规则：

- 每条消息是一个 JSON-RPC 请求、通知或响应，用换行分隔，**消息内部不能有换行**
- Server 从 `stdin` 读、往 `stdout` 写；`stdout` 上**只能**写合法的 MCP 消息
- Server 可以往 `stderr` 写任意 UTF-8 日志；Client 可以收集、转发或忽略，**不应该**认为 `stderr` 有输出就是出错了
- 所有消息共用一条通道，没有按请求分开的流；订阅推来的通知要靠 `_meta` 里的 `subscriptionId` 区分
- 所有元数据都在 JSON-RPC 消息体里，没有头这一层

**取消**：Client 必须发 `notifications/cancelled` 并带上请求 ID。Server 应该尽快停止，之后不再为这个请求发任何消息。

**关闭**：

1. Client 关闭子进程的 `stdin`
2. 等 Server 退出
3. 等太久就强制终止：POSIX 上从 `SIGTERM` 升级到 `SIGKILL`，Windows 用 `TerminateProcess` 或 Job Object

Server 读到 `stdin` 的 EOF 就应该尽快退出，这是唯一可移植的优雅关闭信号。

**意外退出**：Client 应该重启 Server。因为协议无状态，进行中的请求丢了就重试，订阅要重新建立。

## Streamable HTTP

`2025-03-26` 引入，替代 HTTP+SSE。`2026-07-28` 对它做了大改：去掉 GET 端点、去掉会话、去掉流的断点续传。

### 基本形态

- Server 提供**一个** MCP 端点（如 `https://example.com/mcp`），只接受 POST
- Client 发的每条 JSON-RPC 消息都是一个新的 POST，请求体只能是**一个**请求或通知
- Client 的 `Accept` 头必须同时列出 `application/json` 和 `text/event-stream`
- POST 的是通知：Server 接受就回 `202 Accepted`，无正文
- POST 的是请求：Server 回 `application/json`（一个 JSON 对象）或 `text/event-stream`（SSE 流），Client 两种都必须支持

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Note over Client,Server: 简单响应
    Client->>Server: POST tools/call
    Server-->>Client: 200 application/json：响应
    Note over Client,Server: 流式响应
    Client->>Server: POST tools/call
    Server-->>Client: SSE：notifications/progress
    Server-->>Client: SSE：notifications/progress
    Server-->>Client: SSE：响应，然后关闭流
    Note over Client,Server: 变更通知
    Client->>Server: POST subscriptions/listen
    Server-->>Client: SSE：notifications/subscriptions/acknowledged
    Server-->>Client: SSE：notifications/tools/list_changed（流一直开着）
```

SSE 流上的规则：

- 响应前可以发通知，但必须和这个请求相关（进度、日志）
- **不能在流上发 JSON-RPC 请求**。`2025-03-26` 到 `2025-11-25` 允许 Server 在 SSE 流上发 `sampling/createMessage` 等请求，现在一律改成 MRTR
- 最终响应之后应该关闭流
- 进度、日志这类请求相关的通知只在对应请求的流上发，**不会**出现在 `subscriptions/listen` 的流上
- 发起 SSE 流时应该带 `X-Accel-Buffering: no`，让 nginx 这类反向代理不要缓冲
- 长时间开着的流（尤其是订阅）建议定期发 SSE 注释行（以 `:` 开头）保活
- **不支持 `Last-Event-ID` 续传**。流断了，进行中的请求就丢了，Client 必须用新的请求 ID 重发

### 取消

**关闭 SSE 响应流就是取消**，Server 必须把 Client 断开当作取消。每个请求有自己的流，所以不会有歧义，也不需要发 `notifications/cancelled`。

### 安全

- Server **必须**校验所有请求的 `Origin` 头，防 DNS 重绑定攻击；`Origin` 存在但不合法时回 403
- 本地运行时**应该**只绑定 `127.0.0.1`，不要绑 `0.0.0.0`
- 应该对所有连接做认证，见[授权](../authorization/)

否则攻击者可以借 DNS 重绑定，从一个远程网页访问你本机的 MCP Server。

### 请求元数据镜像到 HTTP 头

消息体里的部分字段要复制到 HTTP 头里，这样负载均衡、网关、观测工具不用解析消息体就能路由和检查。**消息体是权威来源。**

| 头 | 来源 | 什么时候必须带 |
|---|---|---|
| `MCP-Protocol-Version` | `_meta` 里的 `protocolVersion` | 所有 POST |
| `Mcp-Method` | `method` | 所有请求 |
| `Mcp-Name` | `params.name` 或 `params.uri` | `tools/call`、`resources/read`、`prompts/get` |
| `Mcp-Param-{名字}` | 工具参数里标了 `x-mcp-header` 的值 | 工具定义了才带 |

```http
POST /mcp HTTP/1.1
Host: example.com
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: execute_sql
Mcp-Param-Region: us-west1

{"jsonrpc": "2.0", "id": 1, "method": "tools/call",
 "params": {"name": "execute_sql",
            "arguments": {"region": "us-west1", "query": "SELECT * FROM users"},
            "_meta": {"io.modelcontextprotocol/protocolVersion": "2026-07-28", "...": "..."}}}
```

#### `x-mcp-header`：把工具参数放进头

Server 可以在工具的 `inputSchema` 里给某个参数加 `x-mcp-header`，比如按 `region` 路由到不同机房：

```json
{
  "name": "execute_sql",
  "inputSchema": {
    "type": "object",
    "properties": {
      "region": {"type": "string", "x-mcp-header": "Region"},
      "query": {"type": "string"}
    },
    "required": ["region", "query"]
  }
}
```

- Server 用不用随意，但走 Streamable HTTP 的 **Client 必须支持**
- 只能标在基本类型（字符串、整数、布尔）上，`number` 不行；只能标在从根经 `properties` 一路可达的属性上，不能穿过 `items`、`oneOf`、`$ref` 等
- 标注不合法的工具，Client 必须从工具列表里剔除，并记录警告
- 不要标敏感参数（密码、密钥、个人信息），头对中间设备可见

#### 值的编码

头只能是可见 ASCII。值里有非 ASCII、控制字符、首尾空格时，用 Base64 编码 UTF-8，写成 `=?base64?...?=`：

| 原值 | 头 |
|---|---|
| `us-west1` | `Mcp-Param-Region: us-west1` |
| `Hello, 世界` | `Mcp-Param-Greeting: =?base64?SGVsbG8sIOS4lueVjA==?=` |

`Mcp-Name` 也用同样的规则（工具名、资源 URI 不保证是头安全字符）。

#### 服务端校验

处理消息体的 Server 必须检查头和消息体一致，不一致就回 `400` 加 `-32020 HeaderMismatch`。原因：负载均衡按头路由，Server 按消息体执行，两者不一致就是安全漏洞。

其他 HTTP 状态：

| 情况 | 状态码 | JSON-RPC 错误 |
|---|---|---|
| 头和消息体不一致、必需的头缺失 | 400 | `-32020` |
| 不支持请求的协议版本 | 400 | `-32022`，列出支持的版本 |
| 缺少 Client 能力 | 400 | `-32021` |
| `_meta` 缺必填字段 | 400 | `-32602` |
| 不支持请求的方法 | 404 | `-32601` |
| `Origin` 不合法 | 403 | 可选 |

## 和旧版本互通

规范把版本分成两个时代：

| 术语 | 含义 |
|---|---|
| Modern（新式） | `2026-07-28` 及以后，每个请求带版本和能力 |
| Legacy（旧式） | `2025-11-25` 及以前，靠 `initialize` 握手建立会话 |
| Dual-era（双时代） | 两种都支持的实现 |

同时支持两种 Server 的 Client 要先判断对方是哪个时代，判断结果按 Server 缓存（stdio 按进程，HTTP 按源）。

**stdio**：先发 `server/discover` 探测。

```mermaid
flowchart TD
    A["发 server/discover<br/>（_meta 里写首选的新版本）"] --> B{"返回什么"}
    B -->|"DiscoverResult"| C["新式 Server<br/>从 supportedVersions 里选版本"]
    B -->|"UnsupportedProtocolVersionError<br/>等可识别的新式错误"| D["新式 Server，只是版本不对<br/>换一个它支持的版本，不要回退"]
    B -->|"其他错误或超时"| E["旧式 Server<br/>回退到 initialize 握手"]
```

判断不能依赖某个特定错误码：旧 Server 对握手前的未知请求，可能回 `-32601`、`-32602`，也可能根本不回。只支持新版本的 Client 也**推荐**先探测：有些旧 Server 不检查握手顺序，会按旧语义直接处理 `tools/call` 这类方法，探测能让失败变得可预期。

**Streamable HTTP**：直接发新式请求。收到 400 时看响应体：是可识别的新式 JSON-RPC 错误，就说明是新式 Server，按错误修正后重试；响应体为空或不认识，就回退到 `initialize`，必要时再回退到废弃的 HTTP+SSE。

只支持新版本的 Server 收到旧 Client 的流量时：

- 对 MCP 端点的 GET、DELETE 回 `405`
- 忽略 `Mcp-Session-Id`，不生成也不回显会话 ID
- 忽略 `Last-Event-ID`
- 对 `initialize` 返回的错误里**应该**写明支持哪些版本，因为旧 Client 没有向前兼容的机制，这条消息可能是它唯一能展示给用户的诊断信息

### 兼容矩阵

| Client \ Server | 新式 | 旧式 | 双时代 |
|---|---|---|---|
| **新式** | 能用 | **不能用**（stdio 上先发 `server/discover` 可以确定地失败并提示用户） | 能用 |
| **旧式** | **不能用**（旧 Client 没有向前兼容机制） | 能用 | 能用，按协商出的旧版本 |
| **双时代** | 能用 | 能用，回退到 `initialize` | 能用，有共同的新版本就用新式 |

双时代的 Server 根据 Client 怎么开场来决定：带新式 `_meta` 的请求按无状态处理；`initialize` 请求选择旧语义，作用范围是这个 stdio 进程或这个 HTTP 会话。两种可以在同一个端点上同时服务。

### 旧版 Streamable HTTP 的样子

读 `2025-03-26` 到 `2025-11-25` 时期的资料会看到这些，现在都没有了：

- Server 用 `Mcp-Session-Id` 头分配会话，用 HTTP DELETE 结束会话
- Client 用 HTTP GET 打开一个独立的 SSE 流，接收 Server 主动发的消息
- Server 可以在 SSE 流上发 JSON-RPC 请求
- 流可以用 `Last-Event-ID` 续传
