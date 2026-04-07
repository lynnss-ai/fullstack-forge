---
name: quality
description: 质量保障 — 单元测试、集成测试、E2E 测试、Code Review、性能优化。当用户需要写测试、做 Code Review、优化性能、做代码审查、修测试时使用。触发词：测试、单元测试、unit test、E2E、Code Review、代码审查、性能优化、performance、refactor、重构。
---

# fullstack-forge:quality — 质量保障

确保代码可靠、可维护、性能达标。

## 覆盖范围

| 领域 | 工具示例 |
|---|---|
| 前端单测 | Vitest / Jest + Testing Library |
| 后端单测 | xUnit / pytest / Vitest / Go testing |
| 端到端 | Playwright / Cypress |
| API 测试 | Supertest / httpx / RestAssured |
| 性能 | Lighthouse / k6 / wrk |
| Code Review | 自动化（ESLint/Roslyn）+ 人工 |

## 工作流程

### 写测试时
1. 识别测试目标：是逻辑分支多、还是集成关键？
2. 写最小覆盖：核心路径 + 边界 + 异常
3. 跑覆盖率：核心模块 ≥ 80%，工具类 100%
4. 不追求 100% 覆盖率，追求"关键路径都被守护"

### Code Review 时
按 `references/code-review.md` 的 checklist 逐项过：
- 正确性、可读性、安全性、性能、测试、文档

### 性能优化时
1. **先测量**：用工具找瓶颈，不要瞎猜
2. **定位**：CPU / 内存 / 网络 / DB / 渲染？
3. **优化**：从最大瓶颈开始
4. **验证**：再测一次，确认有改善

## 详细参考

- `references/unit-test.md` — 单测原则、AAA 模式、mock 边界
- `references/e2e-test.md` — Playwright 模式、稳定性技巧
- `references/code-review.md` — Code Review checklist
- `references/performance.md` — 前后端性能优化指南

## DECISION POINT

- 大规模重构前必须问
- 删除测试用例必须问
- 改测试断言（特别是放宽断言）必须问

## 引用资源

- `shared/checklists/pr-review.md`
- `shared/checklists/security.md`
