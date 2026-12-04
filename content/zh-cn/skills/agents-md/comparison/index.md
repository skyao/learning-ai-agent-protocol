---
title: "AGENTS.md 与 CLAUDE.md、Agent Skills 的比较"
linkTitle: "比较"
weight: 30
date: 2026-12-01
description: >
  同样是"用文件给 Agent 提供指令"，AGENTS.md、CLAUDE.md 和 Agent Skills 有什么区别、怎么配合
---

> 资料来源：[agents.md](https://agents.md/)、[Claude Code: Memory](https://code.claude.com/docs/en/memory)、[Agent Skills 规范](https://agentskills.io/specification)、本站 [Agent Skills](../../agent-skills/)，2026-12 查阅。

## 三者对比

| | AGENTS.md | CLAUDE.md | Agent Skills |
|---|---|---|---|
| 发起方 | OpenAI，现由 AAIF 托管 | Anthropic（Claude Code 专用） | Anthropic，已开放为标准并捐给 AAIF |
| 形式 | 一个 Markdown 文件 | 一个 Markdown 文件 | 一个目录：`SKILL.md` + 可选的脚本、模板、参考资料 |
| 元数据 | 无，纯 Markdown | 无，支持 `@path` 导入 | `SKILL.md` 必须有 YAML frontmatter：`name`、`description` |
| 放在哪 | 仓库根目录及子目录 | 仓库各级目录、用户目录 | 项目或用户的 skills 目录、插件 |
| 何时加载 | 会话开始时**全部**装入上下文 | 会话开始时装入（子目录按需） | 启动时只装 `name` + `description`；任务相关时才读取正文和附带文件（渐进式披露） |
| 适合放什么 | 本项目的构建、测试、约定 | 同左，外加个人偏好 | 可复用的专门能力：处理 PDF、某种工作流、公司规范 |
| 作用范围 | 单个项目 | 单个项目或用户全局 | 跨项目复用 |
| 跨工具 | 是，几乎所有编码 Agent | 仅 Claude Code（可读 AGENTS.md） | 是，已被 70 多个平台采用 |
| 能带代码吗 | 不能，只有文字 | 不能 | 能，可以附带脚本由 Agent 执行 |

## 本质区别：上下文成本

```mermaid
flowchart LR
    subgraph Always["始终在上下文中"]
        A["AGENTS.md / CLAUDE.md<br/>全文"]
        SM["每个 Skill 的<br/>name + description"]
    end
    subgraph OnDemand["需要时才加载"]
        SB["SKILL.md 正文"]
        SF["附带的脚本、参考文档"]
    end
    Task["当前任务"] -- "相关时" --> SB
    SB -- "需要时" --> SF
```

- AGENTS.md 的每一行都**每次**占用上下文，所以要短，只放每次都用得上的信息
- Skill 只有一两行描述常驻，正文按需加载，所以可以很长、很专，数量也可以很多

## 怎么配合

一个常见的组织方式：

| 放在 AGENTS.md | 做成 Skill |
|---|---|
| `pnpm test` 怎么跑 | 发版流程（多步骤、带脚本） |
| 代码风格要点 | 数据库迁移的完整规范和检查脚本 |
| PR 标题格式 | 生成 API 文档的模板和工具 |
| "改了 schema 要跑 codegen" | 公司的设计系统用法 |

经验法则：**每次都要知道的放 AGENTS.md；某类任务才需要的做成 Skill。** AGENTS.md 里可以顺带提一句"做 X 时使用 Y skill"，把两者串起来。

如果团队里有人用 Claude Code、有人用 Codex 或 Cursor，以 AGENTS.md 为准，CLAUDE.md 只写一行 `@AGENTS.md`（再加上 Claude Code 特有的内容）即可。

> 注：表中"适合放什么""怎么配合"等是根据各自设计做的归纳，不是官方定义。
