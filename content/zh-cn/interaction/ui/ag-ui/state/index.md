---
title: "AG-UI 状态"
linkTitle: "状态"
weight: 50
date: 2026-12-01
description: >
  共享状态的快照与增量、JSON Patch，以及事件流的序列化与压缩
---

> 资料来源：[State](https://docs.ag-ui.com/concepts/state)、[Serialization](https://docs.ag-ui.com/concepts/serialization)，2026-12 查阅。

## 共享状态是什么

除了消息，Agent 与前端还可以共享一个任意结构的 JSON 对象（`State = any`）。典型用法：

- Agent 把工作进度、中间结果写进状态，前端实时渲染（例如一份正在被 Agent 编辑的行程单）
- 前端把用户在界面上的修改写进状态，下一次运行通过 `RunAgentInput.state` 送回 Agent

这就是"读写共享状态"：Agent 和用户在同一份数据上协作，而不只是聊天。

## 快照与增量

```typescript
interface StateSnapshotEvent { type: EventType.STATE_SNAPSHOT; snapshot: any }
interface StateDeltaEvent    { type: EventType.STATE_DELTA;    delta: JsonPatchOperation[] }
```

| | STATE_SNAPSHOT | STATE_DELTA |
|---|---|---|
| 内容 | 完整状态 | RFC 6902 JSON Patch 操作数组 |
| 前端处理 | **整体替换**现有状态 | 按顺序应用 |
| 适用 | 运行开始、断线重连、大的变更、建立新基线 | 频繁的小改动、大对象的局部更新 |

## JSON Patch（RFC 6902）

```typescript
interface JsonPatchOperation {
  op: "add" | "remove" | "replace" | "move" | "copy" | "test"
  path: string     // JSON Pointer（RFC 6901），如 "/user/preferences"
  value?: any
  from?: string    // move / copy 的来源
}
```

例子：

```json
[
  { "op": "add",     "path": "/user/preferences", "value": { "theme": "dark" } },
  { "op": "replace", "path": "/progress", "value": 0.6 },
  { "op": "move",    "path": "/completed_items/-", "from": "/pending_items/0" }
]
```

参考实现用 `fast-json-patch` 应用补丁；应用失败时记录错误并忽略本次更新。前端发现状态不一致时，可以请求一个新的快照。

最佳实践：快照少用、增量多用；做好冲突处理和错误恢复；**不要把敏感数据放进状态**。

## 序列化与压缩

事件流可以被持久化，用于：

- 刷新页面或断线后**重新挂载**到一个运行
- 基于历史运行**分支**（`parentRunId` 形成 git 式的追加谱系）
- **压缩**长历史

SDK 提供 `compactEvents(events): BaseEvent[]`，规则：

- 把 `TEXT_MESSAGE_*` 合并成完整消息
- 拼接 `REASONING_MESSAGE_CONTENT`
- 把工具调用的 Start / Args / End 合并
- 把连续的 `STATE_DELTA` 合并成一个最终的 `STATE_SNAPSHOT`
- 去掉 `RUN_STARTED.input.messages` 中已在历史里出现的消息

`metadata` 在压缩时按"后写覆盖"合并。使用 Protobuf 传输时 `metadata` 是 `google.protobuf.Struct`，超过 2^53 的整数会丢精度，因此官方建议归档存储用 JSON。
