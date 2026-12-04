---
title: "A2A Agent Card"
linkTitle: "Agent Card"
weight: 70
date: 2026-12-04
description: >
  Agent Card 的字段、发现方式、缓存、签名、认证方案，以及只给认证用户看的扩展 Agent Card
---

## 是什么

Agent Card 是远程 Agent 的"名片"，一个 JSON 文档，说明：我是谁、会做什么（技能）、在哪里能连上（接口）、支持哪些可选能力、你得怎么认证。**每个 A2A Server 都必须提供 Agent Card**，客户端用它来挑选 Agent、配置交互方式。

## 字段

### AgentCard

| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | 是 | 名字 |
| `description` | 是 | 做什么的 |
| `supportedInterfaces` | 是 | 支持的接口，**按优先顺序排列**，见下表 |
| `version` | 是 | Agent 自己的版本（不是协议版本），如 `1.2.0` |
| `capabilities` | 是 | 可选能力，见下表 |
| `defaultInputModes` | 是 | 默认接受的输入媒体类型，如 `["text/plain", "application/json"]` |
| `defaultOutputModes` | 是 | 默认产出的媒体类型 |
| `skills` | 是 | 技能列表 |
| `provider` | | 提供方：`organization`、`url` |
| `documentationUrl` | | 文档地址 |
| `iconUrl` | | 图标 |
| `securitySchemes` | | 认证方案，名字 → 方案 |
| `securityRequirements` | | 调用时需要满足哪些认证方案（及 scope） |
| `signatures` | | JWS 签名，见下文 |

### AgentInterface

| 字段 | 必填 | 说明 |
|---|---|---|
| `url` | 是 | 端点地址 |
| `protocolBinding` | 是 | `JSONRPC`、`GRPC`、`HTTP+JSON`，或自定义绑定的 URI |
| `protocolVersion` | 是 | 这个接口实现的协议版本，如 `"1.0"`、`"0.3"` |
| `tenant` | | 多个 Agent 共用一个端点时用来路由；客户端必须在每个请求里原样带上 |

1.0 把协议版本放到了**每个接口**上，一个 Agent 可以同时提供 0.3 和 1.0 两个接口，平滑升级。

### AgentCapabilities

| 字段 | 说明 |
|---|---|
| `streaming` | 支持 `SendStreamingMessage`、`SubscribeToTask` |
| `pushNotifications` | 支持推送通知 |
| `extendedAgentCard` | 支持认证后获取扩展 Agent Card（0.3 叫顶层字段 `supportsExtendedAgentCard`，1.0 挪到这里） |
| `extensions` | 支持的扩展，见[扩展](../extensions/) |

### AgentSkill

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 技能 ID |
| `name` | 是 | 名字 |
| `description` | 是 | 说明 |
| `tags` | 是 | 标签，便于目录检索 |
| `examples` | | 示例请求，可以是自然语言，也可以是 JSON |
| `inputModes`、`outputModes` | | 覆盖 Card 级的默认媒体类型 |
| `securityRequirements` | | 这项技能单独的认证要求 |

## 一个例子

节选自规范 8.5 节：

```json
{
  "name": "GeoSpatial Route Planner Agent",
  "description": "路线规划、交通分析、自定义地图生成",
  "supportedInterfaces": [
    {"url": "https://georoute-agent.example.com/a2a/v1",   "protocolBinding": "JSONRPC",   "protocolVersion": "1.0"},
    {"url": "https://georoute-agent.example.com/a2a/grpc", "protocolBinding": "GRPC",      "protocolVersion": "1.0"},
    {"url": "https://georoute-agent.example.com/a2a/json", "protocolBinding": "HTTP+JSON", "protocolVersion": "1.0"}
  ],
  "provider": {"organization": "Example Geo Services Inc.", "url": "https://www.examplegeoservices.com"},
  "version": "1.2.0",
  "capabilities": {"streaming": true, "pushNotifications": true, "extendedAgentCard": true},
  "securitySchemes": {
    "google": {"openIdConnectSecurityScheme": {
      "openIdConnectUrl": "https://accounts.google.com/.well-known/openid-configuration"}}
  },
  "securityRequirements": [{"schemes": {"google": {"list": ["openid", "profile", "email"]}}}],
  "defaultInputModes": ["application/json", "text/plain"],
  "defaultOutputModes": ["application/json", "image/png"],
  "skills": [{
    "id": "route-optimizer-traffic",
    "name": "Traffic-Aware Route Optimizer",
    "description": "考虑实时交通计算最优驾驶路线",
    "tags": ["maps", "routing", "traffic"],
    "examples": ["从山景城到旧金山机场，避开收费路段"],
    "outputModes": ["application/json", "application/vnd.geo+json", "text/html"]
  }],
  "signatures": [{"protected": "eyJhbGciOiJFUzI1NiIs...", "signature": "QFdkNLNszlGj..."}]
}
```

