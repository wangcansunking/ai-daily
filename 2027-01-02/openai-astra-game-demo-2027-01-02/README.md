---
title: "OpenAI 员工用 Astra 做游戏，光照到哪时间才走"
date: "2027-01-02"
weekday: "星期六"
slug: "openai-astra-game-demo-2027-01-02"
category: "big-tech-models"
description: "从海浪到火苗，Astra 让光照改变时间。Grok 5 则调动 350 多个智能体搭建旧金山赛道。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20270102-astra.png"
batch: "morning"
cover_style: "cinematic-sci-fi"
---

# OpenAI 员工用 Astra 做游戏，光照到哪时间才走

海浪卷到半空，一辆红色皮卡悬在沙滩上方。玩家举起手电筒，光柱扫过的浪头碎成水花，旁边的海水还凝在原地。

OpenAI 员工 Justin Ankrom 把这段约 54 秒的游戏演示发上 X，帖子已有约 885 万次浏览。他说，最喜欢的部分是每一滴水都能按自己的速度过时间。

## 要点速览

- 据 Ankrom 介绍，GPT-6.3 Astra 从头用 C++ 写了游戏引擎和物理引擎，程序每秒计算 120 次光照对局部时间的影响。
- 马斯克接连转发 Grok 5 游戏，旧金山赛车背后还有一场调动 350 多个智能体的城市建模工程。
- 手电筒原型已经能玩，作者还没给它设通关目标。想试 AI 做游戏，一盏灯和几颗小球就能试出玩法有没有意思。

## 照亮一滴水，时间就往前走一点

一般的暂停键只管一件事。按下去，整场游戏停住，再按一次，所有东西一起动。Ankrom 把这个开关拆散，交给了玩家手里的光束。

![手电指向棕榈树旁悬起的海浪](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/openai-astra-game-demo-2027-01-02-wave.jpg)

*图片来源：Tao Media，2026-12-31。*

据他介绍，程序反复计算每一滴水、每一小团火能接到多少光，再决定各自的时间往前走多少。把手电从左往右扫，同一片浪花里的水滴就能先后落下。

这里有个容易混淆的数字。每秒 120 次说的是引擎计算光照和时间的频率。屏幕能否每秒画出 120 帧，还得看渲染开销和运行机器。

这也解释了为什么第二个场景值得多停几秒。镜头转向沙滩上的木筏，手电照到哪里，火苗就在哪里长高、向四周蔓延。

![手电光束下木筏上的火苗](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/openai-astra-game-demo-2027-01-02-fire.jpg)

*图片来源：Tao Media，2026-12-31。*

水会落下，火会扩散。玩家学会一个动作，换到另一种材料上依然知道该干什么。如果下一关换成从屋顶掉下来的瓦片，你多半已经知道怎么让它停住。

按 Ankrom 的说法，流体模拟最多支持 1000 万个水粒子，火焰模拟用了超过 100 万个网格单元。沙子还能变形，树叶也会动。

数字很容易盖过一个更有趣的问题。假如光束扫过一只杯子，杯子掉下来时，下面的桌子还停在时间里，两者相撞该听谁的？

设计师可以把暗处的桌子当成固定的墙，让杯子弹开。也可以把撞击暂时存起来，等手电照到桌子，桌子才突然移位。前一种好懂，后一种说不定能做成一道谜题。

这道假想的谜题很适合拿原型来试。两种规则写在纸上都说得通，拿鼠标来回扫几遍，才知道哪一种会让人想再玩一次。

## Grok 5 把路修到了旧金山九曲花街

元旦，马斯克转发旧金山赛车演示，帖子约有 373 万次浏览。次日凌晨，他又转发了一款浏览器游戏，只写了「Grok 5」，浏览量也到了约 214 万。

![旧金山赛车中的连续弯道](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/openai-astra-game-demo-2027-01-02-race.webp)

*图片来源：SpaceX Super Intelligence，2026-12-31。*

在 SpaceX 的官方演示里，车子能沿伦巴底街连续拐弯，经过有缆车的路段。熟悉旧金山的人很容易认出这里，也很容易发现一条街走错了方向。

