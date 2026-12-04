---
title: "模式文件"
linkTitle: "模式文件"
weight: 260
date: 2026-12-02
description: >
  机器可读的模式、它的地址，以及如何使用它——草案。
---

> [!WARNING]
>
> **草案。** 这是下一个 AG-UI 版本（1.1）的工作草案。它仍可能变化，
> 目前还没有任何 SDK 实现它。当前发布版本是
> [1.0](../../1.0/)；草案改动了什么，见[关键变更](../changelog/)。

模式对结构具有权威性：哪些字段存在、哪些是必需的、每个字段携带什么类型，以及判别式可以取哪些值。本页说明去哪里获取它。

## 文件 {#the-file}

> [card] [schema.json](https://docs.ag-ui.com/spec/draft/schema.json)
>
> 完整的草案模式——每一个事件、消息，以及运行输入。

```
https://ag-ui.com/spec/draft/schema.json
```

该文件在自己的 `$id` 中声明了这个地址，因此遵循引用进行解析的校验器无需配置即可据此解析它们。该地址直接提供文件：工具与模式之间没有重定向，响应还携带跨源头，使基于浏览器的工具能够读取它。

它是 [JSON Schema draft 2020-12](https://json-schema.org/draft/2020-12/release-notes)。每个定义都可以通过锚点到达——`#TextMessageStartEvent`、`#RunAgentInput`——因此工具无需切分文件就能定位某一种形态。

## 使用它 {#using-it}

```bash
curl -sS https://ag-ui.com/spec/draft/schema.json -o ag-ui-1.0.json
```

将事件对照整个模式进行校验，让判别式选择成员；或者在你已经知道形态时，对照单个锚点进行校验。

模式在协议严格之处同样严格：它会封闭形态已固定的对象，因此对照它运行的校验器会拒绝协议未描述的材料。按设计开放的对象保持开放——`metadata` 和 JSON Patch 操作就在其中——因为协议会携带消费者放在那里的任何内容。这种严格性是为编写和测试服务的。而*运行时*的消费者恰恰相反——它接受无法识别的材料并将其剥离，正如[处理模型](../basic/processing/)所要求的。不要把严格的模式接入接收路径，然后把结果称为符合性。

## 模式没有说明什么 {#what-the-schema-does-not-say}

顺序、生命周期、归属、错误处理和兼容性都是行为性的，没有 JSON Schema 能表达它们。它们在本文件的其它页面中规定，从[概览](../)开始。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/schema-files)
