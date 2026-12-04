---
title: "Agentic Commerce Protocol"
linkTitle: "Agentic Commerce Protocol"
weight: 30
date: 2026-12-04
description: >
  Agentic Commerce Protocol：OpenAI 与 Stripe 维护的 Agent 结账协议，ChatGPT 即时结账的基础；结账会话、委托支付、能力协商、支付处理器、发现文档、版本与治理，以及和 UCP 的对比
---

> 依据：[agentic-commerce-protocol/agentic-commerce-protocol](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) 仓库的 `rfcs/`、`spec/2026-04-17/`、`changelog/`、`docs/governance.md`、`MAINTAINERS.md`（2026-12-04 克隆的 main 分支）。

> 名字提示：它的缩写也是 ACP，和编辑器协议 Agent Client Protocol、并入 A2A 的 IBM Agent Communication Protocol 都不是一回事，见 [ACP 辨析](../../overview/acp-disambiguation/)。本站对它一律写全称。

## 是什么

"连接买家、他们的 AI Agent 和商家，完成购买"的交互模型和开放标准。ChatGPT 里的即时结账（Instant Checkout）就基于它：用户在对话里说要买，Agent 平台替用户和商家完成结账，商家仍是记账商户。

三方各得：

| 角色 | 得到什么 |
|---|---|
| 商家 | 通过 AI Agent 触达高意向买家，用现有的电商基础设施 |
| AI Agent | 在应用里嵌入购物，自己**不当记账商户** |
| 支付服务商 | 处理 Agent 交易，在买家、Agent、商家之间传递安全的支付令牌 |

| 项 | 内容 |
|---|---|
| 发起 | OpenAI 与 Stripe，2025-09-29 发布 |
| 状态 | **beta** |
| 当前版本 | `2026-04-17`（上一版 `2026-01-30` 已弃用） |
| 维护 | OpenAI、Stripe 为创始维护者；**Meta 已加入**技术指导委员会 |
| 许可 | Apache 2.0 |
| 官网 | [agenticcommerce.dev](https://agenticcommerce.dev/) |

## 结账：核心 API

商家实现这组 REST 接口，Agent 平台调用：

| 操作 | 方法和路径 | 返回 |
|---|---|---|
| 创建结账会话 | `POST /checkout_sessions` | 201 |
| 更新 | `POST /checkout_sessions/{id}` | 200 |
| 查询 | `GET /checkout_sessions/{id}` | 200 / 404 |
| 完成 | `POST /checkout_sessions/{id}/complete` | 200 |
| 取消 | `POST /checkout_sessions/{id}/cancel` | 200；已完成或已取消返回 405 |

设计目标（RFC 第 1 节）：

- 每个响应都返回**权威的购物车状态**，Agent 照着展示
- **付款走商家自己的通道**，委托支付是可选的另一份规范
- 靠幂等键支持安全重试，靠认证和请求签名保证安全

请求头：

| 头 | 要求 |
|---|---|
| `Authorization: Bearer <token>` | 必须 |
| `API-Version` | 必须，日期格式；不支持时服务端应在错误里列出 `supported_versions` |
| `Idempotency-Key` | **所有 POST 必须带**，建议 UUID v4。同一个键、请求体语义相同就重放之前的响应（带 `Idempotent-Replayed: true`），请求体不同就报冲突 |
| `Request-Id` | 建议 |
| `Signature`、`Timestamp` | 建议：对规范化的 JSON 签名 |

结账会话的 `status`：

| 状态 | 含义 |
|---|---|
| `not_ready_for_payment` | 还缺信息（如地址、配送方式） |
| `ready_for_payment` | 可以付款 |
| `authentication_required` | 需要 3DS 等消费者认证 |
| `in_progress` | 处理中 |
| `completed` | 已完成，生成订单 |
| `canceled` | 已取消 |

订单之后的变化（`order_create`、`order_update`）由商家通过 **Webhook** 推给 Agent 平台，用 HMAC（`Merchant-Signature`）签名。订单对象支持按行跟踪已订、当前、已发货数量，履约事件日志，以及退款、退货、争议等调整。

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as Agent 平台（如 ChatGPT）
    participant PSP as 支付服务商（如 Stripe）
    participant M as 商家
    U->>A: 我要买这个
    A->>M: POST /checkout_sessions（商品、能力）
    M-->>A: 会话：not_ready_for_payment，价格、配送选项
    A->>M: POST /checkout_sessions/{id}（地址、配送方式）
    M-->>A: ready_for_payment
    U->>A: 确认购买
    A->>PSP: POST /agentic_commerce/delegate_payment（卡 + 额度）
    PSP-->>A: 限定额度的支付令牌
    A->>M: POST .../complete（令牌）
    M->>PSP: 用令牌扣款
    M-->>A: completed，订单
    M--)A: Webhook：order_update（发货、退款等）