据发布页介绍，Grok 5 调度了 350 多个智能体，参考城市图纸、海底地形和潮汐数据，还用到约 1.1 万家商户的位置。它要把许多人熟悉的城市拼成一张能开车穿过的地图。

同页还有一款巴西海岸赛车游戏。团队称，模型前后改了 18 轮，由另外的智能体盲评改动，再决定留下哪些。这个数字属于海岸赛道，不能套在旧金山地图上。

| 演示 | 玩家能直接感受到的变化 | 还想知道的事 |
| --- | --- | --- |
| Astra 海浪 | 光束划过，浪头散开 | 大量水滴同时运动会不会卡 |
| Astra 木筏 | 光照改变火势 | 换种材料，规则还能否沿用 |
| Grok 旧金山 | 连续弯道串起街景 | 偏离演示路线，车能否顺利开回 |
| Grok 海岸赛道 | 不同场次的天色和天气会变 | 18 轮修改中哪一轮让操控更好 |

马斯克还想加入多人联机，让玩家和路人角色自然交谈。这些功能仍在计划里。联机尤其麻烦，两个玩家撞上同一辆车，两台电脑得对碰撞结果达成一致。

## 从能玩到好玩，还差一个让人愿意重来的理由

Ankrom 说，现阶段玩家可以探索这个世界，还没有明确目标。他也回应了游戏开发者会不会被取代的争论，希望这类工具能让开发者更快试出自己的点子。

不妨给手电筒加个目标。让玩家把一颗球送进杯子，光照到球，它就下落。试一次就会发现，如果杯子刚好在正下方，玩家只需一直按住鼠标。

接着让杯子左右移动，而且它也只在光里移动。玩家立刻得做选择，先让杯子挪到合适的位置，还是先让球落一段？这时候，光束的宽度也成了难度设置。

想亲手试，可以从下面这段需求开始，让编程助手先写一个能在本地浏览器直接打开的单文件小游戏。

> 用鼠标控制一束扇形光。球和杯子各自只有在中心被照亮时才运动。球受重力下落，杯子水平往返。移开光时保留速度。接住球就得一分，按 R 重来。

第一轮只画圆和方框。第二轮把光束收窄一半，请一个没读过规则的人玩。要是他总在疑惑球为什么停了，先给被照亮的物体加一道亮边，再考虑换成水滴。

OpenAI 的发布说明列出 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu、Enterprise 入口。

用 Codex 或 Responses API，还可以开启持久模式，让模型在同一请求上多花些时间。

Grok 5 仍在内测，Ultra 用户和受邀者可用，其他人可以申请。企业 API 也需要获准。想先感受城市规模，可以从官方发布页进入赛车演示。

两组作品的题目和作者都不同，投入也难以比较。公开短片没有给出统一的硬件条件、完整修改记录和总成本。

Ankrom 对引擎的描述也缺少独立复测，无法据此给模型排座次。

对想做游戏的人，最值得借走的办法是把最拿不准的规则先做出来，趁改动还便宜，看看玩家会不会主动按下重来。

## 来源

- [Ankrom 原帖](https://x.com/i/status/2138474705061310571) · [Brockman 转发](https://x.com/gdb/status/2138580643252744533)
- [Tao Media 场景与作者回应](https://www.tao.media/justin-ankrom-uses-astra-6-3-to-build-a-cpp-demo-where-flashlight-beams-control-time/) · [Inven Global 演示报道](https://www.invenglobal.com/articles/30687/empower-game-devs-not-replace-them-openai-employee-shares-astra-63-flashlight-game)
- [OpenAI 模型入口及持久模式](https://openai.com/index/introducing-gpt-6-3-astra/) · [Grok 5 赛车演示与制作过程](https://spacexsi.com/news/grok-5)
- [马斯克谈联机计划](https://x.com/elonmusk/status/2138791546082505005) · [马斯克转发浏览器游戏](https://x.com/elonmusk/status/2139037877510250866)
- [Grok 企业 API 内测](https://docs.grok.com/developers/grok-5-beta)
