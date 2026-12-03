<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See LICENSE.
-->

<div align="center">

# 考研英语 AI Skill

**覆盖考研英语一、英语二的作文模板生成与主观题批改**


<img src="docs/assets/hero.png" alt="Kaoyan English Grader" width="100%">

<p>
  <a href="#快速开始">快速开始</a> ·
  <a href="#两个独立-skill">两个 Skill</a> ·
  <a href="#安装方式">安装方式</a> ·
  <a href="docs/README.md">文档</a> ·
  <a href="https://github.com/Swcmb/kaoyan-english-grader/releases">Releases</a>
</p>

</div>

> 所有作文分数均为备考训练用的模拟评价，不代表官方阅卷结果、官方评分细则或真实考试分数预测。

## 项目简介

Kaoyan English Grader 是一组面向 AI Agent 的考研英语 Skill，分为两个独立能力：**作文模板生成**和**作文/翻译批改**。二者可以分别安装，也可以同时安装。

- 模板生成 Skill：读取题目与图表，生成英语一/二大小作文范文、可迁移模板、替换词库、跨题验证和 A4 PDF。
- 批改 Skill：覆盖英语一/二翻译、大作文及小作文六类主观题，提供模拟评分、逐句纠错、修订稿和针对性复盘。

## 快速开始

### 生成作文模板

安装 kaoyan-english-template-builder，上传作文题目或包含题目的 Word/PDF/图片，发送：

~~~text
按指令生成 PDF
~~~

Skill 自动识别英语一/二和大小作文，默认按输入顺序每批 4 题，生成完整版和可下载 PDF。未指定字数时，小作文约 100 词、英语一大作文 180–200 词、英语二大作文约 150 词；题目要求始终优先。

也可以指定范围和模式：

~~~text
只处理英语一小作文，题号 2024、2025，生成冲刺版 PDF。
~~~

### 批改作文或翻译

安装 kaoyan-english-grader，提供题目与自己的作答，指定考试和题型。例如：

~~~text
请使用考研英语批改 Skill。
考试：英语一
题型：小作文
题目：（上传原题）
我的作文：（粘贴或上传作答）

请按题型规则模拟评分、逐句修改、给出完整修订稿和复盘。
~~~

## 两个独立 Skill

| Skill | 目录 | 功能 |
| --- | --- | --- |
| kaoyan-english-template-builder | skills/kaoyan-english-template-builder/SKILL.md | 英语一/二大小作文模板生成、范文、模板库、词库、跨题验证和 PDF |
| kaoyan-english-grader | skills/kaoyan-english-grader/SKILL.md | 英语一/二翻译、大作文、小作文六类题型模拟批改 |

### 模板生成能力

| 考试 | 题型 | 默认训练词数 | 重点 |
| --- | --- | ---: | --- |
| 英语一 | 小作文 | 约 100 词 | 身份、关系、文体、任务点、称呼、署名及禁写项 |
| 英语一 | 大作文 | 180–200 词 | 图画解读、主题提炼、分析论证、观点回应 |
| 英语二 | 小作文 | 约 100 词 | 复合任务、回复逻辑、活动信息和交际语气 |
| 英语二 | 大作文 | 约 150 词 | 图表数据、趋势/构成/对比、解释和评论 |

题目指定字数、文体和格式时，以原题为准。默认词数仅用于训练。

完整版包含逐题审题、英文范文、实际词数、逐段中文译文、任务映射、可迁移表达、模块句型、替换词库、跨题验证和完整套用示范。冲刺版整理经验证的 5–8 个核心功能句和 8–15 个高频搭配。

### 批改能力

批改 Skill 覆盖以下题型，全部评分规则集中在原有批改 Skill 文件中。

| 考试 | 题型 | 模拟满分 |
| --- | --- | ---: |
| 英语一 | 翻译 | 10 分 |
| 英语一 | 大作文 | 20 分 |
| 英语一 | 小作文 | 10 分 |
| 英语二 | 翻译 | 15 分 |
| 英语二 | 大作文 | 15 分 |
| 英语二 | 小作文 | 10 分 |

