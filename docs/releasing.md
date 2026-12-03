<!--
Copyright (C) 2026 kaoyan-english-grader contributors
SPDX-License-Identifier: GPL-3.0-or-later
This file is licensed under GPL-3.0-or-later. See ../LICENSE.
-->

# GitHub Releases 发布

仓库通过 GitHub Actions 将版本标签发布为 GitHub Release。源码归档包含两个独立 Skill、模板生成 Skill 的 references 和项目文档，并附 SHA-256 校验文件。

## 触发条件

推送符合以下格式的标签时触发：

~~~text
vMAJOR.MINOR.PATCH
vMAJOR.MINOR.PATCH-prerelease
~~~

例如：

~~~bash
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin v1.2.0
~~~

工作流见 [publish.yml](../.github/workflows/publish.yml)。

## Release 资产

| 文件 | 内容 |
| --- | --- |
| kaoyan-english-grader-vX.Y.Z.zip | 标签对应的完整仓库 ZIP |
| kaoyan-english-grader-vX.Y.Z.tar.gz | 标签对应的完整仓库 TAR.GZ |
| SHA256SUMS | 两个源码归档的 SHA-256 校验值 |

Release Notes 由 GitHub 根据标签和上一个版本生成。发布入口：[GitHub Releases](https://github.com/Swcmb/kaoyan-english-grader/releases)。

## 发布前检查

- [ ] README、安装文档、GEMINI.md 和版本说明与当前双 Skill 能力一致。
- [ ] 模板生成 Skill 的四种作文模式、词数、任务要求、跨题验证和 PDF 交付完整。
- [ ] 模板生成 Skill 的历年题目索引随完整目录一起发布。
- [ ] 批改 Skill 的六类题型评分规则、满分和输出要求完整且未被意外修改。
- [ ] 根目录和各平台插件清单版本号一致。
- [ ] GPL 文件声明、第三方来源说明和必要通知完整。
- [ ] 标签指向经过审查的提交。
- [ ] 文档相对链接、安装步骤和示例与该版本一致。
- [ ] GitHub 页面渲染正常，归档可下载。

## 发布后验证

下载 ZIP 与 TAR.GZ，检查两个 Skill 的主文件及 references 索引，再校验 SHA256SUMS。模板生成 Skill 应可从完整目录安装；批改 Skill 应可单独安装。归档校验通过不代表任一 Skill 已在所有宿主平台完成安装测试。

## 版本与故障排查

修订已发布内容时使用新版本标签，不覆盖已发布版本。创建失败时检查 Actions Release job、contents: write 权限、标签格式和资产上传日志。
