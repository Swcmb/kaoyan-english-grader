<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../../LICENSE.
-->

# Kimi Code CLI：安装与使用

Kimi Code CLI 支持标准 Agent Skills，也提供插件系统。Skill 目录安装与 Kimi 插件是两个独立安装对象。

## 安装与使用

### 安装标准 Skill

```bash
npx skills add https://gitee.com/ianwusb/kaoyan-english-grader.git \
  --skill kaoyan-english-grader --agent kimi-code-cli
```

### 手动安装路径

| 范围 | Kimi 专属目录 | 通用目录 |
| --- | --- | --- |
| 用户级 | `~/.kimi-code/skills/kaoyan-english-grader/` | `~/.agents/skills/kaoyan-english-grader/` |
| 项目级 | `.kimi-code/skills/kaoyan-english-grader/` | `.agents/skills/kaoyan-english-grader/` |

默认 `KIMI_CODE_HOME` 为 `~/.kimi-code`，修改该变量会影响 Kimi 专属目录。

### 插件安装

```text
/plugins install https://github.com/Swcmb/kaoyan-english-grader
/plugins list
/reload
```

## 能力边界

插件和标准 Skill 的安装范围、更新方式不同。使用 Gitee 源安装标准 Skill 时使用 Skills CLI；安装插件时另行检查插件是否包含完整批改规则。

## 验收

检查 Agent 能发现并加载技能，再分别测试英语一翻译和英语二大作文，确认对应规则可读取、评分分值正确、输出结构完整。

## 本项目 Skill

本仓库提供两个独立的标准 Agent Skills：作文模板生成使用 skills/kaoyan-english-template-builder/，其中包含 SKILL.md 和 references/2010-2026-question-index.md；作文与翻译批改使用 skills/kaoyan-english-grader/，六类题型评分规则内嵌于其 SKILL.md。两个 Skill 可分别安装；模板生成 Skill 推荐保留完整目录，单文件导入时会缺少题目索引。

## 官方资料

- [Kimi Code：Using Skills](https://www.kimi.ai/help/plugins-and-skills/use-skills-in-code)
- [Kimi Code：Plugins 命令](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/plugins.html)
- [Skills CLI：Agent 映射](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)
