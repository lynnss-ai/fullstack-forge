---
name: fe-flutter
description: 使用 Flutter / Dart 开发跨端移动应用。当用户需要写 Flutter widget、做跨端 App、用 Riverpod / Bloc 管理状态、配置导航时使用。触发词：Flutter、Dart、跨端 App、widget、Riverpod、Bloc、GoRouter。
---

# fullstack-forge:fe-flutter — 前端 Flutter

用 Flutter + Dart 开发 iOS / Android / Web / Desktop 跨端应用。

## 技术栈默认选择

| 维度 | 默认 | 备选 |
|---|---|---|
| 状态管理 | Riverpod 2.x | Bloc / Provider |
| 导航 | go_router | Navigator 2.0 |
| 网络请求 | Dio | http |
| 序列化 | freezed + json_serializable | — |
| 本地存储 | shared_preferences / Hive | sqflite |
| 测试 | flutter_test + mocktail | — |

## 工作流程

1. **理解需求**：新 App / 加页面 / 改 widget？
2. **检查 pubspec.yaml**：了解既有依赖
3. **遵循约定**：widget 拆分原则、文件组织
4. **响应式优先**：考虑不同屏幕尺寸

## 详细参考

- `references/project-setup.md` — Flutter 项目结构
- `references/widgets.md` — Stateless / Stateful、组合 vs 继承
- `references/state-riverpod.md` — Provider 类型、async value
- `references/navigation.md` — go_router 路由配置

## DECISION POINT

- 引入新插件前必须问（特别是涉及原生通道的）
- 改变全局 Provider 结构前必须问

## 引用资源

- `shared/conventions/code-style.md`
