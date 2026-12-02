---
title: "核心概念"
linkTitle: "核心概念"
weight: 20
date: 2026-12-02
description: >
  AG-UI 的运行模型、事件、消息、状态、工具与人在回路机制
---

本部分介绍 AG-UI 的核心概念。建议按下面的顺序阅读：

1. [架构](architecture/)：Agent、客户端、事件流之间的关系，以及一次运行的完整过程
2. [Agent](agents/)：`AbstractAgent`、`run`、`connect` 等接口
3. [事件](events/)：事件信封、8 个事件家族与 31 种事件类型
4. [消息](messages/)：消息角色、内容类型与工具调用表示
5. [元数据](metadata/)：在事件、消息和工具调用上附加额外信息
6. [推理](reasoning/)：把模型的思考过程流式展示给用户
7. [状态](state/)：共享状态的快照、增量与 JSON Patch
8. [中断](interrupts/)：人在回路的暂停与恢复
9. [序列化](serialization/)：事件流的历史恢复、分支与压缩
10. [工具](tools/)：前端工具、后端工具与工具调用生命周期
11. [子代理](subagents/)：把一次运行的输出归属到具体的子代理
12. [中间件](middleware/)：拦截、转换和过滤事件流
13. [能力](capabilities/)：Agent 在运行前声明自己支持的特性
14. [生成式 UI](generative-ui-specs/)：AG-UI 与 A2UI、MCP Apps 等规范的关系
