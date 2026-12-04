---
title: "A2UI 组件与数据绑定"
linkTitle: "组件与数据绑定"
weight: 30
date: 2026-12-04
description: >
  扁平组件列表、root 组件、组件公共字段、JSON Pointer 数据绑定、模板与双向绑定
---

> 资料来源：[A2UI v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)、[Catalogs](https://a2ui.org/concepts/catalogs/)，2026-12-04 用 [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) 仓库的规范源文件（2026-12-04 的 main 分支）核对。

## 扁平列表 + ID 引用

A2UI 不发嵌套的组件树，而是发一个**扁平列表**，父组件通过 ID 引用子组件（邻接表）：

```json
[
  { "id": "root",  "component": "Column", "children": ["title", "name"] },
  { "id": "title", "component": "Text",   "text": "个人资料" },
  { "id": "name",  "component": "Text",   "text": { "@path": "/user/name" } }
]
```

> 上例为示意，具体属性名以 catalog 中的组件定义为准。

```mermaid
flowchart TD
    S["Surface（隐式容器）"] --> root["root: Column"]
    root --> title["title: Text<br/>'个人资料'"]
    root --> name["name: Text<br/>绑定 /user/name"]
```

这样设计的好处：

- **LLM 好生成**：一个组件一行，不需要维护深层括号嵌套
- **可增量更新**：`updateComponents` 只发变化的组件，按 `id` 覆盖
- **渐进渲染**：引用了尚未到达的组件时先显示占位

## 规则

- 必须**恰好有一个** `id` 为 `root` 的组件；它到达之前，更新会先缓冲
- `id` 必须符合 Unicode UAX #31 标识符规则：`user_card`、`userCard` 合法，`user-card` 不合法；`Surface` 是保留名
- 父子关系受 catalog 中的 `allowedParents` / `allowedChildren` 约束，违反时报 `UNALLOWED_PARENT` / `UNALLOWED_CHILD`

## 组件公共字段（v1.0）

| 字段 | 说明 |
|---|---|
| `id` | 必填，组件 ID |
| `component` | 必填，组件类型名，如 `Text`、`Button` |
| `@catalogId` | 可选，覆盖 surface 的默认目录，用来混用其他目录的组件 |
| `@accessibility` | 可选，`label`、`description`、`live`、`hidden` |
| `@checks` | 可选，校验规则，见 [函数与校验](../functions/) |
| `@metadata` | 可选 |
| 其他属性 | 直接写在组件对象上，由 catalog 定义 |

v1.0 用 `@` 前缀区分协议字段和组件自身属性，`@` 命名空间保留给协议。

## 数据绑定

每个 surface 有一个 JSON **数据模型**。组件属性可以是字面值，也可以绑定到数据模型的路径（JSON Pointer，RFC 6901）：

```json
{ "@path": "/contact/firstName" }
```

- **绝对路径**以 `/` 开头
- **相对路径**（不以 `/` 开头）在集合作用域内解析，例如列表模板中第一项的 `firstName` 解析为 `/users/0/firstName`
- 插值成字符串时：数字和布尔值转为字符串，`null` 转为空串，对象和数组转为 JSON 字符串
- 绑定解析失败时值为 `null`

## 列表模板

子组件列表（ChildList）有两种写法：

- 数组：`"children": ["a", "b", "c"]`，固定的子组件
- 模板对象：给出 `componentId` 和一个数据路径（普通字符串，不是 `@path` 绑定），对数组中的每一项实例化一次该组件，组件内部用相对路径取当前项的字段

## 双向绑定

`TextField`、`CheckBox`、`Slider`、`ChoicePicker`、`DateTimeInput` 支持双向绑定：

```mermaid
sequenceDiagram
    actor U as 用户
    participant R as 渲染器（本地数据模型）
    participant A as Agent
    U->>R: 在 TextField 中输入
    R->>R: 立即更新本地数据模型，绑定该路径的组件同步刷新
    Note over R,A: 不发送任何消息
    U->>R: 点击按钮
    R->>A: action（context 中带解析后的值；sendDataModel 时附完整数据模型）
```

用户的编辑只改本地数据模型，**直到触发动作才发给 Agent**。这避免了每敲一个键都往返一次 Agent。
