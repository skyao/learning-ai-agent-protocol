---
title: "MCP Apps 草案中的新内容"
linkTitle: "草案中的新内容"
weight: 45
date: 2026-12-04
description: >
  稳定版 2026-01-26 之后，规范草案新增的内容：App 提供的工具、与 WebMCP 互通、下载文件、View 主动请求关闭、渲染方式放宽、元数据位置；以及和 MCP 2026-07-28 的关系
---

> 依据：[ext-apps](https://github.com/modelcontextprotocol/ext-apps) 仓库 `specification/draft/apps.mdx` 与 `specification/2026-01-26/apps.mdx` 的对比（2026-11-25 的 main 分支）。草案的内容可能还会改。

## 版本状况

| 版本 | 状态 |
|---|---|
| `2026-01-26` | **Stable**，当前正式版本 |
| draft | 持续修改中，篇幅已从稳定版的约 59 KB 增长到约 98 KB |

按 MCP 的[扩展生命周期](../../../mcp/extensions/#生命周期)，Stable 扩展的行为在一个核心协议版本内是固定的，修改先积累在草案里，随核心协议的新版本一起生效。

## 新增一览

| 新内容 | 类型 | 一句话 |
|---|---|---|
| [App 提供的工具](#app-提供的工具) | 新能力 | View 注册自己的工具，宿主和模型可以调用 |
| [WebMCP 互通](#和-webmcp-互通) | 新能力 | App 工具和浏览器的 `document.modelContext` 双向映射 |
| [`ui/download-file`](#下载文件) | View → 宿主请求 | 请宿主下载一个文件 |
| [`ui/notifications/request-teardown`](#view-主动请求关闭) | View → 宿主通知 | View 请宿主关闭自己 |
| [渲染方式放宽](../communication/#怎么渲染) | 要求调整 | 不再强制双层 iframe，只规定安全要求 |
| [元数据位置](../resources-and-tools/#元数据放在哪) | 澄清 | `_meta.ui` 可以放在列表条目或读取结果里 |
| 宿主能力 `downloadFile` | 新能力字段 | 宿主声明支持下载 |

## App 提供的工具

稳定版里只有一个方向：**View 调用 Server 的工具**（经宿主代理，`app.callServerTool()`）。草案加了反方向：**宿主和模型调用 View 自己注册的工具**。

### 为什么

没有这个能力时，View 对模型是**不透明的**：宿主把它渲染在沙箱 iframe 里，并不保证能访问它的内部（View 可能还嵌了跨源 iframe，DOM 访问也不是宿主和 View 之间的协议内容）。模型看不到界面状态，也不知道界面支持哪些操作。

有了它，View 就有了语义接口：

- 模型用 `tools/list` 发现 View 能做什么
- 模型用工具查询界面状态（如 `get_board_state`）
- 模型用工具执行操作（如 `make_move`）
- View 返回结构化数据，不用宿主去解读渲染结果

这是"拉"的方式，和已有的"推"的方式 `ui/update-model-context`（View 主动告诉模型发生了什么）互补。

### 怎么用

View 在 `ui/initialize` 里声明 `appCapabilities.tools`（可带 `listChanged`），然后用 SDK 注册：

```typescript
import { App } from "@modelcontextprotocol/ext-apps";
import { z } from "zod";

const app = new App(/* ... */);

const moveTool = app.registerTool(
  "tictactoe_move",
  {
    description: "Make a move in the tic-tac-toe game",
    inputSchema: z.object({
      position: z.number().int().min(0).max(8),
      player: z.enum(["X", "O"]),
    }),
    annotations: { readOnlyHint: false },
  },
  async (params) => {
    const newBoard = makeMove(params.position, params.player);
    return {
      content: [{ type: "text", text: `Move made at position ${params.position}` }],
      structuredContent: { board: newBoard, winner: checkWinner(newBoard) },
    };
  },
);
```

（根据草案的示例简化。）

| 注册字段 | 说明 |
|---|---|
| `name` | 必填 |
| `description` | 给 Agent 看的说明 |
| `inputSchema`、`outputSchema` | 用 Standard Schema（如 zod），序列化成 JSON Schema 出现在 `tools/list` 里 |
| `annotations` | MCP 工具注解，如 `readOnlyHint` |

也可以不用 SDK，直接实现 `oncalltool`、`onlisttools`。工具可以 `enable()`、`disable()`、`update()`，变化时 View 发 `notifications/tools/list_changed`。

### 方向对比

| 方向 | 调用 | 需要的能力 |
|---|---|---|
| View → 宿主 → Server（稳定版已有） | `app.callServerTool("get_weather", {...})` | 宿主的 `serverTools` |
| 宿主 / 模型 → View（草案新增） | `bridge.sendCallTool({name: "tictactoe_move", ...})` | View 的 `tools` |

View 工具的生命周期受界面渲染限制；可能超出一次渲染的长时间工作，草案说可以用 MCP Tasks 包装。

### 安全

View 工具跑在不可信的沙箱里。规范列出的考虑：

- 工具描述可能误导模型
- 需要命名空间，避免和 Server 的工具重名
- 限制工具数量和执行时间
- 记录 View 工具的调用
- 有副作用的工具要用户确认

## 和 WebMCP 互通

**WebMCP** 是 W3C 孵化中的提案：网页通过 `document.modelContext.registerTool()` 把 JavaScript 函数暴露成工具，供浏览器里的 Agent 调用。草案说它和"App 提供的工具"是**同一种能力的两个入口**，规定 SDK 要双向打通：

| 方向 | 做法 |
|---|---|
| Apps → WebMCP | 文档提供了 `document.modelContext` 时，SDK **应该**把 `registerTool()` 注册的工具镜像过去，这样支持 WebMCP 的宿主也能用 |
| WebMCP → Apps | 页面在 `document.modelContext` 上注册的工具，SDK **应该**通过 App 的 `tools/list`、`tools/call` 提供出去，并代 View 声明 `tools` 能力 |

避免重复暴露：

- SDK 不得把工具回送到它来的那个入口
- 宿主如果两个入口都能发现某个 View 的工具，**每个 View 只能用一个入口**，推荐用原生 WebMCP
- SDK 不得暴露属于页面其他 frame 的工具

WebMCP 工具描述到 MCP `Tool` 的映射：`name`（须符合 `[A-Za-z0-9_.-]{1,128}`）原样保留；`title` 非空时保留；`description` 必须是字符串；`inputSchema` 强制 `type: "object"`，缺省时用空对象 Schema。

## 下载文件

`ui/download-file`：View 请宿主下载一个文件，内容用 MCP 的内嵌资源（`type: "resource"`）表示，资源的 `uri` 用来建议文件名。

```typescript
{
  method: "ui/download-file",
  params: {
    contents: [{
      type: "resource",
      resource: {uri: "file:///export.json", mimeType: "application/json", text: "{ ... }"}
    }]
  }
}
```

也可以用资源链接（`type: "resource_link"`，带 `uri`、`name`、`mimeType`），由宿主自己去取。成功返回空结果，被拒绝或失败返回错误。

为什么需要：View 所在的沙箱 iframe **没有设置 `allow-downloads`**，不能直接下载文件，所以导出图表、数据这类功能要经宿主中转。宿主的行为：

- 下载前**应该**弹确认框
- 内嵌资源用 `uri` 的最后一段作文件名，并清理文件名防止路径穿越
- 可以按安全策略、文件大小或用户偏好拒绝

宿主通过 `hostCapabilities.downloadFile` 声明支持。

## View 主动请求关闭

`ui/notifications/request-teardown`：View 请宿主把自己关掉，比如用户点了界面上的"完成"按钮。

- 宿主可以推迟或忽略
- 宿主接受时，必须走正常的关闭流程：先给 View 发 `ui/resource-teardown`，**应该**等 View 响应后再销毁

稳定版里只有宿主能发起关闭。

## 和 MCP `2026-07-28` 的关系

MCP 核心在 `2026-07-28` 变成了无状态协议（去掉 `initialize` 握手，每个请求带协议版本和能力），对 MCP Apps 的影响分两层：

| 通道 | 影响 |
|---|---|
| **宿主 ↔ MCP Server** | 能力协商的位置变了：宿主在每个请求的 `_meta` 里声明 `io.modelcontextprotocol/ui`，Server 在 `server/discover` 里声明。MCP Apps 规范的示例还没更新，仍是 `initialize` 写法，见[能力协商](../resources-and-tools/#能力协商) |
| **View ↔ 宿主**（iframe 里的 postMessage） | **不受影响**。这条通道有自己的 `ui/initialize` / `ui/notifications/initialized` 握手和 `protocolVersion`，是 MCP Apps 自己定义的，不是 MCP 核心的握手 |

SDK 方面，ext-apps 2.x 基于 MCP TypeScript SDK 2.x，错误码已和 `2026-07-28` 对齐（资源不存在用 `-32602`）；迁移文档强调 `ui/*` 消息在 1.x 和 2.x 之间逐字节相同。
