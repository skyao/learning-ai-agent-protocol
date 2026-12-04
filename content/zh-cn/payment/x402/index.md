---
title: "x402"
linkTitle: "x402"
weight: 40
date: 2026-12-04
description: >
  x402：用 HTTP 402 状态码让 Agent 按次付费；三个 HTTP 头、支付方案（exact、upto、batch-settlement、auth-capture）、结算服务、MCP 与 A2A 绑定、x402 Foundation
---

> 依据：[x402-foundation/x402](https://github.com/x402-foundation/x402) 仓库的 `specs/`（`x402-specification-v2.md`、`transports-v2/`、`schemes/`、`extensions/`）、`README.md`、`TSC.md`（2026-12-04 的 main 分支）。

## 是什么

HTTP 从一开始就预留了状态码 **402 Payment Required**，但几十年来一直没人定义怎么用。x402 给它定了规矩：服务端对没付钱的请求返回 402 和价格，客户端签名付款后重发同一个请求，拿到资源。

它要解决的是**机器对机器的小额付费**：Agent 调一次 API、取一份数据、读一篇文章，可能只值几分钱。传统做法要先注册账号、绑卡、买套餐、拿 API Key，对 Agent 来说太重。x402 让付款**就在 HTTP 请求里完成**，不需要事先建立关系。

| 项 | 内容 |
|---|---|
| 发起 | Coinbase，2025-05 发布 |
| 托管 | **x402 Foundation**（Linux Foundation），技术章程日期 2026-03-31；TSC 成员：Coinbase、Cloudflare、Stripe |
| 协议版本 | v2（v1 仍有文档） |
| 资产 | 稳定币为主（最常用 USDC）；规范目标是支持所有网络（加密和法币）和所有价值形式 |
| SDK | TypeScript、Python、Go、Java；各种 Web 框架中间件 |
| 许可 | Apache 2.0 |
| 官网 | [x402.org](https://x402.org/) |

设计原则（README）：开放标准，不依赖任何单一方；**HTTP 原生**，尽量不增加额外的请求；与网络、代币、币种无关；向后兼容；**信任最小化**：结算服务和资源服务器都不能违背客户端的意图挪动资金；易用，尽量把加密货币的细节藏起来。

## 三个角色

| 角色 | 是谁 |
|---|---|
| **客户端**（Client） | 想付钱拿资源的一方，比如一个 Agent |
| **资源服务器**（Resource Server） | 提供 API、数据、内容的 HTTP 服务 |
| **结算服务**（Facilitator） | 替资源服务器验证付款、在链上结算；资源服务器也可以自己结算 |

## 流程

```mermaid
sequenceDiagram
    participant C as 客户端（Agent）
    participant R as 资源服务器
    participant F as 结算服务
    participant B as 区块链
    C->>R: GET /premium-data
    R-->>C: 402，PAYMENT-REQUIRED 头：价格、可接受的付款方式
    Note over C: 选一种方式，用钱包签名付款授权
    C->>R: GET /premium-data，PAYMENT-SIGNATURE 头
    R->>F: POST /verify
    F-->>R: 有效
    Note over R: 执行请求，准备资源
    R->>F: POST /settle
    F->>B: 提交转账
    F-->>R: 交易哈希
    R-->>C: 200 + 资源，PAYMENT-RESPONSE 头：结算结果
```

这是默认的 `authorization` 流程：**先验证、再执行、后结算**，资源成功执行后才真正转钱。另外两种流程：

| 流程 | 顺序 | 用途 |
|---|---|---|
| `authorization`（默认） | 验证 → 执行 → 结算 | 失败不扣钱 |
| `upfront` | 结算 → 执行 | 服务端先拿到确定的付款 |
| `escrow` | 结算（押金或上限）→ 执行 → 结算（实际金额） | 先锁定，后按实际收费 |

不变式：资源执行之前**至少要做一次**验证或结算。

## HTTP 头

v2 用三个头，内容都是 base64 编码的 JSON：

| 头 | 方向 | 内容 |
|---|---|---|
| `PAYMENT-REQUIRED` | 服务端 → 客户端（402 响应） | `PaymentRequired`：资源说明和可接受的付款方式 |
| `PAYMENT-SIGNATURE` | 客户端 → 服务端（重发的请求） | `PaymentPayload`：选定的方式和签名 |
| `PAYMENT-RESPONSE` | 服务端 → 客户端（最终响应） | `SettlementResponse`：结算结果，如交易哈希 |

v1 用的是 `X-PAYMENT` 和 `X-PAYMENT-RESPONSE`，读旧资料时注意。

`PaymentRequired` 的例子（规范 5.1）：

```json
{
  "x402Version": 2,
  "error": "PAYMENT-SIGNATURE header is required",
  "resource": {
    "url": "https://api.example.com/premium-data",
    "description": "Access to premium market data",
    "mimeType": "application/json"
  },
  "accepts": [{
    "scheme": "exact",
    "network": "eip155:84532",
    "amount": "10000",
    "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
    "payTo": "0x209693Bc6afc0C5328bA36FaF03C514EF312287C",
    "maxTimeoutSeconds": 60,
    "extra": {"name": "USDC", "version": "2"}
  }],
  "extensions": {}
}
```

- `accepts` 可以列多种方式（不同链、不同方案），客户端挑一种
- `amount` 是资产的最小单位：USDC 有 6 位小数，`10000` 就是 0.01 USDC
- `network` 用 CAIP-2 格式：`eip155:8453` 是 Base 主网，`eip155:84532` 是 Base Sepolia 测试网，`solana:...` 是 Solana；非区块链网络也建议用这个格式，如 `ach:us`、`sepa:eu`

客户端的 `PaymentPayload` 里是选定的 `accepted` 加签名的 `payload`。以 EVM 上的 `exact` 为例，签的是一个 EIP-3009 转账授权（从谁、到谁、金额、有效时间窗、随机数），结算服务拿它去链上执行，客户端不用自己发交易、也不用付 gas。

| 错误 | HTTP 状态 |
|---|---|
| 需要付款 | 402 |
| 付款数据格式错误 | 400 |
| 验证或结算失败 | 402 |
| 服务端内部错误 | 500 |

## 支付方案（scheme）

方案定义"钱怎么算"，每个方案再按链分别实现：

| 方案 | 含义 | 例子 |
|---|---|---|
| **`exact`** | 固定金额，服务端事先知道要收多少 | 读一篇文章、调一次固定价格的 API |
| **`upto`** | 授权一个**上限**，实际金额在结算时按用量决定 | 按生成的 token 数收 LLM 调用费 |
| **`batch-settlement`** | 请求时只给一个支付承诺，先放行，之后批量结算 | gas 比单次请求还贵、出块时间跟不上 HTTP 延迟、请求量很大 |
| **`auth-capture`** | 授权上限后有生命周期：可以先冻结、少收、取消、事后退款 | 需要买家保护的可退款付款、延迟交付 |

`exact` 已在 EVM、Solana、Aptos、Stellar、Sui、TON、XRPL、Hedera、闪电网络等十几条链上有规范。

## 结算服务接口

| 接口 | 作用 |
|---|---|
| `POST /verify` | 验证付款数据是否有效，不上链 |
| `POST /settle` | 在链上执行结算 |
| `GET /supported` | 支持哪些方案和网络 |

部署选择：测试时可以用公共结算服务；生产环境要明确选择：用支持目标网络的结算服务商、自己运行、或在资源服务器里自己结算。README 特别提醒不要把 x402.org 的公共结算服务当作主网的默认生产方案。

## 发现：Bazaar

结算服务可以提供 `GET /discovery/resources` 和 `GET /discovery/search`，列出和搜索接受 x402 付款的资源。资源服务器通过 `bazaar` 扩展声明自己的端点（HTTP 方法或 MCP 工具名、输入输出 Schema），让 Agent 能找到可付费调用的 API。

## 扩展

| 扩展 | 作用 |
|---|---|
| `sign-in-with-x` | 用钱包登录（CAIP-122），客户端证明自己控制某个地址，用于已付费用户再次访问 |
| `payment-identifier` | 客户端给付款一个 ID，作为幂等键 |
| `offer-and-receipt` | 资源服务器对报价（`accepts` 里的条款）和收据签名，留下可验证的承诺 |
| `http-message-signatures` | HTTP 消息签名 |
| `eip2612_gas_sponsoring`、`erc20_gas_sponsoring` | 代付 gas |
| `bazaar` | 资源发现 |

## MCP 和 A2A 绑定

x402 不只用于 HTTP：

**MCP**：

1. 客户端调用一个收费工具，不带付款
2. Server 返回 `isError: true` 的工具结果，里面是 `PaymentRequired`
3. 客户端签名后重新调用，付款放在 `_meta["x402/payment"]`
4. Server 验证、执行工具、结算，结果的 `_meta["x402/payment-response"]` 里是结算信息

TypeScript SDK 有专门的 `@x402/mcp` 包。

**A2A**：远程 Agent 把任务置为 `input-required` 状态，在消息 metadata 里放 `x402.payment.status: "payment-required"` 和 `x402.payment.required`；客户端 Agent 在后续消息里提交付款。Google 的 [a2a-x402](https://github.com/google-agentic-commerce/a2a-x402) 是 A2A 加 x402 的实现。

注意：MCP 绑定的流程（工具结果报错、带付款重试）和 MCP `2026-07-28` 版的 [MRTR](../../mcp/patterns/#多轮往返请求mrtr) 思路相同，但用的是自己的 `_meta` 字段，不是 MRTR 的 `InputRequiredResult`。

## 和其他支付协议

| | x402 | 卡支付类协议（UCP、Agentic Commerce Protocol、AP2） |
|---|---|---|
| 场景 | 机器对机器小额付费：API、数据、内容 | 替人购物：实物、服务 |
| 事先关系 | 不需要 | 需要商家接入、支付服务商、用户的卡或钱包 |
| 付款手段 | 链上资产为主 | 卡、钱包，令牌化 |
| 粒度 | 每个 HTTP 请求 | 每次结账 |
| 用户授权证明 | 客户端钱包签名 | AP2 的授权凭证 |

AP2 的 FAQ 说它与支付方式无关，会和 a2a-x402 对齐；UCP 的支付技术委员会里有 Coinbase。两条路线正在接近，但目前仍是各自独立的协议。
