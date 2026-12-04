---
title: "UCP (Universal Commerce Protocol)"
linkTitle: "UCP"
weight: 20
date: 2026-12-04
description: >
  UCP：商家把商品目录、购物车、结账、订单统一开放给各家 Agent 的商业协议；/.well-known/ucp、能力协商、命名空间、结账状态机、支付处理器、多种传输、治理
---

> 依据：[Universal-Commerce-Protocol/ucp](https://github.com/Universal-Commerce-Protocol/ucp) 仓库 `docs/specification/`（2026-12-03 的 main 分支，当前发布版本 `2026-08-25`），以及组织级的 `GOVERNANCE.md`、`MAINTAINERS.md`。2026-12-04 核实。

## 是什么

UCP 想解决电商接入的碎片化：给 **平台**（AI Agent 和应用）、**商家**、**支付服务商**（PSP）和**凭证提供方**（CP）一套共同语言。商家接一次 UCP，所有支持 UCP 的 Agent 都能替用户找商品、加购物车、下单、查订单。

三件事：

- **声明**：商家公开自己支持哪些能力，平台自动发现
- **结账**：安全的结账会话，有人或无人参与都行
- **个性化**：通过标准化的数据交换提供个性化购物

| 项 | 内容 |
|---|---|
| 发起 | Google 和 Shopify，2026-01 发布 |
| 版本 | 日期格式：`2026-01-11`、`2026-01-23`、`2026-04-08`、`2026-08-25`（当前） |
| 治理 | 治理委员会（Governing Council）加按领域的技术委员会，见下文 |
| 许可 | Apache 2.0 |
| 官网 | [ucp.dev](https://ucp.dev/) |

## 四类角色

| 角色 | 是谁 |
|---|---|
| **平台**（Platform） | AI Agent、应用，代表用户行动 |
| **商家**（Business） | 卖东西的一方，记账商户 |
| **支付服务商**（PSP） | 商家用来收款的服务商 |
| **凭证提供方**（CP） | 用户的支付凭证来源，如钱包 |

## 发现与能力协商

### 商家的 profile

商家在 **`/.well-known/ucp`** 发布一份 profile，说明支持的协议版本、服务（在哪个端点、用什么传输）和能力。节选自规范：

```json
{
  "ucp": {
    "version": "2026-08-25",
    "services": {
      "dev.ucp.shopping": [
        {"transport": "rest", "endpoint": "https://business.example.com/ucp/v1",
         "schema": "https://ucp.dev/2026-08-25/services/shopping/rest.openapi.json"},
        {"transport": "mcp", "endpoint": "https://business.example.com/ucp/mcp",
         "schema": "https://ucp.dev/2026-08-25/services/shopping/mcp.openrpc.json"},
        {"transport": "a2a", "endpoint": "https://business.example.com/.well-known/agent-card.json"},
        {"transport": "embedded",
         "schema": "https://ucp.dev/2026-08-25/services/shopping/embedded.openrpc.json"}
      ]
    },
    "capabilities": {
      "dev.ucp.shopping.checkout": [{"version": "2026-08-25",
         "schema": "https://ucp.dev/2026-08-25/schemas/shopping/checkout.json"}],
      "dev.ucp.shopping.fulfillment": [{"version": "2026-08-25",
         "schema": "https://ucp.dev/2026-08-25/schemas/shopping/fulfillment.json",
         "extends": "dev.ucp.shopping.checkout"}],
      "dev.ucp.shopping.discount": [{"version": "2026-08-25", "extends": "dev.ucp.shopping.checkout", "...": "..."}]
    }
  }
}
```

（规范原文的版本号是模板变量，这里换成了当前版本；省略了 `spec` 等字段。）

profile 同时发布**签名公钥**，一份文档既用于能力协商，也用于身份验证。

### 平台的 profile

平台也有一份 profile，**每个请求**都通过 `UCP-Agent` 头带上它的 URL。商家据此知道对方支持什么，并验证对方身份。这样就实现了"**免许可接入**"：任何有可发现 profile 的平台都能和任何商家交互，不需要事先注册。

### 协商

```mermaid
sequenceDiagram
    participant P as 平台（Agent）
    participant B as 商家
    P->>B: GET /.well-known/ucp（可选，可缓存）
    B-->>P: 商家 profile：版本、服务、能力
    Note over P: 校验每个能力的 schema URL 和命名空间对得上
    P->>B: 请求（UCP-Agent: 平台 profile URL）
    Note over B: 取平台 profile，算能力交集
    B-->>P: 响应（ucp.version + 本次生效的能力）
```

交集算法：

1. 两边都有的能力名才保留
2. 每个能力取双方都支持的版本里**最新的**（日期最大）；没有共同版本就去掉
3. 扩展（带 `extends`）的父能力不在交集里，就去掉这个扩展；重复直到不再变化

商家每个响应都必须带 `ucp` 字段，写明处理这次请求用的版本和生效的能力。

## 命名空间：反向域名

能力和服务名的格式是 `{反向域名}.{服务}.{能力}`：

| 名字 | 归属 | 服务 | 能力 |
|---|---|---|---|
| `dev.ucp.shopping.checkout` | ucp.dev | shopping | checkout |
| `dev.ucp.lodging.booking` | ucp.dev | lodging | booking |
| `dev.ucp.common.identity_linking` | ucp.dev | common | identity_linking |
| `com.example.payments.installments` | example.com | payments | installments |

**不需要中心注册表**：谁拥有域名，谁就能定义那个命名空间下的能力。规则是能力的 `schema` URL 的主机名反过来，必须等于名字或是名字按标签对齐的前缀。比如 `dev.ucp.shopping.checkout` 的 schema 放在 `ucp.dev` 或 `shopping.ucp.dev` 都行，放在 `evil.example` 就要拒绝；`com.example` 不能冒充 `com.examplecorp.*`。

规范强调：这只证明**来源**（是谁说的），**不证明可信**。要不要用这个能力，由客户端自己决定。

## 能力一览

按服务（领域）划分：

| 服务 | 能力 |
|---|---|
| **shopping**（购物） | Catalog（搜索、查询、商品 Feed）、Cart（购物车）、**Checkout**（结账）、Order（订单）、Ask（向商家提问）；扩展：Fulfillment（履约）、Discount（优惠）、Buyer Consent、Purchase Options、Return Policy |
| **food**（外卖，草案） | Checkout；扩展：Fulfillment、Tip（小费） |
| **lodging**（住宿，草案） | Booking（预订）；扩展：Cancellation Policy |
| **common**（通用） | Identity Linking（用 OAuth 2.0 关联用户在商家的账号）、Location、Feed、Ask；扩展：Loyalty |
| **payment**（支付） | 支付处理器；扩展：AP2 Mandates、Authentication、Split Payments、Terms、3DS 挑战等 |

## 结账

### 操作（REST）

| 操作 | 方法 | 路径 |
|---|---|---|
| 创建结账 | `POST` | `/checkout-sessions` |
| 获取结账 | `GET` | `/checkout-sessions/{id}` |
| 更新结账 | `PUT` | `/checkout-sessions/{id}` |
| 完成结账（下单） | `POST` | `/checkout-sessions/{id}/complete` |
| 取消结账 | `POST` | `/checkout-sessions/{id}/cancel` |

MCP 绑定下是同名的工具，A2A 绑定下是对应的消息。

### 状态

```mermaid
stateDiagram-v2
    [*] --> incomplete
    incomplete --> requires_escalation: 交给买家
    requires_escalation --> incomplete: 可恢复的更新
    incomplete --> ready_for_complete: 信息齐了
    ready_for_complete --> incomplete: 更新或完成时出现可恢复问题
    ready_for_complete --> requires_escalation: 完成结账时需要买家介入
    ready_for_complete --> complete_in_progress: 完成结账（异步）
    ready_for_complete --> completed: 完成结账（同步）
    complete_in_progress --> requires_escalation: continue_url
    complete_in_progress --> completed
    requires_escalation --> completed: 买家经 continue_url 完成
    completed --> [*]
```

（照规范的状态图翻译。`canceled` 可以从任何活跃状态进入，图中省略。）

| 状态 | 含义 | 平台该做什么 |
|---|---|---|
| `incomplete` | 缺信息或有问题 | 看 `messages`，用更新结账补齐 |
| `requires_escalation` | 有些信息 API 拿不到，或需要买家本人输入 | 先解决可恢复的错误，再通过 `continue_url` 把买家交给商家的页面 |
| `ready_for_complete` | 信息齐全 | 可以直接调用完成结账 |
| `complete_in_progress` | 完成请求已受理，商家在处理 | 等待，期间不能再发起完成 |
| `completed` | 下单成功，响应里有 `order` | |
| `canceled` | 失效或过期 | 需要的话重新开一个结账 |

`requires_escalation` 和 `continue_url` 是 UCP 的一个重要设计：**Agent 搞不定的事交还给人**，比如需要登录、需要 3DS 验证、需要商家特有的选项。

## 支付

### 信任三角

规范的出发点：商家和支付凭证提供方之间有既有的法律和技术关系，**平台只是中间人，不应该接触原始的金融凭证**。

| 关系 | 内容 |
|---|---|
| 商家 ↔ 凭证提供方 | 已有合同和 API 密钥 |
| 平台 ↔ 凭证提供方 | 平台调用对方的接口（iframe 或 API）做令牌化，但不拥有资金 |
| 平台 ↔ 商家 | 平台把结果（令牌或授权凭证）交给商家完成订单 |

PCI 范围控制：凭证**只从平台流向商家**，商家不得在响应里回显；平台只处理令牌、加密数据或授权凭证，不碰原始卡号；用 `handler_id` 标明用哪个支付处理器，防止密钥混淆。

### 支付处理器（Payment Handler）

| 角色 | 职责 |
|---|---|
| 凭证提供方 | **定义规范**：发布处理器定义（JSON Schema），说明怎么令牌化、需要哪些配置 |
| 商家 | **配置**：选用某个处理器，在结账响应里给出自己的配置（公钥、商户号） |
| 平台 | **执行**：按处理器的规范和商家的配置去拿令牌 |

付款三步：**协商**（商家在 profile 里列出可用的处理器）→ **获取**（平台直接和凭证提供方交互拿令牌）→ **完成**（平台把不透明的令牌交给商家，商家通过自己和凭证提供方的集成扣款）。规范给了三种示例：平台令牌化、处理方令牌化、加密凭证。

### 和 AP2

需要证明用户授权的场景（尤其是自主 Agent），UCP 支持可选的 **AP2 授权凭证扩展** `dev.ucp.common.payment.ap2_mandate`。商家拿到签名的结账承诺（价格和条款不会中途变），平台提供和购物车状态绑定的签名付款授权。详见 [AP2](../ap2/)。

## 身份认证

商家**应该**认证平台，防冒充、保证完整性。支持：

| 方式 | 特点 |
|---|---|
| API Key | 事先交换 |
| OAuth 2.0 | Client Credentials 等 |
| mTLS | 客户端证书 |
| **HTTP 消息签名**（RFC 9421） | 用 profile 里发布的公钥验证，不需要事先交换密钥，实现免许可接入 |

还和 Web Bot Auth 互通：签名方可以额外发 `Signature-Agent` 头声明自己的密钥。

## 传输

| 传输 | 说明 |
|---|---|
| **REST** | 核心传输，OpenAPI 描述 |
| **MCP** | 能力作为 MCP 工具暴露，OpenRPC 描述 |
| **A2A** | 商家作为 A2A Agent，profile 里指向它的 Agent Card |
| **嵌入式（Embedded Protocol）** | 商家的界面嵌在宿主（如 AI Agent）的 iframe 或 WebView 里，双方用 JSON-RPC 消息通信；用于结账、购物车等需要商家界面的环节 |

## 治理

| 机构 | 组成 | 职责 |
|---|---|---|
| **治理委员会**（GC） | 5 席：Google、Shopify 各 1 个常任席位，3 个选举席位，由两家创始方选出，每年改选。现任：Google、Shopify、Stripe 各一人，2 席空缺 | 协议的治理、整体健康和推广；UCP 所有资产的最终所有者。Google 代管 ucp.dev 域名；**2028-12 前，空缺席位的投票权由 Google 代理** |
| **领域技术委员会**（DTC） | 由 GC 选举 | 各领域的技术方向和设计 |
| 领域工作组（DWG） | 3 家以上组织可以向 GC 提交章程 | 具体工作 |

各技术委员会的成员公司（`MAINTAINERS.md`，2026-12）：

| 委员会 | 成员公司 |
|---|---|
| 购物 | Google、Shopify、Etsy、Meta、Amazon、Target、Stripe、Salesforce、Wayfair、Microsoft |
| 外卖 | Google、Square、Toast、DoorDash、Uber Eats |
| 支付 | Google、Shopify、PayPal、Coinbase、Adyen、Stripe、Global Payments、Ant International，另有 4 席待选 |
| 住宿 | Google（7 席）、Amadeus、Booking.com、Expedia、Hilton、Marriott、Trip.com，另有 4 席待选 |

可以看出 UCP 的治理目前由 Google 和 Shopify 主导，参与的公司很多，包括 Meta、Amazon、Microsoft 这些在其他协议上是竞争对手的公司。

## 和 Agentic Commerce Protocol 的对比

见 [Agentic Commerce Protocol](../agentic-commerce/#和-ucp-的对比)。
