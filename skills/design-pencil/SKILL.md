---
name: design-pencil
description: 使用 Pencil（开源 GUI 原型工具）创建线框图和低保真原型。当用户想用 Pencil 画线框图、做低保真原型、需要快速可视化界面而不需要高保真视觉时使用。触发词：Pencil、线框图、wireframe、低保真、原型、prototype、界面草图。
---

# fullstack-forge:design-pencil — UI 设计（Pencil）

用 Pencil 这个开源工具快速产出线框图和低保真原型。Pencil 适合：
- 个人或小团队
- 低/中保真线框图
- 不需要账号、跨平台、零成本

## 工作流程

1. **确认场景**：是要画单页线框、多页流程，还是交互原型？
2. **准备 Pencil**：检查用户是否安装，引导从 https://pencil.evolus.vn 下载
3. **选择模板**：用 `shared/templates/pencil-starter.epz` 起步（内置常用组件）
4. **绘制线框**：按 `references/wireframe-guide.md` 的步骤
5. **导出**：PNG / PDF / HTML，交付给开发或评审
6. **转开发规格**：用 `references/export-to-spec.md` 把 Pencil 产物转成组件规格

## Pencil 的优势与边界

| 适合做 | 不适合做 |
|---|---|
| 线框图、低保真原型 | 高保真视觉稿 → 用 Figma |
| 信息架构、流程演示 | 实时多人协作 → 用 Figma |
| 内部沟通、需求评审 | 设计系统、token 抽取 → 用 Figma |
| 草图想法 → 用 Excalidraw 更快 |

## 详细参考

- `references/pencil-setup.md` — 安装、模板、快捷键
- `references/wireframe-guide.md` — 标准线框绘制流程
- `references/export-to-spec.md` — 产物转规格

## DECISION POINT

完成线框后，**与用户确认**再进入开发实现阶段。

## 引用资源

- `shared/templates/component-spec.md` — 组件规格模板
- 完成后通常路由到 `fe-*` skill
