---
title: "Agent Skills"
linkTitle: "Skills"
weight: 30
menu:
  main:
    weight: 30
    pre: <i class='fas fa-paper-plane'></i>
date: 2026-12-04
cascade:
- type: "docs"
description: >
  用文件给 Agent 提供能力和上下文：Agent Skills（可复用的流程、脚本、领域知识）与 AGENTS.md（项目说明）
---

这一章讲两种"**用文件给 Agent 提供做事方法**"的开放格式。它们不是网络协议，没有请求和响应，约定的是**文件放在哪、长什么样、Agent 怎么读**。

| | [Agent Skills](agent-skills/) | [AGENTS.md](agents-md/) |
|---|---|---|
| 是什么 | 一个目录：`SKILL.md` + 可选的脚本、参考资料、素材 | 仓库里的一个 Markdown 文件 |
| 管什么 | **某一类任务**怎么做：处理 PDF、做代码审查、按公司规范写周报 | **这个项目**怎么干活：怎么构建、测试、代码风格 |
| 何时加载 | 按需：启动时只看名字和描述，任务匹配才读正文 | 进入项目就读 |
| 可移植 | 一个 Skill 可以装到任何支持的 Agent、用在任何项目 | 跟着仓库走 |
| 发起 | Anthropic，2025-10 | OpenAI，2025-08 |
| 托管 | AAIF（Linux Foundation），2026-10 | AAIF，2025-12 创始项目 |

两者常常一起用：AGENTS.md 写"本项目用 pnpm、提交前跑 lint"，Skills 提供"怎么写数据库迁移""怎么发版"这类可复用的流程。详细对比见 [AGENTS.md 与 CLAUDE.md、Agent Skills 的比较](agents-md/comparison/)。

和协议栈里其他部分的关系：

- **MCP**：MCP 给 Agent **工具**（能调用的函数），Skills 给 Agent **方法**（怎么用这些工具完成一类任务）。MCP 的官方扩展 [Skills over MCP](../mcp/extensions/#skills-over-mcp) 让 MCP Server 分发 Skills
- **A2A**：A2A Agent Card 里的 `skills` 是对外声明"我能做什么"，和这里的 Agent Skills 不是一回事