评分仅供备考训练。缺少原题、图片模糊或内容无法辨认时，Skill 会标注不确定性，不编造数据或原文。

## 历年题目索引

仓库提供 2010–2026 英语一/二大小作文题型和主题索引：

[2010–2026 大小作文题目索引](skills/kaoyan-english-template-builder/references/2010-2026-question-index.md)

索引根据用户提供的历年汇总材料整理，用于检索和跨题验证；完整原题、Directions、图表数据和来信仍以实际上传材料为准。仅依据摘要生成的内容会标记“练习稿，待核原题”。

## 安装方式

### 使用 Skills CLI

从 GitHub 安装模板生成 Skill：

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git --skill kaoyan-english-template-builder
~~~

安装批改 Skill：

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git --skill kaoyan-english-grader
~~~

也可以按宿主平台支持的方式同时安装两个 Skill、手动复制对应目录，或上传单个 SKILL.md。具体 Agent ID、安装范围和路径以 Skills CLI 当前版本及宿主官方文档为准。

### 手动安装目录

~~~text
skills/
├── kaoyan-english-template-builder/
│   ├── SKILL.md
│   └── references/
│       └── 2010-2026-question-index.md
└── kaoyan-english-grader/
    └── SKILL.md
~~~

模板生成 Skill 安装时保留整个目录及 references 子目录。批改 Skill 只有一个主文件，可以单独导入。

平台技能市场、应用内创建、标准 Skill 文件导入和聊天附件属于不同能力。安装完成后，必须确认 Agent 能发现并正确调用目标 Skill。

详细说明见：
- [安装与平台选择](docs/installation/README.md)
- [Skills CLI 安装指南](docs/installation/skills-cli.md)
- [Agent 安装与验收协议](INSTALL.md)
- [各平台安装指南](docs/installation/platforms/)

## 学习建议

模板是训练工具，不是所有题目通用的固定作文。先理解功能句和替换槽位，再用新题检验切题程度。考前建议英语一/二的小作文和大作文分别至少亲自动笔完成三篇，并在答题卡上练习时间、字数、段落和书写；完成后使用批改 Skill 复盘。

## 来源与版权说明

模板生成 Skill 根据用户提供的《摩根归来》系列模板生成指令和历年题目汇总材料进行重新整理与独立改写。仓库不收录原始提示词全文或真题扫描件；历年题目索引仅保留题型与主题摘要。原始资料的著作权及署名仍归相应权利人，公开再分发完整原始材料前应另行核实授权。

本仓库原创代码和文档采用 [GNU GPL-3.0-or-later](LICENSE)。第三方内容保留其原有权利声明及适用许可。

## 文档

| 文档 | 内容 |
| --- | --- |
| [文档中心](docs/README.md) | Skill、安装、平台和发布文档索引 |
| [Agent 安装与验收协议](INSTALL.md) | 双 Skill 的安装对象、验证步骤和报告要求 |
| [安装与平台选择](docs/installation/README.md) | 两个 Skill 的安装范围与平台能力 |
| [Skills CLI 安装指南](docs/installation/skills-cli.md) | 从 Git 仓库或本地目录安装 |
| [GitHub 内容写作规范](docs/standards/github-content-writing.md) | GitHub 文档与 Markdown 规范 |
| [开源项目文档规范](docs/standards/open-source-docs.md) | 公开仓库文档组织规范 |
| [第三方内容与许可证审查](docs/standards/third-party-license-review.md) | 来源、署名和再分发审查 |
| [GitHub Releases 发布说明](docs/releasing.md) | 标签、源码归档和校验 |

## GitHub Releases

[查看所有 Releases](https://github.com/Swcmb/kaoyan-english-grader/releases) · [发布工作流](.github/workflows/publish.yml)

发布附件包括完整源码 ZIP、TAR.GZ 和 SHA-256 校验文件。

---

<div align="center">

[GitHub Repository](https://github.com/Swcmb/kaoyan-english-grader) · [Gitee Repository](https://gitee.com/ianwusb/kaoyan-english-grader) · [Releases](https://github.com/Swcmb/kaoyan-english-grader/releases)

</div>
