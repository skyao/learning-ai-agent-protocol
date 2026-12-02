---
title: "AGENTS.md"
linkTitle: "AGENTS.md"
weight: 200
date: 2026-12-01
description: >
  AGENTS.md：为编码 Agent 提供项目级说明的开放格式，"给 Agent 看的 README"
---

## 一句话

AGENTS.md 是放在代码仓库里的一个普通 Markdown 文件，专门写给编码 Agent 看：怎么构建、怎么测试、代码风格、提交规范。官方的说法是"**给 Agent 看的 README**"。

## 基本信息

| 项 | 内容 |
|---|---|
| 发起方 | OpenAI，2025-08 发布，与 Amp、Google Jules、Cursor、Factory 等共同推动 |
| 治理 | 2025-12-09 作为创始项目之一捐给 Linux Foundation 下的 Agentic AI Foundation（AAIF），与 MCP、goose 并列 |
| 采用 | 官网称超过 6 万个开源项目使用；Codex、Copilot、Cursor、Gemini CLI、Jules、Devin、Amp、goose、Zed、VS Code、Junie 等支持 |
| 格式 | 标准 Markdown，没有必填字段，标题随意 |
| 许可 | MIT |
| 官网 | [agents.md](https://agents.md/) |
| 仓库 | [agentsmd/agents.md](https://github.com/agentsmd/agents.md) |

## 为什么放在 Skills 一节

AGENTS.md 和 [Agent Skills](../) 都是"**用文件给 Agent 提供知识和指令**"：不改模型、不写代码，只靠仓库里的 Markdown 文件改变 Agent 的行为。区别在于加载方式和用途，详见 [与 CLAUDE.md、Skills 的比较](comparison/)。

严格说 AGENTS.md 不是"协议"，没有消息格式也没有交互流程，它是一个**约定**：文件放在哪、叫什么名字、Agent 怎样发现和合并。但正是这个约定让"一份说明，所有 Agent 通用"成为可能。

## 阅读顺序

1. [介绍](introduction/)：为什么不直接写在 README 里、写什么、示例
2. [加载规则](discovery/)：嵌套与就近原则、Codex 和 Claude Code 的具体实现、其他工具的配置
3. [与 CLAUDE.md、Skills 的比较](comparison/)
4. [参考资料](reference/)
