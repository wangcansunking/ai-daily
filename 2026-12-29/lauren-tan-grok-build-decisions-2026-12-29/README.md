---
title: "Poteto 的 5 人项目，为何少用 AI 技能？"
date: "2026-12-29"
weekday: "星期二"
slug: "lauren-tan-grok-build-decisions-2026-12-29"
category: "people"
description: "Tan 让程序尽早拦下重复错误，把需要权衡的选择留给智能体和人。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261229-poteto.png"
batch: "evening"
cover_style: "conceptual-3d"
---

# Poteto 的 5 人项目，为何少用 AI 技能？

Lauren Tan 写过一整套给 AI 用的编程技能。可她和另外 4 个人一起做新项目时，自己却没用多少技能。

12 月 29 日上午，她晒出一张图，图上三路工作汇进同一个合并队列。

## 要点速览

- pstack 作者 Lauren Tan 在 Grok Build 里用一个主项目协调另外两个项目。她自己还在做研究、定方向。
- 她把能判对错的要求尽量变成程序，让错误早点冒出来。留下的技能，教 AI 遇到取舍时怎么替她做决定。
- 有开发者提出，大型软件里连「证明改好了」都容易各说各话，团队仍需要能随任务调出来的说明。

## Poteto 晒出的图里，谁在指挥谁？

北京时间 12 月 29 日 11 点 17 分，网名 Poteto 的 Tan 在 X 上写道，自己和主协调项目的关系是「me still quite in the loop」。

换成日常说法，她还深度参与其中。

![Lauren Tan 新项目三路工作汇入合并队列](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-lauren-1.jpg)

*图片来源：Lauren Tan，2026-12-29。*

她说，整个新项目都在 Grok Build 里管理。

主协调项目管着另外两个 Project，其中一个被她昵称为 Perf Demon（性能恶魔）。还有四个人也在这些项目里工作。

图上三条线，很容易让人脑补出三位 AI 同事。

翻开 Grok Build 的说明，Project 其实更像一间项目室。协调者负责拆活、派活，具体操作交给工作智能体。

同一个人可以把几项工作交出去。换一个人进这间屋子，他又有自己的对话、协调者和工作智能体。大家共享任务板和项目背景，不必把每段来回讨论都塞进同一个聊天框。

假如我让助手把首页打开的速度提上去，你让另一个助手在首页多放几张高清图，它们各自都能交差。可用户最后看到的首页，到底应该更快还是更漂亮？

这正是团队需要事先约定的取舍。

## 写 pstack 的人，为什么开始少写说明

到当天下午 3 点 22 分，新项目帖约有 18 万次浏览、3,470 个赞。它引用的那条谈技能的帖子已有约 99.1 万次浏览。

![AI Engineer 讲者 Lauren Tan 的肖像](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-lauren-2.jpg)

*图片来源：AI Engineer。*

Tan 是 Cursor 插件 pstack 的作者。她也是 React Compiler 稳定版发布文章的三位署名者之一。

这个编译器能自动完成一部分性能优化，程序员不用每次写界面都记着手动做。

据 AI Engineer 11 月的会务资料，她当时是 SpaceXSI 的 Principal Engineer，从事 Grok Bot 工程。

她在会上谈到一个写代码的人很熟悉的场景，助手又犯了同一个错，你很想往项目说明里再加一句警告。

![AI Engineer 的 Lauren Tan 演讲视频缩略图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-lauren-3.jpg)

*图片来源：AI Engineer，2026-11-14。*

到了 12 月 29 日，她用一句话描述新项目的做法。

> it's very light on skills and unstructured text. instead, there's a ton of mechanical enforcement and extreme Shift Lefts

她说，项目里技能和自由书写的文字很少，大量规则靠程序强制执行，检查也尽量往前挪。工程师把提前检查这件事叫「左移」，想象一条从左往右的时间线就好。

