---
name: design-excalidraw
description: 使用 Excalidraw 绘制手绘风草图、系统架构图、用户流程图。当用户需要快速画图沟通、画系统架构、画流程图、或想要白板风格的可视化时使用。触发词：Excalidraw、草图、白板、架构图、系统图、流程图、flow chart、sketch。
---

# fullstack-forge:design-excalidraw — UI 设计（Excalidraw）

用 Excalidraw 这个手绘风工具快速画图。Excalidraw 适合：
- 快速草图、零门槛
- 系统架构图、模块图
- 用户流程图、状态机
- 白板沟通、需求评审

## 工作流程

1. **确认场景**：要画什么图？（线框 / 架构 / 流程 / 状态机）
2. **打开 Excalidraw**：https://excalidraw.com 或本地安装版
3. **使用模板**：起步用 `shared/templates/excalidraw-starter.excalidraw`
4. **绘制**：节点 + 连线 + 文字注释
5. **导出**：PNG / SVG，嵌入文档

## 适用场景对比

| 场景 | 推荐使用 |
|---|---|
| 系统架构图（服务、数据流） | ✓ Excalidraw（最快） |
| 用户流程图 / 状态机 | ✓ Excalidraw |
| 需求评审白板图 | ✓ Excalidraw |
| 详细线框图 | → 用 Pencil |
| 高保真 UI | → 用 Figma |

## 详细参考

- `references/system-diagrams.md` — 系统架构图绘制规范
- `references/flow-charts.md` — 流程图 / 状态机模式

## 引用资源

- `shared/templates/excalidraw-starter.excalidraw`
- 完成后可路由到 `architecture` 或 `fe-* / be-*`
