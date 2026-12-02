---
title: "ACP 适配器（dsh 示例）"
linkTitle: "ACP 适配器"
weight: 50
date: 2026-12-02
description: >
  通过 ACP 接入 DeepSeek Harness：会话建立、ACP 更新到 AG-UI 事件的映射，以及与 pi 适配器的差异
---

> 资料来源：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)（README、docs/architecture.md、apps/cli/reference）、仓库内的 [ACP 笔记](../../../../acp/)，2026-12 查阅。dsh 处于开发者预览期，ACP 实现的具体能力需要实测。

## 为什么写成"通用 ACP 适配器"

这个适配器只依赖 ACP 规范，不依赖 dsh 的私有接口。写好之后：

- 换成其他支持 ACP 的 Agent（或者用社区的 [pi-acp](https://github.com/svkozak/pi-acp) 接 pi）几乎不用改
- 和 pi 适配器对照着看，能直接体会"私有协议"和"标准协议"翻译到 AG-UI 时的不同

社区已有做同一件事的开源项目 [acp-to-agui](https://github.com/namanrajpal/acp-to-agui)：把任意 ACP Agent 以 AG-UI 事件经 SSE 暴露给 Web 前端，可以对照它的映射方式。本网关的 ACP 适配器多做的是网关那几件事：历史模式、能力声明、约定层、交互代理和重连。

## 会话建立

```mermaid
sequenceDiagram
    participant G as 网关（ACP 客户端）
    participant D as dsh --profile acp
    G->>D: initialize（protocolVersion, clientCapabilities）
    D-->>G: agentCapabilities（loadSession? promptCapabilities?）
    alt 新会话
        G->>D: session/new（cwd = 工作目录, mcpServers = [前端工具桥]）
        D-->>G: sessionId
    else 恢复会话
        G->>D: session/load（sessionId, cwd, mcpServers）
        D--)G: session/update × N（重放历史）
        D-->>G: 完成
    end
```

- **`clientCapabilities` 不声明 `fs`、`terminal`**：让 dsh 用自己的文件和命令工具，网关不必实现 `fs/read_text_file` 等客户端方法
- **`mcpServers` 里放网关的前端工具桥**：这是 ACP 标准的"客户端给 Agent 提供工具"的方式，正好用来实现 AG-UI 的前端工具（见 [交互](../interaction/)）
- 根据 `agentCapabilities.promptCapabilities.image` 决定前端是否允许附图

## 输入方向：AG-UI → ACP

| AG-UI 输入 | ACP |
|---|---|
| 新 run，新的 user 消息 | `session/prompt { prompt: [ContentBlock...] }`，文本和图片都转成内容块 |
| 新 run，带 `resume` | 回复挂起中的 `session/request_permission`（`outcome: selected` + `optionId`，或 `cancelled`） |
| `state` 中模式改变 | `session/set_mode` |
| 控制接口 stop | `session/cancel`（通知） |
| 控制接口 steer | **ACP 没有对应能力**，配置 `steer: false`，前端置灰并说明原因 |

## 输出方向：ACP → AG-UI

| ACP | AG-UI | 说明 |
|---|---|---|
| （发出 `session/prompt`） | `RUN_STARTED` | |
| `agent_message_chunk` | `TEXT_MESSAGE_CHUNK { messageId, delta }` | 见下文 |
| `agent_thought_chunk` | `REASONING_MESSAGE_CHUNK` | 前后由网关补 `REASONING_START` / `REASONING_END` |
| `user_message_chunk` | `TEXT_MESSAGE_CHUNK { role: "user" }` | 只在 `session/load` 重放时出现；重放时整体转成 `MESSAGES_SNAPSHOT` 更合适 |
| `tool_call` | `TOOL_CALL_CHUNK`（一个 chunk 带上 id、name 和完整参数）+ `ACTIVITY_SNAPSHOT` | `title`、`kind`、`locations` 放进活动内容，前端用来选图标、显示文件位置 |
| `tool_call_update`（pending / in_progress） | `ACTIVITY_SNAPSHOT`（替换） | `content` 里的 diff、终端输出给进度卡片显示 |
| `tool_call_update`（completed / failed） | `TOOL_CALL_RESULT` + 活动置为完成 | failed 时 `metadata.isError = true` |
| `plan` | `ACTIVITY_SNAPSHOT { activityType: "PLAN", content: { entries } }` | messageId 固定为 `plan-<runId>`，每次 plan 更新都整体替换 |
| `current_mode_update` / `config_option_update` | `STATE_DELTA` | |
| `available_commands_update` | `CUSTOM { name: "demo:commands" }` | 前端输入框的斜杠命令补全 |
| `session/request_permission`（请求） | 中断，见 [交互](../interaction/) | |
| `session/prompt` 返回 `stopReason` | `end_turn` → `RUN_FINISHED(success)`；`cancelled` → `RUN_FINISHED`（`metadata.aborted`）；`max_tokens` / `refusal` 等 → `RUN_FINISHED` 并在 `metadata` 带上原因 | |
| JSON-RPC 错误、进程退出 | `RUN_ERROR` | |

## 用 `*_CHUNK` 便利事件

ACP 的 `agent_message_chunk` 只是一段文本，没有"开始 / 结束"边界。这正是 AG-UI 设计 `TEXT_MESSAGE_CHUNK` 的场景：

- producer 只需要不断发 chunk，**第一个 chunk 带 `messageId`**
- SDK 在第一个 chunk 时自动生成 `TEXT_MESSAGE_START`；换了 `messageId` 或流结束时自动生成 `TEXT_MESSAGE_END`

网关的消息分段规则：从上一次 `tool_call` 之后的第一个文本 chunk 开始一条新消息（新的 `messageId`），遇到下一个 `tool_call` 或运行结束时这条消息就结束。

对照 pi 适配器：pi 本身有 `text_start` / `text_end`，网关直接转 Start / Content / End；ACP 没有，就用 Chunk。两种写法产生的前端效果一样，这也是 AG-UI "中间件兼容"原则的体现。

## dsh 特有的注意事项

- **关闭会话日志上传**：启动前在 dsh 配置里关闭（官方 API 下默认开启）
- **审批策略**：默认 `workspace-write`，bash 和写文件限制在工作区和临时目录；读取和网络不受限。demo 保持默认，让权限请求真实出现
- **ACP profile 的定位**：官方说明是"仅用于自动化"，如果实测发现 `session/request_permission` 或 `plan` 不发，就切到 SDK profile（`approval/request`、`user-questions/request`），适配器的输出映射不变，只换输入解析
