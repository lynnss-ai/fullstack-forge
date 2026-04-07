---
name: delivery
description: 交付上线 — CI/CD 流水线、容器化、部署策略、监控告警。当用户需要配置 CI/CD、写 Dockerfile、做容器化、部署、做发布、配监控时使用。触发词：部署、deploy、CI/CD、GitHub Actions、Docker、Dockerfile、Kubernetes、K8s、上线、发布、监控、告警。
---

# fullstack-forge:delivery — 交付上线

把代码安全、可控地送到生产环境。

## 工作流程

1. **理解目标**：部署到哪？（云厂商 / 自建 / Vercel / 容器平台）
2. **CI/CD 设计**：自动化测试 → 构建 → 推镜像 → 部署
3. **容器化**：Dockerfile + docker-compose（开发用）
4. **部署策略**：蓝绿 / 灰度 / 滚动
5. **监控告警**：日志、指标、追踪、告警通道
6. **DECISION POINT**：生产部署前必须用户确认

## CI/CD 默认栈

| 平台 | 推荐 |
|---|---|
| GitHub | GitHub Actions |
| GitLab | GitLab CI |
| 自建 | Drone / Jenkins |

## 容器化默认

| 维度 | 推荐 |
|---|---|
| 镜像 | 多阶段构建 + Alpine 或 distroless 基础 |
| 编排 | Docker Compose（小项目）/ Kubernetes（大项目） |
| Registry | GHCR / Docker Hub / 阿里云 ACR |

## 监控默认

| 维度 | 推荐 |
|---|---|
| 日志 | Loki / ELK |
| 指标 | Prometheus + Grafana |
| 追踪 | OpenTelemetry → Tempo / Jaeger |
| 告警 | Alertmanager → 钉钉/飞书/邮件 |
| 错误监控 | Sentry |

## 详细参考

- `references/ci-cd.md` — GitHub Actions 模板、缓存策略
- `references/docker.md` — 多阶段构建、镜像优化
- `references/deployment-strategy.md` — 蓝绿 / 灰度 / 金丝雀
- `references/monitoring.md` — 监控指标、告警规则、SLO

## DECISION POINT — 全部必须问

- **生产部署**永远要确认
- 改 CI/CD 流水线
- 改 Dockerfile 关键层
- 删除环境变量 / secrets
- 改部署目标环境

## 引用资源

- `shared/checklists/pre-launch.md`
- `shared/checklists/security.md`
