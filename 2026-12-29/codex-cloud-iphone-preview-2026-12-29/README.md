---
title: "OpenAI Codex 能在 iPhone 上做 App：还要买 Mac 吗？"
date: "2026-12-29"
weekday: "星期二"
slug: "codex-cloud-iphone-preview-2026-12-29"
category: "ai-tools-practice"
description: "从喝水计数器起步，试完一个按钮，再决定要分享网页还是开发原生应用。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261229-swift.png"
batch: "evening"
cover_style: "minimal-still-life"
---

# OpenAI Codex 能在 iPhone 上做 App：还要买 Mac 吗？

滑雪者冲上跳台，人在半空，按下 Flip，就能来个后空翻。这个动作被 OpenAI Codex 加进游戏，提要求的人已经接过控制权，自己试起了手感。

## 要点速览

- 12 月 29 日凌晨，OpenAI 放出滑雪游戏演示。截至北京时间 15:31，这条视频在 X 上已有约 360 万次浏览。
- 有 Codex Cloud 权限的 ChatGPT Plus、Pro 和 Business 用户，可以在浏览器里试玩 iPhone 和 iPad 应用原型。
- 如果只想知道一个点子好不好用，买 Mac 的决定可以往后放一放。

## OpenAI Codex 让你先玩上一局，省了哪一步？

演示里的游戏叫 Powderline。Codex 修改了名为 Tricks.swift 的文件。

读完修改记录，玩家还是想亲手试一下。滑雪者飞起之后，自己到底来不来得及按那个键？

![Codex 官方演示中试玩者接手 Powderline](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-codex-1.png)

*图片来源：OpenAI Developers，2026-12-28。*

以前要回答它，你得找人把修改后的游戏跑起来，或者自己搭好开发环境。现在，趁着刚才那段对话还开着，你就能接手操作，再告诉 Codex 按钮该往哪挪。

OpenAI 总裁 Greg Brockman 发帖说自己写了快 20 年程序，从没做过 iOS 应用，当天却在手机上做出了第一个。

到北京时间下午 3 点半，这条帖子的浏览量约为 33.7 万。

Brockman 没有展示自己的作品。回到官方演示，值得学的是怎样选一个小任务。给现有游戏加一个动作，试一次就知道下一句该提什么要求。

早在 5 月，OpenAI 就介绍过怎么用手机指挥连接好的电脑或远端环境干活。

以前出门能接着看进度，如今在 OpenAI 托管的云任务里，连试手感这一步也能带走。

![Codex 同一游戏在 iPhone 纵向预览中的操作按钮](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-codex-2.png)

*图片来源：OpenAI Developers，2026-12-28。*

## 第一次用 Codex Cloud，手机上从哪进？

先在 ChatGPT 里打开 Codex，把任务放到 Cloud，选一个可用的环境。环境可以理解为云端的一张工作台，代码和运行工具都放在上面。

如果已经看到 Default environment，普通云任务可以先不选代码仓库。公司账号找不到入口，先向管理员确认工作区是否开放了这项能力。

需要自己建环境时，网页或桌面端更方便。

依次选 Work in、Cloud、Select environment 和 Create environment，按需要连接代码仓库，确认设置后点 Publish。

这个按钮发布的是可重复使用的云环境。此时还没有任何东西送到苹果商店。

## 只有一个想法，怎样让 Codex 做出能试的第一版？

拿一个随手记喝水次数的小工具举例。假设你经常一手端杯子，一手用手机，最想知道的是拇指够不够得着按钮。第一句话可以这样写。

> 用 SwiftUI 做个 iPhone 喝水计数器。首页显示今天喝了几杯，放一个「喝了一杯」的大按钮，允许撤销上一次。只用示例数据，先给我能在 Codex Cloud 点的预览。

SwiftUI 是苹果用来描述应用界面的框架。指定它，能让 Codex 知道你打算朝哪个平台做。登录和云同步可以等一等。

1. 打开对话里的预览。另用手机浏览器打开私有链接时，登录拥有这个云环境的账号。
2. 用平常握手机的姿势连按两次，再撤销一次。计数应该回到一。留意你会不会为了找撤销键换手。
3. 继续在原任务里说「把计数挪到顶部，大按钮放在屏幕下半部。回到零杯时禁用撤销，别让数字变成负数」。

