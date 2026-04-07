---
name: fe-vue
description: 使用 Vue3 / Nuxt3 + TypeScript 开发前端。当用户需要写 Vue 组件、搭 Nuxt 项目、用 Composition API、配置 Pinia / Vue Router 时使用。触发词：Vue、Vue3、Nuxt、Nuxt3、Composition API、Pinia、Vue Router、setup script。
---

# fullstack-forge:fe-vue — 前端 Vue/Nuxt

用 Vue3 + TypeScript + Tailwind 构建前端应用。

## 技术栈默认选择

| 维度 | 默认 | 备选 |
|---|---|---|
| 框架 | Nuxt 3 | Vite + Vue 3（纯 SPA） |
| 语言 | TypeScript | — |
| API 风格 | Composition API + `<script setup>` | Options API |
| 样式 | Tailwind CSS | UnoCSS |
| 组件库 | shadcn-vue / Element Plus | Ant Design Vue |
| 状态 | Pinia | Vuex（不推荐新项目） |
| 数据请求 | `useFetch` / `$fetch` (Nuxt) + TanStack Query | axios |
| 表单 | VeeValidate + Zod | — |
| 测试 | Vitest + Vue Test Utils | — |

## 工作流程

1. **理解需求**：新项目 / 加页面 / 改组件 / 修 bug？
2. **检查上下文**：读 `package.json`、`nuxt.config`、`tsconfig`
3. **遵循约定**：组件用 PascalCase、文件按 feature 组织
4. **小步实现** + **类型检查**

## 详细参考

- `references/project-setup.md`
- `references/composition-api.md` — `setup`、`ref` / `reactive`、`computed`、`watch`
- `references/pinia.md` — Pinia store 模式
- `references/nuxt.md` — Nuxt 3 专项（auto-imports、server routes、middleware）

## DECISION POINT

- 引入新依赖、改变全局 store 结构前必须问

## 引用资源

- `shared/conventions/code-style.md`
- `shared/checklists/pre-coding.md`
