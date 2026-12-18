---
title: "perfect-docs 用 5 道关拦住过期文档"
date: "2026-12-18"
weekday: "星期五"
slug: "skill-perfect-docs-mattpocock-2026-12-18"
category: "skill-daily"
description: "从 Sandcastle 的 Docker 教程说起，拆解实验技能如何让软件库文档跟上代码。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261218-perfect-docs.png"
batch: "evening"
cover_style: "concept-3d"
---

# perfect-docs 用 5 道关拦住过期文档

照着教程跑完第 5 步，屏幕上却没出现教程承诺的东西。改版记录显示，Agent 已把改动提交到主分支，文档却写错了终端会显示的内容。

Matt Pocock 的 Sandcastle 就遇到了这件事。

他给软件库文档写的实验技能 perfect-docs，恰好能帮维护者分清哪些错可以交给机器，哪些得亲手跑一遍。

## 要点速览

- perfect-docs 仍是 in-progress 实验版（Beta），11 月 30 日加入仓库，不随稳定插件分发，须单装。顶层 README 没列它，也无单独文档页，随时可能修改或撤下。
- 每种用法各有一份 Quick start，同一个事实只在一处写全。它指导 Agent 改造文档站，不负责一键生成全站。
- 5 项自动检查要由项目自行接入持续集成（CI）。装完不附送脚本，示例通过类型检查也不等于跑过。
- 本文依据源码和作者项目的改版记录，编辑部未安装或实跑该技能。

## 两行终端输出暴露了教程的破绽

12 月 7 日合并的 Sandcastle 改版请求 #1771 里，有一段专门记下了照着文档操作的结果。

照 Docker 快速入门操作后，Agent 已经把改动提交到了主分支。

按改版记录，终端没有流式显示 Agent 的工作，而是输出两行，其中第二行是查看运行日志的 `tail -f` 命令。第 5 步的描述因此改了。

另一处更容易误判。Vercel 示例把超时设为一小时，写成毫秒的算式完全合法，却超过了当时 Hobby 套餐的 45 分钟上限。记录显示，改完再试才通过。

这两个问题都能躲过类型检查。一个得有人盯着屏幕比对实际输出，另一个得带着具体套餐的限制去跑。

![GitHub 上 mattpocock 的 perfect-docs 技能目录及六份专题规则](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-eve-github-skill-dir.png)

*图片来源：mattpocock/skills 仓库。*

早在添加 perfect-docs 的第 1510 号合并请求里，Pocock 把 Sandcastle 文档重写列为首个打算尝试的项目。

后来的改版确实用了这套分区和检查思路。

这份改版说明注明由 AI Agent 撰写。公开记录没有展示安装和调用技能的完整会话，无法把整次改版归功于一条提示词。

## 把三份互相打架的说明删到只剩一份

设想一个请求库把默认重试次数从三次改成两次。维护者改了参数表，忘了改新手教程。半年后，搜索引擎又把用户带到一篇写着三次的故障处理指南。

让 Agent 一次改齐三页，下一次调默认值还得再找一遍。

Pocock 在 SKILL.md 里写的是「A fact lives in exactly one home.」

按这条规则，重试次数的默认值只在接口条目里写全。指南可以说「这里沿用默认值」，把链接落在具体参数上。读者想知道究竟重试几次，点一下就能找到维护者会改的那一处。

![perfect-docs 主文件中的分区表与自动检查规则](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-eve-github-skill-md.png)

*图片来源：mattpocock/skills 仓库。*

| 读者的问题 | 去哪一栏 | 这里写什么 |
| --- | --- | --- |
| 为什么要重试 | Learn | 概念及其来由 |
| 请求失败后怎么退避 | Guides | 这项任务的步骤与取舍 |
| 参数省略后会怎样 | Reference | 公开接口的具体行为 |

这张表前面还缺一个入口。一个库既能在终端用，又能在程序里调用，导航最前面就该分开摆两份 Quick start。只想跑通命令的人不用先挑自己的编程框架。

