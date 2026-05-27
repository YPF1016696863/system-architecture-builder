# System Architecture Builder Skill / 系统架构搭建 Skill

中文 | [English](#english)

System Architecture Builder 是一个面向 AI 编程代理的通用系统架构搭建 Skill。它用于帮助 AI 在写代码之前，先把一个新软件或新系统从想法梳理到可以进入实现的成熟架构状态。

本项目默认使用中文文档和中文 reference。英文文档作为可选路径提供给英文用户。

它优先适配 Codex，但也可以被 Claude、ChatGPT、Cursor、Windsurf、Roo Code、Cline 或其他 AI 工程代理使用。对不支持 Codex Skill 的平台，可以把 `SKILL.md` 和当前阶段需要的 `references/zh-CN/` 文件作为上下文提供给模型。

关键词：系统架构、软件架构、架构设计、系统设计、AI 编程、AI Agent、Codex Skill、Claude Skill、PRD、数据模型、API Contract、项目初始化、技术方案、软件工程、系统搭建。

## 它解决什么问题

适用于从 0 创建：

- SaaS 产品
- 内部管理系统
- AI 应用
- 自动化平台
- 后端服务
- 数据产品
- 移动 App 后端
- 企业系统
- 大型新模块

它覆盖：

1. 项目背景发现
2. 项目总纲
3. PRD 和范围
4. 架构边界
5. 数据模型蓝图
6. 数据库 schema 指导
7. API contract
8. AI / 自动化规格
9. 隐私、安全和风险
10. 实现准备度检查和后续步骤清单

## 为什么要用

很多 AI 编程过程太早进入框架初始化、页面开发或局部代码实现，导致后续架构返工。这个 Skill 的目标是强制先完成架构：

- 先定义业务上下文，再实现。
- 明确 V1 / V2 / V3 范围。
- 明确角色和权限。
- 明确数据和 API 边界。
- 隔离 AI 和自动化风险。
- 明确隐私、安全、审计要求。
- 在架构准备通过后，再输出实现顺序。

## 目录结构

```text
system-architecture-builder/
  README.md
  LICENSE
  CONTRIBUTING.md
  skill/
    system-architecture-builder/
      SKILL.md
      agents/
        openai.yaml
      references/
        zh-CN/
          workflow.md
          artifact-catalog.md
          discovery-question-bank.md
          project-brief-template.md
          prd-template.md
          data-model-template.md
          api-contract-template.md
          ai-automation-template.md
          privacy-security-risk-template.md
          implementation-readiness-checklist.md
          stack-adaptation-guide.md
        en/
          workflow.md
          artifact-catalog.md
          discovery-question-bank.md
          project-brief-template.md
          prd-template.md
          data-model-template.md
          api-contract-template.md
          ai-automation-template.md
          privacy-security-risk-template.md
          implementation-readiness-checklist.md
          stack-adaptation-guide.md
  examples/
    saas-project-example.md
    ai-product-example.md
    internal-tool-example.md
```

## Codex 使用方式

把这个目录复制到 Codex skills 目录：

```text
skill/system-architecture-builder
```

然后在新项目对话中调用：

```text
使用 system-architecture-builder 的流程。
我现在要从 0 创建一个新系统。
请先不要写代码，不要初始化项目，不要安装依赖。
先从 Context Discovery 开始，帮我确认项目背景、角色、范围和架构产物顺序。
```

也可以使用英文触发：

```text
Use $system-architecture-builder to guide this new project from idea to implementation readiness before writing code.
```

## Claude / ChatGPT / Cursor 等平台使用方式

如果平台不支持 Codex Skill：

1. 把 `skill/system-architecture-builder/SKILL.md` 发给模型。
2. 要求模型把它作为本次任务的主流程规则。
3. 中文项目默认附加 `references/zh-CN/` 下当前阶段需要的文件，例如：
   - `references/zh-CN/workflow.md`
   - `references/zh-CN/project-brief-template.md`
   - `references/zh-CN/prd-template.md`
   - `references/zh-CN/data-model-template.md`
4. 明确要求模型在 Implementation Readiness 之前不要写业务代码。

示例：

```text
请遵守我附上的 System Architecture Builder workflow。
我们要从 0 创建一个新的 SaaS 系统。
在架构准备完成前，不要初始化项目，不要安装依赖，不要写业务代码。
请先执行 Context Discovery，并只输出第一阶段结果。
```

## 推荐使用方式

一次只跑一个阶段：

```text
使用 system-architecture-builder。
本轮只做 Phase 1：帮我澄清项目背景，并输出假设、开放问题和推荐架构产物顺序。
```

然后：

```text
继续 Phase 2：只创建 PROJECT_BRIEF.md。
```

再然后：

```text
继续 Phase 3：只创建 PRD.md。
```

这样可以避免 AI 一次生成过多内容，也避免过早进入实现。

## 示例

- [SaaS 项目示例](examples/saas-project-example.md)
- [AI 产品示例](examples/ai-product-example.md)
- [内部工具示例](examples/internal-tool-example.md)

## 跨平台说明

Codex 可以直接安装并加载这个 Skill。

其他 AI 工具也可以使用，只要给模型提供：

- `SKILL.md` 作为主流程规则。
- 当前阶段需要的 `references/zh-CN/*.md` 文件。
- 用户的项目背景。
- 明确说明在架构准备度通过前不要进入实现。

英文用户可以改用 `references/en/*.md`。

本 Skill 不绑定 Next.js、Prisma、PostgreSQL、TypeScript 或任何单一技术栈。技术栈应按项目选择。

## License

MIT License. See [LICENSE](LICENSE).

## Contributing

欢迎贡献。请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，了解贡献范围、双语 reference 规则、验证要求和 PR checklist。

---

# English

System Architecture Builder is a reusable architecture workflow skill for AI coding agents. It helps an agent guide a new software or system project from idea discovery to implementation readiness before writing code.

This repository defaults to Chinese documentation and Chinese references. English references are provided as an optional path for English users.

It is designed for Codex, but the workflow can also be used with Claude, ChatGPT, Cursor, Windsurf, Roo Code, Cline, or other AI engineering agents by providing the `SKILL.md` and relevant reference files as context.

## What It Does

Use this skill when starting a new:

- SaaS product
- internal tool
- AI application
- automation platform
- backend service
- data product
- mobile app backend
- enterprise system
- major greenfield module

The workflow covers:

1. Context discovery
2. Project brief
3. PRD and scope
4. Architecture boundaries
5. Data model blueprint
6. Database schema guidance
7. API contract
8. AI / automation spec
9. Privacy, security, and risk
10. Implementation readiness and next-step checklist

## Quick Start for Codex

Copy the skill folder into your Codex skills directory:

```text
skill/system-architecture-builder
```

Then invoke it in a new project conversation:

```text
Use $system-architecture-builder to guide this new project from idea to implementation readiness before writing code.
```

## Quick Start for Other Agents

If your agent platform does not support Codex skills directly:

1. Paste or attach `skill/system-architecture-builder/SKILL.md`.
2. Tell the agent to follow it as the governing workflow.
3. Attach only the reference file needed for the current phase, such as:
   - `references/en/workflow.md`
   - `references/en/project-brief-template.md`
   - `references/en/prd-template.md`
   - `references/en/data-model-template.md`
4. Ask the agent not to write implementation code until the readiness gate passes.

## Examples

- [SaaS project example](examples/saas-project-example.md)
- [AI product example](examples/ai-product-example.md)
- [Internal tool example](examples/internal-tool-example.md)
