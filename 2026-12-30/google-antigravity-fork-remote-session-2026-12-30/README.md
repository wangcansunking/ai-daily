---
title: "Google Antigravity 能分叉 AI 项目：试新方案还怕改坏原稿吗？"
date: "2026-12-30"
weekday: "星期三"
slug: "google-antigravity-fork-remote-session-2026-12-30"
category: "ai-tools-practice"
description: "从一张山地跑活动页出发，把未提交的修改一起带到新沙箱，做出两版报名页。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261230-evening-google.png"
batch: "evening"
cover_style: "conceptual-3d"
---

# Google Antigravity 能分叉 AI 项目：试新方案还怕改坏原稿吗？

活动页已经能报名了，客户又发来一句话，“能不能再做一版，第一屏只放一张大图？”最怕 AI 听懂了，三分钟后，大图有了，刚调好的报名页也被改没了。

北京时间 12 月 30 日凌晨 4 点 14 分，Google 确认 Antigravity 网页远程会话分叉功能已上线，并演示了怎么操作。

在运行中的沙箱里点一下 **Fork in New Sandbox**，连还没提交的修改也能一起带走。

## 要点速览

- 原会话留在原处，新会话拿到一份在制文件，两个 AI 可以同时干活。
- 在支持地区，用个人账号打开浏览器就能起步，无需先装开发软件或建代码仓库。
- 最值得复制的时刻，是两版都得做的事刚做完、两版意见刚好分开的时候。

![Google 公布网页与桌面四项更新](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-antigravity-g1.jpg)

*图片来源：Google Antigravity，2026-12-29。*

截至下午采集时，这组更新的官方主帖约有 22.3 万次浏览、2,483 个赞；单独的分叉演示约有 1.6 万次浏览，TestingCatalog 等开发工具媒体也作了跟进。

## Antigravity 分叉和另开聊天，哪个能保住刚修好的按钮？

假设你在办一场周末山地跑。海报、报名表和路线图来自三个不同的同事。第一版做完才发现海报写的是发枪时间，表单里填的却是检录时间。

你让 AI 把两个时间分开标，换掉去年的路线图，又修了手机上被底栏挡住的报名按钮。预览终于能给人看了，代码还没正式存进版本库。

这时，负责宣传的同事想让跑者先看到山脊日出的照片。负责接待的人不同意，去年咨询电话里问得最多的就是“几点到、在哪儿集合”，最好一打开就能找到。

两种意见都有道理。另开一段聊天，把第一条需求原样贴进去，新助手拿到的还是当初那份有歧义的材料。即使把后来几轮对话也贴上，它还得找出你最后用了哪张图。

Google 的 Antigravity 可以让 AI 在云端一块单独的工作空间里读写文件，这块空间叫沙箱。在官方演示里，右侧预览显示的是助手写好的网页。

![远程会话与正在编辑的网页预览](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-antigravity-g2.jpg)

*图片来源：Google Antigravity，2026-12-29。*

分叉时，Google 会把做到一半的项目复制过去。新助手可以直接改已经修好的网页，省下的是从一长串对话里还原最终版本的功夫。

## 在 Antigravity 里，从一份能报名的底稿分两路

可以先做一次不接真实订单的练习。准备一张有权使用的照片，把下面的虚构时间和地点换成自己的测试资料。用不到参赛者名单，也不需要任何账号密钥。

