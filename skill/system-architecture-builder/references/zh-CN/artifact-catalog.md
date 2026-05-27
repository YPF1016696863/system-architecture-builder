# 架构产物目录

用本文件选择项目需要的产物。不要默认创建所有文件。

## 基础产物

| 产物 | 作用 | 何时创建 |
| --- | --- | --- |
| `AGENTS.md` | 项目级 AI 代理规则和约束 | 长期编码项目通常需要 |
| `docs/PROJECT_BRIEF.md` | 稳定业务和产品上下文 | 从零创建系统时需要 |
| `docs/PRD.md` | 产品需求和范围 | 实现前需要 |
| `docs/MVP_SCOPE.md` | 收敛发布范围 | PRD 较大或 V1 需要拆分时 |
| `docs/ROADMAP.md` | V2 / V3 路线 | 路线影响 V1 架构时 |

## 架构产物

| 产物 | 作用 | 何时创建 |
| --- | --- | --- |
| `docs/ARCHITECTURE.md` | 系统模块和运行时设计 | 技术栈或模块边界复杂时 |
| `docs/DATA_MODEL.md` | 实体和关系蓝图 | 生成 schema 前 |
| 数据库 schema | ORM / SQL 实现 | 数据模型通过后 |
| `docs/API_CONTRACT.md` | 后端和前端契约 | API handler 前 |
| shared contracts | 类型级 API schema | API contract 通过后 |

## AI 和自动化

| 产物 | 作用 | 何时创建 |
| --- | --- | --- |
| `docs/AGENT_SPEC.md` | AI Agent 工作流和边界 | 存在 AI Agent 时 |
| `docs/AUTOMATION_SPEC.md` | 外部或内部自动化工作流 | 系统会执行动作时 |
| `docs/EXPERIMENTAL_AUTOMATION_SPEC.md` | 内部高风险实验 | 需要验证风险自动化时 |
| Prompt 模板 | Prompt 定义 | Agent spec 通过后 |

## 治理产物

| 产物 | 作用 | 何时创建 |
| --- | --- | --- |
| `docs/PRIVACY_SECURITY.md` | 隐私和安全控制 | 存在个人、敏感或受监管数据时 |
| `docs/RISK_REGISTER.md` | 产品、技术和合规风险 | 风险影响设计或发布时 |
| `docs/OPERATIONS.md` | 管理、支持、运行手册 | 有真实用户或上线前 |

## 实现计划

| 产物 | 作用 | 何时创建 |
| --- | --- | --- |
| `docs/IMPLEMENTATION_PLAN.md` | 有序构建计划 | 实现准备度通过后 |
| `docs/TEST_STRATEGY.md` | 测试层级和关键流程 | 实现高风险流程前 |
| `docs/RELEASE_CHECKLIST.md` | 发布前检查 | 生产部署前 |
