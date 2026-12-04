---
title: "模式文件"
linkTitle: "模式文件"
weight: 260
date: 2026-12-02
description: >
  机器可读的模式、它的地址，以及如何使用它——1.0
---

模式对结构具有权威性：哪些字段存在、哪些是必需的、每个字段携带什么类型、判别式可以取哪些值。本页就是你获取它的地方。

## 文件 {#the-file}

> [card] [schema.json](https://docs.ag-ui.com/spec/1.0/schema.json)
>
> 完整的 1.0 模式——每个事件、消息以及运行输入。

```
https://ag-ui.com/spec/1.0/schema.json
```

该文件在自己的 `$id` 中声明了这个地址，因此遵循引用的校验器无需配置即可针对它解析引用。该地址直接提供文件：工具与模式之间没有重定向，且响应携带跨源头，浏览器端工具可以读取它。

它是 [JSON Schema draft 2020-12](https://json-schema.org/draft/2020-12/release-notes)。每个定义都可以通过锚点到达——`#TextMessageStartEvent`、`#RunAgentInput`——因此工具可以定位某一种形态，而无需切分整个文件。

## 使用它 {#using-it}

```bash
curl -sS https://ag-ui.com/spec/1.0/schema.json -o ag-ui-1.0.json
```

针对整个模式校验一个事件，让判别式选择成员；或者在你已经知道形态时，针对单个锚点进行校验。

模式在协议严格的地方同样严格：它会封闭其固定了形态的对象，因此针对它运行的校验器会拒绝协议未描述的材料。设计上开放的对象则保持开放——`metadata` 和 JSON Patch 操作就在其中——因为协议会原样携带消费者放在那里的任何内容。这种严格性服务于编写和测试。而*运行时*消费者做的恰恰相反——它接受无法识别的材料并将其剥离，正如[处理模型](../basic/processing/)所要求的那样。不要把严格的模式接入接收路径，然后把结果称为符合性。

## 模式没有说明的内容 {#what-the-schema-does-not-say}

顺序、生命周期、归属、错误处理和兼容性都是行为性的，没有任何 JSON Schema 能表达它们。它们在本文件的其他页面中规定，从[概览](../)开始。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/schema-files)
