---
name: discovery
description: 需求发现阶段。当用户需要拆解一个新需求、写用户故事、定义项目范围、做需求分析、写 PRD、或回答"我们要做什么"这类问题时使用。触发词：需求分析、需求拆解、用户故事、user story、PRD、范围定义、scope、需求文档。
---

# fullstack-forge:discovery — 需求发现

把模糊的想法变成清晰的、可执行的需求。

## 工作流程

1. **澄清意图**：用 3-5 个问题问清楚——目标用户、核心痛点、成功标准
2. **拆解功能**：把大需求拆成模块 → 用户故事 → 验收标准
3. **定义范围**：明确"做什么"和"不做什么"（goals & non-goals）
4. **输出产物**：一份精简 PRD（用 `shared/templates/prd-lite.md` 模板）

## 关键问题清单

详见 `references/intake-questions.md`

## 用户故事格式

```
作为 <角色>
我想要 <功能>
以便 <价值>

验收标准：
- [ ] 标准 1
- [ ] 标准 2
```

详见 `references/user-story-template.md`

## DECISION POINT

完成需求拆解后，**必须与用户确认范围**才能进入 architecture 阶段。

## 引用资源

- `shared/templates/prd-lite.md` — PRD 轻量模板
- 完成后通常路由到 `fullstack-forge:architecture`
