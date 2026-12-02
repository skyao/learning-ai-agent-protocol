---
title: "架构"
linkTitle: "架构"
weight: 20
date: 2026-12-02
description: >
  北向统一 AG-UI、南向按协议适配的分层架构：网关模块、对外接口、运行状态机和目录结构
---

## 分层

```mermaid
flowchart TB
    Web["Web 前端<br/>只理解：AG-UI + 网关约定 + 控制接口"]
    subgraph GW["网关"]
        N["北向层<br/>AG-UI 端点 · 控制接口 · /api/agents 能力声明"]
        subgraph Core["核心（与具体 Agent 无关）"]
            REG["Agent 注册表<br/>配置 + 能力探测"]
            RM["Thread / Run 管理"]
            IB["交互代理<br/>阻塞请求 ⇄ interrupt / resume"]
            HS["历史存储<br/>按历史模式启用"]
            NV["约定层<br/>activityType · CUSTOM · state schema · 校验"]
        end
        subgraph S["南向适配器（按协议）"]
            C1["AG-UI 适配器<br/>归一化 + 透传"]
            C2["ACP 适配器"]
            C3["pi RPC 适配器"]
            C4["以后：A2A、OpenAI Responses…"]
        end
        N --> Core --> S
    end
    LG["LangGraph"]
    MINI["mini-agent"]
    DSH["dsh"]
    PI["pi"]
    Web <--> N
    C1 <-- "HTTP + SSE" --> LG
    C1 <-- "HTTP + SSE" --> MINI
    C2 <-- "stdio JSON-RPC" --> DSH
    C3 <-- "stdio JSONL" --> PI
```

Web 和网关之间的契约由三部分组成，三部分都对所有 Agent 统一：

| 部分 | 内容 | 谁定义 |
|---|---|---|
| AG-UI | 一次运行的输入（`RunAgentInput`）和事件流 | AG-UI 规范 |
| 网关约定 | AG-UI 留给使用方的开放部分：`activityType` 取值、`CUSTOM` 事件名、state schema、`RUN_ERROR.code` | 网关 |
| 控制接口 | AG-UI 之外的能力：Agent 列表与能力、会话管理、停止、插话、重连、分支 | 网关 |

## 部署

| 组件 | 职责 | 技术 |
|---|---|---|
| Web 前端服务 | 托管静态资源，`/api/*` 反向代理到网关（同源，省去 CORS） | Vite（开发）/ Nginx（部署） |
| 前端 | 会话列表、对话流、审批、状态栏、能力置灰、协议观察面板 | React + `@ag-ui/client`，手写 reducer |
| 网关 | 北向 AG-UI；核心；南向适配器 | Node 22 + TypeScript + Hono；`@ag-ui/core`、`@ag-ui/client`、`@ag-ui/encoder` |
| pi、dsh | 子进程，每个 thread 一个工作目录 | — |
| LangGraph Agent | 独立的 Python 服务 | FastAPI + `ag-ui-langgraph`，SQLite checkpointer |
| mini-agent | 独立的 TS 服务 | Hono + `@ag-ui/core` |

## 网关核心

### Agent 注册表

启动时读取配置文件，得到每个 Agent 的适配器类型、启动方式、**历史模式**和**能力声明**。有些能力还能在运行时探测（例如 ACP `initialize` 返回的能力、pi 可用的模型列表），最终生效的能力取二者的交集。详见 [网关配置](../gateway-config/)。

### 适配器接口

所有适配器实现同一个接口，核心不关心底下是谁：

