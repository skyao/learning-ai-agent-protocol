---
title: "MCP 基础协议"
linkTitle: "基础协议"
weight: 20
date: 2026-12-04
description: >
  无状态、每个请求的 _meta、能力协商、版本协商、消息类型、resultType、错误码、JSON Schema 约定
---

## 无状态

`2026-07-28` 版最根本的变化：**MCP 是无状态协议，处理一个请求需要的信息全在这个请求里。**

规范的具体要求：

- Server **不得**依赖同一连接上之前的请求来确定上下文（协议版本、能力、客户端身份），这些每个请求都在 `_meta` 里重新带上
- Server **不应该**要求 Client 用同一条连接或同一个进程做相关操作
- Client **不应该**把一次任务、一个线程或一段对话当作 stdio 进程的生命周期
- 需要跨请求保留的状态（长任务、应用层句柄）**必须**用一个显式的 ID 引用，Client 每次请求都带上

规范特别提醒：**一条打开的连接（比如一个 stdio 进程）不是一个会话。** Client 可以在同一个传输上穿插不相关的请求，Server 不能把连接或进程当作会话的标识。

带来的好处是部署：任何请求都可以落到任何一个 Server 实例上，普通的轮询负载均衡就够了，不需要共享存储或会话粘滞。

去掉的东西（相对 `2025-11-25`）：

