---
title: "治理归属"
linkTitle: "治理"
weight: 20
date: 2026-12-04
description: >
  各协议的发起方与托管组织：AAIF、Linux Foundation、FIDO Alliance 等
---

> 核实时间：2026-12-04。依据以 Linux Foundation、FIDO Alliance、W3C、Google 和各协议官网的一手发布为主，来源列在文末。

## 为什么要看治理

选一个协议，等于把一部分架构押在它上面。治理决定了：

- **谁能改规范**：一家公司说了算，还是多方参与的委员会
- **会不会突然变向**：厂商主导的协议可能随商业策略调整，基金会托管的变更要走公开流程
- **商标和中立性**：托管在中立基金会，竞争对手才愿意投入

## 总表

| 协议 | 发起方 | 发布 | 现在的托管方 | 托管时间 |
|---|---|---|---|---|
| MCP | Anthropic | 2024-11 | AAIF（Linux Foundation） | 2025-12-09，AAIF 创始项目 |
| AGENTS.md | OpenAI | 2025-08 | AAIF | 2025-12-09，AAIF 创始项目 |
| goose | Block | 2025-01 | AAIF | 2025-12-09，AAIF 创始项目 |
| A2A | Google | 2025-04 | Linux Foundation，现为 AAIF 项目 | 2025-06-23 进入 LF；2026-10 之前并入 AAIF（具体日期未确认） |
| Agent Skills | Anthropic | 2025-10，2025-12 开放为标准 | AAIF | 2026-10-22 |
| ACP（Agent Client Protocol） | Zed | 2025-08-27 | Zed 与 JetBrains 共同维护 | — |
| AG-UI | CopilotKit | 2025-05 | CopilotKit 主导，未进入中立基金会 | — |
| A2UI | Google | 2025-12 | Google 主导 | — |
| MCP Apps | MCP-UI 社区、Anthropic、OpenAI | 2026-01 稳定 | MCP 官方扩展，随 MCP 在 AAIF | — |
| Matrix | Matrix.org（2014） | 2014 | Matrix.org Foundation（非营利） | 2018 成立基金会 |
| AGNTCY | Cisco（与 LangChain、Galileo 合作） | 2025-03 | Linux Foundation | 2025-07-29 |
| ANS（Agent Name Service） | 社区（DistributedApps.ai 的 Ken Huang 主导初始开发） | 2025 | Linux Foundation | 2026-11-10 |
| ANP（Agent Network Protocol） | 开源社区（常高伟） | 2024 | W3C AI Agent Protocol 社区组（孵化） | 社区组 2025-05-08 提议成立 |
| AP2 | Google | 2025-09 | FIDO Alliance | 2026-04-28 |
| UCP | Google 与 Shopify、零售商 | 2026-01 | 多家公司组成的 Tech Council，未进入基金会 | — |
| Agentic Commerce Protocol | OpenAI 与 Stripe | 2025-09-29 | OpenAI、Stripe 维护，Meta 加入 TSC；Apache 2.0 | — |
| x402 | Coinbase | 2025-05 | x402 Foundation（Linux Foundation） | 2026-04-02 |
| Agent Communication Protocol | IBM | 2025-03 | 已并入 A2A，停止独立开发 | 2025-08 |

## 托管组织

```mermaid
flowchart TB
    LF["Linux Foundation"]
    subgraph AAIF["Agentic AI Foundation（AAIF）<br/>2025-12 成立，10 个项目"]
        direction LR
        P1["MCP"]
        P2["A2A"]
        P3["AGENTS.md"]
        P4["Agent Skills"]
        P5["goose"]
        P6["Open Responses · OpenEnv<br/>OpenSandbox · Agent Router · agentgateway"]
    end
    X["x402 Foundation"]
    AG["AGNTCY"]
    AN["ANS"]
    LF --> AAIF
    LF --> X
    LF --> AG
    LF --> AN
    FIDO["FIDO Alliance"] --> AP2["AP2"]
    W3C["W3C 社区组"] --> ANP["ANP"]
    MF["Matrix.org Foundation"] --> MX["Matrix"]
    subgraph Vendor["厂商主导"]
        direction LR
        V1["AG-UI（CopilotKit）"]
        V2["A2UI（Google）"]
        V3["ACP（Zed、JetBrains）"]
        V4["Agentic Commerce Protocol<br/>（OpenAI、Stripe）"]
        V5["UCP（Tech Council）"]
    end
```

