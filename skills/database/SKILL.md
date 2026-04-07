---
name: database
description: 数据库设计与操作，覆盖 MySQL / PostgreSQL / MongoDB / Redis。当用户需要设计数据模型、建表、写 SQL、优化查询、做 schema migration、选数据库时使用。触发词：数据库、SQL、建表、schema、migration、MySQL、Postgres、PostgreSQL、MongoDB、Redis、ER 图、索引。
---

# fullstack-forge:database — 数据库

设计、实现和优化数据库。

## 数据库选型决策

| 场景 | 推荐 |
|---|---|
| 关系型主流、生态成熟 | **PostgreSQL**（首选，新项目建议用这个） |
| 已有 MySQL 生态、托管服务多 | MySQL 8 |
| 文档型、灵活 schema | MongoDB |
| 缓存、会话、排行榜、限流 | Redis |
| 时序数据 | TimescaleDB / InfluxDB |
| 全文搜索 | PostgreSQL FTS / Elasticsearch |

**新项目必须先与用户确认数据库选型**。

## 工作流程

1. **理解数据**：实体、关系、读写比例、数据量
2. **设计 schema**：表结构、字段类型、约束、索引
3. **DECISION POINT**：与用户确认 schema
4. **写 migration**：永远用 migration 工具，不直接改库
5. **写查询**：优先 ORM，复杂场景用原生 SQL
6. **加索引**：根据查询模式
7. **性能验证**：EXPLAIN / 慢查询日志

## 详细参考

- `references/mysql.md` — MySQL 8 特性、InnoDB、字符集
- `references/postgres.md` — Postgres 15+ 特性、JSONB、CTE、窗口函数
- `references/mongodb.md` — 文档建模、聚合管道、索引
- `references/redis.md` — 数据结构、缓存模式、分布式锁
- `references/migration.md` — 各 ORM 的 migration 最佳实践

## 设计原则

- 命名：snake_case，表名复数（`users` 而非 `user`）
- 主键：默认 `id` (bigint / uuid)
- 时间戳：`created_at` / `updated_at` 必备
- 软删除：`deleted_at` 而非物理删除（除非有合规要求）
- 索引：先想清楚查询模式再加，不要无脑全字段加

## DECISION POINT

- **任何 schema 变更都必须问** — 这是不可逆操作
- 数据迁移、删表、删字段必须二次确认
- 加索引前评估写入开销

## 引用资源

- `shared/conventions/naming.md`
