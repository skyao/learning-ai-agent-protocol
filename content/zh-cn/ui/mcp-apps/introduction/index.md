---
title: "MCP Apps 介绍"
linkTitle: "介绍"
weight: 10
date: 2026-12-04
description: >
  MCP Apps 解决什么问题、与 MCP-UI 和 OpenAI Apps SDK 的渊源、核心设计决策
---

> 资料来源：[MCP Apps 提案博客](https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/)（2025-11-21）、[MCP Apps 发布博客](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)（2026-01-26）、[SEP-1865](https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp)、[MCP Apps 文档](https://modelcontextprotocol.io/docs/extensions/apps)，2026-12-04 核实（ext-apps 仓库 2026-11-25 的 main 分支）。

## 为什么需要

MCP Server 原本只能返回文本和结构化数据。一旦需要可视化输出（图表、地图、仪表盘）或复杂输入（多选项配置表单），每个客户端都得自己写渲染器，负担很重；各家的变通做法又不一样，生态有分裂的风险。

**为什么不直接让用户打开一个网页？** 官方文档给出的理由：

- **保留上下文**：界面就在对话里，不用切到别的标签页
- **双向数据流**：界面能调用 MCP 工具，模型能看到界面上发生了什么
- **宿主集成**：界面跟随宿主的主题、尺寸、显示模式
- **沙箱安全**：在宿主控制的沙箱里运行

适合的场景：探索复杂数据、选项很多的配置、查看富媒体、实时监控、多步骤工作流。

## 渊源

```mermaid
timeline
    MCP-UI : Ido Salomon、Liad Yosef 创建 : UI 资源作为 MCP 一等资源 : Postman、Shopify、Hugging Face、Goose 等采用
    2025-11 OpenAI Apps SDK : 在 ChatGPT 中以 MCP 为骨干构建应用 : 验证了需求
    2025-11-21 SEP-1865 : MCP-UI 作者 + Anthropic + OpenAI 联合提案
    2026-01-26 Stable : MCP 第一个官方扩展 : Claude、Goose 当天可用 : ChatGPT、VS Code 随后
```

- **MCP-UI** 开创了"带交互界面的 Agent 应用"，贡献了双向通信模型，以及 HTML、外部 URL、remote DOM 三种内容类型
- **OpenAI Apps SDK**（2025-11）进一步验证了在对话界面中嵌入富 UI 的需求
- 两套架构各自不同，开发者要写适配层。于是 MCP-UI 作者、Anthropic 和 OpenAI 合作，把它们统一成一个官方扩展

## 核心设计决策

SEP-1865 的 Rationale 一节给出了取舍：

### 1. 预先声明的 `ui://` 资源，而不是内联嵌入

工具元数据引用一个预先声明的资源，而不是在工具结果里直接塞 HTML。

- 宿主可以在工具执行**之前**预取、缓存模板
- 静态模板与动态数据分离
- 宿主可以在连接建立时审查模板

被推迟的方案：内联嵌入资源（MCP-UI 的做法，出于性能和审查原因推迟）、资源链接（出于性能原因推迟）。

### 2. 复用 MCP JSON-RPC，而不是自定义消息协议

iframe 与宿主之间就用 MCP 的 JSON-RPC，可以直接复用 MCP 的类型、SDK、超时和错误处理。

被否决的方案：自定义消息协议（MCP-UI 的做法，实际上只是 JSON-RPC 的子集）、全局 API 对象（需要宿主注入，对外部 iframe 来源也不适用）。

### 3. 第一版只支持 HTML

- HTML 通用
- 安全模型最简单：标准的 iframe 沙箱
- 可以截图预览
- 覆盖了观察到的大多数用例

外部 URL、remote DOM、原生组件都推迟到以后；外部 URL 将来可能通过 `externalIframes` 能力支持。

### 4. 用 CSS 变量传递主题

宿主通过标准化的 CSS 变量把主题传给界面，界面就能和宿主风格保持一致。

### 5. 用元数据控制工具可见性

工具可以声明只给模型、只给界面、或两者都可用，让"刷新按钮"这类纯界面操作不必暴露给模型。

## 向后兼容

MCP Apps 是**可选扩展**，通过扩展能力机制协商。现有实现不需要任何修改；不支持 MCP Apps 的宿主会把带 UI 的工具当作普通的纯文本工具。
