# 数据模型模板

# <项目名称> Data Model

## 1. 文档目的

说明这是 ORM / SQL 实现前的数据建模蓝图。

## 2. 建模原则

包括：

- 主键策略。
- 时间戳。
- 租户隔离。
- 软删除。
- 审计。
- 所有权。
- 敏感字段。
- 版本管理。
- 外部标识符。

## 3. 核心实体概览

按模块分组实体。

## 4. 关系概览

总结一对一、一对多、多对多、多态和外部关系。

## 5. 枚举目录

定义枚举及含义。

## 6. 实体详情

每个实体：

### EntityName

Purpose:

- 解决什么业务问题。

Phase:

- V1a / V1b / V1c / Future。

Key Fields:

- id。
- tenant / organization 字段，如适用。
- 所有权字段。
- 业务字段。
- 状态字段。
- 时间戳。
- deletedAt，如适用。

Relationships:

- 关联实体和关系基数。

Permissions:

- 角色访问规则。

Sensitivity:

- NORMAL / SENSITIVE / HIGH_SENSITIVE / HIGH_RISK 或项目自定义等级。

Audit:

- 必须记录的动作。

Indexes / Constraints:

- 唯一约束。
- 常用查询索引。
- 需要 raw SQL 或应用层保证的约束。

Notes:

- 实现注意事项。

## 7. 数据保留和删除

定义删除、匿名化、限制处理和审计保留规则。

## 8. V1 必须模型

列出实现优先级。

## 9. 预留模型

列出未来占位模型及存在原因。

## 10. 开放问题

列出需要产品或技术确认的 schema 决策。
