---
title: "AP2 (Agent Payments Protocol)"
linkTitle: "AP2"
weight: 10
date: 2026-12-04
description: >
  AP2：用签名的授权凭证（Mandate）证明"用户同意了这笔交易"；五种角色、Checkout 与 Payment 两种 Mandate、开放与封闭、用户在场与不在场
---

> 依据：[google-agentic-commerce/AP2](https://github.com/google-agentic-commerce/AP2) 仓库 `docs/` 下的 v0.2 规范（`ap2/specification.md`、`agent_authorization.md`、`checkout_mandate.md`、`payment_mandate.md`、FAQ）。2026-12-04 核实。

## 是什么

AP2 回答一个问题：**Agent 发起的这笔付款，用户真的同意了吗？**

它不是一个完整的购物协议。规范的定位是"商业协议里的一个**安全组件**"：商品目录、结账更新、各方之间具体的 API 都不归 AP2 管，由 UCP 这样的商业协议负责。AP2 只规定怎么用**可验证的授权凭证（Mandate）** 把"用户同意了什么"固定下来，交给商家、支付方验证，出了争议时当证据。

| 项 | 内容 |
|---|---|
| 发起 | Google，0.1.0 于 2025-09-16 发布 |
| 当前版本 | **v0.2**（2026-04-28），和 v0.1 差别很大 |
| 治理 | 2026-04-28 同时宣布捐给 **FIDO Alliance**，规范标准化在 FIDO 的 Agentic Authentication 和 Payments 两个技术工作组继续；GitHub 仓库继续维护示例代码和 SDK |
| 和其他协议 | 设计上与 UCP 兼容；可用于 A2A、MCP；与支付方式无关，卡和稳定币都行 |
| 许可 | Apache 2.0 |
| 官网 | [ap2-protocol.org](https://ap2-protocol.org/) |

## 为什么需要

规范的出发点：**哪怕是行为良好的 Agent，因为它的过程不确定，也需要比人类用户更严格的授权约束。**

在 AP2 看来，只要通信的一方是 Agent（由 LLM 处理），**Agent 本身就是潜在的攻击者**：它可能被提示词注入，可能误解意图。两个确定性系统之间（比如传统网页结账）用普通的 Web 安全就够了；一旦中间有 Agent，就需要防篡改的证据，证明用户批准的就是最后成交的这一笔。

## 五种角色

| 角色 | 缩写 | 职责 | 能不能是 Agent |
|---|---|---|---|
| **购物 Agent**（Shopping Agent） | SA | 找商品、组结账、执行购买 | 预期是 |
| **凭证提供方**（Credential Provider） | CP | 支付凭证的来源（如钱包）；确认这个 Agent 有权用这个凭证，并限定凭证的用途 | 可以是 |
| **商家**（Merchant） | M | 提供和完成结账；确认 Agent 有权买这些东西；负责库存、价格、优惠的正确 | 可以是 |
| **商家支付处理方**（Merchant Payment Processor） | MPP | 处理付款；确认凭证提供方给的凭证确实授权给了这次结账 | 可以是 |
| **可信界面**（Trusted Surface） | TS | 向用户展示内容、获得知情同意，然后生成用户签名的 Mandate | **必须不是** |

一个实体可以同时扮演多个角色。规范要求：**所有验证和处理，不管这个角色是不是 Agent，都必须在确定性代码里做**，不能交给 LLM。

## 两种 Mandate

v0.2 定义两种：

| Mandate | 证明什么 | 谁出示 | 谁验证 | `vct` |
|---|---|---|---|---|
| **Checkout Mandate** | Agent 有权买**这个结账**（买什么） | 购物 Agent | 商家 | 封闭：`mandate.checkout.1`；开放：`mandate.checkout.open.1` |
| **Payment Mandate** | Agent 有权为这个结账**付款**（怎么付） | 购物 Agent | 凭证提供方、卡组织、商家支付处理方 | 封闭：`mandate.payment.1`；开放：`mandate.payment.open.1` |

绑定关系：

- 商家必须给购物 Agent 一个**商家签名的 Checkout JWT**，内容就是这次结账（用 UCP 时就是 UCP 的 Checkout 对象）
- Checkout Mandate 和 Payment Mandate 里都放这个 JWT 的哈希（`checkout_hash`），两者因此绑定到同一次结账
- 为防彩虹表攻击，Checkout JWT 必须用 ECDSA 这类带随机性的签名，不能用 Ed25519 这类确定性签名
- 商家处理完 Checkout Mandate 返回**结账收据**；支付处理方处理完返回签名的**支付收据**，发给购物 Agent、凭证提供方，可能还有卡组织

`vct` 末尾的数字是 Schema 版本，实现必须精确匹配。

读旧资料注意：v0.1 的三种 Mandate 叫 Intent Mandate、Cart Mandate、Payment Mandate，v0.2 规范中已经没有前两者。

## 开放与封闭

Mandate 有两个阶段：

| 阶段 | 内容 | 谁签 |
|---|---|---|
| **开放**（open） | 一组**约束**：可以在哪些商家买、买哪些商品、金额范围、总预算、有效期……还有 Agent 的公钥（`cnf`） | 用户（通过可信界面） |
| **封闭**（closed） | 一次具体的结账和付款 | 用户，或 Agent 用自己的密钥 |

验证方**永远收到封闭的 Mandate**。区别在于怎么信任它的签名。

### 用户在场（Human Present，direct）

用户在可信界面上直接看到封闭的结账和付款，亲自批准。签名来自用户（用户凭证），或来自受信任的 Agent 提供方列表。

这种情况下，规范说其实往往可以直接换成传统的电商流程：商家和可信界面直接通信。

### 用户不在场（Human Not Present，autonomous）

用户事先批准**开放的** Mandate，比如"在这三家店里买一张周五去上海的机票，不超过 1500 元，今晚 12 点前有效"。之后 Agent 找到合适的选项，**用自己的密钥签封闭的 Mandate**，把用户签的开放 Mandate 和它签的封闭 Mandate 一起交给验证方。验证方检查：

1. 委托链（Delegate SD-JWT）有效
2. 开放 Mandate 里的字段在封闭 Mandate 里没被改
3. 每条约束都满足；**不认识的约束一律视为不满足**

几个防滥用的规定：

- 开放 Mandate 必须带 Agent 公钥（`cnf`），`exp` 建议设得尽量短
- 一个开放 Mandate 被拒绝之前，Agent 不能再出示下一个，防止一个授权批准多笔不同的结账
- 只披露和这次验证相关的约束（SD-JWT 的选择性披露），保护隐私

```mermaid
sequenceDiagram
    participant U as 用户
    participant TS as 可信界面
    participant SA as 购物 Agent
    participant V as 商家 / 支付方
    SA->>TS: 开放 Mandate 内容（约束 + Agent 公钥）
    TS->>U: 展示约束
    U-->>TS: 同意
    TS-->>SA: 用户签名的开放 Mandate
    Note over SA: 用户离开，Agent 自己去找
    SA->>V: 创建结账
    V-->>SA: 商家签名的 Checkout JWT
    Note over SA: 用 Agent 密钥签封闭 Mandate
    SA->>V: 开放 Mandate（只披露相关部分）+ 封闭 Mandate
    Note over V: 验委托链、比对字段、逐条检查约束
    V-->>SA: 收据（接受或拒绝）
```

## 约束

**Checkout Mandate 的约束**：

| 类型 | 含义 |
|---|---|
| `checkout.allowed_merchants` | 只能在这些商家买 |
| `checkout.line_items` | 结账里必须是这些商品、这些数量（规范建议按最大流问题来匹配） |

**Payment Mandate 的约束**：

| 约束 | 含义 |
|---|---|
| Agent Recurrence | Agent 可以重复使用这个 Mandate 的条件 |
| Allowed Payees | 只能付给这些商家 |
| Allowed Payment Instruments | 只能用这些支付工具 |
| Allowed PISPs | 只能通过这些支付发起服务商（开放银行场景） |
| Amount Range | 金额范围 |
| Budget | 总额上限，配合 Agent Recurrence 用 |
| Reference | 绑定到对应的开放 Checkout Mandate |
| Execution Date | 执行日期范围 |

可以自定义新的 Mandate 类型和约束类型，建议用反向域名之类防冲突的命名。

## 技术形态

Mandate 用 **SD-JWT VC**（选择性披露的 JWT 可验证凭证）：

| 特性 | 用处 |
|---|---|
| 密钥绑定（Key Binding） | 用户不在场时，Agent 能证明自己持有被授权的那把密钥，并把证明绑定到具体交易 |
| 选择性披露 | Agent 只给验证方看相关的约束，其他保密 |

Mandate 内容的通用字段：`vct`（类型，必填）、`constraints`（约束数组）、`cnf`（Agent 的公钥，开放 Mandate 必填）。规范说也可以用 ISO mDoc 等其他可验证数字凭证代替 SD-JWT。

授权模型分两步，规范把它写成通用框架（以后不只用于支付）：

1. **Mandate 委托**：Agent 生成内容 → 用户在可信界面上看到并同意 → 生成 Mandate 交给 Agent
2. **行为授权**：验证方要求 Agent 证明有权做某事 → Agent 出示 Mandate → 验证方返回收据

委托有两种模型：**用户凭证**（由 Agent 之外、验证方信任的发行方保证可信界面，一个用户凭证可以给多个 Agent 委托）和**受信任的 Agent 提供方**（验证方信任某些 Agent 提供方本身）。

## 和其他协议

- **UCP**：AP2 是 UCP 的可选扩展 `dev.ucp.common.payment.ap2_mandate`；Checkout JWT 就是 UCP 的 Checkout 对象。见 [UCP](../ucp/#和-ap2)
- **x402**：FAQ 说 AP2 与支付方式无关；Google 的 [a2a-x402](https://github.com/google-agentic-commerce/a2a-x402) 是 A2A 加 x402 的实现，会逐步和 AP2 对齐
- **A2A、MCP**：AP2 设计为这两个协议的扩展，Agent 之间传递 Mandate
- **FIDO**：AP2 的核心是"证明用户真实授权"，正是 FIDO（通行密钥、无密码认证）的专长，见[治理归属](../../overview/governance/)
