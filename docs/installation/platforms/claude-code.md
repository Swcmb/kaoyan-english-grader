<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../../LICENSE.
-->

# Claude Code：安装与使用

Claude Code 通过文件系统发现标准 Agent Skills。项目级目录可随仓库共享，用户级目录适合多个工作区。本指南不适用于 Claude 网页版或 Desktop 上传流程。

## 安装与使用

### Skills CLI

```bash
npx skills add https://gitee.com/ianwusb/kaoyan-english-grader.git \
  --skill kaoyan-english-grader --agent claude-code
```

### 手动安装

| 范围 | 路径 |
| --- | --- |
| 项目级 | `.claude/skills/kaoyan-english-grader/` |
| 用户级 | `~/.claude/skills/kaoyan-english-grader/` |
| Windows 用户级 | `%USERPROFILE%/.claude/skills/kaoyan-english-grader/` |

批改 Skill 目录仅包含完整的 SKILL.md；模板生成 Skill 目录还包含 references/2010-2026-question-index.md，安装时需保留该子目录。

## 安装边界

Claude Code 本地目录和 Claude 网页版自定义 Skill 上传由不同界面与目录管理，不会自动同步。不要将网页 ZIP 上传流程作为 Claude Code 本地安装方式。

## 验收

检查技能是否出现在目标产品的技能列表，并分别提交英语一翻译和英语二大作文测试。确认题型路由、分值、对应规则和输出结构正确。上传成功或保存成功不能替代实际调用验证。

## 本项目 Skill

本仓库提供两个独立的标准 Agent Skills：作文模板生成使用 skills/kaoyan-english-template-builder/，其中包含 SKILL.md 和 references/2010-2026-question-index.md；作文与翻译批改使用 skills/kaoyan-english-grader/，六类题型评分规则内嵌于其 SKILL.md。两个 Skill 可分别安装；模板生成 Skill 推荐保留完整目录，单文件导入时会缺少题目索引。

## 官方资料

- [Claude Code：Agent Skills 概览](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Skills CLI：命令说明](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
