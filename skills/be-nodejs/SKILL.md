---
name: be-nodejs
description: 使用 Node.js + TypeScript 开发后端服务，支持 Express / NestJS / Hono 框架。当用户需要写 Node 后端 API、用 Express / NestJS / Hono、用 Prisma ORM 时使用。触发词：Node、Node.js、Express、NestJS、Hono、Fastify、Prisma、TypeScript 后端。
---

# fullstack-forge:be-nodejs — 后端 Node.js

用 Node.js + TypeScript 构建后端服务。

## 框架选择

| 场景 | 推荐框架 |
|---|---|
| 简单 REST API、上手快 | Express |
| 企业级、模块化、依赖注入 | NestJS |
| 极致性能、Edge Runtime、轻量 | Hono |
| 类型安全、tRPC 风格 | Hono + tRPC |

**新项目必须先与用户确认框架选择**。

## 技术栈默认

| 维度 | 默认 |
|---|---|
| 语言 | TypeScript（strict） |
| 包管理 | pnpm |
| ORM | Prisma |
| 校验 | Zod |
| 日志 | Pino |
| 测试 | Vitest |
| 鉴权 | JWT (jose) / NextAuth |

## 工作流程

1. **理解需求**：新服务 / 加接口 / 改逻辑 / 修 bug？
2. **检查上下文**：`package.json`、`tsconfig`、目录结构
3. **API 优先**：先定接口契约（参考 `architecture` 阶段产物）
4. **分层实现**：route → controller → service → repository
5. **写测试**：service 层必须有单测

## 详细参考

- `references/project-setup.md` — 工程初始化、目录结构
- `references/express.md` — Express 模式
- `references/nestjs.md` — NestJS 模块、装饰器、DI
- `references/hono.md` — Hono 路由、middleware
- `references/prisma-orm.md` — Schema、migration、关系
- `references/auth-jwt.md` — JWT 鉴权方案

## DECISION POINT

- 数据库 schema 变更必须问
- 引入新依赖必须问
- 删除接口、改变接口契约必须问

## 引用资源

- `shared/conventions/naming.md`
- `shared/checklists/security.md`
