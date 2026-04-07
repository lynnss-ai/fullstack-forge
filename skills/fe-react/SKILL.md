---
name: fe-react
description: 使用 React / Next.js + TypeScript + Tailwind 开发前端。当用户需要写 React 组件、搭 Next.js 项目、做 SPA / SSR / RSC、配置路由 / 状态管理 / 数据请求时使用。触发词：React、Next.js、JSX、TSX、React 组件、Next、useState、hooks、Tailwind、shadcn。
---

# fullstack-forge:fe-react — 前端 React/Next.js

用 React + TypeScript + Tailwind 构建现代前端应用。

## 技术栈默认选择

| 维度 | 默认 | 备选 |
|---|---|---|
| 框架 | Next.js 14+ (App Router) | Vite + React Router（纯 SPA） |
| 语言 | TypeScript | — |
| 样式 | Tailwind CSS | CSS Modules |
| 组件库 | shadcn/ui | Ant Design / MUI |
| 状态 | Zustand / React Context | Redux Toolkit / Jotai |
| 数据请求 | TanStack Query + fetch | SWR / axios |
| 表单 | React Hook Form + Zod | Formik |
| 测试 | Vitest + Testing Library | Jest |

技术选型有分歧时，**先与用户确认**再实施。

## 工作流程

1. **理解需求**：是新项目脚手架 / 加新页面 / 改组件 / 修 bug？
2. **检查上下文**：读 `package.json`、`next.config`、`tsconfig` 了解既有结构
3. **遵循约定**：参考项目内现有代码风格（命名、目录、import 顺序）
4. **小步实现**：写一个组件就跑一次类型检查 / lint
5. **写测试**：核心逻辑必须有单测

## 详细参考

- `references/project-setup.md` — 工程初始化、目录结构
- `references/routing.md` — App Router / Pages Router
- `references/state-management.md` — Zustand / Context / Redux 选型
- `references/data-fetching.md` — TanStack Query / Server Actions
- `references/components.md` — 组件设计原则、props 规范
- `references/styling-tailwind.md` — Tailwind 约定、shadcn/ui
- `references/nextjs.md` — Next.js 专项（SSR / RSC / Middleware）

## DECISION POINT

- 引入新依赖前必须问
- 重构超过 3 个文件前必须问
- 改变全局状态结构前必须问

## 引用资源

- `shared/conventions/code-style.md`
- `shared/checklists/pre-coding.md`
- `shared/checklists/pr-review.md`
