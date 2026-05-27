# 示例 1：SaaS 项目架构搭建

## 场景

中文请求：

```text
使用 system-architecture-builder。
我想从 0 创建一个面向订阅制公司的 B2B SaaS 客户成功工作台。
请先不要写代码，从架构文档开始。
```

English request:

```text
Use $system-architecture-builder.
I want to build a B2B SaaS customer success workspace for subscription companies.
Do not write code yet. Start from architecture documents.
```

## 第 1 阶段：上下文澄清

已知假设：

- 产品名称暂定为 RetainDesk。
- 目标用户包括客户成功经理、团队负责人、Revenue Ops、机构管理员。
- 核心目标是集中管理客户健康度、续约风险、待办、服务记录和 playbook。
- 部署形态是面向多组织的 SaaS。
- V1 深度是可上线的 MVP。
- 技术栈暂未确定。

需要继续确认：

- V1 是否需要计费能力，还是先对接 Stripe。
- V1 是否需要 CRM 集成，还是只做手动导入。
- 首发版本是否必须支持 SSO。

建议产物顺序：

1. `AGENTS.md`
2. `docs/PROJECT_BRIEF.md`
3. `docs/PRD.md`
4. `docs/DATA_MODEL.md`
5. 数据库 schema
6. `docs/API_CONTRACT.md`
7. `docs/PRIVACY_SECURITY.md`
8. 共享 contracts
9. 实施计划

## 第 2 阶段：项目总纲摘要

产品定位：

RetainDesk 是一个面向客户成功团队的 B2B SaaS 工作台，用于管理订阅客户、续约风险和客户跟进动作。它不是 CRM 替代品、计费系统或营销自动化平台。

核心原则：

- 客户健康度必须可解释。
- 关键客户决策由人工负责人确认。
- 续约和流失风险相关动作必须留痕。
- 从第一天支持租户隔离。
- V1 集成能力从简，优先保证核心工作台闭环。

角色：

- `CSM`
- `TeamLead`
- `RevOps`
- `OrgAdmin`
- `SuperAdmin`

## 第 3 阶段：PRD 和范围

V1a 核心闭环：

- 登录和组织成员身份。
- 客户列表。
- 客户详情工作台。
- 联系人管理。
- 客户健康度人工记录。
- 续约日期追踪。
- CSM 待办。
- 备注和活动时间线。
- 基础 playbook 模板。

V1b 增强能力：

- AI 客户摘要。
- AI 流失风险解释。
- CSV 导入。
- 团队周报。

V1c 扩展能力：

- CRM 集成。
- 计费系统集成。
- SSO。
- 高级分析。

明确不做：

- 不做完整 CRM 替代。
- V1 不自动发送客户邮件。
- V1 不做计费引擎。
- V1 不做公开客户门户。

可测试验收标准：

- Given CSM 属于 Organization A，When 查询客户列表，Then 不返回 Organization B 的客户。
- Given 客户健康度被修改，When 保存成功，Then 创建审计日志。
- Given 续约任务已逾期，When 打开仪表盘，Then 该任务出现在逾期区域。

## 第 4 阶段：架构边界

可选技术方向：

1. Next.js + PostgreSQL + Prisma + Zod contracts。
2. Rails + PostgreSQL。
3. Django + PostgreSQL。

建议：

V1 使用模块化单体和 PostgreSQL。SaaS 租户隔离、权限和审计比微服务拆分更重要。

运行模块：

- Auth and Membership
- Organization
- Account
- Contact
- Task
- Health
- Playbook
- Audit
- Import

## 第 5 阶段：数据模型蓝图

核心实体：

- `Organization`
- `User`
- `Membership`
- `Account`
- `AccountContact`
- `AccountHealthSnapshot`
- `Renewal`
- `CsmTask`
- `AccountNote`
- `PlaybookTemplate`
- `PlaybookRun`
- `AuditLog`
- `FileAsset`
- `ImportJob`

关键关系：

- Organization 1:N Account。
- Account 1:N AccountContact。
- Account 1:N AccountHealthSnapshot。
- Account 1:N CsmTask。
- PlaybookTemplate 1:N PlaybookRun。

索引建议：

- `(organizationId, accountName)`
- `(organizationId, ownerUserId)`
- `(organizationId, renewalDate)`
- `(organizationId, healthStatus)`

## 第 6 阶段：数据库 schema 指引

- 使用字符串主键。
- 所有租户级业务模型带 `organizationId`。
- 可软删除业务对象带 `createdAt`、`updatedAt`、`deletedAt`。
- `AuditLog` 追加写，不加 `deletedAt`。
- 客户名称不做全局唯一，只在组织内做约束或提示。

## 第 7 阶段：API Contract 摘要

API 模块：

- Auth
- Organizations
- Users and Memberships
- Accounts
- Contacts
- Health
- Renewals
- Tasks
- Notes
- Playbooks
- Imports
- Audit Logs

常见错误码：

- `UNAUTHORIZED`
- `FORBIDDEN`
- `NOT_FOUND`
- `VALIDATION_ERROR`
- `CONFLICT`
- `TENANT_SCOPE_VIOLATION`
- `IMPORT_FAILED`

受限 DTO 规则：

- 永不返回 password hash。
- 未授权时不返回原始导入文件。
- Audit log metadata 需要按角色裁剪。

## 第 8 阶段：AI / 自动化规格

V1b AI 能力：

- 生成客户摘要。
- 基于备注、待办、健康度快照和续约日期解释流失风险。
- 生成下一步 playbook 建议草稿。

AI 边界：

- AI 不能自动发送客户邮件。
- AI 不能在无人确认时修改客户健康度。
- AI 不能自动关闭续约任务。

## 第 9 阶段：隐私 / 安全 / 风险

敏感数据：

- 客户联系人。
- 客户备注。
- 续约信息。
- 导入的 CRM 数据。

控制要求：

- Organization 隔离。
- RBAC。
- 健康度变更审计。
- 数据导出审计。
- 删除客户的数据保留策略。

关键风险：

- AI 对流失风险的解释错误，导致 CSM 做出错误判断。

缓解方式：

- AI 输出必须展示来源字段，并要求人工审核。

## 第 10 阶段：实施准备度

当前判断：

- 架构方向：可以进入实现准备。
- V1a 范围：清晰。
- 数据模型：可以进入 schema 草稿。
- API contract：可以进入共享 contracts。
- AI 范围：V1b 才实现。

后续步骤：

1. 创建 monorepo。
2. 添加包管理器和 TypeScript 配置。
3. 创建 database package。
4. 生成 schema。
5. 编写共享 Zod contracts。
6. 先实现 auth 和 membership。
7. 实现客户工作台。
8. 实现任务和备注工作流。
9. 加入审计日志。
10. 增加租户隔离和权限测试。

