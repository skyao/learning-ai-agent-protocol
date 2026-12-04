---
title: "A2A 参考资料"
linkTitle: "参考资料"
weight: 100
date: 2026-12-04
description: >
  A2A 的规范、源码、SDK、工具和一手发布
---

## 规范与源码

| 资料 | 说明 |
|---|---|
| [规范（最新版）](https://a2a-protocol.org/latest/specification/) | 1.0 规范正文 |
| [规范 1.0.0 固定版本](https://a2a-protocol.org/v1.0.0/specification) | 另有 0.3.0、0.2.6、0.1.0 的固定版本 |
| [What's New in v1.0](https://a2a-protocol.org/latest/whats-new-v1/) | 0.3 到 1.0 的变更全表和迁移说明 |
| [a2aproject/A2A](https://github.com/a2aproject/A2A) | 规范仓库：`docs/specification.md`、`specification/a2a.proto`、`docs/topics/`、`adrs/` |
| [a2a.proto](https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto) | 唯一的规范性定义 |
| [CHANGELOG](https://github.com/a2aproject/A2A/blob/main/CHANGELOG.md)、[Releases](https://github.com/a2aproject/A2A/releases) | 版本历史 |
| [GOVERNANCE.md](https://github.com/a2aproject/A2A/blob/main/GOVERNANCE.md) | TSC 成员和章程 |

本章写作时 a2a-protocol.org 无法访问，内容依据仓库中的同一份源文件（2026-12-04 的 main 分支）。

## 官方 topics 文档

仓库 `docs/topics/` 下，网站上对应 `a2a-protocol.org/latest/topics/...`：

| 文档 | 内容 |
|---|---|
| what-is-a2a、key-concepts | 入门 |
| life-of-a-task | Message 与 Task 的选择、任务不可变、并行跟进、产物修订 |
| agent-discovery | 三种发现方式、保护 Agent Card、缓存 |
| streaming-and-async | 流式与推送通知 |
| extensions、extension-and-binding-governance | 扩展机制与治理 |
| enterprise-ready | 安全、追踪、监控 |
| multi-tenancy | 多租户 |
| custom-protocol-bindings | 自定义绑定 |
| a2a-and-mcp | 和 MCP 的关系 |

## SDK 与工具

| 资料 | 说明 |
|---|---|
| [a2aproject 组织](https://github.com/a2aproject) | 所有官方仓库 |
| [a2a-python](https://github.com/a2aproject/a2a-python)、[a2a-go](https://github.com/a2aproject/a2a-go)、[a2a-java](https://github.com/a2aproject/a2a-java)、[a2a-js](https://github.com/a2aproject/a2a-js)、[a2a-dotnet](https://github.com/a2aproject/a2a-dotnet)、[a2a-rs](https://github.com/a2aproject/a2a-rs) | 官方 SDK |
| [a2a-samples](https://github.com/a2aproject/a2a-samples) | 示例和示例扩展 |
| [a2a-inspector](https://github.com/a2aproject/a2a-inspector) | 验证工具 |

## 一手发布

- [Google Developers Blog：Announcing the Agent2Agent Protocol](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)（2025-04-09）
- [Linux Foundation：A2A 项目成立](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)（2025-06-23）
- [LF AI & Data：ACP 并入 A2A](https://lfaidata.foundation/?p=7689)（2025-08）
- [Linux Foundation：A2A 超过 150 家组织](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year)（2026-04-09）

## 本站相关

- [协议逐个介绍：A2A](../../overview/protocols/#a2a)
- [治理归属](../../overview/governance/)
- [ACP 辨析](../../overview/acp-disambiguation/)
- [Matrix 分工与选型：任务与产物放在哪里](../../ui/matrix/division/#任务与产物放在哪里)
- [AG-UI 事件：任务完成后的产物](../../ui/ag-ui/events/#任务完成后的产物没有专门事件用现有事件组合)
