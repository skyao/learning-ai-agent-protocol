---
title: "网关配置：能力与历史"
linkTitle: "网关配置"
weight: 25
date: 2026-12-02
description: >
  每个 Agent 的能力声明、能力探测与合并、前端置灰规则，以及 agent / mirror / gateway 三种历史模式
---

## 设计决定

| 问题 | 决定 |
|---|---|
| Agent 之间能力不一致时前端怎么办 | **置灰并给出说明**，不隐藏 |
| 消息历史谁保存 | **按配置**：Agent 能保存就不在网关存，不能就由网关存 |

## 配置文件

```yaml
# apps/gateway/gateway.config.yaml
agents:
  - id: pi
    name: pi coding agent
    adapter: pi-rpc
    launch:
      command: pi
      args: [--mode, rpc]
      workspacePerThread: true
    history: agent
    capabilities:
      steer: true
      fork: true
      editMessage: false
      images: true
      interrupts: true
      frontendTools: true
      modelSwitch: true
      thinkingLevel: true
      plan: false
    reasons:
      editMessage: "pi 不支持修改已发送的消息，可以用「从这里分支」代替"
      plan: "pi 不输出结构化的执行计划"

  - id: dsh
    name: DeepSeek Harness
    adapter: acp
    launch:
      command: dsh
      args: [--profile, acp]
      workspacePerThread: true
    history: agent
    capabilities:
      steer: false
      fork: false
      editMessage: false
      images: auto            # 由 ACP initialize 的 promptCapabilities 决定
      interrupts: true
      frontendTools: true     # 通过 mcpServers 注入
      modelSwitch: false
      thinkingLevel: false
      plan: auto
    reasons:
      steer: "ACP 协议没有运行中追加输入的能力"
      fork: "ACP 协议没有会话分支"
      modelSwitch: "需要在 dsh 配置中切换模型"

  - id: research
    name: LangGraph 研究助手
    adapter: agui
    endpoint: http://127.0.0.1:8123/agent
    history: mirror
    capabilities:
      steer: false
      fork: false
      editMessage: true       # ag-ui-langgraph 支持同 id 消息编辑后从 checkpoint 重跑
      images: false
      interrupts: true
      frontendTools: true
      modelSwitch: false
      thinkingLevel: false
      plan: false
    normalize:
      legacyInterruptEvent: on_interrupt   # 兼容旧式中断事件
      stateNamespace: agentState           # 原生状态放到 /agentState 下
      dropRaw: true

  - id: mini
    name: mini-agent
    adapter: agui
    endpoint: http://127.0.0.1:8200/agent
    history: gateway
    capabilities:
      steer: false
      fork: true              # 历史在网关，网关自己就能实现分支
      editMessage: true       # 同上
      images: true
      interrupts: false
      frontendTools: true
      modelSwitch: true       # 通过 forwardedProps 传模型名
      thinkingLevel: false
      plan: false
```

## 能力

### 能力清单

| 能力 | 影响的界面 | 说明 |
|---|---|---|
| `steer` | 运行中的"插话 / 排队"按钮 | 运行中追加输入 |
| `fork` | 消息上的"从这里分支" | 产生新 thread |
| `editMessage` | 用户消息上的"编辑" | 修改后从该处重跑 |
| `images` | 输入框的"附图" | 多模态输入 |
| `interrupts` | 审批框、提问框 | 不支持时有副作用的操作直接执行，界面给出提示 |
| `frontendTools` | 前端工具 | 不支持时 run 里不带 `tools` |
| `modelSwitch`、`thinkingLevel` | 状态栏下拉框 | 通过共享状态切换 |
| `plan` | 右侧"执行计划"标签页 | |

流式文本、工具调用、停止、历史这些是基本能力，所有 Agent 都必须支持，不在清单里。

### 声明、探测与合并

```mermaid
flowchart LR
    C["配置声明<br/>true / false / auto"]
    D["适配器探测<br/>ACP initialize、pi 模型列表、<br/>原生 AG-UI 能力接口（如有）"]
    H["历史模式推导<br/>gateway 模式下 fork / editMessage<br/>可由网关实现"]
    E["生效能力<br/>+ 不支持的原因"]
    C --> E
    D --> E
    H --> E
    E --> API["GET /api/agents"]
```

规则：

- `true`：声明支持。探测结果是不支持时，以探测为准，原因写"Agent 未声明此能力"
- `false`：不支持，原因取 `reasons` 里的配置，没有配置则使用默认文案
- `auto`：完全由探测决定
- 历史模式为 `gateway` 时，网关自己能实现 `fork` 和 `editMessage`（截取或修改历史后重发），不依赖 Agent

`GET /api/agents` 的返回：

```json
[{
  "id": "dsh",
  "name": "DeepSeek Harness",
  "historyMode": "agent",
  "capabilities": {
    "steer":  { "enabled": false, "reason": "ACP 协议没有运行中追加输入的能力" },
    "images": { "enabled": true },
    "plan":   { "enabled": true }
  }
}]
```

### 前端置灰

- 不支持的入口**显示但置灰**，悬停显示 `reason`
- 置灰的入口仍可聚焦（键盘可达），说明文字通过 `aria-describedby` 关联，方便读屏
- 网关同时做兜底：控制接口返回 409 `CAPABILITY_UNSUPPORTED`，run 返回同名 `RUN_ERROR`

## 三种历史模式

你提的"能保存就不存，不能保存就由网关存"在实践中还需要再细分一层：**保存上下文**和**能把历史读回来给界面显示**是两件事。LangGraph 就是例子：它用 checkpointer 保存上下文，但 AG-UI 1.0 没有"获取历史"的标准请求，网关拿不回来。所以需要三种模式：

| 模式 | Agent 保存上下文 | 能读回历史 | 网关存消息 | 发给 Agent 的 `messages` | 示例 |
|---|---|---|---|---|---|
| `agent` | 是 | 是 | 否 | 只有新消息 | pi（`get_messages`）、dsh（`session/load`） |
| `mirror` | 是 | 否 | 是，**只用于显示** | 只有新消息 | LangGraph |
| `gateway` | 否 | — | 是，**是唯一来源** | 完整历史 + 新消息 | mini-agent |

### agent 模式

- 打开会话：适配器的 `loadHistory()` → `MESSAGES_SNAPSHOT`
- 网关只存 thread 元数据和运行记录

### mirror 模式

- 网关从事件流累积出本次 run 产生的消息（用 SDK 的 `compactEvents` 合并文本片段、工具调用），在 `RUN_FINISHED` 或中断时写入 `messages` 表
- Agent 如果在流里发了 `MESSAGES_SNAPSHOT`，以它为准覆盖镜像
- 打开会话：从镜像生成 `MESSAGES_SNAPSHOT`
- 风险：镜像和 Agent 实际的上下文可能不一致，例如 Agent 侧做了总结或裁剪。镜像只用于显示，不会送回 Agent，所以不影响正确性

### gateway 模式

- 每次 run：从 `messages` 表读出完整历史，加上新消息，作为 `RunAgentInput.messages` 发给 Agent
- run 结束后写入新产生的消息
- 打开会话：从表生成 `MESSAGES_SNAPSHOT`
- 分支：复制截止到分支点的消息到新 thread
- 编辑：替换该消息并删掉其后的消息，然后重新运行
- 历史太长时由网关做截断或总结（M9 可选）

### 前端看到的都一样

三种模式对前端完全透明：打开会话都是一个 `MESSAGES_SNAPSHOT`，之后都是流式事件。前端发 run 时也照常带上自己手里的 `messages`，由网关按模式决定实际转发什么。
