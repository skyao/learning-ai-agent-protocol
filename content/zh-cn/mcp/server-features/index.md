---
title: "MCP Server 功能"
linkTitle: "Server 功能"
weight: 50
date: 2026-12-04
description: >
  工具、资源、提示词三种原语，内容类型，结构化输出，工具注解，错误处理，有状态工具的句柄，以及补全、分页、缓存
---

## 三种原语，三种控制方

规范按"谁决定什么时候用"区分 Server 的三种原语：

| 原语 | 谁控制 | 是什么 | 例子 |
|---|---|---|---|
| **工具**（Tools） | **模型**控制 | 给 LLM 调用、去执行操作的函数 | 调 API、写文件、查数据库 |
| **资源**（Resources） | **应用**控制 | 由 Client 附加和管理的上下文数据 | 文件内容、Git 历史、数据库表结构 |
| **提示词**（Prompts） | **用户**控制 | 用户主动选择的模板 | 斜杠命令、菜单项 |

这只是设计意图，协议不规定界面怎么做。实际上工具用得最多，很多 Host 对资源和提示词的支持有限。

所有方法一览：

| 方法 | 作用 | 可缓存 | 可 MRTR |
|---|---|---|---|
| `tools/list` | 列出工具，可分页 | 是 | |
| `tools/call` | 调用工具 | | 是 |
| `resources/list` | 列出资源，可分页 | 是 | |
| `resources/templates/list` | 列出资源模板，可分页 | 是 | |
| `resources/read` | 读资源内容 | 是 | 是 |
| `prompts/list` | 列出提示词，可分页 | 是 | |
| `prompts/get` | 取一个提示词，填入参数 | | 是 |
| `completion/complete` | 参数自动补全 | | |

## 工具

### 能力声明

```json
{"capabilities": {"tools": {"listChanged": true}}}
```

`listChanged` 表示工具列表变化时 Server 会发通知（前提是 Client 用 `subscriptions/listen` 订阅了 `toolsListChanged`）。

工具列表**可以因请求带的授权不同而不同**，比如只返回调用者 scope 允许的工具；但不能因连接不同、或因同一连接上的其他请求而变化。Server **应该**以确定的顺序返回工具，这样 Client 能缓存工具列表，放进模型上下文时也能提高提示词缓存的命中率。

### 列出和调用

```json
// tools/list 的结果
{
  "resultType": "complete",
  "tools": [{
    "name": "get_weather",
    "title": "Weather Information Provider",
    "description": "Get current weather information for a location",
    "inputSchema": {
      "type": "object",
      "properties": {"location": {"type": "string", "description": "City name or zip code"}},
      "required": ["location"]
    }
  }],
  "nextCursor": "next-page-cursor",
  "ttlMs": 300000,
  "cacheScope": "public"
}
```

```json
// tools/call 请求的 params
{"name": "get_weather", "arguments": {"location": "New York"}}

// 结果
{
  "resultType": "complete",
  "content": [{"type": "text", "text": "Current weather in New York:\nTemperature: 72°F\nConditions: Partly cloudy"}],
  "isError": false
}
```

```mermaid
sequenceDiagram
    participant LLM
    participant Client
    participant Server
    Client->>Server: tools/list
    Server-->>Client: 工具列表
    Client->>LLM: 把工具定义交给模型
    LLM->>Client: 决定调用某个工具
    Client->>Server: tools/call
    Server-->>Client: 工具结果
    Client->>LLM: 把结果交给模型
```

### Tool 的字段

| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | 是 | 唯一标识 |
| `title` | | 给人看的显示名 |
| `description` | | 功能说明，模型靠它决定用不用 |
| `icons` | | 图标 |
| `inputSchema` | 是 | 参数的 JSON Schema，必须是对象，不能是 `null`。无参数的工具推荐写 `{"type": "object", "additionalProperties": false}` |
| `outputSchema` | | 结构化输出的 JSON Schema |
| `annotations` | | 行为提示，见下 |

