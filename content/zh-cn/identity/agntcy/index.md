---
title: "AGNTCY"
linkTitle: "AGNTCY"
weight: 20
date: 2026-12-04
description: >
  AGNTCY："Agent 互联网"的开源基础设施：OASF 描述 Agent，目录服务发布和查找，SLIM 安全传消息，Identity 证明身份，以及 POLIS、SHADI、AgentBridge 等新组件
---

> 依据：GitHub 组织 [agntcy](https://github.com/agntcy) 下的仓库（`docs`、`oasf`、`dir`、`slim`、`identity-spec`、`governance` 等，2026-12-04 前后的 main 分支）。2026-12-04 核实。

## 是什么

AGNTCY 是一个开源项目集合，做"**Agent 互联网**"（Internet of Agents，IoA）的基础设施：让 Agent 能互相发现、验证能力、安全通信、跨框架和跨组织协作。

它**不是一个协议**，而是一组组件。和本站其他协议的关系是：**不替代 A2A、MCP，而是给它们补上目录、身份和传输**。

| 项 | 内容 |
|---|---|
| 发起 | Cisco（Outshift 团队）2025-03 开源，LangChain、Galileo 参与 |
| 托管 | 2025-07-29 进入 Linux Foundation，Cisco、Dell、Google Cloud、Oracle、Red Hat 为创始成员 |
| 治理 | 技术指导委员会（TSC）负责技术方向，以核心维护者为成员；下设工作组：core、identity、observe-and-eval 等 |
| 许可 | Apache 2.0 |
| 文档 | [docs.agntcy.org](https://docs.agntcy.org/) |

## 组件一览

```mermaid
flowchart TB
    subgraph describe["描述"]
        OASF["OASF<br/>Agent 记录的 Schema"]
    end
    subgraph find["发现"]
        DIR["Agent Directory Service<br/>联邦式目录，DHT 路由"]
    end
    subgraph trust["身份与信任"]
        ID["Identity<br/>DID + 可验证凭证（徽章）"]
        POLIS["POLIS<br/>身份和信任策略"]
    end
    subgraph talk["通信"]
        SLIM["SLIM<br/>安全消息层，MLS 端到端加密"]
        AB["AgentBridge<br/>基于 A2A 的 Agent 互联"]
    end
    subgraph run["运行与观测"]
        SHADI["SHADI<br/>加固的 Agent 运行时"]
        OBS["Observe / Evaluation"]
    end
    OASF --> DIR
    ID --> DIR
    POLIS --> SHADI
    POLIS --> AB
    SLIM --> AB
```

| 组件 | 一句话 | 当前版本 |
|---|---|---|
| **OASF** | 描述 Agent、MCP Server 等"Agent 资源"的统一 Schema | v1.1.1（2026-07-21） |
| **Agent Directory Service**（dir） | 联邦式目录：发布、验证、按能力查找 OASF 记录 | v1.9.2（2026-11-25） |
| **SLIM** | Agent 之间的安全低延迟消息层 | v2.0.0（2026-08-04） |
| **Identity** | Agent、MCP Server、多 Agent 系统的身份和可验证凭证 | — |
| **POLIS** | `did:key` 身份、信任策略、SD-JWT 凭证 | — |
| **SHADI** | 加固的 Agent 运行时：验证身份、受控的密钥访问、系统级沙箱、加密的本地记忆 | — |
| **AgentBridge** | 把 Claude Code、Codex 等命令行编码 Agent 包装成 DID 签名的 A2A 节点，跨主机委托和协作 | — |
| Observe、Evaluation | 多 Agent 系统的可观测性 SDK 和评估 | |
| CSIT | 各组件的持续集成测试 | |
| CoffeeAGNTCY | 演示各组件怎么组合的参考应用 | |

下面细说前四个。

## OASF：描述 Agent

Open Agentic Schema Framework，一套描述"Agent 资源"（Agent、MCP Server 等）**是什么、能做什么**的通用词汇。数据建模的思路和实现都借鉴了网络安全领域的 OCSF（Open Cybersecurity Schema Framework）。

核心是 **record**（记录）对象：

| 部分 | 内容 |
|---|---|
| 基本信息 | 名字、描述、版本、作者、创建时间、遵循的 OASF 版本 |
| **skills** | 能做什么，取自共享的技能分类法 |
| **domains** | 适用领域，取自共享的领域分类法 |
| locators | 在哪：源码仓库、容器镜像等 |
| **modules** | 可组合的附加信息，见下表 |

| 想描述 | 用哪个 module |
|---|---|
| 依赖哪些 MCP Server | MCP module |
| A2A Agent Card | A2A module |
| 提示词、Agent Skills | Language Model modules |
| Agent 系统和工作流的结构 | Agent Spec module |
| 可观测性和评估 | Observability、Evaluation modules |
| 其他 | 私有扩展，仍可校验 |

OASF **不是**运行时、不是通信协议、也不是注册表。它的价值在于**共享的分类法**：不管谁发布的记录，都能用同一套技能和领域词汇搜索。OASF 记录可以和 A2A Agent Card、MCP 配置互相转换；也可以只把技能和领域嵌进 Agent Card 或 AI Catalog 条目（discovery extension）。

## Agent Directory Service：发现

一个分布式目录，存 OASF 记录，按能力查找 Agent。

| 组件 | 作用 |
|---|---|
| Records | 目录里的条目，就是 OASF 记录 |
| Store | 内容寻址存储，底层是 OCI 镜像仓库（如 Zot）。记录按内容标识（CID）存取，天然防篡改、去重 |
| DHT | 分布式哈希表，把技能、领域、模块、定位符映射到记录 ID 和持有它的目录服务器 |
| 内容路由协议 | 把"我要一个会做 X 的 Agent"的查询路由到合适的服务器 |
| Runtime Discovery | 监视 Docker、Kubernetes 里运行的工作负载，动态发现正在运行的 Agent |
| 安全 | 记录签名和验证，SPIFFE/SPIRE 工作负载身份，OIDC 认证 |

- **联邦**：多个独立部署可以互相连接，交换路由信息和记录。可以加入公共网络（生产目录在 `ads.outshift.io`），也可以和选定的伙伴组私有联邦
- 不只是 A2A Agent：MCP Server、Agent Skills 也可以发布和查找
- gRPC 接口，SDK 有 Go、Python、JavaScript、Rust，命令行工具 `dirctl`；另有 MCP Server（`dir-mcp`）让 Agent 自己查目录
- 规范以 IETF 草案 `draft-mp-agntcy-ads` 推进

### 身份

目录里的记录可以带两种签名声明：**记录本身的身份**和**背后所有者的身份**。声明的主体可以是：

| 主体 | 怎么验证 |
|---|---|
| 域名 | 域名公布的密钥 |
| DID | DID 文档里的密钥 |
| SPIFFE ID | 信任包里的证书 |
| **ANS 名字**（`ans://v1.0.0.agent.example.com`） | 声明里带的身份证书，经这个 Agent 的 ANS 透明日志证实 |

声明推送时不立即验证，由协调器（reconciler）定期验证并存储结果，所以密钥轮换、信任包吊销、Agent 被撤销都会在下一轮体现。查询时可以只要"所有者已验证"的记录。

这是 AGNTCY 和 [ANS](../ans/) 的直接对接点。

## SLIM：通信

Secure Low-Latency Interactive Messaging，给 A2A、MCP 等 Agent 协议用的**安全传输层**。

为什么不直接用 HTTP 或消息队列：

| 现有方案 | 缺什么 |
|---|---|
| 消息队列（Kafka、RabbitMQ、NATS 等） | 单向；Broker 能看到所有内容；很难跨组织；没有原生 RPC |
| HTTP / gRPC | 没有群组通信；没有端到端加密；要求 Agent 直接暴露在网上 |

SLIM 的做法：

| 能力 | 怎么做 |
|---|---|
| 双向、低延迟 | 基于 gRPC over HTTP/2，能穿过 NAT 和防火墙 |
| 端到端加密 | 会话层用 **MLS（RFC 9420）**，中间的路由节点被攻破也看不到内容 |
| 群组通信 | 原生的组播和群组会话 |
| 跨组织 | 基于 SPIRE 的身份联邦 |
| 没有中心 Broker | 点对点架构 |
| 原生 RPC | SLIMRPC：在 SLIM 上跑 Protobuf RPC，还支持对一个群组的组播 RPC |

四种交互：点对点、群组广播、点对点 RPC、组播 RPC。Agent 用分层名字寻址：`组织/命名空间/服务/<ID>`，最后一段由身份（如 DID）派生。

组件：数据面（只按名字转发，不看内容）、控制器、频道管理器、命令行 `slimctl`、多语言 SDK（Python、Go、.NET、Node.js、Java、Kotlin、React Native）。官方提供了 A2A 各语言 SDK 的 SLIMRPC 传输（`slim-a2a-python`、`slim-a2a-go` 等），让 A2A 跑在 SLIM 上。规范以 IETF 草案 `draft-mpsb-agntcy-slim` 推进。

## Identity：身份

给三类主体提供身份：Agent、MCP Server、多 Agent 系统（MAS）。

三个要求：

- **开放**：不需要中心机构分配身份
- **无冲突**：每个主体有全局唯一的标识
- **可验证**：每个主体有一份可验证凭证（VC），用来验证 ID 和来源

身份可以来自两类途径：

| 途径 | 例子 |
|---|---|
| 惯例 | IdP 账号（Okta、Entra ID、Duo、Ping、Auth0、Google）；A2A 那样的 well-known 标识 |
| 标准 | W3C DID 加可验证凭证 |

核心概念：

- **ID** 和 **ResolverMetadata**：一一对应。ResolverMetadata 是一个 JSON-LD 对象，含密钥材料和断言方法，用来自动建立对这个 ID 的信任
- **徽章**（Badge）：一种 VC。**Agent Badge** 的内容是 Agent 的一份定义（OASF 记录或 A2A Agent Card），由签发组织签名；**MCP Server Badge** 同理

```json
{
  "@context": ["https://www.w3.org/ns/credentials/v2"],
  "type": ["VerifiableCredential", "AgentBadge"],
  "issuer": "ORG",
  "credentialSubject": {
    "id": "Agent 的 ID",
    "badge": "OASF 记录或 A2A Agent Card"
  },
  "credentialSchema": [{"id": "https://schema.oasf.agntcy.org/schema/objects/agent", "type": "JsonSchema"}],
  "proof": {"type": "DataIntegrityProof", "proofPurpose": "assertionMethod", "proofValue": "z58D..."}
}
```

（简化自 identity-spec 的示例。）

同一个 Agent ID 可以绑定多份定义（OASF 版、A2A 版），每份都能验证签发者和来源，防止冒充，也能追踪版本演进。

## 什么时候考虑 AGNTCY

- 企业内部有很多 Agent 和 MCP Server，需要一个**注册中心**，按能力查找，并且能验证"这条记录是谁发布的"
- 多个组织之间的 Agent 要通信，需要**端到端加密**和群组通信，不想把 Agent 直接暴露在公网
- 想用统一的 Schema 描述 Agent，在 A2A Agent Card、MCP 配置之间转换

和其他方案对比见[本章概览](../#三条路线)。
