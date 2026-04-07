# Changelog

## 0.1.1 — 2026-04-07

### Workflow Order Correction

修正实现层（L3）的推荐顺序，明确 **数据库 → 后端 → 前端** 是不可颠倒的工作流。

**修改内容**：
- `README.md`：L3 实现层重新排序为「数据 → 后端 → 前端」，并加注顺序说明
- `skills/start/SKILL.md`：路由表按新顺序重组，新增「实现层调用顺序」专门章节强调规则
- 典型调用链更新为 `discovery → architecture → design-* → database → be-* → fe-* → quality → delivery`

## 0.1.0 — 2026-04-07

### Skeleton Release

骨架版发布。完成插件的整体结构搭建，每个 skill 含最小可用的 SKILL.md。

**包含内容**：
- 17 个独立 skill（L0 入口 / L1 规划 / L2 设计 / L3 实现 / L4 交付）
- 共享模板：PRD Lite、API Spec、Component Spec、README 模板
- 共享清单：编码前、PR 自检、上线前、安全
- 共享约定：命名、Git Commit、代码风格

**待办（下一阶段）**：
- [ ] 为每个 skill 填充 references/ 下的深度文档
- [ ] 补充各技术栈的代码模板
- [ ] 加入 Pencil / Excalidraw 起步模板文件
- [ ] 跑 dogfood 测试，根据实际使用反馈优化触发词
