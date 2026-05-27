# 示例 2：AI 产品架构搭建

## 场景

中文请求：

```text
使用 system-architecture-builder。
我想创建一个面向产品团队的 AI 用户研究助手，用来总结访谈、提取主题、生成路线图证据。
先不要做 UI，从架构开始。
```

English request:

```text
Use $system-architecture-builder.
I want to create an AI research assistant for product teams that summarizes user interviews, extracts themes, and generates roadmap evidence.
Do not build UI yet. Start with architecture.
```

## 第 1 阶段：上下文澄清

已知假设：

- 产品名称暂定为 InsightFlow AI。
- 目标用户包括产品经理、用户研究员、Product Ops、管理员。
- 核心输入包括访谈录音、转写文本、研究笔记、标签、问卷导出。
- 核心输出包括访谈摘要、主题、证据片段、路线图机会报告。
- AI 是产品核心能力。
- V1 先做面向产品团队的内部 beta。

需要继续确认：

- V1 是否支持音频转写，还是只支持上传转写文本。
- 录音是否允许被外部模型或转写服务处理。
- 是否需要工作区级数据保留策略。

建议产物顺序：

1. `AGENTS.md`
2. `docs/PROJECT_BRIEF.md`
3. `docs/PRD.md`
4. `docs/DATA_MODEL.md`
5. 数据库 schema
6. `docs/API_CONTRACT.md`
7. `docs/AGENT_SPEC.md`
8. `docs/PRIVACY_SECURITY.md`
9. 共享 contracts
10. 实施计划

## 第 2 阶段：项目总纲摘要

产品定位：

InsightFlow AI 是一个 AI 辅助的研究综合工作台。它不是研究员替代品，也不自动决定产品路线图。

核心原则：

- AI 生成基于证据的草稿。
- 研究员确认后才能发布洞察。
- 每条洞察必须追溯到访谈、笔记或证据片段。
- 进入模型上下文的数据必须最小化。
- 原始录音是高敏感文件资产。

角色：

- `Researcher`
- `ProductManager`
- `ProductLead`
- `OrgAdmin`
- `SuperAdmin`

## 第 3 阶段：PRD 和范围

V1a 核心闭环：

- 私有登录。
- Organization 工作区。
- 研究项目创建。
- 参与者档案。
- Transcript 上传。
- 访谈笔记上传。
- AI 摘要任务。
- 主题提取任务。
- 证据片段创建。
- 人工审核和发布。
- 文件访问审计。

V1b 增强能力：

- 音频上传。
- 外部转写集成。
- 路线图机会报告。
- 跨访谈聚类。
- 导出 PDF / Markdown。

V1c 扩展能力：

- 产品管理工具集成。
- 高级模型路由。
- 自定义 Prompt 管理。
- 团队分析。

明确不做：

- 不自动决定路线图。
- 不无人发布 AI 洞察。
- 不在公开导出中包含未裁剪的参与者原始数据。

可测试验收标准：

- Given transcript 已上传，When 触发 AI 摘要，Then 创建 `AiTask`、`AiOutput` 和 usage record。
- Given AI 主题被接受，When 转为正式主题，Then 保存来源 transcript 引用。
- Given ProductManager 没有项目权限，When 请求 transcript，Then 拒绝访问。

## 第 4 阶段：架构边界

推荐架构：

- 模块化单体。
- 独立 AI orchestration service layer。
- 后台 worker 处理长耗时 AI 任务。
- 对象存储保存文件。
- PostgreSQL 保存元数据和来源引用。

核心模块：

- Auth and Membership
- Research Project
- Participant
- Interview
- Transcript
- Insight
- AI Task
- Prompt
- Model Config
- File Asset
- Audit

## 第 5 阶段：数据模型蓝图

核心实体：

- `Organization`
- `User`
- `Membership`
- `ResearchProject`
- `Participant`
- `InterviewSession`
- `Transcript`
- `TranscriptSegment`
- `ResearchNote`
- `Theme`
- `EvidenceSnippet`
- `OpportunityReport`
- `AiTask`
- `AiOutput`
- `PromptTemplate`
- `PromptVersion`
- `ModelProvider`
- `ModelConfig`
- `FileAsset`
- `FileAccessLog`
- `AuditLog`

关键规则：

- `AiOutput` 被接受前不是正式洞察。
- `Theme` 必须关联来源证据。
- `Transcript` 是敏感数据。
- `Recording` 是高敏感文件资产。
- `PromptVersion` 发布后不可变。

## 第 6 阶段：数据库 schema 指引

- 所有工作区级实体带 `organizationId`。
- 用 `projectId` 表达研究项目范围。
- `AiTask` 引用不可变的 `PromptVersion`。
- AI 结果 JSON 与正式 `Theme`、`OpportunityReport` 分开存储。
- 录音下载必须写 `FileAccessLog`。

## 第 7 阶段：API Contract 摘要

API 模块：

- Auth
- Organization
- Research Projects
- Participants
- Interviews
- Transcripts
- Themes
- Evidence
- Opportunity Reports
- AI Tasks
- Prompt
- Model Config
- Files
- Audit

受限 DTO 规则：

- Transcript response 必须按角色裁剪。
- Recording download URL 必须携带 audit context。
- AI context options 不能让前端任意选择敏感字段。
- Model provider secrets 永不返回。

## 第 8 阶段：Agent Spec 摘要

建议 Agent：

- `InterviewSummaryAgent`
- `ThemeExtractionAgent`
- `EvidenceSnippetAgent`
- `OpportunityReportAgent`
- `ResearchRiskAgent`

Agent 规则：

- Agent 只能通过 Context Builder 读取数据。
- Context Builder 默认裁剪参与者身份标识。
- AI 输出先进入 `AiOutput`。
- 研究员确认后才能创建正式 `Theme` 或 `OpportunityReport`。
- 原始录音默认不进入模型，除非转写服务已明确配置并获得授权。

失败处理：

- JSON 输出不合法时进入 repair attempt。
- 模型超时将任务标记为 failed。
- 成功调用供应商时仍要记录 usage。

## 第 9 阶段：隐私 / 安全 / 风险

数据分类：

- NORMAL：项目元数据。
- SENSITIVE：笔记、transcript 文本、AI 摘要。
- HIGH_SENSITIVE：参与者联系方式、录音、带身份标识的原始 transcript。
- HIGH_RISK：未授权第三方录音或无同意导入的数据。

控制要求：

- 参与者数据处理授权。
- Transcript 导出审计。
- Recording 下载写 `FileAccessLog`。
- AI 输出透明。
- 所有发布洞察需要人工审核。

## 第 10 阶段：实施准备度

当前判断：

- 架构方向：可以进入实现准备。
- V1a 范围：清晰。
- AI orchestration 必须先于 AI 功能实现。
- 音频转写推迟到 V1b。

后续步骤：

1. 创建仓库和 workspace。
2. 添加 organization、project、transcript、AI task、file、audit 的数据库 schema。
3. 创建共享 contracts。
4. 实现 auth 和 project access。
5. 实现 transcript 上传。
6. 先实现没有模型调用的 AI task shell。
7. 增加 model adapter。
8. 增加 output validation。
9. 增加人工审核和发布流程。
10. 增加 transcript 与 file access 的隐私测试。

