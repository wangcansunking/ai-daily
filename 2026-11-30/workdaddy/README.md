---
title: "WorkDaddy 登上 JS 日榜第 7，把 AI 草稿和会话分支留在桌面"
date: "2026-11-30"
weekday: "星期一"
slug: "workdaddy"
category: "github-trending"
description: "用 WorkBuddy 的草稿暂存和分支功能，保留附件与对话上下文。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/11/workdaddy.png"
batch: "noon"
cover_style: "photorealistic-editorial"
---

# WorkDaddy 登上 JS 日榜第 7，把 AI 草稿和会话分支留在桌面

给 AI 写到一半的提示词，突然得先补一张截图。你切去找文件，回来还想把同一段对话变成两套方案。WorkDaddy 的做法是在 WorkBuddy 桌面客户端旁边挂一个小面板，让草稿、快捷短语和会话分支随手可取。11 月 30 日，它在 GitHub Trending 的 JavaScript 日榜排第 7，今日新增 17 星，累计 3,573 星。

## 要点速览

- WorkDaddy 是第三方桌面增强工具，覆盖 WorkBuddy 与 CodeBuddy 的国内和国际 Electron 客户端。
- WorkBuddy 搭配增强页，可以暂存带附件的草稿，也可以从某条回复复制出新会话。
- CodeBuddy 国内版对应 CodeDaddy CN，国际版对应 CodeDaddy。两者面向 Electron 智能体窗口，都没有「增强」页。
- 项目会处理本机登录备份和会话数据。第一次试用，可以选一个无敏感文件的工作区，保持客户端权限确认。

![WorkDaddy 浅色账号管理面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/wd-accounts-light.jpg)

*图片来源：WorkDaddy 仓库 README 账号面板（取图），2026-11-30。*

## 好用的第一步，是把输入框空出来

桌面聊天经常卡在一句话中间。你写了半段部署说明，随后想插一句确认需求，回车之前还得给两条输入挪位置。WorkDaddy 的「暂存提示词」利用 WorkBuddy 自带的待发送队列，把当前输入移进去，并暂停自动发送。项目说明写明，文字、图片、文件和引用都会随草稿保存，队列按会话独立管理。

可以拿一段无敏感信息的示例来体验：先写一条“按现有目录给出发布计划”，附上一个空白样例文档，暂存。清空后的输入框发一条补问，等答复回来，再打开刚才的草稿，补一句明确范围并手动发送。队列里如果已经堆了几条，先看看每条内容属于哪个会话，避免把旧附件带进新任务。

![WorkDaddy 增强页与功能开关](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/wd-pannel-enhance.png)

*图片来源：WorkDaddy 仓库 README 增强页（取图），2026-11-30。*

「快捷短语」适合更短、更稳定的一句话。比如“先给改动计划，等我确认再写文件”，或者“给三种叫法，每种带一句适用场景”。项目文档写的是点击后直接发送，因此待修改的长段文字适合继续留在草稿里。一个用于留住未完成输入，一个用于重复发送确定的指令。

## 同一条回复，可以长出两套方案

会话分支的入口在自然的地方：某条助手回复。设想你正在设计一个报表界面，前半段已把字段、筛选逻辑和导出格式讲清。后半段想试「压成一页」与「拆成明细和概览」两套方案。回到最后一条共享回复开分支，两条路径都能从既有对话继续，不必重新粘贴需求。

README 描述的是把到该条回复为止的聊天内容复制到新会话，原会话保留。编辑部没有安装运行桌面应用。涉及工作区状态的任务，建议先用文本讨论试分支：新会话可以在当前工作区继续聊。写入磁盘的代码仍只有工作区里那一份。要并行改代码，仍应让两条路径各自使用独立的工作目录或 Git worktree。

| 日常操作 | 对应入口 | 适合手上的哪件事 |
| --- | --- | --- |
| 暂存提示词 | WorkBuddy 增强页 | 保留半成品及引用附件 |
| 快捷短语 | WorkBuddy 输入操作栏 | 发出措辞已经定稿的常用指令 |
| 会话分支 | WorkBuddy 某条回复 | 用同一段背景分别讨论两种方案 |

## 四款安装包，先认准自己正在用的客户端

国内 WorkBuddy 选 WorkDaddy，国际 WorkBuddy AI 选 WorkDaddy AI。CodeBuddy CN 对应 CodeDaddy CN，国际 CodeBuddy 对应 CodeDaddy。发布页的资产按客户端和操作系统区分。先启动并登录对应的官方桌面客户端，再查看 Releases 中匹配的一款。不同 profile 有各自的账号备份目录。

![WorkDaddy Token 与积分用量面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/wd-usage.png)

*图片来源：WorkDaddy 仓库 README 用量面板（取图），2026-11-30。*

用量页则适合做日常回顾。项目 README 描述了按天、按账号查看 Token 与积分的功能。对照最近几次长会话，会更容易分清一次消耗集中在连续追问，还是出在反复开始新聊天。截图展示的是项目自己的面板样例，数值随账号和实际任务变化。

## 权限和升级，要留在自己的手上

WorkDaddy 的文档说明，它通过 Electron 的调试接口给运行中的客户端加上界面和功能，因此可用性依赖官方客户端的版本，账号备份和脱敏诊断也各有设置。README 说脱敏错误诊断默认开启，可在「关于」页关闭。遇到团队账号、客户资料或受管端点，先按组织的桌面软件与凭证规则办，并保持「权限弹窗免打扰」关闭。

账号面板还有一个容易误读的地方：切换账号意味着后续操作进入另一套登录上下文。试用前把「切换时自动复制会话」留在关闭状态，只有确定聊天内容适合转移，才在会话面板里手动选中要复制的那一条。这样也能分清工作区里的文件和界面里的聊天记录。

最小体验只需两步：先在 WorkBuddy 增强页打开暂存和分支，再用一段无敏感信息的讨论走完一次草稿回填和一次分支。日常保留原来的客户端启动方式，升级后也可以先跑这两个轻量动作。接口或界面变化影响菜单时，可以直接回到官方入口继续工作。

WorkDaddy 最直接的价值，是让一条写了一半的指令和一段已经聊明白的上下文都能留在手边。

## 来源

- [GitHub Trending JavaScript 日榜](https://github.com/trending/javascript?since=daily)
- [WorkDaddy 项目 README、客户端和增强页说明](https://github.com/babygoton/WorkDaddy)
- [WorkDaddy Releases 和安装资产](https://github.com/babygoton/WorkDaddy/releases)
