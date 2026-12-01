---
title: "MCP Apps 开发"
linkTitle: "开发"
weight: 50
date: 2026-12-01
description: >
  ext-apps SDK 的包结构、App 类、示例、Agent Skills 与宿主支持情况
---

> 资料来源：[modelcontextprotocol/ext-apps README](https://github.com/modelcontextprotocol/ext-apps)、[MCP Apps 发布博客](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)、[MCP Apps 文档](https://modelcontextprotocol.io/docs/extensions/apps)，2026-12 查阅。
>
> 完整的可运行代码见官方 [Quickstart](https://apps.extensions.modelcontextprotocol.io/api/documents/quickstart.html)，本页尚未逐行对照。

## SDK 包结构

仓库 `modelcontextprotocol/ext-apps` 同时包含规范和 TypeScript SDK（Node.js 20+）。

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

ext-apps 1.x 与 2.x 的**线上协议没有变化**：2.x 的 View 能在 1.x 宿主中运行，反之亦然。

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
| Python | qr-server、say-server |
| 起步模板 | basic-server-react / vue / svelte / preact / solid / vanillajs |

本地运行全部示例：克隆仓库后 `npm install && npm start`，打开 `http://localhost:8080/`。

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
| 2026-12 官方文档 / README | Claude、Claude Desktop、ChatGPT、VS Code GitHub Copilot、Microsoft 365 Copilot、Goose、Postman、MCPJam、mcp-use Inspector、Alpic Playground、Archestra.AI |

发布博客中 AWS 和 Google DeepMind 也表示 Kiro、Antigravity 将支持，但没有给出日期。各宿主支持程度不同，官方维护有一张 [客户端支持矩阵](https://modelcontextprotocol.io/extensions/client-matrix)。

自己实现宿主有两条路：用 MCP-UI 的 `@mcp-ui/client` React 组件，或基于 `@modelcontextprotocol/ext-apps/app-bridge`（参考仓库中的 `examples/basic-host`）。
