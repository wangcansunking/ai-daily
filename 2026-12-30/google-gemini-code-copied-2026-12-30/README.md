---
title: "Google 两款 Gemini 4 代码被复制：权重呢？"
date: "2026-12-30"
weekday: "星期三"
slug: "google-gemini-code-copied-2026-12-30"
category: "big-tech-models"
description: "Google 披露两款 Gemini 4 的代码被复制。看懂代码、权重、用户数据的区别，才能理解此次披露的影响。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261230-gemini-code.png"
batch: "morning"
cover_style: "conceptual-3d"
---

# Google 两款 Gemini 4 代码被复制：权重呢？

圣诞节前后，有人进入 Google 的独立云测试环境，复制了两款 Gemini 4 的代码。12 月 29 日，Google 把事情公开后，Hacker News 上很快挤进数百条评论：如果被拿走的是模型的代码，别人是不是已经能在自己的机器上跑出同一个 Gemini？

## 要点速览

- Google 称，12 月 24–25 日，入侵者取得 Gemini 4 Hydrogen 和 Carbon 部分版本的代码副本。
- 写模型的代码、训练好的权重、拿来训练或服务用户的数据，是三类不同的东西。
- Google 称已阻断访问，产品和运营照常；公告没有说明副本是否包括权重。

## 两个公开型号，为什么还值得偷？

12 月 29 日晚，Google 安全工程副总裁希瑟·阿德金斯和 Google Cloud 首席信息安全官克里斯·贝茨联名发文。按他们的说法，事发环境托管 Gemini 模型，涉及的 Hydrogen 和 Carbon 都已经对外提供。路透和《卫报》随后报道，官方帖在 HN 的早班快照获 1,204 分、627 条评论。

![Google 的 12 月 29 日 Gemini 测试环境事件披露](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-gemini-disclosure.png)

*图片来源：Google 官方博客，2026-12-29。*

公开提供，通常是让用户在 Google 的服务里调用模型：你交一段输入，平台把答案送回来。能点到这个模型，不等于能拿到背后的研发资产。它像一家开门营业的餐馆：你能点菜，甚至能仔细尝出用了哪些香料，但菜单并没有把后厨的配方、设备和备料都给你。

外界追问「被复制的是哪一种代码」，正因为同样叫代码，里面可能装着很不一样的东西。描述如何运算的程序、启动训练的脚本、支撑产品服务的软件，都有价值，却不能从这个词直接推出拿到了模型本体。Google 的公告没把这些内容逐项拆开。

## 想在自己电脑上跑，光有代码差哪一块？

用户输入一段话，程序把文字转成可计算的形式，模型经过一层层运算，给出接下来可能出现的词。源代码安排计算怎样进行；训练好的权重，是计算时真正使用的那一大组数。

权重并非工程师逐个手写。模型训练时会根据样本和目标反复调整它们。同一份程序可以配两组不同权重，得到擅长不同任务的两个模型。就像同一个相机软件能载入不同的色彩配置：操作方式没变，拍出来的画面却不一样。模型权重远比色彩配置复杂，但两者都有「程序相同，行为仍可不同」的特点。

| 资产 | 它装着什么 | 被复制可能意味着什么 |
| --- | --- | --- |
| 软件代码 | 模型或系统如何训练、运行或接入产品 | 暴露研发做法或缩短复刻部分系统的时间 |
| 模型权重 | 训练后得到的参数 | 如果完整且有兼容的运行条件，可能让模型脱离原服务运行 |
| 数据 | 训练材料、客户文件或用户输入等不同数据集 | 若具体记录外流，可能直接牵涉隐私、授权或保密义务 |

拿到一些代码，却没有权重，重新训练仍要有数据、算力和工程资源。反过来，即使拿到了权重，也未必拿到 Google 用来服务用户的整套系统。要把一个网页助手原样搬走，你还得有连接工具的服务、账户体系和支撑大量请求的基础设施。

![Google 资料照片，非事发环境](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-gemini-photo.jpg)

*图片来源：Reuters／CNA，2026-12-29。*

上图是 Google 资料照片，不是发生入侵的环境。将代码与权重区分开，也不等于代码无关紧要：如果被带走的是关键实现，竞争者可能从中读出原本要花很长时间摸索的做法。「能学到做法」和「能跑起同一套产品」，中间还有很长一段路。

## 为什么测试环境出事，Gemini 聊天还能用？

测试环境让研发团队在不动线上服务的情况下尝试变更。团队可以在那里换一个模型版本，看看它对同一道题怎么答，也可以比对新旧软件是否相容。线上系统则面向实打实的流量。这些环境承担的工作不同，故障也不一定会一起发生。

想象正式网站还在用昨天发布的组件，研发人员已经在单独环境试下一版。如果有人复制了测试用的文件，点网页的人未必看到报错。相反，一次线上中断也不必然意味着有人拿走了模型。**副本外流与服务可用性，是两件可以同时成立的事。**

Google 说它已阻断访问，产品和运营正常，也未见其他模型被访问的迹象，包括未发布的下一代型号。这里说的是公司披露的调查结果。公开的 Google AI Studio 仍然是调用 Gemini 的入口之一，下图仅展示这个面向开发者的入口，并非涉事环境，也不是两款涉事模型的界面。

![公开的 Google AI Studio 开发者界面预览，展示的并非涉事型号](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-ai-studio.png)

*图片来源：Google AI Studio。*

## 跟下载开放权重的模型有什么不同？

Google 自家的 Gemma 也有可下载权重，和托管 Gemini 正好形成对照。想当天给应用接上模型，用 API 能省下准备计算设备、部署和升级的工夫。想让请求留在自己的环境，或自己微调模型，下载权重给你更多控制，硬件和维护也得自己管。

如果你现在打开 Gemini 或 AI Studio，能做的是照常使用托管产品；这次披露没有带来一个可以下载的 Gemini 4，也不能据此推断你的某段聊天已经被看到。对把 AI 接进工作流程的团队，备好可切换的服务和独立评测样例有长期价值，即使供应商从没发生过这类事件也一样。

还有人把代码外流和「蒸馏」放在一起讨论。蒸馏可以把一个模型的输出变成另一个模型的学习材料；不必看到教师模型内部，也不保证学生学出同样的行为。Google 在公告里同时谈到它观察到的更广泛威胁，但两种事的证据不同，不能把公司谈到蒸馏读成这次事件已经靠蒸馏做出了一个副本。

截至披露，Google 称未见篡改、内部人员参与或客户、用户、训练数据遭未授权访问的迹象，这不是外部调查已经排除它们。副本是否含权重、具体是哪一类代码、文件有多完整，以及攻击者身份和损失规模，均未公布。

这起事件最关键的追问是被带走的材料能让人做什么：读懂一部分实现、重跑一个模型、接触到具体记录，三者的后果完全不同。

## 来源

- [Google 安全负责人联合披露](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)
- [路透社／CNA 报道与资料照片](https://www.channelnewsasia.com/business/google-says-hacker-stole-code-two-gemini-ai-models-in-data-breach-6741601)
- [《卫报》报道](https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas)；[Hacker News 讨论](https://news.ycombinator.com/item?id=51104011)
- [Google AI Studio](https://aistudio.google.com/welcome)；[Google Gemma](https://deepmind.google/models/gemma/)