| 去掉 | 替代 |
|---|---|
| `initialize` / `notifications/initialized` 握手 | 每个请求的 `_meta` 带版本和能力；可选的 `server/discover` |
| Streamable HTTP 的 `Mcp-Session-Id` 会话 | 无会话；需要状态就用显式句柄，见[有状态的工具](../server-features/#有状态的工具用句柄)|
| Server 主动发请求（`sampling/createMessage` 等） | [多轮往返请求（MRTR）](../patterns/#多轮往返请求mrtr) |
| `ping`、`logging/setLevel` | 去掉；日志级别改为每个请求的 `_meta` 字段 |

## 每个请求的 `_meta`

每个 Client 请求的 `params._meta` 里带这些字段：

| 键 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `io.modelcontextprotocol/protocolVersion` | string | 是 | 这个请求用的协议版本，如 `"2026-07-28"` |
| `io.modelcontextprotocol/clientCapabilities` | ClientCapabilities | 是 | 和这个请求相关的客户端能力 |
| `io.modelcontextprotocol/clientInfo` | Implementation | 否（应该带） | 客户端名字和版本 |
| `io.modelcontextprotocol/logLevel` | LoggingLevel | 否 | 希望 Server 为这个请求发送的最低日志级别（Logging 已废弃） |

缺少必填字段的请求是格式错误，Server 必须返回 `-32602`（Invalid params），HTTP 下状态码为 400。

Server 在每个结果的 `_meta` 里**应该**带 `io.modelcontextprotocol/serverInfo`（名字和版本）。

`clientInfo` 和 `serverInfo` 都是自己报的，协议不验证，只用于显示、日志和调试，**不应该**据此改变行为，更不能用于安全决策。

一个完整的请求：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": {"location": "New York"},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {"name": "ExampleClient", "version": "1.0.0"},
      "io.modelcontextprotocol/clientCapabilities": {},
      "traceparent": "00-0af7651916cd43dd8448eb211c80319c-00f067aa0ba902b7-01"
    }
  }
}
```

本章其余示例为了简短，省略这三个字段，但实际请求必须带。

### `_meta` 的键名规则

- 格式：可选的**前缀** + **名字**。前缀是用点分隔的标签加 `/`，建议用反向域名，如 `com.example/`
- **第二个标签是 `modelcontextprotocol` 或 `mcp` 的前缀保留给 MCP**：`io.modelcontextprotocol/`、`dev.mcp/` 都是保留的，`com.example.mcp/` 不是
- 例外：`traceparent`、`tracestate`、`baggage` 不带前缀，保留给 OpenTelemetry 的追踪上下文，值遵循 W3C Trace Context 和 W3C Baggage

规范保留的键：

| 键 | 用途 |
|---|---|
| `progressToken` | 请求进度通知，见[进度](../patterns/#进度) |
| `io.modelcontextprotocol/protocolVersion`、`clientInfo`、`clientCapabilities`、`logLevel` | 每个请求的协议字段 |
| `io.modelcontextprotocol/serverInfo` | 每个响应的服务端身份 |
| `io.modelcontextprotocol/subscriptionId` | 把通知和订阅对应起来，见[订阅](../patterns/#订阅) |
| `traceparent`、`tracestate`、`baggage` | OpenTelemetry 追踪 |

官方扩展在 `io.modelcontextprotocol/` 下定义自己的键，第三方扩展用自己的前缀。

## 能力协商

两端各自声明支持哪些功能，只使用对方声明过的功能：

- **Client** 在每个请求的 `_meta.io.modelcontextprotocol/clientCapabilities` 里声明，如 `elicitation`
- **Server** 在 `server/discover` 的结果里声明，如 `tools`、`resources`、`prompts`

| 一方 | 能力 | 子字段 |
|---|---|---|
| Server | `tools` | `listChanged` |
| Server | `resources` | `listChanged`、`subscribe` |
| Server | `prompts` | `listChanged` |
| Server | `completions` | — |
| Server | `logging`（已废弃） | — |
| Client | `elicitation` | `form`、`url` |
| Client | `sampling`（已废弃） | `tools`、`context` |
| Client | `roots`（已废弃） | — |
| 两端 | `extensions` | 扩展标识 → 扩展的设置，见[扩展](../extensions/) |

Server **不得**依赖 Client 没声明的能力。如果处理请求需要一项 Client 没带的能力，Server 返回 `MissingRequiredClientCapabilityError`（`-32021`），在 `data.requiredCapabilities` 里列出缺的能力。

```mermaid
sequenceDiagram
    participant Host
    participant Client
    participant Server
    opt 发现（可选）
        Client->>Server: server/discover
        Server-->>Client: 支持的版本 + 能力
    end
    loop 每个请求
        Host->>Client: 用户或模型发起的操作
        Client->>Server: 请求（_meta：版本、clientCapabilities）
        alt Server 需要用户输入
            Server-->>Client: InputRequiredResult（如 elicitation/create）
            Client->>Host: 请用户输入
            Host-->>Client: 用户的回答
            Client->>Server: 重发原请求（带上输入）
        end
        Server-->>Client: 结果
        Client-->>Host: 更新界面或交给模型
    end
    opt 订阅
        Client->>Server: subscriptions/listen
        Server--)Client: notifications/subscriptions/acknowledged
        Server--)Client: notifications/*（带 subscriptionId）
    end
```

## 版本协商

没有握手。每个请求都声明版本，Server 逐个请求决定接受还是拒绝：

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: 请求（_meta.protocolVersion）
    alt Server 支持这个版本
        Server-->>Client: 结果
    else 不支持
        Server-->>Client: UnsupportedProtocolVersionError（列出支持的版本）
        Note over Client,Server: Client 选一个双方都支持的版本重试
    end
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": {"supported": ["2026-07-28", "2025-11-25"], "requested": "1900-01-01"}
  }
}
```

### `server/discover`

**Server 必须实现**，Client 可以不调。它一次返回 Server 支持的版本、能力和身份：

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "result": {
    "resultType": "complete",
    "supportedVersions": ["2026-07-28"],
    "capabilities": {"tools": {}, "resources": {}},
    "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "ExampleServer", "version": "1.0.0"}},
    "instructions": "This server provides weather and resource utilities.",
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

| 字段 | 说明 |
|---|---|
| `supportedVersions` | 支持的协议版本，Client 从中选一个 |
| `capabilities` | Server 能力 |
| `_meta.io.modelcontextprotocol/serverInfo` | 名字和版本 |
| `instructions` | 可选，给 LLM 看的自然语言说明：这个 Server 怎么用效果最好 |
| `ttlMs`、`cacheScope` | 缓存提示，见[缓存](../server-features/#缓存) |

什么时候调：

- **想一次拿到 Server 信息**：显示 Server 的能力，不用分别调 `tools/list`、`prompts/list`、`resources/list`
- **stdio 下探测新旧版本**：见[和旧版本互通](../transports/#和旧版本互通)

## 消息

所有消息都是 JSON-RPC 2.0，UTF-8 编码。

| 类型 | 方向 | 要点 |
|---|---|---|
| 请求 | Client → Server | 必须有 `id`（字符串或整数，**不能是 null**）；同一发送方未完成的请求 `id` 不能重复 |
| 结果响应 | Server → Client | 和请求同一个 `id`；`result` 里**必须有 `resultType`** |
| 错误响应 | Server → Client | `error` 里有整数 `code`、`message`，可选 `data` |
| 通知 | 双向 | 没有 `id`，接收方不回复 |

**Server 不发请求，Client 不发响应。** 这是 `2026-07-28` 的硬性规定：所有交互都由 Client 发起，Server 需要 Client 做什么，就在响应里提出来（MRTR）。

### `resultType`

所有结果都必须带 `resultType`：

| 值 | 含义 |
|---|---|
| `"complete"` | 正常完成，`result` 里是最终内容 |
| `"input_required"` | 还没完成，需要更多输入，`result` 是 `InputRequiredResult`，见 [MRTR](../patterns/#多轮往返请求mrtr) |
| 扩展定义的值 | 如 Tasks 扩展的 `"task"`，只有声明了该扩展才会出现 |

Client 遇到不认识的 `resultType` 必须当作无效结果。为了兼容旧版 Server，**没有 `resultType` 时按 `"complete"` 处理**。

## 错误码

标准 JSON-RPC 错误码（`-32700`、`-32600` 到 `-32603`）照常使用。JSON-RPC 留给实现自定义的 `-32000` 到 `-32099`，MCP 分成两段：

| 区间 | 用途 |
|---|---|
| `-32000` ~ `-32019` | 历史遗留，实现以前自己分配过的。不得再分配新码；除 `-32002` 外，接收方不能假定任何含义 |
| `-32020` ~ `-32099` | 保留给 MCP 规范，实现不得自己使用 |

MCP 定义的错误码：

| 码 | 名字 | 场景 |
|---|---|---|
| `-32020` | `HeaderMismatch` | HTTP 头和请求体对不上，或必需的头缺失 |
| `-32021` | `MissingRequiredClientCapability` | 处理请求需要 Client 没声明的能力 |
| `-32022` | `UnsupportedProtocolVersion` | 不支持请求的协议版本 |

已退役、不再使用的码：`-32002`（资源不存在，`2025-11-25` 及以前；现在用 `-32602`，但 Client 仍应接受旧 Server 返回的 `-32002`）、`-32042`（URL elicitation required，只在 `2025-11-25` 用过）。

应用自己的错误码应该放在 JSON-RPC 保留区间（`-32768` 到 `-32000`）**之外**。

工具执行失败不用 JSON-RPC 错误，而是在结果里标 `isError: true`，见[工具的错误处理](../server-features/#错误处理)。

## JSON Schema 约定

工具的 `inputSchema`、`outputSchema`，Elicitation 的表单定义都用 JSON Schema：

- 没写 `$schema` 时默认 **JSON Schema 2020-12**；可以用 `$schema` 指定其他方言
- 实现必须支持 2020-12；遇到不支持的方言要优雅地报错
- **不得自动解析指向网络地址的 `$ref`**。可以提供开关，但默认关闭，并且应该有主机白名单，至少拒绝回环、链路本地和内网地址
- `anyOf`、`oneOf`、`allOf`、`if/then/else` 可能很耗资源，实现应该限制深度、子 Schema 数量或校验时间，防止恶意 Schema 拖垮校验器

## 图标

工具、资源、资源模板、提示词和 `Implementation` 都可以带 `icons` 数组，每项有 `src`（HTTPS 或 `data:` URI）、`mimeType`、`sizes`、`theme`（`light` / `dark`）。

渲染图标的 Client 必须支持 PNG 和 JPEG，应该支持 SVG 和 WebP。图标是不可信输入：拒绝 `javascript:`、`file:` 等协议；不带凭证去拉取；校验同源；SVG 可能含脚本，要清理或禁用。
