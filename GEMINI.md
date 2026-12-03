<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See LICENSE.
-->

# Repository Instructions

本文件是 Gemini CLI 及能够读取仓库指令的 Gemini 类 Agent 的入口。

## Skill 路由

本仓库包含两个独立 Skill，按用户任务选择：

- 作文模板、范文、通用句型、替换词库、跨题验证、模板 PDF：使用 @./skills/kaoyan-english-template-builder/SKILL.md。
- 已完成作文或翻译的评分、逐句批改、修订稿和复盘：使用 @./skills/kaoyan-english-grader/SKILL.md。

模板生成 Skill 需要保留并读取 skills/kaoyan-english-template-builder/references/2010-2026-question-index.md。只提供题目摘要时，输出必须标记“练习稿，待核原题”；原始题干、图片和图表优先。

批改 Skill 的评分规则独立执行，不得把模板生成规则误当成评分规则。所有分数均为练习模拟评价，不得表述为官方阅卷结果、官方评分细则或真实考试分数预测。

## 文档规范

- GitHub 内容、Issue、PR、评论和 README 遵循 [GitHub 内容写作规范](docs/standards/github-content-writing.md)。
- 公开文档体系、README 语言与发布内容遵循 [开源项目文档规范](docs/standards/open-source-docs.md)。
- 本机环境、私有配置和开发手册遵循 [本机与私有项目文档规范](docs/standards/local-dev-docs.md)。
- 第三方代码、Skill、Prompt、模板和文档的复制、改编与发布遵循 [第三方许可证审查规范](docs/standards/third-party-license-review.md)。

## 修改与验证

先检查现状、目标路径和影响范围，再进行完成任务所需的最小修改。区分事实、假设、计划和已验证结果；涉及平台能力时优先查看当前官方资料。

完成后检查相对链接、Markdown、命令、版本和路径，执行对应测试并如实报告。未运行的检查标记为未执行。

未经用户明确要求，不改变批改 Skill 的评分档位、分值与规则。模板生成规则应保持任务识别、数据准确、词数统计、跨题验证和真实 PDF 交付要求。
