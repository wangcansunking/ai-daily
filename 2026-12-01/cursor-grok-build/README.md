---
title: "Cursor 改名 Grok Build，重写的窗口切会话快 10 倍？"
date: "2026-12-01"
weekday: "星期二"
slug: "cursor-grok-build"
category: "big-tech-models"
description: "Cursor 并入 Grok Build。桌面端重写 Agent 窗口，终端版接入第三方模型，团队提及入口 12 月 7 日切换。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/cursor-grok-build.png"
batch: "evening"
cover_style: "editorial-still-life"
---

# Cursor 改名 Grok Build，重写的窗口切会话快 10 倍？

切一个长会话，旧版 Cursor 可能要等几秒。北京时间 12 月 1 日凌晨，Cursor 官方论坛宣布桌面客户端并入 Grok Build，重写的 Agent 窗口开放测试，官方演示称切换 Agent 快 10 倍。终端版也接上了 Cursor 的执行框架，能在同一个终端里换用不同厂商的模型。

## 要点速览

- 原 Cursor 桌面客户端改名 Grok Build，原有编辑器、Agent 会话和第三方模型仍可按原方式使用。
- 新 Agents Window 开放测试，官方演示把切换 Agent 和画面渲染分开计时，分别宣称快 10 倍和 3 倍。
- Grok Build 终端版接入 Cursor 的 Agent 执行框架，支持 Anthropic、Google 和开放模型。
- 12 月 7 日起，Slack、GitHub、Linear、Jira 等里的 `@Cursor` 改为 `@Build`。

![Grok Build 终端与桌面客户端同屏](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/grok-build-desktop-terminal.jpg)

*图片来源：Cursor 官方论坛发布演示 00:55，公告标注 2026-11-30。*

## 编辑器照常用，新窗口单独重写

这次变化发生在 SpaceX 完成收购 Cursor 之后。Grok 的发布文把收购完成时间写在 8 月，并把原 Cursor 桌面客户端、Grok Build 终端界面归到同一个产品名下。开发者可以继续打开原来的编辑器和会话，想试新窗口的用户则有一个公开测试入口。

Agents Window 是集中浏览和操作 Agent 会话的界面。按照发布文，团队把耗时的工作挪到独立的工作线程，让渲染进程能优先响应点击和切换。同时，这个窗口摆脱了对编辑器内部 VS Code 架构的依赖。网页端也换上同一套基础，承载云端 Agent 和 Projects。

![官方演示对比 Agent 切换和渲染速度](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/grok-build-performance.jpg)

*图片来源：Cursor 官方论坛发布演示 01:39，公告标注 2026-11-30。*

| 官方演示项目 | 宣称速度变化 | 读者会在哪儿遇到 |
| --- | --- | --- |
| 切换 Agent | 快 10 倍 | 从一条长讨论跳到另一条任务 |
| 画面渲染 | 快 3 倍 | 窗口绘制和界面响应 |

两项数字都来自厂商演示，发布文没有列出测试机器、会话长度和样本数量。它们描述的是界面操作，对写代码所需的模型推理时间也没有给出测量。实际工作中，如果总在几个长会话之间找代码改动，频繁切换时的小停顿比单次跑分更值得感受。

这个架构选择还有一层实际含义。代码编辑器擅长的是在一个文件里快速定位和动手改，Agent 窗口面对的却是一堆不断更新的对话、命令输出和改动记录。把这两种界面各自优化，长任务堆起来时，开发者才有机会像切工单一样切会话。

## 项目里的人和 Agent 共用一份背景

Projects 的变化更容易在团队里看出来。以前，产品经理把背景贴给开发者，开发者再把同一段贴进自己的会话。一旦需求改了，两段历史就各走各的。新版 Projects 提供一个多人共享空间，团队和各自的 Agent 可以围绕同一批计划、资料和任务推进。

![Grok Build 共享项目中的任务状态列表](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/grok-build-project.jpg)

*图片来源：Cursor 官方论坛发布演示 01:51，公告标注 2026-11-30。*

拿改造设置页做例子。产品经理可以把确认过的文案和边界条件留在项目里，设计师补上页面状态，工程师再分头做组件调整和回归测试。共享上下文首先省下的是反复转述。谁改组件、谁改调用方、谁合并，仍要在任务里讲清，特别是两个 Agent 可能碰到同一个文件时。

官方说，团队重写 Agents Window 时就在一个共享 Project 中协作，原以月计的工作几周内完成。这个案例属于团队自述，公告没有拆分范围和投入。第一次试用可以挑一个本来就有清楚分工的小项目，让大家先体验交接过程，再判断它能否减少切换工具和重贴背景的时间。

## 终端上也能选模型，12 月 7 日记得换提及

终端版保留原 Grok Build 的字符界面，底层改用升级后的 Cursor 执行框架。官方明确列出 Anthropic、Google 及开放模型支持，还允许同一会话里的子 Agent 直接交换进度。具体可选型号以客户端和账号显示为准，演示中的菜单可以帮助认出入口。

![Grok Build 发布演示中的第三方模型选择菜单](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/grok-build-model-picker.jpg)

*图片来源：Cursor 官方论坛发布演示 01:15，公告标注 2026-11-30。*

从其他终端工具过来，有两个入口值得区分。想接着过去的任务做，官方给了 `/resume-claude` 和 `/resume-codex`。想搬 Claude Code 的设置，则是 `/import-claude`，导入范围包括权限、环境变量、MCP 服务器和 hooks。先在用于试跑的仓库弄清需要哪些设置，尤其是已有自动脚本的团队。

如果原本就习惯用终端跑测试或看 diff，可以先从一个小改动开始。让不同模型分别给出计划，选中一份再继续执行。模型菜单减少的是切工具的来回，选择依旧取决于代码库、团队允许运行的模型和这次任务的成本。

这次有明确日期的改动发生在聊天和工单里。从 12 月 7 日起，在 Slack、GitHub、Linear 或 Jira 提及 Agent 要用 `@Build`。可以先在团队共享的工单模板和快捷回复里搜一遍旧名字。官方明确说，命令行和 API 中调用 `agent` 的自动化可以依原方式运行。

对负责人来说，这周最实在的安排是先更新提及模板，再拉上两位同事用共享 Project 做一张工单。编辑器派、终端派和只看进度的人都能参与，第一次体验就能看出交接是否更顺畅。

对每天在代码、工单和长会话之间来回切换的人，Grok Build 这次最值得上手的是让团队共享项目背景，再看桌面和终端能否接住各自习惯的那一段工作。

## 来源

- [Grok 官方发布公告，含功能和测试状态](https://grok.com/news/cursor-is-now-grok-build)
- [Cursor 官方论坛公告与产品演示](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)
- [官方论坛公告时间戳，UTC](https://forum.cursor.com/t/cursor-is-now-grok-build/179623.json)
- [Grok Build 官方产品页与终端发布记录](https://grok.com/product/build)
