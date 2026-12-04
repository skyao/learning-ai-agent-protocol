---
title: "概述"
linkTitle: "客户端概览"
weight: 10
date: 2026-12-02
description: >
  客户端包概览，介绍 `@ag-ui/client` 提供的 Agent 连接方式。
---

> 客户端包概览

## @ag-ui/client

Agent User Interaction Protocol 客户端 SDK 为 AI 系统提供 Agent 连接选项。本包构建在核心类型与事件之上，为 Agent 实现提供灵活的连接方式。

```bash
npm install @ag-ui/client
```

## AbstractAgent

`AbstractAgent` 是用于实现自定义 Agent 连接的基础 Agent 类。继承该类并实现 `run()`，即可把你自己的服务或 Agent 实现桥接到 AG-UI。

* [配置](../abstract-agent/#configuration) - 使用 Agent ID、消息和状态进行设置
* [核心方法](../abstract-agent/#core-methods) - 运行、中止和克隆功能
* [受保护方法](../abstract-agent/#protected-methods) -
  可扩展的钩子，用于自定义实现
* [属性](../abstract-agent/#properties) - 状态与消息
  跟踪

> [card] [AbstractAgent 参考](../abstract-agent/)
>
> 用于创建自定义 Agent 连接的基础类

## HttpAgent

基于 HTTP 的 Agent 连接的具体实现：

* [配置](../http-agent/#configuration) - URL 与请求头
  设置
* [方法](../http-agent/#methods) - HTTP 特有的执行与
  取消
* [受保护方法](../http-agent/#protected-methods) -
  可自定义的 HTTP 请求处理
* [属性](../http-agent/#properties) - 连接管理

> [card] [HttpAgent 参考](../http-agent/)
>
> 开箱即用的 Agent 连接 HTTP 实现，采用高效的
> 事件编码格式

## 中间件 {#middleware}

通过灵活的中间件系统转换并拦截流经 Agent 的事件流：

* [函数中间件](../middleware/#function-based-middleware) - 使用普通函数进行简单
  转换
* [类中间件](../middleware/#class-based-middleware) - 带配置的
  有状态中间件
* [内置中间件](../middleware/#built-in-middleware) -
  FilterToolCallsMiddleware 及更多
* [中间件模式](../middleware/#middleware-patterns) - 常见
  用例与示例

> [card] [中间件参考](../middleware/)
>
> 面向 AG-UI Agent 的强大事件流转换与过滤能力

## AgentSubscriber

事件驱动的订阅者系统，用于在 Agent 执行期间处理 Agent 生命周期事件与状态
变更：

* [事件处理器](../subscriber/#event-handlers) - 生命周期、
  消息、工具调用和状态事件
* [状态管理](../subscriber/#state-management) - 变更
  控制与传播处理
* [用法示例](../subscriber/#usage-examples) - 日志、
  持久化和错误处理模式
* [集成](../subscriber/#integration-with-agents) - 向 Agent
  注册并使用订阅者

> [card] [AgentSubscriber 参考](../subscriber/)
>
> 用于响应式 Agent 交互和中间件式
> 功能的完整事件系统

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/js/client/overview)
