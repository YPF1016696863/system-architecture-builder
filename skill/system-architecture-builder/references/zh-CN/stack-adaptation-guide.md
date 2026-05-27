# 技术栈适配指南

用本文件根据用户技术栈适配架构流程。

## 技术栈中立默认项

实现前必须决定：

- 语言。
- 运行时。
- 前端框架。
- 后端框架。
- 数据库。
- ORM / 查询层。
- API 风格。
- 认证方案。
- 文件存储。
- 后台任务。
- 部署目标。
- 可观测性。
- 测试框架。

## Web SaaS

常见选择：

- Next.js + API routes / server actions。
- React + 独立后端。
- Rails。
- Django。
- Laravel。
- .NET。

架构重点：

- 租户模型。
- RBAC。
- 如需要，计费。
- 审计。
- API contracts。
- 后台任务。

## AI 产品

架构重点：

- 编排层。
- Prompt 版本管理。
- 模型路由。
- Context Builder。
- 输出校验。
- 成本跟踪。
- 人工审核。
- 审计。

## 内部工具

架构重点：

- 快速认证设置。
- 角色访问。
- 管理工作流。
- 导入 / 导出。
- 敏感动作审计。
- 务实部署。

## 自动化平台

架构重点：

- job runs。
- step logs。
- retries。
- idempotency。
- manual checkpoints。
- credentials。
- rate limits。
- kill switches。
- external action audit。

## 移动 App

架构重点：

- 后端 contract。
- 离线 / 缓存策略。
- push notification 边界。
- 设备权限。
- API DTO。
- 隐私控制。

## 数据平台

架构重点：

- ingestion。
- transformations。
- lineage。
- access control。
- retention。
- quality checks。
- export rules。
- observability。

## 单体、模块化单体、微服务

默认选择模块化单体，除非规模、团队所有权、合规或部署边界证明微服务是必要的。

只有当独立部署、扩展或所有权是真实需求时才使用微服务。
