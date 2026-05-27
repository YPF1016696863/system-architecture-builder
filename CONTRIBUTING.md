# 贡献指南

感谢你考虑为 System Architecture Builder / 系统架构搭建 Skill 做贡献。

本项目默认使用中文说明，同时保留英文内容，方便 Codex、Claude、ChatGPT、Cursor、Windsurf、Roo Code、Cline 等平台用户使用。

## 贡献范围

这个仓库包含一个可复用的 AI 编程代理 Skill，用于在写业务代码之前完成成熟的软件 / 系统架构搭建流程。

欢迎贡献：

- 更清晰的架构阶段说明。
- 更好的模板和检查清单。
- 面向不同项目类型的新示例。
- 更准确的中文或英文翻译。
- 面向 Codex、Claude、ChatGPT、Cursor、Windsurf、Roo Code、Cline 等平台的使用说明。
- 验证场景和 forward test 记录。
- reference、metadata 或链接修复。

不建议贡献：

- 项目专属的私有信息。
- 真实密钥、证书、账号或客户数据。
- 让 Skill 绑定到单一技术栈的改动。
- 鼓励不透明自动化、凭据滥用或无人确认的不可逆动作。
- 把大量细节塞进 `SKILL.md`，导致主入口难以检索和执行。

## 语言规则

- 中文 reference 文件位于 `skill/system-architecture-builder/references/zh-CN/`。
- 英文 reference 文件位于 `skill/system-architecture-builder/references/en/`。
- 修改 reference 模板时，原则上需要同步更新中英文两个版本。
- README 应保持中文默认，并保留英文用户入口。
- examples 应默认中文，必要时提供英文请求或英文摘要。

## 写作风格

- `SKILL.md` 应保持简短、流程化、可执行。
- 长模板、详细清单和可复用参考应放入 `references/`。
- 优先使用技术栈中立的语言。
- 明确区分正式能力、实验能力和禁止能力。
- 示例要具体，但不能包含真实隐私数据或商业机密。
- 使用普通 Markdown，避免依赖复杂渲染。

## 提交前验证

提交 PR 前请尽量完成：

1. 检查所有被引用的文件都存在。
2. 搜索未完成占位标记、内部仓库名、真实项目名等残留内容。
3. 确认中英文 references 数量和主题保持一致。
4. 如果修改了流程逻辑，至少用一个真实项目 prompt 做 forward test。
5. 如果环境允许，运行 Codex Skill 校验脚本。
6. 确认示例不会误导用户直接进入代码实现。

## PR Checklist

- [ ] 改动是通用的，不只服务某一个私有项目。
- [ ] `SKILL.md` 仍然简洁。
- [ ] 长内容已放入 `references/`。
- [ ] 中文和英文 reference 已同步。
- [ ] examples 默认中文，且不包含真实敏感数据。
- [ ] 风险能力已标记为正式、实验或禁止。
- [ ] PR 描述中包含验证说明。

---

# Contributing

Thank you for considering a contribution to System Architecture Builder.

This repository is Chinese-default and English-friendly. It provides a reusable AI-agent workflow skill for mature software and system architecture setup before implementation.

## Scope

Useful contributions include clearer phase instructions, better templates, new examples, Chinese or English localization, cross-platform usage notes, validation scenarios, forward-test reports, and metadata fixes.

Avoid contributions that add private information, secrets, stack-specific assumptions, unsafe credential handling, irreversible unattended actions, or excessive detail inside `SKILL.md` that belongs in `references/`.

## Language Policy

- Chinese reference files live under `skill/system-architecture-builder/references/zh-CN/`.
- English reference files live under `skill/system-architecture-builder/references/en/`.
- Update both language versions when changing a reference template.
- README should remain Chinese-default with an English section.
- Examples should be Chinese-default and may include English request snippets or summaries.

## Validation Before Pull Request

Before opening a PR:

1. Check that all referenced files exist.
2. Search for leftover placeholder markers.
3. Confirm English and Chinese references are both updated.
4. Run the Codex skill validation script when your environment has YAML support.
5. Forward-test the skill on at least one realistic project prompt when changing workflow logic.
