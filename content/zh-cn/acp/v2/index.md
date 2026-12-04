---
title: "ACP v2"
linkTitle: "v2"
weight: 75
date: 2026-12-04
description: >
  ACP v2（2026-11 进入 Preview）：提示不再占有整轮、更新统一为按 ID 的 upsert、去掉客户端文件系统和终端、能力重组、后台工作、结构化 diff、默认可扩展；以及怎么和 v1 并存
---

> 依据：规范仓库 [agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol)（2026-12-04 的 main 分支）中的 `docs/protocol/v2/migration.mdx`（v1 → v2 迁移指南）、`docs/protocol/v2/` 各页，以及公告《ACP v2 is available in Draft》（2026-07-20）和《ACP v2 is available in Preview》（2026-11-20）。

## 状态

| 项 | 内容 |
|---|---|
| 时间 | 2026-07-20 发布 Draft；2026-11-20 进入 **Preview** |
| Preview 的含义 | 设计基本定型，可以在上面开发；但还没冻结，可能还会改 |
| 定位 | 官方称为"整合版本"：重新设计提示的生命周期，统一流式和非流式更新，默认可向前兼容，去掉很少有人用的客户端 API |
| 稳定基线 | `schema/v2/schema.json`；实验特性在 `schema/v2/schema.unstable.json`，协商了 v2 **不等于**支持实验特性 |
| 实现 | Zed 和 JetBrains 在产品里接入 v2，并在 Claude、Codex 适配器上做了端到端体验 |
| 和 v1 的关系 | v1 仍是稳定基线；新特性通过 RFD 流程**同时**进入 v1 和 v2 |

## 官方让你记住的五件事

迁移指南开头的原话总结：

1. **`session/prompt` 的响应不再结束一轮。** 它只表示提示已被接受；前台的进度和完成都通过 `state_update` 通知到达，停止原因也挪到那里，包括接受之后的失败
2. **更新都是 upsert。** 消息和工具调用按 ID 打补丁，规则统一：省略的字段不变，`null` 清空，有值就替换，chunk 追加。计划按 `planId` 整体替换
3. **客户端的文件系统、终端执行、会话模式 API 都去掉了。** Agent 自己的终端输出变成一个只用于显示的新功能；Agent 需要客户端侧的工具时，用客户端提供的 MCP Server
4. **能力重组。** 两端都用同一个 `capabilities` 加必填的 `info` 字段；会话相关的能力放在 `session` 下；支持标记用对象而不是布尔值；有一组必须实现的会话方法
5. **处处可扩展。** 几乎所有枚举和带标签的联合类型都接受未知值。以 `_` 开头的值留给实现者，其余留给将来的 ACP 版本

## 最大的变化：提示不再占有整轮

```mermaid
sequenceDiagram
    participant C as 客户端（编辑器）
    participant A as Agent
    Note over C,A: v1：响应就是这一轮
    C->>A: session/prompt
    A--)C: session/update（消息、工具调用……）
    A-->>C: 响应：stopReason: end_turn
    Note over C,A: v2：响应只确认"已插入对话"
    C->>A: session/prompt（可带 idempotencyKey）
    A-->>C: 响应：messageId
    A--)C: user_message（同一个 messageId）
    A--)C: state_update: running
    A--)C: agent_message、tool_call_update……
    A--)C: state_update: idle，stopReason: end_turn
```

| 前台信号 | v1 | v2 |
|---|---|---|
| 提示被接受 | 隐含 | `session/prompt` 响应，带 `messageId` |
| 用户消息进入历史 | 隐含（请求本身） | `user_message` 更新，ID 由 Agent 分配 |
| 前台在工作 | `session/prompt` 还没返回 | `state_update`：`running` |
| 前台在等用户 | 隐含（有待处理的权限请求） | `state_update`：`requires_action` |
| 前台结束 | `session/prompt` 响应带 `stopReason` | `state_update`：`idle` 加 `stopReason` |
| 取消完成 | 响应 `stopReason: "cancelled"` | idle 状态更新，`stopReason: "cancelled"` |
| 接受后失败 | `session/prompt` 的错误响应 | idle 状态更新，`stopReason: "error"` 加 `error` 对象 |

