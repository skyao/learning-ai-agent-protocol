---
title: "MCP Apps 通信"
linkTitle: "通信"
weight: 30
date: 2026-12-04
description: >
  postMessage 上的 JSON-RPC、沙箱代理、握手与宿主上下文、全部 ui/ 消息、显示模式、主题和生命周期
---

> 资料来源：[MCP Apps 规范 2026-01-26](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)，2026-12-04 核实（ext-apps 仓库 2026-11-25 的 main 分支）。本页的时序图根据规范中的 mermaid 图翻译整理。

## 传输

- 界面（规范称为 **View**）与宿主之间用 **JSON-RPC 2.0 over `postMessage`**
- View 扮演 MCP **客户端**，宿主扮演 MCP **服务端**（代理真正的 MCP Server）
- 一部分消息就是标准 MCP 消息（`tools/call`、`resources/read`、`notifications/message`、`ping`），MCP Apps 特有的消息用 `ui/` 前缀

## 怎么渲染

稳定版（`2026-01-26`）要求 Web 宿主用"双层 iframe"（沙箱代理）。草案放宽了：**不规定具体架构**，只规定必须满足的要求：

- 宿主是网页时，必须把 View 放在 iframe 里
- 宿主和 iframe 必须**不同源**
- iframe 必须有 `allow-scripts`、`allow-same-origin` 两个 sandbox 标志
- 收到 `ui/notifications/initialized` 之前，宿主不得向 View 发任何请求或通知
- iframe 里的文档必须带 CSP 头：执行 `ui.csp` 声明的域名；`frame-src`、`base-uri` 按声明，否则分别为 `'none'`、`'self'`；`object-src 'none'`；没有声明就用严格的默认值
- 承载 View 的文档**必须由宿主控制的服务器提供**，这样 CSP 才能通过 HTTP 头可靠地设置
- 声明了 `permissions` 时，宿主可以据此设置 iframe 的 `allow` 属性

草案给出两类非规范性的做法：

| 做法 | 怎么做 |
|---|---|
| **单层沙箱 iframe** | iframe 加载一个通用 shim，宿主用 `postMessage` 把 HTML 发过去，shim 生成 `blob:` URL 并导航过去（类似 Google Gemini 的 SafeContentFrame）；或者宿主服务端为 View 开一个跨源端点、带好 CSP 头，iframe 直接用 `src` 加载，可以流式加载、性能更好 |
| **双层沙箱 iframe** | 最初规范要求的做法，下面详述 |

### 双层 iframe（沙箱代理）



- 外层沙箱代理与宿主**不同源**，带 `allow-scripts` 和 `allow-same-origin`
- 代理就绪后发 `ui/notifications/sandbox-proxy-ready`，宿主再通过 `ui/notifications/sandbox-resource-ready` 把 HTML 发过去
- 代理用由 `ui.csp` 推导的 CSP 渲染内层 iframe，并据 `permissions` 设置 `allow` 属性
- 除 `ui/notifications/sandbox-*` 外的消息，代理都原样转发

宿主在收到 `ui/notifications/initialized` 之前，不得向 View 发送任何请求或通知。

## 生命周期

### 1. 连接与发现

```mermaid
sequenceDiagram
    participant H as 宿主
    participant S as MCP Server
    autonumber
    S -->> H: resources/list（包含 ui:// 资源）
    S -->> H: tools/list（包含带 _meta.ui 的工具）
```

### 2. 界面初始化

```mermaid
sequenceDiagram
    participant H as 宿主
    participant UI as View（iframe）
    participant P as 沙箱代理
    participant S as MCP Server
    autonumber
    par 调用工具
        H ->> S: tools/call（带 _meta.ui 的工具）
    and 初始化界面
        alt 桌面 / 原生宿主
            H ->> H: 直接在 iframe 中渲染 ui:// 资源的 HTML
        else Web 宿主
            H ->> H: 在不同源的 iframe 中渲染沙箱代理
            P ->> H: ui/notifications/sandbox-proxy-ready
            H -->> P: ui/notifications/sandbox-resource-ready（HTML 内容）
            P ->> P: 渲染内层 iframe
        end
        UI ->> H: ui/initialize
        H -->> UI: McpUiInitializeResult（宿主上下文、能力等）
        UI ->> H: ui/notifications/initialized
        opt 流式传递工具参数
            H -->> UI: ui/notifications/tool-input-partial（0..n 次）
        end
        H -->> UI: ui/notifications/tool-input（完整参数）
    end
    alt 工具完成
        H -->> UI: ui/notifications/tool-result
    else 工具取消
        H -->> UI: ui/notifications/tool-cancelled
    end
```

注意工具调用和界面初始化是**并行**的：界面可以先显示加载状态，甚至在模型还在生成参数时就通过 `tool-input-partial` 预览。

### 3. 交互阶段

```mermaid
sequenceDiagram
    actor U as 用户
    participant H as 宿主
    participant UI as View（iframe）
    participant S as MCP Server
    loop 交互
        U ->> UI: 交互（如点击）
        alt 调用工具
            UI ->> H: tools/call
            H ->> S: tools/call
            H -->> UI: 返回结果
        else 发消息到对话
            UI ->> H: ui/message
            H -->> UI: 响应
            H ->> H: 处理消息并继续对话
        else 更新模型上下文
            UI ->> H: ui/update-model-context
            H ->> H: 保存（覆盖之前的）
            H -->> UI: 响应
        else 读取资源
            UI ->> H: resources/read
            H ->> S: resources/read
            S -->> H: 资源内容
            H -->> UI: 资源内容
        end
        opt View 通知
            UI ->> H: ui/notifications/size-changed
        end
        opt 宿主通知
            H ->> UI: ui/notifications/host-context-changed
        end
    end
```

