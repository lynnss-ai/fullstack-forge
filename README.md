# fullstack-forge

> 全链路代码开发 skill 套件 — 从需求到上线，每一步都有最佳实践。

## 简介

`fullstack-forge` 是一个为 Claude Code / Cowork 设计的多 skill 插件包，把完整的软件开发链路拆分成 17 个独立的、按需触发的 skill。每个 skill 只在你需要时才被加载，不浪费上下文。

## 套件结构

### L0 入口层
- `fullstack-forge:start` — 入口路由，识别意图并推荐加载哪些 skill

### L1 规划层
- `fullstack-forge:discovery` — 需求发现、用户故事、范围定义
- `fullstack-forge:architecture` — 技术选型、系统设计、API 契约、数据建模

### L2 设计层（三选一或组合使用）
- `fullstack-forge:design-pencil` — 用 Pencil 画线框图、低保真原型
- `fullstack-forge:design-figma` — 用 Figma 做高保真设计、设计系统、Dev Mode 交付
- `fullstack-forge:design-excalidraw` — 用 Excalidraw 画草图、架构图、流程图

### L3 实现层 — 数据（最先做）
> 数据模型是后端和前端的基础，必须最先确定。
- `fullstack-forge:database` — SQL (MySQL/Postgres) + NoSQL (MongoDB/Redis)

### L3 实现层 — 后端（数据之后）
> 基于数据模型构建 API 服务，定义对外契约。
- `fullstack-forge:be-nodejs` — Node.js (Express / NestJS / Hono)
- `fullstack-forge:be-dotnet` — .NET / ASP.NET Core / EF Core
- `fullstack-forge:be-python` — FastAPI / Django
- `fullstack-forge:be-go` — Gin / Echo

### L3 实现层 — 前端（后端之后）
> 基于后端 API 契约构建 UI，消费数据。
- `fullstack-forge:fe-react` — React / Next.js + TypeScript + Tailwind
- `fullstack-forge:fe-vue` — Vue3 / Nuxt3 + TypeScript
- `fullstack-forge:fe-flutter` — Flutter 跨端
- `fullstack-forge:fe-miniprogram` — 微信 / 抖音 / 支付宝小程序

### L4 交付层
- `fullstack-forge:quality` — 单元测试、E2E、Code Review、性能优化
- `fullstack-forge:delivery` — CI/CD、容器化、部署、监控

## 工作模式

**混合模式**：简单任务自动执行，关键决策点（技术选型、数据库 schema、API 契约、删除/重构大块代码、引入新依赖）会停下来征询确认。

## 典型调用链

```
用户：从零做一个管理后台，React + .NET，要带用户管理和数据看板
  ↓
fullstack-forge:start         →  识别意图：新项目、Web 后台、React、.NET
  ↓
fullstack-forge:discovery     →  拆解需求、定义范围
  ↓
fullstack-forge:architecture  →  技术选型、模块划分、API 契约
  ↓
fullstack-forge:design-pencil →  画关键页面线框（可选 figma/excalidraw）
  ↓
fullstack-forge:database      →  设计数据模型（最先做，是地基）
  ↓
fullstack-forge:be-dotnet     →  基于数据模型搭后端、定义 API 契约
  ↓
fullstack-forge:fe-react      →  消费后端 API，搭前端、生成组件
  ↓
fullstack-forge:quality       →  补测试、Code Review
  ↓
fullstack-forge:delivery      →  部署到目标环境
```

## 目录结构

```
fullstack-forge/
├── .claude-plugin/
│   └── plugin.json                插件元数据
├── README.md                      本文件
├── skills/                        17 个独立 skill
│   ├── start/
│   ├── discovery/
│   ├── architecture/
│   ├── design-pencil/
│   ├── design-figma/
│   ├── design-excalidraw/
│   ├── fe-react/
│   ├── fe-vue/
│   ├── fe-flutter/
│   ├── fe-miniprogram/
│   ├── be-nodejs/
│   ├── be-dotnet/
│   ├── be-python/
│   ├── be-go/
│   ├── database/
│   ├── quality/
│   └── delivery/
└── shared/                        跨 skill 共享资源
    ├── templates/
    ├── checklists/
    └── conventions/
```

## 版本

当前版本：**0.1.1**（骨架版 + 实现层顺序修正，每个 skill 含最小可用 SKILL.md，后续逐步深度优化）
