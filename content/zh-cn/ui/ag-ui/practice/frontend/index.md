---
title: "前端"
linkTitle: "前端"
weight: 80
date: 2026-12-02
description: >
  前端服务、界面布局、AG-UI 事件 reducer、组件与事件的对应，以及协议观察面板
---

## 前端服务

- 开发：Vite dev server，把 `/api` 代理到网关（`server.proxy`），SSE 需要关闭代理的响应缓冲
- 部署：Vite 构建出静态文件，由 Nginx 或一个很小的 Node 静态服务托管，同样把 `/api` 反向代理到网关
- 同源访问：浏览器只和前端服务打交道，不需要处理 CORS，SSE 也不会遇到跨域问题

Nginx 反代 SSE 的关键配置：`proxy_buffering off;`、`proxy_read_timeout 1h;`、`proxy_http_version 1.1;`。不关缓冲，前端会看到文字一大段一大段地出来，而不是逐字出来。

## 为什么不用 CopilotKit

CopilotKit 能很快搭出聊天界面，但它把事件处理封装起来了。这个 demo 的目的是学协议，所以直接用 `@ag-ui/client` 收事件、手写 reducer。等协议熟悉之后，可以再写一个 CopilotKit 版本对照。

## 界面布局

```mermaid
flowchart LR
    subgraph Left["会话列表"]
        L1["各 Agent 的会话<br/>pi / dsh / LangGraph / mini / duo"]
        L2["分支关系"]
        L3["+ 新会话"]
    end
    subgraph Main["主区域"]
        direction TB
        M1["对话流<br/>用户消息 · 可折叠的思考过程<br/>工具卡片（参数 / 进度 / 结果 / 审批）<br/>助手回复（对比模式下 pi | dsh 两列）"]
        M2["排队中的消息"]
        M3["输入框 · 附图 · 发送 / 插话 / 排队 / 停止"]
        M4["状态栏：模型 · 思考强度 · token · 费用 · 上下文占比"]
        M1 --- M2 --- M3 --- M4
    end
    subgraph Right["右侧面板（标签页）"]
        R1["文件预览 / diff"]
        R2["执行计划"]
        R3["协议观察面板"]
    end
    Left --- Main --- Right
```

## 能力置灰

前端启动时读取 `GET /api/agents`，得到每个 Agent 生效的能力和不支持的原因（见 [网关配置](../gateway-config/)）：

- 不支持的入口显示但**置灰**，悬停或聚焦时显示原因，例如"ACP 协议没有运行中追加输入的能力"
- 置灰的入口仍可键盘聚焦，说明文字通过 `aria-describedby` 关联
- 对比模式下按参与 Agent 能力的**交集**决定整体入口，每一列再按各自的能力显示
- 新建会话时，Agent 选择列表里直接列出各 Agent 的能力概要，帮助用户选择

## 事件 reducer

前端状态就是"把事件按顺序折叠起来"的结果。一个 reducer，流式事件、补发事件、对比模式全用它：

```typescript
type ThreadView = {
  messages: Message[]                         // AG-UI 消息，含 activity、reasoning
  toolCalls: Record<string, ToolCallView>     // 参数拼接、结果、进度、审批
  state: DemoState                            // 共享状态
  run: { status: "idle" | "running" | "interrupted"; runId?: string }
  interrupts: Interrupt[]
  subagents: Record<string, { name: string; status: string }>
}

function reduce(view: ThreadView, e: BaseEvent): ThreadView {
  switch (e.type) {
    case "RUN_STARTED":           // status = running，清空 interrupts
    case "RUN_FINISHED":          // outcome.type === "interrupt" → status = interrupted
    case "RUN_ERROR":             // 显示错误，关闭所有未结束的流
    case "TEXT_MESSAGE_START":    // 新建消息（role 可能是 user：插话）
    case "TEXT_MESSAGE_CONTENT":  // 按 messageId 追加 delta
    case "TOOL_CALL_START":       // 新建工具卡片，挂到 parentMessageId
    case "TOOL_CALL_ARGS":        // 拼接参数字符串，尝试部分解析用于展示
    case "TOOL_CALL_RESULT":      // 卡片显示结果
    case "ACTIVITY_SNAPSHOT":     // 按 messageId 替换活动消息
    case "ACTIVITY_DELTA":        // 对活动内容应用 JSON Patch
    case "STATE_SNAPSHOT":        // 整体替换
    case "STATE_DELTA":           // 应用 JSON Patch，失败则请求重连拿快照
    case "MESSAGES_SNAPSHOT":     // 替换消息（activity / reasoning 按角色"全有或全无"）
    case "SUBAGENT_STARTED":      // 对比模式新增一列
    // … 其余事件
  }
}
```

`TEXT_MESSAGE_CHUNK`、`TOOL_CALL_CHUNK` 在 `@ag-ui/client` 里已经展开成 Start / Content / End，reducer 不用处理 Chunk。这正是 Chunk 这种便利事件的意义：producer 省事，consumer 不受影响。

## 组件与事件

| 组件 | 读取 | 写入（用户操作） |
|---|---|---|
| 对话流 | `messages` | — |
| 思考过程 | `REASONING_*` 构建的 reasoning 消息 | — |
| 工具卡片 | `TOOL_CALL_*`、`TOOL_CALL_RESULT`、`activityType = TOOL_PROGRESS` | 审批：带 `resume` 的 run |
| 审批框 / 提问框 | `interrupts`（按 `responseSchema` 渲染成按钮、选择、输入框、多行编辑器） | resume `resolved` / `cancelled` |
| 前端工具 | `TOOL_CALL_*` 中名字属于本地工具的 | 执行结果作为 `role: "tool"` 消息，发新 run |
| 执行计划 | `activityType = PLAN` | — |
| 压缩 / 重试提示 | `activityType = COMPACTION / RETRY` | — |
| 排队区 | `state.queue` | 插话 / 排队按钮 → 控制接口 |
| 状态栏 | `state.agent`、`state.usage` | 改模型 / 思考强度 → 写本地状态，随下一次 run 送出 |
| 输入框 | `run.status` 决定显示"发送"还是"插话 / 排队 / 停止" | 新 run；附图转成 `ImagePart` |
| 会话列表 | 控制接口 `/api/threads`、`/api/agents` | 新建、分支、删除 |
| 所有可选功能入口 | `/api/agents` 的能力 | 不支持时置灰并说明 |

## 协议观察面板

学协议最有用的一个功能：右侧一个标签页，实时显示事件。

- **时间线**：每个 AG-UI 事件一行，显示类型、关键字段、序号；点开看完整 JSON
- **原生对照**：打开 `forwardedProps: { "demo:trace": true }` 后，网关同时发出 `RAW` 事件。面板把原生事件（pi JSONL、ACP JSON-RPC）和翻译出的 AG-UI 事件左右对照
- **过滤**：按事件家族、`messageId`、`toolCallId`、`subagentRunId` 过滤
- **校验**：前端本地检查协议规则，违规时标红，例如 Start / End 不配对、`RUN_ERROR` 之后还有事件、可选字段为 `null`
- **导出**：把一次 run 的事件导出为 JSONL，可以用来写网关的回放测试
- **编码切换**（M7）：在 SSE 和 Protobuf 之间切换，显示两种编码的字节数
