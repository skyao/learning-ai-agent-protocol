---
title: "Agent Skills"
linkTitle: "Agent Skills"
weight: 100
date: 2026-12-04
description: >
  Agent Skills：用一个带 SKILL.md 的文件夹给 Agent 装上流程、脚本和领域知识的开放格式
---

> 本节依据 Agent Skills 规范仓库 [agentskills/agentskills](https://github.com/agentskills/agentskills)（`docs/specification.mdx`、客户端实现指南、编写指南、`GOVERNANCE.md`、`MAINTAINERS.md`，2026-11-04 的 main 分支）和 Anthropic 的示例仓库 [anthropics/skills](https://github.com/anthropics/skills)（2026-12-01）。

## 一句话

一个 Skill 就是**一个文件夹**，里面至少有一个 `SKILL.md`：开头的 YAML 写名字和"什么时候用"，正文写怎么做；还可以带脚本、参考文档、模板。Agent 启动时只看每个 Skill 的名字和描述，任务对上了才读正文，正文提到哪个文件才读哪个文件。

```text
pdf-processing/
├── SKILL.md          # 必需：元数据 + 指令
├── scripts/          # 可选：可执行代码
├── references/       # 可选：按需读取的文档
└── assets/           # 可选：模板、图片、数据
```

## 基本信息

| 项 | 内容 |
|---|---|
| 起源 | Anthropic，2025-10 在 Claude 中推出；2025-12 作为开放标准发布 |
| 治理 | 2026-10-22 加入 Agentic AI Foundation（AAIF）；治理文件 2026-11-04 通过，LF Projects 系列项目 |
| 规范形态 | 文件格式约定，规范只有一页 |
| 必填字段 | `name`、`description` |
| 核心机制 | **渐进加载**（progressive disclosure）：目录 → 指令 → 资源 |
| 支持的客户端 | 官方展示页列出 46 个，包括 Claude、Claude Code、ChatGPT 与 Codex、Gemini CLI、GitHub Copilot、VS Code、Cursor、Kiro、Goose 等 |
| 许可 | 规范和代码 Apache 2.0；文档 CC BY 4.0 |
| 官网 | [agentskills.io](https://agentskills.io/) |

## 阅读顺序

1. [介绍](introduction/)：解决什么问题，渐进加载，和 MCP、AGENTS.md、系统提示词的区别，安全
2. [规范](specification/)：目录结构、`SKILL.md` 的字段和约束、可选目录、文件引用、校验
3. [客户端实现](client-implementation/)：Agent 怎么发现、解析、展示、激活 Skill，怎么管理上下文
4. [编写 Skill](authoring/)：写什么、写多细、怎么写描述才能被触发、脚本怎么设计、怎么评估
5. [治理与生态](governance/)：时间线、维护者结构、规范怎么改、客户端、示例 Skill
6. [参考资料](reference/)
