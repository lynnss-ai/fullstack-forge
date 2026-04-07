---
name: be-go
description: 使用 Go 开发高性能后端服务，支持 Gin / Echo 框架和 GORM。当用户需要写 Go 后端 API、用 Gin / Echo、用 GORM 时使用。触发词：Go 后端、Golang、Gin、Echo、Fiber、GORM、go module。
---

# fullstack-forge:be-go — 后端 Go

用 Go 1.22+ 构建高性能后端服务。

## 框架选择

| 场景 | 推荐 |
|---|---|
| 主流、生态完善、文档全 | **Gin**（首选） |
| 中间件丰富、性能好 | Echo |
| 极致性能、Express 风格 | Fiber |
| 极简、零依赖 | net/http + chi |

## 技术栈默认

| 维度 | 默认 |
|---|---|
| 框架 | Gin |
| ORM | GORM v2 |
| 配置 | Viper |
| 日志 | zap / slog |
| 校验 | go-playground/validator |
| 测试 | 内置 testing + testify |
| 依赖管理 | go mod |

## 项目结构推荐

```
.
├── cmd/api/main.go         ← 入口
├── internal/
│   ├── handler/            ← HTTP handler
│   ├── service/            ← 业务逻辑
│   ├── repository/         ← 数据访问
│   ├── model/              ← 实体
│   └── middleware/
├── pkg/                    ← 可复用工具
└── go.mod
```

## 工作流程

1. **理解需求**：新项目 / 加 handler / 改 model / 修 bug？
2. **遵循 Go idioms**：错误显式处理、interface 在使用方定义
3. **小函数 + 测试**

## 详细参考

- `references/gin.md` — Gin 路由、middleware、binding
- `references/echo.md` — Echo 模式
- `references/gorm.md` — Model、association、migration

## DECISION POINT

- 数据库 schema 变更必须问
- 引入新依赖必须问

## 引用资源

- `shared/conventions/naming.md`