为什么改：v1 把"接受提示"和"一轮结束"绑在一起，**历史重放、多客户端会话、后台工作、排队消息**都很难表达。现在 Agent 可以工作得更久、在后台编排更多工作，也可以不由用户发起就开始工作（追一个长期目标、跟进完成的后台任务）。

几条规则：

- Agent **必须**在用户消息插入对话后立即响应，不等前台处理完
- 客户端**可以**在 Agent 忙的时候继续发提示；Agent **不得**只因为正在工作就拒绝，要么立刻插入，要么按收到顺序排队稍后插入（排队期间响应保持挂起）
- 拿到响应就说明消息已经进去了；拿到 JSON-RPC 错误就说明没进去
- 客户端用 `(sessionId, messageId)` 对账，**不能**按内容匹配，也不能把成功响应当成会话已空闲
- 停止原因沿用 v1 的 `end_turn`、`max_tokens`、`max_turn_requests`、`refusal`、`cancelled`，新增 `error`；`refusal` 不再表示"这条提示之后的内容不进入下一轮"

### 四种会话状态

| 状态 | 含义 |
|---|---|
| `running` | 前台工作进行中 |
| `idle` | 没有前台工作，后台活动可能还在继续；结束前台工作时应带 `stopReason` |
| `requires_action` | 前台工作整体被用户操作卡住（权限请求、elicitation）；恢复后必须再报 `running` |
| `unknown` | Agent 暂时无法确定，比如丢失了某个子会话的事件流；不是一种结果 |

状态是**聚合快照**，不是逐请求的事件，重复收到要幂等处理。新会话默认 `idle`。

## 后台工作

会话可以 `idle` 而工作仍在继续，客户端需要知道还有什么在跑：

- `state_update` 可带 `background` 列表，列出独立于前台工作运行的终端、工具调用和子会话。报告后台工作的 Agent 每次都要带这个列表；省略或 `null` 表示"没报告"，不表示"没有"
- 工具调用新增 `paused` 状态（已开始、暂停、等待恢复）
- 工具调用或终端可以声明 `capabilities.cancel`，客户端就能用新方法 `tool_call/cancel`、`terminal/cancel` **单独停掉这一项**
- `session/cancel` 只停前台工作，不碰 `background` 列表里的；`session/close` 连后台一起停

## 方法变化

| v1 | v2 |
|---|---|
| `initialize` | 名字不变，参数和结果重组 |
| `authenticate` | 改名 `auth/login` |
| `logout` | 改名 `auth/logout`；有认证方法时必须实现 |
| `session/new` | `mcpServers` 变为可选；响应不再带 `modes` |
| `session/load` | **删除**，用 `session/resume` 加 `"replayFrom": {"type": "start"}` |
| `session/resume`、`session/list`、`session/close` | **必须实现**，不再有能力标记；`resume` 新增可选的 `replayFrom` |
| `session/delete` | 仍是可选；删除时会取消正在进行的工作 |
| `session/prompt` | 新增可选的 `idempotencyKey`；**响应语义重新设计** |
| `session/set_mode` | **删除**，用 `session/set_config_option` |
| `session/request_permission` | 参数重组：必填 `title`，可选 `subject` |
| `fs/read_text_file`、`fs/write_text_file` | **删除** |
| `terminal/create`、`output`、`release`、`wait_for_exit`、`kill` | **删除** |
| — | **新增** `tool_call/cancel`、`terminal/cancel` |

### 为什么去掉文件系统和终端

迁移指南的说法：这些方法除了少数 IDE 之外实现得很不一致，Agent 本来就得为不提供它们的客户端自备文件和执行能力。想把文件访问、编辑器里未保存的内容、命令执行交给 Agent 的客户端，改为在 `session/new` / `session/resume` 时通过 `mcpServers` **提供一个 MCP Server**。

