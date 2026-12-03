---
title: "场景 3：子任务与子 Agent"
linkTitle: "子任务与子 Agent"
weight: 30
date: 2026-12-02
description: >
  主 Agent 把任务拆成多个子任务，每个子任务交给一个子 Agent：前端要看到子任务列表和进展，能点进去看子 Agent 的详细运行，必要时和子 Agent 对话
---

> 依据：[Subagents](https://docs.ag-ui.com/concepts/subagents)、[Spec draft: Subagents](https://docs.ag-ui.com/spec/draft/events/subagents)、[Spec draft: Interrupt / Resume](https://docs.ag-ui.com/spec/draft/basic/patterns/interrupt-resume)、[Spec draft: Run input](https://docs.ag-ui.com/spec/draft/basic/run-input)；A2A 部分依据 [A2A Specification 1.0.0](https://a2a-protocol.org/latest/specification/) 和 [Life of a Task](https://a2a-protocol.org/latest/topics/life-of-a-task/)，2026-12 查阅。草案是 1.1 工作稿，SDK 尚未完整实现；Concepts 页标注 TS、Python、.NET 已支持子 Agent 事件。`SUBTASKS` 活动、`app:` 前缀的约定和"插话"接口是本站的设计，协议没有规定。

## 场景

用户说："帮我做一份竞品分析报告。"主 Agent 把它拆成三个子任务：

| 子任务 | 交给 |
|---|---|
| s1 市场规模调研 | researcher 子 Agent |
| s2 竞品功能对比 | analyst 子 Agent |
| s3 撰写报告 | writer 子 Agent（依赖 s1、s2） |

前端要做到：

1. **子任务列表**：拆分出来就能看到全部子任务，包括还没开始的
2. **每个子任务的进展**：等待、运行中、完成、失败、等待用户，以及进度
3. **点进去看详情**：这个子 Agent 说了什么、调了哪些工具、在想什么
4. **用户介入**：在子任务的对话窗口里和这个子 Agent 交流

## 先说结论：协议管"归属"，不管"编排"和"对话"

AG-UI 的子 Agent 支持只有两样东西：

- **三个生命周期事件**：`SUBAGENT_STARTED` / `SUBAGENT_FINISHED` / `SUBAGENT_ERROR`
- **一个归属字段**：`subagentRunId`。文本、工具调用、推理、活动、步骤、状态、`RAW` / `CUSTOM` 事件都可以带上它，表示"这是哪个子 Agent 产生的"

由此，四个需求的覆盖情况是：

| 需求 | 协议直接支持？ | 怎么做 |
|---|---|---|
| 子任务列表 | 否 | 主 Agent 发一个 `SUBTASKS` 活动（场景 2 的做法） |
| 每个子任务的状态 | 是 | `SUBAGENT_*` 生命周期事件 |
| 每个子任务的进度 | 部分 | 子 Agent 自己发 `TASK` 活动，带 `subagentRunId` |
| 点进去看详情 | 是 | 前端按 `subagentRunId` 过滤同一个消息列表 |
| 子 Agent **请求**用户介入（提问、审批） | 是 | 中断 / 恢复：interrupt 带 `subagentRunId` |
| 用户**主动**找子 Agent 说话 | **否** | 规范里没有任何字段能指定"发给某个子 Agent"，要靠约定，见[后文](#用户主动介入协议没有需要约定) |

## 用到的功能

在场景 1、2 的基础上新增：

| 功能 | 在这个场景里的作用 |
|---|---|
| `SUBAGENT_STARTED` | 子 Agent 开始：`subagentRunId`、`name`（种类，如 `researcher`）、`description?`、`parentToolCallId?`、`parentSubagentRunId?`、`parentMessageId?` |
| `SUBAGENT_FINISHED` | 子 Agent 结束：`result?`；`outcome` 为 `success`，或 `suspended`（在等用户） |
| `SUBAGENT_ERROR` | 子 Agent 失败：`message`、`code?`。只结束这个子 Agent，**不结束整个运行** |
| 事件上的 `subagentRunId` | 归属：前端据此把事件分到对应的子任务窗口 |
| 消息上的 `subagentRunId` | 带归属的事件生成消息时，`subagentRunId` 会转到消息上，跨轮次、跨快照保留 |
| `ACTIVITY_SNAPSHOT` / `DELTA` | 主 Agent 的子任务列表（`SUBTASKS`）；子 Agent 各自的进度卡（`TASK`） |
| 工具调用 | "子 Agent 即工具"：主 Agent 调用 `run_subtask`，子 Agent 的结果作为工具结果回到主 Agent 的历史 |
| `RUN_FINISHED.outcome: interrupt` + `resume` | 子 Agent 向用户提问，用户在子任务窗口里回答 |

## 每个信息只有一个来源

子任务的信息分散在几种事件里。前端合并时，**每个字段只认一个来源**，否则会出现列表说"完成"、生命周期说"运行中"的矛盾：

| 信息 | 唯一来源 | 谁发 |
|---|---|---|
| 有哪些子任务、标题、顺序、依赖 | `SUBTASKS` 活动的 `items` | 主 Agent |
| 子任务 ↔ 子 Agent 调用的对应关系 | `SUBTASKS` 活动里每项的 `subagentRunId` | 主 Agent |
| 运行中 / 完成 / 失败 / 等待用户 | `SUBAGENT_*` 生命周期事件 | 主 Agent（代子 Agent 宣告） |
| 进度百分比、当前在做什么 | 子 Agent 自己的 `TASK` 活动（带 `subagentRunId`） | 子 Agent |
| 详细过程 | 所有带该 `subagentRunId` 的消息 | 子 Agent |
| 子任务的最终结果（给主 Agent） | 主 Agent `run_subtask` 工具调用的 `TOOL_CALL_RESULT` | 主 Agent |

```mermaid
flowchart LR
    subgraph Parent["主 Agent 发出"]
        L["SUBTASKS 活动<br/>有哪些子任务"]
        LC["SUBAGENT_* 生命周期<br/>状态"]
        TR["TOOL_CALL_RESULT<br/>结果给主 Agent"]
    end
    subgraph Child["子 Agent 发出（带 subagentRunId）"]
        P["TASK 活动<br/>进度"]
        D["文本 / 工具 / 推理<br/>详细过程"]
    end
    L --> Row["子任务列表的一行"]
    LC --> Row
    P --> Row
    D --> Detail["子任务详情窗口"]
    P --> Detail
```

## 整体时序

```mermaid
sequenceDiagram
    autonumber
    participant F as 前端
    participant P as 主 Agent
    participant R as researcher（sa-1）
    participant N as analyst（sa-2）
    participant W as writer（sa-3）
    F->>P: POST RunAgentInput（"做一份竞品分析报告"）
    P-->>F: RUN_STARTED
    P-->>F: TEXT_MESSAGE_*（"我拆成三个子任务"）
    P-->>F: ACTIVITY_SNAPSHOT（subtasks, SUBTASKS, s1 s2 s3 = pending）
    Note over F: 子任务列表出现
    par s1 与 s2 并发
        P-->>F: TOOL_CALL_*（tc-s1, run_subtask）
        P-->>F: SUBAGENT_STARTED（sa-1, researcher, parentToolCallId=tc-s1）
        P-->>F: ACTIVITY_DELTA（subtasks：s1.subagentRunId = sa-1）
        R-->>F: TEXT / TOOL_CALL / ACTIVITY（subagentRunId=sa-1）
    and
        P-->>F: TOOL_CALL_*（tc-s2, run_subtask）
        P-->>F: SUBAGENT_STARTED（sa-2, analyst, parentToolCallId=tc-s2）
        P-->>F: ACTIVITY_DELTA（subtasks：s2.subagentRunId = sa-2）
        N-->>F: TEXT / TOOL_CALL / ACTIVITY（subagentRunId=sa-2）
    end
    P-->>F: SUBAGENT_FINISHED（sa-1, success）+ TOOL_CALL_RESULT（tc-s1）
    P-->>F: SUBAGENT_FINISHED（sa-2, success）+ TOOL_CALL_RESULT（tc-s2）
    P-->>F: TOOL_CALL_*（tc-s3）+ SUBAGENT_STARTED（sa-3, writer）
    W-->>F: …（subagentRunId=sa-3）
    P-->>F: SUBAGENT_FINISHED（sa-3）+ TOOL_CALL_RESULT（tc-s3）
    P-->>F: TEXT_MESSAGE_*（总结 + 报告产物）
    P-->>F: RUN_FINISHED（success）
```

子 Agent 的事件在图里画成从子 Agent 直接发出，实际上它们**都在主 Agent 这一条事件流里**。前端只有一个连接、一个运行，靠 `subagentRunId` 区分来源。

## 第一步：拆分，子任务列表出现

主 Agent 决定拆分后，先发 `SUBTASKS` 活动：

```text
data: {"type":"ACTIVITY_SNAPSHOT","messageId":"subtasks-r1","activityType":"SUBTASKS","content":{
  "items":[
    {"key":"s1","title":"市场规模调研","agent":"researcher","dependsOn":[]},
    {"key":"s2","title":"竞品功能对比","agent":"analyst","dependsOn":[]},
    {"key":"s3","title":"撰写报告","agent":"writer","dependsOn":["s1","s2"]}
  ]}}
```

为什么不能只靠 `SUBAGENT_STARTED` 来建列表：

- `SUBAGENT_STARTED` 只在子 Agent **真正开始**时才发，s3 要等 s1、s2 完成，拆分时还看不到它
- 列表的标题、顺序、依赖关系，生命周期事件里没有地方放

`items` 里不放 `status`：状态以生命周期事件为准（见上一节）。

## 第二步：启动子 Agent

推荐"子 Agent 即工具"（agents-as-tools）的写法：主 Agent 调用一个 `run_subtask` 工具，子 Agent 在这个工具调用里运行。

```text
data: {"type":"TOOL_CALL_START","toolCallId":"tc-s1","toolCallName":"run_subtask","parentMessageId":"m2"}
data: {"type":"TOOL_CALL_ARGS","toolCallId":"tc-s1","delta":"{\"key\":\"s1\",\"instruction\":\"调研 2026 年国内市场规模\"}"}
data: {"type":"TOOL_CALL_END","toolCallId":"tc-s1"}
data: {"type":"SUBAGENT_STARTED","subagentRunId":"sa-1","name":"researcher","description":"市场规模调研","parentToolCallId":"tc-s1"}
data: {"type":"ACTIVITY_DELTA","messageId":"subtasks-r1","activityType":"SUBTASKS","patch":[
  {"op":"add","path":"/items/0/subagentRunId","value":"sa-1"}]}
```

- `parentToolCallId` 把子 Agent 和派生它的工具调用关联起来。前端据此**隐藏**这个工具调用的原始卡片，由子任务列表代替
- `SUBAGENT_STARTED` 必须在这个子 Agent 的任何事件**之前**发出
- `subagentRunId` 标识的是**一次调用**，不是"researcher 这个子 Agent"。同一种子 Agent 调用两次，就是两个不同的 `subagentRunId`；子 Agent 的种类看 `name`
- 同一次运行里，已经结束的 `subagentRunId` 不能再用；正在运行的也不能重复宣告
- 子 Agent 还能再派生子 Agent：`parentSubagentRunId` 指向上一级，前端据此画成树

## 第三步：并发执行，进度更新

s1、s2 同时跑，它们的事件**任意交错**：

```text
data: {"type":"TEXT_MESSAGE_START","messageId":"m-a1","role":"assistant","subagentRunId":"sa-1"}
data: {"type":"TEXT_MESSAGE_START","messageId":"m-b1","role":"assistant","subagentRunId":"sa-2"}
data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"m-a1","delta":"先查行业报告。","subagentRunId":"sa-1"}
data: {"type":"TOOL_CALL_START","toolCallId":"tc-b1","toolCallName":"fetch_page","parentMessageId":"m-b1","subagentRunId":"sa-2"}
data: {"type":"ACTIVITY_SNAPSHOT","messageId":"task-sa-1","activityType":"TASK","subagentRunId":"sa-1",
       "content":{"status":"running","progress":0.3,"message":"已找到 3 份报告"}}
data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"m-b1","delta":"打开竞品官网。","subagentRunId":"sa-2"}
```

规范对并发的要求：

- 前端**不能假设**一个子 Agent 的事件是连续的
- 一个子 Agent 结束时，不能顺手关闭另一个子 Agent 的消息或工具调用
- 一个实体（消息、工具调用）由谁打开，后续事件就必须标同一个 `subagentRunId`，不一致的要拒绝
- 并发时如果用 `*_CHUNK`，**每个 chunk 都要带上 ID**，不能依赖"上一个 chunk"
- 步骤按归属分开：主 Agent 和子 Agent 可以各自有一个同名的 `STEP` 同时打开

子任务列表每一行的进度，就取该子 Agent 的 `TASK` 活动（场景 2 的卡片结构）。子 Agent 不发 `TASK` 活动时，前端只能显示"运行中"和最近一条消息。

## 第四步：点进去看详情

前端**只有一个消息列表**，所有消息都在里面，有的带 `subagentRunId`，有的不带：

```mermaid
flowchart TB
    All["消息列表（一个运行、一个列表）"]
    All --> Main["主对话窗口<br/>不带 subagentRunId 的消息<br/>+ SUBTASKS 卡片"]
    All --> S1["s1 详情窗口<br/>subagentRunId = sa-1"]
    All --> S2["s2 详情窗口<br/>subagentRunId = sa-2"]
    All --> S3["s3 详情窗口<br/>subagentRunId = sa-3<br/>（以及它派生的下级）"]
```

- **主窗口**：不带 `subagentRunId` 的消息，就是主 Agent 自己说的话、自己调的工具
- **详情窗口**：`subagentRunId` 等于这个子任务的消息。子 Agent 的推理、工具调用、`TASK` 卡片都在这里
- **工具调用的归属**：工具调用继承它所在消息的归属；工具结果单独标注归属
- **嵌套**：详情窗口要包含 `parentSubagentRunId` 指向它的下级子 Agent，可以折叠显示
- **状态不分子 Agent**：共享状态仍然只有一份。状态事件上的 `subagentRunId` 只说明"是谁改的"，不代表子 Agent 有私有状态

渲染规则和场景 1 一样：按 ID 找消息，不认识的事件忽略。详情窗口就是一个"只看某个 `subagentRunId`"的对话视图，复用主窗口的组件即可。

**Agent 侧要打开归属。** 以 LangGraph 集成为例，`subagent_visibility` 有三个值：

| 值 | 效果 | 这个场景能不能用 |
|---|---|---|
| `inline`（默认） | 不发生命周期事件，也不带 `subagentRunId`，子 Agent 的输出混在主对话里 | 不能，前端分不出谁是谁 |
| `attributed` | 发生命周期事件，事件带 `subagentRunId` | **要用这个** |
| `hidden` | 完全不发子 Agent 的内部事件，前端只看到工具调用、结果和主 Agent 的回复 | 不能，没有详情 |

这是 LangGraph 集成自己的配置，不是协议字段。其他框架要看各自怎么开。

## 第五步：结束与汇总

```text
data: {"type":"SUBAGENT_FINISHED","subagentRunId":"sa-1","outcome":{"type":"success"},"result":{"marketSize":"…"}}
data: {"type":"TOOL_CALL_RESULT","messageId":"m-r1","toolCallId":"tc-s1","content":"{\"key\":\"s1\",\"summary\":\"2026 年市场规模约 …\"}"}
```

- `SUBAGENT_FINISHED.result` 给**前端**看，比如在列表行上显示一句摘要
- `TOOL_CALL_RESULT` 给**主 Agent**看：它进入主 Agent 的消息历史，主 Agent 据此启动 s3、写总结。这和场景 2 里"工具结果是给 Agent 的账本"是同一个道理
- 每个已宣告的子 Agent，都必须在 `RUN_FINISHED` 之前以 `SUBAGENT_FINISHED` 或 `SUBAGENT_ERROR` 关闭

### 子任务失败

```text
data: {"type":"SUBAGENT_ERROR","subagentRunId":"sa-2","message":"目标网站拒绝访问","code":"FETCH_BLOCKED"}
```

- `SUBAGENT_ERROR` **只结束这个子 Agent**，不结束运行。主 Agent 可以重试、换一种做法，或者跳过并在总结里说明
- 重试要用**新的** `subagentRunId`（同一运行里结束过的 ID 不能再用）。`SUBTASKS` 列表里把 s2 的 `subagentRunId` 改成新 ID，旧的记进 `attempts`，详情窗口可以切换查看每一次尝试
- 整个运行 `RUN_ERROR` 时，前端要把所有还没关闭的子 Agent 视为**已放弃**

## 用户介入

用户介入分两种，协议对它们的支持程度完全不同。

### 子 Agent 请求介入：中断 / 恢复（协议支持）

writer 写报告时拿不准口径，要问用户："报告面向管理层还是技术团队？"

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant F as 前端
    participant P as 主 Agent
    participant W as writer（sa-3）
    W-->>F: 需要提问（interrupt i1, subagentRunId=sa-3）
    Note over P: 运行必须结束：<br/>其他子 Agent 先完成或挂起
    P-->>F: SUBAGENT_FINISHED（sa-3, outcome=suspended, interruptIds=[i1]）
    P-->>F: RUN_FINISHED（outcome=interrupt, interrupts=[i1]）
    Note over F: 按 interrupt.subagentRunId<br/>把问题放进 s3 的详情窗口<br/>列表行显示"等待你回答"
    U->>F: 在 s3 窗口回答"管理层"
    F->>P: 新运行（同 threadId, resume=[{interruptId:i1, status:answered, payload}]）
    P-->>F: RUN_STARTED
    P-->>F: SUBAGENT_STARTED（sa-3，复用同一个 ID = 接续）
    W-->>F: 继续写…（subagentRunId=sa-3）
```

要点：

- **问题放在哪个窗口**：interrupt 对象带 `subagentRunId`，前端据此把问题放进对应的子任务窗口
- **接续用同一个 ID**：被挂起的子 Agent 在后续运行里可以用**同一个** `subagentRunId` 重新宣告（规范说 producer 能对应上时**应当**复用），前端**必须**把它当作接续，而不是新子任务。这样详情窗口能无缝接上
- **问题要等运行结束才送达**。interrupt 只出现在 `RUN_FINISHED.outcome` 里，而且运行结束前所有子 Agent 都必须关闭。所以一个子 Agent 要提问时，其他还在跑的子 Agent 只有两个选择：
  - **跑完再结束运行**：用户看到问题会晚一些。可以先发一个 `TASK` 活动 delta，把 s3 标成"即将向你提问"，让用户有预期
  - **一起挂起**：以 `outcome: suspended` 结束（`interruptIds` 为空），恢复后各自用原 ID 接续。规范明确允许"因为下级提问而挂起的上级"不带 `interruptIds`，但没有明说自己没有提问的**兄弟**子 Agent 能否这样挂起，用之前要先确认所用框架的行为
- **恢复要一次答完**：`resume` 必须覆盖上一次运行的**全部** interrupt。如果 s2、s3 同时在等用户，前端要在两个窗口里分别收集答案，凑齐后一起提交；用户不想回答的，标为 `abandoned`

### 用户主动介入：协议没有，需要约定

用户看到 s2 方向跑偏了，想在 s2 窗口里说一句"只比较前三家"。子 Agent 没有问，用户主动说。

协议在这里是空白：`RunAgentInput` 里没有任何字段可以指定子 Agent；`forwardedProps` 协议不赋予任何含义；规范只把"已挂起的调用"定义为可以接续，正常结束的 `subagentRunId` 在之后的运行里不保证还有意义。

三种做法，按侵入程度从低到高：

**做法 A：运行结束后，定向追问（纯 AG-UI + 约定）**

用户在 s2 窗口里输入，前端发起一次**普通的新运行**，用 `forwardedProps` 告诉主 Agent 这条消息是给哪个子任务的：

```json
{
  "threadId": "t1",
  "runId": "r2",
  "messages": [
    "…完整历史…",
    { "id": "m9", "role": "user", "content": "只比较前三家",
      "metadata": { "app:subtask": "s2" } }
  ],
  "forwardedProps": { "app:target": { "subtask": "s2", "subagentRunId": "sa-2" } },
  "tools": [], "context": []
}
```

- `metadata["app:subtask"]` 让前端（包括刷新后）把这条用户消息显示在 s2 的窗口里
- `forwardedProps["app:target"]` 告诉主 Agent：这条消息要转给 s2。主 Agent 再派一个子 Agent 处理（新的 `subagentRunId`），前端在 `SUBTASKS` 里把它记为 s2 的又一次尝试
- 主 Agent 能看到这条消息，也就能决定 s3 要不要重写，这通常正是你想要的

**做法 B：运行中插话（侧通道）**

需要在运行中途纠偏时，走应用自己的接口，不发新运行：

```text
POST /api/runs/{runId}/subagents/{subagentRunId}/steer
{ "content": "只比较前三家" }
```

- Agent 框架把这句话注入到 s2 的上下文里（要框架支持 steering）
- 子 Agent 把这条用户消息作为 `role: "user"` 的 `TEXT_MESSAGE_*` 发回，带 `subagentRunId: "sa-2"`，前端就在 s2 窗口里看到它
- 后续输出继续走**当前这条**事件流
- 本站[实践](../../practice/interaction/#3-运行中插话)里的网关对主 Agent 做过同样的设计，这里只是把目标从"整个 Agent"细化到"某个子 Agent"
- 子 Agent 是远程 A2A Agent 时，能不能注入取决于对方是否接受"运行中追加消息"，A2A 规范只说**可以**（MAY），见[下文](#用户介入在-a2a-上怎么落地)

**做法 C：子 Agent 独立成会话**

每个子任务就是一个独立的 AG-UI 会话：自己的 `threadId`、自己的端点。主运行里只发生命周期事件和摘要，详情窗口单独连接子 Agent，等于一个完整的场景 1 对话窗口，想聊多久聊多久。

- 优点：子任务窗口的交互完全标准，不需要任何约定
- 代价：前端要开多条连接；子会话里发生的事，主 Agent 默认看不到，需要子 Agent 结束时回传摘要

**怎么选：**

| 情况 | 用 |
|---|---|
| 子 Agent 拿不准、需要审批 | 中断 / 恢复 |
| 用户偶尔要调整某个子任务 | 做法 A（推荐默认） |
| 子任务很长，必须中途纠偏，框架支持 steering | 做法 B |
| 子任务本身就是长期、高频交互的独立对话 | 做法 C |

## 主 Agent 和子 Agent 之间用什么协议

AG-UI 只管**前端 ↔ 主 Agent** 这一段。主 Agent 怎么和子 Agent 通信，AG-UI 不规定，取决于子 Agent 部署在哪：

```mermaid
flowchart LR
    FE["前端"] -- "AG-UI<br/>带 subagentRunId 的事件" --> P["主 Agent"]
    P -- "进程内<br/>函数调用 / 框架内部机制" --> S1["子 Agent<br/>同一框架"]
    P -- "A2A" --> S2["远程子 Agent<br/>别的服务、团队、厂商"]
    P -- "MCP（包装成工具）<br/>或 AG-UI（主 Agent 当客户端）" --> S3["其他形态"]
```

| 子 Agent 在哪 | 主 Agent ↔ 子 Agent | 例子 |
|---|---|---|
| 和主 Agent 在同一框架、同一进程 | **没有协议**：函数调用、共享内存、框架自己的消息传递 | LangGraph 子图、CrewAI 成员、Claude Agent SDK 的 subagent、OpenAI Agents SDK 的 handoff |
| 独立部署的服务，可能跨团队、跨厂商、跨框架 | **A2A**，这正是它要解决的问题 | 企业内部的"调研 Agent 服务"、合作方的 Agent |
| 被包装成工具，或本身对外讲 AG-UI | MCP（子 Agent 当工具），或 AG-UI（主 Agent 当客户端） | 少见：MCP 工具没有多轮和中间状态，AG-UI 是面向用户界面设计的 |

大多数多 Agent 应用属于第一种，主 Agent 和子 Agent 之间不经过任何协议。A2A 在**跨进程、跨组织边界**时才有必要。

不管是哪种，**前端看到的都是 AG-UI**：主 Agent（或网关）把从子 Agent 收到的东西翻译成带 `subagentRunId` 的 AG-UI 事件。

### A2A → AG-UI 的翻译

| 主 Agent 从 A2A 收到的 | 主 Agent 发给前端的 AG-UI |
|---|---|
| 发出 `SendStreamingMessage`，流里第一个事件是 Task | `SUBAGENT_STARTED` |
| Task 状态 `WORKING` + 状态消息 | 带 `subagentRunId` 的 `TEXT_MESSAGE_*`；进度写进子 Agent 的 `TASK` 活动 |
| Artifact 更新 | `TASK` 活动里的 `artifacts`；最终结果进 `run_subtask` 的 `TOOL_CALL_RESULT` |
| `INPUT_REQUIRED` / `AUTH_REQUIRED` | 带 `subagentRunId` 的 interrupt → `SUBAGENT_FINISHED`（`suspended`） |
| `COMPLETED` | `SUBAGENT_FINISHED`（`success`） |
| `FAILED` / `REJECTED` | `SUBAGENT_ERROR` |
| `CANCELED` | 用户停止导致的，不需要再发什么（整个运行已断开）；子 Agent 自己取消的，按 `SUBAGENT_ERROR` 处理 |
| （用户点停止） | 主 Agent 向子 Agent 发 `CancelTask`。规范说"会尝试取消，但不保证成功"，任务已到终止态时返回 `TaskNotCancelableError` |

ID 的对应关系由主 Agent 自己维护：

| AG-UI | A2A | 说明 |
|---|---|---|
| `subagentRunId` | `taskId` | 一次调用对应一个 A2A Task。不必相同，主 Agent 存一张映射表 |
| 子任务 `key`（如 `s2`） | `contextId` | 同一个子任务的多次调用（重试、追问）放在同一个 A2A 会话里，子 Agent 能看到之前的上下文 |

### 用户介入在 A2A 上怎么落地

AG-UI 这一段没有"发给某个子 Agent"的机制，但 A2A 那一段有：A2A 的消息可以带 `taskId` / `contextId`，接着已有的任务或会话继续。具体能做什么，取决于 A2A Task 当前的状态：

| A2A Task 状态 | 能不能往这个 Task 发消息 | A2A 规范原文 |
|---|---|---|
| `INPUT_REQUIRED` | **能**：带同一个 `taskId` 和 `contextId` 发新消息 | "The client continues the interaction by sending a new message with the same `taskId` and `contextId`." |
| `AUTH_REQUIRED` | 应当能 | Agent "SHOULD support receiving messages directed to the Task while the Task remains in `TASK_STATE_AUTH_REQUIRED`" |
| `WORKING` | **不一定**：由子 Agent 自己决定 | "Agents MAY accept additional messages for tasks in non-terminal states to enable multi-turn interactions." |
| 终止态（`COMPLETED` / `FAILED` / `CANCELED` / `REJECTED`） | **不能**，返回 `UnsupportedOperationError`；要在同一个 `contextId` 下开**新 Task** | "Once a task reaches a terminal state … it cannot restart. Any subsequent interaction related to that task, such as a refinement, must initiate a new task within the same `contextId`." |

`WORKING` 这一行最关键，规范在这里留了很多空白：

- 只说**可以**接受（MAY），没有要求
- **没有能力标志**：Agent Card 里的能力只有 `streaming`、`pushNotifications`、`extensions`、`extendedAgentCard`，无法事先知道对方支不支持
- **没有规定拒绝时返回什么错误码**
- **没有规定消息怎么送达**：是立刻注入正在进行的推理，还是排队等下一步，由实现决定

由此，场景 3 的几种介入方式落到 A2A 上是这样的：

```mermaid
flowchart TD
    U["用户在 s2 窗口里输入"] --> Q{"A2A Task 状态？"}
    Q -- "INPUT_REQUIRED<br/>（子 Agent 在问）" --> I["AG-UI：resume<br/>A2A：同 taskId + contextId 发消息<br/>AG-UI 侧复用同一个 subagentRunId"]
    Q -- "COMPLETED 等终止态" --> A["做法 A<br/>AG-UI：新运行 + forwardedProps 指定 s2<br/>A2A：同 contextId 开新 Task，referenceTaskIds 指向旧 Task<br/>AG-UI 侧用新的 subagentRunId"]
    Q -- "WORKING<br/>（还在跑）" --> W{"对方接受运行中<br/>追加消息吗？"}
    W -- "接受（事先约定或测试确认）" --> B["做法 B<br/>侧通道 steer → 主 Agent<br/>A2A：同 taskId 发消息"]
    W -- "不接受 / 不知道" --> X["只能等它结束后用做法 A<br/>或 CancelTask 后重新派发"]
```

几个细节：

- **两边的"接续"语义一致**。A2A 的 `INPUT_REQUIRED` 接续用同一个 `taskId`，AG-UI 的挂起接续用同一个 `subagentRunId`；A2A 终止态后只能开新 Task，AG-UI 结束过的调用也不保证还能接续。所以映射关系天然是"一个 `subagentRunId` 对应一个 `taskId`"
- **追问用 `referenceTaskIds`**。做法 A 在同一 `contextId` 下开新 Task 时，A2A 规范建议（SHOULD）在消息里用 `referenceTaskIds` 指向之前的 Task，子 Agent 据此知道"这是对上一份结果的修改"
- **第二条流**。做法 B 往 `WORKING` 的 Task 发消息，如果用的是 `SendStreamingMessage`，可能会开出第二条流。规范要求同一 Task 的所有活动流收到**相同顺序的相同事件**，关闭一条不影响其他。主 Agent 继续读原来那条流即可，新流可以直接关掉，注意不要把同一个事件翻译两遍
- **主 Agent 断线不等于子 Agent 停止**。A2A 的 Task 独立于连接存在，主 Agent 可以用 `SubscribeToTask` 重新订阅非终止态的 Task，但规范不保证补发断线期间的状态更新

**结论**：子 Agent 走 A2A 时，"子 Agent 提问"和"结束后追问"两条路在 A2A 一侧都有明确的规范支持；"运行中插话"能不能做，取决于子 Agent 的实现，规范允许但不保证，需要和对方事先约定。

## 前端怎么处理

在前面的 reducer 上加一张以 `subagentRunId` 为键的表：

```typescript
type SubagentRun = {
  id: string; name: string; description?: string
  parent?: string; parentToolCallId?: string
  status: "running" | "done" | "failed" | "waiting" | "abandoned"
  result?: any; error?: string
}
const subagents = new Map<string, SubagentRun>()

case "SUBAGENT_STARTED": {
  const prev = subagents.get(ev.subagentRunId)
  if (prev?.status === "waiting") { prev.status = "running"; break }   // 接续挂起的调用
  subagents.set(ev.subagentRunId, { id: ev.subagentRunId, name: ev.name,
    description: ev.description, parent: ev.parentSubagentRunId,
    parentToolCallId: ev.parentToolCallId, status: "running" })
  break
}
case "SUBAGENT_FINISHED": {
  const s = subagents.get(ev.subagentRunId)!
  s.status = ev.outcome?.type === "suspended" ? "waiting" : "done"
  s.result = ev.result
  break
}
case "SUBAGENT_ERROR":
  Object.assign(subagents.get(ev.subagentRunId)!, { status: "failed", error: ev.message })
  break
case "RUN_ERROR":
  for (const s of subagents.values()) if (s.status === "running") s.status = "abandoned"
  break

// 所有生成消息的事件：把 ev.subagentRunId 记到消息上
case "TEXT_MESSAGE_START":
  messages.push({ id: ev.messageId, role: ev.role, content: "",
                  ...(ev.subagentRunId && { subagentRunId: ev.subagentRunId }) })
  break
```

子任务列表的每一行 = `SUBTASKS` 活动的一项 + `subagents.get(item.subagentRunId)` 的状态 + 带该 `subagentRunId` 的 `TASK` 活动的进度。

## 兼容性

- **老客户端会在 `SUBAGENT_*` 上直接解码失败**：这是未知的事件类型，客户端无法自行过滤。如果有老客户端，Agent 就不能给它们发生命周期事件
- **只加 `subagentRunId` 是安全的**：未知字段会被忽略。所以"只带归属、不发生命周期事件"可以作为过渡（规范允许，客户端必须接受）
- TS SDK 为老 Agent 提供了兼容层：去掉发出消息上的 `subagentRunId`，丢掉收到的生命周期事件。用了它，前端看到的就是一条拍平、没有归属的流，这个场景做不了

## 小结

- 协议只管**归属**：`SUBAGENT_*` 生命周期 + 事件和消息上的 `subagentRunId`；拆分、调度由 Agent 自己做
- 子任务列表用主 Agent 的 `SUBTASKS` 活动（含未开始的项）；状态以生命周期事件为准；进度来自子 Agent 自己的 `TASK` 活动
- 详情窗口 = 按 `subagentRunId` 过滤的同一个消息列表；Agent 侧要打开归属（如 LangGraph 的 `attributed`）
- 子 Agent 失败只结束它自己；结果经 `run_subtask` 的工具结果回到主 Agent
- 子 Agent **请求**介入走中断 / 恢复：问题按 `subagentRunId` 进窗口，接续复用同一 ID，要等整个运行结束才送达，恢复要一次答完
- 用户**主动**找子 Agent 说话，协议没有对应机制：默认用"新运行 + `forwardedProps` 指定目标"，需要中途纠偏再加侧通道
- 主 Agent 和子 Agent 之间，AG-UI 不管：同一框架内没有协议，跨服务时用 A2A。A2A 的 `INPUT_REQUIRED` 接续和终止态后在同一 `contextId` 下开新 Task 都有规范；往 `WORKING` 的 Task 追加消息只是 MAY，没有能力标志
