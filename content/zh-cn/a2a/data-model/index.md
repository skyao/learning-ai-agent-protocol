---
title: "A2A 数据模型"
linkTitle: "数据模型"
weight: 40
date: 2026-12-04
description: >
  Task、TaskStatus、Message、Part、Artifact、流式事件的字段，以及 JSON 的写法约定
---

> 字段以 `specification/a2a.proto`（包名 `lf.a2a.v1`）为准。下表用 JSON 的 camelCase 写法；"必填"指 proto 中标了 `REQUIRED` 的字段。

## Task

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `id` | string | 是 | 服务端生成的任务 ID |
| `contextId` | string | | 所属会话 |
| `status` | TaskStatus | 是 | 当前状态 |
| `artifacts` | Artifact[] | | 产物 |
| `history` | Message[] | | 交互过程中的消息；不保证所有消息都被保存 |
| `metadata` | object | | 任意键值 |

## TaskStatus

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `state` | TaskState | 是 | 见[任务生命周期](../tasks/) |
| `message` | Message | | 附带的说明，如"需要补充出发地"、进度说明 |
| `timestamp` | string | | ISO 8601，UTC |

## Message

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `messageId` | string | 是 | 发送方生成；Agent 可以用它识别重复消息 |
| `contextId` | string | | 所属会话 |
| `taskId` | string | | 所属任务；客户端带上表示继续这个任务 |
| `role` | Role | 是 | `ROLE_USER`（客户端发）或 `ROLE_AGENT`（远程 Agent 发） |
| `parts` | Part[] | 是 | 至少一个 |
| `metadata` | object | | 任意键值；扩展的数据通常放这里，键是扩展 URI |
| `extensions` | string[] | | 这条消息用到的扩展 URI |
| `referenceTaskIds` | string[] | | 引用的其他任务 |

## Part

Part 是最小的内容单元。1.0 里它是**一个对象、四选一的内容字段**，不再分 TextPart、FilePart、DataPart 三种类型：

| 字段 | 说明 |
|---|---|
| `text` | 文本 |
| `raw` | 文件的原始字节，JSON 里是 base64 字符串 |
| `url` | 指向文件内容的 URL |
| `data` | 任意 JSON 值（对象、数组、字符串、数字、布尔、null） |
| `mediaType` | 媒体类型，如 `image/png`、`application/json` |
| `filename` | 文件名 |
| `metadata` | 任意键值 |

`text`、`raw`、`url`、`data` 只能出现一个。几个例子：

```json
{"text": "北京今天晴"}
{"raw": "iVBORw0KGgo...", "filename": "input.png", "mediaType": "image/png"}
{"url": "https://storage.example.com/out.png?token=xyz", "filename": "out.png", "mediaType": "image/png"}
{"data": {"city": "北京", "temp": 3}, "mediaType": "application/json"}
```

小文件可以用 `raw` 直接内联，大文件用 `url` 给一个下载地址。

## Artifact

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `artifactId` | string | 是 | 在任务内唯一 |
| `name` | string | | 人看的名字；修订版应该沿用同一个名字 |
| `description` | string | | 说明 |
| `parts` | Part[] | 是 | 至少一个 |
| `metadata` | object | | 任意键值 |
| `extensions` | string[] | | 用到的扩展 URI |

一个任务可以有多个产物，比如一份报告和一张图表。

## 流式事件

### TaskStatusUpdateEvent

| 字段 | 必填 | 说明 |
|---|---|---|
| `taskId` | 是 | |
| `contextId` | 是 | |
| `status` | 是 | 新的 TaskStatus |
| `metadata` | | |

0.3 里有一个 `final` 字段表示"这是最后一个事件"，1.0 删掉了：流在任务进入终态（或中断态）时关闭，看状态就知道。

### TaskArtifactUpdateEvent

| 字段 | 必填 | 说明 |
|---|---|---|
| `taskId` | 是 | |
| `contextId` | 是 | |
| `artifact` | 是 | 产物（或产物的一块） |
| `append` | | 为 `true` 时，把这块内容追加到之前发过的同一个 `artifactId` 的产物后面 |
| `lastChunk` | | 为 `true` 时，这是这个产物的最后一块 |
| `metadata` | | |

一个大产物（比如一篇长报告）可以分多块流式发出，客户端按 `artifactId` 拼起来。

### StreamResponse

流式接口和推送通知用同一个外壳，里面**恰好有一个**字段：

```json
{"task": { ... }}
{"message": { ... }}
{"statusUpdate": { ... }}
{"artifactUpdate": { ... }}
```

`SendMessage` 的非流式响应也是类似的外壳，二选一：`{"task": ...}` 或 `{"message": ...}`。

## 一个完成的任务

```json
{
  "task": {
    "id": "43667960-d455-4453-b0cf-1bae4955270d",
    "contextId": "c295ea44-7543-4f78-b524-7a38915ad6e4",
    "status": {"state": "TASK_STATE_COMPLETED", "timestamp": "2026-03-15T12:05:00.000Z"},
    "artifacts": [{
      "artifactId": "9b6934dd-37e3-4eb1-8766-962efaab63a1",
      "name": "processed_image_with_faces.png",
      "parts": [{
        "url": "https://storage.example.com/processed/output.png?token=xyz",
        "filename": "output.png",
        "mediaType": "image/png"
      }]
    }]
  }
}
```

改编自规范 6.7 节"文件交换"的例子。

## JSON 的写法约定

| 约定 | 规则 |
|---|---|
| 字段名 | camelCase（proto 里是 snake_case：`context_id` → `contextId`） |
| 枚举值 | 按 ProtoJSON，写 proto 里的全名：`"TASK_STATE_INPUT_REQUIRED"`、`"ROLE_USER"` |
| 多态 | 用 JSON 成员名区分类型：Part 看有 `text` 还是 `url`，StreamResponse 看有 `task` 还是 `statusUpdate`。**没有 `kind` 字段** |
| 时间 | ISO 8601、UTC、以 `Z` 结尾，建议毫秒精度：`2026-10-28T10:30:00.000Z` |
| 可选字段 | 没有值就省略 |
| 未知字段 | 应该忽略，以便向前兼容 |
| 必填数组 | 至少一个元素 |

### 和 0.3 的写法对照

很多网上的资料和旧 SDK 还是 0.3 的写法，读的时候要分清：

| | 0.3 | 1.0 |
|---|---|---|
| 状态值 | `"completed"`、`"input-required"` | `"TASK_STATE_COMPLETED"`、`"TASK_STATE_INPUT_REQUIRED"` |
| 角色 | `"user"`、`"agent"` | `"ROLE_USER"`、`"ROLE_AGENT"` |
| 文本 Part | `{"kind": "text", "text": "..."}` | `{"text": "..."}` |
| 文件 Part | `{"kind": "file", "file": {"name": ..., "mimeType": ..., "fileWithBytes": ...}}` | `{"raw": ..., "filename": ..., "mediaType": ...}`，或用 `url` 代替 `raw` |
| 结构化数据 Part | `{"kind": "data", "data": {...}}` | `{"data": ...}`（可以是任意 JSON 值） |
| 流式事件 | `{"kind": "status-update", "taskId": ..., "status": ...}` | `{"statusUpdate": {"taskId": ..., "status": ...}}` |

这张表的 0.3 写法取自规范附录 A.2 的迁移说明。
