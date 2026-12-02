---
title: "生成式用户界面"
linkTitle: "生成式 UI"
weight: 20
date: 2026-12-02
description: >
  无需自定义工具渲染器的 AI 生成界面。
---

> 无需自定义工具渲染器的 AI 生成界面

## 摘要

### 问题陈述

目前，为 Agent 交互创建自定义用户界面需要程序员定义特定的工具渲染器。这限制了 Agent 驱动应用的灵活性和适应性。

### 动机

本草案描述了一项 AG-UI 扩展，用于解决**生成式用户界面**问题——即由人工智能直接生成、无需程序员定义自定义工具渲染器的界面。其核心思想是利用我们向 Agent 发送客户端工具的能力，从而在 AG-UI 支持的所有 Agent 框架中启用这一能力。

## 状态

* **状态**：草案
* **作者**：Markus Ecker ([mail@mme.xyz](mailto:mail@mme.xyz))

## 挑战与限制

### 工具描述长度

OpenAI 对工具描述强制限制为 1024 个字符。Gemini 和 Anthropic 则没有此类限制。

### 参数 JSON Schema 约束

类、嵌套、`$ref` 和 `oneOf` 在各 LLM 提供商之间并未得到可靠支持。

### 上下文窗口考量

将庞大的 UI 描述语言注入 Agent 可能会降低其性能。专门用于 UI 生成的 Agent 比同时承担 UI 生成与其他任务的 Agent 表现更好。

## 详细规范

### 两步生成流程

```mermaid
flowchart TD
    A[Agent needs UI] --> B["Step 1: <b>What?</b> <br/> Agent calls generateUserInterface <br/>(description, data, output)"]
    B --> C["Step 2: <b>How?</b> <br/> Secondary generator builds actual UI <br/>(JSON Schema, React, etc.)"]
    C --> D[Rendered UI shown to user]
    D --> E[Validated user input returned to Agent]
```

### 第 1 步：要生成什么？

向 Agent 注入一个轻量级工具：

**工具定义：**

* **名称：** `generateUserInterface`
* **参数：**
  * **description**：UI 的高层描述（例如，*“用于输入用户地址的表单”*）
  * **data**：为生成的 UI 预填充的任意数据
  * **output**：Agent 期望用户回传的数据的描述或模式（字段、必填/可选、类型、约束）

**示例工具调用：**

```json
{
  "tool": "generateUserInterface",
  "arguments": {
    "description": "A form that collects a user's shipping address.",
    "data": {
      "firstName": "Ada",
      "lastName": "Lovelace",
      "city": "London"
    },
    "output": {
      "type": "object",
      "required": [
        "firstName",
        "lastName",
        "street",
        "city",
        "postalCode",
        "country"
      ],
      "properties": {
        "firstName": { "type": "string", "title": "First Name" },
        "lastName": { "type": "string", "title": "Last Name" },
        "street": { "type": "string", "title": "Street Address" },
        "city": { "type": "string", "title": "City" },
        "postalCode": { "type": "string", "title": "Postal Code" },
        "country": {
          "type": "string",
          "title": "Country",
          "enum": ["GB", "US", "DE", "AT"]
        }
      }
    }
  }
}
```

### 第 2 步：如何生成？

将 UI 生成委托给次级 LLM 或 Agent：

* CopilotKit 用户保持控制权：可以制作自己的生成器、添加自定义库、附加额外提示词等。
* 在工具调用时，次级模型消费 `description`、`data` 和 `output` 来生成用户界面
* 该模型仅专注于 UI 生成，从而确保最高的保真度和一致性
* 生成方式可以按需替换（例如 JSON、HTML 或其他可渲染格式）
* UI 格式描述不受结构或长度约束，允许任意复杂的规范

## 实现示例

### 示例输出：UISchemaGenerator

```json
{
  "jsonSchema": {
    "title": "Shipping Address",
    "type": "object",
    "required": [
      "firstName",
      "lastName",
      "street",
      "city",
      "postalCode",
      "country"
    ],
    "properties": {
      "firstName": { "type": "string", "title": "First name" },
      "lastName": { "type": "string", "title": "Last name" },
      "street": { "type": "string", "title": "Street address" },
      "city": { "type": "string", "title": "City" },
      "postalCode": { "type": "string", "title": "Postal code" },
      "country": {
        "type": "string",
        "title": "Country",
        "enum": ["GB", "US", "DE", "AT"]
      }
    }
  },
  "uiSchema": {
    "type": "VerticalLayout",
    "elements": [
      {
        "type": "Group",
        "label": "Personal Information",
        "elements": [
          { "type": "Control", "scope": "#/properties/firstName" },
          { "type": "Control", "scope": "#/properties/lastName" }
        ]
      },
      {
        "type": "Group",
        "label": "Address",
        "elements": [
          { "type": "Control", "scope": "#/properties/street" },
          { "type": "Control", "scope": "#/properties/city" },
          { "type": "Control", "scope": "#/properties/postalCode" },
          { "type": "Control", "scope": "#/properties/country" }
        ]
      }
    ]
  },
  "initialData": {
    "firstName": "Ada",
    "lastName": "Lovelace",
    "city": "London",
    "country": "GB"
  }
}
```

