---
name: be-python
description: 使用 Python 开发后端服务，支持 FastAPI / Django 框架。当用户需要写 Python 后端 API、用 FastAPI、用 Django、用 SQLAlchemy 时使用。触发词：Python 后端、FastAPI、Django、SQLAlchemy、Pydantic、Alembic、uvicorn。
---

# fullstack-forge:be-python — 后端 Python

用 Python 3.11+ 构建后端服务。

## 框架选择

| 场景 | 推荐 |
|---|---|
| 新 API 项目、追求性能、类型安全 | **FastAPI**（首选） |
| 全栈、admin、ORM 强大、生态完整 | Django + DRF |
| 数据/AI 工程集成 | FastAPI |

## 技术栈默认

| 维度 | FastAPI 栈 | Django 栈 |
|---|---|---|
| ORM | SQLAlchemy 2.0 + Alembic | Django ORM |
| 校验 | Pydantic v2 | DRF Serializers |
| 鉴权 | python-jose / passlib | Django Auth |
| 测试 | pytest + httpx | pytest-django |
| 包管理 | uv / poetry | poetry |
| ASGI | uvicorn | uvicorn (Django 4+) |

## 工作流程

1. **理解需求**：新项目 / 加路由 / 改 model / 修 bug？
2. **检查上下文**：`pyproject.toml`、`requirements.txt`、目录结构
3. **类型注解**：所有函数必须有 type hints
4. **写测试**：pytest fixture + 参数化

## 详细参考

- `references/fastapi.md` — 路由、依赖注入、中间件、后台任务
- `references/django.md` — Django 项目结构、DRF
- `references/sqlalchemy.md` — Session、ORM、Alembic migration

## DECISION POINT

- 数据库 schema / migration 必须问
- 引入新依赖必须问
- 改变 API 契约必须问

## 引用资源

- `shared/conventions/naming.md`
