---
title: "A2UI 介绍"
linkTitle: "介绍"
weight: 10
date: 2026-12-04
description: >
  A2UI 解决什么问题、设计原则、工作方式和采用情况
---

> 资料来源：[Introducing A2UI](https://developers.googleblog.com/en/introducing-a2ui-an-open-project-for-agent-driven-interfaces/)（2025-12-15）、[A2UI 1.0](https://developers.googleblog.com/en/a2ui-10-build-delightful-fast-reliable-agentic-experiences/)（2026-11-11）、[A2UI Overview](https://a2ui.org/concepts/overview/)，2026-12-04 用 [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) 仓库的规范源文件（2026-12-04 的 main 分支）核对。

## 为什么需要

**Agent 需要"说 UI"。** 官方举的例子是订餐厅：纯文本来回问"几位？几点？要不要靠窗？"又慢又累；如果 Agent 能直接给出一个表单，用户点几下就完成了。LLM 完全有能力从一组组件里拼出这样一个定制表单。

**跨信任边界的问题。** 在多 Agent 网络里（比如通过 A2A 调用的远程 Agent），远程 Agent 碰不到你的界面，只能发消息。那发什么？

**为什么不直接发 HTML / JavaScript？** 发代码再放进 iframe 沙箱，官方认为有三个问题：

- **重**：每个 UI 都是一个独立的网页应用
- **视觉割裂**：很难和宿主应用的样式保持一致
- **安全复杂**：执行外来代码带来安全边界的复杂性

A2UI 的目标是：传输 UI 的方式要**像数据一样安全，像代码一样有表达力**。

## 设计原则

1. **安全优先**：A2UI 是声明式的数据格式，不是可执行代码。客户端维护一个受信任组件的**目录**（catalog），Agent 只能请求目录里有的组件，永远不会发送原始 HTML、CSS 或脚本。
2. **对 LLM 友好、可增量更新**：界面是一个**扁平的组件列表**，组件之间用 ID 引用，而不是深层嵌套的树。LLM 容易逐个生成，客户端可以边收边渲染。
3. **框架无关、可移植**：结构与实现分离，同一份 JSON 可以渲染成 Web Components、Flutter Widget、React 组件、SwiftUI 视图等。

## 工作方式

```mermaid
flowchart LR
    subgraph Agent["Agent 端"]
        LLM["LLM"]
        SDK["A2UI Agent SDK<br/>按 catalog 生成提示词与语法约束<br/>校验模型输出"]
        LLM --> SDK
    end
    subgraph Client["客户端"]
        R["A2UI Renderer<br/>Flutter / Web / SwiftUI / Compose"]
        S["Surface<br/>原生组件渲染的界面"]
        R --> S
    end
    Cat[("catalog.json<br/>组件与函数契约")]
    Cat -.-> SDK
    Cat -.-> R
    SDK -- "createSurface / updateComponents / updateDataModel" --> R
    S -- "action（用户点击、提交）" --> SDK
```

- Agent 端：Agent SDK 根据 catalog 生成给 LLM 的提示词和语法规则，再校验模型输出，只放行目录里有的组件和属性，然后发出线上消息
- 客户端：渲染器在一个 **surface** 里用原生组件画出界面
- 用户触发动作（点按钮、提交表单）时，客户端发 `action` 消息给 Agent；用户在输入框里打字这类本地编辑**不会**发给 Agent，直到触发动作

## 采用情况

| 类别 | 项目 |
|---|---|
| Google 内部 | Opal（核心贡献者）、Gemini Enterprise（正在升级到 1.0）、Gemini（渲染已注册 Agent 的响应，支持 0.9.1）、Gemini Notebook（A2UI 卡片）、Flutter GenUI SDK |
| 外部公司 | Atlassian（Jira Agent 跟进卡片）、Alation、Bloomberg、ByteDance（2026-06 发布了 Lynx 渲染器） |
| 生态 | CopilotKit / AG-UI（首日兼容）、AG2（`A2UIAgent`）、Oracle Agent Spec、Vercel json-renderer（概念验证） |

GitHub 仓库约 1.9 万 star（2026-12-04）。

## 三层架构

仓库 README 把 A2UI 分成三层：

| 层 | 做什么 |
|---|---|
| **推理** | 模型（语言模型或决策模型）按 A2UI skill 的指示，用某种推理格式生成 UI 描述，默认是紧凑的 A2UI Express，见[推理格式](../inference-formats/) |
| **传输** | Agent SDK 解析、校验模型输出，展开宏，转成稳定的线上协议消息 |
| **渲染** | 核心库（如 `@a2ui/web_core`、`a2ui_core`）解析消息、维护与框架无关的界面表示；框架适配器（如 `@a2ui/react`、`a2ui_flutter`）加组件目录画成原生界面 |

README 给出的适用场景：界面部分由 Agent 或服务端驱动；希望按用户当下的需要动态组合界面；要最高的性能和视觉一致性（不需要 WebView）；同一个 Agent 要给 Flutter、React、SwiftUI、Compose 多个平台出界面；Agent 是远程的、第三方的，需要严格的信任边界。官方还提供 A2UI Composer（可视化编辑）和 A2UI Theater（示例展示）。
