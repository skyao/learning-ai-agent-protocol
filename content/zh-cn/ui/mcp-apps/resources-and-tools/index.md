---
title: "MCP Apps 资源与工具"
linkTitle: "资源与工具"
weight: 20
date: 2026-12-04
description: >
  ui:// 资源格式、CSP 与权限声明、工具与界面的关联、可见性、能力协商与优雅降级
---

> 资料来源：[MCP Apps 规范 2026-01-26](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)，2026-12-04 核实（ext-apps 仓库 2026-11-25 的 main 分支）。

## 整体关系

```mermaid
flowchart LR
    T["Tool: get_weather<br/>_meta.ui.resourceUri"] -- 引用 --> R["UI 资源<br/>ui://weather-server/dashboard<br/>text/html;profile=mcp-app"]
    T2["Tool: refresh_dashboard<br/>visibility: app"] -- 引用 --> R
    R -- "resources/read" --> H["宿主"]
    H -- "沙箱 iframe + CSP" --> V["View（界面）"]
    M["模型"] -- "只能看到 visibility 含 model 的工具" --> T
    V -- "tools/call" --> T2
```

## UI 资源

```typescript
interface UIResource {
  uri: string            // 必须以 ui:// 开头，如 "ui://weather-dashboard"
  name: string
  description?: string
  mimeType: string       // "text/html;profile=mcp-app"
  _meta?: { ui?: UIResourceMeta }
}

interface UIResourceMeta {
  csp?: McpUiResourceCsp     // 允许访问的外部域名
  permissions?: { camera?: {}; microphone?: {}; geolocation?: {}; clipboardWrite?: {} }
  domain?: string            // 专用的沙箱源，格式由宿主决定
  prefersBorder?: boolean    // 是否希望宿主加边框和背景
}
```

内容要求：

- URI 必须以 `ui://` 开头
- `mimeType` 必须是 `text/html;profile=mcp-app`
- 内容放在 `text` 或 `blob`（base64）字段，必须是合法的 HTML5 文档

### 元数据放在哪

`UIResourceMeta`（CSP、权限、domain、prefersBorder）可以放在两处，也可以两处都放（草案的写法，稳定版只举了 `resources/read` 的例子）：

| 位置 | 用途 |
|---|---|
| `resources/list` 中资源条目的 `_meta.ui` | 静态默认值，宿主在连接时就能审查 |
| `resources/read` 返回的每个内容项的 `_meta.ui` | 按响应覆盖，或只有读取时才知道的动态元数据 |

两处都有时**以内容项为准**。宿主必须两处都检查，先看内容项，没有再看列表条目。规范建议 Server 优先放在内容项上。

### CSP 声明

| 字段 | 用途 | 对应 CSP 指令 | 为空时 |
|---|---|---|---|
| `connectDomains` | fetch / XHR / WebSocket | `connect-src` | 不允许外部连接 |
| `resourceDomains` | 脚本、图片、样式、字体、媒体 | `script-src` `img-src` `style-src` `font-src` `media-src` | 只允许自身 |
| `frameDomains` | 嵌套 iframe | `frame-src` | `'none'` |
| `baseUriDomains` | 基础 URL | `base-uri` | `'self'` |

域名支持通配符，如 `https://*.example.com`。

宿主必须根据声明构建 CSP，**只能收紧，不能放宽**，不能放行未声明的域名，并应记录 CSP 配置以供审计。不声明 `csp` 时的默认策略：

```text
default-src 'none'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';
img-src 'self' data:; media-src 'self' data:; object-src 'none'; connect-src 'none';
```

也就是说，默认情况下界面只能用内联的脚本和样式，不能访问任何外部网络。

### 权限

`permissions` 中的 `camera`、`microphone`、`geolocation`、`clipboardWrite` 对应浏览器的 Permission Policy。宿主**可以**通过 iframe 的 `allow` 属性授予，界面**不应**假设一定获得了授权。

### domain 与 prefersBorder

- `domain`：为界面申请一个专用的沙箱源（规范举的例子：`a904794854a047f6.claudemcpcontent.com`、`www-example-com.oaiusercontent.com`）；省略时宿主使用默认的源，通常按会话划分
- `prefersBorder`：`true` 要边框和背景，`false` 不要，省略由宿主决定；规范建议显式设置

## 工具与界面的关联

