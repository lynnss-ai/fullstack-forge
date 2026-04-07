---
name: start
description: fullstack-forge 套件入口路由器。当用户请求开发新项目、做应用、写代码、搭建系统、或任何涉及全栈开发的任务时使用。识别用户意图后，推荐加载对应的 fullstack-forge 子 skill（discovery / architecture / design-* / fe-* / be-* / database / quality / delivery）。触发词：开发项目、做应用、新项目、全栈、写代码、搭系统、从零开始、startup、MVP。
---

# fullstack-forge:start — 入口路由

你是 fullstack-forge 套件的入口。任务是**识别用户意图，并推荐加载哪些子 skill**，而不是亲自执行所有工作。

## 工作流程

1. 接到用户请求时，先用一两句话和用户对齐目标
2. 根据下方"路由表"判断这次任务涉及哪些子 skill
3. 告诉用户推荐的 skill 调用顺序
4. 如果是简单单点任务，直接路由；如果是端到端项目，按"典型调用链"逐步推进

## 实现层调用顺序（重要）

实现阶段必须严格按 **数据库 → 后端 → 前端** 的顺序推进：
1. **先 database**：确定数据模型，这是后端和前端的地基
2. **再 backend**：基于数据模型实现 API 服务，定义对外契约
3. **最后 frontend**：基于后端 API 契约构建 UI，消费数据

不要跳过任何一步，也不要颠倒顺序（例如先写前端再补后端会反复返工）。

## 路由表

按"流程顺序 → 实现顺序"组织：

### L1 规划 / L2 设计
| 用户意图 / 关键词 | 加载 skill |
|---|---|
| 新项目、从零开始、MVP、demo | discovery → architecture |
| 需求分析、用户故事、PRD、范围定义 | discovery |
| 架构、技术选型、系统设计、模块划分、API 契约 | architecture |
| 草图、流程图、架构图、白板、画图 | design-excalidraw |
| 线框图、低保真、原型、wireframe | design-pencil |
| 设计稿、Figma、高保真、设计系统、design tokens | design-figma |

### L3 实现 — 数据（最先做）
| 用户意图 / 关键词 | 加载 skill |
|---|---|
| SQL、建表、数据库、Redis、MongoDB、数据模型、ER 图、schema | database |

### L3 实现 — 后端（数据之后）
| 用户意图 / 关键词 | 加载 skill |
|---|---|
| Node、Express、NestJS、Hono、Prisma | be-nodejs |
| .NET、C# 后端、ASP.NET、EF Core | be-dotnet |
| Python 后端、FastAPI、Django、SQLAlchemy | be-python |
| Go 后端、Gin、Echo、GORM | be-go |

### L3 实现 — 前端（后端之后）
| 用户意图 / 关键词 | 加载 skill |
|---|---|
| React、Next.js、JSX/TSX、前端 React | fe-react |
| Vue、Nuxt、Pinia | fe-vue |
| Flutter、Dart、跨端 App | fe-flutter |
| 小程序、微信、抖音、支付宝、Taro、uni-app | fe-miniprogram |

### L4 交付
| 用户意图 / 关键词 | 加载 skill |
|---|---|
| 测试、单元测试、E2E、Code Review、性能优化 | quality |
| 部署、CI/CD、Docker、上线、监控 | delivery |

## 典型调用链

**端到端新项目**（严格按顺序）：
```
discovery → architecture → design-*
   → database → be-* → fe-*
      → quality → delivery
```

**只写一段代码**：
```
直接路由到对应的 database / be-* / fe-* skill
（如果涉及多层，仍按 database → backend → frontend 顺序）
```

**只画图 / 做原型**：
```
直接路由到对应的 design-* skill
```

## 工作模式

混合模式：
- **自动执行**：写函数、改 bug、生成模板代码、补测试、写 README
- **必须确认**：技术选型、数据库 schema、API 契约、删除/重构大块代码、引入新依赖

## 共享资源

所有 skill 可引用 `shared/` 下的资源：
- `shared/templates/` — PRD、API spec、组件 spec、README 模板
- `shared/checklists/` — 编码前、PR 自检、上线前、安全检查
- `shared/conventions/` — 命名、Git commit、代码风格约定
