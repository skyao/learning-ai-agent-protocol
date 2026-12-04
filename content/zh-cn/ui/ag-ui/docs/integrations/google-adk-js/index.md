---
title: "Google ADK JavaScript 快速开始"
linkTitle: "ADK JS"
weight: 20
date: 2026-12-02
description: >
  在 AG-UI 端点后面运行原生的 Google ADK JavaScript Agent。
---

`@ag-ui/adk-js` 将服务端的 Google ADK JavaScript `Runner` 适配为 AG-UI 的 `AbstractAgent`。当 Agent 与 Web 运行时都运行在 Node.js 中时使用它。现有的 `@ag-ui/adk` 包仍然是 Python ADK 中间件的 HTTP 客户端。

## 前置条件 {#prerequisites}

* Node.js 20.19 或更新版本
* `@ag-ui/client` 和 `@ag-ui/core` 1.x（使用能解析到 1.x 系列的 CopilotKit 版本）
* 来自 [Google AI Studio](https://aistudio.google.com/apikey) 的 Gemini API 密钥

## 将 ADK JavaScript 添加到应用 {#add-adk-javascript-to-an-application}

安装服务端依赖：

```bash
npm install @ag-ui/adk-js @google/adk @copilotkit/runtime hono
```

`@ag-ui/adk-js` 需要 `@google/adk` 2.x。

在服务端读取的环境中设置你的 Gemini 密钥：

```dotenv
GOOGLE_GENAI_API_KEY=your-api-key
GOOGLE_GENAI_USE_VERTEXAI=0
```

创建 `app/api/copilotkit/route.ts`：

```typescript
import { ADKJSAgent } from "@ag-ui/adk-js"
import {
  CopilotRuntime,
  InMemoryAgentRunner,
  createCopilotEndpointSingleRoute,
} from "@copilotkit/runtime/v2"
import { Agent, InMemorySessionService } from "@google/adk"
import { handle } from "hono/vercel"

export const runtime = "nodejs"

const rootAgent = new Agent({
  name: "assistant",
  model: "gemini-2.5-flash",
  instruction: "Be concise and use frontend tools when appropriate.",
})

const copilotRuntime = new CopilotRuntime({
  agents: {
    assistant: new ADKJSAgent({
      appName: "assistant_app",
      sessionService: new InMemorySessionService(),
      agent: rootAgent,
      userId: "user-123", // 由服务端认证解析得出
    }),
  },
  runner: new InMemoryAgentRunner(),
})

const endpoint = createCopilotEndpointSingleRoute({
  runtime: copilotRuntime,
  basePath: "/api/copilotkit",
})

export const POST = handle(endpoint)
```

现在，前端可以通过任意 AG-UI 客户端选择 `assistant` Agent。CopilotKit React 应用在其 `CopilotKit` provider 上使用 `runtimeUrl="/api/copilotkit"` 和 `agent="assistant"`。

## 运行与并发 {#runs-and-concurrency}

不同的线程会在一个共享的 Agent 实例上并发运行；对同一用户和线程的第二次运行会被拒绝并返回 `THREAD_BUSY`。ADK 会在每次运行后关闭每个工具集，因此对于共享可关闭工具集（或保留每次运行状态）的根，请通过工厂为每次运行提供独立实例（`agent: () => new Workflow(...)`），或者传入 `runner:` 以提供一个完全配置好的 Runner。客户端断开连接后的失败会发送给 `logger`（默认为 `console`）。

## 支持的集成行为 {#supported-integration-behavior}

* 流式助手消息和生命周期事件
* 后端和前端工具调用
* AG-UI 状态快照和 RFC 6902 状态增量
* ADK 的输入、确认和凭证请求作为可恢复的中断。在运行时自行抛出确认的工具还必须让 `checkRequireConfirmation` 返回 `true`（或在 `FunctionTool` 上声明 `requireConfirmation`），因为 ADK 2.x 会将批准绑定到它所指定的工具。
* 具有稳定消息 ID 的恢复消息历史
* ADK 报告时的提供方/模型 token 用量
* 将裸 ADK `Workflow` 作为 `Runner` 根（其工作流节点会作为子代理上报，其前端工具会被发现）
* 用于 ADK 多 Agent 树的 AG-UI 子代理协议（见下文）

该集成仅限服务端。绝不要从浏览器组件中导入 `@ag-ui/adk-js` 或 `@google/adk`。有关工具、共享状态、生成式 UI 和中断，请参见[在线 Dojo 示例](https://dojo.ag-ui.com/adk-js/feature/agentic_chat?openCopilot=true)。

## 子代理 {#sub-agents}

`subagents: "steps"` 会在 ADK 子代理工作周围发出 `STEP_STARTED` / `STEP_FINISHED`（`agent:<name>`）和 `CUSTOM` `MultiAgentHandoff` 事件——对所有客户端都安全，也是 Dojo 多 Agent 页面所读取的内容。`subagents: "attributed"` 增加了 AG-UI 子代理协议（`SUBAGENT_STARTED/FINISHED/ERROR`、事件/消息/中断上的 `subagentRunId`、恢复时在同一 id 下继续被挂起的子代理）；消费方客户端需要 `@ag-ui/client` 1.x，因为旧客户端会在任何应用代码运行之前拒绝这些事件类型。默认值为 `off`。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/integrations/google-adk-js)
