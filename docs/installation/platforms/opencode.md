<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../../LICENSE.
-->

# OpenCode：安装与使用

作文与翻译批改规则内嵌在 kaoyan-english-grader 的 SKILL.md 中；作文模板生成由独立的 kaoyan-english-template-builder Skill 提供，并附带历年题目索引。

## 安装与使用

### 使用 Skills CLI

```bash
npx skills add https://gitee.com/ianwusb/kaoyan-english-grader.git \
  --skill kaoyan-english-grader --agent opencode
```

### 手动安装

| 范围 | 路径 |
| --- | --- |
| 项目级 OpenCode | `.opencode/skills/kaoyan-english-grader/` |
| 项目级通用 | `.agents/skills/kaoyan-english-grader/` |
| 用户级 OpenCode | `~/.config/opencode/skills/kaoyan-english-grader/` |
| 用户级通用 | `~/.agents/skills/kaoyan-english-grader/` |

## 能力边界

OpenCode 按需加载技能。本项目的 `SKILL.md` 自包含，不需要加载其他规则文件；安装后测试英语一翻译和英语二图表作文，确认对应规则可读取。

## 验收

检查 Agent 能发现并加载技能，再分别测试英语一翻译和英语二大作文，确认对应规则可读取、评分分值正确、输出结构完整。

## 本项目 Skill

本仓库提供两个独立的标准 Agent Skills：作文模板生成使用 skills/kaoyan-english-template-builder/，其中包含 SKILL.md 和 references/2010-2026-question-index.md；作文与翻译批改使用 skills/kaoyan-english-grader/，六类题型评分规则内嵌于其 SKILL.md。两个 Skill 可分别安装；模板生成 Skill 推荐保留完整目录，单文件导入时会缺少题目索引。

## 官方资料

- [OpenCode：Agent Skills](https://opencode.ai/docs/skills)
- [Skills CLI：命令说明](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
