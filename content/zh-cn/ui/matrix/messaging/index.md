---
title: "Matrix 即时通讯功能"
linkTitle: "即时通讯功能"
weight: 20
date: 2026-12-03
description: >
  一个 IM 应用需要的功能在 Matrix 里分别是什么：消息类型、富文本、回复、线程、编辑、表情回应、提及、输入状态、已读、撤回、文件，以及消息怎么一层层组织成会话
---

> 依据：[Client-Server API v1.19](https://spec.matrix.org/v1.19/client-server-api/) 及 [matrix-spec 仓库](https://github.com/matrix-org/matrix-spec/tree/main/content/client-server-api/modules)中各模块的源文件，2026-12 查阅。

## 总览

| IM 功能 | Matrix 机制 | 自哪个版本 |
|---|---|---|
| 发文本、图片、文件、语音、视频 | `m.room.message` + `msgtype` | 一开始就有 |
| 富文本 | `format: "org.matrix.custom.html"` + `formatted_body` | 一开始就有 |
| 程序发出的消息 | `msgtype: "m.notice"` | 一开始就有 |
| 回复某条消息 | `m.relates_to.m.in_reply_to` | 一开始就有，v1.13 去掉回复回退文本 |
| 线程（话题楼） | `rel_type: "m.thread"` | v1.4 |
| 编辑 | `rel_type: "m.replace"` + `m.new_content` | v1.4 |
| 表情回应 | `m.reaction` 事件，`rel_type: "m.annotation"` | v1.7 |
| 通用引用 | `rel_type: "m.reference"` | v1.5 |
| @某人、@全体 | `m.mentions`（`user_ids`、`room`） | v1.7 起改版，v1.17 移除旧规则 |
| 正在输入 | `m.typing` 临时事件 | 一开始就有 |
| 已读 | `m.receipt`：`m.read`、`m.read.private`、按线程区分 | 私有回执和线程回执 v1.4 |
| 撤回 | `m.room.redaction` | 一开始就有 |
| 投票 | MSC3381 已通过，但依赖可扩展事件，**还不在规范里** | — |

## 消息类型

`m.room.message` 必须有 `msgtype` 和纯文本 `body`。客户端不认识某种 `msgtype` 时，应当显示 `body`。

| `msgtype` | 用途 |
|---|---|
| `m.text` | 普通文本 |
| `m.notice` | 自动发出的通知，**用于机器人** |
| `m.emote` | 动作（"/me 挥手"） |
| `m.image` / `m.file` / `m.audio` / `m.video` | 媒体：`url` 是 `mxc://` 地址，先上传到媒体仓库 |
| `m.location` | 位置 |

**`m.notice` 对 Agent 很重要。** 规范对它的要求是：客户端要用有别于普通消息的方式显示它，并且**绝不能自动回复 `m.notice`**，以免两个自动程序互相回复、陷入死循环。Agent 发的消息用不用 `m.notice`，是群聊设计里的一个关键选择，见[三个场景](../scenarios/#防止-agent-互相刷屏)。

富文本：`m.text`、`m.emote`、`m.notice` 和几种媒体类型都可以带 `format: "org.matrix.custom.html"` 和 `formatted_body`。规范列出了允许的 HTML 标签。Agent 的 Markdown 输出要先转成这个 HTML 子集，同时保留纯文本 `body`。

## 关联关系：`m.relates_to`

回复、线程、编辑、表情回应都靠事件内容里的 `m.relates_to` 指向另一条事件：

```mermaid
flowchart LR
    Root["$root<br/>m.text：'谁能做个 PPT？'"]
    R1["回复<br/>m.in_reply_to → $root"] --> Root
    T1["线程消息<br/>rel_type: m.thread → $root"] --> Root
    T2["线程消息<br/>rel_type: m.thread → $root"] --> Root
    E1["编辑<br/>rel_type: m.replace → $root"] --> Root
    X1["表情回应 👍<br/>rel_type: m.annotation → $root"] --> Root
```

- 加密房间里，`m.relates_to` 必须放在**明文**部分，服务器才能做聚合
- 服务器把部分关联关系**聚合**到原事件的 `unsigned.m.relations` 里（按 `rel_type` 分组），客户端不用自己去找
- `GET /rooms/{roomId}/relations/{eventId}` 可以列出指向某事件的所有关联事件

### 回复

```json
"m.relates_to": { "m.in_reply_to": { "event_id": "$root" } }
```

- 回复不用 `rel_type`，而是 `m.in_reply_to`
- 以前回复要在正文里引用原文（回退文本），v1.13 起不再产生，但客户端仍应在显示前去掉旧消息里的回退文本
- v1.16 起，客户端不再自动把被回复者加入提及；需要提醒对方时，显式写进 `m.mentions`

### 线程

```json
"m.relates_to": {
  "rel_type": "m.thread",
  "event_id": "$root",
  "is_falling_back": true,
  "m.in_reply_to": { "event_id": "$最近一条线程消息" }
}
```

- 线程里**所有消息都直接指向根消息**，所以线程**不能嵌套**
- `is_falling_back: true` 加上 `m.in_reply_to`，让不支持线程的客户端把它显示成一条普通回复
- 服务器聚合：根消息的 `unsigned.m.relations["m.thread"]` 里有 `latest_event`、`count`、`current_user_participated`
- `GET /rooms/{roomId}/threads` 列出房间里所有线程
- 不能从一条本身带 `m.relates_to` 的消息开线程，服务器应当拒绝

线程对 Agent 很有用：**一个任务一个线程**。线程根是任务，线程里是这个任务的全部来回，和房间主时间线互不干扰。见[三个场景](../scenarios/)。

### 编辑

```json
{
  "msgtype": "m.text",
  "body": "* 修改后的内容",
  "m.new_content": { "msgtype": "m.text", "body": "修改后的内容" },
  "m.relates_to": { "rel_type": "m.replace", "event_id": "$original" }
}
```

有效的编辑必须同时满足：

- 和原消息同一房间、同一发送者、同一事件类型
- 原消息不是状态事件，也不能本身就是一次编辑（编辑总是指向最初那条）
- 带 `m.new_content`

显示规则：客户端显示**最新的**一次有效编辑；服务器在聚合里给出最新的一次（按 `origin_server_ts`，同时间戳取 `event_id` 字典序最大的），**不会改写原消息的 `content`**。

**每次编辑都是一条新的、永久保存的事件。** 规范允许多次编辑，但没有对频率做任何规定。用编辑来模拟流式输出（每几百毫秒编辑一次），一条回复就会产生几十上百个事件，见 [Agent 接入](../bots/#流式输出没有标准做法)。

### 表情回应

```json
{
  "type": "m.reaction",
  "content": { "m.relates_to": { "rel_type": "m.annotation", "event_id": "$msg", "key": "👍" } }
}
```

- 同一个用户对同一条消息、同一个 `key` 只能回应一次（服务器返回 `M_DUPLICATE_ANNOTATION`）
- 表情回应不能编辑，只能撤回再发
- 服务器**不聚合**表情回应

表情回应可以作为轻量的人机交互：比如 Agent 在消息上加 ⏳ 表示"收到，处理中"，完成后撤回换成 ✅；或者让用户用 👍 / 👎 表示同意。

### 通用引用

`rel_type: "m.reference"` 表示"指向另一条事件"，规范不赋予任何含义。适合自定义关系，比如"这条结果消息对应那条任务消息"。

## 提及

```json
"m.mentions": { "user_ids": ["@agent-ppt:corp.cn"] }
```

- `user_ids`：提到了谁；`room: true`：@全体
- 推送规则据此判断是否提醒用户（`.m.rule.is_user_mention`、`.m.rule.is_room_mention`）。v1.17 起，基于消息正文匹配名字的旧规则被移除，**只有写进 `m.mentions` 才算提及**
- 规范建议每条消息都带 `m.mentions`（没有提及就给空对象），用户不应该提及自己

对 Agent 的意义：**`m.mentions` 是"这条消息是不是在叫我"的标准判断依据**，比解析正文里的 `@名字` 可靠。这是群聊里 Agent 触发规则的基础。

## 输入状态

```text
PUT /_matrix/client/v3/rooms/{roomId}/typing/{userId}
{ "typing": true, "timeout": 30000 }
```

- 收到 `m.typing` 时，客户端用其中的 `user_ids` **整体替换**当前"正在输入"的名单
- 规范建议超时不超过 20 到 30 秒；持续输入时，在超时前约 5 秒再发一次续上
- 停止输入要再发一次请求（`typing: false`）

对 Agent：这是 Matrix 里唯一标准的"我正在处理"信号。几乎所有 Matrix 上的 AI Bot 都用它代替流式输出。长任务要定时续发。

## 已读

| 回执 | 含义 |
|---|---|
| `m.read` | 读到了这里，其他成员可见 |
| `m.read.private` | 读到了这里，只有自己可见，服务器不能转发给别人 |

- 回执可以按线程分开：不带 `thread_id`（不分线程）、`thread_id: "main"`（主时间线）、`thread_id: "$线程根"`
- 规范要求用户要"做了点什么"才算已读；客户端不应该给自己发的消息发已读回执

对 Agent：Agent 可以发 `m.read` 表示"我看到了"，在它开始输入之前给用户一个反馈。

## 撤回

`m.room.redaction` 撤回一条事件：服务器去掉协议不需要的所有字段（内容基本清空），并在 `unsigned.redacted_because` 里附上撤回事件。客户端收到撤回事件时，也应当在本地做同样的处理。

撤回原消息后，它的编辑不再显示；撤回最新一次编辑，则退回到上一次编辑。

## 文件

文件先上传到 homeserver 的媒体仓库，得到 `mxc://server/mediaId` 地址，再用 `m.file`、`m.image` 等消息发进房间。Agent 生成的 PPT 这类产物，发一条 `m.file` 消息即可，所有客户端都能下载。

## 消息怎么组织成会话

前面各节讲的是单个功能。这一节把它们串起来：参与者发出的一条消息（一个事件），经过哪几层组织，最后变成用户看到的聊天界面。

协议只规定到"房间"和"关联"为止；再往上的房间列表、未读排序、消息分组显示，大部分是**客户端**按约定拼出来的。

```mermaid
flowchart BT
    E["① 事件 event<br/>一条消息：event_id、sender、content"]
    R["② 关联 relations<br/>回复、编辑、表情回应、引用<br/>挂在另一个事件上"]
    T["③ 线程 thread<br/>以一条根消息为起点的子时间线"]
    TL["④ 时间线 timeline<br/>房间里事件的顺序（底层是 DAG）"]
    RM["⑤ 房间 room<br/>时间线 + 当前状态（名称、成员、权限）"]
    RL["⑥ 房间列表<br/>私聊 / 群聊 / 收藏 / Space 分组<br/>按最近活动排序，带未读数"]
    UI["⑦ 客户端呈现<br/>同一发送者合并、日期分隔、<br/>应用编辑、显示回应和已读头像"]
    E --> R --> T --> TL --> RM --> RL --> UI
    E --> TL
```

### ① 事件：最小单位

一条消息就是一个 `m.room.message` 事件：

```json
{
  "event_id": "$a1", "type": "m.room.message", "room_id": "!r:example.org",
  "sender": "@alice:example.org", "origin_server_ts": 1764720000000,
  "content": { "msgtype": "m.text", "body": "明天开会吗？" }
}
```

- 事件**属于且只属于一个房间**，没有脱离房间存在的消息
- 发出后**不可变**。编辑、撤回、回应都是**新的事件**，通过关联指向它

### ② 关联：把事件挂到另一个事件上

| 关联 | 写法 | 呈现效果 |
|---|---|---|
| 回复 | `m.in_reply_to: {event_id}` | 新消息上方显示一段引用 |
| 线程 | `rel_type: m.thread`，指向根消息 | 进入线程面板，不出现在主时间线 |
| 编辑 | `rel_type: m.replace` | 原消息显示**最新内容**，标"已编辑" |
| 表情回应 | `rel_type: m.annotation`，`key: "👍"` | 原消息下方显示"👍 3" |
| 引用 | `rel_type: m.reference` | 只表示关联，没有固定显示方式 |
| 撤回 | `m.room.redaction` 事件（不走 `m.relates_to`） | 原消息内容被抹掉，显示"消息已撤回" |

服务器会把线程摘要、最新一次编辑、引用**聚合**进原事件的 `unsigned.m.relations`，客户端拿到原消息就知道"它被编辑过""它下面有 5 条线程回复"；表情回应服务器不聚合，由客户端从时间线里统计，或通过 `/relations` 接口查询。各关联的细节见上文[关联关系](#关联关系mrelates_to)。

### ③ 线程：房间里的子对话

- 一条普通消息被以 `m.thread` 回复后，就成了**线程根**
- 线程里的消息在逻辑上组成一条单独的子时间线，客户端把它们从主时间线里拿掉，放进侧边的线程面板
- `/threads` 接口列出房间里所有线程根
- 线程**不能嵌套**；已读回执和未读数可以按线程分开计算

### ④ 时间线：事件怎么排序

- **底层是有向无环图（DAG）**：每个事件用 `prev_events` 指向它之前的事件。联邦环境下多台服务器可能同时产生事件，历史是图而不是一条线
- **客户端看到的是一条线**：服务器把图压平成自己的顺序（stream order），通过 `/sync` 推给客户端
- **`origin_server_ts` 只用于显示时间，不用于排序**：各服务器的时钟不可信，以服务器给的顺序为准
- **分段加载**：
  - `/sync` 每次只给每个房间最近的一段；有缺口时带 `limited: true` 和往回翻用的 `prev_batch` 令牌
  - 用户往上滚动时，客户端用 `/messages?dir=b&from=<prev_batch>` 一页页往回取
  - 跳到某条消息时用 `/context/{eventId}` 取它前后的内容

### ⑤ 房间：时间线加当前状态

呈现时还要用到房间的**状态事件**：

| 呈现需要的 | 来自 |
|---|---|
| 房间名、头像、话题 | `m.room.name`、`m.room.avatar`、`m.room.topic`；没有房间名时，客户端用几个成员的名字拼一个（"Alice、Bob 和其他 3 人"） |
| 发送者的昵称、头像 | `m.room.member`：显示的是**发消息那一刻**的成员信息 |
| 谁能发言、能否撤回别人的消息 | `m.room.power_levels` |
| 是否加密 | `m.room.encryption` |

### ⑥ 房间列表：用户的"会话列表"

协议里**没有"会话列表"对象**，它是客户端算出来的：

| 列表上的信息 | 来源 |
|---|---|
| 有哪些会话 | `/sync` 返回的已加入、被邀请、已离开的房间 |
| 哪些是私聊 | 账号数据 `m.direct`（客户端约定） |
| 收藏、低优先级 | 账号数据 `m.tag` |
| 分组 | Space：`m.space.child` 组成的房间树 |
| 未读数、@我的数 | `/sync` 里服务器按推送规则算出的 `unread_notifications`（以及按线程的计数），加上用户自己的已读回执 |
| 读到哪里 | `m.fully_read`（"读到这里"分隔线）、`m.receipt`（已读回执） |
| 排序 | **客户端决定**，通常按最近活动；Matrix 2.0 的滑动同步让服务器帮忙排序和分页 |

### ⑦ 客户端呈现：最后一步加工

1. **过滤**：编辑、表情回应、线程内消息从主时间线拿掉，合并到原消息上或放进线程面板
2. **应用编辑**：原消息显示最新一次编辑的内容，标"已编辑"
3. **显示撤回**：被撤回的消息显示成占位符
4. **合并与分隔**：同一发送者连续的消息合成一组，只显示一次头像；跨天插入日期分隔线
5. **附加信息**：回复的引用块、表情回应计数、已读头像、"正在输入"（`m.typing`）
6. **不认识的事件**：自定义事件类型和不认识的 `msgtype` 退回显示 `body`，或者隐藏

### 一个完整的例子

房间 `!team` 的时间线（服务器顺序）：

```text
$1  alice  m.text  "明天开会吗？"
$2  bob    m.text  "开，10 点"            m.in_reply_to → $1
$3  carol  m.reaction 👍                   m.annotation → $2
$4  bob    m.text  "* 开，10 点半"          m.replace → $2
$5  dave   m.text  "议程是什么？"            m.thread → $2
$6  bob    m.text  "见文档"                 m.thread → $2
$7  alice  m.room.name "周会群"            （状态事件）
```

客户端呈现为：

```text
┌ 周会群 ───────────────────────────────┐
│ Alice   明天开会吗？                    │
│ Bob     ┃ Alice：明天开会吗？           │
│         开，10 点半（已编辑）            │
│         👍 1      💬 2 条线程回复        │
│ ── Alice 把房间名改为"周会群" ──        │
└────────────────────────────────────────┘
线程面板（点开 $2）：Dave "议程是什么？"、Bob "见文档"
```

### 和 AG-UI 对照

| | Matrix | AG-UI |
|---|---|---|
| 最小单位 | 事件，不可变 | 消息，可以被流式追加、被快照整体替换 |
| 修改 | 再发一条关联事件 | `TEXT_MESSAGE_CONTENT` 增量追加，或 `MESSAGES_SNAPSHOT` 整体替换 |
| 往上组织 | 关联 → 线程 → 时间线 → 房间 → 房间列表 | 消息列表 → 线程（`threadId`），没有房间列表 |
| 排序依据 | 服务器给的顺序 | 事件流的顺序 |
