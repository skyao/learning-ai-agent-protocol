---
title: "ACP 初始化与认证"
linkTitle: "初始化与认证"
weight: 30
date: 2026-12-04
description: >
  initialize 握手、版本协商、客户端与 Agent 的能力、认证方式与登出
---

> 资料来源：[Initialization](https://agentclientprotocol.com/protocol/v1/initialization)、[Authentication](https://agentclientprotocol.com/protocol/v1/authentication)，2026-12-04 用规范仓库 [agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) 的 `docs/` 源文件核对。

> v2 的变化：两端统一用 `info` 和 `capabilities`，会话相关能力放在 `capabilities.session` 下，支持标记是对象 `{}` 而不是布尔值；`authenticate` 改名 `auth/login`，`logout` 改名 `auth/logout`。见 [v2](../v2/)。

## initialize

连接建立后，客户端先发 `initialize`：

```json
{
  "jsonrpc": "2.0", "id": 0, "method": "initialize",
  "params": {
    "protocolVersion": 1,
    "clientCapabilities": {
      "fs": { "readTextFile": true, "writeTextFile": true },
      "terminal": true
    },
    "clientInfo": { "name": "my-client", "title": "My Client", "version": "1.0.0" }
  }
}
```

Agent 返回自己选定的 `protocolVersion`、`agentCapabilities`、`agentInfo` 和 `authMethods`。

### 版本协商

- `protocolVersion` 是一个整数，只在有破坏性变更时递增
- Agent 支持客户端请求的版本就原样返回，否则返回自己支持的最新版本
- 客户端不支持 Agent 返回的版本时，应关闭连接并告知用户

### 实现信息

`clientInfo` / `agentInfo`：`name`（必填）、`title`（可选）、`version`（必填）。目前是"应当"提供，将来会变成必填。

## 能力

所有能力都是可选的，**没声明就视为不支持**。双方只能使用对方声明过的能力。

### 客户端能力（clientCapabilities）

| 能力 | 开启后 |
|---|---|
| `fs.readTextFile` / `fs.writeTextFile` | Agent 可以调用 `fs/read_text_file` / `fs/write_text_file` |
| `terminal` | Agent 可以使用全部 `terminal/*` 方法 |
| `auth.terminal` | 客户端能在终端里运行 Agent 的登录流程 |
| `elicitation` | 支持向用户索取输入，按模式声明 `form`、`url` |
| `plan` | 支持 `plan_update` / `plan_removed` |
| `session.configOptions.boolean` | 支持布尔型会话配置项 |
| `session.compaction` | 支持会话压缩的进度通知 |
| `session.notices` | 支持 `notice` 通知 |
| `subagents` | 支持子 Agent 会话相关的通知 |

### Agent 能力（agentCapabilities）

| 能力 | 含义 |
|---|---|
| `loadSession` | 支持 `session/load` |
| `promptCapabilities` | `image`、`audio`、`embeddedContext`；`text` 和 `resource_link` 是所有 Agent 都必须支持的基线 |
| `mcpCapabilities` | `http`、`sse`（stdio 是基线；SSE 已被 MCP 弃用） |
| `auth.logout` | 支持 `logout` |
| `sessionCapabilities` | `resume`、`close`、`delete`、`additionalDirectories`、`systemPrompt` 等 |

## 认证

Agent 在 `initialize` 结果中返回 `authMethods`，每种方法有一个 `id`。两类方式：

### agent 类型（默认）

由 Agent 自己处理登录（比如打开浏览器走 OAuth）。客户端调用：

```json
{ "method": "authenticate", "params": { "methodId": "oauth" } }
```

结果为 `{}`。

### terminal 类型

需要客户端声明 `auth.terminal: true`。客户端以交互模式在终端里**重新运行同一个 Agent 程序**，附加该方法给出的 `args` 和 `env`，等它退出：退出码为 0 表示登录成功，然后客户端重新连接并重新初始化。

- 描述符不能指定任意命令，只能附加参数，避免被用来执行别的程序
- 这种方式**不**发 `authenticate`
- 安全要求：参数逐个传递，不经 shell 重新解析；会改变程序查找或加载行为的环境变量（`PATH`、`LD_*`、`NODE_OPTIONS` 等）需要用户批准才能应用

### 登出

Agent 声明了 `auth.logout` 时，客户端可以调用 `logout`（参数和结果都是 `{}`）。之后已有会话可能终止、继续运行，或在下次请求时返回 `auth_required`。

会话创建在认证之前可能失败并返回 `auth_required`，客户端据此引导用户登录。
