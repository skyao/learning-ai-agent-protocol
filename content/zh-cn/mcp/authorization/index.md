---
title: "MCP 授权与安全"
linkTitle: "授权与安全"
weight: 70
date: 2026-12-04
description: >
  HTTP 传输下基于 OAuth 2.1 的授权：角色、发现、客户端注册、资源指示、颁发者校验、scope 与提权；以及规范列出的常见攻击和防护
---

## 适用范围

| 传输 | 授权怎么做 |
|---|---|
| Streamable HTTP 等基于 HTTP 的传输 | **应该**遵循本页的授权规范 |
| stdio | **不应该**用本规范，从环境（环境变量、配置文件）取凭证 |
| 其他传输 | 必须遵循该协议自身的安全最佳实践 |

授权在 MCP 里是**可选的**：本地 Server、公开的只读 Server 完全可以不做。要做就按这套来，这样任何 Client 都能和任何 Server 完成授权。

## 角色和标准

| MCP 里的角色 | OAuth 里的角色 |
|---|---|
| MCP Server | **资源服务器**（Resource Server），接受访问令牌 |
| MCP Client | **OAuth 客户端**，代表资源所有者（用户）发请求 |
| 授权服务器 | 和用户交互、颁发令牌。可以和 MCP Server 部署在一起，也可以是独立的（如企业的 IdP） |

用到的标准：

| 标准 | 用来做什么 |
|---|---|
| OAuth 2.1（草案） | 基础框架，授权码流程强制 PKCE |
| RFC 9728 Protected Resource Metadata | MCP Server 声明自己的授权服务器在哪，**必须实现** |
| RFC 8414 / OpenID Connect Discovery 1.0 | 授权服务器的元数据，至少提供一种，Client 两种都要支持 |
| Client ID Metadata Documents（草案） | 客户端注册，**推荐** |
| RFC 7591 Dynamic Client Registration | 客户端注册，**已废弃**，只为兼容保留 |
| RFC 8707 Resource Indicators | 令牌绑定到具体的 MCP Server，**Client 必须实现** |
| RFC 9207 Issuer Identification | 防混淆攻击，校验授权响应来自预期的授权服务器 |
| RFC 6750 Bearer Token | 令牌放在 `Authorization` 头 |

## 完整流程

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant C as MCP Client
    participant M as MCP Server
    participant A as 授权服务器
    C->>M: MCP 请求（不带令牌）
    M->>C: 401，WWW-Authenticate 里有 resource_metadata URL
    C->>M: 取 Protected Resource Metadata
    M->>C: 元数据（authorization_servers 等）
    C->>A: 按顺序尝试 OAuth / OIDC 元数据端点
    A-->>C: 授权服务器元数据
    alt Client ID Metadata Document
        Note over C: 用一个 HTTPS URL 当 client_id
        A->>C: 从这个 URL 取客户端元数据
    else 动态注册（已废弃）
        C->>A: POST /register
    else 预先注册
        Note over C: 用已有的 client_id
    end
    Note over C: 生成 PKCE，带上 resource 参数<br/>选择 scope，记下预期的 issuer
    C->>B: 打开授权 URL
    B->>A: 授权请求
    Note over A: 用户同意
    A->>B: 重定向回调：授权码 + iss
    B->>C: 授权码
    Note over C: 校验 iss
    C->>A: 换令牌：code_verifier + resource
    A->>C: 访问令牌（+ 刷新令牌）
    C->>M: MCP 请求，Authorization: Bearer ...
```

## 第一步：找到授权服务器

MCP Server 必须提供 Protected Resource Metadata（RFC 9728），里面的 `authorization_servers` 列出可用的授权服务器。Client 找到它的方式有两种，Client 两种都要支持：

1. **401 响应的 `WWW-Authenticate` 头**里的 `resource_metadata` URL，有就优先用
2. **Well-known URI**，没有上面的头时按顺序尝试：
   - 端点路径下：`https://example.com/.well-known/oauth-protected-resource/public/mcp`
   - 根路径：`https://example.com/.well-known/oauth-protected-resource`

拿到授权服务器的地址（issuer）后，再取它的元数据。issuer 带路径（如 `https://auth.example.com/tenant1`）时按这个顺序尝试：

