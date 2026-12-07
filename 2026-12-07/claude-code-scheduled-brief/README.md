---
title: "Claude Code 的 3 种定时任务，让变更简报 9 点开工"
date: "2026-12-07"
weekday: "星期一"
slug: "claude-code-scheduled-brief"
category: "ai-tools-practice"
description: "用一份变更简报比较 Claude Code 云任务、Desktop 本地任务和终端循环。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/claude-code-scheduled-brief.png"
batch: "noon"
cover_style: "editorial-still-life"
---

# Claude Code 的 3 种定时任务，让变更简报 9 点开工

每天打开电脑，先花十分钟翻昨晚合并了什么，这份活可以交给 Claude Code。它有三套调度：笔记本合上了还会跑的云任务、能读本地文件的桌面任务，以及陪着当前终端会话反复问的 `/loop`。用同一份变更简报，就能弄清三套入口该怎么选。

## 要点速览

- **每天开工前收到简报**：用云任务绑定一个 GitHub 仓库，定时把结果留在运行会话。
- **素材只在电脑里**：选 Desktop 本地任务，给它一个明确的工作目录。
- **发布窗口盯几轮**：用 `/loop` 追问已有会话，结束后取消。
- **第一份任务只做阅读与摘要**：提示里带时间、分支和输出格式，降低每次运行的差异。

![云任务的定时、API、GitHub 三种触发方式](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/claude-triggers.png)

*图片来源：DataCamp 的 Claude Code 云任务触发图，2026-06-17。*

## 同一份简报，放在三种运行环境里

三个入口的差别，首先是谁替你守着时钟。云任务保存提示、仓库和可选连接器，触发时新开云端会话。Desktop 由你的电脑在指定时间新开会话。终端 `/loop` 把后续提示投进当前会话，继续利用此前讨论过的背景。

| 入口 | 从哪里取材料 | 什么时候还能跑 |
| --- | --- | --- |
| 云端 Scheduled | 任务选定的仓库与连接器 | 个人电脑关机后仍可运行 |
| Desktop 本地任务 | 选定的本地工作目录 | 应用打开、机器醒着时触发 |
| 终端 `/loop` | 当前会话已有上下文与工具 | 会话可接收任务时继续 |

先想清楚材料所在的位置。有仓库的正式主分支，就可以用云端日程。只有本地未提交笔记或日志，就交给桌面。已经在终端里跟 Claude 聊过一次发布，隔十分钟再确认状态，用循环反而省去重新解释。

## 用云任务做一份九点开工简报

打开 Claude Code 网页的 Scheduled tasks 页面，点新建，选一个 GitHub 仓库和运行环境。触发类型选 Schedule，设工作日早上 9 点，留意页面显示的时区。老版界面和演示图仍称它为 Routines。也可以在已登录 Claude 订阅账号的 CLI 里输入 `/schedule`，按提示填任务和仓库。

![Claude Code CLI 收集定时任务参数](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/claude-cli.png)

*图片来源：DataCamp 的 Claude Code 实操，2026-06-17。*

第一版只选一个仓库，连接器留空。下面的提示可以直接粘贴，把分支、时区和目录换成自己的。默认分支上可见的提交适合做一份短摘要。想按合并时间统计时，可改用 GitHub 的已合并 PR 记录，等团队确认了输出，再考虑其他数据源。

> 用 Asia/Shanghai 时区，梳理 main 可达且提交者时间在运行前 24 小时内的提交。最多写 5 条，每条带提交短哈希、受影响目录和一句用户可感知的变化。将配置或文档改动单列。若仓库里没有新提交，输出「过去 24 小时无变更」。结果留在当前会话。不写文件、不推送、不发消息。

创建后，用页面的 **Run now** 跑一遍。举例说，如果输出只有「改进体验」，就把提示补成「写出变动的参数名或界面入口」。如果历史里缺前一天的提交，先查看当前环境能读到的 Git 历史，再决定是否需要补齐数据。

习惯填 cron 的读者，先看输入框有没有 `CRON_TZ`。官方文档说明，只有五个字段时按 UTC 填。北京时间工作日 9 点相当于 UTC 工作日 1 点，可以填 `0 1 * * 1-5`。

![Claude Code 云任务详情和计划](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/claude-detail.png)

*图片来源：DataCamp 的 Claude Code 云任务详情，2026-06-17。*

云任务每次运行会重新克隆所选仓库。本地分支上尚未推送的改动、终端里临时导出的变量，都不会自动跟过去。云端 Claude Code 的这一能力仍处研究预览，团队账号还可能受组织开关与权限约束。

## 本地文件留给 Desktop，临时追问交给循环

在 Desktop 的 Code 页进入 **Scheduled** 并新建，按界面选 **Only on this computer** 或 **Local**，再选目录。可以每天读本地的构建日志，限定只取最近一次完整记录，输出「失败命令、首条报错、关联文件」三行。

有个细节容易误解：睡眠错过触发后，Desktop 醒来可能补跑。官方说明，它会回看最近七天，只补最近一次。用时间敏感的提示时，写上「如果此刻已晚于 18 点，说明错过的时段便结束」，避免早晨简报深夜才出现。

终端循环适合短跑。比如已经在会话里给过发布记录路径，可以输入 `/loop 10m 读取刚才的发布状态文件，只在状态变化时汇报；完成后提醒我取消循环`。会话空闲后任务才有机会运行。完成后让 Claude 列出并取消这条任务。

![Claude Code 云任务运行历史](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/claude-history.png)

*图片来源：DataCamp 的 Claude Code 运行历史，2026-06-17。*

## 把第二天的结果也留得清楚

正式开跑前，给任务一个能一眼读懂的名字，比如 `main-morning-brief`。云端历史可以点进每轮会话，回看输出和触发来源。能靠提交哈希定位到改动的摘要，第二天还能接着用；纯概括就会越积越难查。

结果重复时，先想时间窗。工作日每天跑 24 小时只覆盖日常变更，周一容易漏掉周末较早的提交。周一可以设更长窗口，或改成从团队打过的上次发布标签开始。这个边界写在提示里，比让模型猜「最近」具体有多久更稳。

让云端守日历、Desktop 读本地材料、终端循环陪你处理眼前的发布，Claude Code 的三种调度各能省下一段重复劳动。

## 来源

- [Claude Code 云任务文档](https://code.claude.com/docs/en/routines)
- [Claude Code Desktop 本地调度](https://code.claude.com/docs/en/desktop-scheduled-tasks)
- [Claude Code 会话调度与 /loop](https://code.claude.com/docs/en/scheduled-tasks)
- [Anthropic 的 Routines 发布说明](https://claude.com/resources/articles/introducing-routines-in-claude-code)
- [DataCamp 实操与界面截图](https://www.datacamp.com/tutorial/claude-code-routines)