还可以故意把手机递给旁边的人，先别解释。

对方如果问「这一杯是多少毫升」，你就得决定做一个数杯子的小工具，还是帮人算全天饮水量。

改到满意，记得让 Codex 把重要改动提交到版本控制里。新任务会另开工作区，接不回上个任务没提交的修改。

云端虚拟机状态默认最长可恢复 7 天，这个期限只针对虚拟机状态。

## Codex 能预览，为什么装进 iPhone 还要 Mac？

网页里点通了「喝了一杯」，不代表锁屏半小时后提醒就能准时响。通知权限被拒绝会怎样？切到后台，第二天再打开，昨天的杯数还在不在？这些问题值得拿真机试。

![MacBook Pro 上的 Xcode 27 编码代理](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-xcode-3.jpg)

*图片来源：Apple Newsroom，2026-06-08。*

沿着 OpenAI 给的路线走，接下来要用 Mac 上的 Xcode 把代码构建成原生应用、签名，再装到手机。

签名让设备能确认应用来自谁，浏览器里打开预览链接并没有经过这一步。

据 9to5Mac 转述，预览支持部分 SwiftUI。官方帮助页也写明了设备范围，暂不支持 Android 或 Apple Watch 预览。

## Codex 预览是私有的，没有 Mac 怎么分享？

先想清楚，你准备给别人发的究竟是什么。Codex 对话里的私有链接要求登录相应账号，直接丢进群里，朋友未必能打开。

| 想交出去的东西 | 可以走的路线 | 还要做的事 |
| --- | --- | --- |
| 能互动的网页 | Claude Artifacts | 生成网页版，按分享设置发链接 |
| iPhone 测试版 | Replit Agent | 通过 Expo 试玩，再走 TestFlight 流程 |
| 跨平台应用 | Bolt 加 Expo | 用 EAS 云构建，准备账号和商店材料 |
| Android 测试版 | Google AI Studio | 真机试用，走 Google Play 内部测试 |

![Replit 项目编辑器和手机预览](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-replit-4.jpg)

*图片来源：Replit 官方文档。*

Replit 和 Bolt 的这两条路都可以从跨平台项目起步，别指望原封不动地把一套 SwiftUI 工程塞进去。

如果手边有 iPad，还可以从苹果自己的 Swift Playground 起步，写应用并提交到 App Store Connect。

准备公开发行时，还要留出审核时间。苹果开发者计划通常每年 99 美元或当地等值金额，这笔钱用不着在试第一个按钮时就交。

本文依据官方演示和文档整理，未用付费账号实测。

视频从已有游戏开始，新用户能否只靠一部手机从空白环境走完全程，以及 Brockman 的作品有没有装上真机，都还不能确认。

如果今天只是想弄明白那个按钮该放哪儿，先用手里的 iPhone 试一轮，再决定要不要为下一步添一台电脑。

## 来源

- [OpenAI 滑雪演示](https://x.com/OpenAIDevs/status/2137619257206976604)
- [Greg Brockman 原帖](https://x.com/gdb/status/2137635018843603293)
- [套餐说明](https://x.com/OpenAIDevs/status/2137619269257191865)
- [5 月移动端介绍](https://openai.com/index/work-with-codex-from-anywhere/)
- [Codex Cloud 帮助](https://help.openai.com/en/articles/20001545-using-codex-cloud)
- [云环境指南](https://developers.openai.com/codex/environments/cloud-environments)
- [9to5Mac 报道](https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/)
- [Apple Xcode 27](https://www.apple.com/newsroom/2026/06/apple-aids-app-development-with-new-intelligence-frameworks-and-advanced-tools/)
- [Apple 开发者计划](https://developer.apple.com/programs/)
- [Swift Playground](https://developer.apple.com/swift-playground/)
- [Replit 移动开发](https://docs.replit.com/features/artifact-types/building-mobile-apps)
- [Bolt 与 Expo](https://support.bolt.new/integrations/expo)
- [EAS 提交](https://docs.expo.dev/submit/ios/)
- [Claude Artifacts](https://claude.com/resources/articles/build-artifacts)
- [Google AI Studio](https://aistudio.google.com/docs/aistudio-android)
