---
title: "日榜第 15：Pi Web 让终端对话接着聊"
date: "2026-12-27"
weekday: "星期日"
slug: "github-pi-web-2026-12-27"
category: "github-trending"
description: "沿用 Pi 的本地会话，切到浏览器继续写代码、试分支、翻 Git 差异。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261227-noon-pi-web.png"
batch: "noon"
cover_style: "cinematic-scifi"
---

# 日榜第 15：Pi Web 让终端对话接着聊

终端里已经聊了半小时，Pi 知道哪个测试失败、你又否掉了哪种修法。这时候想换到浏览器看文件和改动，不必再把整段对话复制一遍。今天登上 GitHub 全站日榜第 15 的 Pi Web，做的就是接住这段没聊完的工作。

## 要点速览

- `agegr/pi-web` 本轮快照有 9,291 星、1,417 次 fork；全站日榜第 15、TypeScript 日榜第 4，同一项目今日新增 126 星。
- Pi Web 沿用 Pi 的本地设置和会话文件。它不是新模型，也没有另造一个 Pi，更不会把会话自动同步到另一台电脑。
- 本文按 README 和发版说明介绍，编辑部未安装实测。免安装演示是冻结的界面快照，不会调用真实模型。
- 网页默认只监听本机；能访问它的人可以借 Agent 在电脑上执行命令。界面在本地，不代表模型也离线跑。

![Pi Web 仓库首页，星数为页面约数](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-noon-pi-web-repo.png)

*图片来源：GitHub 仓库页。*

## 浏览器接走的是会话，不只是一份聊天记录

Pi 是在终端里用的编程助手。问一两个问题时，终端很顺手：敲完命令就能发问，手不用离开键盘。但对话一长，你可能要一边翻工具调用，一边回忆改了哪些文件，还得找出人和模型在哪条消息上定了方向。

Pi Web 直接读 Pi 已经在用的本地会话文件和配置。浏览器打开某个项目的旧会话后，可以沿着已有上下文再发一轮消息。它还是同一个 Pi 编程助手，不是换了模型，也不只是把历史记录转成一张可滚动的网页。

![项目演示：左边浏览器会话，右边 Pi 终端](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-noon-pi-web-ui.png)

*图片来源：agegr/pi-web 仓库 README。*

| 同一份工作 | Pi 终端 | Pi Web |
| --- | --- | --- |
| 接着问 | 留在已有终端工作流里 | 从浏览器侧栏按项目打开会话 |
| 翻改动 | 在终端看输出，按自己的习惯切到其他工具 | 会话旁就能预览文件、查看 Git 差异 |
| 用扩展 | 保留终端交互 | 支持的扩展可显示网页交互卡片 |

这不是一场两端谁更快的比赛。改动只有几行时，留在终端少切一个窗口；涉及多个文件、需要把一段解释跟具体差异放在一起看时，网页布局更方便。扩展也可以分别提供网页卡片和终端交互，不必假定两个界面的每个动作都一样。

![Pi Web 的 rpiv-todos 网页扩展（extension），显示待办部件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-pi-extension.png)

*图片来源：agegr/pi-web 仓库。*

## 一条旧消息，可以长出两条路

假设 Pi 已经追到某个函数，但你想对照两种修法：只在调用处兜底，或者把默认值放回函数内部。从决定修法之前那条消息出发，`New session` 会另存一份会话文件；`Edit from here` 则在原会话内部开分支。

要把方案 B 单独留下，就另开会话；还在沿着同一个问题排查，开分支就够了。然后到文件面板看 Git 差异，看改动落在哪几个文件，不必只凭助手最后那句总结。

这里分的是对话，不等于自动创建 Git 分支或隔离工作区。要对照两套落盘改动，可以先让助手只给方案，或者自行隔开工作区；别指望开了一个聊天分支，磁盘上的改动也跟着分开。

## 12 月 24 日发版，12 月 27 日上榜

9,291 星和 1,417 次 fork 来自北京时间 06:59:53 的仓库 API 快照，页面上的星数展示是约数。两个日榜的「+126」是同一读数，不能相加；本轮周榜页面没列出该仓库，周新增未取到，不等于零。项目以 TypeScript 为主，采用 MIT 许可证。

本轮最新正式版 v0.25.0 在 12 月 24 日 19:29:45 发布。新桌面版支持登录时启动和检查更新；长会话改善了折叠和跳转；刷新后可找回新会话草稿，登录过期后也可以回到原会话，保留未发送的文字。

12 月 26 日 21:17:32，主分支又收了一次与模型请求头有关的修复，涉及生成标题和测试模型。那是主分支提交，不算进 v0.25.0；今天上榜也不是今天刚发版。

## 第一次试，挑一段没聊完的对话

1. 按 README 准备 Node.js 22.19.0 或更新版本。在与 Pi 共用配置的运行环境里执行 `npx @agegr/pi-web@latest`；若浏览器没自动打开，访问 `http://127.0.0.1:30141`。
2. 在侧栏找到一个熟悉的项目，打开有上下文的旧会话。默认配置目录是 `~/.pi/agent`；终端和网页得能读到同一份本地文件。一个跑在容器里、另一个跑在宿主机上，不会凭空接上。
3. 从旧消息开一条对话分支，请 Pi 提出一个小改动，再打开文件预览和 Git 差异。手头没有测试项目的话，可以先用官方网页演示熟悉布局；那是冻结的界面快照，回复由浏览器模拟，不是真实模型，也不会动本地文件。

编辑部未安装实测，上面的按钮、启动方式和行为来自 README 与发版说明。对已经在用 Pi 的人，最省事的试法是找一个不含敏感信息的小项目，而不是第一次就打开日常工作的大仓库。

最后留意地址里的 `127.0.0.1`：Pi Web 默认只监听本机。README 提醒，能访问这个网页的人，可以通过 Agent 在这台电脑上执行命令；文件面板只列出它知道的项目，也不意味着 Agent 只能读这些目录。先保留默认监听，不用为了换界面就开放端口。

本地运行的是网页界面，模型是否离线取决于你给 Pi 配了什么；配置和记录共享也不等于跨设备同步。Pi Web 的实用之处很具体：同一台电脑，把一段没聊完的编程工作从终端搬到更好翻阅的窗口。

## 来源

- [仓库数据 API](https://api.github.com/repos/agegr/pi-web)
- [GitHub 全站日榜](https://github.com/trending?since=daily)
- [GitHub TypeScript 日榜](https://github.com/trending/typescript?since=daily)
- [GitHub 全站周榜](https://github.com/trending?since=weekly)
- [固定版本 README](https://github.com/agegr/pi-web/blob/7e668475b98810b91d8ef0e86b1136018d30f837/README.md)
- [v0.25.0 正式版](https://github.com/agegr/pi-web/releases/tag/v0.25.0)
- [12 月 26 日主分支提交](https://github.com/agegr/pi-web/commit/7e668475b98810b91d8ef0e86b1136018d30f837)
- [免安装演示与边界](https://agegr.github.io/pi-web/demo/)
- [Pi Web 项目及文档图片许可证（© 2026 agegr，MIT）](https://github.com/agegr/pi-web/blob/7e668475b98810b91d8ef0e86b1136018d30f837/LICENSE)
