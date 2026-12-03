<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../../LICENSE.
-->

# WorkBuddy 桌面端：安装与使用

本项目包含作文模板生成与作文/翻译批改两个独立 Skill；批改规则内嵌于批改 Skill 的 SKILL.md，模板生成 Skill 附带历年题目索引。

## 安装与使用

### 准备 ZIP

将 `skills/kaoyan-english-grader/` 整个目录压缩为 ZIP：

~~~text
kaoyan-english-grader/
└── SKILL.md
~~~

### 上传

1. 打开 WorkBuddy 桌面客户端并登录。
2. 进入 **专家·技能·连接器**。
3. 点击 **添加技能 → 上传技能**。
4. 选择 ZIP 并等待解析完成。
5. 在技能列表确认技能出现并启用。

只接收单个文件时，可上传批改 Skill 的 SKILL.md；模板生成 Skill 还需保留 references 子目录，完整目录上传优先。

## 能力边界

技能搜索用于发现已有条目，创建用于封装平台内工作流，上传用于导入本地文件，三者是不同能力。更新时重新上传最新完整包，并通过实际任务验证六类规则。

## 验收

检查技能状态，并分别测试英语一翻译和英语二大作文，确认完整规则、题型路由与模拟分值可用。

## 本项目 Skill

本仓库提供两个独立的标准 Agent Skills：作文模板生成使用 skills/kaoyan-english-template-builder/，其中包含 SKILL.md 和 references/2010-2026-question-index.md；作文与翻译批改使用 skills/kaoyan-english-grader/，六类题型评分规则内嵌于其 SKILL.md。两个 Skill 可分别安装；模板生成 Skill 推荐保留完整目录，单文件导入时会缺少题目索引。

## 官方资料

- [WorkBuddy：技能安装与管理](https://cloud.tencent.com/document/product/1831/134432)
