---
title: "Matrix 即时通讯功能"
linkTitle: "即时通讯功能"
weight: 20
date: 2026-12-03
description: >
  一个 IM 应用需要的功能在 Matrix 里分别是什么：消息类型、富文本、回复、线程、编辑、表情回应、提及、输入状态、已读、撤回、文件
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
