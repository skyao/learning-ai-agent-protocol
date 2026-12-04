---
title: "原始事件与自定义事件"
linkTitle: "透传事件"
weight: 250
date: 2026-12-02
description: >
  两个逃生通道，以及防止它们变成第二套协议的限度——草案
---

> [!WARNING]
>
> **草案。** 这是下一版 AG-UI（1.1）的工作草案。它仍可能变化，目前尚无任何 SDK
> 实现它。当前发布版本是
> [1.0](../../../1.0/)；草案改动了什么，见[关键变更](../../changelog/)。

有两种事件类型承载协议未建模的内容：`RAW`，一个未经翻译直接透传的提供商原生事件；以及 `CUSTOM`，应用自己的事件。二者都是独立的——它们不开启也不关闭自己的任何条目，并且 MAY 出现在已开启运行内的任何位置，不过 `CUSTOM` 与 `RAW` 不同，它确实会结束其通道中打开的[分块流](../../basic/patterns/streaming/#closing-a-chunk-stream)。它们的限度正是关键所在：本页的一切都是为了让这些逃生通道无法悄悄变成第二套协议。

## `RAW`

将提供商原生事件未经翻译地透传，供需要协议未建模细节的消费者使用。

```json
{
  "type": "RAW",
  "event": { "…the provider's own event…": true },
  "source": "openai"
}
```

* `event` 是 REQUIRED 的，可以是任意 JSON 值；`source` 是 OPTIONAL 的，指明它来自的提供商或框架。
* 消费者 MUST NOT 从 `RAW` 事件推导协议行为：其中的任何内容都不会开启、关闭或修正本规范所跟踪的任何东西。
* 生产者 SHOULD 将 `RAW` 与标准事件并排发出，绝不取代它们。只把某些内容表达为 `RAW` 的生产者并没有把它放进协议。
* 同样的载荷也会作为普通事件上的 `rawEvent` 字段传递——那种写法将来源附加到一个已翻译的事件上，而 `RAW` 携带的是不存在对应已翻译事件的材料。

## `CUSTOM`

协议为应用自身事件提供的扩展点。

```json
{
  "type": "CUSTOM",
  "name": "com.example.cart-updated",
  "value": { "items": 3 }
}
```

* `name` 和 `value` 是 REQUIRED 的——没有名称，消费者无法路由该值，而没有载荷的事件什么也说明不了。
* 不认识某个 `name` 的消费者 MUST 忽略该事件。这是协议合法的流量，而不是[无法识别的材料](../../basic/processing/)：不剥离任何东西，也不发出任何警告。
* 名称属于应用空间。生产者 SHOULD 为自己发明的名称加上供应商或应用标识符前缀，这样扩展同一条流的两方就不会冲突；不带前缀的名称保留给协议自身的未来使用。
* 消费者对已识别的 `CUSTOM` 事件所做的任何事都在协议之外。生产者 MUST NOT 依赖 `CUSTOM` 事件来承载本规范赋予标准事件的语义——一条符合规范的消费者会合法忽略的自定义“消息”并不是消息。

## 数据类型 {#data-types}

[`RawEvent`](../../schema/#rawevent) 和 [`CustomEvent`](../../schema/#customevent) 由[模式参考](../../schema/)定义。

## 安全考虑 {#security-considerations}

透传内容按定义就是未校验的：没有任何模式约束 `event` 或 `value`，而 `RAW` 载荷源自提供商获取它们的任何地方。消费者 MUST 将二者视为不可信输入——绝不作为标记渲染、绝不执行、绝不授予权限——并且 SHOULD 以对待其所概括的网络流量同样的怀疑态度对待 `RAW` 载荷。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/draft/events/passthrough)
