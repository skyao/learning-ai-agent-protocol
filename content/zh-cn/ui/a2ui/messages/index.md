---
title: "A2UI 消息"
linkTitle: "消息"
weight: 20
date: 2026-12-04
description: >
  A2UI v1.0 的消息信封、Agent → 渲染器的 6 种消息和渲染器 → Agent 的 4 种消息
---

> 资料来源：[A2UI v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)（Status: Current，Last Updated 2026-06-08），2026-12-04 用 [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) 仓库的规范源文件（2026-12-04 的 main 分支）核对。

## 信封

每条消息是一个 JSON 对象，带 `"version": "1.0"`，并且**恰好包含一个**消息键：

```json
{ "version": "1.0", "createSurface": { "surfaceId": "booking", "catalogId": "..." } }
```

v1.0 把方向命名为 `agent_to_renderer` 和 `renderer_to_agent`（v0.9 叫 server_to_client / client_to_server）。

## 一次交互的全貌

```mermaid
sequenceDiagram
    participant A as Agent
    participant R as 渲染器（客户端）
    actor U as 用户
    A->>R: createSurface（surfaceId=booking, components, dataModel）
    R->>U: 渲染表单
    A->>R: updateComponents（补充 / 修改组件）
    A->>R: updateDataModel（path=/restaurant, value=...）
    U->>R: 输入人数、时间（只改本地数据模型，不发给 Agent）
    U->>R: 点击"确认预订"
    R->>A: action（name=confirm_booking, context 中带已解析的绑定值）
    A->>R: updateComponents（显示预订结果）
    A->>R: deleteSurface（会话结束时）
```

## Agent → 渲染器

| 消息 | 作用 |
|---|---|
| `createSurface` | 创建一个 surface（一块独立的界面），之后才能更新它 |
| `updateComponents` | 添加或更新组件 |
| `updateDataModel` | 修改数据模型的某个路径 |
| `deleteSurface` | 删除 surface 及其组件和数据 |
| `callRendererFunction` | 调用渲染器注册的函数（v1.0 新增） |
| `agentFunctionResponse` | 回应渲染器发起的 `callAgentFunction`（v1.0 新增） |

### createSurface

| 字段 | 类型 | 说明 |
|---|---|---|
| `surfaceId` | string，必填 | 在一个渲染器会话内全局唯一；没删除就用同一个 ID 再创建是错误 |
| `catalogId` | string，可选 | 该 surface 的默认目录，习惯上是 URI，不要求真能访问 |
| `sendDataModel` | boolean，默认 false | 为 true 时，渲染器给 Agent 发消息时会在 metadata 里附上完整数据模型 |
| `components` | array，可选 | 初始组件（v1.0 起可以在创建时一起带上） |
| `dataModel` | object，可选 | 初始数据；与 `components` 同时存在时先应用数据 |
| `metadata` | object，可选 | 可带 `extensions` |

`createSurface` 会隐式创建一个 `Surface` 容器，它的子节点固定是 `"root"`，因此组件列表里必须有一个 `id` 为 `root` 的组件，界面才会挂载。

### updateComponents

| 字段 | 说明 |
|---|---|
| `surfaceId` | 必填，surface 必须已存在 |
| `components` | 必填，扁平组件列表，组件之间用 ID 引用（邻接表）；引用了还没到的组件时显示占位，实现渐进渲染 |

### updateDataModel

| 字段 | 说明 |
|---|---|
| `surfaceId` | 必填 |
| `path` | 可选，JSON Pointer，默认 `/`（替换整个数据模型） |
| `value` | 必填，替换该路径的值；路径不存在则创建（upsert）；值为 `null` 表示删除该键 |

### deleteSurface

只有 `surfaceId`，删除 surface 及其组件和数据。

### callRendererFunction / agentFunctionResponse

见 [函数与校验](../functions/)。

## 渲染器 → Agent

| 消息 | 作用 |
|---|---|
| `action` | 用户触发了动作（按钮点击、表单提交） |
| `callAgentFunction` | 渲染器调用 Agent 端的函数 |
| `rendererFunctionResponse` | 回应 Agent 的 `callRendererFunction` |
| `error` | 报告错误 |

### action

| 字段 | 说明 |
|---|---|
| `name` | 必填，动作名 |
| `surfaceId` | 必填 |
| `sourceComponentId` | 必填，触发动作的组件 |
| `timestamp` | 必填，ISO 8601 |
| `context` | 必填，绑定已解析成具体值的上下文 |
| `userMessage` | 可选，v1.0 新增 |
| `metadata` | 可选 |

示例（字段结构来自官方示例，取值为示意）：

```json
{
  "version": "1.0",
  "action": {
    "name": "confirm_booking",
    "surfaceId": "booking",
    "sourceComponentId": "submit_btn",
    "timestamp": "2026-11-20T10:00:00Z",
    "context": { "partySize": 4, "time": "19:00" }
  }
}
```

### error

| 字段 | 说明 |
|---|---|
| `code` | 必填，如 `VALIDATION_FAILED`、`UNALLOWED_PARENT`、`UNALLOWED_CHILD`、`INTEGRITY_ERROR`、`INVALID_FUNCTION_CALL`、`EXPRESSION_ERROR`、`EXECUTION_ERROR` |
| `message` | 必填 |
| `surfaceId` / `functionCallId` | 可选，二者互斥 |

## 同步数据模型

`sendDataModel: true` 时，渲染器在发往 Agent 的消息（如 `action`）的传输层 metadata 中附上该 surface 的**完整**数据模型，并且只发给创建该 surface 的 Agent。这样 Agent 能看到用户在表单里编辑后的全部数据，而不只是 `action.context`。