```typescript
interface Adapter {
  readonly protocol: "agui" | "acp" | "pi-rpc"
  probe(agent: AgentConfig): Promise<DiscoveredCapabilities>
  open(agent: AgentConfig, thread: ThreadRecord): Promise<AgentSession>
}

interface AgentSession {
  events: AsyncIterable<InternalEvent>          // 已翻译 / 归一化成内部事件
  run(input: SessionRunInput): Promise<void>    // 新消息 + 前端工具 + 上下文 + 状态
  answer(requestId: string, a: InteractionAnswer): Promise<void>  // 回复阻塞请求
  abort(): Promise<void>
  // 以下方法按能力可选
  steer?(input: UserInput, mode: "steer" | "followUp"): Promise<void>
  applyConfig?(patch: AgentConfigPatch): Promise<void>
  loadHistory?(): Promise<Message[]>            // 只有 history: agent 的 Agent 实现
  fork?(fromMessageId: string): Promise<ThreadRecord>
  close(): Promise<void>
}
```

`SessionRunInput.messages` 的内容由历史模式决定：`agent` / `mirror` 模式只放新消息，`gateway` 模式放完整历史。适配器不需要知道模式，核心负责组装。

### 内部统一事件与约定层

适配器不直接产出发给前端的 AG-UI 事件，而是产出内部事件，由约定层统一编码：

- Start / End 配对、ID 生成、"可选字段不能写 null"集中保证
- 所有 `activityType`、`CUSTOM` 名称、state 路径都必须来自网关约定的词表，不在词表里的视为违规（开发时报错，生产时丢弃并记日志）
- 同时产出 `RAW` 事件供观察面板对照
- 对比模式下统一加 `subagentRunId`

内部事件大体和 AG-UI 一一对应，另外几种需要网关决定怎么表达：

| 内部事件 | 来源 | 处理 |
|---|---|---|
| `interaction_request` | pi 扩展对话框、ACP 权限请求、原生 AG-UI interrupt | 交互代理统一处理，结束当前 run，发 interrupt |
| `settled` | pi `agent_settled`、ACP `session/prompt` 返回、原生 `RUN_FINISHED` | `RUN_FINISHED` |
| `queue_changed` | pi `queue_update` | `STATE_DELTA` |
| `notice` | pi `notify`、`extension_error` | `ACTIVITY_SNAPSHOT` 或 `CUSTOM` |

原生 AG-UI Agent 的事件也走这一层：先解码成内部事件，再按约定层重新编码。这一步就是"归一化"，见 [AG-UI 适配器](../agui-adapter/)。

### Run 管理器

每个 thread 一个状态机。Agent 进程或连接的生命周期**独立于前端的 HTTP 连接**：SSE 断开，Agent 照常运行。

```mermaid
stateDiagram-v2
    [*] --> Idle: 创建 thread
    Idle --> Running: run（新用户消息）
    Running --> Running: steer / follow-up（控制接口，需要能力）
    Running --> Interrupted: 阻塞请求或原生 interrupt<br/>→ RUN_FINISHED(interrupt)
    Interrupted --> Running: run（带 resume）
    Interrupted --> Idle: 中断过期 / 用户取消
    Running --> Idle: settled → RUN_FINISHED(success)
    Running --> Idle: 失败 → RUN_ERROR
    Running --> Idle: stop → abort → RUN_FINISHED
    Idle --> [*]: 空闲超时，回收进程
```

规则（来自 AG-UI 规范）：

1. 同一 thread 同一时间只有一个 run；`Running` 时再来普通 run → `RUN_ERROR(THREAD_BUSY)`
2. `Interrupted` 时来的 run 必须带 `resume`，且覆盖全部未决中断
3. 同一个 resume 重放要幂等
4. 每个 run 的事件追加到带序号的环形缓冲，用于断线重连
5. `gateway` / `mirror` 历史模式下，run 结束（含中断）时把本次产生的消息写入历史存储

### 存储

SQLite：

| 表 | 字段 | 说明 |
|---|---|---|
| `threads` | `thread_id`、`agent_id`、`history_mode`、`workspace`、`native_session`、`parent_thread_id`、`parent_run_id`、`title`、时间戳 | 所有 Agent 都有 |
| `messages` | `thread_id`、`seq`、`message_id`、`role`、`json` | 只有 `gateway` / `mirror` 模式写入 |
| `runs` | `run_id`、`thread_id`、`parent_run_id`、`status`、`outcome`、`usage` | 运行记录，所有 Agent 都有 |

