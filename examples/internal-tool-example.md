# 示例 3：内部工具架构搭建

## 场景

中文请求：

```text
使用 system-architecture-builder。
我们要为一家 200 人公司做一个内部采购审批系统，替代现在的表格申请流程。
先不要做应用，从架构和控制流程开始。
```

English request:

```text
Use $system-architecture-builder.
We need an internal procurement approval system for a 200-person company.
It should replace spreadsheet-based purchase requests.
Do not build the app yet. Start with architecture and controls.
```

## 第 1 阶段：上下文澄清

已知假设：

- 产品名称暂定为 ProcureFlow。
- 用户包括员工、部门经理、财务、采购、管理员。
- 目标是规范采购申请、审批、预算、供应商记录和审计日志。
- 部署形态是内部 Web 应用。
- V1 深度是内部 MVP。
- 合规重点是审批可追踪、操作可审计。

需要继续确认：

- V1 是否必须支持 SSO。
- 是否需要 ERP 集成。
- V1 是否生成正式采购订单。

建议产物顺序：

1. `AGENTS.md`
2. `docs/PROJECT_BRIEF.md`
3. `docs/PRD.md`
4. `docs/DATA_MODEL.md`
5. 数据库 schema
6. `docs/API_CONTRACT.md`
7. `docs/PRIVACY_SECURITY.md`
8. 实施计划

## 第 2 阶段：项目总纲摘要

产品定位：

ProcureFlow 是一个内部采购申请和审批工作台。它不是完整 ERP、财务记账系统或供应商付款平台。

核心原则：

- 每个审批决定必须可追踪。
- 审批前必须能看到预算影响。
- 员工提交申请要尽量低摩擦。
- 财务和采购需要结构化审核队列。
- 管理员可以配置审批规则。

角色：

- `Employee`
- `Manager`
- `FinanceReviewer`
- `ProcurementReviewer`
- `Admin`
- `SuperAdmin`

## 第 3 阶段：PRD 和范围

V1a 核心闭环：

- 登录。
- 员工提交采购申请。
- 上传报价附件。
- 经理审批。
- 财务审核。
- 采购审核。
- 申请状态时间线。
- 基础供应商记录。
- AuditLog。
- 站内通知。

V1b 增强能力：

- 预算类别管理。
- 审批规则配置。
- PDF 导出。
- CSV 导出。
- 提醒通知。

V1c 扩展能力：

- ERP 集成。
- 采购订单生成。
- 供应商风险评分。
- SSO。

明确不做：

- 不执行付款。
- 不做库存管理。
- V1 不做完整合同生命周期管理。
- V1 不做外部供应商门户。

可测试验收标准：

- Given 员工提交超过部门阈值的申请，When 提交成功，Then 必须进入经理审批。
- Given 财务驳回申请，When 状态变更，Then 申请人能看到驳回原因。
- Given 敏感附件被下载，When 下载链接生成或文件被下载，Then 写访问日志。

## 第 4 阶段：架构边界

推荐架构：

- 内部模块化单体。
- PostgreSQL 数据库。
- 文件存储保存报价和审批附件。
- 后台 worker 可选，用于通知。

核心模块：

- Auth
- User and Department
- Purchase Request
- Approval Workflow
- Vendor
- File Asset
- Notification
- Audit
- Admin Settings

## 第 5 阶段：数据模型蓝图

核心实体：

- `Organization`
- `User`
- `Department`
- `Membership`
- `PurchaseRequest`
- `PurchaseRequestItem`
- `Vendor`
- `ApprovalStep`
- `ApprovalDecision`
- `BudgetCategory`
- `FileAsset`
- `FileAccessLog`
- `Notification`
- `AuditLog`
- `ApprovalPolicy`

状态枚举：

- `PurchaseRequestStatus`: DRAFT, SUBMITTED, MANAGER_REVIEW, FINANCE_REVIEW, PROCUREMENT_REVIEW, APPROVED, REJECTED, CANCELLED, CLOSED。
- `ApprovalDecisionStatus`: PENDING, APPROVED, REJECTED, SKIPPED。

关键规则：

- `AuditLog` 不硬删除。
- 文件使用软删除。
- 审批决定追加写，不覆盖历史。
- 提交后修改金额必须产生新的审计日志。

## 第 6 阶段：数据库 schema 指引

- 所有业务实体带 `organizationId`。
- 采购申请带 `departmentId`。
- 审批策略 V1a 可用 JSON，V1b 再规范化。
- 金额用整数分存储，避免浮点误差。
- 对申请状态、申请人、部门、当前审批人建立索引。

## 第 7 阶段：API Contract 摘要

API 模块：

- Auth
- Users
- Departments
- Purchase Requests
- Approval Steps
- Vendors
- Files
- Notifications
- Audit Logs
- Admin Settings

受限 DTO 规则：

- 员工只能看自己的申请。
- 经理只能看管辖部门申请。
- 财务只能看财务审核队列。
- 采购只能看采购审核队列。
- 只有 Admin 可以看审批策略设置。
- 文件下载 URL 必须先做权限校验。

## 第 8 阶段：AI / 自动化规格

V1 不需要 AI。

可选 V1b AI：

- 总结采购申请。
- 检查供应商或报价字段缺失。
- 建议预算类别。

AI 边界：

- AI 不能批准或驳回。
- AI 不能修改申请金额。
- AI 不能创建供应商付款。

## 第 9 阶段：隐私 / 安全 / 风险

敏感数据：

- 供应商报价。
- 采购金额。
- 预算类别。
- 审批意见。

控制要求：

- RBAC。
- 部门范围校验。
- 审批决定审计。
- 附件下载写 `FileAccessLog`。
- 审批策略变更仅 Admin 可操作。

主要风险：

- 审批路由错误导致采购延迟。

缓解方式：

- Admin 可以人工重新分配审批步骤，并写审计日志。

## 第 10 阶段：实施准备度

当前判断：

- V1a 范围：清晰。
- 数据模型：可以进入 schema。
- AI：V1a 不需要。
- 外部集成：推迟。

后续步骤：

1. 创建内部应用仓库。
2. 设置 auth 和 users。
3. 建立 department 和 role 模型。
4. 实现采购申请草稿和提交。
5. 实现审批步骤状态机。
6. 实现文件上传和下载审计。
7. 实现通知列表。
8. 实现 Admin 审批策略 MVP。
9. 增加权限和审批流转测试。
10. 选择一个部门准备内部试点。