v2 新的 `terminal` 内容只用来显示 Agent 自己提供的终端状态（`terminal_update`、`terminal_output_chunk`），不恢复客户端侧执行。

## `session/update` 的变化

| v1 | v2 |
|---|---|
| `user_message_chunk`、`agent_message_chunk`、`agent_thought_chunk` | 保留，`messageId` 必填 |
| — | 新增整条消息的 upsert：`user_message`、`agent_message`、`agent_thought` |
| — | 新增 `state_update` |
| `tool_call` | **删除**：某个 `toolCallId` 的第一条 `tool_call_update` 就创建这个工具调用 |
| `tool_call_update` | 明确的 upsert；新增 `cancelled`、`paused` 状态和可选的 `capabilities` |
| — | 新增 `tool_call_content_chunk`：流式发送单个内容项，不用反复重发全部内容 |
| `plan` | 由带 `planId` 和 `type` 判别字段的 `plan_update` 取代；不再需要 `plan` 能力 |
| `current_mode_update` | **删除**，模式变成配置项，用 `config_option_update` |
| `subagent_update`、`notice`、`compaction_update` | 保留，**不再需要客户端能力**，所有客户端都必须处理 |
| — | 新增 `replay_complete`：标记 `session/resume` 请求的历史重放结束 |

## 其他重要变化

| 方面 | v2 的做法 |
|---|---|
| **初始化** | 两端都用 `info` 和 `capabilities`（v1 是 `clientInfo` / `agentInfo`、`clientCapabilities` / `agentCapabilities`）；支持标记是对象 `{}` 而不是 `true` |
| **diff** | `oldText` / `newText` 改为结构化的文件变更：新增、删除、修改、移动、复制，以及二进制和非文本情况；可附带 `git_patch` 用于渲染 |
| **权限请求** | 自带必填 `title` 和可选 `description`；`subject` 可扩展，不再写死为某个工具调用，已有专门的 `command` 主体用于终端命令 |
| **重连** | `replay_complete` 区分历史和实时；`idempotencyKey` 让没收到响应的客户端安全重发同一条提示；每个方法都规定了重试类别（能否重发、重发的效果） |
| **线格式更严** | 不用 JSON-RPC 批处理（与 MCP 一致）；请求 ID 不能为 `null`；三条错误规则变成必须：未实现或未声明的方法 `-32601`，会话不存在或不在本连接上 `-32002`，初始化前发请求 `-32600` |
| **版本协商** | Agent 选不高于客户端请求的最高版本，否则以 `-32022`（Unsupported protocol version）拒绝 |
| **元数据** | upsert 的顶层 `_meta` 也是补丁：省略不变，`null` 清空，对象按键更新 |

## 和 v1 并存

官方反复强调：**加 v2 不等于丢 v1**。只支持 v1 的 Agent 和客户端还会长期存在：

- 每个连接在 `initialize` 时协商一次版本，之后整条连接只说这一个版本
- 只支持 v1 的 Agent 可以对请求 v2 的客户端返回 `protocolVersion: 1`，客户端支持 v1 就继续，否则断开
- 实现方按协商结果选择 v1 或 v2 的处理器；共享的是应用逻辑，不是线格式
- 去掉 v1 的 Agent 会失去现有客户端，去掉 v1 的客户端会失去现有 Agent

## 本站 v1 页面和 v2 的对应

| 本站页面 | v2 的主要差异 |
|---|---|
| [初始化与认证](../initialization/) | `info` / `capabilities` 统一命名；`auth/login`、`auth/logout` |
| [会话](../sessions/) | 没有 `session/load` 和会话模式；resume / list / close 必须实现 |
| [提示轮次](../prompt-turn/) | 响应只确认插入，进度和结束走 `state_update` |
| [工具调用](../tool-calls/) | 没有 `tool_call`、文件系统和终端方法；结构化 diff；可单独取消 |
| [计划、命令与扩展](../plan-and-commands/) | 计划只用 `plan_update`；命令带 `type`；枚举普遍可扩展 |