### 示例输出：ReactFormHookGenerator

```tsx
import React from "react"
import { useForm } from "react-hook-form"
import { z } from "zod"
import { zodResolver } from "@hookform/resolvers/zod"

// ----- Schema (contract) -----
const AddressSchema = z.object({
  firstName: z.string().min(1, "Required"),
  lastName: z.string().min(1, "Required"),
  street: z.string().min(1, "Required"),
  city: z.string().min(1, "Required"),
  postalCode: z.string().regex(/^[A-Za-z0-9\\-\\s]{3,10}$/, "3–10 chars"),
  country: z.enum(["GB", "US", "DE", "AT", "FR", "IT", "ES"]),
})
export type Address = z.infer<typeof AddressSchema>

type Props = {
  initialData?: Partial<Address>
  meta?: { title?: string; submitLabel?: string }
  respond: (data: Address) => void // <-- called on successful submit
}

const COUNTRIES: Address["country"][] = [
  "GB",
  "US",
  "DE",
  "AT",
  "FR",
  "IT",
  "ES",
]

export default function AddressForm({ initialData, meta, respond }: Props) {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<Address>({
    resolver: zodResolver(AddressSchema),
    defaultValues: {
      firstName: "",
      lastName: "",
      street: "",
      city: "",
      postalCode: "",
      country: "GB",
      ...initialData,
    },
  })

  const onSubmit = (data: Address) => {
    // Guaranteed to match AddressSchema
    respond(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {meta?.title && <h2>{meta.title}</h2>}

      {/* Section: Personal Information */}
      <fieldset>
        <legend>Personal Information</legend>

        <div>
          <label>First name</label>
          <input {...register("firstName")} placeholder="Ada" autoFocus />
          {errors.firstName && <small>{errors.firstName.message}</small>}
        </div>

        <div>
          <label>Last name</label>
          <input {...register("lastName")} placeholder="Lovelace" />
          {errors.lastName && <small>{errors.lastName.message}</small>}
        </div>
      </fieldset>

      {/* Section: Address */}
      <fieldset>
        <legend>Address</legend>

        <div>
          <label>Street address</label>
          <input {...register("street")} />
          {errors.street && <small>{errors.street.message}</small>}
        </div>

        <div>
          <label>City</label>
          <input {...register("city")} />
          {errors.city && <small>{errors.city.message}</small>}
        </div>

        <div>
          <label>Postal code</label>
          <input {...register("postalCode")} />
          {errors.postalCode && <small>{errors.postalCode.message}</small>}
        </div>

        <div>
          <label>Country</label>
          <select {...register("country")}>
            {COUNTRIES.map((c) => (
              <option key={c} value={c}>
                {c}
              </option>
            ))}
          </select>
          {errors.country && <small>{errors.country.message}</small>}
        </div>
      </fieldset>

      <div>
        <button type="submit">{meta?.submitLabel ?? "Submit"}</button>
      </div>
    </form>
  )
}
```

## 实现考量

### 客户端 SDK 变更

TypeScript SDK 新增内容：

* 新的 `generateUserInterface` 工具类型
* 用于可插拔生成器的 UI 生成器注册表
* 生成 UI 模式的验证层
* 用户提交数据的响应处理器

Python SDK 新增内容：

* 对 UI 生成工具调用的支持
* 模式验证工具
* UI 定义的序列化

### 集成影响

* 所有 AG-UI 集成都无需修改即可利用此能力
* 框架发出标准工具调用；客户端处理 UI 生成
* 与现有基于工具的 UI 方案向后兼容

## 用例

### 动态表单

Agent 可以根据对话上下文即时生成表单，而无需预定义模式。

### 数据可视化

生成适合所讨论数据的图表、图形或表格。

### 交互式工作流

创建针对用户需求量身定制的多步骤向导或引导流程。

### 自适应界面

根据用户偏好或设备能力生成不同的 UI 布局。

## 测试策略

* 工具注入与调用的单元测试
* 与多个 UI 生成器的集成测试
* 演示各种 UI 类型的 E2E 测试
* 比较单步与两步生成的性能基准测试
* 跨提供商兼容性测试

## 参考资料

* [AG-UI 工具文档](../../concepts/tools/)
* [JSON Schema](https://json-schema.org/)
* [React Hook Form](https://react-hook-form.com/)
* [JSON Forms](https://jsonforms.io/)

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/drafts/generative-ui)
