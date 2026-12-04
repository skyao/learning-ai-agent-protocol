---
title: "A2A 扩展"
linkTitle: "扩展"
weight: 80
date: 2026-12-04
description: >
  在不改核心规范的前提下给 A2A 加能力：声明、激活、能扩展什么、不能扩展什么
---

## 为什么要扩展

核心规范只管通用的部分：任务、消息、产物、发现。具体领域需要更多东西，比如引用来源、地理位置、支付授权、追踪信息。扩展让 Agent 可以声明额外能力，同时不影响不认识这个扩展的客户端。

AP2（Agent Payments Protocol）就是一个实际例子：它作为 A2A 的扩展，在消息里携带支付授权凭证（mandate）。

## 一个扩展由什么组成

- **一个 URI**：全局唯一的标识，**URI 里应该带版本号**，如 `https://example.com/extensions/geolocation/v1`。有破坏性变更必须换一个新 URI
- **一份扩展规范**：格式不限，至少说明 URI、`params` 的结构、新增的数据结构、新增的流程或方法、依赖哪些其他扩展

官方扩展用 `https://a2a-protocol.org/extensions/` 前缀，放在 `a2aproject` 组织下以 `ext-` 开头的仓库里（实验性的用 `experimental-ext-`）。这些 URI 只是标识符，不保证能用 HTTP 访问。

## 声明：在 Agent Card 里

```json
"capabilities": {
  "extensions": [
    {"uri": "https://standards.org/extensions/citations/v1",
     "description": "引用格式化和来源核验",
     "required": false},
    {"uri": "https://example.com/extensions/geolocation/v1",
     "description": "基于位置的搜索",
     "required": false,
     "params": {"maxRadiusKm": 50}}
  ]
}
```

| 字段 | 说明 |
|---|---|
| `uri` | 扩展的标识 |
| `description` | 说明 |
| `required` | 为 `true` 时，客户端**必须**启用这个扩展，否则请求被拒绝（`ExtensionSupportRequiredError`）。只提供数据、不影响请求的扩展不应该标为必需 |
| `params` | 扩展自己的配置参数 |

## 激活：在请求里

扩展**默认不激活**，不认识扩展的客户端得到的就是基础体验。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 远程 Agent
    C->>S: 1. 读 Agent Card，看支持哪些扩展
    C->>S: 2. 请求头 A2A-Extensions: <要启用的 URI 列表>
    Note over S: 3. 识别自己支持的，激活；不支持的忽略
    S-->>C: 4. 响应头 A2A-Extensions: <实际激活的 URI 列表>
```

扩展的数据一般放在 `metadata` 里，**以扩展 URI 作为键**；消息或产物用 `extensions` 字段声明自己用到了哪些扩展：

```json
{
  "role": "ROLE_USER",
  "parts": [{"text": "找找附近的餐厅"}],
  "extensions": ["https://example.com/extensions/geolocation/v1"],
  "metadata": {
    "https://example.com/extensions/geolocation/v1": {
      "latitude": 37.7749, "longitude": -122.4194, "accuracy": 10.0
    }
  }
}
```

版本：客户端请求了 Agent 不支持的扩展版本时，Agent 应该忽略它继续处理；但如果这个扩展是 `required`，必须报错，而且**不能自动退回旧版本**。

## 能扩展什么

| 类型 | 做什么 | 例子 |
|---|---|---|
| 纯数据扩展 | 在 Agent Card 里增加结构化信息，不影响请求和响应 | 声明 GDPR 合规信息 |
| Profile 扩展 | 给核心消息加约束和状态语义 | 要求所有消息都用某个 schema 的数据 Part；在 `WORKING` 下用 metadata 定义"正在生成图片"子状态 |
| 方法扩展（扩展技能） | 增加新的 RPC 方法 | 一个 `task-history` 扩展增加搜索任务的方法 |
| 状态机扩展 | 增加新的状态或转移 | （官方文档列出，但和下面的限制有张力，见说明） |

扩展点：Message（附加强类型上下文）、Artifact（附加元数据，如引用来源）、Agent Card、新方法。

## 不能扩展什么

为了不破坏核心类型的校验，扩展**不能**：

- **改核心数据结构的定义**：不能加字段、不能删必填字段。自定义内容放进 `metadata`
- **给枚举加新值**：用已有的枚举值，把额外语义放进 `metadata`

所以"状态机扩展"实际上只能通过 metadata 在现有状态上叠加子状态，不能真的给 `TaskState` 加值。

## 官方示例扩展

`a2a-samples` 仓库里的几个例子：

| 扩展 | 说明 |
|---|---|
| Secure Passport | 携带可信的上下文信息，用于个性化 |
| Timestamp | 最简单的例子：给 Message 和 Artifact 的 metadata 加时间戳 |
| Traceability | 追踪 |
| Agent Gateway Protocol（AGP） | 路由层扩展，按声明的能力路由意图 |

## 和 MCP、AG-UI 的扩展方式对照

| | A2A | MCP | AG-UI |
|---|---|---|---|
| 标识 | URI（带版本） | 有正式的扩展协商机制，见 [MCP](../../mcp/) | 没有正式机制，用 `CUSTOM` 事件 |
| 协商 | Agent Card 声明 + `A2A-Extensions` 头 | 随能力一起协商 | 前后端自行约定 |
| 数据放哪 | `metadata`，键为 URI | 扩展自定义 | `CUSTOM` 事件的 `value` |
