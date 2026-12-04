---
title: "Agent 发现与身份"
linkTitle: "身份"
weight: 60
menu:
  main:
    weight: 60
    pre: <i class='fas fa-paper-plane'></i>
date: 2026-12-04
cascade:
- type: "docs"
description: >
  Agent 的发现与身份：怎么找到一个 Agent，怎么确认它是谁。ANP、AGNTCY、Agent Name Service 三条路线的对比
---

> 本章依据三个项目各自的 GitHub 仓库（2026-12-04 前后的 main 分支）：ANP 的 [AgentNetworkProtocol](https://github.com/agent-network-protocol/AgentNetworkProtocol)，AGNTCY 的 [agntcy](https://github.com/agntcy) 组织，ANS 的 [agentnameservice](https://github.com/agentnameservice) 组织。

## 这一层要解决什么

A2A、MCP 解决的是"连上之后怎么交互"。在那之前还有几个问题，它们都没有完整回答：

| 问题 | 例子 | A2A / MCP 现在怎么做 |
|---|---|---|
| **找**：有哪些 Agent，哪个会做我要的事 | 找一个能订酒店的 Agent | A2A 的 `/.well-known/agent-card.json` 要先知道域名；规范没定义目录服务的 API。MCP 有[注册表](../mcp/registry/)，但只收公开 Server 的安装元数据 |
| **认**：对面真是它声称的那个吗 | 一个自称"某银行付款 Agent"的端点 | A2A Agent Card 可以签名，但签名者的密钥属于谁，A2A 本身不回答 |
| **证**：它现在跑的是哪个版本，有没有被换过 | 供应商的 Agent 上周更新过吗 | 没有 |
| **传**：跨组织通信怎么保证机密 | 多家公司的 Agent 在一个群组里协作 | 靠 HTTPS，中间节点能看到明文 |

这一层还没有收敛，三个主要项目走了三条不同的路，也在互相对接。

## 三条路线

```mermaid
flowchart LR
    subgraph ans["ANS：PKI + 透明日志"]
        A1["域名所有权验证"] --> A2["注册机构签发<br/>绑定版本的证书"]
        A2 --> A3["事件写入透明日志"]
    end
    subgraph anp["ANP：去中心化 DID"]
        P1["域名托管 DID 文档<br/>did:wba"] --> P2["HTTP 消息签名<br/>证明身份"]
    end
    subgraph agntcy["AGNTCY：基础设施组件"]
        G1["OASF 描述"] --> G2["联邦目录<br/>DHT 路由"]
        G3["DID + 可验证凭证"] --> G2
        G4["SLIM 加密消息"]
    end
```

| | **ANS** | **ANP** | **AGNTCY** |
|---|---|---|---|
| 是什么 | 一个身份和命名协议 | 一整套协议族 | 一组开源组件 |
| 信任根 | 域名 + 注册机构的 CA + 透明日志 | 域名 + TLS（DID 文档托管在域名下） | 视组件而定：DID、VC、SPIFFE、目录里的签名声明 |
| 名字 | `ans://v1.0.0.agent.example.com`（带版本） | `did:wba:example.com:user:alice:e1_...`；Handle `alice.example.com` | OASF 记录的内容标识（CID）；SLIM 的分层名字 |
| 有没有中心角色 | 有注册机构，但可以有多家（联邦） | 没有，像电子邮件一样各域自治 | 目录可以自建，也可以联邦 |
| 发现 | DNS 记录（SVCB、TXT） | 域名下的 `/.well-known/agent-descriptions`；搜索服务 | 目录服务按技能、领域查询 |
| 认证 | mTLS 或 DPoP，加徽章或 SCITT 收据 | HTTP 消息签名（RFC 9421） | 视组件而定 |
| 版本和存证 | **强项**：版本绑定证书，透明日志不可篡改 | 无 | 目录记录内容寻址，可签名 |
| 消息传输 | 不管 | ANP-09 端到端加密消息 | SLIM：MLS 端到端加密，群组 |
| 托管 | Linux Foundation（2026-11） | W3C 社区组孵化 | Linux Foundation（2025-07） |
| 背后 | GoDaddy、OWASP GenAI 等 | 开源社区 | Cisco 等 |

### 它们怎么配合

- **AGNTCY ↔ ANS**：AGNTCY 目录服务的身份声明支持 `ans://` 主体，用 ANS 透明日志验证身份证书
- **ANS ↔ A2A、MCP**：ANS 注册时声明 A2A、MCP 端点，把 Agent Card 等元数据的哈希封存，防止被悄悄替换
- **AGNTCY ↔ A2A、MCP**：OASF 记录可以和 Agent Card、MCP 配置互转；SLIM 给 A2A SDK 提供传输
- **ANP ↔ MCP**：`mcp2anp` 让 MCP 应用访问 ANP Agent
- 三者都用到了 MCP 授权里也在用的东西：ANP-05 用 CIMD 做 OAuth 客户端身份，ANS-6 用 DPoP

### 怎么选

| 需求 | 看哪个 |
|---|---|
| 在开放网络上证明"这个 Agent 确实属于某公司，而且代码版本没被换过" | ANS |
| 企业内部或几个伙伴之间建 Agent 注册中心，按能力查找；跨组织加密通信 | AGNTCY |
| 不依赖任何中心平台，让 Agent 用自己的 DID 直接互相认证 | ANP |
| 只是想让别人找到你的 A2A Agent | 先用 A2A 的 well-known Agent Card；MCP Server 用 MCP 注册表 |

三个项目都还在早期：ANS 规范是草案，公开的注册机构只有一家；AGNTCY 组件多、迭代快；ANP 的核心规范已到 1.2，但主流平台的采用情况在一手资料里看不到。

## 页面

- [ANP](anp/)：did:wba、HTTP 签名认证、WNS、Agent 描述与发现、端到端消息
- [AGNTCY](agntcy/)：OASF、目录服务、SLIM、Identity 及新组件
- [ANS](ans/)：七层规范、注册流程、DNS 记录、透明日志、Agent 之间的认证

相关：[A2A Agent Card](../a2a/agent-card/)、[MCP 注册表](../mcp/registry/)、[治理归属](../overview/governance/)
