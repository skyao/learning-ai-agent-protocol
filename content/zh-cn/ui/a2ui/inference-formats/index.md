---
title: "A2UI 推理格式"
linkTitle: "推理格式"
weight: 55
date: 2026-12-04
description: >
  模型生成用的格式和线上传输用的格式分开：A2UI Express、Direct JSON、自定义格式，以及 Agent SDK 怎么在它们之间编译
---

> 依据：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) 仓库的文档源文件 `docs/site/src/content/docs/concepts/inference-formats.mdx` 和 README（2026-12-04 的 main 分支）。

## 为什么要分开

A2UI 的线上格式是 JSON：自描述、和语言无关、能直接用 JSON Schema 校验，很适合 Agent 服务端和客户端渲染器之间传输。但**让模型直接写线上 JSON** 代价不小，官方文档列了三点：

1. 重复的键（`"id"`、`"component"`、`"@path"`）和手写的组件 ID，让线上 JSON 比按位置调用构造函数的写法**长大约三倍**
2. 在系统提示词里放完整的 JSON Schema，比紧凑的组件签名**多用大约一倍的输入 token**
3. 深层的括号、引号和手动维护的组件 ID 容易出语法和引用错误，小模型、快模型尤其明显

所以 A2UI 把"**模型最好生成什么**"和"**渲染器最好消费什么**"分开：模型用一种**推理格式**写，Agent SDK 编译成标准的线上消息。

```mermaid
flowchart LR
    C["协商好的目录<br/>catalog.json"] --> PG["PromptGenerator<br/>按目录生成格式专用的提示词"]
    PG --> LLM["模型"]
    LLM -->|"推理格式<br/>如 Express"| P["Parser<br/>解析、校验、编译"]
    P -->|"线上 JSON 消息<br/>createSurface 等"| R["渲染器"]
```

## 三种格式

| 格式 | 标记 | SDK 支持 | 怎么表示 UI |
|---|---|---|---|
| **Express** | `<a2ui>...</a2ui>` | TypeScript、Python、Dart（**默认**） | 紧凑的按位置调用的 DSL，组件嵌套书写，用 `$/path = 值` 写数据，编译成扁平的线上 JSON |
| **Direct JSON** | `<a2ui-json>...</a2ui-json>` | TypeScript、Python、Dart | 模型直接写标准线上 JSON；SDK 去掉 Markdown 代码围栏，增量修复未写完的字符串 |
| 自定义 | 格式自己定义 | TypeScript、Python、Dart | 任何领域语法或针对某个模型的写法，实现 SDK 的 `InferenceFormatFactory` 接口即可 |

不是每个 A2UI Agent 都让模型自由生成。受监管的或确定性的流程可以由服务端代码（分类器、状态机、宏）直接构造线上消息。

## Express 长什么样

官方示例（用基础目录的 `Card`、`Column`、`Text`、`Button`）：

```text
<a2ui>
$/flight/number = "NH 105"
$/flight/gate = "B12"
root = Card(
  Column([
    Text($/flight/number),
    Text($/flight/gate, "caption"),
    Button(Text("Board now"), action=Event("check_in", {flight: $/flight/number}))
  ])
)
</a2ui>
```

编译器把嵌套的树压平，按确定的规则分配 ID（`root`、`root_child`、`root_child_children_0`……）；v1.0 下初始数据合并进 `createSurface.dataModel`。上面这段编译出来是一条 `createSurface` 消息，含 6 个组件和数据模型：

```json
{
  "version": "1.0",
  "createSurface": {
    "surfaceId": "main",
    "catalogId": "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json",
    "components": [
      {"id": "root", "component": "Card", "child": "root_child"},
      {"id": "root_child", "component": "Column",
       "children": ["root_child_children_0", "root_child_children_1", "root_child_children_2"]},
      {"id": "root_child_children_0", "component": "Text", "text": {"@path": "/flight/number"}},
      {"id": "root_child_children_1", "component": "Text", "text": {"@path": "/flight/gate"}, "variant": "caption"},
      {"id": "root_child_children_2", "component": "Button", "child": "root_child_children_2_child",
       "action": {"event": {"name": "check_in", "context": {"flight": {"@path": "/flight/number"}}}}},
      {"id": "root_child_children_2_child", "component": "Text", "text": "Board now"}
    ],
    "dataModel": {"flight": {"number": "NH 105", "gate": "B12"}}
  }
}
```

对比一下就能看出差别：模型只需写 9 行，不用管组件 ID 和引用关系。Express 的语法用 ANTLR 文法定义（仓库 `specification/inference_formats/express/Express.g4`）。

## 为什么能随意切换

切换推理格式**不需要改目录、示例或客户端渲染器**，因为每种格式都满足三点：

1. **提示词和目录无关**：格式的 `PromptGenerator` 运行时读取协商好的目录 Schema，推导组件签名、函数签名和绑定规则，不写死组件名
2. **双向翻译**：除了把模型输出编译成线上消息（`compile`），还能把线上消息反编译回该格式（`decompile`）。所以 few-shot 示例、目录 `instructions` 里的 JSON 消息块、之前的对话轮次，都只要按线上消息写一次，换了格式自动转成当前格式
3. **增量编译和校验**：一次性解析（`parseResponse`）和分块流式解析（`openStream`）都能把对话文本和 UI 块分开，修复写到一半的字符串，语句一到就发出增量的线上消息，并按渲染器状态校验每条消息，格式错误的输出可以退回给模型让它自己改

SDK 里 `A2uiGenerator` 默认用 `ExpressFormatFactory`，可以全局换，也可以按请求换：

```typescript
const generator = new A2uiGenerator(undefined, new ExpressFormatFactory());
const processor = generator.createProcessor(rendererCapabilities, new DirectJsonFormatFactory());
const systemPrompt = processor.promptSnippet;
const parts = processor.parseResponse(llmOutput);
```

（节选自官方文档的 TypeScript 示例；Python、Dart 有对应的写法。）

## 在整体架构里的位置

仓库 README 把 A2UI 分成三层，推理格式属于第一层：

| 层 | 做什么 | 组件 |
|---|---|---|
| **推理** | 模型按 A2UI skill 的指示，用某种推理格式（如 Express，或一棵决策树）生成 UI 和数据的描述 | 模型、Agent SDK 生成的 skill |
| **传输** | Agent SDK 解析和校验模型输出、展开宏，转成稳定的线上协议消息发给渲染器 | Agent SDK |
| **渲染** | 核心库解析消息、维护与框架无关的内存表示；框架适配器和组件目录画成原生界面 | 如 `@a2ui/web_core` + `@a2ui/react`，`a2ui_core` + `a2ui_flutter` |

**规范只管第二层的线上格式**，推理格式是 SDK 层的设计，不影响互操作。这也是规范文档里"线上协议"和"生成格式"这两个说法的区别。
