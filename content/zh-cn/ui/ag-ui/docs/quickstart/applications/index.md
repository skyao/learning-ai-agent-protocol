---
title: "构建应用"
linkTitle: "构建应用"
weight: 20
date: 2026-12-02
description: >
  利用兼容的 AG-UI 事件流构建 Agent 应用。
---

> 利用兼容的 AG-UI 事件流构建 Agent 应用

## 简介 {#introduction}

AG-UI 提供了一套简洁、事件驱动的协议，让任何 Agent 都能向任何客户端流式传输丰富、结构化的输出。它可用于将任何 Agent 系统连接到任何客户端。

客户端被定义为任何能够接收、显示并响应 AG-UI 事件的系统。有关现有客户端和集成的更多信息，请参阅[集成](../../integrations/)页面。

## 自动设置 {#automatic-setup}

AG-UI 提供了一个 CLI 工具，可自动创建或搭建带有任意客户端和服务端的新应用。

```sh
npx create-ag-ui-app@latest
```

![](https://copilotkit-public-assets.s3.us-east-1.amazonaws.com/docs/ag-ui/quickstart.gif)

设置完成后，使用以下命令启动服务端：

```sh
npm run dev
```

对于 CopilotKit 示例，打开 [http://localhost:3000](http://localhost:3000) 查看应用的运行效果。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/quickstart/applications)
