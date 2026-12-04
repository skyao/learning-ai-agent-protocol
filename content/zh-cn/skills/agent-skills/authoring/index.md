---
title: "编写 Agent Skill"
linkTitle: "编写 Skill"
weight: 40
date: 2026-12-04
description: >
  写什么、写多细、怎么组织；怎么写描述才会被触发；脚本怎么设计才适合 Agent 用；怎么评估 Skill 的效果
---

> 依据：agentskills.io 的编写指南（仓库 `docs/skill-creation/` 下的 quickstart、best-practices、optimizing-descriptions、using-scripts、evaluating-skills）。

## 从真实经验出发

最常见的错误：**让 LLM 凭通用知识生成一个 Skill**，不给领域上下文。结果是空泛的步骤，比如"妥善处理错误""遵循最佳实践"，Agent 本来就知道这些。

有效的 Skill 来自真实经验，两种做法：

- **从一次实际任务中提炼**：和 Agent 一起把任务做完，过程中提供上下文、纠正、偏好，然后提炼成 Skill。留意：哪些步骤奏效了；你在哪里纠正了它（"用 X 库而不是 Y""注意边界情况 Z"）；输入输出长什么样；你补充了哪些它原本不知道的项目事实
- **从项目资料中综合**：把已有资料交给 LLM 综合成 Skill。用团队真实的事故报告和运行手册综合出来的数据流水线 Skill，远胜于凭通用知识写的。好的素材：内部文档、运行手册、风格指南，API 规范、Schema、配置文件，代码审查意见和 issue

写完之后**拿真实任务去跑**，把所有结果（不只是失败的）反馈回去改。看 Agent 的执行过程，不只看最终输出：如果它在无用的步骤上浪费时间，常见原因是指令太模糊（它试了几种办法才找到对的）、指令不适用于当前任务却被照做了，或者给了太多选项没有默认。哪怕只改一轮，质量也会明显提高。

## 写什么、写多细

### 只写 Agent 不知道的

重点是没有这个 Skill 时 Agent **不会知道的**：项目特有的约定、领域特有的流程、不明显的边界情况、要用哪个工具或 API。不用解释 PDF 是什么、HTTP 怎么工作。

### 坑（Gotchas）最值钱

很多 Skill 里价值最高的部分是一份"坑"的清单：**违反常理的环境事实**，Agent 不知道就一定会犯错。不是"妥善处理错误"这种泛泛之谈，而是具体的纠正：

```markdown
## Gotchas

- The `users` table uses soft deletes. Queries must include
  `WHERE deleted_at IS NULL` or results will include deactivated accounts.
- The user ID is `user_id` in the database, `uid` in the auth service,
  and `accountId` in the billing API. All three refer to the same value.
- The `/health` endpoint returns 200 as long as the web server is running,
  even if the database connection is down. Use `/ready` to check full
  service health.
```

坑要写在 `SKILL.md` 里，让 Agent 在遇到之前就读到。

### 范围像函数一样设计

一个 Skill 覆盖多大范围，就像决定一个函数做多少事：封装一个连贯的工作单元，能和其他 Skill 组合。太窄，一个任务要加载好几个 Skill，指令可能冲突；太宽，触发不准，还会塞进很多和当前任务无关的内容。

### 适度详细

太全面反而有害：Agent 难以找出相关部分，还可能被不适用的指令带偏。简洁的分步指导加一个能跑通的例子，往往比面面俱到更好。

### 控制的松紧看脆弱程度

| 任务性质 | 怎么写 |
|---|---|
| 有多种合理做法、容错高（如代码审查） | **给自由**，并解释"为什么"，懂得目的的 Agent 能做出更好的判断 |
| 步骤脆弱、顺序不能错、错了代价大（如数据库迁移） | **给死规定**：精确的命令、明确的顺序、不许跳过的检查 |

### 给默认，不给菜单

有多种工具可用时，选一个默认值，简单提一下其他选项，而不是平铺：

```markdown
<!-- 选项太多 -->
You can use pypdf, pdfplumber, PyMuPDF, or pdf2image...

<!-- 清楚的默认值加一个出口 -->
Use pdfplumber for text extraction.
For scanned PDFs requiring OCR, use pdf2image with pytesseract instead.
```

### 教方法，不给答案

Skill 应该教 Agent **怎么处理一类问题**，而不是某一个问题的答案。"把 orders 表和 customers 表按 customer_id 连接、筛选 region = 'EMEA'、汇总 amount"只对这一个任务有用；"读 `references/schema.yaml` 找相关表 → 按 `_id` 外键约定连接 → 把用户的筛选条件写成 WHERE → 按需聚合并输出 Markdown 表格"能用于任何分析查询。

这不是说不能写具体细节：输出模板、"绝不输出个人信息"这类约束、特定工具的用法都有价值。关键是**方法**要能推广。

### 有用的写法

