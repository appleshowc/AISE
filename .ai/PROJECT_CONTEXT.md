# Project Context

## 1. 项目概述

<!-- 简单介绍项目业务内容和代码仓情况 -->

例如：

当前目录是项目级规则与设计资料仓，用于沉淀跨仓协作背景、接口标准、功能方案和 AI 开发约束。具体代码实现分布在多个代码仓中。

## 2. 多仓关系

<!-- 列表说明代码仓位置及用途 -->

例如：

| 仓库 | 路径 | 角色 |
|------|------|------|
| 规则与设计资料 | `/.ai` | 项目级规则、接口标准、功能设计、跨仓上下文 |
| 后端服务 | `/xxx` | Spring Cloud 微服务后端，提供认证、系统管理等服务能力 |
| 前端主应用 | `/xxx` | 主应用，负责门户、布局、认证后的主框架与微前端集成 |
| 业务系统前端 | `/xxx` | xxx相关业务前端，可作为微前端子应用接入主应用 |

## 3. 架构概览

<!-- 简单说明各仓技术架构，可用 mermaid 图表示调用关系 -->

例如：

整体形态：

- 后端：微服务架构，网关统一路由与鉴权，服务间通过 Feign 等方式调用。
- 前端：Vue 3 单页应用体系，主应用通过微前端方式集成业务子系统。
- 规则仓：不承载运行代码，主要用于跨仓上下文、需求规则、接口约定和 AI 协作规范。

典型调用关系：

```mermaid
flowchart LR
  User["用户浏览器"] --> MainFE["主应用"]
  MainFE --> BusinessFE["xxx业务子系统"]
  MainFE --> Gateway["后端网关"]
  BusinessFE --> Gateway
  Gateway --> Services["微服务集群"]
  Services --> Middleware["数据库 / Redis / Kafka / Nacos 等中间件"]
```

## 4. 技术栈概述

### 后端

<!-- 简单说明技术栈，没有则省略 -->

例如：

后端仓 `xxx` 为 Maven 多模块项目，主要技术包括：

- Java / Spring Boot / Spring Cloud / Spring Cloud Alibaba
- Nacos 注册与配置中心
- Spring Cloud Gateway
- OpenFeign
- Spring Security OAuth2 + JWT
- MyBatis / MyBatis-Plus
- Redis、Kafka、Druid、Sentinel、Spring Boot Admin 等平台能力

后端目录中 `xxx-*` 偏平台基础能力，`yyy` 偏业务模块。

### 前端

<!-- 简单说明技术栈，没有则省略 -->

例如：

前端仓均为 Vue 3 + Vite + TypeScript + pnpm workspace 体系，普遍使用：

- Vue 3、Vue Router、Pinia
- Vite、TypeScript、pnpm workspace
- Element Plus
- Axios
- Wujie 微前端相关能力

版本号不在本项目级上下文中固化，以对应仓的 `package.json`、`pnpm-workspace.yaml`、`.nvmrc` 和锁文件为准。

## 5. 规则文档边界

<!-- 简单说明各仓AI规范来源 -->

例如：

本文件只描述项目级关系和技术栈概览，不记录具体启动命令、构建命令、Lint 命令、开发规范细则。

具体规则入口：

- 当前规则仓：`AGENTS.md`、`.ai/PLAYBOOK.md`、`.ai/features/`
- 代码仓：`xxx/AGENTS.md`、`xxx/aidocs/`

当项目级上下文与具体代码仓规则冲突时，以具体代码仓规则和源码实际实现为准。

## 7. 协作原则

<!-- 按需进行规则补充或调整 -->

- 先判断需求涉及哪个仓，再读取该仓规则文档。
- 前后端联动需求需同时确认后端服务名、接口路径、前端接口映射和微前端路由配置。
- 微前端相关问题需区分主应用承载逻辑与子应用自身逻辑。
- 不在规则仓中替代各代码仓的启动、构建、依赖版本说明，避免不同版本阶段的信息互相污染。
- 修改代码前先确认是否已有同类实现，优先复用既有模块、组件、Service、API 和工具方法。
