---
title: "AGENTS.md 介绍"
linkTitle: "介绍"
weight: 10
date: 2026-12-01
description: >
  AGENTS.md 是什么、为什么与 README 分开、写什么、示例和发展历程
---

> 资料来源：[agents.md](https://agents.md/)、[Linux Foundation 新闻稿](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)（2025-12-09），2026-12 查阅。

## 是什么

一个简单、开放的格式，用来指导编码 Agent。它为 Agent 提供一个**专门的、可预期的位置**，放置帮助 Agent 在项目中工作的上下文和指令。

"可预期"是关键：在 AGENTS.md 出现之前，每个 Agent 有自己的文件名，如 `CLAUDE.md`、`.cursorrules`、`GEMINI.md`、`AGENT.md`、`.github/copilot-instructions.md`，同一个项目要为不同 Agent 维护多份几乎一样的说明。AGENTS.md 把它们统一成一个名字。

## 为什么不写在 README 里

| | README.md | AGENTS.md |
|---|---|---|
| 读者 | 人 | 编码 Agent |
| 内容 | 快速开始、项目介绍、贡献指南 | 构建步骤、测试命令、代码约定等细节 |
| 风格 | 简洁、面向新人 | 详细、可执行，不怕啰嗦 |

把 Agent 需要的细节放进 README 会让 README 变得臃肿；单独一个文件，README 保持简洁，Agent 也有一个明确的入口。AGENTS.md 是对 README 和其他文档的**补充**，不是替代。

## 写什么

官网建议的内容：

- 项目概览
- 构建与测试命令
- 代码风格
- 测试说明
- 安全注意事项

还可以加：提交 / PR 规范、安全上的坑、大型数据集的说明、部署步骤。凡是你会告诉一个新加入的同事的事情，都可以写。

## 示例

官网的示例（节选）：

```markdown
# AGENTS.md

## Setup commands
- Install deps: `pnpm install`
- Start dev server: `pnpm dev`
- Run tests: `pnpm test`

## Code style
- TypeScript strict mode
- Single quotes, no semicolons
- Use functional patterns where possible

## Testing instructions
- Run `pnpm test` before committing
- Fix any test or type errors until the whole suite is green

## PR instructions
- Title format: [<project_name>] <Title>
```

> 上例根据官网示例整理，个别条目有删减。

## 常见问题（官网 FAQ）

- **有必填字段吗？** 没有。就是普通 Markdown，标题随便用
- **Agent 会执行里面列的测试命令吗？** 会，只要你列了。Agent 会尝试运行相关的检查，并在完成任务前修复失败
- **多个文件冲突怎么办？** 离被编辑文件**最近**的 AGENTS.md 生效；用户在对话中的明确指令优先于一切
- **需要维护吗？** 把它当成"活文档"，随项目更新
- **怎么从旧文件迁移？** 改名为 AGENTS.md，再建一个符号链接保持兼容：

```bash
mv AGENT.md AGENTS.md && ln -s AGENTS.md AGENT.md
```

## 发展历程

```mermaid
timeline
    2025-08 : OpenAI 发布 AGENTS.md : Amp、Jules、Cursor、Factory 等共同推动
    2025-12-09 : 作为创始项目捐给 AAIF : 与 Anthropic 的 MCP、Block 的 goose 并列 : 已被 6 万多个开源项目采用
    2026 : Claude Code 支持直接读取 AGENTS.md : 由 AAIF 托管，LF Projects 系列项目
```

官网目前列出的支持工具：Codex、Jules、Factory、Aider、goose、opencode、Zed、Warp、VS Code、Devin、UiPath、Junie、Amp、Cursor、RooCode、Gemini CLI、Kilo Code、Phoenix、Semgrep、GitHub Copilot coding agent、Ona、Windsurf、Augment Code。

OpenAI 自己的主仓库在写作时有 **88 个** AGENTS.md 文件，可见在大型 monorepo 里会按目录分层放置。
