---
title: "A2UI 函数与校验"
linkTitle: "函数与校验"
weight: 50
date: 2026-12-01
description: >
  客户端函数、v1.0 的双向函数调用、函数路由规则与 @checks 校验
---

> 资料来源：[A2UI v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)、[Catalogs](https://a2ui.org/concepts/catalogs/)，2026-12 查阅。
>
> 规范中函数与校验部分的资料，抓取时有一部分只拿到摘要，细节以规范原文为准。

## 函数调用的写法

属性值除了字面值和 `@path` 绑定，还可以是函数调用：

```json
{ "@call": "formatCurrency", "args": { "value": { "@path": "/order/total" }, "currency": "CNY" } }
```

> 参数名为示意，以 catalog 中的函数定义为准。

字段：`@call`（函数名）、`args`、`catalogId`（可选，指定函数来自哪个目录）。

## 函数的元数据

catalog 中每个函数声明：

| 字段 | 说明 |
|---|---|
| `returnType` | `string` `number` `boolean` `array` `object` `validationResult` `any` `void` |
| `allowedCallers` | `rendererOnly`（默认）、`agentOnly`、`rendererOrAgent` |
| `requiresUserActivation` | 是否需要用户手势触发，如 `openUrl` |

## 函数在哪里执行

```mermaid
flowchart TD
    C["遇到函数调用 @call"] --> Q1{"以 @ 开头的系统函数？<br/>如 @index"}
    Q1 -- 是 --> L1["渲染器本地执行"]
    Q1 -- 否 --> Q2{"渲染器实现了该函数？"}
    Q2 -- 是 --> L2["渲染器本地执行"]
    Q2 -- 否 --> L3["通过 callAgentFunction 交给 Agent 执行"]
```

## 双向函数调用（v1.0 新增）

v0.9 中函数只能在渲染器上运行。v1.0 增加了两个方向的远程调用，都用 `functionCallId` 配对请求和响应：

| 方向 | 请求 | 响应 |
|---|---|---|
| Agent 调渲染器 | `callRendererFunction` | `rendererFunctionResponse` |
| 渲染器调 Agent | `callAgentFunction` | `agentFunctionResponse` |

`callRendererFunction` 的字段：

| 字段 | 说明 |
|---|---|
| `functionCallId` | 必填，渲染器必须原样带回 |
| `surfaceId` | 可选，提供数据上下文；省略时在空的 `{}` 数据模型上执行 |
| `callFunction` | 必填：`@call`、`catalogId`（必填）、`args` |

- 只有 `allowedCallers` 为 `agentOnly` 或 `rendererOrAgent` 的函数可以被 Agent 调用
- 渲染器**必须**回复 `rendererFunctionResponse`，`void` 函数也要回
- 响应带 `value` 或 `error`（`code` + `message`），例如获取屏幕尺寸：`{"functionCallId": "...", "value": [1920, 1080]}`

用途举例：Agent 需要知道设备信息、调用客户端能力；渲染器需要 Agent 计算一个只有服务端能算的值。

## 校验：@checks

可校验的组件（如输入框、按钮）可以带 `@checks`：

```json
{
  "id": "email_input",
  "component": "TextField",
  "@checks": [
    { "condition": { "@call": "email", "args": { "value": { "@path": "/form/email" } } },
      "message": "请输入有效的邮箱地址" }
  ]
}
```

> 上例为示意，`TextField` 的其他属性省略。

- 每条规则是 `{ condition, message? }`
- 结果是 `ValidationResult`：`valid`（必填）、`code`、`message`、`severity`（`error` / `warning` / `info`，默认 `error`）
- 条件为真 → `{valid: true}`；条件为假 → `valid: false`，带上 message
- 按钮的校验不通过时，按钮被禁用

校验在客户端本地完成，不需要往返 Agent。
