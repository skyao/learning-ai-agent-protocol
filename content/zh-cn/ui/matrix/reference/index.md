---
title: "Matrix 参考资料"
linkTitle: "参考资料"
weight: 100
date: 2026-12-03
description: >
  Matrix 规范、提案、实现、Bot 项目和阿里 AgentTeams 相关资料
---

## 规范

- [Matrix Specification](https://spec.matrix.org/)，[v1.19](https://spec.matrix.org/v1.19/)（2026-07-08）
- [Client-Server API](https://spec.matrix.org/latest/client-server-api/)
- [Application Service API](https://spec.matrix.org/latest/application-service-api/)
- [Room versions](https://spec.matrix.org/latest/rooms/)
- [v1.19 变更日志](https://spec.matrix.org/v1.19/changelog/v1.19/)、[v1.18 变更日志](https://spec.matrix.org/v1.19/changelog/v1.18/)
- 规范源文件：[matrix-org/matrix-spec](https://github.com/matrix-org/matrix-spec)，客户端模块在 `content/client-server-api/modules/`

## 与 Agent 相关的提案（MSC）

| MSC | 内容 | 状态（2026-12） |
|---|---|---|
| [MSC4471](https://github.com/matrix-org/matrix-spec-proposals/pull/4471) | 房间事件的流式临时更新，主要面向 AI / LLM | 开放，需要实现 |
| [MSC2477](https://github.com/matrix-org/matrix-spec-proposals/pull/2477) | 用户自定义临时事件 | 开放，停滞；2026-11 有评审建议以 MSC4354 代替并关闭 |
| [MSC4354](https://github.com/matrix-org/matrix-spec-proposals/pull/4354) | 粘性事件：有效期内保证送达的普通事件 | 已通过（2026-10-20），规范正文已合入主分支，标记为 v1.20 新增 |
| [MSC4140](https://github.com/matrix-org/matrix-spec-proposals/pull/4140) | 可取消的延迟事件：让服务器在指定延迟后代发事件，可取消、可重置 | 已通过（2026-09-08），规范正文已合入主分支，标记为 v1.20 新增 |
| [MSC4186](https://github.com/matrix-org/matrix-spec-proposals/pull/4186) | 简化滑动同步 | 已通过（2026-06-29），规范正文未写 |
| [MSC2409](https://github.com/matrix-org/matrix-spec-proposals/pull/2409) | 临时事件推送给 AppService | 已合并（v1.13） |
| [MSC3202](https://github.com/matrix-org/matrix-spec-proposals/pull/3202) | 加密 AppService | 开放 |
| [MSC4203](https://github.com/matrix-org/matrix-spec-proposals/pull/4203) | to-device 事件推送给 AppService | 开放 |
| [MSC4133](https://github.com/matrix-org/matrix-spec-proposals/pull/4133) | 扩展资料字段 | 已合并 |
| [MSC3381](https://github.com/matrix-org/matrix-spec-proposals/pull/3381) | 投票 | 已通过，未进规范 |
| [MSC1767](https://github.com/matrix-org/matrix-spec-proposals/pull/1767) | 可扩展事件 | 已通过，被阻塞 |
| [Widget API v2](https://github.com/matrix-org/matrix-spec-proposals/issues/3803) | 房间内嵌网页 | 评审中 |

## 实现

- [Synapse](https://github.com/element-hq/synapse)
- [Tuwunel](https://github.com/matrix-construct/tuwunel)
- [Continuwuity](https://continuwuity.org/)
- [Dendrite](https://github.com/element-hq/dendrite)（仅安全维护）
- SDK：[mautrix-go](https://github.com/mautrix/go)、[mautrix-python](https://github.com/mautrix/python)、matrix-js-sdk、matrix-rust-sdk

## Bot 项目

- [baibot](https://github.com/etkecc/baibot)：活跃的 LLM Bot，[功能说明](https://github.com/etkecc/baibot/blob/main/docs/features.md)
- [matrix-chatgpt-bot](https://github.com/matrixgpt/matrix-chatgpt-bot)：已归档（2024-09），推荐迁移到 baibot
- [mautrix-go PR #473](https://github.com/mautrix/go/pull/473)：Beeper 基于 to-device 事件的流式框架

## 采纳情况

见[采纳情况](../adoption/)页末的来源汇总。

## 阿里 AgentTeams

- [agentscope-ai/AgentTeams](https://github.com/agentscope-ai/AgentTeams)
- [阿里云 AgentTeams 产品页](https://www.aliyun.com/product/agentteams)
- [What Does Alibaba Cloud's Agent Infra Look Like](https://www.alibabacloud.com/blog/what-does-alibaba-clouds-agent-infra-look-like_603177)（2026-05-26）
- [AgentTeams 深度解析：多 Agent 协作为什么跑在 Matrix 房间里](https://www.cnblogs.com/itech/p/23206961)（2026-10-06）
- [让复杂任务由团队完成：阿里云 AgentCore 多 Agent 协作架构及实践](https://www.cnblogs.com/alisystemsoftware/p/23577216)（2026-11-06）

## 其他

- [Matrix Conference 2026 回顾](https://matrix.org/blog/2026/10/30/conference-2026-wrap-up/)
- [Matrix（协议）- 维基百科](https://zh.wikipedia.org/zh-hans/Matrix_(%E5%8D%8F%E8%AE%AE))
