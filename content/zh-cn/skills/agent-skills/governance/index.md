---
title: "Agent Skills 治理与生态"
linkTitle: "治理与生态"
weight: 50
date: 2026-12-04
description: >
  时间线，维护者结构和规范修改流程，支持的客户端，Anthropic 的示例 Skill，和 MCP 的结合
---

> 依据：规范仓库的 `GOVERNANCE.md`（2026-11-04 通过）、`MAINTAINERS.md`（2026-11-04 更新）、`docs/snippets/clients.jsx`（客户端展示页的数据），Anthropic 示例仓库 `anthropics/skills`（2026-12-01），以及本站[治理归属](../../../overview/governance/)。

## 时间线

```mermaid
timeline
    2025-10-16 : Anthropic 在 Claude 中推出 Agent Skills : 工程博客《Equipping agents for the real world with Agent Skills》
    2025-12 : 作为开放标准发布：规范仓库 agentskills/agentskills 建立（2025-12-16），规范改放 agentskills.io
    2026-10-22 : 加入 Agentic AI Foundation（AAIF）
    2026-11-04 : 通过治理文件，成为 LF Projects 系列项目
```

## 治理结构

结构仿照 MCP、Python、PyTorch：

| 角色 | 范围 |
|---|---|
| **Lead Maintainers** | 最终决定权，可以否决核心维护者和维护者的任何决定；任免核心维护者 |
| **Core Maintainers** | 规范和项目方向；决定规范的实质性修改，批准规范发布，解决争议 |
| **Maintainers** | 文档站、客户端展示页、参考库等具体部分 |
| Contributors | 提 issue、PR、参与讨论的任何人 |

Lead Maintainers 和 Core Maintainers 合起来是**技术指导委员会（TSC）**。几条原则：

- **成员资格属于个人，不属于公司**
- 核心维护者**要来自不止一个组织**，任命时考虑是否反映了生态的广度
- 所有维护者都要认同 Agent Skills 的设计理念：**规范要小，加东西门槛要高**
- 尽量协商一致；不能一致时，核心维护者全体多数表决，任何一位 Lead Maintainer 可以否决
- TSC 指定一名代表，对接 AAIF 的理事会

现任（2026-11-04）：

| 角色 | 成员 |
|---|---|
| Lead Maintainers | Mahesh Murag、David Soria Parra |
| Core Maintainers | Aiden Cline、Nick Cooper、Colin Daymond Hanna、Harald Kirschner、Kurtis Van Gent |
| Maintainers | 暂无 |
| TSC 代表 | 尚未指定 |

David Soria Parra 同时是 MCP 的 Lead Maintainer，Nick Cooper 和 Kurtis Van Gent 也是 MCP 的 Core Maintainer。

## 规范怎么改

贡献指南的原话："往规范里加东西比删东西容易得多。"所以：

- 修 bug、改错字、澄清、加例子：普通 PR
- 其他任何改动（增删改规范性行为）都是**实质性修改**，走提案流程：

| 步骤 | 内容 |
|---|---|
| 1 提案 | 作者提一个 PR，把提案作为文件加进仓库：问题、改动、理由、对现有 Skill 和客户端的影响 |
| 2 赞助 | 需要一位维护者或核心维护者赞助；六个月没人赞助就休眠，以后可以复活 |
| 3 评审 | 在 PR 上公开讨论，作者负责凝聚共识、记录反对意见 |
| 4 决定 | 核心维护者按决策流程接受或拒绝 |
| 5 定稿 | 规范文本合并，**并且至少有一个可用的实现证明了这个改动**，才算定稿 |

规范发布会打标签并附变更记录，方便实现方声明和测试针对哪个版本。截至 2026-12-04，规范仓库还没有打过版本标签。

## 支持的客户端

官方展示页（agentskills.io/clients）列出 46 个产品（2026-11 的数据），按类别举例：

| 类别 | 例子 |
|---|---|
| 模型厂商的产品 | Claude、Claude Code、ChatGPT 与 Codex、Gemini CLI、Mistral AI Vibe |
| IDE 和编码 Agent | VS Code、GitHub Copilot、Cursor、Kiro、Junie、TRAE、Roo Code、Amp、OpenCode、Factory、Tabnine、Qodo |
| Agent 框架和平台 | Goose、OpenHands、Letta、Spring AI、fast-agent、Databricks Genie Code、Snowflake Cortex Code、Pulumi Neo |

展示页的收录由维护者按贡献指南公布的标准审核，对所有申请者一视同仁。

## Anthropic 的示例 Skill

[anthropics/skills](https://github.com/anthropics/skills) 是 Anthropic 自己的实现和示例，20 个 Skill：

| 类别 | Skill |
|---|---|
| 文档 | `docx`、`pdf`、`pptx`、`xlsx`（Claude 文档能力背后的实际 Skill） |
| 开发 | `mcp-builder`、`webapp-testing`、`web-artifacts-builder`、`frontend-design`、`claude-api` |
| 创意和设计 | `algorithmic-art`、`canvas-design`、`theme-factory`、`slack-gif-creator`、`brand-guidelines` |
| 企业沟通 | `internal-comms`、`doc-coauthoring` |
| 元 Skill | `skill-creator`：帮你创建 Skill 的 Skill |

仓库说明这些 Skill **只用于演示和教学**，Claude 里的实际行为可能不同。在 Claude Code 里可以用 `/plugin marketplace add anthropics/skills` 把它注册为插件市场来安装。

## 和 MCP 的结合

MCP 的官方扩展 **Skills over MCP**（`io.modelcontextprotocol/skills`，Beta）让 MCP Server 分发 Skill：`skills/list` 列出 Skill，文件通过 `resources/read` 读取。好处是流程说明和它描述的服务放在一起，由服务方维护。见 [MCP 扩展](../../../mcp/extensions/#skills-over-mcp)。

两个项目的维护者有很大重叠，都在 AAIF，可以预期会继续协同演进。
