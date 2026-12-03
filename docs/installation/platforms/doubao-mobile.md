<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../../../LICENSE.
-->

# 豆包 App：手机端使用技能

豆包手机端主要用于调用账号当前可用的技能。个人技能创建和本地文件管理以电脑版工作任务模式及当前客户端能力为准。

## 安装与使用

1. 更新并打开豆包 App。
2. 登录与电脑版相同的账号。
3. 在对话或功能入口选择账号可用的技能。
4. 按技能要求提供资料和必要授权。
5. 检查返回结果中的数据、事实和执行内容。

需要创建或导入个人技能时，使用豆包电脑版技能管理入口，再确认同一账号是否同步到手机端。

## 能力边界

手机端附件上传属于任务资料输入，不代表安装了 Skill。普通用户从手机文件系统导入标准 Skill 目录或 ZIP 的流程尚未确认。

## 验收

检查技能是否出现在目标产品中，并分别测试英语一翻译和英语二大作文。核对题型路由、评分档位、内嵌评分规则和输出要求。上传或保存成功不能替代真实任务验证。

## 本项目 Skill

本仓库提供两个独立的标准 Agent Skills：作文模板生成使用 skills/kaoyan-english-template-builder/，其中包含 SKILL.md 和 references/2010-2026-question-index.md；作文与翻译批改使用 skills/kaoyan-english-grader/，六类题型评分规则内嵌于其 SKILL.md。两个 Skill 可分别安装；模板生成 Skill 推荐保留完整目录，单文件导入时会缺少题目索引。

## 官方资料

- [豆包开放平台：Skill 接入指南](https://open.doubao.com/document/doubao-developer-guide/skill-integration-guide)
- [豆包工作任务模式技能功能介绍](https://www.sina.cn/news/detail/5334379914069294.html)
