# 命名约定

## 通用原则
- 名字表达**意图**，不是实现
- 短而清晰 > 长而完整
- 一致性 > 个人偏好
- 拼写要对（用工具检查）

## 文件 / 目录
| 类型 | 风格 | 示例 |
|---|---|---|
| 目录 | kebab-case | `user-profile/` |
| React 组件文件 | PascalCase | `UserCard.tsx` |
| Vue 组件文件 | PascalCase | `UserCard.vue` |
| 工具/Hook | camelCase | `useAuth.ts`、`formatDate.ts` |
| 常量文件 | kebab-case | `error-codes.ts` |
| 测试文件 | `*.test.ts` / `*.spec.ts` | `UserCard.test.tsx` |

## 变量
| 类型 | 风格 | 示例 |
|---|---|---|
| 变量 / 函数 | camelCase | `userName`、`getUserList` |
| 常量 | UPPER_SNAKE | `MAX_RETRY_COUNT` |
| 类型 / 接口 / 类 | PascalCase | `User`、`UserService` |
| 私有 | `_` 前缀（按语言惯例） | `_internalState` |
| 布尔值 | `is/has/can/should` 前缀 | `isLoading`、`hasError` |
| 异步 | 没有特殊前缀，但调用处 await | `fetchUser()` |
| 事件处理 | `handle` / `on` 前缀 | `handleSubmit`、`onClick` |

## API 路径
- RESTful：复数名词，小写
  - `GET /api/v1/users`
  - `GET /api/v1/users/{id}`
  - `POST /api/v1/users`
  - `PUT /api/v1/users/{id}`
  - `DELETE /api/v1/users/{id}`
- 嵌套资源：
  - `GET /api/v1/users/{id}/orders`
- 动作（非 CRUD）：用动词，少用
  - `POST /api/v1/users/{id}/activate`

## 数据库
- 表名：复数 + snake_case → `users`、`order_items`
- 字段：snake_case → `created_at`、`user_id`
- 主键：`id`（bigint 或 uuid）
- 外键：`{table}_id` → `user_id`
- 时间：`*_at`（时刻）/ `*_on`（日期）
- 布尔：`is_*` / `has_*` → `is_active`

## Git 分支
- `main` / `master`：主分支
- `develop`：开发分支（如使用 Git Flow）
- 功能：`feat/xxx`
- 修复：`fix/xxx`
- 实验：`exp/xxx`
- 发布：`release/x.y.z`
