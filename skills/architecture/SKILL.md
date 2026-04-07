---
name: architecture
description: 系统架构设计阶段。当用户需要做技术选型、设计系统架构、划分模块、定义 API 契约、设计数据模型、评估技术方案时使用。触发词：架构设计、技术选型、系统设计、模块划分、API 契约、API 设计、技术方案、架构评估、tech stack。
---

# fullstack-forge:architecture — 架构设计

把需求转化为可落地的技术方案。

## 工作流程

1. **复盘需求**：从 discovery 阶段拿到 PRD 或自行理解需求
2. **技术选型**：根据需求特征（数据量、并发、团队、预算）选合适的技术栈
3. **系统设计**：画出模块图、数据流、依赖关系
4. **API 契约**：定义关键接口的输入输出
5. **数据建模**：识别核心实体和关系
6. **DECISION POINT**：与用户确认整体方案后再进入实现阶段

## 技术选型决策树

详见 `references/tech-selection-tree.md`，覆盖：
- Web SaaS / 管理后台 / 小程序 / 移动 App / 企业系统的常见栈选择
- React vs Vue / Node vs .NET vs Python vs Go 的对比维度

## 系统设计模式

详见 `references/system-design-patterns.md`：
- 单体 vs 微服务 vs Serverless
- 前后端分离 / SSR / RSC
- 常见架构图模板

## API 契约

详见 `references/api-contract.md`：
- RESTful 资源命名
- 错误码规范
- 分页/过滤/排序的统一约定

## 数据建模

详见 `references/data-modeling.md`：
- 实体识别方法
- 关系设计（1:1 / 1:N / N:N）
- 索引与性能预判

## 引用资源

- `shared/templates/api-spec.md`
- `shared/conventions/naming.md`
- 完成后通常路由到 `design-*` 或直接 `fe-* / be-*`
