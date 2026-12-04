---
title: "MCP Apps 安全"
linkTitle: "安全"
weight: 40
date: 2026-12-04
description: >
  MCP Apps 的威胁模型与四层防护：沙箱、可审计通信、预声明资源审查、CSP
---

> 资料来源：[MCP Apps 规范 2026-01-26](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx) 的 Security Implications 一节，2026-12-04 核实（ext-apps 仓库 2026-11-25 的 main 分支）。

运行第三方 MCP Server 提供的 HTML 和 JavaScript，安全是 MCP Apps 设计的核心。

## 威胁模型

- 恶意 Server 下发有害的 HTML
- 被攻破的 View 试图逃出沙箱
- View 试图执行未授权的工具调用
- View 窃取宿主的敏感数据
- View 进行钓鱼或社会工程

## 四层防护

```mermaid
flowchart TB
    S["MCP Server 提供的 HTML"] --> L3
    L3["③ 预声明资源审查<br/>连接建立时就拿到模板，可审查、算哈希、黑白名单"] --> L4
    L4["④ CSP<br/>按声明的域名构建，只能收紧，默认禁止外部连接"] --> L1
    L1["① iframe 沙箱<br/>与宿主隔离，Web 宿主用不同源的双层 iframe"] --> V["View 运行"]
    V -- "所有通信" --> L2["② 可审计通信<br/>只能通过 postMessage 发 JSON-RPC，宿主校验并记录"]
    L2 --> H["宿主"]
```

### 1. iframe 沙箱

所有 View 内容**必须**在受限的沙箱 iframe 中渲染。View 无法直接访问或操纵宿主，所有通信都经由 `postMessage`，由宿主掌控。Web 宿主使用与宿主不同源的沙箱代理（见 [通信](../communication/)）。

### 2. 可审计通信

View 与宿主之间的所有通信都是可审计的 MCP JSON-RPC 消息。宿主应：

- 校验所有来自 iframe 的消息
- 拒绝格式错误的消息类型
- 记录 View 发起的调用，供安全审查

此外，界面发起的工具调用可以要求**用户同意**；`ui/message`、`ui/open-link` 也可以要求用户确认或被拒绝。

### 3. 预声明资源审查

宿主在**工具执行之前**、连接建立时就拿到 UI 模板。宿主可以：

- 检查 HTML 中明显的恶意模式
- 为资源生成哈希或签名
- 对可疑内容警告用户
- 基于资源哈希实施白名单 / 黑名单

这正是"预声明资源"相对"在工具结果里内联 HTML"的安全优势。

### 4. CSP 强制

宿主**必须**根据资源元数据构建 CSP（规范中的构建方式）：

```typescript
const csp = resource._meta?.ui?.csp;
const cspValue = `
  default-src 'none';
  script-src 'self' 'unsafe-inline' ${csp?.resourceDomains?.join(' ') || ''};
  style-src 'self' 'unsafe-inline' ${csp?.resourceDomains?.join(' ') || ''};
  connect-src 'self' ${csp?.connectDomains?.join(' ') || ''};
  img-src 'self' data: ${csp?.resourceDomains?.join(' ') || ''};
  font-src 'self' ${csp?.resourceDomains?.join(' ') || ''};
  media-src 'self' data: ${csp?.resourceDomains?.join(' ') || ''};
  frame-src ${csp?.frameDomains?.join(' ') || "'none'"};
  object-src 'none';
  base-uri ${csp?.baseUriDomains?.join(' ') || "'self'"};
`;
```

要求：

- **必须**阻止对未声明域名的连接
- **应**在界面需要访问外部域名时警告用户
- **可以**实施全局的域名白名单 / 黑名单

## 其他风险

- **社会工程**：沙箱挡不住误导性的内容。宿主应清晰标出沙箱界面的边界，让用户知道这部分内容来自第三方
- **资源消耗**：恶意 View 可能占用大量 CPU 或内存，宿主应设置资源上限

## App 提供的工具（草案）

草案允许 View 自己注册工具给宿主和模型调用（见[草案中的新内容](../draft/#app-提供的工具)）。这些工具运行在不可信的沙箱里，规范列出的考虑：描述可能误导；要有命名空间，避免和 Server 的工具冲突；限制工具数量和执行时间；记录调用；有副作用的工具让用户确认。

## 与工具可见性的配合

[可见性](../resources-and-tools/#可见性) 也是一道防线：界面只能调用同一 Server 上 `visibility` 含 `app` 的工具，跨 Server 调用 app-only 工具一律禁止，避免一个 Server 的界面去操纵另一个 Server。
