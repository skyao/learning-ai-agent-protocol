---
title: "ACP 工具调用"
linkTitle: "工具调用"
weight: 60
date: 2026-12-04
description: >
  工具调用的上报与状态、diff 与终端内容、权限请求、文件系统与终端方法
---

> 资料来源：[Tool Calls](https://agentclientprotocol.com/protocol/v1/tool-calls)、[File System](https://agentclientprotocol.com/protocol/v1/file-system)、[Terminals](https://agentclientprotocol.com/protocol/v1/terminals)，2026-12-04 用规范仓库 [agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) 的 `docs/` 源文件核对。

> v2 的变化：没有单独的 `tool_call`，第一条 `tool_call_update` 即创建；客户端的文件系统和终端方法全部删除，改由客户端提供 MCP Server；diff 改为结构化的文件变更；单个工具调用可以用 `tool_call/cancel` 取消。见 [v2](../v2/)。

ACP 中"工具"是 Agent 自己的工具（读文件、改代码、跑命令……），ACP 不定义工具本身，只定义 Agent 如何**向编辑器报告**工具调用，以及如何借用编辑器的能力（文件系统、终端）和请求用户批准。

## 上报工具调用

### tool_call

```json
{
  "sessionUpdate": "tool_call",
  "toolCallId": "call_001",
  "title": "Reading auth.ts",
  "kind": "read",
  "status": "pending",
  "locations": [{ "path": "/home/user/project/src/auth.ts", "line": 1 }]
}
```

| 字段 | 说明 |
|---|---|
| `toolCallId` | 必填，会话内唯一 |
| `title` | 必填，给人看的标题 |
| `name` | 可选，程序化名称如 `read_file`；**不能**用于授权判断 |
| `kind` | 工具类别，供编辑器选图标和展示方式 |
| `status` | 默认 `pending` |
| `content` | 产出内容，见下 |
| `locations` | 涉及的文件位置（`path` 绝对路径、`line` 从 1 开始），编辑器可以"跟随" Agent 跳转；只用于展示，不授予任何访问权 |
| `rawInput` / `rawOutput` | 原始输入输出，任意 JSON |

`kind` 取值：`read`、`edit`、`delete`、`move`、`search`、`execute`、`think`、`fetch`、`switch_mode`、`other`（默认）。

### 状态

```mermaid
stateDiagram-v2
    [*] --> pending: tool_call（参数生成中 / 等待批准）
    pending --> in_progress: tool_call_update
    in_progress --> completed
    in_progress --> failed
    pending --> failed
```

`tool_call_update` 只需要 `toolCallId` 加变化的字段；`content` 会整体替换，省略 `rawInput` / `rawOutput` 则保持原值。

### 内容项

| type | 字段 | 用途 |
|---|---|---|
| `content` | `content: ContentBlock` | 普通内容（文本、图片等） |
| `diff` | `path`（绝对）、`oldText`（新文件为 `null`）、`newText` | 文件修改，编辑器可以按 diff 展示、逐块审阅 |
| `terminal` | `terminalId` | 嵌入一个终端的实时输出 |
| `session` | `sessionId` | 引用一个子 Agent 会话（需要 `subagents` 能力） |

diff 是 ACP 相对 MCP 新增的重要类型：编辑器不需要猜 Agent 改了什么，可以直接渲染成多文件 diff。

## 权限请求

Agent 执行敏感操作前，调用客户端的 `session/request_permission`：

```json
{
  "method": "session/request_permission",
  "params": {
    "sessionId": "sess_abc123",
    "toolCall": { "toolCallId": "call_002" },
    "options": [
      { "optionId": "allow-once",   "name": "允许本次",   "kind": "allow_once" },
      { "optionId": "allow-always", "name": "总是允许",   "kind": "allow_always" },
      { "optionId": "reject-once",  "name": "拒绝",       "kind": "reject_once" }
    ]
  }
}
```

响应：

```json
{ "outcome": { "outcome": "selected", "optionId": "allow-once" } }
```

或 `{ "outcome": { "outcome": "cancelled" } }`（这一轮被取消时）。

- `kind`：`allow_once`、`allow_always`、`reject_once`、`reject_always`，只是给编辑器的 UI 提示
- "总是允许 / 总是拒绝"的记忆和作用范围由 **Agent** 负责
- 客户端可以按用户设置自动批准或拒绝，但不应只依据标题或选项名来判断

## 文件系统

需要客户端声明 `fs.readTextFile` / `fs.writeTextFile`，否则 Agent 不能调用。

| 方法 | 参数 | 结果 |
|---|---|---|
| `fs/read_text_file` | `sessionId`、`path`（绝对）、`line?`（起始行，从 1 开始）、`limit?`（最大行数） | `{ content }` |
| `fs/write_text_file` | `sessionId`、`path`（绝对）、`content` | `{}`；文件不存在时客户端必须创建 |

为什么要经过编辑器读写，而不是 Agent 直接读磁盘？因为编辑器知道**尚未保存**的修改，写入也能进入编辑器的撤销历史和 diff 审阅流程。

安全要求：客户端自己做路径检查，权限请求不能代替这一步；应检查路径是否在根目录集合内，越界时询问用户；写入控制执行或审批的文件（git hooks、编辑器 / Agent 配置、MCP 配置）之前应询问用户。

## 终端

需要客户端声明 `terminal`。

```mermaid
sequenceDiagram
    participant A as Agent
    participant C as 编辑器
    A->>C: terminal/create（command, args, cwd, outputByteLimit）
    C-->>A: terminalId（立即返回，命令在后台运行）
    A--)C: session/update: tool_call（content 中嵌入 terminal）
    par 等待退出
        A->>C: terminal/wait_for_exit
    and 超时计时
        A->>A: 计时器
    end
    alt 超时
        A->>C: terminal/kill
    end
    A->>C: terminal/output
    C-->>A: output, truncated, exitStatus
    A->>C: terminal/release
```

| 方法 | 说明 |
|---|---|
| `terminal/create` | `sessionId`、`command`、`args`、`env`、`cwd`（绝对）、`outputByteLimit`；立即返回 `terminalId` |
| `terminal/output` | 当前输出：`output`、`truncated`，退出后还有 `exitStatus`（`exitCode`、`signal`） |
| `terminal/wait_for_exit` | 等待命令结束，返回 `exitCode`、`signal` |
| `terminal/kill` | 杀掉命令，终端仍可读取输出 |
| `terminal/release` | 杀掉（如果还在运行）并释放；之后 ID 失效，但已嵌入工具调用的终端仍显示输出 |

- 超过 `outputByteLimit` 时，从**开头**丢弃输出（保留最新的），按字符边界截断
- Agent 用完必须调用 `terminal/release`
- 安全：客户端应要求 `cwd` 在根目录集合内，对完整的命令、参数和环境变量执行权限策略，并清理输出中的终端控制序列