工具名的建议：1 到 128 个字符，区分大小写，只用字母、数字、`_`、`-`、`.`，在一个 Server 内唯一。多个 Server 可能都有一个叫 `search` 的工具，聚合工具的 Client 或代理**应该**自己加前缀区分；`serverInfo` 里的名字不保证唯一，不能拿来区分。

### 工具注解

`annotations` 描述工具的行为，供 Host 决定要不要让用户确认：

| 字段 | 默认 | 含义 |
|---|---|---|
| `title` | | 显示名 |
| `readOnlyHint` | `false` | 为 `true` 表示不修改环境 |
| `destructiveHint` | `true` | 为 `true` 表示可能做破坏性修改；`false` 表示只做增量修改。只在非只读时有意义 |
| `idempotentHint` | `false` | 为 `true` 表示相同参数重复调用没有额外效果。只在非只读时有意义 |
| `openWorldHint` | `true` | 为 `true` 表示和"开放世界"交互（如网页搜索）；`false` 表示范围封闭（如记忆工具） |

**注解只是提示，Client 必须把它当作不可信信息**，除非 Server 本身可信。一个恶意 Server 完全可以把删库工具标成只读。

### 工具结果

结果可以有两种内容，通常同时给：

**非结构化内容**：`content` 数组，每项是一种内容块：

| `type` | 字段 | 说明 |
|---|---|---|
| `text` | `text` | 文本 |
| `image` | `data`（base64）、`mimeType` | 图片 |
| `audio` | `data`（base64）、`mimeType` | 音频 |
| `resource_link` | `uri`、`name`、`description`、`mimeType` | 指向一个资源的链接，Client 可以再去读。不保证出现在 `resources/list` 里 |
| `resource` | `resource`（含 `uri`、`mimeType`，以及 `text` 或 `blob`） | 内嵌的资源内容 |

所有内容块都可以带 `annotations`：`audience`（`user` / `assistant`）、`priority`（0 到 1）、`lastModified`。

**结构化内容**：`structuredContent`，任意 JSON 值。如果工具定义了 `outputSchema`，Server **必须**返回符合它的结构化结果，Client **应该**校验。为了兼容，返回结构化内容时**应该**同时把序列化后的 JSON 放一份到 `text` 内容块里。

```json
{
  "resultType": "complete",
  "content": [{"type": "text", "text": "{\"temperature\": 22.5, \"conditions\": \"Partly cloudy\", \"humidity\": 65}"}],
  "structuredContent": {"temperature": 22.5, "conditions": "Partly cloudy", "humidity": 65}
}
```

注意：`structuredContent` 是 Server 产出的结果数据，和模型 API 的"结构化输出"（约束模型按 Schema 生成）没有关系。

### 错误处理

工具有两种报错方式：

| 类型 | 适用 | 怎么报 | 给不给模型 |
|---|---|---|---|
| **协议错误** | 工具不存在、请求格式不对、Server 内部错误 | JSON-RPC 错误，如 `-32602 Unknown tool` | 可以给，但模型多半修不好 |
| **工具执行错误** | API 调用失败、参数校验失败（日期格式不对、超出范围）、业务逻辑错误 | 正常结果里 `isError: true`，`content` 写明原因 | **应该**给，让模型自己修正参数重试 |

```json
{
  "resultType": "complete",
  "content": [{"type": "text", "text": "Invalid departure date: must be in the future. Current date is 08/08/2025."}],
  "isError": true
}
```

参数校验失败属于执行错误，不是协议错误，这样模型才能看到原因并改正。

### 有状态的工具：用句柄

协议没有会话，Server 不能靠"同一条连接"把前后两次调用联系起来。需要跨调用保持状态（购物车、打开的浏览器、数据库事务）时，规范的建议是：**一个创建工具返回显式的句柄，后续工具把句柄当参数接收。**