### Agentic AI Foundation（AAIF）

- 2025-12-09 由 Linux Foundation 宣布成立，创始项目是 MCP（Anthropic）、goose（Block）、AGENTS.md（OpenAI）
- 2026-10-22 新增四个项目：Agent Skills（Anthropic）、Open Responses（OpenAI）、OpenEnv（Hugging Face）、OpenSandbox（阿里巴巴），总数达到 10 个。其余是 A2A、Agent Router、agentgateway
- 会员从 2026-02 的 146 家增长到 2026-10 的 305 家
- 意义：Agent 领域最重要的两个协议 MCP 和 A2A 现在在同一个基金会下，两大模型厂商 Anthropic 和 OpenAI 都把自己的标准捐了进来

### Linux Foundation 的其他项目

| 项目 | 时间 | 要点 |
|---|---|---|
| AGNTCY | 2025-07-29 | Cisco 2025-03 开源；Cisco、Dell、Google Cloud、Oracle、Red Hat 为创始成员 |
| x402 Foundation | 2026-04-02 | Coinbase 创建 x402，基金会由 Coinbase、Cloudflare、Stripe 发起；表示支持的有 AWS、American Express、Google、Mastercard、Microsoft、Shopify、Visa 等 22 家 |
| ANS | 2026-11-10 | 2026-06 宣布意向，11 家组织参与，包括 Cisco、Cloudflare、DigiCert、GoDaddy、Salesforce、OWASP |

A2A 在 2025-06-23 进入 Linux Foundation 时的创始组织是 AWS、Cisco、Google、Microsoft、Salesforce、SAP、ServiceNow；2026-04 时已有 150 多家组织支持。IBM 的 Agent Communication Protocol 在 2025-08 并入 A2A，IBM 加入了 A2A 的技术指导委员会。

### FIDO Alliance：AP2

- 2026-04-28，Google 把 AP2 捐给 FIDO Alliance，同时发布 AP2 v0.2；Mastercard 贡献了与 Google 共同开发的 Verifiable Intent
- FIDO 为此新设两个工作组：Agentic Authentication（由 CVS Health、Google、OpenAI 的成员担任主席）和 Payments（由 Mastercard、Visa 的成员担任主席）
- 选 FIDO 的逻辑：AP2 的核心是"证明用户真实授权"，这正是 FIDO（无密码认证、通行密钥）的专长

### W3C 社区组：ANP

- W3C AI Agent Protocol Community Group 由常高伟在 2025-05-08 提议成立，主席是常高伟和 Song XU
- 社区组的草案列表里有 ANP 白皮书（2025-05-23）
- 注意：W3C 社区组任何人都可以开设，**不等于 W3C 标准，也不代表 W3C 背书**

### 厂商主导

| 协议 | 现状 |
|---|---|
| AG-UI | CopilotKit 发起和主导，很多框架适配包也由它维护；规范 1.0 已冻结，见 [AG-UI 采用情况](../../ui/ag-ui/adoption/) |
| A2UI | Google 主导 |
| ACP（Agent Client Protocol） | Zed 发起，2026-02 起 JetBrains 的成员担任 Lead Maintainer |
| Agentic Commerce Protocol | OpenAI 与 Stripe 为创始维护者，TSC 最多 7 席、由两家任命，Meta 已加入（仓库 `docs/governance.md`）；Apache 2.0；没有进入基金会 |
| UCP | 治理委员会 5 席（Google、Shopify 常任，现有 Stripe 一席，2 席待选，2028-12 前空缺席位由 Google 代理投票）；按领域分购物、外卖、住宿、支付四个技术委员会，购物委员会有 Google、Shopify、Etsy、Meta、Amazon、Target、Stripe、Salesforce、Wayfair、Microsoft（UCP 组织的 `MAINTAINERS.md`，2026-12） |

