---
title: "Perplexity：2个AI同事接力写简报"
date: "2026-12-10"
weekday: "星期四"
slug: "perplexity-teammates-multiplayer-2026-12-10"
category: "ai-tools-practice"
description: "一份共享 Project，两个 Teammate，走完从追更新到改稿的三步流程。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/perplexity-teammates.png"
batch: "evening"
cover_style: "photorealistic-editorial"
---

# Perplexity：2个AI同事接力写简报

周四上午，产品经理刚把新品发布时间定下来，工程师就补来一份改过的规格。此时最费时间的可能是找出谁还在用旧文档，以及谁该把新信息写进公告。北京时间 12 月 10 日凌晨，Perplexity 给 Computer 里的 Teammates 加上多人模式，让同事和多个 AI 在同一个项目里接手这些活。

## 要点速览

- 一个共享 Project 可以同时加入真人同事和多个 Teammate，大家用同一批文件、接着改同一份交付物。
- 每个 Teammate 可以领不同指令、使用不同工具。最容易上手的搭法是两人组：一个追原始材料，一个写发布简报。
- 需要在对话中派活时，可以在 Project 或 Slack 里 @ 智能体；共享项目需要签字放行时，请求发给项目所有者。
- 首发面向网页端 Max 用户；Enterprise 管理员可以在后台启用 Teammates，更广范围的开放还要等后续推出。

## 共享项目里的两张工位

Teammates 是 Perplexity Computer 中可以长期承担某项工作的智能体。多人模式把工作场地变成共享 Project。产品经理可以先定目标，工程同事补一份规格，编辑直接在同一项目里改稿，三个环节都能看到同一批材料。

Perplexity 的演示把产品营销、品牌写手、创意总监和视频编辑放进同一场 API 发布。营销智能体写发布计划，品牌写手交脚本，创意总监等素材到齐再制作视频。工程师补充 Webhook 后，营销和文案随即更新自己的交付。

![在共享项目的新增成员界面选择多个 Teammate](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/add-teammates.jpg)

*图片来源：Perplexity 官方多人模式产品演示 00:07.5 截帧，2026-12-09。*

下面是一套可直接套用的工作流。首次试用可以把规模压到两个 Teammate。以每周产品更新为例，周三收集材料，周四合成简报，周五发给团队。这条链上每周都有人要追版本、确认词句和决定哪些变化值得对外说，正好用来试试共享项目能省掉多少搬运。

## 第一步，把原料和交付放进同一个 Project

在网页端打开 Project，加入两名 Teammate，再邀请负责更新说明的产品同事和最终改稿人。上传上一期简报、这周的更新日志和发布时间表。把上一期明确标成体例参考，防止里面的旧卖点被误抄进本期。

给项目一条可直接使用的目标，例如「周四下午交一份一页的产品更新简报，包含三条用户能感知的变化，每条附原始出处；所有对外发出的内容先由人确认」。想让团队在讨论里继续补充，可把 Teammate 加到 Slack 频道里。

第一次跑时，上传选好的项目资料就能开始。等发现每周总卡在同一种信息上，再接入相应工具。例如，如果发布日总在变，就接入团队使用的日历，并在项目里约定哪个日历条目代表最终时间。

![同事与两个 Teammate 讨论并实现绿色勾选表情](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/project-thread.jpg)

*图片来源：Perplexity 官方多人模式公告的产品界面图，2026-12-09。*

## 第二步，把交接写进岗位说明

两个智能体共用项目材料，但各领一份明确交付。资料员读原文，简报编辑处理表述。把接口约定成一张简短的变更表，后续有人补材料，编辑就知道哪几段要跟着改。

| 工位 | 可直接改写的任务指令 | 交付物 |
| --- | --- | --- |
| 资料员 | 读取这周的更新日志与规格，只收会改变用户操作的变化。每条写清版本、适用范围和出处。材料说法冲突时标明待确认。 | 变更表 |
| 简报编辑 | 从变更表选最重要的三条。分别写出谁会用到、能少做哪一步。保留出处，将未确认项留给项目负责人。 | 一页简报 |

在 Project 里先 @ 资料员，要求它把表写入共享项目，再 @ 简报编辑，指定这份表为底稿。后续可让资料员在表里留出「本轮新增」一栏，编辑按条改段落，前一版已经核定的措辞也更容易保留下来。

![品牌写手 Brand Writer 交出发布脚本，创意总监接手制作视频](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/brand-writer.jpg)

*图片来源：Perplexity 官方多人模式产品演示 Brand Writer 00:27.5 截帧，2026-12-09。*

交接时最好把变化说到读者能感知的程度。比如「Webhook 已可用」只是功能名；「完成导出后，系统可以通知你的应用，因此不用反复查询状态」才说明为什么值得写。适用版本或开放范围没有写清的，把问题退给资料员或工程同事。

## 第三步，在同一份稿里改，发之前由人拍板

模拟一次最常见的临时变更：周四上午，工程师把「所有付费客户」改成「仅企业客户」。请他上传新版规格并在项目中标出变化，@ 资料员更新那一行，再 @ 编辑同步改标题、导语和文末的开放说明。

![品牌写手根据同事反馈更新发布脚本（revised script）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/revised-script.jpg)

*图片来源：Perplexity 官方多人模式产品演示发布脚本修订（revised script）00:42.5 截帧，2026-12-09。*

这种改动往往只牵动几个词，却能改变读者对自己账号能否使用功能的判断。把针对同一条变更的原文、编辑稿和确认过程留在项目里，负责发布的人就能直接沿着交付物找到来龙去脉。

根据官方说明，共享项目中的进展和草稿对项目成员可见。Teammate 需要签字时，只把请求发给项目所有者。开工前就让最终能决定上线范围的人创建 Project，其他同事仍可在项目里补材料、改表述。

## 难题可以单独交给 Multiagent

多人 Project 和 Multiagent 都涉及多个智能体，分工由不同的人发起。共享 Project 里，团队给不同 Teammate 设定长期工作和工具。Multiagent 则是一次高强度任务的运行档位，由领队把问题分给不同前沿模型，再把调查结果汇成一份回答。

每周简报两名 Teammate 足够起步。如果某周碰上难定的发布时间，要同时分析竞品发布、客户迁移窗口和支持团队的排班，如果账号已开通 Multiagent，可以单独用它做一次研究，再把结论带回常用 Project，让原来的编辑流程接着走。

两名 AI 同事能省下多少时间，取决于交接是否明确：一份带出处的变更表、一份持续更新的稿件，以及一个知道何时定稿的人。

## 来源

- [Perplexity 官方多人模式公告](https://www.perplexity.ai/uk/hub/blog/multiplayer-teammates)
- [Perplexity 官方发布与产品演示](https://x.com/perplexity_ai/status/2130710782535249963)