1. `https://auth.example.com/.well-known/oauth-authorization-server/tenant1`
2. `https://auth.example.com/.well-known/openid-configuration/tenant1`
3. `https://auth.example.com/tenant1/.well-known/openid-configuration`

不带路径时尝试 `/.well-known/oauth-authorization-server` 和 `/.well-known/openid-configuration`。

取到的元数据里的 `issuer` **必须和用来拼 URL 的 issuer 完全一致**，否则丢弃。比如从攻击者的域名取到一份写着 `"issuer": "https://honest.example"` 的文档，必须拒绝。

客户端凭证和颁发它的授权服务器绑定：Client 必须按 issuer 存凭证，不得拿到另一个授权服务器去用；授权服务器变了就必须重新注册。

## 第二步：客户端注册

MCP 的特殊之处：Client 和 Server 往往事先互不认识（用户随手加一个 Server URL），没法提前在每个授权服务器上注册。几种方式，同时支持时按这个优先顺序：

| 顺序 | 方式 | 说明 |
|---|---|---|
| 1 | 预先注册 | Client 已经有这个 Server 的 client_id（硬编码或用户填写） |
| 2 | **Client ID Metadata Document（CIMD）** | 授权服务器元数据里 `client_id_metadata_document_supported: true` 时用 |
| 3 | 动态注册（DCR，RFC 7591） | 授权服务器有 `registration_endpoint` 时用。**`2026-07-28` 起废弃** |
| 4 | 让用户手动输入 | 以上都不行时 |

**CIMD** 的思路：client_id 本身就是一个 HTTPS URL，指向一份 JSON 元数据文档。授权服务器看到 URL 形式的 client_id，就去取这份文档，校验后使用。不需要注册接口，也不会在授权服务器上堆积无数临时客户端。

```json
{
  "client_id": "https://app.example.com/oauth/client-metadata.json",
  "client_name": "Example MCP Client",
  "client_uri": "https://app.example.com",
  "logo_uri": "https://app.example.com/logo.png",
  "redirect_uris": ["http://127.0.0.1:3000/callback", "http://localhost:3000/callback"],
  "grant_types": ["authorization_code"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none"
}
```

（规范 Client Registration 一节的示例。）

要求：URL 必须是 HTTPS 且带路径；文档里至少有 `client_id`、`client_name`、`redirect_uris`；`client_id` 必须和文档 URL 完全一致。授权服务器必须校验这一点，并校验授权请求里的 `redirect_uri` 在文档列出的范围内。

## 第三步：授权请求

### Resource 参数

Client **必须**在授权请求和令牌请求里都带 `resource` 参数（RFC 8707），值是 MCP Server 的规范 URI，如 `https://mcp.example.com/mcp`。不管授权服务器支不支持都要带。

这样颁发的令牌只对这一个 MCP Server 有效。没有它，一个 Server 拿到的令牌可能被拿去访问另一个 Server。

规范 URI 推荐小写的协议和主机、不带末尾斜杠（除非斜杠有实际意义）。

### Scope 怎么选

按最小权限原则，优先顺序：

1. 401 响应 `WWW-Authenticate` 头里的 `scope`
2. 没有的话，用 Protected Resource Metadata 里 `scopes_supported` 的全部；连这个都没有就不带 `scope`

### 校验颁发者（iss）

`2026-07-28` 新增的加固：

- 发起授权前，Client 必须记下所选授权服务器经过校验的 `issuer`，和 PKCE 的 code_verifier 存在一起
- 授权服务器**应该**在授权响应（包括错误响应）里带 `iss` 参数（RFC 9207），并在元数据里声明 `authorization_response_iss_parameter_supported: true`
- Client 收到授权码后、发给任何令牌端点之前，**必须**校验：响应里有 `iss` 就和记下的值做简单字符串比较（不做大小写、端口、斜杠等规范化），不一致就丢弃，连错误信息都不显示；元数据声明了支持但响应里没有 `iss`，也要拒绝

这是为了防"混淆攻击"（mix-up）：Client 同时和多个授权服务器打交道时，恶意授权服务器诱使 Client 把另一个授权服务器的授权码发给自己。规范说以后会把授权服务器带 `iss` 从"应该"升级为"必须"。

## 第四步：使用令牌