## 时间线

```mermaid
timeline
    2014 : Matrix
    2024-11 : MCP 发布
    2025-03 : IBM Agent Communication Protocol : AGNTCY 开源
    2025-04 : A2A 发布
    2025-06 : A2A 进入 Linux Foundation
    2025-07 : AGNTCY 进入 Linux Foundation
    2025-08 : Agent Client Protocol 发布 : IBM ACP 并入 A2A
    2025-09 : AP2 发布 : Agentic Commerce Protocol 发布
    2025-12 : AAIF 成立（MCP、goose、AGENTS.md）
    2026-01 : UCP 发布 : MCP Apps 稳定
    2026-04 : x402 Foundation 成立 : AP2 捐给 FIDO Alliance
    2026-10 : AAIF 达到 10 个项目（含 A2A、Agent Skills）
    2026-11 : ANS 进入 Linux Foundation
```

## 趋势与选型建议

1. **核心层已经中立化**：MCP、A2A、Agent Skills、AGENTS.md 都在 AAIF。这几层可以放心作为长期标准
2. **用户界面层还由厂商主导**：AG-UI、A2UI、ACP 都没有进入中立基金会。好在它们都是开源许可、规范公开，风险主要是方向由一家公司决定。用的时候在网关里做一层适配，留出替换的余地
3. **支付层分散**：AP2 在 FIDO、x402 在 LF，UCP 和 Agentic Commerce Protocol 还在厂商手里，而且 UCP 与 Agentic Commerce Protocol 有竞争关系（Stripe 两边都参与）。这一层观望比押注更稳妥
4. **身份与发现层最不成熟**：ANS 刚进入 LF，ANP 在 W3C 社区组孵化，AGNTCY 和它们有重叠也在对接
5. **IM 层有成熟的独立标准**：Matrix 由自己的非营利基金会维护十多年，在欧洲公共部门广泛使用，见 [Matrix 采纳情况](../../ui/matrix/adoption/)

## 来源

- [Linux Foundation：AAIF 成立](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)（2025-12-09）
- [Linux Foundation：AAIF 新增四个项目](https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox)（2026-10-22）
- [Linux Foundation：A2A 项目成立](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)（2025-06-23）
- [Linux Foundation：A2A 超过 150 家组织](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year)（2026-04-09）
- [LF AI & Data：ACP 并入 A2A](https://lfaidata.foundation/?p=7689)（2025-08）；[IBM Research：Agent Communication Protocol](https://research.ibm.com/projects/agent-communication-protocol)
- [Linux Foundation：AGNTCY](https://www.linuxfoundation.org/press/linux-foundation-welcomes-the-agntcy-project-to-standardize-open-multi-agent-system-infrastructure-and-break-down-ai-agent-silos)（2025-07-29）
- [Linux Foundation：x402 Foundation](https://www.linuxfoundation.org/press/linux-foundation-is-launching-the-x402-foundation-and-welcoming-the-contribution-of-the-x402-protocol)（2026-04-02）
- [Linux Foundation：Agent Name Service](https://www.linuxfoundation.org/press/linux-foundation-welcomes-agent-name-service-to-bring-verifiable-identity-and-discovery-to-ai-agents)（2026-11-10）
- [Google：AP2 捐给 FIDO Alliance](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/)、[FIDO Alliance 公告](https://fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/)（2026-04-28）
- [W3C AI Agent Protocol Community Group](https://www.w3.org/community/agentprotocol/)
- [Agentic Commerce Protocol](https://agenticcommerce.dev/)
- [Matrix.org Foundation](https://matrix.org/foundation/)
