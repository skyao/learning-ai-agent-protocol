---
title: "Matrix 采纳情况：谁在用，证据是什么"
linkTitle: "采纳情况"
weight: 15
date: 2026-12-04
description: >
  逐项核实的 Matrix 采纳清单（政府、国际组织、医疗、开源社区、商业产品），按证据强度分级，附基金会治理、生态规模和需要主动承认的短板
---

> 核实时间：2026-12-04。尽量使用机构自己的发布、主流媒体报道和 Matrix.org Foundation 的公开报告；只出现在 Element（Matrix 最大的商业公司）营销材料或会议演讲摘要里的，单独标注。引用为原文摘录。

## 结论先行

- **欧洲公共部门的事实标准**：法国（Tchap）、德国（联邦国防军、BundesMessenger、医疗 TI-Messenger）、瑞典、比利时、欧盟委员会都在用，荷兰、巴西在建。Matrix.org Foundation 的年报说 "Matrix has become the de facto standard for public sector organisations in Europe"
- **国际组织在用**：NATO 的 NI2CE 消息工具、联合国国际计算中心（UNICC）面向 100 多个联合国机构的通信服务
- **已经有法律或行业规范层面的强制**：德国医疗数字化机构 gematik 把 Matrix 定为 TI-Messenger 的基础，医院、诊所、医保公司和参保人之间的消息都走它
- **跨机构联邦已经跑通**：2026 年 5 月瑞典两个政府机构用不同厂商的产品（一个是 Matrix 原生产品，一个是 Rocket.Chat）互通；2026 年 10 月五个公共机构在三国两组织之间做了联邦演示
- **主流开源社区的聊天工具**：KDE、GNOME 等
- **短板**：消费级市场几乎没有份额；基金会资金紧张、过度依赖 Element；中国大陆没有找到规模化采用的公开案例

## 证据分级

| 级别 | 含义 |
|---|---|
| **A** | 采用方自己的发布，或主流媒体（The Register、heise 等）的报道 |
| **B** | Matrix.org Foundation 的公开报告、博客，或采用方在 Matrix 大会上的演讲摘要 |
| **C** | 只有 Element 等厂商的营销材料或个人说法，没有找到采用方或媒体的确认 |

## 政府与公共部门