## 发现

| 方式 | 怎么做 | 适合 |
|---|---|---|
| Well-Known URI | `GET https://{域名}/.well-known/agent-card.json` | 公开的 Agent，一个域名一个主 Agent |
| 目录（Registry） | Agent 把 Card 发布到目录，客户端按技能、标签等检索 | 企业内部、公开市场 |
| 直接配置 | 硬编码、配置文件、环境变量 | 紧耦合系统、私有 Agent、开发阶段 |

注意：

- Well-known 路径在 0.3.0 从 `agent.json` 改成了 `agent-card.json`，很多旧资料还写着旧路径
- **规范没有定义目录服务的 API**。目录这一层由其他项目补位，比如 AGNTCY 的 Directory、ANS，见[身份与发现](../../identity/)

## 缓存

Agent Card 很少变，但客户端可能频繁拉取，所以用标准 HTTP 缓存：

- 服务端应该返回 `Cache-Control`（带 `max-age`）和 `ETag`（根据 `version` 或内容哈希生成），可以带 `Last-Modified`
- 客户端过期后用 `If-None-Match` 或 `If-Modified-Since` 做条件请求

## 签名

Agent Card 可以用 JWS（RFC 7515）签名，证明没被篡改、确实来自声称的提供方。`signatures` 是数组，每项：

| 字段 | 说明 |
|---|---|
| `protected` | 必填，base64url 编码的 JWS 受保护头，里面有算法、`kid`、`jku` 等 |
| `signature` | 必填，base64url 编码的签名值 |
| `header` | 可选，未保护的头，普通 JSON 对象 |

签名覆盖的内容要先**规范化**：

```mermaid
flowchart LR
    A["Agent Card"] --> B["去掉 signatures 字段"] --> C["去掉取默认值的字段"] --> D["按 RFC 8785 规范化 JSON"] --> E["验证签名"]
    K["用 kid / jku 取公钥<br/>或查可信密钥库"] --> E
```

客户端应该至少验证一个签名再信任这张 Card；公钥要通过 HTTPS 获取；过期或吊销的密钥不能用。允许多个签名，用于密钥轮换。

签名证明的是"这张 Card 是持有某个密钥的人发的"，至于这个密钥属于谁、可不可信，A2A 本身不回答，需要证书体系或 ANS 这类身份层。

## 认证方案

`securitySchemes` 的每个方案是五选一：

| 方案 | 字段 | 说明 |
|---|---|---|
| `apiKeySecurityScheme` | `location`、`name` | API Key，放在 header、query 或 cookie |
| `httpAuthSecurityScheme` | `scheme`、`bearerFormat` | HTTP 认证，如 Bearer、Basic |
| `oauth2SecurityScheme` | `flows`、`oauth2MetadataUrl` | OAuth 2.0 |
| `openIdConnectSecurityScheme` | `openIdConnectUrl` | OpenID Connect |
| `mtlsSecurityScheme` | — | 双向 TLS |

OAuth 2.0 的流程在 1.0 里做了现代化：

| 流程 | 状态 |
|---|---|
| Authorization Code | 支持，新增 `pkceRequired` |
| Client Credentials | 支持 |
| Device Code（RFC 8628） | 1.0 新增 |
| Implicit、Password | 标为废弃 |

凭证怎么拿到，A2A 不管，是**带外**的：客户端自己走 OAuth 流程拿令牌，然后放进 HTTP 头（gRPC 放 metadata）。服务端必须对每个请求做认证，并且只返回当前身份有权看到的任务。

## 扩展 Agent Card

公开的 Card 谁都能看，有些信息不适合公开：内部技能、按客户定制的配置、配额。做法：

1. 公开 Card 里声明 `capabilities.extendedAgentCard: true`
2. 客户端按公开 Card 声明的方案认证
3. 调用 `GetExtendedAgentCard`，拿到更完整的 Card，可能包含公开版没有的技能
4. 在认证会话期间，用扩展版**替换**缓存里的公开版

不同身份可以拿到不同内容。但规范也提醒，扩展 Card 里也不应该放泄露后会被利用的信息，比如内部服务地址、明文凭证。

另外，官方 topics 文档建议：保护 Card 的端点可以用 mTLS、IP 限制、OAuth；目录可以按客户端身份选择性返回 Card；**不要在 Card 里放静态密钥**。
