---
title: "Agent Skills 客户端实现"
linkTitle: "客户端实现"
weight: 30
date: 2026-12-04
description: >
  一个 Agent 怎么支持 Skills：发现、解析、把目录告诉模型、激活、管理上下文；以及各家实现的共同做法
---

> 依据：官方指南《How to add skills support to your agent》（仓库 `docs/client-implementation/adding-skills-support.mdx`）。这份指南不是规范，而是总结已有实现的共同做法。

## 五步

```mermaid
flowchart LR
    S1["1 发现<br/>扫描目录找 SKILL.md"] --> S2["2 解析<br/>取 name、description、位置"]
    S2 --> S3["3 告诉模型<br/>放进系统提示词或工具描述"]
    S3 --> S4["4 激活<br/>模型或用户选中后加载正文"]
    S4 --> S5["5 管理上下文<br/>压缩时保留、去重"]
```

实现细节取决于两个问题：

- **Skill 在哪？** 本地运行的 Agent 可以扫描用户的文件系统；云端或沙箱里的 Agent 需要别的发现方式：API、远程注册表或打包在部署产物里
- **模型怎么读内容？** 模型有读文件的能力就直接读 `SKILL.md`；没有就提供一个专门的工具，或由程序把内容注入提示词

## 第 1 步：发现

### 去哪里找

大多数本地 Agent 至少扫两个范围：

| 范围 | 路径 | 用途 |
|---|---|---|
| 项目 | `<项目>/.<客户端名>/skills/` | 客户端自己的位置 |
| 项目 | `<项目>/.agents/skills/` | **跨客户端通用** |
| 用户 | `~/.<客户端名>/skills/` | 客户端自己的位置 |
| 用户 | `~/.agents/skills/` | **跨客户端通用** |

- `.agents/skills/` 已经成为跨客户端共享 Skill 的通行约定，虽然规范本身没有规定位置
- 很多实现为了兼容也扫 `.claude/skills/`，因为大量现有 Skill 装在那里
- 其他可能的范围：管理员部署的组织级 Skill、Agent 自带的内置 Skill；有的实现还会往上扫祖先目录直到 git 根

### 找什么

每个 skills 目录下，找**包含名为 `SKILL.md` 的文件的子目录**：

```text
~/.agents/skills/
├── pdf-processing/
│   ├── SKILL.md          ← 发现
│   └── scripts/extract.py
├── data-analysis/
│   └── SKILL.md          ← 发现
└── README.md             ← 忽略，不是 Skill 目录
```

跳过 `.git/`、`node_modules/`；可以遵循 `.gitignore`；设上限（如深度 4~6 层、最多 2000 个目录）防止扫描失控。

### 重名

两个 Skill 同名时用确定的优先规则。各实现的共同约定：**项目级覆盖用户级**。同一范围内重名，先找到的或后找到的都行，但要一致，并记录警告。

### 信任

项目级 Skill 来自正在处理的仓库，可能不可信（比如刚克隆的开源项目）。建议**用户标记信任这个项目之后**才加载项目级 Skill。

### 云端和沙箱

- 项目级 Skill 最好办：它跟着代码走，在沙箱里克隆的仓库里照样能扫到
- 用户级、组织级 Skill 在沙箱里不存在，要从外部提供：克隆配置仓库、通过界面接收 Skill 的 URL 或安装包
- 内置 Skill 打包进部署产物

## 第 2 步：解析

1. 找到文件开头的 `---` 和其后的闭合 `---`
2. 解析中间的 YAML，取出 `name`、`description` 和可选字段
3. 闭合 `---` 之后的内容（去掉首尾空白）就是正文

### 宽松处理

为别的客户端写的 Skill 可能含有技术上不合法、但它们的解析器能接受的 YAML。最常见的是值里有冒号却没加引号：

```yaml
description: Use this skill when: the user asks about PDFs   # 不合法
```

建议遇到解析失败时，尝试给值加引号或转成块标量再解析一次。

| 情况 | 建议处理 |
|---|---|
| `name` 和目录名不一致 | 警告，照样加载 |
| `name` 超过 64 字符 | 警告，照样加载 |
| `description` 缺失或为空 | **跳过**这个 Skill（没有描述就没法展示），记录错误 |
| YAML 完全无法解析 | **跳过**，记录错误 |

