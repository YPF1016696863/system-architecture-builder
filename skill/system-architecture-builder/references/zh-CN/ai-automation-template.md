# AI 和自动化模板

# <项目名称> AI / Automation Spec

当项目包含 AI、Agent、工作流执行、外部平台动作、抓取、浏览器自动化或自动化决策时使用。

## 1. 文档目的

说明本规格控制什么。

## 2. 能力分类

区分：

- AI 草稿生成。
- AI 分析。
- 人工审核自动化。
- 内部实验自动化。
- 官方集成。
- 禁止动作。

## 3. 编排架构

定义：

- registry。
- run manager。
- context builder。
- tool layer。
- prompt / template registry。
- model / router selection。
- output validator。
- credit / cost meter。
- audit logger。
- human review flow。

## 4. 通用输入 Envelope

定义任务输入和可信后端上下文。

## 5. 通用输出 Envelope

定义结构化输出、风险标记、目标对象、可见性和审核要求。

## 6. Agent 或自动化目录

每个 agent / automation：

- purpose。
- phase。
- trigger。
- allowed roles。
- permissions。
- context inputs。
- forbidden context。
- output schema。
- writes to。
- review requirement。
- visibility。
- cost rules。
- audit。
- failure handling。
- forbidden actions。

## 7. Context Builder 规则

定义字段最小化、访问检查、授权、脱敏和数据边界。

## 8. 人工审核

定义哪些输出成为正式业务对象或外部动作前必须确认。

## 9. 失败处理

定义失败时是否创建任务、用量记录、审计、退款或重试。

## 10. 实验自动化

如果允许内部实验：

- feature flags。
- manual checkpoints。
- rate limits。
- kill switch。
- action logs。
- screenshots or summaries。
- credential boundaries。

## 11. 禁止动作

列出系统不得执行的不可逆、不安全、未授权或不透明动作。

## 12. 开放问题

列出未解决的自动化风险决策。
