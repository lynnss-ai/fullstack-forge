---
name: be-dotnet
description: 使用 .NET / C# / ASP.NET Core / Entity Framework Core 开发后端服务。当用户需要写 .NET 后端 API、用 ASP.NET Core、用 EF Core、用 Identity 鉴权时使用。触发词：.NET、dotnet、C# 后端、ASP.NET、ASP.NET Core、EF Core、Entity Framework、Identity、minimal API。
---

# fullstack-forge:be-dotnet — 后端 .NET

用 .NET 8+ / ASP.NET Core / EF Core 构建企业级后端服务。

## 技术栈默认

| 维度 | 默认 |
|---|---|
| 框架 | ASP.NET Core 8 (Minimal API 或 MVC) |
| ORM | Entity Framework Core 8 |
| 鉴权 | ASP.NET Core Identity + JWT |
| 验证 | FluentValidation |
| 日志 | Serilog |
| 测试 | xUnit + Moq + FluentAssertions |
| API 文档 | Swashbuckle (Swagger) |
| DI 容器 | 内置 Microsoft.Extensions.DependencyInjection |

## 工作流程

1. **理解需求**：新项目 / 加 endpoint / 改实体 / 修 bug？
2. **检查上下文**：`.csproj`、`Program.cs`、`appsettings.json`、解决方案结构
3. **遵循分层**：Controller / Service / Repository / Domain
4. **EF Core 迁移**：schema 改动必须用 migration
5. **写测试**：xUnit 单测 + 集成测试

## 项目结构推荐

```
src/
├── MyApp.Api/              ← Web API 层
├── MyApp.Application/      ← 业务服务、DTO、接口
├── MyApp.Domain/           ← 领域实体、值对象
└── MyApp.Infrastructure/   ← EF Core、外部服务实现
tests/
├── MyApp.UnitTests/
└── MyApp.IntegrationTests/
```

## 详细参考

- `references/project-setup.md` — 解决方案结构、依赖管理
- `references/aspnet-core.md` — Minimal API vs Controller、middleware、过滤器
- `references/ef-core.md` — DbContext、Migration、Fluent API、性能技巧
- `references/di-container.md` — 服务生命周期、注册模式
- `references/auth-identity.md` — Identity + JWT 完整方案

## DECISION POINT

- 数据库 schema / migration 必须问
- 引入 NuGet 包必须问
- 改变 API 路由 / DTO 契约必须问

## 引用资源

- `shared/conventions/naming.md`
- `shared/checklists/security.md`
