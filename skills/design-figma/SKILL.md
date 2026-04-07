---
name: design-figma
description: 使用 Figma 进行高保真 UI 设计、设计系统建设、Dev Mode 交付。当用户提到 Figma、需要做高保真视觉稿、抽取 design tokens、组件库、或要把 Figma 设计交付给开发时使用。触发词：Figma、设计稿、高保真、design tokens、设计系统、组件库、Dev Mode、设计交付、handoff。
---

# fullstack-forge:design-figma — UI 设计（Figma）

用 Figma 做高保真设计、设计系统、团队协作交付。Figma 适合：
- 高保真视觉稿
- 设计系统 & 组件库
- 多人实时协作
- Dev Mode 直出代码

## 工作流程

1. **确认场景**：单页设计 / 多页应用 / 设计系统 / 仅交付？
2. **文件组织**：按 `references/file-organization.md` 规范建文件结构
3. **设计 / 评审**：与用户讨论关键页面
4. **抽取 design tokens**：颜色、字号、间距、阴影等 → `references/design-tokens.md`
5. **Dev Mode 交付**：生成 CSS / Tailwind / 代码片段 → `references/dev-mode-handoff.md`

## Figma 文件组织规范

- Cover 页：项目封面 + 状态
- Foundations：颜色、字体、间距、图标
- Components：可复用组件（带 variants）
- Patterns：常见组合
- Pages：实际页面设计

详见 `references/file-organization.md`

## Design Tokens 抽取

详见 `references/design-tokens.md`：
- 如何命名 token（语义化 vs 描述性）
- 如何导出为 CSS variables / Tailwind config / JSON

## Dev Mode 交付

详见 `references/dev-mode-handoff.md`：
- 切图规范
- 代码片段质量检查
- 与开发对齐的 checklist

## 引用资源

- `shared/templates/component-spec.md`
- `shared/conventions/naming.md`
- 完成后通常路由到 `fe-*` skill