### 4. 清理

```mermaid
sequenceDiagram
    participant H as 宿主
    participant UI as View（iframe）
    H ->> UI: ui/resource-teardown
    UI ->> UI: 收尾（保存状态等）
    UI -->> H: 响应
    H -x H: 销毁 iframe 和监听器
```

清理可能在 View 初始化之后的任何时刻发生。宿主应等待 View 响应后再销毁，以免丢数据。

## 握手

View 发 `ui/initialize`，声明自己的能力：

```typescript
appCapabilities: {
  experimental?: {}
  tools?: { listChanged?: boolean }
  availableDisplayModes?: Array<"inline" | "fullscreen" | "pip">
}
```

宿主返回 `McpUiInitializeResult`：`protocolVersion`（如 `"2026-01-26"`）、`hostCapabilities`、`hostInfo`、`hostContext`。

### 宿主上下文（hostContext）

| 字段 | 说明 |
|---|---|
| `toolInfo` | 创建该 View 的工具调用（`id`、`tool`） |
| `theme` | `light` / `dark` |
| `styles` | `variables`（CSS 变量）、`css.fonts` |
| `displayMode` / `availableDisplayModes` | 当前显示模式 / 宿主支持的模式 |
| `containerDimensions` | `height` 或 `maxHeight`、`width` 或 `maxWidth`；固定值表示固定尺寸，max 表示可伸缩，省略表示不限 |
| `locale` / `timeZone` | BCP 47 / IANA |
| `userAgent` / `platform` | `platform` 为 `web` / `desktop` / `mobile` |
| `deviceCapabilities` | `touch`、`hover` |
| `safeAreaInsets` | 上右下左的安全区域（像素） |

上下文变化时宿主发 `ui/notifications/host-context-changed`，参数是 `Partial<HostContext>`，View 应与已有上下文合并。

### 宿主能力（hostCapabilities）

`openLinks`、`serverTools`、`serverResources`、`logging`、`sandbox`（`permissions`、`csp`：宿主批准的域名）等。宿主可以关掉某些能力，比如不允许打开链接。

## 消息总表

### View → 宿主（请求）

| 方法 | 参数 | 作用 |
|---|---|---|
| `ui/initialize` | `appCapabilities` | 握手 |
| `tools/call` | 标准 MCP | 调用工具（受 visibility 限制） |
| `resources/read` | 标准 MCP | 读取资源 |
| `ui/open-link` | `url` | 请宿主打开外部链接；可能被用户或策略拒绝 |
| `ui/message` | `role: "user"`、`content` | 往对话里发一条消息，宿主可要求用户确认 |
| `ui/update-model-context` | `content?`、`structuredContent?` | 更新给模型看的上下文；每次覆盖上一次，宿主可以延迟到下一条用户消息时再提供给模型 |
| `ui/request-display-mode` | `mode` | 请求切换显示模式，返回实际生效的模式 |
| `ping` | | 心跳 |

### View → 宿主（通知）

| 方法 | 作用 |
|---|---|
| `ui/notifications/initialized` | 握手完成 |
| `ui/notifications/size-changed` | 内容尺寸变化（`width`、`height`），通常用 ResizeObserver 触发 |
| `notifications/message` | 日志 |

### 宿主 → View

| 方法 | 类型 | 作用 |
|---|---|---|
| `ui/notifications/tool-input-partial` | 通知 | 模型流式生成参数时，0..n 次推送"尽力恢复"的部分参数 |
| `ui/notifications/tool-input` | 通知 | 完整参数，至多一次，必须先于 tool-result |
| `ui/notifications/tool-result` | 通知 | 工具结果（标准 `CallToolResult`） |
| `ui/notifications/tool-cancelled` | 通知 | 工具被取消，带 `reason` |
| `ui/notifications/host-context-changed` | 通知 | 宿主上下文变化 |
| `ui/resource-teardown` | **请求** | 即将销毁，View 回应后再销毁 |

### 沙箱代理保留消息

`ui/notifications/sandbox-proxy-ready`（代理 → 宿主）、`ui/notifications/sandbox-resource-ready`（宿主 → 代理）。

## 显示模式

| 模式 | 说明 |
|---|---|
| `inline` | 默认，嵌在对话流中 |
| `fullscreen` | 占满窗口 |
| `pip` | 画中画，浮动覆盖 |

- View 在 `appCapabilities.availableDisplayModes` 声明支持的模式，宿主在 `hostContext.availableDisplayModes` 声明
- 宿主不得切换到 View 没声明的模式；请求无法满足时返回当前模式
- View 必须处理"返回的模式和请求的不一样"

## 主题

宿主通过 `hostContext.styles.variables` 传一组标准化的 CSS 变量，分组包括：`--color-background-*`、`--color-text-*`、`--color-border-*`、`--color-ring-*`、`--font-sans`、`--font-mono`、`--font-weight-*`、`--font-text-*-size`、`--font-heading-*-size`、`--border-radius-*`、`--border-width-regular`、`--shadow-*`。

- 宿主应使用 `light-dark()` 让变量自动适配明暗主题
- View 应为每个变量提供自己的默认值
- SDK 提供 `applyHostStyleVariables`、`applyDocumentTheme`、`applyHostFonts` 以及对应的 React hook