- 令牌放在 `Authorization: Bearer <token>` 头里，**每个 HTTP 请求都要带**（协议无状态，没有"连接已认证"这回事）
- 令牌**不得**放在 URL 查询参数里
- MCP Server 必须校验令牌是**颁发给自己的**（audience），无效或过期回 401
- Client 只能发给 Server 它自己的授权服务器颁发的令牌
- **MCP Server 不得接受或转发其他令牌**

刷新令牌：Client 必须保密存储；可以在授权服务器支持时请求 `offline_access`；不能假定一定会拿到刷新令牌。MCP Server 不应该在自己声明的 scope 里列 `offline_access`。

## 权限不足和提权

| 情况 | 状态码 | 说明 |
|---|---|---|
| 没有令牌、令牌无效或过期 | 401 | `WWW-Authenticate` 带 `resource_metadata`，可以带 `scope` |
| 令牌有效但 scope 不够 | 403 | `WWW-Authenticate: Bearer error="insufficient_scope", scope="..."` |

收到 `insufficient_scope` 时，代表用户操作的 Client 应该走**提权（step-up）流程**：算出需要的 scope 集合，重新授权，再重试原请求。重试次数要有上限，失败几次就当作永久的授权失败，避免死循环。用 `client_credentials` 代表自己的 Client 则按自己的策略处理。

## 扩展的授权方式

核心规范只覆盖"用户在浏览器里授权"这一种场景。另外两种由官方[认证扩展](../extensions/#认证扩展)提供：

| 场景 | 扩展 |
|---|---|
| 没有人参与的机器对机器调用：后台服务、CI | OAuth Client Credentials |
| 企业员工通过公司 IdP 统一访问，按组织策略控制 | Enterprise-Managed Authorization |

## 常见攻击与防护

官方《Security Best Practices》列出的攻击，按和读者的关系挑重点：

| 攻击 | 怎么发生 | 防护 |
|---|---|---|
| **令牌透传** | MCP Server 接受不是颁发给自己的令牌，或把 Client 的令牌原样转发给下游 API | 规范明确禁止。Server 只接受 audience 是自己的令牌；访问下游用自己另外获得的令牌 |
| **混淆代理**（Confused Deputy） | 代理型 MCP Server 用一个静态 client_id 连第三方授权服务器。用户授权过一次后，第三方会记住同意；攻击者构造链接，跳过同意页拿到授权码 | 代理 Server 必须为每个 Client 单独征得用户同意，再转到第三方；严格校验 `state` 和 `redirect_uri` |
| **SSRF** | 恶意 Server 在 `resource_metadata`、`authorization_servers`、令牌端点等元数据里填内网地址、云元数据地址（如 `169.254.169.254`），让部署在服务器上的 Client 替它访问 | Client 要求 OAuth 相关 URL 用 HTTPS；拦截私有和保留 IP；对重定向做同样校验；注意 DNS 重绑定 |
| **状态句柄劫持** | 协议无状态后，跨请求的状态靠句柄（工具返回的 ID、`requestState`）。攻击者拿到别人的句柄就能冒用 | 有认证的 Server 不能把"持有句柄"当作授权，每次都要核对句柄属于当前认证用户；句柄要随机、不可猜测 |
| **本地 Server 被利用** | 本地 Server 以用户权限运行。恶意的一键安装配置可以在启动命令里塞任意命令 | Client 安装前必须展示完整命令并征得同意，突出危险操作；Server 运行在沙箱里，限制文件系统和网络 |
| **授权 URL 注入** | 恶意 Server 让 Client 打开 `javascript:`、`file:` 等 URL | Client 只允许 `http://` 和 `https://`，生产环境只允许 HTTPS，用白名单校验 |
| **混淆攻击**（Mix-Up） | 见上文"校验颁发者" | RFC 9207 的 `iss` 校验 |
| **scope 过大** | 一次申请所有权限，令牌泄露后损失大 | 按需申请，需要时再提权 |

另外两份官方指南值得一读：

- **Local Server Security**：先想清楚是否真的要在本地跑；装之前检查来源；把工具定义当作不可信输入；在隔离环境里运行；隔离凭证；限制文件系统访问和出站网络
- **工具描述是不可信的**：工具的 `description` 会进入模型上下文，恶意 Server 可以在里面藏指令（常被称为"工具投毒"）。这是 MCP 被讨论最多的风险之一，规范的应对是"注解和描述视为不可信"加上"调用前让用户确认"
