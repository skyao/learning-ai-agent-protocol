---
title: "MCP Apps 开发"
linkTitle: "开发"
weight: 50
date: 2026-12-04
description: >
  ext-apps SDK 的包结构、App 类、示例、Agent Skills 与宿主支持情况
---

> 资料来源：[modelcontextprotocol/ext-apps README](https://github.com/modelcontextprotocol/ext-apps)、[MCP Apps 发布博客](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)、[MCP Apps 文档](https://modelcontextprotocol.io/docs/extensions/apps)，2026-12-04 核实（ext-apps 仓库 2026-11-25 的 main 分支）。
>
> 完整的可运行代码见官方 [Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html)，本页尚未逐行对照。

## SDK 包结构

仓库 `modelcontextprotocol/ext-apps` 同时包含规范和 TypeScript SDK（Node.js 20+）。当前版本 **2.1.0**（2026-11-10）；2.0.0（2026-09-08）起基于 MCP TypeScript SDK 2.x，后者把原来的 `@modelcontextprotocol/sdk` 拆成了 `client`、`server`、`core`、`node`、`express` 几个包。

| 导入路径 | 用途 |
|---|---|
| `@modelcontextprotocol/ext-apps` | 写 View：`App` 类、`PostMessageTransport` |
| `@modelcontextprotocol/ext-apps/react` | React hook，如 `useApp`、`useHostStyles` |
| `@modelcontextprotocol/ext-apps/app-bridge` | 写宿主：在聊天客户端中嵌入 View |
| `@modelcontextprotocol/ext-apps/server` | 写 Server：注册带 UI 的工具和资源，如 `getUiCapability`、`RESOURCE_MIME_TYPE` |

安装（2.x）：

```bash
# View 或宿主
npm install @modelcontextprotocol/ext-apps @modelcontextprotocol/client@^2.0.0 zod@^4.2.0
# MCP Server 另外需要
npm install @modelcontextprotocol/server@^2.0.0 @modelcontextprotocol/node@^2.0.0 @modelcontextprotocol/express@^2.0.0
```

ext-apps 1.x 与 2.x 的**线上协议没有变化**：`ui/*` 消息逐字节相同，2.x 的 View 能在 1.x 宿主中运行，反之亦然。破坏性变更都在依赖和 TypeScript API 上：

- 去掉 zod 3，要求 zod 4.2+（或其他实现了 Standard JSON Schema 的库，如 ArkType、Valibot）
- `App`、`AppBridge` 改为继承 MCP SDK 2.x 的 `Protocol`
- 错误分成远端的 `ProtocolError`（数字码）和本地的 `SdkError`（字符串码，如 `REQUEST_TIMEOUT`）
- 宿主侧的几处错误响应变化：资源不存在从 `-32002` 改为 `-32602`（与 MCP `2026-07-28` 一致）；`ui/*` 参数错误改报 `-32602`

`App` 类只是便利封装，不是必须的，也可以直接实现 postMessage 协议。

## View 端的样子

发布博客中的示例用到了这些 API（下面是示意，参数以官方文档为准）：

```typescript
import { App } from "@modelcontextprotocol/ext-apps";

const app = new App();
await app.connect();                       // 完成 ui/initialize 握手

app.ontoolresult = (result) => {           // 收到 ui/notifications/tool-result
  render(result.structuredContent);
};

button.onclick = async () => {
  const r = await app.callServerTool(/* 工具名与参数 */);   // tools/call
  render(r.structuredContent);
  await app.updateModelContext(/* 告诉模型用户做了什么 */);  // ui/update-model-context
};
```

## 示例

仓库 `examples/` 下的示例，每个 Node 示例都发布为 `@modelcontextprotocol/server-<name>`，可以 `npx -y @modelcontextprotocol/server-<name> --stdio` 直接运行：

| 类别 | 示例 |
|---|---|
| 可视化 | map（CesiumJS 地球）、threejs、shadertoy、cohort-heatmap、system-monitor |
| 数据与业务 | scenario-modeler、budget-allocator、customer-segmentation、wiki-explorer |
| 媒体与文档 | sheet-music、transcript、video-resource、pdf-server |
| 授权与调试 | lazy-auth-server（按需 OAuth）、debug-server、integration-server |
| Python | qr-server、say-server |
| 起步模板 | basic-server-react / vue / svelte / preact / solid / vanillajs |

本地运行全部示例：克隆仓库后 `npm install && npm start`，打开 `http://localhost:8080/`。

## 授权

仓库的 Authorization 文档给出两种保护带 UI 工具的方式，都基于 MCP 核心的 [OAuth 授权](../../../mcp/authorization/)：

| 方式 | 做法 |
|---|---|
| 整个 Server 需要授权 | 连接时就要求令牌，每个请求都要带，最简单 |
| **按工具授权** | 公开工具不需要令牌，只在用户调用受保护的工具时才触发 OAuth 流程；可以由界面发起，按需提升权限 |

两种都要提供 Protected Resource Metadata 和授权服务器元数据，文档示例声明了 `client_id_metadata_document_supported: true`，让客户端用 CIMD 而不是动态注册。示例 `lazy-auth-server` 演示按需授权。

## 给编码 Agent 的 Skills

仓库附带 4 个 Agent Skills：`create-mcp-app`、`migrate-oai-app`（从 OpenAI Apps SDK 迁移）、`add-app-to-server`、`convert-web-app`。在 Claude Code 中安装：

```text
/plugin marketplace add modelcontextprotocol/ext-apps
/plugin install mcp-apps@modelcontextprotocol-ext-apps
```

## 宿主支持

| 时间点 | 宿主 |
|---|---|
| 2026-01-26 发布时 | Claude（Web、桌面）、Goose 当天可用；VS Code Insiders；ChatGPT 当周上线 |
| 2026-12 MCP 官方扩展支持矩阵 | Claude（网页版）、Claude Desktop、VS Code GitHub Copilot、Microsoft 365 Copilot、Goose、ChatGPT、Cursor、Kiro Crew、Glean |
| 2026-12 ext-apps README 另列 | Postman、MCPJam、mcp-use Inspector、Alpic Playground 等开发和测试工具 |

发布博客中 AWS 和 Google DeepMind 也表示 Kiro、Antigravity 将支持，但没有给出日期。各宿主支持程度不同，官方维护有一张 [客户端支持矩阵](https://modelcontextprotocol.io/extensions/client-matrix)。

自己实现宿主有两条路：用 MCP-UI 的 `@mcp-ui/client` React 组件，或基于 `@modelcontextprotocol/ext-apps/app-bridge`（参考仓库中的 `examples/basic-host`）。