原本要等同事审代码才发现的问题，能不能在提交时就拦住？能在提交时拦住的，能不能刚写完那一行就指出来，顺便告诉助手应该换成哪种写法？

## pstack 要求，删警告之前先让程序报一次错

12 月 4 日，Tan 给 pstack 加了一个叫 /no-prose 的技能。它专门帮人找出写给 AI 的说明里，哪些话可以删。

它让助手把文件拆成一条条要求。有些只是把代码已经写明的事实复述一遍。有些可以请程序代劳。最后剩下的，是两个办法都行、得有人选一个的判断题。

举个例子。假设团队要求商品列表里的每张图都得有小尺寸版本，以免顾客在手机上刷列表时下载几十张大图。

你可以在说明里写「记得用缩略图」。也可以让列表组件只接受带缩略图地址的商品数据，再拿一件缺这个地址的商品试一遍。程序真能把它拦下来，那句提醒才有理由退休。

这一先一后的顺序很要紧。尤其涉及线上运行或安全的规则，光有一份将来怎么改的方案，原来的文字就得留着。

剩下的说明有没有用？这个技能甚至安排了一场盲评。

| 同一道真实任务 | 助手拿到的材料 |
| --- | --- |
| A 组 | 当前完整指令和技能 |
| B 组 | 只保留业务领域说明 |
| C 组 | 极简入口说明，不附技能和额外文档 |

每组用干净环境独立跑三次。评分前拿掉分支名和助手笔记等线索，还要回查助手到底打开过哪些文件。

否则，一份从没被读过的指南，也可能因为碰巧跟着高分组一起出现而被留下。

## 大项目里，Poteto 还愿意把哪些决定交给 AI？

当天早上 5 点 35 分，开发者 Muratcan Koylan 在 X 上提出另一种经验。

生产系统一大，对话一长，助手可能忽略项目总说明。写代码和审代码的助手还得对什么算证据有共同理解。

他倾向于把总说明写短，具体做法拆成小技能，需要时再加载。

6 点 08 分，Tan 回复，自己留下的技能就是教助手「how to make decisions on my behalf」，也就是怎样替她作决定。

她预测，到 2027 年也许只需要三类基本技能，分别讲设计原则、项目目标和实证研究，前提是人先把原则和目标说清，再评估效果。

回到首页图片的例子。假如产品卖的是二手相机，顾客得放大看镜头划痕。把所有图片压小，首页加载快了，买家却可能看不清最关心的细节。

这时，助手可以试试列表先显示小图、点开后再取原图。团队除了量打开速度，还得找人试试，能否分辨照片里的划痕。

至于为了看清划痕，愿意多等多久，得有人替这群买家把话说清。

相机店是举例。Tan 没有公开新项目的完整规则或效率对照，pstack 的公开做法也不能当成她在 Grok Build 上的运行记录。

下次助手再犯同一个错，可以先问自己，能不能给它一件带着这个错的样品，让程序当场指出来？

## 来源

- [Lauren Tan 12 月 29 日新项目帖](https://x.com/poteto/status/2137749795133354178)
- [三类技能原帖](https://x.com/poteto/status/2137630422595231887)
- [Muratcan Koylan 的观点](https://x.com/i/status/2137663635300499768)
- [Tan 的直接回复](https://x.com/poteto/status/2137671948754923576)
- [Grok Build 项目文档](https://docs.grok.com/build/agents-window/agent/projects)
- [AI Engineer 讲者档案](https://ai.engineer/speakers/lauren-tan)
- [11 月演讲记录](https://ai.engineer/code/2026/talks/lauren-tan)
- [演讲视频](https://www.youtube.com/watch?v=O_zcc6Xl12g)
- [React Compiler 稳定版](https://react.dev/blog/2025/10/07/react-compiler-1)
- [pstack 目录](https://cursor.com/marketplace/pstack)
- [no-prose 固定版本](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/skills/no-prose/SKILL.md)
