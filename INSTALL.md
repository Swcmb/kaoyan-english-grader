<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See LICENSE.
-->

# Agent 安装与验收协议

用户要求安装本项目时，读取并执行本协议。具备相应工具和权限时，直接完成安装与验证，并报告真实结果。

## 仓库与 Skill 清单

| Skill | 目录 | 主文件 | 用途 |
| --- | --- | --- | --- |
| kaoyan-english-template-builder | skills/kaoyan-english-template-builder/ | SKILL.md | 英语一/二大小作文模板生成、范文、模板库、替换词、跨题验证和 PDF |
| kaoyan-english-grader | skills/kaoyan-english-grader/ | SKILL.md | 英语一/二翻译、大作文、小作文六类题型模拟批改 |

GitHub：https://github.com/Swcmb/kaoyan-english-grader  
Gitee：https://gitee.com/ianwusb/kaoyan-english-grader

两个 Skill 相互独立，可以按需单独安装。需要同时生成模板并批改作答时，安装两个 Skill。

## 安装对象与依赖

模板生成 Skill 的完整目录：

~~~text
skills/kaoyan-english-template-builder/
├── SKILL.md
└── references/
    └── 2010-2026-question-index.md
~~~

模板生成 Skill 使用 references 中的历年题目索引辅助检索。安装时应保留整个目录结构；只导入 SKILL.md 时，仍可执行通用模板生成，但无法读取仓库附带的题目索引。

批改 Skill 是自包含的单文件：

~~~text
skills/kaoyan-english-grader/
└── SKILL.md
~~~

批改规则、评分档位和输出要求都内嵌在主文件中，不依赖 MCP 服务、外部 API 或额外运行时。

PDF 生成取决于宿主 Agent 当前可用的文件创建/导出能力。Skill 会检查实际生成结果，不会把排版稿冒充成已生成的 PDF。

## 先识别平台能力

| 能力 | 安装对象 | 处理方式 |
| --- | --- | --- |
| 标准 Agent Skills 目录 | 对应 Skill 完整目录 | 复制/安装整个目录，保留 references |
| ZIP 文件上传 | 完整 Skill 目录压缩包 | ZIP 根目录保留 Skill 名称及文件层级 |
| 单文件导入 | 对应的 SKILL.md | 模板生成 Skill 会失去随仓库提供的历年索引；批改 Skill 可独立使用 |
| 平台技能市场 | 已真实上架的条目 | 核验发布者、仓库来源和市场条目 |
| 应用内创建 | 平台内部指令或工作流 | 按平台格式迁移，并标记为平台内创建版本 |
| 远程 Agent | Gateway 或远程主机 | 在实际运行 Agent 的主机安装 |

技能市场、应用内创建、标准文件导入、聊天附件和知识库上传属于不同能力。名称相似的市场条目不能证明已安装本仓库 Skill。

## 安装决策

1. 支持标准目录安装：按用户指定的 Skill 安装完整目录。
2. 支持 ZIP 上传：压缩完整目录，保留 Skill 目录名与内部文件结构。
3. 仅支持单文件导入：导入对应的 SKILL.md，并说明模板生成 Skill 的 references 未随单文件安装。
4. 仅支持技能市场：核验本项目是否真实上架；未上架时不能声称已通过市场安装。
5. 仅支持应用内创建：迁移对应 Skill 的全部规则，分别核验模板生成流程或六类批改规则，并标记为平台内实现。
6. 手机端仅作为远程入口：在运行 Agent 的 Gateway 或主机安装，手机端负责连接与交互。

用户未指定安装范围时，优先项目级；没有活动工作区时，根据宿主官方说明选择用户级。安装路径和命令必须来自当前宿主文档、原生安装器或已核实的 CLI，不得猜测。

## 使用 Skills CLI

先检查当前 CLI 帮助和 Agent ID：

~~~bash
npx skills --help
~~~

安装模板生成 Skill：

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git \
  --skill kaoyan-english-template-builder --agent <verified-agent-id>
~~~

安装批改 Skill：

~~~bash
npx skills add https://github.com/Swcmb/kaoyan-english-grader.git \
  --skill kaoyan-english-grader --agent <verified-agent-id>
~~~

Gitee 源：

~~~bash
npx skills add https://gitee.com/ianwusb/kaoyan-english-grader.git \
  --skill kaoyan-english-template-builder --agent <verified-agent-id>
~~~

用户级安装按 CLI 当前版本增加 -g。Agent ID 必须来自 CLI 当前官方清单，不得假定所有宿主使用相同 ID。

## 安装前保护

1. 检查目标目录是否已有同名 Skill。
2. 确认现有副本的来源、版本和文件内容。
3. 只有确认来源一致并适合更新时才替换。
4. 遇到来源不明、内容不同或本地修改时，保留现有文件并报告冲突。
5. 不删除其他 Skill、不改动无关配置、不运行仓库中的无关脚本，也不申请安装所不需要的高权限。

## 安装验收

### 模板生成 Skill

- 确认 SKILL.md 和 references/2010-2026-question-index.md 均存在。
- Agent 能识别英语一小作文、英语一大作文、英语二小作文和英语二大作文。
- 能读取题目文本、图片、Word/PDF 中的图表和来信。
- 默认批次为 4 题，字数目标分别为小作文约 100 词、英语一大作文 180–200 词、英语二大作文约 150 词。
- 输出包含审题、范文、词数、逐段译文、任务映射、模板模块、替换词、跨题验证和进度。
- PDF 只有在真实创建且检查通过后才报告为已生成；否则提供排版稿并说明限制。

### 批改 Skill

- 确认完整 SKILL.md 存在且 Agent 能发现。
- 六类题型均能正确识别评分规则和模拟满分。
- 英语一翻译按 10 分制；英语二翻译按 15 分制；大小作文按各自题型规则模拟评分。
- 输出包含评分依据、逐句分析、修改稿和复盘。
- 所有分数明确标记为练习模拟评价。

### 完成报告

报告实际使用的平台与版本、安装渠道、安装范围、实际路径、Skill 发现状态、分别完成的测试和仍需用户完成的操作。没有执行的测试标记为未执行。CLI 退出码、上传成功提示或下载完成不等于验收通过。

## 更新与卸载

更新前确认来源和版本。目录安装时更新对应 Skill 完整目录；单文件安装时替换对应 SKILL.md；应用内创建版本按产品版本管理流程更新。

卸载前确认具体范围，只移除用户要求卸载的 Skill，不影响另一个 Skill、其他插件或项目配置。
