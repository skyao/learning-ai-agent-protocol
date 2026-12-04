---
title: "Agent Skills 规范"
linkTitle: "规范"
weight: 20
date: 2026-12-04
description: >
  目录结构，SKILL.md 的 frontmatter 字段和约束，正文，scripts/references/assets 三个可选目录，文件引用规则，用 skills-ref 校验
---

> 依据：[agentskills.io/specification](https://agentskills.io/specification)（仓库 `docs/specification.mdx`）。整个规范就这一页，以"规范要小、加东西门槛要高"为原则。

## 目录结构

```text
skill-name/
├── SKILL.md          # 必需：元数据 + 指令
├── scripts/          # 可选：可执行代码
├── references/       # 可选：文档
├── assets/           # 可选：模板、资源
└── ...               # 其他任意文件和目录
```

一个 Skill 是一个目录，**至少包含一个 `SKILL.md`**。规范只规定目录**里面**有什么，不规定目录**放在哪**，放在哪由各客户端决定（常见位置见[客户端实现](../client-implementation/#去哪里找)）。

## `SKILL.md`

YAML frontmatter 加 Markdown 正文：

```markdown
---
name: pdf-processing
description: Extract PDF text, fill forms, merge files. Use when handling PDFs.
license: Apache-2.0
metadata:
  author: example-org
  version: "1.0"
---

# PDF Processing

## When to use this skill
...
```

### frontmatter 字段

| 字段 | 必填 | 约束 |
|---|---|---|
| `name` | **是** | 最长 64 字符；只能用小写字母、数字、连字符 |
| `description` | **是** | 最长 1024 字符，不能为空；说明做什么、什么时候用 |
| `license` | | 许可名，或指向附带的许可文件 |
| `compatibility` | | 最长 500 字符；环境要求（目标产品、系统包、是否需要网络） |
| `metadata` | | 任意的字符串到字符串的映射 |
| `allowed-tools` | | 空格分隔的预先批准的工具列表（**实验性**） |

### `name`

- 1 到 64 个字符
- 只能是小写字母 `a-z`、数字 `0-9` 和连字符 `-`
- 不能以连字符开头或结尾，不能有连续两个连字符
- **必须和所在目录名一致**

| 合法 | 不合法 |
|---|---|
| `pdf-processing` | `PDF-Processing`（大写） |
| `data-analysis` | `-pdf`（连字符开头） |
| `code-review` | `pdf--processing`（连续连字符） |

### `description`

整个 Skill 能不能被用上，全看这一段。因为启动时 Agent 只看得到名字和描述，**描述承担了全部的触发责任**。

- 1 到 1024 个字符
- 要同时说清楚**做什么**和**什么时候用**
- 要包含能帮 Agent 识别相关任务的关键词

```yaml
# 好
description: Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs. Use when working with PDF documents or when the user mentions PDFs, forms, or document extraction.

# 差
description: Helps with PDFs.
```

怎么写好描述见[编写 Skill](../authoring/#写好描述)。

### 其他字段

```yaml
license: Proprietary. LICENSE.txt has complete terms

compatibility: Requires git, docker, jq, and access to the internet

metadata:
  author: example-org
  version: "1.0"

allowed-tools: Bash(git:*) Bash(jq:*) Read
```

- `compatibility`：大多数 Skill 不需要，只在有特定环境要求时写
- `metadata`：放规范没定义的属性，键名尽量独特以免冲突。注意**规范没有 `version` 字段**，版本号习惯放在 `metadata` 里
- `allowed-tools`：各 Agent 的支持程度不一

## 正文

frontmatter 之后的 Markdown 就是指令，**没有格式限制**，写什么能帮 Agent 做好任务就写什么。建议包括：

- 分步骤的操作说明
- 输入和输出的例子
- 常见的边界情况

Agent 一旦决定激活这个 Skill，会**读入整个文件**。所以正文太长时，应该拆到引用文件里。

## 可选目录

规范允许任意文件和目录，下面三个是推荐的组织方式：

| 目录 | 放什么 | 要求 |
|---|---|---|
| `scripts/` | Agent 可以运行的代码，常见 Python、Bash、JavaScript（看 Agent 支持什么） | 自包含或写清依赖；错误信息有帮助；处理好边界情况 |
| `references/` | 按需读取的文档：`REFERENCE.md`（详细技术参考）、`FORMS.md`（表单模板或结构化数据格式）、`finance.md`、`legal.md` 等领域文件 | 每个文件聚焦一件事，越小越省上下文 |
| `assets/` | 静态资源：文档模板、配置模板、图片、查找表、Schema | |

## 渐进加载的预算

| 层 | 内容 | 预算 |
|---|---|---|
| 元数据 | `name` + `description`，启动时加载所有 Skill 的 | 约 100 token |
| 指令 | `SKILL.md` 正文，激活时加载 | 建议少于 5000 token；**`SKILL.md` 控制在 500 行以内** |
| 资源 | `scripts/`、`references/`、`assets/` 里的文件 | 只在需要时加载 |

## 文件引用

在 Skill 里引用其他文件，用**相对于 Skill 根目录**的路径：

```markdown
See [the reference guide](references/REFERENCE.md) for details.

Run the extraction script:
scripts/extract.py
```

**引用只深入一层**：`SKILL.md` 直接引用需要的文件，避免"A 引用 B、B 再引用 C"这样的嵌套链。

## 校验

官方的参考库 `skills-ref` 可以校验 frontmatter 和命名规则：

```bash
skills-ref validate ./my-skill          # 校验
skills-ref read-properties ./my-skill   # 读出 frontmatter
skills-ref to-prompt ./skill-a ./skill-b  # 生成给模型看的目录
```

仓库特别说明这个库**只用于演示，不要用于生产**。

## 规范之外

规范刻意没有规定的事：

- Skill 目录放在哪、怎么安装、怎么分发
- 模型怎么判断要不要激活
- 激活时给模型的是全文还是去掉 frontmatter 的正文
- 脚本在什么环境里执行

这些由各客户端自己决定，官方的[客户端实现指南](../client-implementation/)给出了已有实现的共同做法。
