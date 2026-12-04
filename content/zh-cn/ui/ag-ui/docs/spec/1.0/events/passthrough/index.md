---
title: "原始事件与自定义事件"
linkTitle: "原始与自定义"
weight: 250
date: 2026-12-02
description: >
  两个逃生通道，以及防止它们变成第二套协议的限制——1.0。
---

有两种事件类型携带协议未建模的内容：`RAW`，未经翻译直接透传的提供商原生事件；以及 `CUSTOM`，应用自己的事件。两者都是独立的——它们不开启也不关闭任何属于自己的条目，MAY 出现在已打开运行内的任何位置，不过与 `RAW` 不同，`CUSTOM` 确实会结束其通道中打开的[分块流](../../basic/patterns/streaming/#closing-a-chunk-stream)。它们的限制才是重点：本页的一切都是为了让逃生通道无法悄然变成第二套协议。

## `RAW`

未经翻译地透传提供商原生事件，供需要协议未建模细节的消费者使用。

```json
{
  "type": "RAW",
  "event": { "…the provider's own event…": true },
  "source": "openai"
}
```

* `event` 是 REQUIRED 的，可以是任意 JSON 值；`source` 是 OPTIONAL 的，命名它来自的提供商或框架。
* 消费者 MUST NOT 从 `RAW` 事件推导协议行为：其中的任何内容都不会开启、关闭或修订本规范所跟踪的任何东西。
* 生产者 SHOULD 把 `RAW` 与标准事件一同发出，绝不代替它们。只把某些内容表达为 `RAW` 的生产者，并没有把它放进协议之中。

同一载荷也会作为普通事件上的 `rawEvent` 字段传输——这种写法把来源信息附加到一个已翻译的事件上，而 `RAW` 携带的是不存在对应已翻译事件的材料。

## `CUSTOM`

协议为应用自有事件提供的扩展点。

```json
{
  "type": "CUSTOM",
  "name": "com.example.cart-updated",
  "value": { "items": 3 }
}
```

* `name` 和 `value` 是 REQUIRED 的——没有名称，消费者无法路由该值；而没有载荷的事件什么也说明不了。
* 不认识某个 `name` 的消费者 MUST 忽略该事件。这是协议合法的流量，而不是[无法识别的材料](../../basic/processing/)：不剥离任何内容，也不发出任何警告。
* 名称属于应用空间。生产者 SHOULD 为自己发明的名称加上供应商或应用标识符前缀，这样扩展同一条流的两方就不会冲突；没有前缀的名称保留给协议自身的未来使用。
* 消费者对已识别 `CUSTOM` 事件所做的任何处理都在协议之外。生产者 MUST NOT 依赖 `CUSTOM` 事件携带本规范分配给标准事件的语义——一个符合规范的消费者可以合法忽略的自定义“消息”并不是消息。

## 数据类型 {#data-types}

[`RawEvent`](../../schema/#rawevent) 和 [`CustomEvent`](../../schema/#customevent) 由[模式参考](../../schema/)定义。

## 安全考量 {#security-considerations}

透传内容按定义就是未经验证的：没有模式约束 `event` 或 `value`，而 `RAW` 载荷源自提供商获取它们的任何地方。消费者 MUST 把两者都视为不可信输入——绝不渲染为标记、绝不执行、绝不授予权限——并且 SHOULD 以对待它所概括的网络流量同样的怀疑态度对待 `RAW` 载荷。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/spec/1.0/events/passthrough)
