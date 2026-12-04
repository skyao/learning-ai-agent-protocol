---
title: "A2UI 目录"
linkTitle: "目录"
weight: 40
date: 2026-12-04
description: >
  catalog 是 Agent 与渲染器之间的契约：基础目录的 18 个组件与 14 个函数、自定义目录、目录协商
---

> 资料来源：[Catalogs](https://a2ui.org/concepts/catalogs/)、[A2UI v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)，2026-12-04 用 [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) 仓库的规范源文件（2026-12-04 的 main 分支）核对。

## 目录是什么

**catalog（目录）是 Agent 与渲染器之间的契约**：一组组件和函数的定义，外加给 LLM 的说明。

- 对渲染器：每个组件定义对应一个原生控件，每个函数对应一段代码
- 对 Agent：SDK 用目录生成提示词和语法约束，并校验模型输出
- 对安全：Agent 只能使用目录里的组件和属性，这就是 A2UI "像数据一样安全"的来源

目录本身是一个 JSON Schema 文件，顶层只允许这些键（v1.0）：

| 键 | 说明 |
|---|---|
| `catalogId` | 目录 ID，习惯上是 URI |
| `protocolVersion` | v1.0 目录必填；缺省视为 `"0.9"` |
| `instructions` | Markdown，加进 LLM 的系统提示词 |
| `components` | 组件名 → JSON Schema |
| `functions` | 函数名 → 定义 |
| `$schema` `$id` `title` `description` `metadata` `$defs` | 常规 JSON Schema 元信息 |

组件定义的约定：

- 用 `"component": { "const": "<Name>" }` 作为判别字段
- 属性通过 `$ref` 引用 `DynamicString`、`DynamicNumber`、`ChildList`、`ComponentId` 等公共类型（Dynamic 表示既可以是字面值，也可以是数据绑定或函数调用）
- 组件必须是扁平对象，根上不能用 `oneOf` / `allOf`，组件定义不能放在 `$defs` 里
- 弃用用 `deprecated: true` 加 `x-deprecated-reason`

## 基础目录（Basic Catalog）

官方提供的通用目录，**18 个组件、14 个函数**。v0.9 起从 "Standard" 改名为 "Basic"，强调前端不必实现它，可以直接用、改样式、与领域目录组合，或者完全替换。

| 类别 | 组件 |
|---|---|
| 布局 | `Row` `Column` `List` `Card` `Tabs` `Modal` `Divider` |
| 展示与媒体 | `Text` `Image` `Icon` `Video` `AudioPlayer` |
| 输入 | `Button` `TextField` `CheckBox` `ChoicePicker` `Slider` `DateTimeInput` |

| 类别 | 函数 |
|---|---|
| 格式化 | `formatString` `formatNumber` `formatCurrency` `formatDate` `pluralize` |
| 校验 | `required` `regex` `length` `numeric` `email` |
| 逻辑 | `and` `or` `not` |
| 动作 | `openUrl` |

官方还有实验性的领域目录，比如加入 `GoogleMap`、`PlaceDetailsCompact` 的地图目录。仓库 `catalogs/` 下由 A2UI 团队维护的目录：

| 目录 | 说明 |
|---|---|
| `basic` | 基础目录，`v1` 面向协议 v1.0；`v0_9`、`v0_9_1` 是旧协议的快照 |
| `mcp` | MCP 目录：调用 MCP 工具，渲染工具结果和 UI 资源里返回的 A2UI 消息；npm 包 `@a2ui/catalog-mcp` |
| `vegachart` | 用 Vega / Vega-Lite 规格画图表；npm 包 `@a2ui/catalog-vegachart`，尚未发布 |
| `minimal` | 最小的起步目录（v0.9） |

**目录的版本号独立于协议**：从 `v1` 起，目录按自己的大版本编号，在定义里声明面向哪个协议版本，所以一个目录可以在之后兼容的协议版本上继续用。目录以文件里的 `$id` 标识，不以仓库路径标识。

## 目录协商

```mermaid
sequenceDiagram
    participant R as 渲染器
    participant A as Agent
    R->>A: 会话开始，在 metadata 中声明 a2uiRendererCapabilities<br/>supportedCatalogIds = [basic, charts]
    A->>A: 从中挑选目录；都不匹配则不发 UI
    A->>R: createSurface（catalogId = basic，锁定为该 surface 的默认目录）
    A->>R: updateComponents（某个组件带 @catalogId = charts，混入图表组件）
```

- **渲染器**声明 `a2uiRendererCapabilities.supportedCatalogIds`（必填），可选 `inlineCatalogs`（内联目录）
- **Agent** 可声明 `supportedCatalogIds`、`acceptsInlineCatalogs`（默认 false）
- `createSurface.catalogId` 选定默认目录，surface 生命周期内不可更改
- v1.0 起，组件可以用 `@catalogId`、函数调用可以用 `catalogId` 引入另一个受支持的目录
- 目录解析顺序：组件上的 `@catalogId` → surface 默认 `catalogId` → 报错（不会回退去猜）
- 混用的目录必须是同一个协议版本

目录 ID 示例：`https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json`。
