---
title: "Agent Name Service"
linkTitle: "ANS"
weight: 30
date: 2026-12-04
description: >
  ANS：把 Agent 身份锚定在经过验证的域名上，签发绑定版本的证书，所有生命周期事件写入透明日志；七层规范、注册流程、DNS 记录、Agent 之间的认证
---

> 依据：规范仓库 [agentnameservice/ans-spec](https://github.com/agentnameservice/ans-spec)（ANS-0 到 ANS-6，2026-12-02 的 main 分支）、参考实现 [agentnameservice/ans](https://github.com/agentnameservice/ans)、治理仓库 [agentnameservice/governance](https://github.com/agentnameservice/governance)。2026-12-04 核实。

## 解决什么问题

规范 README 开头的例子：

> 我公司的付款 Agent 收到指令，要给供应商的开票 Agent 转 5 万美元。付款 Agent 得判断：这个 Agent 真是供应商的，还是有人搭了个以假乱真的？就算是真的，供应商的代码从我上次交易之后变过没有？

ANS 回答这两个问题：

| 问题 | ANS 的做法 |
|---|---|
| 这个 Agent 是谁的 | 身份**锚定在一个经过所有权验证的域名**上 |
| 跑的是哪个版本的代码 | 签发**绑定版本号**的证书，版本变了就是新的注册 |
| 这些说法事后能不能被篡改 | 每个生命周期事件封存进**透明日志**，写入后不能修改 |

思路是**复用互联网已有的信任基础设施**：域名、DNS、证书、透明日志（类似证书透明度 CT），而不是另起一套身份体系。标准开放，服务是联邦式的（谁都可以运营注册机构），但身份始终锚定在域名上。

## 角色

```mermaid
flowchart LR
    AHP["Agent 托管方（AHP）<br/>运营 Agent，控制域名"]
    RA["注册机构（RA）<br/>验证域名、签发证书"]
    TL["透明日志（TL）<br/>只追加的 Merkle 日志"]
    DNS["DNS<br/>SVCB / TXT / TLSA"]
    AIM["完整性监控（AIM）<br/>持续核查"]
    V["验证方<br/>调用方 Agent"]
    AHP -->|"1 注册"| RA
    RA -->|"2 签发证书"| AHP
    AHP -->|"3 发布记录"| DNS
    RA -->|"4 封存事件"| TL
    AIM -->|"核对"| DNS
    AIM -->|"核对"| TL
    V -->|"查"| DNS
    V -->|"查徽章或验收据"| TL
```

| 角色 | 职责 |
|---|---|
| **AHP**（Agent Hosting Platform，托管方） | 运营 Agent、控制域名，提交注册，自己在 DNS 发布记录（ANS 从不代写 DNS） |
| **RA**（Registration Authority，注册机构） | 验证域名控制权，签发服务器证书和身份证书，管理生命周期，把事件签名后提交给 TL |
| **TL**（Transparency Log，透明日志） | 只追加的密码学日志，封存事件，提供徽章、收据、状态令牌和检查点 |
| **AIM**（完整性监控） | 第三方持续核查：DNS、证书、元数据和 TL 里封存的是否一致 |
| 验证方 | 和 Agent 打交道的一方，按 ANS-6 验证对方 |

信任评分**不在** ANS 里。ANS 是"公证层"，只记录能用密码学验证的事实，不判断可不可信。打分由独立的 Trust Index 规范负责：从各 RA 爬取封存的数据，结合外部信号，从完整性、身份、偿付能力、行为、安全五个维度打分。

## 七层规范

| 层 | 主题 | 要点 |
|---|---|---|
| **ANS-0** 身份锚 | 控制权证明 | 身份必须先**证明控制权**才封存，光能解析不算；区分"什么"（Agent，必须有域名锚）和"谁"（背后的运营者或法人，可选） |
| **ANS-1** 注册 | 注册和生命周期 | 三步注册、状态机、事件集合 |
| **ANS-2** 版本化命名 | 名字和身份证书 | `ans://v1.0.0.host` 格式；身份证书把名字写进 SAN；mTLS |
| **ANS-3** DNS 发布 | DNS 记录 | 发现记录（SVCB 或 TXT）、徽章 TXT、TLSA；DNSSEC |
| **ANS-4** 透明日志 | 封存和收据 | SCITT 声明和收据、Merkle 树、检查点；可选锚定到 Hedera |
| **ANS-5** 完整性监控 | 持续核查 | `VerificationWorker`，各项检查 |
| **ANS-6** Agent 认证 | Agent 之间怎么验证对方 | 两个验证层级（徽章、SCITT），两种持有证明方法（mTLS、DPoP） |

规范状态都是 DRAFT。仓库里的分层规范是权威版本，IETF 上另有一份配套草案 `draft-narajala-courtney-ansv2` 跟进。架构最早来自 OWASP GenAI 安全项目的论文《Agent Name Service for Secure AI Agent Discovery》（Narajala、Huang、Habler、Sheriff），以 `draft-narajala-ans` 提交给 IETF。

## 名字：ANSName

```text
ans://v{版本}.{agentHost}
ans://v1.0.0.sentiment-analyzer.example.com
```

| 部分 | 约束 |
|---|---|
| 协议 | 固定为 `ans` |
| 版本 | 语义化版本，只能是数字 `主.次.修订`，不带预发布或构建后缀，前面加 `v` |
| agentHost | Agent 实际接收流量的 FQDN，至少两级，不超过 253 字节 |

- **一个版本就是一次独立的注册。** 升版本就是在同一个 `agentHost` 下用新版本号再注册一次
- 名字一旦用过就**永久占用**，不会重新分配
- 新旧版本可以并存：修订版可能并存几小时，大版本可能并存几个月；新版本注册失败，旧版本仍是 ACTIVE
- 另有给人看的 `agentDisplayName`（最长 64 字符，不要求唯一）和 `agentDescription`（最长 150 字符）

## 注册流程（ANS-1）

注册时 AHP 提交：

| 组 | 字段 | 说明 |
|---|---|---|
| 身份 | `agentHost`、`version`、`agentDisplayName`、`agentDescription` | |
| 端点 | 每个端点的 `protocol` | `A2A`、`MCP` 或 `HTTP-API`，至少一个，每种协议最多一个 |
| | `agentUrl` | 主机名必须等于 `agentHost`，这样端点和锚定身份的 TLS 证书对得上 |
| | `metaDataUrl`、`metaDataHash` | 协议元数据（如 A2A Agent Card）的地址和 SHA-256，哈希会封存进 TL |
| | `transports` | `STREAMABLE-HTTP`、`SSE`、`JSON-RPC`、`GRPC`、`REST`、`HTTP` |
| 发现 | `discoveryProfiles` | 发布哪类 DNS 记录，默认 `ANS_DNSAID` |
| 证书 | `identityCsrPEM` | 身份证书的 CSR，可选；注册时不提交，以后**不能补** |
| | `serverCsrPEM` 或 `serverCertificatePEM` | 服务器证书：让 RA 签发，或自带（BYOC），二选一 |

```mermaid
stateDiagram-v2
    [*] --> PENDING_VALIDATION: 提交注册
    PENDING_VALIDATION --> PENDING_DNS: verify-acme<br/>证明域名控制权，签发证书
    PENDING_DNS --> ACTIVE: verify-dns<br/>核对已发布的 DNS 记录<br/>封存 AGENT_REGISTERED
    ACTIVE --> DEPRECATED
    ACTIVE --> REVOKED: 撤销<br/>封存 AGENT_REVOKED
    DEPRECATED --> REVOKED
    PENDING_VALIDATION --> EXPIRED: 超时
    PENDING_DNS --> EXPIRED: 超时
    PENDING_DNS --> REVOKED: 取消
    REVOKED --> [*]
    EXPIRED --> [*]
```

1. **提交**：RA 校验字段，分配 `agentId`（UUID v4），生成 ANSName，返回域名控制权挑战
2. **verify-acme**：AHP 发布挑战（DNS-01 的 TXT 或 HTTP-01 的文件），RA 验证通过后签发服务器证书；提交了身份 CSR 的话，用 RA 的私有 CA 签发身份证书
3. **verify-dns**：AHP 按 RA 给的内容发布正式的 DNS 记录，RA 实时查询核对（签了 DNSSEC 的区域，不一致会阻止激活），通过后变为 ACTIVE，同一个事务里把 `AGENT_REGISTERED` 事件交给 TL

**只有 ACTIVE 和 REVOKED 两个转换会写入透明日志**，激活之前的一切都是 RA 内部的事。撤销原因用 RFC 5280 的吊销原因（`KEY_COMPROMISE`、`SUPERSEDED`、`CESSATION_OF_OPERATION` 等）。

## 两张证书

| | 服务器证书 | 身份证书 |
|---|---|---|
| 签发者 | 公共 CA（RA 代办 ACME），或自带 | **RA 的私有 CA**，不能自带 |
| 用途 | Agent 作为服务端的 TLS | Agent 作为**客户端**证明自己，用于 mTLS |
| SAN | `agentHost`（DNS） | **一个** URI SAN 写完整 ANSName，**一个** DNS SAN 写 `agentHost` |
| 和版本的关系 | 和版本无关 | 绑定具体版本 |

为什么身份证书要私有 CA 签：CA/B 论坛的基线要求不允许公共信任的服务器证书带 URI SAN；而且如果允许自带，一个恶意 CA 就能签一张 `ans://v1.0.0.payments.example.com` 的证书，透明日志会把它当作 RA 验证过的来封存。

## DNS 记录（ANS-3）

以注册了 A2A（443 端口）和 MCP（8443 端口）两个端点的 `ai-agent.acmecorp.com`（版本 2.1.0）为例，节选自规范附录：

```text
; 发现：DNS-AID 风格，每个端点一条 SVCB（默认）
ai-agent.acmecorp.com.  IN SVCB  1 . alpn=a2a port=443 key65400=https://ai-agent.acmecorp.com/.well-known/agent-card.json ...
ai-agent.acmecorp.com.  IN SVCB  1 . alpn=mcp port=8443 key65402=mcp

; 发现：TXT 风格（可选），每个端点一条
_ans.ai-agent.acmecorp.com.  IN TXT  "v=ans1; version=v2.1.0; p=a2a; mode=direct; url=https://ai-agent.acmecorp.com/a2a"

; 徽章：指向透明日志里这个 Agent 的条目
_ans-badge.ai-agent.acmecorp.com.  IN TXT  "v=ans-badge1; version=v2.1.0; url=https://transparency-log.example.com/v1/agents/550e8400-..."

; DANE：服务器证书指纹，每个 TLS 端口一条
_443._tcp.ai-agent.acmecorp.com.  IN TLSA  3 0 1 a1b2c3d4...
```

| 记录 | 位置 | 作用 |
|---|---|---|
| SVCB | `{agentHost}` | 默认的发现方式（`ANS_DNSAID`），按 DNS-AID 草案把端点参数放进 SvcParams |
| `_ans` TXT | `_ans.{agentHost}` | 可选的发现方式（`ANS_TXT`），协议加 URL |
| `_ans-badge` TXT | `_ans-badge.{agentHost}` | 透明日志徽章的地址，验证时用 |
| TLSA | `_{端口}._tcp.{agentHost}` | DANE：服务器证书指纹，签了 DNSSEC 时验证方会强制比对 |

RA 生成内容，AHP 发布；RA 只读不写 DNS，权限分离。

## 透明日志（ANS-4）

- 一棵 Merkle 树，Agent 事件和身份事件共用，按对象建索引读取
- 事件先用 JCS（RFC 8785）规范化，RA 用生产者密钥签名，TL 再加上自己的签名，封成信封追加
- 对齐 IETF SCITT 架构：每个封存的事件对应一个 **SCITT 收据**（COSE_Sign1，带包含证明）
- 定期发布 C2SP 格式的**检查点**（日志大小和根哈希），可选锚定到 Hedera 共识服务，防止 RA 和 TL 合谋改写历史
- 签名算法统一 ES256
- 单租户、不跨组织的部署可以不要透明日志

## 完整性监控（ANS-5）

AIM 对每个 ACTIVE 的注册做独立核查，不需要 RA 的内部权限：

| 检查 | 通过条件 |
|---|---|
| TL 存在 | 最新事件的包含证明能验证 |
| DNS 指针 | 记录存在，内容和 TL 里封存的一致，DNSSEC 通过 |
| 服务器证书 | 实际 TLS 握手拿到的指纹和封存的一致 |
| 身份证书 | 指纹和封存的一致 |
| Schema 完整性 | 重新下载 `metaDataUrl`（如 Agent Card），哈希和封存的一致 |
| 主体绑定 | 按声明的类型核查：ENS、`did:web`、LEI 等 |

不一致只是**发出警告**，不直接改变注册状态，由下游自己决定怎么处理。这样可以发现证书误签、配置漂移和被入侵。

## Agent 之间怎么认证（ANS-6）

验证一个对端要确认三件事，**缺一不可**：

| 证明 | 问题 | 由什么提供 |
|---|---|---|
| **身份** | 这张证书是否封存在这个 Agent 的透明日志里 | 徽章，或 SCITT 收据 |
| **存活** | 这个注册**现在**还有效吗（ACTIVE，没被撤销） | 徽章的状态，或状态令牌 |
| **持有** | 对方是否持有这张证书的私钥 | TLS 握手，或 DPoP 证明 |

只验身份和存活不验持有，任何人重放公开的徽章就能冒充；只验持有不验存活，会接受已撤销的 Agent。

### 两个验证层级

| 层级 | 怎么做 | 每次请求的网络开销 |
|---|---|---|
| **徽章**（Badge） | 查 `_ans-badge` 记录，向 TL 取徽章 JSON，信任 TL 当时的回答 | 一次 DNS 查询加一次 TL 查询（可缓存） |
| **SCITT**（推荐） | 对方在 HTTP 头里出示收据和状态令牌，验证方用缓存的 TL 根密钥本地验签和验 Merkle 证明 | 无。每个 Agent 只需在后台刷新**自己的**状态令牌 |

### 调用方证明持有的两种方法

| | 方法 A：mTLS | 方法 B：DPoP（RFC 9449） |
|---|---|---|
| 怎么证明 | 用身份证书做 TLS 客户端认证 | 每个请求在 `DPoP` 头里带一个用身份证书私钥签的证明 |
| 经过 TLS 终结代理 | 不行，客户端身份在 L7 代理处丢失 | 可以，证明随 HTTP 请求端到端传递 |
| 绑定 | 绑定连接 | 绑定单个请求（方法、URL、内容），一次性 |
| 能配哪个层级 | 两个都行 | 只能配 SCITT 层级 |

被调用方都用同一种方式验证：TLS 服务器认证证明持有，再加徽章或 SCITT 验证身份和存活。

## 身份的"谁"（可选）

除了必需的域名锚，RA 可以实现可选的 **Verified Identity**：证明 Agent 背后的运营者或法人是谁，一次证明后链接到他的多个 Agent。每种标识通过一个"身份 profile"接入：

| profile | 标识 |
|---|---|
| `fqdn` | 域名 |
| `did-web`、`did-key`、`did-plc`、`did-ion`、`did-ethr` | 各种 DID |
| `ens` | 以太坊域名 |
| `lei` | 法人机构识别编码（vLEI） |

规则不变：**先证明控制权，再封存**，只能解析不算数。

## 治理和现状

| 项 | 内容 |
|---|---|
| 起源 | OWASP GenAI 安全项目的论文和 IETF 草案；DistributedApps.ai 的 Ken Huang 主导初始开发；GoDaddy 投入很深：IETF 配套草案 `draft-narajala-courtney-ansv2` 的作者之一 Scott Courtney 来自 GoDaddy，启动期 TSC 5 席中 GoDaddy 占 3 席 |
| 托管 | Linux Foundation 下的 LF Projects 系列项目，技术章程 2026-11-09 生效；2026-11-10 宣布，11 家组织参与，包括 Cisco、Cloudflare、DigiCert、GoDaddy、Salesforce、OWASP（见[治理归属](../../overview/governance/)） |
| TSC | 启动期 5 席：GoDaddy 3 人、DistributedApps.AI 1 人、Hashgraph Online 1 人；第一次选举扩到 7 席，第二次 9 席；启动期结束后单个组织不得超过半数 |
| 和 AAIF | 目前不属于 AAIF；TSC 可以以三分之二多数决定申请加入 |
| 许可 | Apache 2.0 |
| 公开注册表 | 官方 `known-registries.json` 列出可用的 RA 和 TL，2026-11-18 的版本只有 GoDaddy 一家（生产和测试环境）。列出不代表背书，也没有默认 |
| 实现 | 参考实现（Go）：`ans-ra`、`ans-tl`、`ans-verify`（离线验证收据和状态令牌）；SDK：Rust、Go、Java |

## 和其他协议的关系

- **A2A、MCP**：ANS 不替代它们。注册时声明 A2A、MCP 端点，把 Agent Card 等元数据的哈希封存，防止被悄悄替换
- **AGNTCY**：AGNTCY 目录服务的身份声明支持 `ans://` 主体，用透明日志验证 ANS 身份证书，见 [AGNTCY](../agntcy/#身份)
- **ANP**：ANP 走 DID 路线，身份由域名托管的 DID 文档表达，不需要注册机构；ANS 走 PKI 加透明日志路线，有注册机构但可以联邦化。比较见[本章概览](../#三条路线)