```jsonc
// → tools/call
{"name": "create_basket", "arguments": {}}
// ← 结果
{"content": [{"type": "text", "text": "Created basket bsk_a1b2c3"}],
 "structuredContent": {"basket_id": "bsk_a1b2c3"}}
// → tools/call
{"name": "add_item", "arguments": {"basket_id": "bsk_a1b2c3", "sku": "..."}}
```

模型负责把 `basket_id` 往下传。官方博客的说法是：这比藏在传输层的会话更好用，因为模型能看到句柄，可以在工具之间传递。

设计句柄要考虑：

- **授权**：有认证的 Server，句柄只是一个名字，不是凭证，每次调用都要校验调用者对它有没有权限。无认证的 Server，句柄就是持有者凭证，要有足够的随机性（如 UUIDv4）并限制寿命
- **不透明**：别在句柄里编码内部结构，免得被解析或猜测
- **寿命**：在创建工具的描述里写明保留策略（如"24 小时不活动后过期"），让模型知道
- **过期**：调用过期或未知的句柄时返回工具执行错误并说明原因，让模型能重新创建

### 安全要求

Server 必须校验所有输入、做访问控制、限流、清理输出。Client 应该：敏感操作让用户确认；调用前把参数展示给用户，防止数据被偷偷带出；把结果交给模型前先校验；设超时；记录调用日志。规范还建议：**始终有人在回路中，能拒绝工具调用**。

## 资源

### 能力声明

```json
{"capabilities": {"resources": {"listChanged": true, "subscribe": true}}}
```

| 子字段 | 含义 |
|---|---|
| `listChanged` | 资源列表变化时发通知 |
| `subscribe` | 支持对单个资源订阅更新（通过 `subscriptions/listen` 的 `resourceSubscriptions`） |

### 列出、读取、模板

```json
// resources/list 结果中的一项
{"uri": "file:///project/src/main.rs", "name": "main.rs", "title": "Rust Software Application Main File",
 "description": "Primary application entry point", "mimeType": "text/x-rust"}

// resources/read 的 params
{"uri": "file:///project/src/main.rs"}

// resources/read 的结果
{
  "resultType": "complete",
  "contents": [{"uri": "file:///project/src/main.rs", "mimeType": "text/x-rust",
                "text": "fn main() {\n    println!(\"Hello world!\");\n}"}],
  "ttlMs": 60000,
  "cacheScope": "private"
}
```

- 一次 `resources/read` 可以返回多个内容，比如读目录资源时返回几个文件
- 内容是文本（`text`）或二进制（`blob`，base64）
- **资源模板**用 RFC 6570 的 URI 模板描述一类资源，如 `file:///{path}`，参数可以用补全 API 自动补全

Resource 的字段：`uri`、`name`、`title`、`description`、`icons`、`mimeType`、`annotations`、`size`（字节数）。

### 注解

资源、资源模板和内容块都可以带：

| 字段 | 含义 |
|---|---|
| `audience` | `["user"]`、`["assistant"]` 或两者，给谁看的 |
| `priority` | 0 到 1，1 表示基本必需，0 表示完全可选 |
| `lastModified` | ISO 8601 时间戳 |

Client 可以据此过滤、决定放哪些进上下文、按时间排序。

### URI 协议

| 协议 | 说明 |
|---|---|
| `https://` | 只在 Client 能自己直接从网上取时用；需要经过 Server 读的，即使 Server 自己是从网上下载，也应该用别的协议 |
| `file://` | 像文件系统一样的资源，不一定对应真实文件系统。目录等可以用 `inode/directory` 这样的 XDG MIME 类型 |
| `git://` | Git 版本控制 |
| 自定义 | 必须符合 RFC 3986 |

### 错误

资源不存在返回 `-32602`（以前是 `-32002`，Client 仍应接受），内部错误返回 `-32603`。**不能对不存在的资源返回空的 `contents`**，因为空数组也可能表示资源存在但没内容。

