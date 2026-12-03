<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../../LICENSE.
-->

# Qwen Code：安装与使用

Qwen Code 支持 Agent Skills，可从项目和用户目录发现技能。本指南对应 Qwen Code，不涉及千问手机 App 或 QwenWork。

## 安装与使用

### Skills CLI

```bash
npx skills add https://gitee.com/ianwusb/kaoyan-english-grader.git \
  --skill kaoyan-english-grader --agent qwen-code
```

### 手动安装

| 范围 | Qwen 专属目录 | 通用目录 |
| --- | --- | --- |
| 项目级 | `.qwen/skills/kaoyan-english-grader/` | `.agents/skills/kaoyan-english-grader/` |
| 用户级 | `~/.qwen/skills/kaoyan-english-grader/` | `~/.agents/skills/kaoyan-english-grader/` |

复制完整的 kaoyan-english-grader 目录时只需其中的 SKILL.md；作文模板生成 Skill 目录还包含 references/2010-2026-question-index.md，应保留完整目录。

## 能力边界

同名技能在专属目录与通用目录中的优先级以当前 Qwen Code 文档为准。技能未出现时检查目录深度，正确结构是“技能目录/`SKILL.md`”。

## 验收

确认技能出现在目标产品的已安装列表，并分别测试英语一翻译和英语二大作文，核对对应规则、分值和输出要求。

## 本项目 Skill

本仓库提供两个独立的标准 Agent Skills：作文模板生成使用 skills/kaoyan-english-template-builder/，其中包含 SKILL.md 和 references/2010-2026-question-index.md；作文与翻译批改使用 skills/kaoyan-english-grader/，六类题型评分规则内嵌于其 SKILL.md。两个 Skill 可分别安装；模板生成 Skill 推荐保留完整目录，单文件导入时会缺少题目索引。

## 官方资料

- [Qwen Code：Agent Skills](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/)
- [Skills CLI：Agent 映射](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)