```

## 委托支付

这是 Agentic Commerce Protocol 解决"卡号交给谁"的办法：Agent 平台把用户的卡交给**支付服务商**，换回一个**受限的令牌**交给商家，平台和商家都不用处理原始卡号。

```text
POST /agentic_commerce/delegate_payment
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `payment_method` | 是 | 目前只支持 `card`：卡号类型（真实卡号 `fpan` 或网络令牌 `network_token`）、是否虚拟卡、有效期、展示用的品牌和末四位等 |
| `allowance` | 是 | **令牌的使用限制**：用途、最高金额、币种、过期时间 |
| `risk_signals` | 是 | 风险信号 |
| `billing_address` | | 账单地址 |
| `metadata` | 是 | 关联用的键值对 |

令牌**只能在 allowance 范围内使用**，到 `expires_at` 失效。这相当于给 Agent 发了一张"一次性、限额、限商家"的卡。

注意和 AP2 的区别：这里的约束由支付服务商发令牌时绑定，没有用户签名的授权凭证；AP2 则要求用户（或用户授权的 Agent 密钥）签名，验证方可以独立核验。

## 能力协商、支付处理器、扩展

`2026-01-30` 引入了三个框架（其中支付处理器是破坏性变更）：

| 框架 | 作用 |
|---|---|
| **能力协商** | 创建结账时 Agent 声明自己的能力，商家返回协商后的集合。比如商家可以说"这笔交易必须 3DS"，Agent 可以事先判断能不能完成 |
| **支付处理器**（Payment Handlers） | 每个处理器完整描述一种支付方式：配置、凭证 Schema、要求；声明凭证委托是必须、推荐还是可选；声明 PCI 要求。新增支付方式（钱包、Agent 令牌、先买后付）不用改协议 |
| **扩展** | 可选的附加功能，第一个是优惠（Discount）扩展 |

能力里的 `services` 取值有 `checkout`、`orders`、`delegate_payment`、`carts`；认证方式有 `3ds`、`biometric`、`address_verification`。

## 发现

商家在 **`/.well-known/acp.json`** 发布发现文档，说明支持哪些能力、哪些 API 版本、哪些传输（`rest`、`mcp`）。Agent 只要知道商家的域名就能开始。具体每次会话的能力协商仍在创建请求里进行。

## 传输

| 传输 | 说明 |
|---|---|
| REST | 核心，OpenAPI 描述 |
| **MCP** | `2026-04-17` 加入：结账操作映射为 MCP 工具，跑在 Streamable HTTP 上，OpenRPC 描述，复用同一套 JSON Schema |

## 版本历史

版本号是日期，请求通过 `API-Version` 头指定。

| 版本 | 主要变化 |
|---|---|
| `2025-09-29` | 首发：结账会话、委托支付 |
| `2025-12-12` | 履约增强；`fulfillment_address` 改名为 `fulfillment_details`（破坏性） |
| `2026-01-16` | 开放的认证提供方模型：商家可指定 3DS 提供方 |
| `2026-01-30` | 能力协商、支付处理器框架（破坏性）、扩展框架、优惠扩展 |
| `2026-04-17` | 购物车（`/carts`）、商品 Feed（商家把商品推给 Agent 托管的 Feed）、订单、委托认证（3DS2）、发现文档、MCP 绑定、营销授权、强制幂等、B2B 的小数数量 |

未发布的变更还包括**意图轨迹**（Intent Traces）：Agent 放弃结账时给出结构化的原因（价格、运费、配送时间……），让商家能针对性地回应，而不是盲目投放再营销广告。

## 治理

| 项 | 内容 |
|---|---|
| TSC | 最多 7 席，每席一个组织；席位由创始维护者 OpenAI 和 Stripe 任命，逐步增加，每季度审查一次 |
| 现任 | 席位 1 OpenAI、席位 2 Stripe、席位 3 **Meta** |
| 提案流程 | SEP（规范改进提案），另有领域工作组 |

## 和 UCP 的对比

| | Agentic Commerce Protocol | UCP |
|---|---|---|
| 主导 | OpenAI、Stripe，Meta 加入 | Google、Shopify |
| 发现 | `/.well-known/acp.json` | `/.well-known/ucp` |
| 能力命名 | 固定的服务名 | 反向域名命名空间，任何人可扩展 |
| 结账 | `/checkout_sessions`，状态 `ready_for_payment` 等 | `/checkout-sessions`，状态 `ready_for_complete` 等，多一个 `requires_escalation` 把用户交回商家 |
| 卡怎么交 | 委托支付：支付服务商发限额令牌 | 支付处理器：平台按凭证提供方的规范获取令牌 |
| 用户授权证明 | 无内置；支持 3DS 等认证 | 可选的 AP2 授权凭证扩展 |
| 传输 | REST、MCP | REST、MCP、A2A、嵌入式 |
| 领域 | 零售 | 零售、外卖、住宿 |
| 治理 | TSC 由创始维护者任命 | 治理委员会 + 领域技术委员会，成员公司更多 |

两者核心模型几乎一样（结账会话 + 令牌化支付 + 订单 + Webhook），Stripe 同时参与两边。商家很可能需要两个都支持；已有集成库同时实现两者（如 NVIDIA 的 Retail Agentic Commerce 参考实现）。