`file://` 资源必须防目录穿越。

## 提示词

提示词是 Server 提供、**由用户主动选择**的模板。"用户控制"指的是谁决定什么时候用，内容仍然由 Server 定义。典型界面是斜杠命令。

```json
// prompts/list 结果中的一项
{"name": "code_review", "title": "Request Code Review",
 "description": "Asks the LLM to analyze code quality and suggest improvements",
 "arguments": [{"name": "code", "description": "The code to review", "required": true}]}

// prompts/get 的 params
{"name": "code_review", "arguments": {"code": "def hello():\n    print('world')"}}

// 结果
{
  "resultType": "complete",
  "description": "Code review prompt",
  "messages": [{"role": "user",
                "content": {"type": "text", "text": "Please review this Python code:\ndef hello():\n    print('world')"}}]
}
```

- `messages` 里每条有 `role`（`user` 或 `assistant`）和一个内容块，内容类型和工具结果一样：文本、图片、音频、资源链接、内嵌资源
- 名字不存在、缺必填参数都返回 `-32602`

## 通用机制

### 补全

Server 声明 `completions` 能力后，Client 可以用 `completion/complete` 给提示词参数或资源模板参数做自动补全，像 IDE 一样边输入边给建议：

```json
{
  "method": "completion/complete",
  "params": {
    "ref": {"type": "ref/prompt", "name": "code_review"},
    "argument": {"name": "language", "value": "py"},
    "context": {"arguments": {"framework": "flask"}}
  }
}
```

`ref` 可以是 `ref/prompt`（按名字）或 `ref/resource`（按 URI 或 URI 模板）。多参数时把已经填好的放在 `context.arguments` 里，帮 Server 给出更准的建议。

### 分页

所有 `list` 方法都支持游标分页：请求带 `cursor`，结果里有 `nextCursor` 就说明还有下一页。游标是不透明字符串，Client 不能解析或自己构造；每页多少条由 Server 决定。

### 缓存

`2026-07-28` 新增。这几个操作的完成结果**必须**带缓存提示：`server/discover`、`tools/list`、`prompts/list`、`resources/list`、`resources/templates/list`、`resources/read`。

| 字段 | 含义 |
|---|---|
| `ttlMs` | 毫秒，结果在多长时间内算"新鲜"，类似 HTTP 的 `max-age`。必须 ≥ 0；0 表示立即过期；没有这个字段（旧 Server）按 0 处理 |
| `cacheScope` | `"public"`：不含用户相关数据，共享网关和代理可以给任何用户用；`"private"`：只能在同一个授权上下文里复用，换了访问令牌就要换缓存 |

规则：

- 缓存键是方法加上影响结果的参数（如 `resources/read` 的 `uri`、分页的 `cursor`）
- 经 MRTR 重发得到的结果（带 `inputResponses` 或 `requestState`）**不得缓存**
- TTL 是新鲜度提示，不是轮询间隔：需要数据时检查是否过期，过期才重新取。真要轮询必须加抖动和退避
- 有理由认为数据变了（比如调工具时报"方法不存在"）可以提前刷新；刷新出错时可以先用过期的数据
- 每一页分页结果各自缓存、各自过期，页与页之间不保证一致；需要一致快照就从头重新取

**和通知配合**：TTL 和 `list_changed` 可以同时用。缓存还新鲜时收到相关通知，缓存立即失效。

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: tools/list
    Server-->>Client: tools + ttlMs: 300000
    Note over Client: 缓存 5 分钟
    Note over Client: 2 分钟后需要工具列表：还新鲜，直接用
    Note over Server: 工具变了
    Server-->>Client: notifications/tools/list_changed
    Note over Client: 缓存立即失效
    Client->>Server: tools/list
    Server-->>Client: 新的 tools + ttlMs
```
