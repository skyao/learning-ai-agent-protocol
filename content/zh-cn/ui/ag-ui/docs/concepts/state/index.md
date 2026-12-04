---
title: "状态管理"
linkTitle: "状态管理"
weight: 70
date: 2026-12-02
description: >
  理解 AG-UI 中 Agent 与前端之间的状态同步。
---

状态管理是 AG-UI 协议的核心特性，支持 Agent 与前端应用之间的实时同步。通过提供高效的共享和更新状态的机制，AG-UI 为 AI Agent 与人类用户无缝协作的体验奠定了基础。

## 共享状态架构 {#shared-state-architecture}

在 AG-UI 中，状态是一个结构化数据对象，它：

1. 在与 Agent 的多次交互中持久存在
2. 可被 Agent 和前端共同访问
3. 随交互推进实时更新
4. 为双方的决策提供上下文

这种共享状态架构建立了双向通信通道，其中：

* Agent 可以访问应用的当前状态，从而做出明智的决策
* 前端可以观察并响应 Agent 内部状态的变化
* 双方都可以修改状态，形成协作式工作流

## 状态同步方法 {#state-synchronization-methods}

AG-UI 提供两种互补的状态同步方法：

### 状态快照 {#state-snapshots}

`STATE_SNAPSHOT` 事件投递 Agent 当前状态的完整表示：

```typescript
interface StateSnapshotEvent {
  type: EventType.STATE_SNAPSHOT
  snapshot: any // Complete state object
}
```

快照通常用于：

* 交互开始时建立初始状态
* 连接中断后确保同步
* 发生需要完全刷新的重大状态变化时
* 为后续增量更新建立新的基线

当前端收到 `STATE_SNAPSHOT` 事件时，应以快照的内容完全替换其现有的状态模型。

### 状态增量 {#state-deltas}

`STATE_DELTA` 事件使用 JSON Patch 格式（RFC 6902）投递状态的增量更新：

```typescript
interface StateDeltaEvent {
  type: EventType.STATE_DELTA
  delta: JsonPatchOperation[] // Array of JSON Patch operations
}
```

增量在带宽上更高效，只发送发生变化的内容，而不是整个状态。这种方式对以下场景尤其有价值：

* 流式交互中的频繁小更新
* 大部分属性保持不变的大型状态对象
* 以完整快照发送会效率低下的高频更新

## JSON Patch 格式 {#json-patch-format}

AG-UI 使用 JSON Patch 格式（RFC 6902）表示状态增量，该格式定义了表达 JSON 文档变化的标准方式：

```typescript
interface JsonPatchOperation {
  op: "add" | "remove" | "replace" | "move" | "copy" | "test"
  path: string // JSON Pointer (RFC 6901) to the target location
  value?: any // The value to apply (for add, replace)
  from?: string // Source path (for move, copy)
}
```

常见操作包括：

1. **add**：向对象或数组添加一个值

   ```json
   { "op": "add", "path": "/user/preferences", "value": { "theme": "dark" } }
   ```

2. **replace**：替换一个值

   ```json
   { "op": "replace", "path": "/conversation_state", "value": "paused" }
   ```

3. **remove**：移除一个值

   ```json
   { "op": "remove", "path": "/temporary_data" }
   ```

4. **move**：将一个值从一个位置移动到另一个位置
   ```json
   { "op": "move", "path": "/completed_items", "from": "/pending_items/0" }
   ```

前端应按顺序应用这些补丁，以保持准确的状态表示。如果应用补丁后检测到不一致，前端可以请求新的 `STATE_SNAPSHOT`。

## AG-UI 中的状态处理 {#state-processing-in-ag-ui}

在 AG-UI 的实现中，状态增量通过 `fast-json-patch` 库应用：

