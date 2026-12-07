---
title: "Grok Build 打通 5 个入口，两个人接力改一个 PR"
date: "2026-12-07"
weekday: "星期一"
slug: "grok-build-shared-agent"
category: "ai-tools-practice"
description: "用一次 Slack 到 GitHub 的小修，试跑 Grok Build 的多人云端 Agent 接力。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/grok-build-shared-agent.png"
batch: "evening"
cover_style: "photorealistic-editorial"
---

# Grok Build 打通 5 个入口，两个人接力改一个 PR

线上反馈说，点两次“导出”就会生成两份文件。前端同事在 Slack 里叫来 Grok Build，后端同事看到进度，在同一条线程补上关键约束：只动按钮状态，别改公共接口。12 月 7 日，原来的 Cursor 把这套多人接力带到五个工作入口，改动做到一半也能有人接手。

## 要点速览

- **一个任务，五个入口**：Slack、Microsoft Teams、Linear、GitHub 和 Jira 都能用 `@Build` 启动共享云端 Agent。
- **接手靠两项权限**：同属一个 Grok Build 团队，并且本人能访问目标仓库，才可以查看或继续指挥。
- **运行环境归团队，操作归当前成员**：应用权限、提交归属和用量跟随当时发指令的人。
- **第一单从小修开始**：点名仓库，把新约束留在原线程，最后打开 PR 看改动和测试结果。

## 从一条 Slack 消息开始

这里用“导出按钮被连点”做一个可照抄的例子。两位开发者先连好 Slack 与 Grok Build，确认能访问同一个仓库。团队管理员在 Cloud Agents 设置的 Team Followups 里确认已开启共享追问。

打开一个内部频道，建议把仓库名和目标分支写进第一句。Slack 集成会参考近期活动、路由规则和默认设置选仓库。消息里直接点名，能避开“昨天在修后台，今天一开工又跑回后台”的乌龙。

> @Build repo=acme/web-app branch=main 调查导出按钮被连点时是否会重复提交。先在线程里说清触发条件和拟改文件，等我回复后再改。

这条消息只交给 Agent 一项调查工作，也让队友有机会在动代码前补背景。如果源线程里已经有复现步骤，就把命令发在那条线程里。官方文档演示了从 Slack 跳到 Agents Window 的入口，适合展开看较长的执行过程。

![在 Slack 中打开 Agents Window](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/open-agent.png)

*图片来源：SpaceXSI Docs 的 Slack 集成页面，2026-11-27。*

## 第 2 个人进场，别另起一单

Agent 回报进度后，让负责接口的同事在原线程接一句，把修改范围说清楚。下面这条适合放在第一轮调查有结论后发送。

> @Build 补一条约束：保持导出接口不变。请求进行时禁用按钮，成功或失败后都恢复。加一个连点只触发一次请求的测试，再开 PR。

如果管理员把 Slack 回复模式设成 **Mentions only**，普通跟帖不会变成新指令。要让这条补充进 Agent 的上下文，就显式提及 `@Build`。如果它正在等批准，由收到私下审批提示的同事按提示处理。需要补业务背景时，再回原线程回复。

多人一起指挥时，一条消息最好只改一个决定。比如产品同事补“失败后可以重试”，开发者再补“测试覆盖恢复按钮”。把要求压进同一段历史，后来接手的人能看见为什么要改，也能接着追问。

![Slack 里云端 Agent 消息的操作菜单（Context Menu）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/context-menu.png)

*图片来源：SpaceXSI Docs 的 Slack 集成页面，2026-11-27。*

## 谁发指令，谁带着权限进场

共享入口启动的云端 Agent 用团队持有的服务账号运行。个人文件、密钥和技能不会自动装到那台虚拟机里。如果测试依赖你电脑里的私有配置，先把依赖按团队或环境配置接好，再发任务。

与此同时，官方更新说明，执行具体工作时会使用当前指挥者的授权。提交和 PR 归到该成员，用量也记在该成员名下。可以把任务交给另一位同事继续做，交接时要把仓库访问和剩下的工作一并说清楚。

| 线程里的情况 | 可以接着做的动作 |
| --- | --- |
| 队友只补了一条日志 | 让有仓库权限的成员在原线程明确下一步 |
| 换人后出现授权请求 | 由当前指挥者处理发给自己的审批 |
| 测试找不到个人配置 | 把依赖接入团队环境，或改用团队能运行的测试 |
| 想切到另一个仓库 | 启动消息出现 Switch repository 时，可切换并启动新任务 |

个人自托管机器、个人环境以及把云端 Agent 限定为个人使用的团队，官方说明会回退到个人账号。定时 Automation 和 API 服务账号也有各自配置的团队凭据与 MCP 连接。这里的接力流程走的是共享入口。

## 聊天里补完背景，去 GitHub 收尾

Agent 开出 PR 后，从线程里的链接跳到 GitHub。对照最初那条导出反馈和队友补的约束，先读按钮状态变化，再读测试。还有修改就回原线程补一句具体要求，比如“失败后恢复按钮的路径也加进测试”，让下一轮沿着原任务继续跑。

![从 Slack 打开 GitHub PR 的入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/view-pr.png)

*图片来源：SpaceXSI Docs 的 Slack 集成页面，2026-11-27。*

这套玩法最适合两个领域碰头的窄任务。生产同事有日志，前端同事能指到按钮，后端同事知道哪条接口不能动。过去，这些信息可能散在工单、私聊和 PR 评论里。现在可以把关键决定留在同一条运行中的线程，再用 PR 承接代码讨论。

团队如果已经在 Slack 或工单里用过 `@Cursor`，先改常用模板里的提及名。旧截图仍可能出现 Cursor 字样，实际操作按 12 月 7 日的 `@Build` 入口。日常从工单开始的团队也可以先在 Linear 或 Jira 用同样的分工试一单，各入口的界面以自己的集成为准。

首次试跑还可以约定一个简单的分工：发起人负责复现和最终合并，接手人只补自己知道的业务边界。任务横跨多个仓库时，先把工作拆成各自能独立提交的改动，再把 PR 链回同一个工单。

一句话带走：挑一个两个人才能说清的小改动，让讨论留在一条线程，让代码和测试落在一个 PR。

## 来源

- [Cursor 官方 12 月 7 日更新：共享入口、团队账号与成员归属](https://prod.cursor.com/changelog/multiplayer-slack)
- [SpaceXSI Docs：Slack 集成、路由规则和回复模式](https://docs.grok.com/build/agents-window/integrations/slack)
- [Grok 社区官方公告：12 月 7 日切换到 @Build](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)
