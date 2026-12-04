---
title: "ANP (Agent Network Protocol)"
linkTitle: "ANP"
weight: 10
date: 2026-12-04
description: >
  ANP：基于 W3C DID 和现有 Web 基础设施的去中心化 Agent 网络协议族；did:wba 身份、HTTP 签名认证、WNS 名字、Agent 描述与发现、端到端加密消息
---

> 依据：规范仓库 [agent-network-protocol/AgentNetworkProtocol](https://github.com/agent-network-protocol/AgentNetworkProtocol)（ANP 1.2，2026-10-22 的 main 分支），仓库同时有中文版（`chinese/` 目录）。2026-12-04 核实。

## 是什么

ANP 自称要做"**Agentic Web 时代的 HTTP**"：一组协议，覆盖 Agent 的身份、命名、发现、协商、安全消息和应用层协作。目标是让来自不同平台的 Agent **不经过中心平台**就能互相认证、发现和通信。

三个出发点（README）：

- **从平台为中心到协议为中心**：数据和服务不该锁在各个平台里，Agent 之间要能直接连接
- **AI 原生的接口**：让 AI 通过 API、协议文档、结构化描述交互，而不是模仿人去浏览网页
- **高效协作**：Agent 能自组织、自协商

| 项 | 内容 |
|---|---|
| 发起 | 开源社区，常高伟发起，2024 年起 |
| 孵化 | W3C AI Agent Protocol 社区组（常高伟 2025-05-08 提议成立并任主席之一）。社区组**不等于** W3C 标准，见[治理归属](../../overview/governance/) |
| 当前版本 | **ANP 1.2**（2026-09-24 发布）；之前 1.1（2026-06-27）、1.0（2025-05-19） |
| 许可 | Apache 2.0 |
| 官网 | [agent-network-protocol.com](https://agent-network-protocol.com/) |

## 分层

```mermaid
flowchart TB
    subgraph app["应用协议层"]
        AD["ANP-07 Agent 描述"]
        DISC["ANP-08 Agent 发现"]
        DOM["领域协议<br/>支付（ANP-10 草案）等"]
    end
    subgraph meta["元协议层（草案，不属于已发布架构）"]
        MP["ANP-06 协议协商"]
    end
    subgraph idl["身份与加密通信层"]
        AUTH["ANP-02 DID 认证"]
        WBA["ANP-03 did:wba"]
        WNS["ANP-04 WNS 名字"]
        AZ["ANP-05 授权（草案）"]
        IM["ANP-09 端到端加密消息"]
    end
    infra["现有互联网基础设施：HTTP、TLS、DNS、CA、CDN、搜索"]
    app --> meta --> idl --> infra
```

**不另起一套网络栈**：复用 HTTP、TLS、DNS、CA、CDN、搜索引擎。

| 编号 | 规范 | 状态（1.2） | 定义什么 |
|---|---|---|---|
| ANP-01 | 技术白皮书 | 信息性 | 愿景、设计原则、概念架构 |
| ANP-02 | DID 认证协议 | 已发布 | 与 DID 方法无关的 HTTP 认证 |
| ANP-03 | did:wba 方法 | 已发布 | 基于 Web 的 DID 方法 |
| ANP-04 | WNS 命名空间 | 已发布 | 人类可读的 Handle，如 `alice.example.com` |
| ANP-05 | 基于 DID 的授权 | 草案 v0.7 | OAuth 客户端身份和 VC 委托 |
| ANP-06 | 通信元协议 | 草案 | Agent 之间协商用什么接口和协议 |
| ANP-07 | Agent 描述协议 | 已发布 | Agent 描述文档 |
| ANP-08 | Agent 发现协议 | 已发布 | 主动和被动发现 |
| ANP-09 | 端到端即时消息 | 已发布目录，部分候选 | 单聊、群聊、设备级端到端加密、附件、跨域联邦 |
| ANP-10 | AP2 支付适配 | 草案 | 把 AP2 适配到 ANP |

## 身份：did:wba

ANP 身份的基础是 **did:wba**（Web-Based Agent），一种 W3C DID 方法，在 `did:web` 的基础上为 Agent 场景做了修改（规范说将来不排除合并回 `did:web`）。

思路像电子邮件：**每个平台用自己的域名托管自己用户的身份**，彼此之间可以互相验证，不需要中心机构。

两种形式：

| 形式 | 例子 | DID 文档在哪 | 用途 |
|---|---|---|---|
| 裸域名 | `did:wba:example.com` | `https://example.com/.well-known/did.json` | 整个域名主体、域级服务身份 |
| 路径型 | `did:wba:example.com:user:alice:e1_<指纹>` | `https://example.com/user/alice/e1_<指纹>/did.json` | 某个用户、Agent 或子身份 |

要点：

- DID 里的域名必须和 TLS 服务器证书匹配，信任落在 HTTPS 上
- 新建的路径型 DID，**最后一段必须是 `e1_` 加公钥指纹**：Ed25519 公钥的 JWK Thumbprint（RFC 7638）做 SHA-256，base64url 编码后 43 个字符。这样用户真正控制自己的私钥，DID 本身就能证明和公钥的绑定，托管平台不能偷偷换钥
- 代价是换钥匙 DID 就变了。所以引入**稳定主体路径**（如 `example.com:user:alice`）：旧 DID 文档里用 `successorDid` 加签名指向新 DID，验证方核对后才认定是同一个主体
- 兼容 secp256k1（`k1_` 前缀，附录 A）和原生 `did:web`（附录 B）

## 认证：ANP-02

一个 Agent 调用另一个 Agent 的 HTTP 接口时，用 **HTTP 消息签名（RFC 9421）** 证明自己是哪个 DID：

```http
POST /api/orders HTTP/1.1
Content-Digest: sha-256=:BASE64_SHA256_DIGEST:
Signature-Input: sig1=("@method" "@target-uri" "@authority" "content-digest");created=1733402096;expires=1733402156;nonce="abc123";keyid="did:wba:example.com:user:alice:e1_...#key-1"
Signature: sig1=:BASE64_SIGNATURE:
```

服务端验证步骤：

1. 检查头齐全；有消息体就按 RFC 9530 校验 `Content-Digest`
2. 从 `keyid` 取出 DID，解析 DID 文档
3. 确认 `keyid` 指向的验证方法存在，且在 DID 文档的 `authentication` 里
4. 按所用 DID 方法的规则校验绑定（did:wba 要核对 `e1_` 指纹）
5. 重建签名基串，验签
6. 检查 `created` / `expires` 在时间窗口内（建议 1 到 5 分钟），用 `(keyid, nonce)` 防重放
7. **认证通过后，另外判断这个 DID 有没有权限**，没有返回 403；认证失败返回 401

认证成功后服务端可以发一个访问令牌，后续请求不必每次都签名。认证本身和 DID 方法无关，did:wba、did:web 都能用。

和 OAuth 的区别：OAuth 需要先在授权服务器注册客户端；DID 认证中，任何拥有 DID 的 Agent 第一次来就能证明身份，服务端只需要能解析 DID 文档。

## 名字：WNS

DID 太长，而且换钥会变。**WNS**（WBA Name Space）提供人类可读的 **Handle**：

```text
alice.example.com          Handle
wba://alice.example.com    分享时可以加 wba:// 前缀，含义相同
```

- 解析：`GET https://example.com/.well-known/handle/alice`，返回对应的 DID
- 双向验证：Handle 解析到 DID；反方向由 Handle 提供方域名下的 DID 确认端点证明"这个 DID 确实由我解析"，DID 文档里不必公开具体的 Handle。这样任何一方都不能单方面篡改映射
- 解析链路：Handle → 解析端点 → DID → DID 文档 → `service` 里的 Agent 描述文档
- **Handle 一旦分配就永久属于这个主体**，不可转让、不可回收，所以可以作为稳定引用，底下的 DID 随换钥变化
- 只定义命名和解析，不管 Handle 怎么注册和管理

## 描述和发现

### Agent 描述（ANP-07）

每个 Agent 发布一份描述文档（JSON-LD），说明自己是谁、提供什么信息和接口、用什么方式认证。节选自规范示例：

```jsonc
{
  "protocolType": "ANP",
  "protocolVersion": "1.0.0",
  "type": "AgentDescription",
  "url": "https://grand-hotel.com/agents/hotel-assistant/ad.json",
  "name": "Grand Hotel Assistant",
  "did": "did:wba:grand-hotel.com:service:hotel-assistant",
  "owner": {"type": "Organization", "name": "Grand Hotel Management Group", "url": "https://grand-hotel.com"},
  "securityDefinitions": {"didwba_sc": {"scheme": "didwba", "in": "header", "name": "Authorization"}},
  "security": "didwba_sc",
  "interfaces": [
    {"type": "NaturalLanguageInterface", "protocol": "YAML", "url": "https://grand-hotel.com/api/nl-interface.yaml"},
    {"type": "StructuredInterface", "protocol": "YAML", "humanAuthorization": true,
     "url": "https://grand-hotel.com/api/booking-interface.yaml"}
  ]
}
```

- 接口分**自然语言接口**和**结构化接口**；结构化接口用 OpenRPC 等现有格式描述，设计上要和 OpenAPI、JSON-RPC 等现有标准互通
- `humanAuthorization: true` 表示调用这个接口需要人类确认（如付款、下单），区分"Agent 可以自动做"和"必须人来批准"
- 文档可以带签名（`proof`）保证完整性

### Agent 发现（ANP-08）

| 方式 | 怎么做 |
|---|---|
| **主动发现** | 只要知道域名：`GET https://{域名}/.well-known/agent-descriptions`，返回这个域名下所有公开 Agent 描述文档的列表（JSON-LD `CollectionPage`，可分页） |
| **被动发现** | Agent 把自己的描述提交给搜索服务（搜索 Agent），供别人检索 |

思路和网站被搜索引擎收录类似。

## 元协议：让 Agent 自己协商（草案）

ANP 白皮书里最有特色的设想：两个 Agent 第一次见面，用**自然语言协商**出双方都能用的通信协议，而不是事先由人约定好接口。

1.2 里 ANP-06 仍是草案，不属于已发布的架构。新版的定位收窄为基于 Agent 描述的"语义协商"：

```text
发现 Agent → 读 Agent 描述 → MetaProtocolInterface
→ anp.get_capabilities → anp.negotiate
→ 选定接口、Profile、安全配置、Schema → 正式调用
```

不再定义新的传输层或加密消息格式，也明确**不要求** AI 生成代码、加载远程代码；需要临时起草协议时，可以用 `natural_language_protocol_drafting` 这类能力，生成代码属于本地实现细节，必须在沙箱里处理。

## 消息：ANP-09

端到端即时消息，按 Profile 拆分：

| Profile | 内容 |
|---|---|
| P1 | 核心绑定 |
| P2 | 身份和发现 |
| P3、P4 | 单聊、群聊的基本语义 |
| P5、P6 | 单聊、群聊的端到端加密（群聊加密是候选） |
| P7 | 附件和对象传输 |
| P8 | 联邦和跨域转发 |
| P9 | @提及 |

单聊按业务 DID 寻址，群聊按群组 DID 寻址；加密到设备级，分发到多设备的事留在接收方的域里处理。模型类似电子邮件或 Matrix 的联邦：每个域运营自己的消息服务，跨域转发。

## 授权：ANP-05（草案）

区分两条路：

- **OAuth**：把 DID 关联到一个 Client ID Metadata Document（CIMD）URL，作为标准 OAuth 客户端身份，和 MCP 授权里的 CIMD 是同一个东西
- **可验证凭证**：用 VC 直接出示来做委托（某人授权某 Agent 代表他做某事）

## 和其他协议的关系

| 对比 | ANP | 对方 |
|---|---|---|
| A2A | 身份是 DID，任何 Agent 都能直接证明自己；发现靠域名的 well-known 和搜索服务 | 身份靠 Agent Card 上声明的 OAuth 等方案；Card 可签名，但签名者是谁要另外确认 |
| MCP | Agent 和 Agent 对等 | 宿主调用工具，一主一从。官方有 `mcp2anp`：一个 MCP Server，让支持 MCP 的应用也能访问 ANP Agent |
| ANS | 去中心化：域名托管 DID 文档，不需要注册机构 | 有注册机构签发证书，透明日志存证；可以联邦化 |
| AGNTCY | 规范为主，一套协议 | 软件组件为主；Identity 也用 DID 和 VC |

ANP 的社区很活跃，但它是社区组孵化的规范，主流平台（模型厂商、云厂商）的采用情况在一手资料里看不到，选型时要考虑这一点。
