---
title: "Agent 支付与商业协议"
linkTitle: "支付"
weight: 70
menu:
  main:
    weight: 70
    pre: <i class='fas fa-paper-plane'></i>
date: 2026-12-04
cascade:
- type: "docs"
description: >
  Agent 替人买东西、付钱时用的协议：AP2、UCP、Agentic Commerce Protocol、x402，各管哪一段，怎么配合，怎么选
---

> 本章依据四个项目各自的 GitHub 仓库（2026-12-04 前后）：[google-agentic-commerce/AP2](https://github.com/google-agentic-commerce/AP2)、[Universal-Commerce-Protocol/ucp](https://github.com/Universal-Commerce-Protocol/ucp)、[agentic-commerce-protocol/agentic-commerce-protocol](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol)、[x402-foundation/x402](https://github.com/x402-foundation/x402)。

## 难在哪

现有的电商和支付体系有一个默认前提：**点"付款"的是人本人**。风控、3DS 验证、争议处理都建立在这个前提上。Agent 替人下单打破了它，带来几个新问题：

| 问题 | 例子 |
|---|---|
| **授权**：这笔付款真是用户的意思吗 | Agent 被提示词注入，买了用户没要的东西；Agent "理解错了"，买错了尺码 |
| **接入**：Agent 怎么和成千上万家商家对接 | 每家商家的商品目录、购物车、结账 API 都不一样 |
| **凭证**：卡号怎么交出去 | Agent 平台不应该接触用户的卡号，否则就要承担 PCI 合规 |
| **小额付费**：按次调用的 API 怎么收钱 | 一次调用几分钱，注册账号、绑卡、月结都太重 |
| **争议**：出了问题算谁的 | 用户说"我没让它买"，商家说"你的 Agent 下的单" |

## 四个协议各管一段

| 协议 | 解决哪个问题 | 发起方 | 形态 |
|---|---|---|---|
| [**UCP**](ucp/) | 接入：Agent 和商家之间的商品、购物车、结账、订单 | Google、Shopify 等 | 商业协议，REST / MCP / A2A / 嵌入式 |
| [**Agentic Commerce Protocol**](agentic-commerce/) | 接入 + 凭证：Agent 平台和商家之间的结账，加上支付令牌托管 | OpenAI、Stripe，Meta 加入 | 商业协议，REST / MCP |
| [**AP2**](ap2/) | 授权与争议：用签名的授权凭证证明"用户同意了这笔交易" | Google，规范工作移交 FIDO Alliance | 安全层，嵌在商业协议里 |
| [**x402**](x402/) | 小额付费：用 HTTP 402 让 Agent 按次付费 | Coinbase，现由 x402 Foundation 托管 | 支付协议，HTTP / MCP / A2A |

```mermaid
flowchart TB
    U["用户"] --> SA["购物 Agent / Agent 平台"]
    subgraph commerce["商业层：买什么、怎么下单"]
        UCP["UCP"]
        ACPx["Agentic Commerce Protocol"]
    end
    subgraph trust["信任层：用户真的同意了吗"]
        AP2["AP2 授权凭证"]
    end
    subgraph pay["支付层：钱怎么转"]
        CARD["卡组织、支付服务商<br/>（令牌化的卡）"]
        X402["x402<br/>（稳定币等）"]
    end
    SA --> UCP
    SA --> ACPx
    UCP -.->|"可选扩展"| AP2
    UCP --> CARD
    ACPx --> CARD
    SA -->|"按次调用 API"| X402
    AP2 -.->|"设计上与支付方式无关"| X402
```

关系要点：

- **UCP 和 Agentic Commerce Protocol 是竞争关系**：定位高度重叠（结账会话、购物车、订单、商品目录），一个由 Google 和 Shopify 主导，一个由 OpenAI 和 Stripe 主导。Stripe 两边都参与（UCP 的 Shopping、Payments 技术委员会里有 Stripe 的人）
- **AP2 和 UCP 是互补关系**：AP2 规范明确说自己"作为商业协议里的安全部分"，"设计上与 UCP 兼容"；UCP 有官方的 AP2 授权凭证扩展
- **x402 是另一条路**：不走卡组织，直接用链上资产付款，面向 API、数据这类机器对机器的小额付费；它同时提供 MCP 和 A2A 绑定。Google 另有 `a2a-x402` 实现，并表示会把它和 AP2 对齐

## 一次购物的全过程

以 UCP 加 AP2、用户在场（human present）为例：

```mermaid
sequenceDiagram
    participant U as 用户
    participant SA as 购物 Agent
    participant TS as 可信界面
    participant M as 商家
    participant CP as 凭证提供方（钱包）
    participant PSP as 商家的支付处理方
    SA->>M: GET /.well-known/ucp，协商能力
    SA->>M: 创建结账会话，加商品、地址
    M-->>SA: 结账（带商家签名的 Checkout JWT）
    SA->>TS: 结账内容和付款内容
    TS->>U: 展示，请确认
    U-->>TS: 确认
    TS-->>SA: 用户签名的 Checkout Mandate 和 Payment Mandate
    SA->>CP: Payment Mandate
    CP-->>SA: 限定用途的支付凭证（令牌）
    SA->>M: 完成结账：令牌 + Checkout Mandate
    M->>PSP: 发起扣款
    Note over PSP: 核实这个凭证确实授权给了这次结账
    PSP-->>SA: 支付收据（也发给凭证提供方）
    M-->>SA: 订单 + 结账收据
```

Agentic Commerce Protocol 的流程类似，区别是由 Agent 平台调用支付服务商的"委托支付"接口拿到令牌，没有 AP2 那样用户签名的授权凭证。

## 怎么选

| 场景 | 看哪个 |
|---|---|
| 商家想让各家 AI 助手（Gemini、AI 搜索等）能代用户下单 | UCP |
| 商家想在 ChatGPT 里被直接购买 | Agentic Commerce Protocol |
| 需要可验证的"用户授权"证据，尤其是用户不在场时 Agent 自动下单 | AP2（叠加在商业协议上） |
| API、数据、内容按次收费，调用方是 Agent | x402 |
| Agent 之间（A2A）互相付费 | x402 的 A2A 绑定；或 AP2 |

## 现状（2026-12）

| 协议 | 版本 | 治理 |
|---|---|---|
| AP2 | v0.2（2026-04-28） | 规范标准化工作在 FIDO Alliance 的 Agentic Authentication 和 Payments 两个工作组继续；GitHub 仓库继续放示例和 SDK |
| UCP | `2026-08-25` | 治理委员会（Google、Shopify 常任，加 Stripe，另有 2 席待选）和按领域的技术委员会（购物、外卖、住宿、支付） |
| Agentic Commerce Protocol | `2026-04-17`，beta | TSC 最多 7 席，OpenAI、Stripe 为创始维护者，Meta 加入 |
| x402 | 协议 v2 | x402 Foundation（Linux Foundation），技术章程 2026-03-31；TSC：Coinbase、Cloudflare、Stripe |

四个协议都还在快速变化：AP2 的 v0.2 和 v0.1 的授权凭证类型完全不同；UCP 一年发了四个版本；Agentic Commerce Protocol 每个版本都弃用上一版。读二手资料时一定要看日期。

## 页面

- [AP2](ap2/)：角色、两种授权凭证、开放与封闭、用户在场与不在场、SD-JWT
- [UCP](ucp/)：`/.well-known/ucp` 和能力协商、命名空间、结账状态机、支付处理器、传输、治理
- [Agentic Commerce Protocol](agentic-commerce/)：结账会话、委托支付、能力协商、发现文档、版本历史、治理
- [x402](x402/)：402 流程、三个 HTTP 头、支付方案、结算服务、MCP 和 A2A 绑定

注意："ACP" 这个缩写还指另外几个协议，见 [ACP 辨析](../overview/acp-disambiguation/)。本章说 Agentic Commerce Protocol 时一律写全称。
