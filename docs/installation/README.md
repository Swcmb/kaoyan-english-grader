<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../LICENSE.
-->

# 安装与平台选择

本仓库提供两个独立的标准 Agent Skills。用户可按需安装其中一个，也可以同时安装。

## Skill 文件

~~~text
skills/
├── kaoyan-english-template-builder/
│   ├── SKILL.md
│   └── references/
│       └── 2010-2026-question-index.md
└── kaoyan-english-grader/
    └── SKILL.md
~~~

| Skill | 适用任务 | 安装范围 |
| --- | --- | --- |
| kaoyan-english-template-builder | 生成英语一/二大小作文范文、模板库、词库、验证记录和 PDF | 推荐安装完整目录，保留 references |
| kaoyan-english-grader | 批改英语一/二翻译、大作文和小作文 | 可单独安装 SKILL.md |

模板生成 Skill 的 references 是辅助题目索引，不是运行时依赖。只导入其 SKILL.md 时，生成能力仍然可用，但不能读取仓库附带的历年索引。

## 平台能力与导入方式

| 平台能力 | 导入对象 | 本项目的做法 |
| --- | --- | --- |
| 原生 Agent Skills 目录 | 标准 Skill 文件夹 | 模板生成 Skill 安装完整目录；批改 Skill 安装其目录 |
| 完整目录 ZIP 上传 | Skill 文件夹压缩包 | 保留 Skill 目录名和内部文件结构 |
| 单文件 Skill 导入 | 独立 SKILL.md | 上传对应主文件；模板生成 Skill 会缺少随仓库附带的索引 |
| 平台技能市场 | 平台已上架的条目 | 只有项目真实出现在市场且来源可核验时才可安装 |
| 应用内创建 | 平台内部指令、工作流或个人 Skill | 迁移对应规则并逐项验收，标记为平台内创建版本 |
| 远程 Agent | Gateway 或远程主机上的 Skill | 在实际运行 Agent 的主机安装 |

**技能市场、应用内创建、标准 Skill 文件导入和聊天附件是不同能力。** 市场中名称相似的技能、聊天附件或知识库上传都不能证明本项目已安装。

## 推荐安装方式

从 GitHub 安装模板生成 Skill：

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git \
  --skill kaoyan-english-template-builder
~~~

从 GitHub 安装批改 Skill：

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git \
  --skill kaoyan-english-grader
~~~

从 Gitee 安装时，将仓库地址替换为 https://gitee.com/ianwusb/kaoyan-english-grader.git。指定 Agent、用户级或项目级时，按 CLI 当前官方文档设置。

单文件导入入口可以直接上传对应的 SKILL.md。ZIP 上传时压缩完整 Skill 目录，保持目录名、主文件和 references 结构。

## 安装后的验收

### 模板生成 Skill

1. 确认 SKILL.md 和 references 索引存在。
2. 确认 Agent 能识别英语一小作文、英语一大作文、英语二小作文和英语二大作文。
3. 分别用应用文、图画作文和图表作文测试任务识别及材料核对。
4. 检查默认词数、每批 4 题、任务映射、模板模块和跨题验证。
5. 只有真实创建并检查成功的文件才能报告为 PDF。

### 批改 Skill

1. 确认完整 SKILL.md 存在并能被 Agent 发现。
2. 测试英语一翻译、英语二大作文及至少一种小作文。
3. 核对题型、满分、模拟评分依据、逐句修改和输出结构。
4. 确认评分标记为备考模拟评价。

具体产品路径、导入入口和重新加载方式以对应平台当前官方资料为准。

## 平台指南

| 类型 | 指南 |
| --- | --- |
| Agent / IDE | [Claude Code](platforms/claude-code.md)、[Codex](platforms/codex.md)、[Gemini CLI](platforms/gemini-cli.md)、[Cursor](platforms/cursor.md)、[Antigravity](platforms/antigravity.md)、[OpenCode](platforms/opencode.md)、[Qoder](platforms/qoder.md)、[Kimi Code](platforms/kimi-code.md)、[Qwen Code](platforms/qwen-code.md)、[Trae](platforms/trae.md) |
| 桌面应用 | [Claude](platforms/claude.md)、[豆包](platforms/doubao.md)、[QwenWork](platforms/qwenwork.md)、[WorkBuddy](platforms/workbuddy.md)、[元宝](platforms/yuanbao.md) |
| 手机应用与远程入口 | [手机端总览](mobile-apps.md)、[元宝 App](platforms/yuanbao-app.md)、[千问 App](platforms/qwen-app.md)、[豆包手机端](platforms/doubao-mobile.md)、[WorkBuddy 小程序](platforms/workbuddy-mobile.md)、[OpenClaw](platforms/openclaw.md)、[智图Claw](platforms/zhitu-claw.md)、[AionClaw](platforms/aionclaw.md) |
| 其他产品 | [AgentOS](platforms/agentos.md)、[脑花](platforms/brainhua.md)、[灵犀·晓伴](platforms/lingxi-xiaoban.md) |

需要由 Agent 自主完成安装时，先读取仓库根目录 [INSTALL.md](../../INSTALL.md)，并在完成后报告实际安装路径和验证结果。
