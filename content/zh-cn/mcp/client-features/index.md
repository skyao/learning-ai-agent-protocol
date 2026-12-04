---
title: "MCP Client 功能"
linkTitle: "Client 功能"
weight: 60
date: 2026-12-04
description: >
  Elicitation 的表单模式和 URL 模式，第三方 OAuth 的做法，以及已废弃的 Roots、Sampling、Logging
---

## 概览

Client 功能是 Client 提供给 Server 用的。在 `2026-07-28` 里，它们都通过 [MRTR](../patterns/#多轮往返请求mrtr) 发生：Server 在 `InputRequiredResult.inputRequests` 里放一个请求，Client 完成后把结果放进重发的 `inputResponses`。

| 功能 | 方法 | 状态 | 替代做法 |
|---|---|---|---|
| **Elicitation** | `elicitation/create` | 正常 | — |
| Roots | `roots/list` | `2026-07-28` 起**废弃** | 通过工具参数、资源 URI 或 Server 配置传目录 |
| Sampling | `sampling/createMessage` | `2026-07-28` 起**废弃** | Server 直接调用 LLM 提供商的 API |
| Logging（属于 Server 的通用机制） | `notifications/message` | `2026-07-28` 起**废弃** | stdio 写 `stderr`；可观测性用 OpenTelemetry |

废弃不等于删除：至少保留 12 个月，最早在 2027-07-28 之后的第一个版本中删除。新实现不应该再加。

## Elicitation

Elicitation（征询）让 Server 在处理请求的过程中，通过 Client 向**用户**要信息。Client 负责展示、控制用户和数据，Server 只拿到用户同意给的东西。

### 两种模式

| 模式 | 数据经不经过 Client | 适用 |
|---|---|---|
| **表单（form）** | 经过，Client 能看到 | 结构化的普通信息：确认、选项、用户名 |
| **URL（url）** | 不经过，用户在外部网页上操作，Client 只看到 URL | 敏感操作：输入 API Key、第三方 OAuth 授权、支付 |

规范的硬性规定：**Server 不得用表单模式要敏感信息**（密码、API Key、访问令牌、支付凭证），这些必须用 URL 模式。姓名、邮箱这类一般资料不在禁止之列，由 Server 自己判断。

能力声明（放在每个请求的 `clientCapabilities` 里）：

```json
{"elicitation": {"form": {}, "url": {}}}
```

空对象 `{"elicitation": {}}` 等同于只支持表单模式。Server 不能发 Client 不支持的模式。

### 表单模式

```json
{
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
```

`mode` 可以省略，省略就是表单模式。`requestedSchema` 是**受限的** JSON Schema：只能是扁平对象，属性只能是以下几种：

| 类型 | 可用的约束 |
|---|---|
| 字符串 | `minLength`、`maxLength`、`format`（`email`、`uri`、`date`、`date-time`）、`default` |
| 数字 | `type` 为 `number` 或 `integer`，`minimum`、`maximum`、`default` |
| 布尔 | `default` |
| 单选枚举 | `enum`；或 `oneOf` 加 `const` / `title`，给每个选项起显示名 |
| 多选枚举 | `type: "array"`，`items` 里放枚举，`minItems`、`maxItems`，是唯一允许的数组 |

限制得这么死，是为了让 Client 能直接生成表单、在提交前校验。

### URL 模式

`2025-11-25` 引入，规范说它的设计以后可能还会变。

```json
{
  "method": "elicitation/create",
  "params": {
    "mode": "url",
    "url": "https://mcp.example.com/ui/set_api_key",
    "message": "请提供你的 API Key 以继续"
  }
}
```

用户同意后，Client 返回 `{"action": "accept"}`。**这只表示用户同意去打开链接，不表示操作已经完成。** 操作在浏览器里进行，Client 不知道结果。Client 重发原请求时，Server 根据 `requestState`（或自己存的状态）判断外部操作有没有完成：完成了就返回结果，没完成就再返回一个 `InputRequiredResult`。Client 应该给用户留一个手动"重试"或"取消"的按钮。

`2025-11-25` 里 Server 用 `notifications/elicitation/complete` 通知完成，那个通知和 `elicitationId` 字段在 `2026-07-28` 都已删除；需要跨重发关联的，自己在 `requestState` 里编码一个 ID。

### 用户的三种回答

| `action` | 含义 | Server 该怎么办 |
|---|---|---|
| `accept` | 用户明确同意并提交。表单模式下 `content` 里是数据；URL 模式下没有 `content` | 处理数据 |
| `decline` | 用户明确拒绝 | 比如提供其他方案 |
| `cancel` | 用户没做选择就关掉了 | 比如稍后再问 |

Server 不能假定 Elicitation 一定成功，必须处理拒绝、取消和 Client 处理失败。

### 用 URL 模式做第三方授权

一个常见场景：MCP Server 背后要调 GitHub、Google 等第三方 API，需要用户授权。这时 MCP Server 是第三方的 **OAuth 客户端**，而不是用 MCP Client 的令牌去访问第三方。

```mermaid
sequenceDiagram
    participant U as 用户（浏览器）
    participant C as MCP Client
    participant S as MCP Server
    participant T as 第三方授权服务器
    C->>S: tools/call（需要第三方权限）
    S->>S: 生成授权链接，把请求和用户身份绑定
    S-->>C: InputRequiredResult<br/>elicitation/create（mode: url，指向 Server 自己的 /connect）+ requestState
    C->>U: 显示完整 URL，征得同意
    U->>S: 打开 /connect（Server 校验是同一个用户）
    S->>U: 重定向到第三方授权页
    U->>T: 登录并授权
    T->>S: 回调，带授权码
    S->>S: 换取令牌，和用户身份绑定保存
    C->>S: 重发 tools/call（inputResponses: accept，requestState）
    S-->>C: 结果
```

四条原则：

1. **第三方凭证不得经过 MCP Client**
2. **MCP Server 不得把 Client 给它的令牌拿去访问第三方**，那是被禁止的"令牌透传"
3. 用户直接授权 MCP Server，整个过程在 MCP 协议之外
4. MCP Server 负责保存和管理第三方令牌，所以这种 Server 必须有状态

URL 模式**不能**用来给 MCP Server 自己做授权，那是[MCP 授权](../authorization/)的事。

**防钓鱼**：攻击者可以触发一个 URL 模式请求，把链接发给受害者点击，受害者完成授权后，令牌会绑到攻击者的账号上。所以 Server 必须确认"打开链接的人"就是"发起请求的人"。做法是链接指向 Server 自己的页面（如 `https://mcp.example.com/connect?...`），在那里检查会话 Cookie 是不是同一个用户，再跳转到第三方。

### 安全要求

Client：

- 清楚显示是哪个 Server 在要信息
- 表单模式下，让用户提交前能检查和修改
- URL 模式下：**不得**预先请求 URL；**不得**未经同意打开；**必须**展示完整 URL；必须用 Client 和 LLM 都看不到内容的方式打开；应该突出显示域名，对 Punycode 等可疑 URL 给出警告

Server：

- 必须把 Elicitation 和 Client 及用户身份绑定
- URL 里不得放用户的敏感信息，不得给出"预先认证过"的 URL
- 不能信任用户自报的身份（"我是 joe@example.com"），要以[授权](../authorization/)确定的身份为准
- 校验收到的数据符合 Schema

## 已废弃的功能

读 `2025-11-25` 及以前的资料会经常看到它们，这里简单说明。

### Roots

Client 告诉 Server "你可以在哪些目录里操作"，一组 `file://` URI。旧版里 Server 发 `roots/list` 请求，Client 在目录变化时发 `notifications/roots/list_changed`。

`2026-07-28` 里这个通知已删除，`roots/list` 只能通过 MRTR 请求，整个功能废弃。替代：把目录当工具参数传，或者用资源 URI、Server 的启动配置。

### Sampling

Server 借用 Client 的模型生成内容：Server 发 `sampling/createMessage`，带消息、系统提示词、`maxTokens`、`modelPreferences`（模型名提示加成本、速度、智能三个优先级），Client（经用户同意后）调自己的模型，把结果返回。`2025-11-25` 还加了 `tools` 和 `toolChoice`，允许在采样里让模型调用工具，形成多轮工具循环。

设计初衷是让 Server 不用自带 API Key 也能用 LLM。`2026-07-28` 废弃它，理由是 Server 直接集成 LLM 提供商的 API 更简单。`includeContext` 的 `"thisServer"`、`"allServers"` 两个值更早就废弃了，会跟着 Sampling 一起删除。

### Logging

Server 声明 `logging` 能力后，可以发 `notifications/message`，带 `level`（syslog 的八个级别，从 `debug` 到 `emergency`）、`logger` 和 `data`。

`2026-07-28` 去掉了 `logging/setLevel`，改成每个请求在 `_meta` 里带 `io.modelcontextprotocol/logLevel`；请求没带这个字段，Server 就不能为它发日志，日志只在这个请求的响应流上发。同时整个功能废弃，替代：stdio 写 `stderr`，可观测性用 OpenTelemetry（`_meta` 里的 `traceparent` 等字段就是为此保留的）。
