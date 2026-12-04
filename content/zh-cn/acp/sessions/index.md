---
title: "ACP 会话"
linkTitle: "会话"
weight: 40
date: 2026-12-04
description: >
  创建、加载、恢复、关闭会话，MCP Server 配置，工作目录，系统提示词与会话模式
---

> 资料来源：[Session Setup](https://agentclientprotocol.com/protocol/v1/session-setup)、[Session Modes](https://agentclientprotocol.com/protocol/v1/session-modes)，2026-12-04 用规范仓库 [agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) 的 `docs/` 源文件核对。

> v2 的变化：`session/load` 删除，改用 `session/resume` 加 `replayFrom`；`resume`、`list`、`close` 成为必须实现的方法；会话模式删除，统一用配置项。见 [v2](../v2/)。

会话是一段独立的对话，有自己的上下文和历史。一个 ACP 连接上可以有多个会话。

## session/new

```json
{
  "method": "session/new",
  "params": {
    "cwd": "/home/user/project",
    "mcpServers": [
      { "name": "filesystem", "command": "/usr/local/bin/mcp-fs", "args": ["--stdio"], "env": [] }
    ]
  }
}
```

结果：`{ "sessionId": "sess_abc123" }`。

| 参数 | 说明 |
|---|---|
| `cwd` | 必填，绝对路径，会话的主工作目录。无论 Agent 子进程在哪里启动，都以它为准，也是相对路径的基准 |
| `mcpServers` | 必填（可为空），编辑器配置的 MCP Server，由 Agent 直接连接 |
| `additionalDirectories` | 可选，额外的工作区根目录；有效根目录集合为 `[cwd, ...additionalDirectories]` |
| `systemPrompt` | 可选，客户端提供的系统提示词 |

### MCP Server 的三种形式

| 形式 | 字段 | 要求 |
|---|---|---|
| stdio | `name`、`command`（绝对路径）、`args`、`env`（`{name, value}` 数组） | 所有 Agent 必须支持 |
| http | `type: "http"`、`name`、`url`、`headers` | 需要 `mcpCapabilities.http` |
| sse | `type: "sse"`、`name`、`url`、`headers` | 需要 `mcpCapabilities.sse`，已被 MCP 弃用 |

### 系统提示词

Agent 声明了 `sessionCapabilities.systemPrompt` 后，客户端可以传：

```json
{ "systemPrompt": { "mode": "append", "content": [{ "type": "text", "text": "回答一律使用中文。" }] } }
```

规范要点（v1 `session-setup`）：

- Agent 声明 `sessionCapabilities.systemPrompt: {}` 表示支持 `append`（追加到自己的指令上，应给予系统级优先）；声明 `{"mode": {"override": {}}}` 表示还支持 `override`（替换内置的默认指令，但不改变工具、MCP Server、权限和会话配置）
- `mode` 必填；客户端只能用 Agent 声明过的模式；以 `_` 开头的模式留给实现自定义
- 目前只允许 `text` 内容块，不能发空数组
- 加载或恢复会话时应发送创建时用的同一个 `systemPrompt`
- Agent 无法应用时（未声明的模式、不支持的内容、超出限制）必须报错，**不能**创建会话后悄悄忽略
- 系统级内容对模型的影响比用户消息大，客户端只应该发送自己信任的内容

## 会话的生命周期

```mermaid
stateDiagram-v2
    [*] --> 活跃: session/new
    活跃 --> 活跃: session/prompt（多轮）
    活跃 --> 未加载: session/close（或客户端重启、断开）
    未加载 --> 活跃: session/load（重放历史）
    未加载 --> 活跃: session/resume（不重放历史）
    未加载 --> [*]: session/delete
```

| 方法 | 前提能力 | 行为 |
|---|---|---|
| `session/load` | `loadSession` | Agent **必须**先把完整历史以 `session/update`（`user_message_chunk`、`agent_message_chunk` 等）重放给客户端，然后返回 `{}`。适合客户端没有保存对话、需要重建界面的情况 |
| `session/resume` | `sessionCapabilities.resume` | 参数同 load，但**不**重放历史，准备好后直接返回 `{}`。适合客户端自己保存了界面状态 |
| `session/close` | `sessionCapabilities.close` | 像 `session/cancel` 一样取消正在进行的工作并释放资源；幂等，客户端应把错误码 `-32002` 当作成功 |
| `session/list` / `session/delete` | 对应能力 | 列出、删除会话 |

load 和 resume 都要重新传 `cwd`、`mcpServers`，以及完整的 `additionalDirectories`。

## 会话模式

`session/new` 的结果可以带上模式列表：

```json
{
  "sessionId": "sess_abc123",
  "modes": {
    "currentModeId": "ask",
    "availableModes": [
      { "id": "ask", "name": "Ask", "description": "修改文件前先询问" },
      { "id": "architect", "name": "Architect", "description": "只做设计规划" },
      { "id": "code", "name": "Code", "description": "直接写代码" }
    ]
  }
}
```

- 客户端切换：`session/set_mode`（`sessionId`、`modeId`）
- Agent 主动切换：发 `current_mode_update` 通知
- 退出计划模式时，Agent 可以发一个 `kind` 为 `switch_mode` 的工具调用并请求权限

官方说明：现在更推荐用**会话配置项（Session Config Options）**，专门的模式方法在 v2 中已经删除。配置项可以是下拉选择或布尔开关，变化时通过 `config_option_update` 通知。每个配置项可以带一个语义分类，方便客户端统一界面（比如放图标、绑快捷键）：

| 分类 | 用途 |
|---|---|
| `mode` | 会话模式 |
| `model` | 模型选择 |
| `model_config` | 模型相关参数，如上下文大小，应放在模型选择旁边 |
| `speed` | 响应速度，如快速模式开关（2026-11-26 稳定）；布尔值 `true` 表示更快，下拉选项从慢到快排列 |
| `thought_level` | 思考 / 推理强度 |

分类只用于界面，不能影响正确性；以 `_` 开头的分类留给自定义。

## 安全要点

- 只放入用户预期的目录
- 来自工作区文件的 stdio MCP Server，启动前需要用户批准（防止打开一个仓库就执行其中声明的程序）
- Agent 不应把 MCP Server 的 `env`、`headers`（常含密钥）写进会话更新、错误或日志