规范对 `name` 的要求很严，指南有意放宽，以兼容各种来源的 Skill。诊断信息要能让用户看到（调试命令、日志、界面）。

### 存什么

每个 Skill 至少存三项：`name`、`description`、`location`（`SKILL.md` 的绝对路径），用 `name` 做键。正文可以发现时就读进来（激活快），也可以激活时再读（省内存）。Skill 的根目录（`location` 的父目录）后面用来解析相对路径。

## 第 3 步：告诉模型有哪些 Skill

这是渐进加载的第一层：只告诉模型有什么，不加载内容。

```xml
<available_skills>
  <skill>
    <name>pdf-processing</name>
    <description>Extract PDF text, fill forms, merge files. Use when handling PDFs.</description>
    <location>/home/user/.agents/skills/pdf-processing/SKILL.md</location>
  </skill>
  <skill>
    <name>data-analysis</name>
    <description>Analyze datasets, generate charts, and create summary reports.</description>
    <location>/home/user/project/.agents/skills/data-analysis/SKILL.md</location>
  </skill>
</available_skills>
```

XML、JSON、列表都行。`location` 有两个用途：让模型能用读文件的方式激活；给模型一个解析相对路径的基准。

放在哪：

| 位置 | 特点 |
|---|---|
| 系统提示词的一节 | 最简单，任何有读文件工具的模型都能用 |
| 专门的激活工具的描述里 | 系统提示词更干净，发现和激活自然绑在一起 |

旁边配一段简短的行为说明，比如：

```text
The following skills provide specialized instructions for specific tasks.
When a task matches a skill's description, use your file-read tool to load
the SKILL.md at the listed location before proceeding.
When a skill references relative paths, resolve them against the skill's
directory (the parent of SKILL.md) and use absolute paths in tool calls.
```

用户禁用的 Skill 等不放进目录；一个 Skill 都没有时就不要放这一节。

## 第 4 步：激活

### 谁来激活

- **模型自己判断**：大多数实现靠模型的判断，而不是在框架里做关键词匹配
- **用户显式调用**：斜杠命令或提及语法，如 `/skill-name`、`$skill-name`，由框架拦截处理；配合输入时的自动补全更好用

### 两种激活方式

| 方式 | 怎么做 | 适合 |
|---|---|---|
| **读文件** | 模型用现有的读文件工具读目录里给出的 `SKILL.md` 路径 | 不需要额外基础设施 |
| **专门工具** | 注册一个 `activate_skill` 之类的工具，传名字返回内容 | 模型不能读文件时必需；能读文件时也有好处 |

专门工具的好处：控制返回内容（保留或去掉 frontmatter）；用标签包装便于上下文管理；顺带列出附带的资源文件；在这里做权限检查或征求用户同意；统计使用情况。工具的 `name` 参数应该**限定为有效 Skill 名的枚举**，防止模型编造不存在的 Skill。

### 返回什么

- **全文**：包括 frontmatter，读文件方式天然如此
- **只有正文**：去掉 frontmatter。有专门工具的实现大多这么做

两种都可以。用专门工具时，建议用标签包装，并列出资源文件但**不要提前读取**：

```xml
<skill_content name="pdf-processing">
# PDF Processing
...（SKILL.md 正文）

Skill directory: /home/user/.agents/skills/pdf-processing
Relative paths in this skill are relative to the skill directory.

<skill_resources>
  <file>scripts/extract.py</file>
  <file>references/pdf-spec-summary.md</file>
</skill_resources>
</skill_content>
```

### 权限

有文件访问权限控制的 Agent，应该把 Skill 目录加入白名单，否则每读一个参考文件都要用户确认。

## 第 5 步：管理上下文

- **压缩时保留**：上下文满了要截断或总结旧消息时，**不要删 Skill 的内容**。Skill 指令是持续有效的行为指导，悄悄丢掉会让 Agent 行为退化而没人察觉。可以把 Skill 工具的输出标记为受保护，或用上面的标签识别
- **去重**：记录本次会话已激活的 Skill，重复激活时不再注入
- **子 Agent 委托**（可选，部分客户端支持）：不把 Skill 指令注入主对话，而是开一个独立的子 Agent 会话来执行这个 Skill，适合复杂到值得单独专注的流程