- **输出格式模板**：要求固定结构的报告时，直接给模板
- **多步骤流程的检查清单**：让 Agent 逐项勾选，防止跳步
- **校验循环**：做完一步就跑校验脚本，不通过就改了再跑

## 组织大 Skill

`SKILL.md` 控制在 500 行、5000 token 以内，只放每次都需要的核心指令。内容确实多时，把详细资料移到 `references/`，**关键是告诉 Agent 什么时候读哪个文件**：

```markdown
<!-- 好：说明触发条件 -->
Read `references/api-errors.md` if the API returns a non-200 status code.

<!-- 差：笼统 -->
See references/ for details.
```

## 写好描述

### 为什么关键

Agent 启动时只看名字和描述，**描述承担了全部的触发责任**。描述没说清什么时候用，Agent 就不会想到它。

还有一个细节：Agent 通常只在任务**超出自己能力**时才去找 Skill。"读一下这个 PDF"这种简单的一步请求，即使描述完全匹配，也可能不触发 PDF Skill，因为 Agent 自己就能做。

### 怎么写

- **用祈使句**：写成给 Agent 的指令，"Use this skill when..."，而不是"This skill does..."。Agent 在决定要不要行动，就直接告诉它什么时候行动
- **写用户意图，不写实现**：描述用户想达成什么，因为 Agent 拿用户的话去匹配
- **宁可"强势"一点**：明确列出适用的场景，包括用户没有直接点名领域的情况，比如"即使用户没提到 CSV 或分析"
- **简洁**：几句话到一小段，太长会在装了很多 Skill 时占用上下文

### 测试触发

准备两组查询，每条跑多次（触发有随机性）：

| 组 | 写法 |
|---|---|
| **应该触发** | 真实用户会说的话，覆盖不同措辞，包括不点名领域的 |
| **不应该触发** | 最有价值的是**擦边的**：和 Skill 有共同关键词或概念，但其实需要别的东西。"写个斐波那契函数"这种毫不相关的测不出什么 |

防过拟合：按约 60% / 40% 分成训练集和验证集，两边都按比例混合正负样本，固定划分。用训练集的失败指导修改，用验证集检查改进能否推广。

## 脚本

### 先考虑一次性命令

现成的包已经能做的事，不必写 `scripts/`，直接在 `SKILL.md` 里写命令，用能自动处理依赖的工具运行，比如 `uvx ruff@0.8.0 check .`、`npx`。**固定版本号**，结果才可重复。

### 为 Agent 设计脚本

Agent 运行脚本后读 stdout 和 stderr 决定下一步，所以：

| 原则 | 说明 |
|---|---|
| **不要交互式提示** | 硬性要求。Agent 在非交互的 shell 里运行，无法回答终端提示、密码框、确认菜单，脚本会卡住。所有输入走命令行参数、环境变量或 stdin |
| 提供 `--help` | 用法、选项、例子，简洁，因为输出会进入上下文 |
| 错误信息要有用 | 说清楚错在哪、期望什么、该怎么改：`Error: --format must be one of: json, csv, table.` |
| 结构化输出 | 输出 JSON 等易于解析的格式；数据走 stdout，进度和警告走 stderr |
| 幂等 | Agent 可能重试，"不存在才创建"比"重复就报错"安全 |
| 支持 `--dry-run` | 破坏性或有状态的操作，让 Agent 先预览 |
| 有意义的退出码 | 不同失败用不同退出码，并写进 `--help` |
| 控制输出大小 | 很多 Agent 框架会截断超过一定长度（如 1 万到 3 万字符）的输出 |
| 自包含 | 在脚本里内联声明依赖，比如 Python 用 PEP 723 的 `# ///` 块，一条命令就能跑 |

## 评估

把 Skill 当软件来测：

1. **写测试用例**：每个用例有真实的提示词、对成功的描述、可选的输入文件，放在 Skill 目录的 `evals/evals.json`
2. **对照运行**：每个用例**带 Skill 跑一次、不带（或用旧版本）跑一次**，得到基线
3. **写断言**：能自动检查的（文件是否生成、格式是否对）写成断言
4. **评分**：自动断言加人工或 LLM 评审
5. **汇总和分析**：看哪些用例带 Skill 反而更差，哪些步骤耗时
6. **人工复核**：最终还是要人看结果
7. **迭代**：改 Skill，进入下一轮 `iteration-N/`

## 最小例子

```markdown
---
name: release-notes
description: Use this skill when the user asks to write release notes, a changelog entry, or a summary of what changed between two versions, even if they just say "what's new".
---

# Release notes

1. Run `git log --oneline <previous-tag>..HEAD` to list commits.
2. Group commits into: Features, Fixes, Breaking changes. Skip chore/ci commits.
3. Use the template in `assets/template.md`.

## Gotchas

- Tags are named `v1.2.3`, but the CHANGELOG headings use `1.2.3` without the `v`.
- Commits starting with `revert:` cancel an earlier commit; drop both.
```

目录名必须是 `release-notes`，和 `name` 一致。