| 采用方 | 产品 / 项目 | 级别 | 现状与规模 | 证据（原文） |
|---|---|---|---|---|
| 法国政府（DINUM） | Tchap，La Suite 的聊天组件 | A | 2019 年上线，覆盖所有部委；2025-10 成为**第一个**付费加入 Matrix.org Foundation 的国家（Silver 会员） | [The Register，2025-10-30](https://www.theregister.com/2025/10/30/france_matrix)："Tchap is used by more than 600,000 public officials"；"becoming the first country to do so" |
| 德国联邦国防军 | BwMessenger（BWI 运营） | A | 2020 年定为国防军统一消息标准，上线时 5 万个授权；Element 称现有 10 万以上活跃用户 | [BWI，2020-11-16](https://www.bwi.de/news-blog/news/artikel/open-source-matrix-ist-einheitlicher-messenger-standard-fuer-die-bundeswehr)："Die auf dem Open-Source-Protokoll Matrix basierende Lösung"；用户数见 [Element 案例](https://element.io/case-studies/bundeswehr)（C 级） |
| 德国联邦、州、地方政府 | BundesMessenger | C | 2023-12 发布 | [Element 案例](https://element.io/case-studies/bundeswehr)："a secure Matrix-based messenger and collaboration solution" |
| 欧盟委员会 | 基于 Matrix / Element 的数字工作区服务 | A / B | 2025-10 还在试点，定位是替代 Signal 的备用工具，明确不替代 Teams；2026 年大会上介绍了生产环境部署 | [The Register，2025-10-30](https://www.theregister.com/2025/10/30/france_matrix)："had no plans to replace Microsoft Teams as its primary platform"；[Matrix 大会 2026 演讲](https://element.io/en/matrix-conference-presentations-2026)："deploying a production ready communication service" |
| 瑞典 Försäkringskassan（社保局）、Trafikverket（交通局） | SAFOS Chatt（Matrix）与 Rocket.Chat 互通 | A | 2026-05 起试点联邦，计划 2026 年夏天后扩大；背后是 40 多个机构参加的 eSam 合作计划 | [heise，2026-06-03](https://www.heise.de/en/news/Matrix-Messenger-Rocket-Chat-Swedish-authorities-communicate-interoperably-11316951.html)："have successfully connected their previously separate communication systems" |
| 比利时联邦政府 | BEAM（Belgian Secure Communications 运营） | A | 2026-03 推出，面向公务员和军队，**最多**可服务约 75 万人；用的是开源栈的自有分支 | [Resilience Media，2026-03-28](https://resiliencemedia.co/a-beam-of-light-for-eu-sovereignty-as-belgium-rolls-out-matrix-based-messaging-app-for-government/)："could eventually serve around 750,000 users" |
| 瑞士邮政、奥地利医疗系统、乌克兰政府部门 | — | A（转述） | The Register 列为采用方，没有给规模 | [The Register，2026-02-09](https://www.theregister.com/on-prem/2026/02/09/matrix-messaging-gaining-ground-in-government-it/4663932) |
| 卢森堡政府、德国 FITKO | — | B | 在 2026 年 Matrix 大会上分享了采用经验 | [大会回顾，2026-10-30](https://matrix.org/blog/2026/10/30/conference-2026-wrap-up/) |
| 荷兰（含国防部）、巴西联邦政府 | — | B | 在建 | 同上："Deployments in development"（巴西、荷兰） |
| 德国石勒苏益格-荷尔斯泰因州 | — | B | 参加了 2026-10 的跨境联邦演示 | 见下文"联邦演示" |

总量上的说法：

- Matrix 大会 2026 的一场演讲摘要说："Across Europe, more than 20 governments have already chosen Matrix"（B，[大会日程](https://2026.matrix.org/watch/)）
- 大会回顾："Civil servants from 15 different nations and intergovernmental organizations shared their decisions"（B）
- Element 的说法是与 30 多个政府合作（C，转引自 Resilience Media）；Matrix 联合创始人 Hodgson 对 The Register 说"currently talking to circa 35 countries"（C）

### 跨境联邦演示（2026-10-21，瑞典马尔默）

DINUM（法国 Tchap）、NATO 盟军转型司令部、Försäkringskassan（瑞典）、欧盟委员会、石勒苏益格-荷尔斯泰因州：五个机构、五套各自运营的部署，在一个房间里对话。Element 的原话是 "Five public sector organisations, five sovereign run deployments, one conversation, spanning three countries and two international institutions"。**这是概念验证**，在与正式部署同一基础设施上的演示环境里进行，不是正式上线。（B/C，[Element 博客](https://element.io/blog/matrix-come-here-the-worlds-first-cross-border-government-federation-demo/)）

## 国际组织

| 采用方 | 现状 | 级别 | 证据 |
|---|---|---|---|
| NATO | NI2CE 消息工具，定位为 WhatsApp、Signal 的替代品；参加了马尔默联邦演示 | B | [大会回顾](https://matrix.org/blog/2026/10/30/conference-2026-wrap-up/)。本次没有找到 NATO 自己的页面 |
| 联合国国际计算中心（UNICC） | 计划为 100 多个联合国机构提供主权、可联邦的通信服务 | B | 同上："to serve 100 UN entities with sovereign, federated communications" |
| 联合国 | 用 Matrix 做内部的隔离网通信工具 | C | [The Register](https://www.theregister.com/on-prem/2026/02/09/matrix-messaging-gaining-ground-in-government-it/4663932) 转述 Hodgson 的说法 |
| 国际刑事法院（ICC） | 迁移到德国的 openDesk，其中聊天组件是 Element | A | 同上："The ICC is switching to OpenDesk instead, which uses Element for chat" |

## 医疗：德国 TI-Messenger

这是 Matrix 被**行业规范强制采用**的例子，也是最能说明"标准"属性的案例。

| 项 | 内容 | 来源 |
|---|---|---|
| 是什么 | 德国医疗数字化机构 gematik 规定的医疗通信标准，基于 Matrix；多家厂商各自实现，互相联邦 | [heise](https://www.heise.de/en/news/Matrix-Messenger-Rocket-Chat-Swedish-authorities-communicate-interoperably-11316951.html)："based on the protocol" |
| 规范演进 | gematik 计划把规范基线升到 Matrix v1.15；TI-Messenger Pro 1.1 计划 2026 年发布 | [gematik wiki](https://wiki.gematik.de/display/TIMCOMP/2026/03) |
| 实际使用（2026-03-09） | 7,309 家机构在用；254,952 名参保人通过电子病历 App 注册；自 2024 年以来共 500,577 次活动。报道标题就是"TI-Messenger 使用得很克制" | [Pharmazeutische Zeitung，2026-03-09](https://www.pharmazeutische-zeitung.de/ti-messenger-werden-verhalten-genutzt-163458/)："dass sich die Nutzung bisher in Grenzen hält" |
| 覆盖面的说法 | 连接 15 万多家医疗机构，2025-07 覆盖 7,400 万法定参保人，"largest Matrix deployment worldwide" | 大会演讲摘要（B），指的是**可达范围**，不是活跃使用 |
| 基金会关系 | gematik 是 Matrix.org Foundation 的 Silver 会员 | [会员列表](https://matrix.org/foundation/members/) |

两组数字差别很大，说服时要讲清楚：**规模在于"被强制接入"，实际活跃度还在爬坡**。

## 开源社区

| 社区 | 现状 | 证据 |
|---|---|---|
| KDE | 官方实时沟通工具；自己开发了 Matrix 客户端 NeoChat | [KDE Community Wiki](https://community.kde.org/Matrix)（2026-09 更新）："KDE is officially using Matrix for real-time collaboration within the community" |
| GNOME | 用自己的 Matrix 实例做即时通讯；GNOME 的 Fractal 是 Matrix 客户端 | [GNOME Wiki（已归档）](https://wiki.gnome.org/GettingInTouch/Matrix)："The GNOME project is using a Matrix instance for its instant communications" |
| Mozilla、Fedora、Ubuntu、Debian | Matrix.org 称它们都用 Matrix 协作；本次这几家的官方页面抓取失败，没有直接确认 | [Matrix.org，2025-02](https://matrix.org/blog/2025/02/building-a-safer-matrix/)；Fedora 的做法见 [Fedora Magazine](https://fedoramagazine.org/fedora-chat-your-gateway-to-matrix/) |
| Gitter | 2020 年加入 Matrix 生态，之后改为原生 Matrix | Matrix.org 博客 2020-09-30 "Welcoming Gitter to Matrix!"、2020-12-07 "Gitter now speaks Matrix!" |

KDE e.V.、GNOME Foundation、Thunderbird、Eclipse Foundation 也出现在基金会的会员列表里。

## 商业产品与厂商

| 产品 / 公司 | 和 Matrix 的关系 | 级别 | 证据 |
|---|---|---|---|
| Element | Matrix 最大的商业公司，Matrix 的创始团队所在；提供 Element 客户端和 Element Server Suite（ESS）；基金会唯一的 Platinum 会员 | A | [会员列表](https://matrix.org/foundation/members/) |
| Rocket.Chat | 7.11 起**内置** Matrix 协议实现做联邦（不是桥接），9.0 起还支持 XMPP；属于付费功能，与 Matrix 的兼容性标注为 "Limited"（可靠兼容 v1.1），仍在调优 | A | [Rocket.Chat 文档](https://docs.rocket.chat/docs/federation)（2026-12-02）："Rocket.Chat federates over two protocols: Matrix and XMPP." |
| Automattic / Beeper | Beeper 是 Automattic 的产品，用 Matrix 的 bridgev2 接口做多平台桥接；Automattic 是基金会唯一的 Gold 会员，贡献基金会一半收入 | A | [Beeper 博客](https://blog.beeper.com/)："Beeper is a product of Automattic"；年报见下文 |
| 基金会 Silver 会员中的厂商 | Famedly（医疗）、Nordeck、connect2x、Ercom、LiveKit、Discourse、XWiki、Pangea Chat 等 | A | [会员列表](https://matrix.org/foundation/members/) |
| 阿里 AgentTeams | 多 Agent 协作系统，用 Matrix 房间承载人和 Agent 的协作 | A | 见 [AgentTeams 案例](../agentteams/) |

## 生态规模

| 指标 | 数值 | 来源 |
|---|---|---|
| 可联邦的服务器 | 19,935 台（其中 20.8% 公开房间目录） | [This Week in Matrix，2026-07-31](https://www.matrix.org/blog/2026/07/31/this-week-in-matrix-2026-07-31/)，引用第三方目录 matrixrooms.info |
| 服务端软件占比 | Synapse 78.8%、Continuwuity 8.2%、Conduit 2.9%、Dendrite 1.6% | 同上 |
| Matrix 大会 2026 | 340 多人参会，70 场演讲 | [大会回顾](https://matrix.org/blog/2026/10/30/conference-2026-wrap-up/) |

没有找到 2026 年可信的"Matrix 账号总数"。网上流传的约 1.1 亿个 Matrix ID 来自 Synapse 的自愿统计，没有日期，不建议引用。另外，政府部署大多不联邦或只在封闭网络内联邦，不会出现在上面的服务器统计里。

## 基金会与治理

| 事实 | 来源 |
|---|---|
| 规范由非营利的 Matrix.org Foundation 维护，变更走公开的 MSC 流程；理事会每年改选一半 | [Matrix.org](https://matrix.org/) |
| 会员分级：个人 $60/年；Silver $2k–80k/年；Gold $200k/年；Platinum $500k/年 | [会员列表](https://matrix.org/foundation/members/) |
| 会员：Platinum 只有 Element；Gold 只有 Automattic；Silver 20 家左右，其中政府机构有法国 DINUM 和德国 gematik，还有 Rocket.Chat、Blender Foundation、LiveKit 等 | 同上 |
| 2025 财年（2024-11 至 2025-10）收入增长 38%，亏损从成本的 50% 降到 34%；Automattic 的会费占收入一半 | [年报，2026-03-27](https://matrix.org/blog/2026/03/annual-report/) |
| "the Foundation is still disproportionately dependent on Element's in-kind donations and financial support, which is unsustainable"；今年首要目标是收支平衡 | 同上 |
| 2026-11：会员数量与去年持平，没有新的大额 Silver 会员；Element 的实物支持只延续到 2027 年中，之后 Element 转为付费会员 | [理事会报告，2026-11-13](https://matrix.org/blog/2026/11/governing-board-report-2026h1/) |
| 2026 年基金会预算约 120 万美元（大会幻灯片图片的替代文本，正文没有写） | [大会回顾](https://matrix.org/blog/2026/10/30/conference-2026-wrap-up/) |

## 标准化与互通

- **IETF MIMI**（即时通讯互通工作组）没有采用 Matrix。据 Matrix 团队 FOSDEM 2024 的幻灯片，Matrix 先后两次提案（完整 Matrix、"Linearized Matrix"）都因为太重被否；MIMI 走的是基于 MLS 的自有方案（[MIMI 章程](https://datatracker.ietf.org/doc/charter-ietf-mimi/)、[FOSDEM 2024 幻灯片](https://archive.fosdem.org/2024/events/attachments/fosdem-2024-3345-opening-up-communication-silos-with-matrix-2-0-and-the-eu-digital-markets-act/slides/22568/2024-02-04_FOSDEM_DMA_with_Matrix_2_0_f7oic1B.pdf)）
- **欧盟《数字市场法》（DMA）互通**：Element 和 Meta 就 WhatsApp 互通接口有过合作，但 WhatsApp 的互通条款要求用户手动开启才可接收外部消息。消费级 IM 互通还没有因为 Matrix 而落地（据 [Matthew Hodgson 在 matrix.org 的文章](https://matrix.org/author/matthew-hodgson/)，本次未逐字核对）
- 也就是说，Matrix 是**事实标准**（大量部署、行业规范引用），不是**法定标准**（没有 IETF、ISO 等标准组织的标准号）

## 中国大陆

本次检索没有找到中国大陆政府或大型企业规模化采用 Matrix 的公开案例。能找到的主要是阿里 AgentTeams（见[案例](../agentteams/)）和一些自托管模板。国内政企 IM 主要是钉钉、飞书、企业微信等私有协议产品。

## 用于说服时的建议说法

可以说的：

1. **它是开放标准，不是某个产品**：规范公开、由非营利基金会维护，变更走公开提案；客户端和服务端有多家独立实现（Synapse、Continuwuity、Rocket.Chat 内置实现等），选了 Matrix 不会被锁定在某个厂商
2. **欧洲公共部门已经用它解决"主权"问题**：法国 60 万以上公务员、德国联邦国防军、欧盟委员会、比利时、瑞典、NATO、联合国机构都在用或在建；法国政府付费成为基金会会员
3. **有行业强制采用的先例**：德国医疗 TI-Messenger 把 Matrix 写进行业规范，多厂商实现互通。这说明它能承担"标准"的角色，而不只是一款聊天软件
4. **互通是真实发生的**：瑞典两家机构用不同厂商的产品互通；Rocket.Chat 原生支持 Matrix 联邦；马尔默的五方联邦演示
5. **对 Agent 场景友好**：人和 Agent 都是房间成员，有 AppService 接入、持久历史、权限模型，已经有阿里 AgentTeams 这样的多 Agent 产品采用（见本站[分工与选型](../division/)）

应该主动承认的（提前讲出来更有说服力）：

1. **消费级份额很小**：The Register 的原话是 "Compared to the messaging giants, Matrix remains a niche player"。它的优势在机构和社区，不在大众社交
2. **基金会资金紧张、依赖 Element**：基金会自己说这种依赖 "unsustainable"，2026 年还没实现收支平衡。主要服务端 Synapse 和主力客户端都由 Element 开发，Element 2023 年起把 Synapse 改为 AGPL 加商业双许可
3. **实际使用和"覆盖面"有差距**：TI-Messenger 覆盖 7,400 万参保人，但 2026 年初实际注册的参保人只有约 25 万
4. **很多数字来自厂商**：Element 的"30 多个政府"、联邦国防军"10 万以上活跃用户"等没有独立核实
5. **生态存在分叉**：比利时 BEAM 用的是自己的分支，Element 公开呼吁政府不要只分叉不回馈（[Element 博客，2026-03-25](https://element.io/blog/governments-need-to-adopt-matrix-responsibly/)）
6. **协议本身的空白**：没有标准的流式输出、加密 AppService 还没进规范、Matrix 2.0 的部分特性（滑动同步、MatrixRTC）还不在 v1.19 规范里（见本站 [Agent 接入](../bots/)）
7. **国内没有现成的大规模案例**，落地需要自建或选择海外厂商

## 来源汇总

媒体：[The Register，2026-02-09](https://www.theregister.com/on-prem/2026/02/09/matrix-messaging-gaining-ground-in-government-it/4663932)、[The Register，2025-10-30](https://www.theregister.com/2025/10/30/france_matrix)、[heise，2026-06-03](https://www.heise.de/en/news/Matrix-Messenger-Rocket-Chat-Swedish-authorities-communicate-interoperably-11316951.html)、[Resilience Media，2026-03-28](https://resiliencemedia.co/a-beam-of-light-for-eu-sovereignty-as-belgium-rolls-out-matrix-based-messaging-app-for-government/)、[Pharmazeutische Zeitung，2026-03-09](https://www.pharmazeutische-zeitung.de/ti-messenger-werden-verhalten-genutzt-163458/)

采用方：[BWI](https://www.bwi.de/news-blog/news/artikel/open-source-matrix-ist-einheitlicher-messenger-standard-fuer-die-bundeswehr)、[gematik wiki](https://wiki.gematik.de/display/TIMCOMP/2026/03)、[KDE](https://community.kde.org/Matrix)、[GNOME](https://wiki.gnome.org/GettingInTouch/Matrix)、[Fedora Magazine](https://fedoramagazine.org/fedora-chat-your-gateway-to-matrix/)、[Rocket.Chat 文档](https://docs.rocket.chat/docs/federation)、[Beeper 博客](https://blog.beeper.com/)

Matrix.org Foundation：[年报，2026-03-27](https://matrix.org/blog/2026/03/annual-report/)、[理事会报告，2026-11-13](https://matrix.org/blog/2026/11/governing-board-report-2026h1/)、[会员列表](https://matrix.org/foundation/members/)、[Matrix 大会 2026 回顾](https://matrix.org/blog/2026/10/30/conference-2026-wrap-up/)、[大会日程](https://2026.matrix.org/watch/)、[This Week in Matrix 2026-07-31](https://www.matrix.org/blog/2026/07/31/this-week-in-matrix-2026-07-31/)、[Building a Safer Matrix，2025-02](https://matrix.org/blog/2025/02/building-a-safer-matrix/)

厂商：[Element：联邦演示，2026-10-21](https://element.io/blog/matrix-come-here-the-worlds-first-cross-border-government-federation-demo/)、[Element：政府要负责任地采用 Matrix，2026-03-25](https://element.io/blog/governments-need-to-adopt-matrix-responsibly/)、[Element 联邦国防军案例](https://element.io/case-studies/bundeswehr)、[Matrix 大会 2026 公共部门演讲](https://element.io/en/matrix-conference-presentations-2026)

标准化：[IETF MIMI 章程](https://datatracker.ietf.org/doc/charter-ietf-mimi/)、[FOSDEM 2024：Matrix 2.0 与 DMA](https://archive.fosdem.org/2024/events/attachments/fosdem-2024-3345-opening-up-communication-silos-with-matrix-2-0-and-the-eu-digital-markets-act/slides/22568/2024-02-04_FOSDEM_DMA_with_Matrix_2_0_f7oic1B.pdf)