```typescript
case EventType.STATE_DELTA: {
  const { delta } = event as StateDeltaEvent;

  try {
    // Apply the JSON Patch operations to the current state without mutating the original
    const result = applyPatch(state, delta, true, false);
    state = result.newDocument;
    return emitUpdate({ state });
  } catch (error: unknown) {
    console.warn(
      `Failed to apply state patch:\n` +
      `Current state: ${JSON.stringify(state, null, 2)}\n` +
      `Patch operations: ${JSON.stringify(delta, null, 2)}\n` +
      `Error: ${errorMessage}`
    );
    return emitNoUpdate();
  }
}
```

该实现确保：

* 补丁以原子方式应用（全部成功或全部不应用）
* 应用过程中不修改原始状态
* 错误被捕获并优雅处理

## 人类参与的协作 {#human-in-the-loop-collaboration}

共享状态系统是 AG-UI 中人类参与（human-in-the-loop）工作流的基础。它支持：

1. **实时可见性**：用户可以观察 Agent 的思考过程和当前状态
2. **上下文感知**：Agent 可以访问用户操作、偏好和应用状态
3. **协作决策**：人类和 AI 都可以对演进中的状态做出贡献
4. **反馈循环**：人类可以通过修改状态属性来纠正或引导 Agent

例如，Agent 可能用一个提议更新其状态：

```json
{
  "proposal": {
    "action": "send_email",
    "recipient": "client@example.com",
    "content": "Draft email content..."
  }
}
```

前端可以将此提议展示给用户，用户可以在执行前批准、拒绝或修改它。

## CopilotKit 实现 {#copilotkit-implementation}

[CopilotKit](https://docs.copilotkit.ai) 是一个广受欢迎的 AI 助手构建框架，它通过“共享状态”特性利用 AG-UI 的状态管理系统。该实现支持 Agent（尤其是 LangGraph Agent）与前端应用之间的双向状态同步。

CopilotKit 的共享状态系统通过以下方式实现：

```jsx
// In the frontend React application
const { state: agentState, setState: setAgentState } = useCoAgent({
  name: "agent",
  initialState: { someProperty: "initialValue" },
})
```

这个 hook 与 Agent 的状态建立实时连接，从而支持：

1. 在前端读取 Agent 的当前状态
2. 从前端更新 Agent 的状态
3. 基于 Agent 的状态渲染 UI 组件

在后端，LangGraph Agent 可以这样发出状态更新：

```python
# In the LangGraph agent
async def tool_node(self, state: ResearchState, config: RunnableConfig):
    # Update state with new information
    tool_state = {
        "title": new_state.get("title", ""),
        "outline": new_state.get("outline", {}),
        "sections": new_state.get("sections", []),
        # Other state properties...
    }

    # Emit updated state to frontend
    await copilotkit_emit_state(config, tool_state)

    return tool_state
```

这些状态更新通过 AG-UI 的状态快照和增量机制传输，在 Agent 与前端之间形成无缝的共享上下文。

## 最佳实践 {#best-practices}

在 AG-UI 中实现状态管理时：

1. **合理使用快照**：仅在需要建立基线时才发送完整快照。
2. **增量变化优先使用增量**：小型状态更新应使用增量以尽量减少数据传输。
3. **审慎设计状态结构**：设计支持部分更新的状态对象，尽量减少补丁的复杂度。
4. **处理状态冲突**：实现解决 Agent 与前端更新冲突的策略。
5. **包含错误恢复**：提供在检测到不一致时重新同步状态的机制。
6. **考虑安全影响**：避免在共享状态中存储敏感信息。

## 结论 {#conclusion}

AG-UI 的状态管理系统为构建人类与 AI Agent 协同工作的协作式应用提供了强大的基础。通过快照和 JSON Patch 增量在前端与后端之间高效同步状态，AG-UI 支持复杂的人类参与工作流，将人类的直觉与 AI 的能力结合起来。

CopilotKit 等框架中的实现表明，这种共享状态方式可以创造出比完全自主系统或传统用户界面更有效的协作体验。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/concepts/state)