```typescript
interface McpUiToolMeta {
  resourceUri?: string                    // 渲染该工具结果的 UI 资源
  visibility?: Array<"model" | "app">     // 默认 ["model", "app"]
}
```

示例：

```json
{
  "name": "get_weather",
  "description": "Get current weather for a location",
  "inputSchema": { "type": "object", "properties": { "location": { "type": "string" } } },
  "_meta": { "ui": { "resourceUri": "ui://weather-server/dashboard-template", "visibility": ["model", "app"] } }
}
```

旧的扁平写法 `_meta["ui/resourceUri"]` 已废弃，规范说"会在 GA 前移除"，截至 2026-12-04 草案里仍保留这条废弃说明。早期博客中的示例（`text/html+mcp`、扁平键）也已过时。

宿主行为：

- 必须用 `resources/read` 获取资源，可以预取和缓存
- 纯界面使用的资源，Server 可以不出现在 `resources/list` 中
- 宿主不支持 MCP Apps 时，工具退化为普通工具

### 可见性

| visibility | 模型能看到并调用 | 界面能调用 | 用途 |
|---|---|---|---|
| `["model", "app"]`（默认） | ✅ | ✅ | 普通工具，结果用界面展示 |
| `["model"]` | ✅ | ❌ | 只给模型 |
| `["app"]` | ❌ | ✅（仅限同一 Server） | 刷新按钮、表单提交等纯界面操作 |

宿主必须把不含 `model` 的工具从模型的工具列表中去掉，必须拒绝界面对不含 `app` 的工具发起的调用；跨 Server 调用 app-only 工具一律禁止。

## 工具结果怎么分工

```json
{
  "content": [{ "type": "text", "text": "Current weather: Sunny, 72°F" }],
  "structuredContent": { "temperature": 72, "conditions": "sunny", "humidity": 45 },
  "_meta": { "timestamp": "2025-11-10T15:30:00Z", "source": "weather-api" }
}
```

| 字段 | 给谁 |
|---|---|
| `content` | 模型上下文，以及不支持 UI 的宿主 |
| `structuredContent` | 界面渲染用，**不进入**模型上下文 |
| `_meta` | 附加元数据，不进入模型上下文 |

这个分工很实用：图表需要的大量数据点放在 `structuredContent`，模型只看一句摘要，节省上下文。

## 能力协商

MCP Apps 通过 MCP 的扩展机制协商，扩展标识 `io.modelcontextprotocol/ui`，设置里的 `mimeTypes` 必填。在哪里声明取决于 MCP 的协议版本：

| MCP 版本 | 宿主（Client）怎么声明 | Server 怎么声明 |
|---|---|---|
| `2025-11-25` 及以前（有握手） | `initialize` 请求的 `capabilities.extensions` | `initialize` 响应的 `capabilities.extensions` |
| `2026-07-28`（无状态） | **每个请求**的 `_meta["io.modelcontextprotocol/clientCapabilities"].extensions` | `server/discover` 结果的 `capabilities.extensions` |

MCP Apps 规范（稳定版和草案）的示例仍是握手时代的写法；`2026-07-28` 的写法见 MCP 核心规范的[扩展协商](../../../mcp/extensions/#标识和协商)。新写法下，`tools/list` 请求本身就带着客户端能力，Server 可以据此决定返回带 UI 的工具还是纯文本版本。

握手时代的写法：

```json
{
  "capabilities": {
    "extensions": {
      "io.modelcontextprotocol/ui": { "mimeTypes": ["text/html;profile=mcp-app"] }
    }
  }
}
```

Server 应先检查宿主能力，再决定注册带 UI 的工具还是纯文本版本（规范示例）：

```typescript
import { getUiCapability, RESOURCE_MIME_TYPE } from "@modelcontextprotocol/ext-apps/server";

const uiCap = getUiCapability(clientCapabilities);
if (uiCap?.mimeTypes?.includes(RESOURCE_MIME_TYPE)) {
  server.registerTool("get_weather", {
    description: "Get weather with interactive dashboard",
    inputSchema: { /* ... */ },
    _meta: { ui: { resourceUri: "ui://weather-server/dashboard" } },
  });
} else {
  server.registerTool("get_weather", { description: "Get weather as text", inputSchema: { /* ... */ } });
}
```

优雅降级的要求：

- Server 应为所有带 UI 的工具提供纯文本回退
- 即使有 UI，工具也**必须**返回有意义的 `content`
- Server 可以按宿主能力注册不同的工具变体
