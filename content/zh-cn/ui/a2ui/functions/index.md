---
title: "A2UI 函数与校验"
linkTitle: "函数与校验"
weight: 50
date: 2026-12-04
description: >
  客户端函数、v1.0 的双向函数调用、函数路由规则与 @checks 校验
---

> 资料来源：[A2UI v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)、[Catalogs](https://a2ui.org/concepts/catalogs/)，2026-12-04 用 [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) 仓库的规范源文件（2026-12-04 的 main 分支）核对。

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
| `requiresUserActivation` | 是否需要用户手势触发，如 `openUrl`；默认 `false`。为 `true` 时 `allowedCallers` 只能是 `rendererOnly`，Agent 不能远程调用 |

## 函数在哪里执行

```mermaid
flowchart TD
    C["遇到函数调用 @call"] --> Q0{"能确定所属目录吗？<br/>调用上的 catalogId，否则 surface 默认目录"}
    Q0 -- 否 --> E0["目录错误，不转给 Agent"]
    Q0 -- 是 --> Q1{"以 @ 开头的系统函数？<br/>如 @index"}
    Q1 -- 是 --> L1["渲染器本地执行，绝不转给 Agent"]
    Q1 -- 否 --> Q2{"渲染器在该目录里实现了这个函数？"}
    Q2 -- 是 --> L2["检查 allowedCallers、requiresUserActivation 后本地执行"]
    Q2 -- 否 --> L3["通过 callAgentFunction 交给 Agent 执行<br/>（目录没声明的，或只声明没实现的）"]
```

- Agent 不认识这个函数或参数校验失败，必须回一个带 `error` 的 `agentFunctionResponse`，错误码 `UNKNOWN_FUNCTION` 或 `INVALID_FUNCTION_CALL`
- 数据绑定和校验这类**响应式**求值，同一个 surface 上相同的调用（目录、函数名、参数都相同）可以共用一次请求、复用结果；**动作**这类命令式调用每次都必须发新的 `callAgentFunction`
- 拒绝未知函数的严格渲染器，要让调用能转给 Agent，必须在目录里声明这些 Agent 端函数（只声明不实现）

## 远程函数在界面里的求值

函数调用可以出现在三个地方：动态属性值、校验规则、动作。写法完全一样，渲染器按上面的规则决定本地执行还是转给 Agent。

**异步和等待**：依赖远程（或异步）函数时，渲染器发出调用后进入等待状态，受影响的绑定显示加载中或保留原值，收到 `agentFunctionResponse` 后再更新。

**失败处理**（Agent 返回错误、本地出错、超时、传输出错）：

| 用在哪里 | 失败后 |
|---|---|
| 动态属性值 | 绑定解析为 `null`（v1.0 没有声明默认值的机制），渲染器报 `EXPRESSION_ERROR` |
| 校验规则 | 视为 `{valid: false, severity: "error"}`，消息用规则的 `message`，没有就用错误信息 |
| 动作 | 中止该动作剩下的步骤，不再发出后续事件，报 `EXPRESSION_ERROR` |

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
- 条件求值为 `ValidationResult` 且 `valid: false` 时，规则的 `message` 作为后备，`severity` 默认 `error`
- 按钮的校验不通过时，按钮被禁用

### 布尔值和校验结果的互转

`required`、`email`、`regex`、`length`、`numeric` 返回 `ValidationResult`，`and`、`or`、`not` 接收布尔值。为了能组合，规范定义了转换：

| 解析出的值 | 当作布尔值时 |
|---|---|
| 布尔 | 原样 |
| `ValidationResult` | 取 `valid` |
| 字符串 `"true"` / `"false"`（不分大小写） | `true` / `false` |
| 其他字符串，包括 `""` | `false` |

数字、`null`、对象、数组也有各自的转换规则，见规范 "DynamicBoolean and CheckRule Coercion" 一节。

校验在客户端本地完成，不需要往返 Agent。
