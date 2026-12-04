---
title: "协议逐个介绍"
linkTitle: "逐个介绍"
weight: 5
date: 2026-12-04
description: >
  按层逐个介绍 16 个 AI Agent 协议：是什么、连接谁、怎么工作、核心概念、当前状态、什么时候用
---

> 核实时间：2026-12-04。版本和状态以各协议官网、规范为准，链接在每个协议的"官网"一行。治理归属的细节见[治理归属](../governance/)，各协议之间怎么配合见[协议分层](../layers/)。

## 一览

| 层 | 协议 | 全称 | 协议两端 | 一句话 |
|---|---|---|---|---|
| 工具与数据 | [MCP](#mcp) | Model Context Protocol | Agent ↔ 工具、数据源 | Agent 调用外部工具和数据的统一接口 |
| Agent 之间 | [A2A](#a2a) | Agent2Agent Protocol | Agent ↔ Agent | 把一个任务委托给另一个 Agent，并跟踪状态和产物 |
| 能力打包 | [Agent Skills](#agent-skills) | Agent Skills（不是缩写） | 文件 → Agent | 用文件夹（`SKILL.md` 加脚本、资料）给 Agent 装上做事的方法 |
| 能力打包 | [AGENTS.md](#agentsmd) | AGENTS.md（文件名，不是缩写） | 代码仓库 → 编码 Agent | 仓库里写给编码 Agent 看的 README |
| 编辑器 | [ACP](#acpagent-client-protocol) | Agent Client Protocol | 编辑器 ↔ 编码 Agent | 编辑器驱动编码 Agent，相当于 Agent 领域的 LSP |
| 用户界面 | [AG-UI](#ag-ui) | Agent-User Interaction Protocol | 应用前端 ↔ Agent | 一次 Agent 运行的过程实时传到前端的事件流 |
| 用户界面 | [A2UI](#a2ui) | Agent-to-User Interface | Agent ↔ 渲染器（客户端） | Agent 用 JSON 描述界面，客户端用原生组件渲染（和 AG-UI 的区别见[这里](#ag-ui-与-a2ui-的区别)） |
| 用户界面 | [MCP Apps](#mcp-apps) | MCP Apps（Model Context Protocol 的 Apps 扩展） | MCP Server（网页）→ 宿主 | MCP Server 自带一个网页，放进沙箱 iframe |
| 用户界面 | [Matrix](#matrix) | Matrix（不是缩写） | 客户端（人或 Agent）↔ homeserver ↔ 其他 homeserver | 开放的 IM 协议，承载人和 Agent 的持久多方会话 |
| 发现与身份 | [ANS](#ans) | Agent Name Service | Agent ↔ 注册机构、DNS | 基于 DNS 和证书给 Agent 可验证的名字和身份 |
| 发现与身份 | [AGNTCY](#agntcy) | AGNTCY（读作 agency，不是缩写） | Agent ↔ 目录服务；Agent ↔ Agent | 多 Agent 基础设施：目录、消息、身份、描述格式 |
| 发现与身份 | [ANP](#anp) | Agent Network Protocol | Agent ↔ Agent（点对点） | 基于 DID 的去中心化 Agent 网络 |
| 支付与商业 | [AP2](#ap2) | Agent Payments Protocol（v0.2 规范标题写作 Agentic Payment Protocol） | 购物 Agent ↔ 凭证提供方、商家、支付方 | 证明"这笔付款是用户真实授权的" |
| 支付与商业 | [UCP](#ucp) | Universal Commerce Protocol | Agent ↔ 商家 | 商家把目录、购物车、结账统一开放给各家 Agent |
| 支付与商业 | [Agentic Commerce Protocol](#agentic-commerce-protocol) | Agentic Commerce Protocol（也缩写为 ACP） | Agent 平台 ↔ 商家、支付服务商 | Agent 平台与商家之间的结账接口 |
| 支付与商业 | [x402](#x402) | x402（不是缩写，取自 HTTP 402 Payment Required） | Agent ↔ 资源服务器（↔ 结算服务） | 用 HTTP 402 让 Agent 按次付费 |

## 工具与数据

### MCP

**Model Context Protocol：Agent 调用外部工具和数据的统一接口。** 每个系统写一次 MCP Server，所有支持 MCP 的 Agent 都能用，把"M 个 Agent × N 个系统"的集成变成"M + N"。

| 项 | 内容 |
|---|---|
| 两端 | Agent（MCP 客户端，嵌在 Claude、ChatGPT、IDE 等宿主里）↔ MCP Server |
| 发起 / 托管 | Anthropic，2024-11 发布；2025-12 起由 AAIF（Linux Foundation）托管 |
| 形态 | JSON-RPC 2.0；传输是 stdio（本地子进程）和 Streamable HTTP（远程）。旧的 HTTP+SSE 传输已废弃 |
| 核心概念 | Server 提供三种能力：**工具**（tools，可调用的函数）、**资源**（resources，可读的数据）、**提示词**（prompts，预置模板）；客户端可以响应 **elicitation**（向用户追问信息） |
| 当前版本 | 规范版本 `2026-07-28`，上一版是 `2025-11-25`。这一版改动很大：去掉 `initialize` 握手，协议变为无状态，每个请求自带版本和能力；新增必须实现的 `server/discover`；Roots、Sampling、Logging 标为废弃；Tasks 改为扩展 |
| 扩展 | 正式的扩展协商机制；官方扩展包括 MCP Apps、Tasks、Skills over MCP 等 |
| 什么时候用 | 让 Agent 查数据库、调内部 API、读文件、操作 SaaS |
| 官网 | [modelcontextprotocol.io](https://modelcontextprotocol.io/specification) |
| 本站 | [MCP](../../mcp/) |

## Agent 之间

### A2A

**Agent2Agent Protocol：一个 Agent 把整个任务委托给另一个 Agent。** 对方是黑盒，有自己的模型、工具和记忆；调用方只交代目标，跟踪状态，拿回产物。

| 项 | 内容 |
|---|---|
| 两端 | 客户端 Agent ↔ 远程 Agent |
| 发起 / 托管 | Google，2025-04 发布；2025-06 进入 Linux Foundation，现为 AAIF 项目。IBM 的 Agent Communication Protocol 2025-08 并入 |
| 形态 | 三种协议绑定：JSON-RPC、gRPC、HTTP+JSON（REST）；流式用 SSE，也支持推送通知。规范以 `a2a.proto` 为唯一权威定义 |
| 核心概念 | **Agent Card**（能力名片，放在 `/.well-known/agent-card.json`）；**Task**（工作单元，有状态机）；**Message**（一轮对话，由多个 **Part** 组成）；**Artifact**（任务产物）；`contextId` 把多个任务归到同一个会话 |
| 任务状态 | submitted、working；中断态 input-required、auth-required；终态 completed、failed、canceled、rejected |
| 当前版本 | 1.0.0（2026-03 发布，第一个标为可用于生产的版本） |
| 什么时候用 | 多个 Agent 分工；调用别的团队、别的公司提供的 Agent |
| 官网 | [a2a-protocol.org](https://a2a-protocol.org/latest/specification/) |
| 本站 | [A2A](../../a2a/) |

## 能力打包

### Agent Skills

**用文件夹给 Agent 装上做事的方法。** 一个 Skill 是一个目录，里面有一个 `SKILL.md`（说明什么时候用、怎么做），可以附带脚本和参考资料。

| 项 | 内容 |
|---|---|
| 两端 | 文件 → Agent（不是网络协议，是文件格式约定） |
| 发起 / 托管 | Anthropic，2025-10 在 Claude 中推出，2025-12 开放为标准；2026-10 捐给 AAIF |
| 形态 | `SKILL.md` = YAML 头信息 + Markdown 正文；可选目录 `scripts/`（可执行代码）、`references/`（按需读取的文档）、`assets/`（模板、图片、数据） |
| 核心概念 | 必填头信息 `name`（须与目录名一致）、`description`（做什么、什么时候用）。**渐进加载**：启动时只加载名字和描述（约 100 token），任务匹配时才加载正文，资料文件用到时才读 |
| 采用 | AAIF 称 70 多个 Agent 平台支持 |
| 什么时候用 | 把团队的流程、规范、领域知识沉淀成 Agent 可复用的能力 |
| 官网 | [agentskills.io](https://agentskills.io/specification) |
| 本站 | [Agent Skills](../../skills/agent-skills/) |

### AGENTS.md

**仓库里写给编码 Agent 看的 README。** 怎么构建、怎么测试、代码风格、提交规范，写在一个 Markdown 文件里，所有编码 Agent 通用。

| 项 | 内容 |
|---|---|
| 两端 | 代码仓库 → 编码 Agent |
| 发起 / 托管 | OpenAI 与 Amp、Google Jules、Cursor、Factory 等，2025-08 发布；2025-12 作为创始项目捐给 AAIF |
| 形态 | 普通 Markdown，没有必填字段；可以在子目录嵌套，离文件最近的优先 |
| 采用 | 官网称 6 万多个开源项目使用；Codex、Copilot、Cursor、Gemini CLI、Claude Code 等支持 |
| 和 Skills 的区别 | AGENTS.md 每次都加载，描述"这个项目"；Skill 按需加载，描述"一类任务怎么做" |
| 官网 | [agents.md](https://agents.md/) |
| 本站 | [AGENTS.md](../../skills/agents-md/) |

## 编辑器

### ACP（Agent Client Protocol）

**编辑器驱动编码 Agent，相当于 Agent 领域的 LSP。** 编辑器把 Agent 当子进程启动，任何支持 ACP 的编码 Agent 都能接入任何支持 ACP 的编辑器。

| 项 | 内容 |
|---|---|
| 两端 | 编辑器 / IDE（Zed、JetBrains、Neovim、Emacs……）↔ 编码 Agent（Claude、Codex、Gemini CLI、Copilot……） |
| 发起 / 托管 | Zed，2025-08 发布；Zed 与 JetBrains 共同维护 |
| 形态 | JSON-RPC 2.0 over stdio；远程传输在制定中 |
| 核心概念 | `initialize` 协商能力；**会话**（`session/new`，创建时编辑器把自己的 MCP Server 交给 Agent）；**提示轮次**（`session/prompt`，Agent 用 `session/update` 流式上报文本、工具调用、计划）；**权限请求**；编辑器代 Agent 读写文件、开终端 |
| 当前版本 | v1 稳定；v2 处于 Preview |
| 什么时候用 | 在编辑器里接入编码 Agent，或让自己的 Agent 能被各种编辑器使用 |
| 官网 | [agentclientprotocol.com](https://agentclientprotocol.com/) |
| 本站 | [ACP](../../acp/)；同名的其他 ACP 见 [ACP 辨析](../acp-disambiguation/) |

## 用户界面

### AG-UI

**Agent 运行过程的实时事件流。** 客户端发一个请求，Agent 以有序的类型化事件返回文本、工具调用、推理、共享状态、进度和中断。它不管界面长什么样，只管"怎么传、怎么交互"。

| 项 | 内容 |
|---|---|
| 两端 | 应用前端 ↔ Agent 后端 |
| 发起 / 托管 | CopilotKit 与 LangChain、CrewAI，2025-05 发布；CopilotKit 主导 |
| 形态 | 客户端 POST `RunAgentInput`，返回事件流；常用 HTTP + SSE，也支持 Protobuf 二进制 |
| 核心概念 | 8 个家族 31 种事件：运行生命周期、文本消息、工具调用、推理、状态（快照 + JSON Patch 增量）、活动、中断与恢复、子 Agent 等；**前端工具**（Agent 调用页面上的能力） |
| 当前版本 | 1.0 稳定（JSON Schema 定义，前后兼容），1.1 草案 |
| 什么时候用 | 给 Agent 做 Web 前端：逐字输出、工具卡片、审批按钮、和页面联动 |
| 官网 | [docs.ag-ui.com](https://docs.ag-ui.com/) |
| 本站 | [AG-UI](../../ui/ag-ui/)，[采用情况](../../ui/ag-ui/adoption/)，[场景用法](../../ui/ag-ui/scenarios/)；和 A2UI 的区别见[AG-UI 与 A2UI 的区别](#ag-ui-与-a2ui-的区别) |

### A2UI

**Agent 用 JSON 描述界面，客户端用自己的原生组件画出来。** Agent 发的是数据不是代码，"像数据一样安全，像代码一样有表达力"。

| 项 | 内容 |
|---|---|
| 两端 | Agent ↔ 渲染器（Web、Flutter、SwiftUI、Compose）：Agent 下发界面，渲染器回传用户操作 |
| 发起 / 托管 | Google，2025-12 公开；Google 主导 |
| 形态 | JSON 消息：扁平的组件列表 + 数据模型 + 用户动作；可以跑在 AG-UI（标准绑定）、A2A、MCP、WebSocket 上 |
| 核心概念 | **目录**（catalog，客户端允许使用的组件清单）；JSON Pointer 数据绑定与双向绑定；客户端函数与校验 |
| 当前版本 | v1.0（2026-11） |
| 什么时候用 | 需要 Agent 动态生成表单、卡片、列表，又要和宿主视觉一致、不执行外来代码 |
| 官网 | [a2ui.org](https://a2ui.org/) |
| 本站 | [A2UI](../../ui/a2ui/)；和 AG-UI 的区别见[下一节](#ag-ui-与-a2ui-的区别) |

### AG-UI 与 A2UI 的区别

这两个最容易混：名字都是"A + UI"，都号称"Agent 与用户界面之间的协议"，又经常一起出现（A2UI v1.0 把 AG-UI 列为标准传输，CopilotKit 两个都推）。

**一句话：AG-UI 规定"怎么传"，A2UI 规定"画什么"。** AG-UI 是 Agent 和前端之间的一条实时管道；A2UI 是可以放进这条管道里的一种界面描述。两者不在同一层，不是二选一。

| | AG-UI | A2UI |
|---|---|---|
| 回答的问题 | Agent **正在做什么**，怎么实时让前端知道 | 要给用户看**一个什么样的界面** |
| 类比 | 物流的实时追踪：已揽件、运输中、派送中、签收 | 包裹里的组装说明书：家具用你自家的零件拼 |
| 基本单位 | 一次**运行**（run）：一个请求，一条事件流 | 一块**界面**（surface）：一棵组件树加一份数据 |
| 传什么 | 31 种事件：逐字文本、工具调用、推理、状态增量、中断与恢复、子 Agent…… | 10 种消息：`createSurface`、`updateComponents`、`updateDataModel`、`deleteSurface`；用户操作回传 `action`…… |
| 界面谁来写 | 前端开发者**预先写好**，Agent 只决定什么时候显示、传什么参数 | Agent **临时组合**，客户端用自己的原生组件渲染，只能用目录（catalog）里允许的组件 |
| 有没有"过程" | 有：运行开始和结束、出错、中断、恢复 | 没有，只有界面的创建、更新、删除 |
| 有没有"界面结构" | 没有 | 有：组件、布局、数据绑定、校验 |
| 传输 | 它本身就是传输层：HTTP + SSE，或二进制 | 不规定传输：可以跑在 AG-UI、A2A、MCP、WebSocket 上 |
| 发起方 | CopilotKit（2025-05） | Google（2025-12） |

#### 同一个例子：帮我订一家餐厅

**只用 AG-UI**：前端事先写好一个 `BookingForm` 组件，注册成前端工具。

```text
RUN_STARTED
TEXT_MESSAGE_CONTENT  "我找到三家符合条件的餐厅……"   ← 逐字输出
TOOL_CALL_START       show_booking_form                ← 前端工具
TOOL_CALL_ARGS        {"restaurant":"...", "time":"19:00"}
TOOL_CALL_END
                     （前端渲染自己写好的 BookingForm，用户填表）
→ 用户提交后，表单结果作为工具结果，开始下一次运行
```

表单长什么样完全由前端决定。Agent 想临时加一个"儿童座椅"选项做不到，除非前端开发者先把这个字段写进组件。

**只用 A2UI**：前端只有一个通用的 A2UI 渲染器，没有任何业务组件。

```text
createSurface     { surfaceId:"booking", components:[root, 人数输入框, 时间选择器, 儿童座椅开关, 确认按钮] }
updateDataModel   { path:"/restaurant", value:"..." }
                  （渲染器用宿主自己的输入框、开关、按钮画出表单）
← action          { name:"confirm_booking", context:{partySize:4, childSeat:true} }
updateComponents  （把表单换成"预订成功"卡片）
```

Agent 可以自由组合界面，加一个"儿童座椅"开关不用改前端代码。但这里没有逐字输出、工具进度、"正在思考"，也没有中断和审批，这些都不归 A2UI 管。

**两者叠加**（推荐的组合）：

```mermaid
sequenceDiagram
    participant F as 前端（AG-UI 客户端 + A2UI 渲染器）
    participant A as Agent
    F->>A: AG-UI：POST RunAgentInput（"帮我订餐厅"）
    A-->>F: AG-UI：RUN_STARTED
    A-->>F: AG-UI：逐字文本、工具调用进度
    A-->>F: AG-UI 事件流里夹带 A2UI 消息（createSurface …）
    Note over F: A2UI 渲染器画出订餐表单
    F->>A: 用户点击确认 → A2UI action，作为新一轮 AG-UI 输入
    A-->>F: AG-UI：文本"已预订" + A2UI updateComponents
    A-->>F: AG-UI：RUN_FINISHED
```

AG-UI 负责整个过程：实时、可中断、有状态。A2UI 负责其中那块动态生成的界面。A2UI 消息具体装在 AG-UI 的哪种事件里，由 AG-UI 的 A2UI 中间件实现，本站还没有核对细节。

#### 判断方法

遇到一个具体的东西，问一句：**它在描述过程，还是在描述界面？**

| 东西 | 归谁 |
|---|---|
| "正在搜索……"、逐字出现的回答、工具调用卡片的进度 | AG-UI |
| 审批时暂停运行、用户批准后继续 | AG-UI（中断与恢复） |
| 页面和 Agent 共享一份数据，随时同步 | AG-UI（共享状态） |
| Agent 临时决定显示的表单、卡片、列表 | A2UI |
| 用户在这个表单里点的按钮、填的值 | A2UI（`action`、数据模型） |
| 按钮用宿主的设计系统画，而不是 Agent 给的 HTML | A2UI（目录 + 原生组件） |

#### 常见误解

1. **"AG-UI 是生成式 UI 协议"**：不是。它的生成式 UI 只是"Agent 调用前端预置的组件"，界面仍是前端写的
2. **"用 A2UI 就不需要 AG-UI"**：只有界面、不需要展示过程时可以不用（例如 A2UI 跑在 A2A、MCP 上）；一旦要逐字输出、工具进度、中断审批，就还需要 AG-UI 这样的运行时通道
3. **"用 AG-UI 就必须用 A2UI"**：大多数 AG-UI 应用只用前端预置组件；需要 Agent 动态组合界面时才加 A2UI
4. **"二者是 CopilotKit 和 Google 的竞争"**：方向相反，A2UI 把 AG-UI 当标准传输，CopilotKit 首日支持 A2UI。真正和 A2UI 有取舍关系的是 [MCP Apps](#mcp-apps)：MCP Apps 让 Server 自带网页，A2UI 让宿主用原生组件画。三者的对比见 [UI 总览](../../ui/)，更多细节见 [AG-UI 与生成式 UI](../../ui/ag-ui/generative-ui/)

### MCP Apps

**MCP Server 自带一个网页，宿主放进沙箱 iframe 运行。** 适合地图、3D、编辑器这类预置组件画不出来的界面。

| 项 | 内容 |
|---|---|
| 两端 | MCP Server（提供 HTML）→ 宿主（Claude、ChatGPT、VS Code、M365 Copilot……） |
| 发起 / 托管 | 在 MCP-UI 和 OpenAI Apps SDK 基础上，由 MCP-UI 作者、Anthropic、OpenAI 共同设计；MCP 的第一个官方扩展 |
| 形态 | 工具元数据指向 `ui://` 资源（`text/html;profile=mcp-app`）；界面和宿主用 MCP JSON-RPC over postMessage 通信 |
| 核心概念 | 预声明的 UI 资源；CSP 与权限声明；沙箱 iframe 隔离；宿主上下文（主题、显示模式） |
| 当前版本 | Stable（规范 `2026-01-26`）；草案新增"App 提供的工具"（界面注册工具给模型调用，并与 WebMCP 互通）等；SDK 2.1.0 |
| 什么时候用 | MCP Server 需要给用户一个完整的交互界面 |
| 官网 | [MCP Apps 文档](https://modelcontextprotocol.io/docs/extensions/apps) |
| 本站 | [MCP Apps](../../ui/mcp-apps/) |

### Matrix

**开放、去中心化的 IM 协议。** 用户在房间里收发事件，房间历史由服务器保存、多端同步。人和 Agent 都是房间成员，适合承载多人、多 Agent、持久的会话。

| 项 | 内容 |
|---|---|
| 两端 | 任意多个客户端（人或程序）↔ homeserver ↔ 其他 homeserver（联邦） |
| 发起 / 托管 | 2014 年发布；非营利的 Matrix.org Foundation 维护 |
| 形态 | HTTP JSON API：Client-Server API、Server-Server API（联邦）、Application Service API（Bot 和网关接入） |
| 核心概念 | homeserver、房间、事件（消息事件、状态事件、临时事件）、成员与权限等级、线程、回复、编辑、端到端加密 |
| 当前版本 | v1.19（2026-07） |
| 和 AG-UI 的分工 | Matrix 管"一段关系"（持久、多方），AG-UI 管"一次运行"（实时、过程） |
| 什么时候用 | 把 Agent 放进群聊；人和 Agent 混合团队；需要持久历史、多端、离线通知 |
| 官网 | [spec.matrix.org](https://spec.matrix.org/) |
| 本站 | [Matrix](../../ui/matrix/)，[采纳情况](../../ui/matrix/adoption/)，[分工与选型](../../ui/matrix/division/) |

## 发现与身份

### ANS

**Agent Name Service：基于 DNS 和证书给 Agent 可验证的名字和身份。** 思路是复用互联网已有的信任基础设施（域名、证书、透明日志），而不是另起一套。

| 项 | 内容 |
|---|---|
| 两端 | Agent 运营方 ↔ 注册机构（Registration Authority）；调用方 ↔ DNS 与透明日志 |
| 发起 / 托管 | 社区发起（DistributedApps.ai 的 Ken Huang 主导初始开发）；2026-11 成为 Linux Foundation 项目，GoDaddy、Cisco、Cloudflare、DigiCert、OWASP 等参与 |
| 形态 | 名字格式为"版本 + 域名"，如 `ans://v1.0.0.payments.example.com`，新版本就是新注册；运营方在 DNS 发布 SVCB、TXT、TLSA 等记录；注册机构验证域名控制权后签发身份，并写入透明日志 |
| 核心概念 | 注册机构、ANS 身份证书、透明日志；认证用双向 TLS 或应用层 DPoP；另有 Trust Index 规范给 Agent 打信任分 |
| 当前状态 | 规范仍是草案 |
| 什么时候用 | 需要在开放网络上确认"这个 Agent 真是某家公司的" |
| 官网 | [ansinfo.ai](https://ansinfo.ai/) |
| 本站 | [ANS](../../identity/ans/) |

### AGNTCY

**Cisco 发起的多 Agent 基础设施，目标是"Agent 互联网"。** 不是单个协议，而是一组组件：怎么描述 Agent、在哪里登记和查找、怎么安全地传消息、怎么证明身份。

| 项 | 内容 |
|---|---|
| 两端 | Agent ↔ 目录服务；Agent ↔ Agent（消息层） |
| 发起 / 托管 | Cisco 2025-03 开源，LangChain、Galileo 参与；2025-07 进入 Linux Foundation，Dell、Google Cloud、Oracle、Red Hat 为创始成员 |
| 主要组件 | **OASF**（描述 Agent 属性、技能、能力的数据模型，覆盖 A2A 和 MCP）；**Agent Directory Service**（联邦式的发布、验证、查找）；**SLIM**（安全消息层，支持发布订阅、流式和 MLS 加密）；**Identity**（DID 与可验证凭证）；可观测性与评估 |
| 和其他协议 | 不替代 A2A、MCP，而是给它们提供目录、身份和传输；目录服务支持验证 ANS 身份 |
| 什么时候用 | 企业内部需要一个 Agent 注册中心和统一的身份、消息基础设施 |
| 官网 | [docs.agntcy.org](https://docs.agntcy.org/) |
| 本站 | [AGNTCY](../../identity/agntcy/) |

### ANP

**Agent Network Protocol：基于 DID 的去中心化 Agent 网络。** 目标是让任意两个 Agent 不经过中心平台就能互相认证、协商怎么通信，常被称为"Agent 互联网的 HTTP"。

| 项 | 内容 |
|---|---|
| 两端 | Agent ↔ Agent（点对点） |
| 发起 / 托管 | 开源社区（常高伟发起），2024 年起；在 W3C AI Agent Protocol 社区组孵化（社区组不等于 W3C 标准） |
| 形态 | 建立在 HTTP、DNS、TLS 等现有基础设施之上，分三层：身份与通信层（`did:wba`、WNS、DID 认证、安全消息）；元协议层（Agent 之间协商用什么协议交流，草案）；应用层（Agent 描述与发现，以及支付等领域协议） |
| 核心概念 | `did:wba`：基于 Web 的 DID 方法，用域名托管 DID 文档，提供跨域可验证身份 |
| 当前版本 | ANP 1.2 |
| 什么时候用 | 跨组织、去中心化的 Agent 互联；关注不依赖中心平台的身份 |
| 官网 | [agent-network-protocol.com](https://agent-network-protocol.com/) |
| 本站 | [ANP](../../identity/anp/) |

## 支付与商业

### AP2

**Agent Payments Protocol：证明"这笔付款是用户真实授权的"。** Agent 替人付钱，最大的问题是商家和支付网络怎么知道这是用户的意思。AP2 用签名的授权凭证（mandate）回答这个问题。

| 项 | 内容 |
|---|---|
| 两端 | 购物 Agent、凭证提供方（钱包）、商家、商家的支付处理方、可信界面（用户确认的地方） |
| 发起 / 托管 | Google，2025-09 发布；2026-04 捐给 FIDO Alliance |
| 形态 | A2A 和 MCP 的开放扩展；授权凭证是防篡改、加密签名的数字对象（SD-JWT） |
| 核心概念 | v0.2 定义两种 mandate：**Checkout Mandate**（买什么）和 **Payment Mandate**（怎么付）。每种都分"开放"阶段（用户给出约束，如预算）和"封闭"阶段（最终确认） |
| 当前版本 | v0.2（2026-04）。早期版本里的 Intent Mandate、Cart Mandate 在 v0.2 规范中已不再出现 |
| 和 UCP 的关系 | AP2 明确设计为与 UCP 兼容，作为商业协议里的安全部分 |
| 官网 | [ap2-protocol.org](https://ap2-protocol.org/) |
| 本站 | [AP2](../../payment/ap2/) |

### UCP

**Universal Commerce Protocol：商家把商品目录、购物车、结账统一开放给各家 Agent。** 商家接一次，所有支持 UCP 的 Agent（Gemini、AI 搜索等）都能代用户下单。

| 项 | 内容 |
|---|---|
| 两端 | Agent / 平台 ↔ 商家 ↔ 支付方 |
| 发起 / 托管 | Google 与 Shopify 等，2026-01 发布；由多家公司组成的 Tech Council 治理 |
| 形态 | REST 和 JSON-RPC 传输，内置 MCP、A2A 绑定；支付授权用 AP2 |
| 当前版本 | `2026-08-25`（版本号是日期） |
| 核心能力 | 目录（Catalog）、购物车（Cart）、结账（Checkout）、身份关联（OAuth 2.0）、订单（Order）；酒店预订、外卖等在草案中 |
| 官网 | [ucp.dev](https://ucp.dev/) |
| 本站 | [UCP](../../payment/ucp/) |

### Agentic Commerce Protocol

**Agent 平台与商家之间的结账接口。** ChatGPT 里的即时结账就基于它：Agent 在对话里替用户创建、更新、完成一个结账会话，支付凭证由支付服务商托管。

| 项 | 内容 |
|---|---|
| 两端 | Agent 平台（如 ChatGPT）↔ 商家；Agent 平台 ↔ 支付服务商（如 Stripe） |
| 发起 / 托管 | OpenAI 与 Stripe，2025-09-29 发布；两家为创始维护者，Meta 已加入技术指导委员会；Apache 2.0 |
| 形态 | REST 和 MCP：`POST /checkout_sessions` 创建，`POST /checkout_sessions/{id}` 更新，`.../complete` 完成，`.../cancel` 取消；请求头带 `API-Version`（日期格式） |
| 核心概念 | **结账会话**；**委托支付**（`delegate_payment`）：支付服务商发一个有额度、有效期、可限单次使用的令牌，商家拿它扣款，Agent 平台接触不到卡号 |
| 当前版本 | API 版本 `2026-04-17`（beta）；新增购物车、商品 Feed、订单、MCP 绑定、`/.well-known/acp.json` 发现文档 |
| 和 UCP 的关系 | 定位重叠、互为竞争；Stripe 同时参与两边 |
| 官网 | [agenticcommerce.dev](https://agenticcommerce.dev/) |
| 本站 | [Agentic Commerce Protocol](../../payment/agentic-commerce/)；注意它也缩写为 ACP，见 [ACP 辨析](../acp-disambiguation/) |

### x402

**用 HTTP 402 状态码让 Agent 按次付费。** 服务端对没付钱的请求返回 402 和价格，客户端签名付款后重发请求。主要用稳定币，适合 API 调用、数据、内容这类小额高频付费。

| 项 | 内容 |
|---|---|
| 两端 | 客户端（Agent）↔ 资源服务器 ↔ 结算服务（facilitator） |
| 发起 / 托管 | Coinbase，2025-05 发布；2026-04 起由 x402 Foundation（Linux Foundation）托管，Cloudflare、Stripe、Google、Visa、Mastercard 等支持 |
| 形态 | 纯 HTTP。V2 用三个头：`PAYMENT-REQUIRED`（402 响应里的付款要求）、`PAYMENT-SIGNATURE`（客户端重发时带的签名付款）、`PAYMENT-RESPONSE`（结算结果） |
| 流程 | 请求 → 402 + 价格和可接受的付款方式 → 客户端签名重发 → 服务端请结算服务验证 → 提供资源 → 结算 |
| 资产 | EVM 链和 Solana 上的代币，最常用 USDC |
| 什么时候用 | Agent 按次购买 API、数据，不需要预先注册账号和绑卡 |
| 官网 | [x402.org](https://x402.org/) |
| 本站 | [x402](../../payment/x402/) |

## 其他值得知道的

| 名称 | 是什么 |
|---|---|
| goose | Block 开源的 Agent，AAIF 创始项目；是实现，不是协议 |
| Open Responses | OpenAI 贡献给 AAIF 的开放 Responses API 规范（2026-10） |
| OpenEnv、OpenSandbox | Hugging Face、阿里巴巴贡献给 AAIF 的 Agent 运行环境、沙箱项目（2026-10） |
| Agent Communication Protocol | IBM 的 Agent 间协议，2025-08 已并入 A2A |
| Agent Connect Protocol | AGNTCY 定义的远程 Agent 调用接口，见 [ACP 辨析](../acp-disambiguation/) |
