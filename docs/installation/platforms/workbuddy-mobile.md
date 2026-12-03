<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../../LICENSE.
-->

# WorkBuddy 微信小程序：安装与调用 Skill

WorkBuddy 小程序提供 SkillHub 指令安装和对话内添加技能。手机文件附件属于任务资料输入，不代表标准 Skill 导入。

## 安装与使用

### 从 SkillHub 获取技能

1. 在微信中打开 WorkBuddy 小程序并登录。
2. 在 SkillHub 查找目标技能。
3. 查看技能详情、发布者和来源，复制安装指令。
4. 返回目标对话并发送指令。
5. 等待安装完成，在技能列表确认可用。

### 为当前对话添加技能

1. 打开目标对话。
2. 点击输入栏左侧的 **+**。
3. 在工具面板选择 **添加技能（Skills）**。
4. 选择技能后返回对话继续输入任务。

## 能力边界

没有市场条目时，可在支持本地导入的桌面端安装本项目相应 Skill：模板生成目录为 skills/kaoyan-english-template-builder/，批改主文件为 skills/kaoyan-english-grader/SKILL.md。模板生成目录需要保留 references 子目录。

## 验收

检查技能状态，并分别测试英语一翻译和英语二大作文，确认完整规则、题型路由与模拟分值可用。

## 本项目 Skill

本仓库提供两个独立的标准 Agent Skills：作文模板生成使用 skills/kaoyan-english-template-builder/，其中包含 SKILL.md 和 references/2010-2026-question-index.md；作文与翻译批改使用 skills/kaoyan-english-grader/，六类题型评分规则内嵌于其 SKILL.md。两个 Skill 可分别安装；模板生成 Skill 推荐保留完整目录，单文件导入时会缺少题目索引。

## 官方资料

- [WorkBuddy 小程序：添加附件与技能](https://www.codebuddy.cn/docs/workbuddymini/features/Attachments-and-Skills)
- [WorkBuddy 小程序：快速开始](https://www.codebuddy.cn/docs/workbuddymini/quick-start/Overview)
- [WorkBuddy Enterprise：技能管理](https://cloud.tencent.com/document/product/1831/134432)
