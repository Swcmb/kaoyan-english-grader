<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../LICENSE.
-->

# 使用 Skills CLI 安装

[Vercel Skills CLI](https://github.com/vercel-labs/skills) 可以从 Git 仓库、URL 或本地目录发现标准 Agent Skill，并安装到受支持 Agent 的项目级或用户级目录。

本仓库包含两个独立 Skill。安装时按任务选择，不需要为了使用一个 Skill 而安装另一个。

## 环境准备

~~~bash
node --version
npm --version
git --version
npx skills --help
~~~

Skills CLI 的运行时要求、Agent ID 和参数可能随版本变化。安装前查看当前 CLI 帮助和[官方 Agent 清单](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。

## 安装作文模板生成 Skill

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git \
  --skill kaoyan-english-template-builder
~~~

模板生成 Skill 包含 SKILL.md 和历年题目索引。CLI 会按仓库标准 Skill 目录发现机制安装完整目录；安装后应检查 references 子目录是否保留。

指定 Codex：

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git \
  --skill kaoyan-english-template-builder --agent codex
~~~

## 安装作文与翻译批改 Skill

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git \
  --skill kaoyan-english-grader
~~~

指定 Codex：

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git \
  --skill kaoyan-english-grader --agent codex
~~~

## 项目级与用户级安装

项目级安装写入当前工作区，适合随项目共享。用户级安装按 CLI 当前版本增加 -g：

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git \
  --skill kaoyan-english-template-builder --agent codex -g
~~~

用户级或项目级路径由 Agent ID 和 CLI 的映射决定。可分别执行两条安装命令，也可按 CLI 当前版本支持的多技能参数一次安装。

## 从 Gitee 或本地仓库安装

将 GitHub URL 替换为：

~~~text
https://gitee.com/ianwusb/kaoyan-english-grader.git
~~~

本地仓库：

~~~bash
git clone https://gitee.com/ianwusb/kaoyan-english-grader.git
cd kaoyan-english-grader
npx skills add . --skill kaoyan-english-template-builder
npx skills add . --skill kaoyan-english-grader
~~~

## 安装结构与验证

~~~text
skills/
├── kaoyan-english-template-builder/
│   ├── SKILL.md
│   └── references/
│       └── 2010-2026-question-index.md
└── kaoyan-english-grader/
    └── SKILL.md
~~~

模板生成 Skill 优先安装完整目录；只导入其 SKILL.md 时，仓库自带的题目索引不会随之安装。批改 Skill 可直接安装完整目录或单文件。

安装后检查目标目录和 Agent 发现状态。模板生成测试应覆盖一种小作文、一种英语一大作文及一种英语二图表作文。批改测试应覆盖不同考试和题型，核对各自的评分满分、依据和输出结构。不要只凭 CLI 退出码判断安装成功。

## 查看、更新与卸载

~~~bash
npx skills list
npx skills check
npx skills update kaoyan-english-template-builder
npx skills update kaoyan-english-grader
npx skills remove kaoyan-english-template-builder
npx skills remove kaoyan-english-grader
~~~

执行更新或卸载前确认工作区、安装范围与技能名称。CLI 命令和参数可能变化，遇到行为差异时以当前 npx skills --help 和[官方命令文档](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)为准。
