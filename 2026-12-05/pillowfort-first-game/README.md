---
title: "Pillowfort 实战：画 3 块浮台做 3D 游戏"
date: "2026-12-05"
weekday: "星期六"
slug: "pillowfort-first-game"
category: "ai-tools-practice"
description: "从手绘草图做一关原创游戏，在画面上圈出要改的平台，再分享试玩或导出 ZIP。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/pillowfort-first-game.png"
batch: "noon"
cover_style: "cinematic-scifi"
---

# Pillowfort 实战：画 3 块浮台做 3D 游戏

纸上画三块浮台，玩家从第一块跳到第三块，穿过终点环就赢。这个机制画出来只用一分钟，过去得再做一轮场景、控制和碰撞才能玩。Google Labs 的 Pillowfort 给了一个更短的入口，上传草图生成可玩的版本，暂停后直接在画面上圈住跳不过去的平台。

## 要点速览

- Pillowfort 是 Google Labs 用 Gemini 4 系列打造的实验性 2D、3D 游戏创作画布。
- 可以从文字、草图或可 Remix 的作品开局；暂停试玩后能在画面上圈画或钉注释。
- 先做 **一关、三块浮台、一条胜利规则**，把反馈集中在一个跳不稳的地方。
- 官方支持托管试玩链接与项目 ZIP 导出；直接发布到 Playground 属于后续功能。

## 先把纸上的一关变成浏览器里的玩法

12 月 3 日，Google Labs 发布 Pillowfort。它把提示词、游戏画面和修改意见放进同一个网页。你可以用一句话起步，也可以把纸上草图传进去。草图最值钱的是空间关系，比如玩家起点在左下，第三块浮台更高，终点环要贴着第三块而不是漂远。

第一版只画起点、三块浮台和终点。可以在图边手写两个约束：掉下去回起点，穿过环就显示「完成」。颜色、角色故事和第二关都可以留着。第一轮最想知道的是，拿到控制权的玩家能不能看懂路怎么走。

打开 [Pillowfort 官方入口](https://labs.google/pillowfort)，按产品引导上传原始草图。下面是一段可直接改用的提示，玩法和素材都是原创示例。

> 做一个短小的单关 3D 跳台。沿上传草图布置起点、三块浮台和终点环。用常见方向键控制移动，空格跳跃。掉落时从起点重来，碰到终点环结束。第一版只保留这套规则，画面里让可站立的平台与背景有明显色差。

官方展示里的 Hoard 可以在浏览器试玩，也提供 Remix 入口。先玩一次作品，有助于感受一款短体验怎样把目标放进场景。做自己的练习时直接沿用纸上那组三浮台，后面每次修改都能和原草图对应起来。

![Hoard 棋盘式场景](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/pillow-hoard.jpg)

*图片来源：Google Labs Pillowfort 发布演示（Hoard 棋盘式场景），2026-12-03。*

## 暂停画面，把修改钉在第二块浮台上

第一轮试玩别急着美化，先从起点跳三次。如果第二块浮台每次都擦边，暂停游戏，圈住目标平台，写一句「把第二块稍往起点方向挪，保留其他浮台位置和当前跳跃力度」。局部圈画比「第二段跳跃有点怪」更容易把对象说清楚。

下一轮只用同一条路线再走三次。还是跳不过去，再考虑增加平台深度。落点一旦舒服了，就别同时改镜头和跳跃力度，否则很难分清是哪一处改动让手感变顺。能把一次反馈限制在一块平台，就是这个画布最容易立刻学会的用法。

| 试玩时卡住的瞬间 | 在画面标哪儿 | 一句修改指令 |
| --- | --- | --- |
| 第二跳老是擦边 | 第二块平台前缘 | 略微拉近平台，保持跳力 |
| 过关时没看见终点 | 第三块浮台上方 | 把终点环移进前进视线 |
| 掉下去不知道接下来做啥 | 重生点附近 | 回起点时短暂提示再试一次 |

![Bedtime Bounce 的跳跃关卡](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/pillow-bounce.jpg)

*图片来源：Google Labs Pillowfort 发布演示（Bedtime Bounce 的跳跃关卡），2026-12-03。*

这两轮都顺了，再处理第一眼的引导。比如让第一块浮台稍亮一点，让终点环保持一个区别于地面的颜色。试玩者的视线需要有个落点，他一进游戏就知道先朝哪里走。美术修改也可以圈在原地，动作手感不用随背景配色一起重做。

## 试玩链接收意见，ZIP 留给下一步开发

关卡能从头走到尾后，发托管试玩链接给一个没看过草图的人。给他一句「试着走到终点」，让他自己找到路。最有用的回复往往是「我掉下去之后以为结束了」。这句话能直接变成重生点上的一句提示，半小时的泛聊也许都到不了这一步。

如果准备继续改代码或整理项目文件，官方也提供把完整项目导出为 ZIP 的路径。拿到 ZIP 后先看里面的入口文件、资源和随包说明，再决定后续怎么运行。发布到 Google Playground 在公告里属于后续计划，今天的分享流程按托管链接准备。

![Bloom 的浮空拼块场景](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/pillow-bloom.jpg)

*图片来源：Google Labs Pillowfort 发布演示（Bloom 的浮空拼块场景），2026-12-03。*

Google 公告列出的首批开放地区为美国、印度、日本、墨西哥、尼日利亚、巴基斯坦和菲律宾，面向 18 岁及以上用户。其他地区走候补。没有拿到入口时，可以先画好三浮台草图，再通过官方展示里的作品感受镜头、控制与反馈。这套三浮台练习按官方功能编排，尚未在 Pillowfort 内实跑。

收第二位试玩者的反馈时，可以保留第一轮的关卡描述，同时记下「玩家在哪块平台停住、为什么犹豫、改了哪个对象」。如果两个人都找不到下一块台，先处理画面引导；如果只有一人跳不过，先弄清他用的控制方式。这样改第二版时，还有一条具体线索可以回到画面找。

![The Great Mochi Escape 演示画面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/pillow-mochi.jpg)

*图片来源：Google Labs Pillowfort 发布演示（The Great Mochi Escape 演示画面），2026-12-03。*

对已经有一张草图的人，值得争取的是把第一次试玩提前。以前第二块台太远，可能要等开发把整关搭完才知道。现在可以把这条反馈直接留在画面上，下一轮其他人还从同一个起点跳同样的路线。

Pillowfort 的第一关只需要让一个人玩懂，最值得带走的是把「大概哪里不对」变成「就改屏幕上这一个地方」。

## 来源

- [Google Labs Pillowfort 发布公告与试玩演示](https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/)
- [Pillowfort 官方产品页](https://labs.google.com/pillowfort/about)
