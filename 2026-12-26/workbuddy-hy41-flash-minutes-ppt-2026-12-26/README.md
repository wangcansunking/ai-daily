---
title: "WorkBuddy 手选混元：纪要变 4 页 PPT"
date: "2026-12-26"
weekday: "星期六"
slug: "workbuddy-hy41-flash-minutes-ppt-2026-12-26"
category: "ai-tools-practice"
description: "只给腾讯 WorkBuddy 一份脱敏纪要，手选混元模型，把结论、行动项和未决问题放进可编辑的 PPT。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261226-noon-workbuddy.png"
batch: "noon"
cover_style: "cinematic-scifi"
---

# WorkBuddy 手选混元：纪要变 4 页 PPT

会议纪要有三屏，老板只留三分钟听汇报。把纪要丢给聊天机器人，通常还要把回答搬进幻灯片；在腾讯的桌面工作台 WorkBuddy 里，可以直接要一个新的 PPT 文件。

12 月 24 日，腾讯确认自家的 Hy4.1 flash 已经接入这个工作台。

## 要点速览

- 这次新增的是内置模型 **Hy4.1 flash**，不是 WorkBuddy 第一次会做 PPT。桌面端新建任务后，可以在模型选择器里手动点名。
- 从一份虚构或脱敏纪要开始，单独建个文件夹，让它生成 **4 页以内**的 `.pptx`。原文没说是谁负责、哪天交付，就留「待确认」。
- 下面按官方文档编排，编辑部**没有实测**；官方图片展示的是界面和其他案例，不是本例产物。「本地目录」也不代表纯本地推理。
- 腾讯称该模型在 WorkBuddy 内限免至 **2027 年 1 月 31 日**。这不是不限量，也不等于平台其他操作或 API 免费。

## 第一步：别把整个项目交给桌面助手

从 WorkBuddy 官网下载桌面端，登录后新建任务。用「选择分组」指向练习文件夹，把 `会议纪要.txt` 拖入输入框，或者用上传按钮添加。

这个文件夹里只放这一份材料，先不连邮件、网盘或公司的共享目录。

![WorkBuddy 创建任务时的选择分组菜单与本地文件夹入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-workbuddy-select-group.png)

*图片来源：WorkBuddy 官方文档。*

不必拿真会纪要试。写三行就够：团队已同意先试新版欢迎页；小林周五交第一稿；是否对全部用户开放留待下次讨论。第三行刻意不给负责人或日期，正好能看出生成的幻灯片有没有把讨论写成决定。

选择本地目录让你更容易说清「这回只用哪个材料」，不代表软件只能接触这一个目录，更不是离线推理保证。真实客户资料、人事信息和未公开数字不要放进练习文件。

## 第二步：手选模型，让「讨论过」和「已经定了」分开

打开输入框的模型选择器，选内置 **Hy4.1 flash**，不要留在自动模式。官方模型文档已列出它，但企业管理员禁用的模型可能被隐藏或置灰。找不到时可请管理员确认，不要换个模型之后还把它当成这次的新模型体验。

![WorkBuddy 模型选择面板的官方示意，截图未显示 Hy4.1 flash](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-workbuddy-model-mode.png)

*图片来源：WorkBuddy 官方文档。*

这张旧界面图只说明选择器在哪里，不展示 Hy4.1 flash，也不说明目前还剩多少积分。腾讯发布稿的时间是北京时间 12 月 24 日；公开稿件和文档的时间不等于每个人客户端收到更新的精确时刻。

不用写一段夸张的角色设定，直接交代听众、页数和产物。下面这段可以整段复制：

> 只用附上的《会议纪要》，给没参加会议的同事做一份 4 页以内的内部同步 PPT。第一页讲已经定下的事，接着列行动项、负责人和截止时间，最后列未决问题。没写的人名、日期和结论标「待确认」，不要补写。保存为一个新的 `.pptx`，不要修改原纪要。

不用单独给封面留一页：在三分钟汇报里，「谁负责」比精美的开场更有用。三页能交代清楚，就不必凑到四页。

如果确实有第四页，留给需要听众当场拍板的事。比如「是否全量开放」可以单列成一页，把纪要没决定的事留给会上讨论，别让模型替大家选好答案。

| 页面 | 该放的内容 | 用练习纪要举例 |
| --- | --- | --- |
| 结论 | 会议明确同意的事 | 先试新版欢迎页 |
| 行动项 | 动作、负责人、截止时间 | 小林周五交第一稿 |
| 未决问题 | 尚无决定或责任人的事 | 是否全量开放；负责人待确认 |

![WorkBuddy 文档里的市场部季度汇报幻灯片示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-workbuddy-ppt-example.png)

*图片来源：WorkBuddy 官方文档。*

官方文档这张图是市场部季度汇报示例，不是这份纪要的生成结果。想要同事下午就能接着改，优先要求用可编辑的文本和简单版式，少用塞满小字的整页海报。

## 第三步：去「产物」打开文件，改错的那一页

任务完成后，从右侧「产物」打开 `.pptx` 预览。聊天里出现四页大纲，不代表已经交付幻灯片。如果没看到文件，就明确让它把现有大纲保存为新的 `.pptx`，不要覆盖原素材。

![WorkBuddy 官方结果区示意，右侧汇集任务生成的文件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-workbuddy-results.png)

*图片来源：WorkBuddy 官方文档。*

先翻行动项，再回到纪要看名字和时间。尤其注意，「周五交第一稿」不能变成「周五全量上线」。如果第三页多了个凭空出现的负责人，就要求「第 3 页把该项改回待确认，其余页保留」，改完再打开文件。

排版可以在 PowerPoint 或兼容应用里收尾。用 WorkBuddy 预览方便找内容，换到真正演示的应用，才能看现场会不会换字体、挤出一行或把图表压到页脚。它能做初稿，不替你决定哪句话可以在会上承诺。

如果你后面要复用这套流程，把提示词存成模板就行，不必把练习纪要跟着带过去。每次换上新素材，再从听众需要做的决定倒推页数。给团队同步和给主管请示，用同一份纪要也可以拆出两套不同的页。

## 手选一次，什么时候更划算？

跟在聊天窗口拿提纲再手工排版相比，桌面工作台的好处是素材、生成文件和修订上下文集中在一个任务里。材料已经想清楚、又有固定公司模板时，手填几张幻灯片可能更省力。手选模型则适合有意把同一份素材交给两种模型试一遍时，避免把自动选择的结果混进比较。

腾讯称相较上一代，新模型加强了幻灯片等办公文档的编辑。这不是本例的实测结论，编辑部也没有跑过这份纪要。限免只针对官方所说的 WorkBuddy 内模型体验，实际可用额度看客户端。

一份脱敏纪要就够开始：带走可编辑的 PPT，把会上没定下来的事留成「待确认」。

## 来源

- [腾讯公告（腾讯云开发者社区转录）](https://developer.cloud.tencent.com/article/2820650)、[混元官方模型卡](https://github.com/Tencent-Hunyuan/Hy4.1-flash/blob/8ab6f5e62d8311290ccc467c8e1bdd13dc4a1ce3/README.md)
- [WorkBuddy 官网](https://www.workbuddy.cn/)、[创建任务](https://www.workbuddy.cn/docs/workbuddy/Create-Task)、[模型配置](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model)
- [文档生成与编辑](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Practice-Cases/Practice-Two)、[结果查看](https://www.workbuddy.cn/docs/workbuddy/Results)
