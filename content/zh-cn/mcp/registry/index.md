---
title: "MCP 注册表"
linkTitle: "注册表"
weight: 90
date: 2026-12-04
description: >
  官方 MCP Registry：只存元数据的中心目录，server.json，命名空间验证，和包仓库、下游市场、Host 的关系
---

## 为什么需要

协议本身不管"去哪找 MCP Server"。早期大家在 GitHub 列表、各家市场、博客里找，同一个 Server 在不同地方信息不一致，也无法确认发布者是谁。

官方 **MCP Registry**（`registry.modelcontextprotocol.io`）2025-09-08 以预览版上线，到 2026-12-04 仍是预览状态，文档提醒正式发布前可能有破坏性变更或数据重置。文档说它得到 Anthropic、GitHub、PulseMCP、Microsoft 等的支持。

## 它是什么，不是什么

| 是 | 不是 |
|---|---|
| 公开 MCP Server 的**元数据**中心目录 | 不存代码和二进制，那些在 npm、PyPI、Docker Hub 等包仓库里 |
| 用命名空间验证确认发布者身份 | 不做安全扫描，交给包仓库和下游市场 |
| 提供 REST API，主要给**下游聚合方**消费 | 不是给 Host 直接用的；Host 应该接下游市场或私有注册表 |
| 支持开源和闭源 Server | 不收私有 Server（内网地址、私有包仓库），这类应该自建私有注册表 |

```mermaid
flowchart LR
    Dev["Server 开发者"] -->|"发布包"| Pkg["包仓库<br/>npm / PyPI / NuGet / crates.io / Docker Hub"]
    Dev -->|"mcp-publisher 发布 server.json"| Reg["官方 MCP Registry<br/>（只存元数据）"]
    Reg -->|"REST API，每小时左右拉取一次"| Agg["下游聚合方<br/>市场、带评分和扫描的目录"]
    Agg -->|"兼容的 OpenAPI 接口"| Host["Host 应用"]
    Priv["企业私有注册表<br/>（实现同一份 OpenAPI）"] --> Host
```

官方还发布了一份 OpenAPI 规范，其他注册表（下游市场、企业私有注册表）实现同一个接口，Host 就能统一接入。官方注册表的代码**不是**为自托管设计的。

## server.json

每个 Server 用一份 `server.json` 描述：

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.github.my-username/weather",
  "title": "Weather",
  "description": "A remote MCP server for weather information.",
  "repository": {"url": "https://github.com/my-username/mcp-weather-server", "source": "github"},
  "version": "1.0.0",
  "remotes": [{"type": "streamable-http", "url": "https://weather.example.com/mcp"}]
}
```

| 内容 | 说明 |
|---|---|
| `name` | 唯一名字，反向域名格式，如 `io.github.user/server-name` |
| `version` | 必填 |
| `packages` | 本地运行的 Server 从哪个包仓库装，`registryType` 可以是 `npm`、`pypi`、`nuget`、`cargo`、`oci`（Docker）、`mcpb`；以及启动参数、环境变量 |
| `remotes` | 远程 Server 的地址，`type` 为 `streamable-http`（推荐）或 `sse`（已废弃，只为兼容） |

一个 Server 可以同时提供本地包和远程地址。

## 命名空间验证

名字的前缀决定了你要证明什么：

| 方式 | 名字格式 | 怎么证明 |
|---|---|---|
| GitHub | `io.github.用户名/*` 或 `io.github.组织名/*` | GitHub 登录。组织命名空间要求是组织的 **Owner**，普通成员不行 |
| DNS | `com.example/*`（域名反写） | 在域名**根**上加 TXT 记录（放公钥），用私钥签名 |
| HTTP | 同上 | 在域名上放验证文件 |

注意：注册表验证的是你拥有 `name` 里的命名空间，**不验证**你控制 `remotes` 里的 URL；包的归属由各包仓库的规则另外校验。

防垃圾：命名空间验证、字段长度和格式限制、人工下架（按审核政策）。

## API

基地址 `https://registry.modelcontextprotocol.io`，无需认证、只读：

| 端点 | 作用 |
|---|---|
| `GET /v0.1/servers` | 列出所有 Server，游标分页 |
| `GET /v0.1/servers/{serverName}/versions` | 一个 Server 的所有版本 |
| `GET /v0.1/servers/{serverName}/versions/{version}` | 某个版本，`latest` 表示最新 |

`serverName` 要 URL 编码，如 `io.modelcontextprotocol%2Feverything`。注册表**不保证可用性和数据持久性**，聚合方应该定期拉取，存到自己的库里。

## 和其他发现机制的关系

| 机制 | 解决什么 |
|---|---|
| MCP Registry | 全网有哪些公开 Server、怎么安装 |
| [Server Cards 扩展](../extensions/#server-cards) | 给定一个域名，上面有哪些 Server、怎么连（连接前） |
| `server/discover` | 连上之后，这个 Server 支持什么版本和能力 |

Agent 之间的发现见 [A2A Agent Card](../../a2a/agent-card/) 和[身份与发现](../../identity/)。
