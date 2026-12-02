---
title: "AGENTS.md 加载规则"
linkTitle: "加载规则"
weight: 20
date: 2026-12-01
description: >
  嵌套与就近原则，Codex、Claude Code 的具体加载方式，以及其他工具的配置
---

> 资料来源：[agents.md](https://agents.md/)、[Codex: AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)、[Claude Code: Memory](https://code.claude.com/docs/en/memory)，2026-12 查阅。

## 通用规则：就近优先

AGENTS.md 规范本身只给了一条规则：**Agent 读取目录树中最近的那个文件，最近的优先**；用户在对话中的明确指令优先于所有文件。

monorepo 中可以在每个子项目放一个：

```text
repo/
├── AGENTS.md                 # 全仓库通用：提交规范、CI
├── packages/
│   ├── web/
│   │   └── AGENTS.md         # 前端：pnpm、React 约定
│   └── api/
│       └── AGENTS.md         # 后端：Go、数据库迁移
```

"最近的优先"具体是"只读最近的一个"还是"全部读、近的覆盖远的"，各工具实现不同，下面分别看。

## Codex 的实现

```mermaid
flowchart TD
    G["① 全局<br/>~/.codex（或 $CODEX_HOME）<br/>AGENTS.override.md，否则 AGENTS.md"] --> R
    R["② 项目根目录（通常是 Git 根）"] --> M["中间各级目录"]
    M --> W["当前工作目录"]
    R & M & W -.- Rule["每个目录按顺序查找：<br/>AGENTS.override.md → AGENTS.md → 备用文件名<br/>每个目录至多取一个"]
    W --> Merge["③ 从根到当前目录依次拼接（空行分隔）<br/>越近的越靠后，因此覆盖前面的指导<br/>总大小达到 project_doc_max_bytes（默认 32 KiB）即停止"]
```

要点：

- **全局 + 项目**两层：全局文件放个人偏好，项目文件放项目约定
- 从项目根**向下**走到当前目录，沿途每个目录至多取一个文件，**全部拼接**，而不是只取最近的一个
- `AGENTS.override.md` 优先于同目录的 `AGENTS.md`，适合临时覆盖而不改动提交到仓库里的文件
- 空文件跳过；指令链在每次运行开始时构建一次
- 找不到项目根时只看当前目录

可以在 `~/.codex/config.toml` 中调整：

```toml
project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]
project_doc_max_bytes = 65536
```

## Claude Code 的实现

Claude Code 原生使用 `CLAUDE.md`，从 v2.1.277 起可以直接读取 AGENTS.md，但默认有条件：

| 仓库里有什么 | 默认行为 |
|---|---|
| 只有 AGENTS.md | 读取 AGENTS.md |
| AGENTS.md 和 CLAUDE.md 都有 | 只读 CLAUDE.md |
| CLAUDE.md 中写了 `@AGENTS.md` | 通过导入把 AGENTS.md 包含进来 |

- "有没有 CLAUDE.md"只看当前目录及以上的 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md`；用户级 `~/.claude/CLAUDE.md`、托管配置和 `.claude/rules/` 不算
- 行为由 "Project instructions" 设置控制：`claude-md-or-agents-md`（默认）、`claude-md-and-agents-md`、`claude-md`、`managed-only`
- 与其他工具共用一份说明的两种做法：在 CLAUDE.md 里写 `@AGENTS.md` 导入，或者 `ln -s AGENTS.md CLAUDE.md`（Windows 和编辑器中有一些注意事项）

CLAUDE.md 自身的规则也值得对照：从工作目录向上的每一级都会加载并**拼接**（不是覆盖），子目录中的文件按需加载；支持 `@path` 导入，最多嵌套 4 层；官方建议每个文件控制在 200 行以内。官方特别说明：这些文件是**上下文**，不是强制执行的配置。

## 其他工具

一些工具默认读自己的文件名，需要配置才会读 AGENTS.md（官网 FAQ）：

| 工具 | 配置 |
|---|---|
| Aider | `.aider.conf.yml` 中 `read: AGENTS.md` |
| Gemini CLI | `.gemini/settings.json` 中 `{ "context": { "fileName": "AGENTS.md" } }` |

## 实践建议

- 根目录放一份通用的 AGENTS.md，子项目只写差异
- 只写 Agent **推断不出来**的东西：特殊的构建命令、隐含的约定、容易踩的坑；目录结构这类能直接看代码得到的就不必写
- 控制长度：Codex 默认只装 32 KiB，Claude Code 建议 200 行以内，太长会挤占上下文
- 团队同时用多种 Agent 时，以 AGENTS.md 为唯一来源，其他文件名用符号链接或导入指向它
