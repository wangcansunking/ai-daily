---
title: "Copilot 桌面端公测 MCP Apps，边聊边画架构图"
date: "2026-12-17"
weekday: "星期四"
slug: "copilot-desktop-mcp-apps-excalidraw-2026-12-17"
category: "ai-tools-practice"
description: "先画用户、API 服务与数据库，再让助手分开画缓存命中和未命中的路径。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261217-copilot.png"
batch: "noon"
cover_style: "minimal-still-life"
---

# Copilot 桌面端公测 MCP Apps，边聊边画架构图

让 Copilot 画一张架构图，接着聊几轮缓存和数据库，最先画的那张图就被挤到了屏幕上方。等你想问“这根箭头是不是画反了”，还得往回翻。

GitHub Copilot 桌面端开始公开预览 MCP Apps。接上 Excalidraw 后，你可以在对话里操作架构图，支持侧栏的视图还能留在旁边，边看边问。

## 要点速览

- 工具要返回 MCP App，对话里才会出现交互界面。其他工具仍照常返回结果。
- 只有部分视图会显示 Open in side panel。后续对话能否直接更新原图，GitHub 没有作出保证。
- 接入步骤来自官方文档，未在本机试跑。示例使用远程服务，只使用虚构组件：先画用户、API 服务和数据库，再加入缓存。

## 一张图可以留在问题旁边

北京时间 12 月 17 日零点 50 分，GitHub 在更新日志里举了两个例子。接上 Datadog，可以在聊天里探索延迟图表。换成 Excalidraw，就能打开一张交互式架构图。

![GitHub 公布 Copilot 桌面端 MCP Apps 公开预览](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-copilot3.png)

*图片来源：GitHub Changelog，2026-12-16。*

有些问题，得对着图才问得清。

比如你请同事讲解一个读请求。对方画了用户、API 服务、数据库三个框。你看到最后一根箭头，接着想问，查不到记录时，谁负责把结果告诉用户？

如果聊天里只有一个链接，你得切到画图页面，记下框里的名字，再切回来提问。现在，支持交互的工具可以把界面直接送到对话里。

这里的 MCP 是模型上下文协议。平时你把服务器接给助手，它就能调用对方提供的工具。MCP Apps 又往前走了一步，工具可以连同结果一起返回一个能操作的界面。

这也解释了为什么同一个会话里，上条回复可能是一张可操作的图，下条却只有文字。每次调用哪个工具、那个工具返回什么，都会影响眼前的结果。

## 从桌面端接上 Excalidraw

以下操作来自 GitHub 官方文档和 Excalidraw 项目说明，未在本机试跑。先打开 GitHub Copilot 桌面应用，找左侧栏里的 Customize。

1. 点击 Customize，再进 MCP。先在 Installed 里找 Excalidraw，已有配置就不用重复添加。
2. 如果没有，选择添加自定义服务器。名称可填 excalidraw，远程地址填 `https://mcp.excalidraw.com`，按界面提示完成安装。
3. 打开 Settings → Experimental，在 Sessions 下确认 MCP Apps 已开启。然后新建一个会话，按下文尝试。

![Copilot 官方文档中的服务器安装入口与侧栏条件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-copilot2.png)

*图片来源：GitHub Docs。*

GitHub 文档提到，已为仓库或 Copilot CLI 配置的 MCP 服务器也会出现在桌面应用里。

本次公开预览针对 GitHub Copilot 桌面端。即使你平时在终端里用同一个服务器，也不能由此推断终端会显示同样的画布。

Excalidraw 推荐的地址指向远程服务。练习时用通用名字就够了，不要粘贴公司内网域名、客户信息、访问令牌，或把真实系统的拓扑直接发过去。

## 第一轮只画三样东西

Excalidraw 官方给的架构图示例很短，用户连到 API 服务，API 服务再跟数据库通信。照着这个例子，第一条消息可以这样写。

“请调用 Excalidraw 画一张架构图。从左到右只画用户、API 服务、数据库。箭头表示请求方向，分别标上‘查询订单’和‘读取订单’。只使用这些虚构名称。”

特意加一句“箭头表示请求方向”，是为了让下一轮更好聊。否则有人会按数据流理解这张图，觉得订单数据应该从数据库流向用户，箭头全画反了。

等回复出现，试着在图里操作。下面这张图截自 Excalidraw 项目的历史演示，展示的是 MCP Apps 交互流程，早于这次公测，并非 Copilot 桌面端录屏。

![Excalidraw 历史演示中的交互流程，非 Copilot 桌面端录屏](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-copilot4.png)

*图片来源：Excalidraw MCP 项目历史演示，2026-02-09。*

如果视图上有 Open in side panel，点它，把图放到当前会话的侧栏。没有这个按钮，也可以留在消息里操作，行内交互和侧栏是两项不同的能力。

## 第二轮加缓存，先说清哪条线该留

直接发一句“中间加缓存”，很容易得到四个框串成一条直线。这样的图有个歧义，缓存没命中时，究竟是缓存自己去读数据库，还是 API 服务去读？

试着把读请求拆成两条路径。接下来这条提示词选了一种具体设计，方便讨论。

“保留原来的三个组件，新增缓存。API 服务先查缓存。命中就直接返回，未命中才由 API 服务查询数据库，再把结果写回缓存。请区分查询和写回两种箭头。”

画完先找 API 服务直连数据库的那根线。按这条提示词，缓存未命中时还得走这条路。假如图里只剩缓存连数据库，就请助手解释哪一个组件发起了查询。

还可以再问一句，“只用文字讲一遍缓存命中的过程，点名这次没有收到请求的组件。”按刚才约定的流程，答案应该包括数据库。

读到“数据库没收到请求”，目光往旁边一扫，就能对上那根只在未命中时才走的箭头。

如果助手另出了一张新图，记得先分清侧栏里是哪一版。GitHub 说明的是让视图持续可见，不能据此认定新回复会在旧图上实时改线。

## 只收到文字，先别急着重装

|对话里的结果|下一步|
|---|---|
|只有文字说明|确认服务器已连接，明确要求调用 Excalidraw|
|给了静态图片或链接|查看这次工具调用是否返回 MCP App，再查预览开关|
|图能操作，找不到侧栏按钮|继续在消息里用，当前视图可能不支持侧栏|

如果新会话里始终只有文字，先把需求缩回第一轮的三个组件。此时只要弄清工具有没有被调用，就能把连接问题和画错箭头的问题分开。

等下次讨论架构时，不妨让图留在旁边，先请 Copilot 讲清楚一次缓存未命中到底由谁去读数据库。

## 来源

- [GitHub Changelog 公测公告](https://blog.github.com/changelog/2026-12-16-mcp-apps-in-ghcp-app-public-preview/)
- [GitHub Docs 服务器设置与交互视图](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app#using-mcp-apps)
- [Excalidraw MCP 官方接入示例](https://github.com/excalidraw/excalidraw-mcp)
- [Excalidraw 历史演示](https://github.com/excalidraw/excalidraw-mcp/commit/42749ad09f5f5b528614e4f64a30da19056bdaa5)