1. 打开 [Antigravity 网页版](https://antigravity.google.com/)，登录个人 Google 账号。连过本机的用户可切换到 Remote Conversations。
2. 直接在输入框发起无项目会话。想把照片和说明放在一起反复用，也可以从侧栏 Projects 新建远程项目，再把材料加进去。
3. 把下面这段要求交给助手，等它写出文件，打开预览。

> 做一页周末山地跑报名样稿，保存为 index.html。周六早上七点在北门检录，八点发枪。放上所附照片。点击报名后展示模拟成功提示，不收集个人资料，不发送请求。

先用手机宽度看一遍。假如七点和八点挤在同一行，读起来像活动从七点持续到八点，就先让 AI 把“检录”和“发枪”分别写在时间旁。

这一步值得在分叉前做。两份页面如果带着同一个错各走了一段，等你发现，得解释两遍，还可能收到两种修法。

![回复菜单中的 Fork in New Sandbox 选项](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-antigravity-g4.jpg)

*图片来源：Google Antigravity，2026-12-29。*

1. 趁原沙箱仍在运行，打开网页会话回复下方的分叉菜单，选 **Fork in New Sandbox**。菜单提示会复制产物和未提交的编辑。
2. 先让新会话报出文件名和两个时间。确认拿到的是刚才那版，再给两边分别发任务。想让原稿一字不动，可以留住原会话，只在副本上试大图。

如果两路都要继续改，下面两段话可以分别发给两边。

**给原会话**，“把北门、检录时间和报名按钮放进手机第一屏。照片移到下面。保留发枪时间和现有报名逻辑，只改布局。”

**给新沙箱**，“把日出照片铺满第一屏，标题压在天空的空白处，保留报名入口。详细日程下移，时间、地点、报名逻辑保持原样。”

## Antigravity 分出两版，哪一版更容易找到北门？

先别告诉同事哪一版是自己喜欢的。发两张同样宽度的预览，请一位没来过的跑者回答“周六七点我该走到哪里”，再请另一位找报名入口。

大图版也许让人一眼记住了赛道，却把集合地点推到了第二屏。此时不用推倒重做。可以让新沙箱把“七点，北门检录”加在按钮旁，看看一行字能不能解决问题。

这类比较还有个容易忽略的好处。两版用了同一张照片、同一套时间和同一个表单，同事说“这次好找多了”，你大致知道是哪处改动帮了忙。

它仍然只是一次小范围试读。真想知道哪一版能多收报名，还得让真实访客分别看到两个版本，记录从打开页面到完成报名的比例。

![桌面查看器中的 HTML 文件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-antigravity-g3.jpg)

*图片来源：Google Antigravity，2026-12-29。*

Google 在 12 月 22 日的桌面版更新日志里已经写到增强文件查看器。

装了新版桌面应用的人，可以在侧栏切换 HTML 预览和源文件，找出那行集合信息到底放在哪儿。

这次网页演示补上了更早的一步。还没决定用哪种布局，就能把试验分开做。Google 同时介绍了插件同步，做这张静态活动页可以先不装插件。

## Antigravity 复制在制文件，Codex 和 Claude Code 从哪里起步？

| 工具 | 官方示例从哪里开始 | 适合的活 |
| --- | --- | --- |
| Antigravity 网页分叉 | 正在改的云端文件 | 半成品临时多试一版 |
| Codex Cloud 新任务 | 事先准备好的环境，各有工作文件 | 同一套环境反复跑不同任务 |
| Claude Code 网页入门 | GitHub 仓库，改动推到分支 | 同事按分支审阅代码 |

比如工程师已经把活动网站放进 GitHub，改完还得让同事审查，沿用熟悉的分支流程就很顺。

宣传同事手里只有一张海报，改到一半才冒出第二个想法，Google 这条路更短。

这里比的是三份官方说明演示的起点，单凭这几步还排不出哪家模型写网页更好。

## Antigravity 分开了文件，会不会还写进同一张报名表？

假如后来把测试按钮换成真的，两个页面都往同一张在线表格里写，哪怕文件各存一份，测试记录也可能混进同一个名单。从副本里发出去的邮件，同样不能靠删副本收回来。

选定版本后，把想保留的改动交给一个会话整理，另存最终文件，再接正式表单。分叉不会替你选出赢家，也别指望两个版本的修改自动合到一起。

编辑部未实测，以上练习依据官方演示和文档设计。Google 公布的网页支持地区不含中国大陆，个人免费档有额度限制，工作账号还要看管理员配置和具体功能权限。

下次有人临时要第二版，等共用的错误都修好，再让两条路从那一刻分开。

## 来源

- [Google Antigravity 更新通告](https://x.com/antigravity/status/2138005673271075090)
- [网页分叉演示](https://x.com/antigravity/status/2138005729738993972)
- [桌面文件查看器演示](https://x.com/antigravity/status/2138005702023004354)
- [Google 远程智能体使用说明](https://antigravity.google/docs/remote-agents/)
- [支持地区](https://antigravity.google/docs/faq/)
- [套餐与额度](https://antigravity.google/docs/plans/)
- [Antigravity 版本记录](https://antigravity.google/docs/changelog/)
- [OpenAI 的 Codex Cloud 使用说明](https://help.openai.com/en/articles/20001545-using-codex-cloud)
- [Claude Code 网页快速入门](https://code.claude.com/docs/en/web-quickstart)
- [TestingCatalog 对四项更新的报道](https://www.testingcatalog.com/google-adds-remote-forking-and-plugin-sync-to-antigravity/)
