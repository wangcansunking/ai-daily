---
title: "Lusor 冲上 GitHub 日榜第 12，AI 操控真机"
date: "2026-12-28"
weekday: "星期一"
slug: "github-lusor-2026-12-28"
category: "github-trending"
description: "两条命令只读手机设置，菜单改了再让 AI 找路。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261228-lusor.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# Lusor 冲上 GitHub 日榜第 12，AI 操控真机

假设手机上的 App 昨天还能一键找到版本号，今天更新后，原来的位置多了个开关。

冲上 GitHub TypeScript 日榜第 2 的 Lusor 让脚本照常走熟路，界面一变，再请 AI 重新找入口。

## 要点速览

- Lusor 是手机自动化工具，用现成模型。它能把真机页面读成 Markdown，熟悉的步骤交给脚本，遇到变化再请 AI 帮忙。
- 据项目 README 和发版说明，工具支持 iPhone 和 Android。编辑部未安装，也未连接手机实测。
- 项目方线上版在 AndroidWorld 的 Mobilerun 和 Google 原评分器下分别拿到 116/116 和 114/116。开源 CLI、本地运行器未跑，不能据此推算 iPhone 或本地成绩。
- 本地使用也可能把选中内容发给模型服务商。只用自有或明确获授权的设备、账号和 App，遵守条款，初次只读系统设置，避开私信、付款和健康数据。

![项目宣传图展示可连接的移动应用](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-lusor-1.png)

*图片来源：lusor-ai/lusor 仓库 README。*

## 为什么要用一台已经登录的真机

假设你负责维护一份手机使用指南。系统每次升级，都得重走一遍设置菜单，找出入口改到了哪里。手里的测试机装着商店下载的应用，还保留了测试账号上次登录后的状态。

换一台刚启动的 iOS 模拟器，你很容易装上自己编译的应用。

可要重现那台手机上第三方 App 的界面，光有一块同样大小的屏幕还不够。

账号有没有登录、引导页是否已经关掉，都会改变第一步。

Lusor 把工作起点放在已经准备好的设备上。连好手机后，程序可以先读当前页面，把界面里的信息整理成文本。人可以直接翻看这份 Markdown，脚本也能从中找下一步需要的控件。

这和把整张截图扔给模型、问它该点哪个位置，有个很实际的差别。假如版本号就在当前页面上，读到那行字，任务就结束了。你连模型密钥都不用填。

![Lusor 仓库的组件目录和项目介绍](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-lusor-2.png)

*图片来源：lusor-ai/lusor 仓库。*

12 月 28 日早间，仓库有 1,676 颗星、242 次派生。

GitHub 全站日榜排第 12，TypeScript 日榜排第 2。

两个榜显示的今日新增都是 46 星，只算一次。

两张周榜均未列出，本周新增未取到。

## 下一次打开页面，旧按钮还能点吗？

拿找版本号举例，假设平时要经过「设置」「关于」两层菜单。可以把路径写进一段调用 phone.* 的脚本，约定最后只返回版本号。天天走同一条路，没必要天天让模型猜一次。

麻烦出在页面切换的一瞬间。上一屏里的按钮引用到了新页面可能已经失效。按项目的设计，应该重新读一遍当前界面，找到新的目标。继续点原来的坐标，就有可能碰到那个新开关。

如果连「关于」都改了名字，可以在任务里约定，遇到这种情况才让 AI 助手根据新页面判断。对只读任务，还可以把要求写窄一些，找不到就停，告诉我最后看到的菜单名。

![Lusor 在熟悉的页面走脚本，页面变化后重新读取并视情况调用 AI](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-lusor-3.png)

*图片：Codex 生成的示意图。*

App Skill 像一份应用导航说明，告诉助手入口通常在哪儿。Kit 则能把固定脚本、需要助手接手的条件和返回格式装在一起。拿到导航说明，离稳定跑完整个任务还有一段距离。

