---
title: "ACP 计划、命令与扩展"
linkTitle: "计划、命令与扩展"
weight: 70
date: 2026-12-04
description: >
  Agent 执行计划、斜杠命令和 ACP 的扩展机制
---

> 资料来源：[Agent Plan](https://agentclientprotocol.com/protocol/v1/agent-plan)、[Slash Commands](https://agentclientprotocol.com/protocol/v1/slash-commands)、[Extensibility](https://agentclientprotocol.com/protocol/v1/extensibility)，2026-12-04 用规范仓库 [agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) 的 `docs/` 源文件核对。

> v2 的变化：计划只用带 `planId` 的 `plan_update` / `plan_removed`，不再需要 `plan` 能力；命令和输入带必填的 `type`；几乎所有枚举都接受以 `_` 开头的自定义值。见 [v2](../v2/)。

## Agent 计划

Agent 可以把执行计划推给编辑器，显示成一个待办清单：

```json
{
  "sessionUpdate": "plan",
  "entries": [
    { "content": "阅读 auth.ts 了解登录逻辑", "priority": "high",   "status": "completed" },
    { "content": "编写成功登录的测试",         "priority": "high",   "status": "in_progress" },
    { "content": "编写密码错误的测试",         "priority": "medium", "status": "pending" }
  ]
}
```

| 字段 | 取值 |
|---|---|
| `content` | 步骤描述 |
| `priority` | `high` / `medium` / `low` |
| `status` | `pending` / `in_progress` / `completed` |

- 每次更新都**必须发送完整列表**，客户端整体替换；空的 `entries` 表示清空
- 客户端声明了 `plan` 能力时，Agent 可以改用 `plan_update` / `plan_removed`，按 `planId` 管理多个计划；计划可以是条目列表（`items`），也可以是一整段 Markdown（`markdown`，可附带文件路径）

## 斜杠命令

Agent 告诉编辑器自己支持哪些命令，编辑器在输入框里提供补全：

```json
{
  "sessionUpdate": "available_commands_update",
  "availableCommands": [
    { "name": "web", "description": "搜索网页", "input": { "hint": "要搜索的内容" } },
    { "name": "test", "description": "运行测试" }
  ]
}
```

- `name`、`description` 必填；`input.hint` 是参数提示
- Agent 可以随时重发，增删改命令
- 执行命令时，用户输入就是普通的 `session/prompt` 文本，如 `"/web agent client protocol"`，可以和其他内容块一起发送；ACP 没有专门的"执行命令"方法

## 扩展机制

ACP 提供三种扩展方式，原则是**不在规范类型的根上加自定义字段**。

### _meta

许多类型都有 `_meta: { [key: string]: unknown }`，用来附带自定义数据（`Error` 对象除外）。根级的 `traceparent`、`tracestate`、`baggage` 保留给 W3C Trace Context，用于分布式追踪。

### 扩展方法

以下划线开头的方法名，建议带反向域名：

```json
{ "method": "_com.example/workspace/buffers", "params": { } }
```

- 不认识的自定义**请求**应返回 `-32601`（Method not found）
- 不认识的自定义**通知**应忽略

### 扩展能力

在能力对象的 `_meta` 中用反向域名声明，如 `com.example/workspace`，让对方知道可以使用哪些扩展方法。

很多后来进入规范的特性，都是先以扩展或 RFD 的形式试验，再在 [updates](https://agentclientprotocol.com/updates) 中宣布"stabilized"。