11 月 30 日晚，北京时间 21 点 27 分，第一版合入。21 点 48 分合入的 #1511 又专门补上了按使用方式拆分入口的要求。

![perfect-docs 快速入门与三类正文的分工及五项自动检查](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-perfect-docs-structure.png)

*图片：Codex 生成的示意图。*

快速入门可以暂时跳过原理，但 Learn 不能靠读者自己补课。假如解释退避要先懂重试，就把重试排在前面。两节都要求读者先看对方，作者便得重新拆解概念。

普通指南反倒可以少写。要是读者学完概念、查过接口就能完成任务，再写一篇按步骤重复两遍的文章，只会多出一份要维护的文档。

## 旧链接最怕一个井号

有些文档改版，页面还在，过去收藏的链接却再也跳不到对应小节。原因就藏在网址的井号后面。

浏览器请求页面时不会把井号后面的内容发给服务器。单靠服务器重定向救不了改名的标题。

附件 links.md 要求把已发布的页面和标题锚点一起存进仓库，每次构建再生成一份比差异。

换页面就留重定向，改标题就在新标题上保留旧锚点的别名。哪怕当年的问答帖没人再编辑，那条指向某个参数的链接也还有用。

装好技能不会自动得到检查脚本。算上旧地址这条，项目要自己在 CI 里加五项检查，违反规则就中止构建。

- 用当前源码编译或类型检查示例。为了好读而折叠起来的导入和初始化代码也得算上。
- 从公开导出找缺失的参考条目，再从条目反查已经删除或改名的导出。
- 检查概念课和任务指南每次提到公开接口时有没有链接，参考条目也要能回到概念课。
- 检查站内链接能否打开，井号后面的标题是否存在。
- 对照新旧网址清单，为消失的地址保留去路。

## 给 Agent 一个小任务

在 TypeScript 讲师 Matt Pocock 的 skills 仓库里，主文件旁还有六份专题规则。

Agent 遇到代码示例再读 examples.md，碰到站点迁移再读 links.md。

截至北京时间 12 月 18 日 13:27，mattpocock/skills 整个仓库有 351,110 星、29,768 次 fork。

GitHub 没给这个技能单独计星。

![实验目录的 Beta 提示与单装命令](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-eve-github-in-progress.png)

*图片来源：mattpocock/skills 仓库。*

in-progress 实验目录的 README 明说，Beta 技能不随稳定插件分发，不列入顶层 README，也没有单独的文档页，随时可能更改或撤下。

在项目目录下可以用这条命令单独安装。

`npx skills@latest add mattpocock/skills --skill=perfect-docs`

装好后，在支持技能的编程助手里点名 perfect-docs，给出项目目录和改动范围。编辑部未安装或实跑该技能，下面是编辑示例。

> 用 perfect-docs 阅读这个仓库的公开导出和 docs 目录。只处理重试参数，找出默认值写了几遍，保留一处完整定义，把另外几处改成链接。列出需要继续保留的旧锚点，先给我看差异。

维护多套接入方式、经常改接口的团队，值得先拿一个模块试。只有一页说明的小脚本，光是维护网址清单的工夫可能就超过了直接改文档。

至于教程里预告的终端输出，发布前还是得有人把终端打开。

## 来源

- [Matt Pocock](https://github.com/mattpocock)
- [技能仓库](https://github.com/mattpocock/skills)
- [技能目录与附件](https://github.com/mattpocock/skills/tree/main/skills/in-progress/perfect-docs)
- [SKILL.md 原文](https://github.com/mattpocock/skills/blob/main/skills/in-progress/perfect-docs/SKILL.md)
- [实验版安装说明](https://github.com/mattpocock/skills/blob/main/skills/in-progress/README.md)
- [初版 PR #1510](https://github.com/mattpocock/skills/pull/1510)
- [入口调整 PR #1511](https://github.com/mattpocock/skills/pull/1511)
- [Sandcastle 改版与实跑记录](https://github.com/mattpocock/sandcastle/pull/1771)