`history_mode` 在创建 thread 时从配置复制进来并固定，避免改配置后老会话的历史来源发生变化。

## 对外接口

### AG-UI 端点

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/agui/:agentId` | 任一已配置 Agent 的 AG-UI 端点，请求体 `RunAgentInput` |
| POST | `/api/agui/duo` | 对比模式，`forwardedProps["demo:agents"]` 指定参与的 Agent |

响应按 `Accept` 选择编码：`text/event-stream` 走 SSE，Protobuf 留到 M9。

### 控制接口

| 方法 | 路径 | 说明 | 需要的能力 |
|---|---|---|---|
| GET | `/api/agents` | Agent 列表、生效的能力及不支持的原因 | — |
| GET | `/api/threads` | 会话列表 | — |
| POST | `/api/threads` | 新建会话 `{agentId}` | — |
| GET | `/api/threads/:id/messages` | 历史消息，返回 AG-UI `Message[]` | — |
| GET | `/api/threads/:id/stream?after=<seq>` | 重连 | — |
| POST | `/api/threads/:id/stop` | 停止 | — |
| POST | `/api/threads/:id/steer` | 插话 / 排队 | `steer` |
| POST | `/api/threads/:id/fork` | 分支 | `fork` |
| DELETE | `/api/threads/:id` | 删除 | — |

调用了 Agent 不支持的能力 → HTTP 409，`{ code: "CAPABILITY_UNSUPPORTED", capability, reason }`。前端本来就把这些入口置灰，这里是兜底。

### 错误码（`RUN_ERROR.code`）

| code | 场景 |
|---|---|
| `THREAD_BUSY` | 运行中又发来普通 run |
| `RESUME_REQUIRED` | 有未决中断，新 run 没带 resume |
| `RESUME_INVALID` | interruptId 不匹配、没有全覆盖、payload 不符合 schema |
| `INTERRUPT_EXPIRED` | 超过 `expiresAt` |
| `CAPABILITY_UNSUPPORTED` | run 里用了不支持的能力，如对不支持图片的 Agent 发图 |
| `AGENT_UNAVAILABLE` | 进程起不来、远端连不上 |
| `AGENT_CRASHED` | 运行中进程退出、连接中断 |
| `AGENT_ERROR` | Agent 报告的最终失败；原生 AG-UI Agent 的 `RUN_ERROR` 原 code 放进 `metadata` |

## 目录结构

```text
agui-gateway-demo/
├── apps/
│   ├── web/                     # React 前端
│   │   └── src/
│   │       ├── agui/            # HttpAgent 封装、事件 reducer
│   │       ├── capabilities/    # 读取 /api/agents，置灰与说明
│   │       ├── components/
│   │       └── inspector/       # 协议观察面板
│   └── gateway/
│       ├── gateway.config.yaml  # Agent 配置
│       └── src/
│           ├── http/            # AG-UI 端点、控制接口
│           ├── registry/        # 配置加载、能力探测与合并
│           ├── runs/            # Run 管理器、事件缓冲、交互代理
│           ├── conventions/     # 约定层：词表、编码、校验
│           ├── history/         # 历史存储
│           ├── adapters/
│           │   ├── agui/        # 原生 AG-UI：归一化
│           │   ├── acp/
│           │   └── pi-rpc/
│           ├── frontend-tools/  # MCP 服务（给 ACP Agent）
│           └── store/           # SQLite
├── agents/
│   ├── mini-agent/              # 最小无状态 AG-UI Agent（TS）
│   ├── langgraph-research/      # LangGraph + ag-ui-langgraph（Python）
│   └── pi-extensions/           # 审批门、前端工具桥
└── workspaces/                  # pi / dsh 的工作目录
```
