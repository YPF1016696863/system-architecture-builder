# API Contract 模板

# <项目名称> API Contract

## 1. 文档目的

说明本文件指导共享 contracts、API handlers 和前端调用。

## 2. API 原则

包括：

- API 风格。
- 认证。
- 租户 scope。
- RBAC。
- DTO 优先，不直接返回数据库模型。
- 敏感字段禁返。
- 审计。
- 幂等性，如需要。
- 版本管理，如需要。

## 3. Auth Context

定义请求上下文字段。

## 4. 通用响应结构

定义成功、列表和错误响应包装。

## 5. 错误码

定义稳定错误码和使用场景。

## 6. 分页、排序、过滤

定义标准 query 结构。

## 7. RBAC 和 Scope 规则

按角色和对象定义访问规则。

## 8. 审计要求

列出必须写审计的 API 类别。

## 9. API 模块概览

列出模块和 V1 阶段。

## 10. Endpoint 详情

每个 endpoint：

- Method。
- Path。
- Purpose。
- Roles allowed。
- Scope rules。
- Request body / query。
- Response DTO。
- Audit requirement。
- Sensitive data notes。
- Phase。
- Notes。

## 11. 文件 API

如果存在文件，定义上传请求、上传完成、下载 URL、访问日志和导出行为。

## 12. AI / 自动化 API

如适用，定义触发 API、审核 API、上下文边界和禁止 API。

## 13. 非目标和禁止 API

列出不应该存在的 API。

## 14. V1 必须 API 列表

列出第一版必须实现的 endpoints。

## 15. 开放问题

列出共享 contracts 或 handler 前需要确认的 API 决策。