按作者在 README 里的分工建议，偏设备测试可以先了解 agent-device，偏视觉端到端测试可试 Midscene.js，只想给助手接上手机可看 mobile-mcp。

Lusor 吸引人的地方在于，读页面、跨系统复用脚本和临时调用 Pi Agent 可以放进同一个任务。这是项目方的建议，编辑部没有做独立横评。

## 同样 116 道题，为什么有两个成绩？

![项目官网列出的 AndroidWorld 任务成绩与耗时](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-lusor-4.png)

*图片来源：Lusor AndroidWorld。*

官网把 116/116 放在醒目位置。

项目方在 AndroidWorld 上用 Mobilerun 评分器得到这个结果，换用 Google 原评分器则是 114/116。

同一套任务，判定完成的数量差了两项。

README 还写明，参加测试的是项目方线上运行的版本。

开源命令行工具和本地运行器都没跑这套基准。

你用自己的电脑接一部 Android 手机，或换成 iPhone，成功率仍是未知数。

12 月 26 日 23 时 36 分发布的 GitHub 正式版 v0.7.10，把脚本接口从 page.* 改为 phone.*，增加了本地测试 App Skill 的入口，还修复了 Android 上 Flutter 应用粘贴非 ASCII 字符的问题。

照旧教程写过脚本的人，升级时先找找旧的接口名。

用 npm 安装则会看到另一套编号，lusor-ai 包为 0.2.10。

28 日凌晨主分支的 732c4fc 只是合入一份待验证的 Apple 健康指南，放在 skills-unverified/，没有发新版。

## 第一次连接，先让手机返回一页文字

|接入方式|需要准备|
|---|---|
|本地 Android|安装 adb，用 USB 或获授权的无线调试连接，也可接模拟器|
|本地 iPhone|Mac、Xcode 和项目的 WebDriverAgent，简称 WDA|
|个人 iPhone 配对|TestFlight 测试版，仍在测试阶段|
|托管云手机|另需 Lusor 账号和相应套餐，远程 MCP 需要登录|

准备好本地环境后，按项目说明在终端依次运行下面两条命令。编辑部未安装或连接真机，以下是文档给出的用法。

1. 输入 npx lusor-ai devices，确认列表里出现了打算使用的测试设备。
2. 输入 npx lusor-ai scrape app://settings --formats markdown，读系统设置页。先找一行手机上也能看到的菜单文字。

本地基础读取不需要 Lusor 账号。

要用自然语言发任务，得另配模型密钥。

Lusor 本身没有发布新模型。

启用模型、视觉或转录服务，选中的屏幕内容、画面或音频可能会传给相应服务商。

项目宣传图上的开源字样也有范围。

CLI 和 SDK 等采用 MIT，Android 引擎和应用采用 AGPL-3.0-only，iOS WDA 采用 BSD-3-Clause。

托管 API 和 MCP 服务不能据此算作全部开源。

请遵守应用条款，只连接自有或明确授权的设备、账号和应用，第一次停在只读设置页，别碰私信、付款或健康数据。

能用一条命令稳定读出的信息，就把模型留到菜单真的变了那天再用。

## 来源

- [Lusor 项目仓库](https://github.com/lusor-ai/lusor)
- [全站日榜](https://github.com/trending?since=daily)
- [TypeScript 日榜](https://github.com/trending/typescript?since=daily)
- [固定版本 README](https://github.com/lusor-ai/lusor/blob/732c4fc3ebdd8158fad9299a87c1c2bdcfacccce/README.md)
- [v0.7.10 发布说明](https://github.com/lusor-ai/lusor/releases/tag/v0.7.10)
- [npm 版本](https://registry.npmjs.org/lusor-ai/latest)
- [主分支提交](https://api.github.com/repos/lusor-ai/lusor/commits/732c4fc3ebdd8158fad9299a87c1c2bdcfacccce)
- [AndroidWorld 成绩](https://lusor.ai/benchmarks/androidworld)
