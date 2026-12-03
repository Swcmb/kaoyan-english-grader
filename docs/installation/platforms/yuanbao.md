<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../../LICENSE.
-->

# 腾讯元宝：技能市场与专属智能体

腾讯元宝提供技能浏览、安装和调用入口，也支持配置专属智能体。市场条目与个人智能体配置属于不同能力。

## 安装与使用

### 安装市场技能

1. 更新元宝 App 或电脑端并登录。
2. 打开侧边栏的 **技能**。
3. 进入 **全部**，按类别浏览或搜索。
4. 查看详情、提供方和授权要求。
5. 按页面提示安装或使用。

### 配置专属智能体

当前版本提供技能或知识库配置时，进入智能体创建/编辑页面，填写角色和任务指令，选择平台已有能力，保存后用新对话测试。

## 能力边界

配置专属智能体不等于上传标准 Skill 文件夹。普通用户能否导入本地 `SKILL.md` 或完整 Skill 目录，以当前产品入口为准。元宝开放平台属于服务方接入与审核渠道，不是普通用户即时安装命令。

## 验收

检查技能状态，并分别测试英语一翻译和英语二大作文，确认完整规则、题型路由与模拟分值可用。

## 本项目 Skill

本仓库提供两个独立的标准 Agent Skills：作文模板生成使用 skills/kaoyan-english-template-builder/，其中包含 SKILL.md 和 references/2010-2026-question-index.md；作文与翻译批改使用 skills/kaoyan-english-grader/，六类题型评分规则内嵌于其 SKILL.md。两个 Skill 可分别安装；模板生成 Skill 推荐保留完整目录，单文件导入时会缺少题目索引。

## 官方资料

- [元宝官方：技能上新与安装步骤](https://weibo.com/2/detail/5354654420435913)
- [元宝技能入口与调用介绍](https://www.xmsumi.com/detail/4386)
