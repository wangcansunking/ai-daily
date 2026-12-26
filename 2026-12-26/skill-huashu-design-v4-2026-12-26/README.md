---
title: "花叔 Design v4 做 PPT，右键就能改图表数据"
date: "2026-12-26"
weekday: "星期六"
slug: "skill-huashu-design-v4-2026-12-26"
category: "skill-daily"
description: "花叔 Design v4 把图表数据留在 PPTX 里。交给同事月月更新的汇报，第一句需求就该说清谁来改。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261226-huashu.png"
batch: "evening"
cover_style: "minimal-still-life"
---

# 花叔 Design v4 做 PPT，右键就能改图表数据

明早要讲的汇报，今晚又来了最后一版销售数字。打开 AI 做好的 PPT，右键点柱状图，菜单里只有「更换图片」。这时候，能改标题、能挪图例都帮不上忙。

## 要点速览

- 花叔 Design v4 新增直接写原生 PPTX 的路线，图表能改数据。旧版就能转出部分可编辑对象，但从 HTML 转过去的图表仍是图片。
- 12 月 25 日发布的 v4.1.0 把取图提前到排版前。作者用两版各跑一次网页题，取图从 6 张变成 20 张，App 题没看出新版更强。
- 发布说明只确认在 Claude Code 实跑过，编辑部未安装实测。取图可能要联网，初稿也会慢些。
- 12 月 26 日 13:25，项目在 GitHub 累计 32,847 星、3,386 个 fork，统计覆盖整个仓库，不能折算成单项技能的安装量或用户数。

## 谁会在下个月打开这份文件

假设你给连锁店做月报。每个月要换各店的数字，季度结束还要把三个月放在一起比。负责更新的同事只用 WPS，手里既没有生成网页的代码，也没有当初那段 AI 对话。

花叔（alchaincyf）给这类需求选了一个省事的默认值。在他的设计技能 huashu-design 里，只说「做个 PPT」，助手就该直接写原生 PPTX。你甚至不用记住文件格式的名字。

用这条路线做出来的原生图表，可以右键编辑数据。门店改名，能在数据表里改标签；公司换了版式，可以改母版；台上讲的人还有演讲者备注可读。

| 接下来要做的事 | 手册推荐的做法 | 交接时的区别 |
| --- | --- | --- |
| 同事每月换数字 | 直接写 PPTX | 原生图表保留数据 |
| 现场演示、发链接 | 做 HTML 幻灯片 | 网页放动效，另交 PDF |
| 现成网页要套客户模板 | 从 HTML 转成 PPTX | 部分对象能改，图表仍是图 |

旧版已有把网页转换成可编辑幻灯片的办法。12 月 25 日早上发布的 v4.0.0 多走了一条路，用 Python 直接把图表写进文件。原稿里贴进去的照片，当然不会随之变成能拆开改的零件。

![GitHub 上花叔 Design v4.1.0 的仓库目录及配套文件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/evening/20261226-evening-github-dir.png)

*图片来源：花叔 Design 仓库，2026-12-25。*

## 为什么要把设计搬进终端

花叔在项目自述里说，他用过 Claude Design，还是愿意留在终端里，和原来那个 AI 助手接着聊设计。

区别在改稿的动作上。用 Claude Design，可以在网页画布上点选、拖动。用花叔这套技能，可以把素材放在项目目录里，告诉助手「沿用上次的门店照片，把这页改成同店销售对比」，拿回文件。

如果你很清楚某张图要往左移多少，鼠标拖一下就好。要是手里有一摞表格、一份旧模板，还要反复换数字，把它们和操作说明放在一处就很方便。

北京时间 12 月 26 日 13:25，GitHub 上的 32,847 星和 3,386 个 fork 属于整个仓库，里面还有样张、脚本和分门别类的制作手册。

这些数字说不出有多少人装过这项技能。想自己试，按作者 README，在终端运行下面这条命令。

`npx skills add alchaincyf/huashu-design`

命令跟随上游最新版本，不锁定 v4.1.0。旧版安装工具可能只复制主文件。安装目录里还应有 references、assets、scripts 和 demos 四个子目录，缺了就升级安装工具再装。

## 做六页初稿，先挑最难的那页

在 Claude Code 里说「做个 PPT」「做原型」或「做个 HTML 页面」都能触发。拿门店月报举例，可以把第一句话写得具体些。

> 用这个目录里的月报表、门店照片和公司模板做 8 页 PPT。交给区域经理在 WPS 里接着改。请用原生图表，先给我看封面和各店销售对比页。

手册对新设计的要求是「三个不同的想法，不是三套皮」。做幻灯片，每个方向先出两页，挑版式差得最远的两页。三个方向加起来，正好六页。

![花叔 Design 的 SKILL.md 文件与设计分工](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/evening/20261226-evening-skill.png)

*图片来源：花叔 Design 仓库，2026-12-25。*

有个容易误会的细节。即使最后要交 PPTX，这六页也先用 HTML 画，只允许用原生幻灯片能实现的效果。你选的是整套稿子的样子，等选定了，助手才把余下的内容做完。

这时最值得花时间的是那张数据页。把销售额从高到低排，经理一眼就能找到头部门店。换成每家店本月和上月并排，先跳出来的可能是一家体量小、掉得快的店。

两种排法会把会上第一个问题引到不同地方。只给封面换三种颜色，发现不了这种分歧。要是今天只改一个错字，按手册也不用再出三个方向。

## 用手擦开一片星云

同日上午，花叔又发了 v4.1.0 正式版。上一版重写手册，给轻量模型备好样张，让强模型放手设计，却把初稿取图这一步削弱了。新版把这条要求写进了初稿检查。

「先列图单，先取图，后排版。」

三个方向的主图都得先拿到手，打开看过才能动笔。用户明确不要图，或做的是文档站、代码工具这类题材，才可以说明理由后跳过。

发布页展示了一个韦伯望远镜介绍网站。读者能用手「擦开」画面，露出背后的星云。照片本身就是操作对象。先排一屏标题和卡片，最后再留个方框塞照片，很难想到这样讲望远镜。

![花叔发布的韦伯望远镜 Webb 网页案例及擦开画面演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/evening/20261226-evening-webb.png)

*图片来源：花叔 Design 发布页，2026-12-25。*

据作者记录，在 Claude Code 里用 Opus 5.6 做同一道网页题，两边都能生图。旧版取了 6 张，新版取了 20 张。每版只跑一次，换成 App 题，作者也没看出新版更强。

发布说明只确认在 Claude Code 实跑过，编辑部未安装实测。先拿图会拖长初稿时间，环境不能生图时，助手可能联网找开放许可照片，或者请你提供素材。

这套技能适合做演示、落地页和可点的原型。要让店长登录系统、从后台拉取每天的销售数据，还得另外开发。

下次让 AI 做月报，记得告诉它下个月谁要打开文件、改哪张图里的哪个数。

## 来源

- [花叔 Design v4.1.0 安装说明与项目起源](https://github.com/alchaincyf/huashu-design/blob/v4.1.0/README.md)
- [SKILL.md 原文](https://github.com/alchaincyf/huashu-design/blob/v4.1.0/SKILL.md)及[幻灯片制作手册](https://github.com/alchaincyf/huashu-design/blob/v4.1.0/references/modules/deck.md)
- [v4.0.0 发布说明](https://github.com/alchaincyf/huashu-design/releases/tag/v4.0.0)与[v4.1.0 案例及试跑记录](https://github.com/alchaincyf/huashu-design/releases/tag/v4.1.0)
- [花叔 Design 项目仓库](https://github.com/alchaincyf/huashu-design)
