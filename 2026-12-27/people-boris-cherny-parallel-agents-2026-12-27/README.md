---
title: "Claude Code 创建者：写一行用不着 10 个 AI"
date: "2026-12-27"
weekday: "星期日"
slug: "people-boris-cherny-parallel-agents-2026-12-27"
category: "people"
description: "Boris Cherny 把并行会话交给 Claude 管，却把目标和取舍留给团队。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261227-ev-agents.png"
batch: "evening"
cover_style: "data-viz"
---

# Claude Code 创建者：写一行用不着 10 个 AI

让 AI 写一行代码，开十个助手会更好吗？Claude Code 创建者 Boris Cherny 的回答很干脆，「It doesn’t need 10 agents.」这活用不着十个智能体。

他自己却常在能同时调度多个助手的 Projects 里写程序。

## 要点速览

- 北京时间 12 月 21 日刊出的 Lex Fridman 第 507 期文字稿里，Cherny 估计自己约九成编程在 Projects 里完成。这是个人自述，未经独立验证。
- 他认为，能拆开的迁移工作有机会更快做完，结果质量未必提高。节目里的工期对比是假设，团队工作方式也来自他本人的描述。
- 多开会话会多用额度，独立工作目录也会遇到合并冲突。本文未实测账户资格、界面或费用，开放范围以当期产品文档为准。
- 谁来确定目标、审阅结果、决定上线，依然是团队要回答的问题。

## 写代码的人，先把管窗口的活交了出去

主持人问他，平时最常怎么用 Claude？

00:18:47，Cherny 回答，「So for my coding, probably 90% I do in Projects.」就他自己的编程而言，大约九成都在 Projects 里完成。

这里的 probably 很要紧。这是个人估计，未经独立验证，不能据此推算团队采用率或 AI 生成的代码占比。

![Boris Cherny 与 Katelyn Lesse 同场参加 Lex Fridman Podcast 第 507 期](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-ev-agents-podcast.jpg)

*图片来源：Lex Fridman Podcast 第 507 期节目缩略图，2026-12-20。*

节目官网按美国东部时间标为 2026 年 12 月 20 日，官方文字稿换算到北京是 12 月 21 日。与他同场的还有负责 Claude 平台工程的 Katelyn Lesse。下文时间码沿用节目视频版。

Cherny 说的是桌面应用 Code 标签下的 Projects。他喜欢它，因为 Claude 会把工作分给其他 Claude，省得他自己管那些同时跑着的会话。

想象一下，你要让一款购物应用停用旧接口。网页版有人改，手机端也有人改，后端还得保留一段时间的兼容。三个窗口里，哪一个已经跑完测试？哪一份修改得先合进去？

Anthropic 在 9 月 17 日介绍新版 Projects 时，恰好给过一个停用旧接口的例子。把几个代码仓库接进同一项目，Claude 可以按仓库分出线程，各自改调用、跑测试、发起合并请求，再提示合并次序。

![Projects 的 Start 按钮和三项建议，用户可分别启动或同时开始](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-ev-agents-start.png)

*图片来源：Anthropic，2026-09-17。*

上图是发布时的界面，三项建议各有启动按钮，也能一次启动三个线程。下图取自同一篇公告的演示动画，主对话旁边能看到单独委派出去的工作。

![Projects 主对话旁的邮件和旧功能处理线程（Threads）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-ev-agents-threads.png)

*图片来源：Anthropic，2026-09-17。*

OpenAI 在 2 月 2 日推出 Codex 应用时，就介绍了并行线程和 Git 工作树。工作树让同一个仓库有几份独立的工作目录，互相不用抢正在编辑的文件。

区别在于，人把任务拆好以后分别交出去，和人说出「停用旧接口」这个目标、再让工具提出分工，自己要盯的细节不一样。后者省下的可能是不断切换窗口、给下一位助手复述进展的时间。

## 一行代码和一整套旧系统，差在哪儿？

到了 00:58:47，Cherny 谈起一个常见误解，碰到问题就多派几个 Agent，事情自然会变好。开头那句「用不着十个」，说的正是一个助手足以完成的小事。

他随即把题目换成了把一套 COBOL 代码迁到 Java。假如不同模块能各自改写，各自拿原先的输入和输出作对照，就有机会把原本前后排队的工作放到同一段时间里做。

00:59:23，他补了一句，「It might just be in the speed.」差别可能仅仅在速度上。他随后拿一天和六个月作假设，节目没有给出一项实际迁移工程的计时结果。

回到旧接口的例子。哪些能拆，哪些得等？

| 手头的工作 | 可以先动手的部分 | 还在等谁 |
| --- | --- | --- |
| 摸清旧接口的用处 | 网页和手机端各查调用位置 | 各自汇总即可 |
| 改写请求 | 各端按约定改代码 | 后端先定新字段含义 |
| 关闭旧入口 | 先列出还在使用它的版本 | 负责人确认旧版本如何处理 |

假如手机用户还在用上个月的版本，今天刚改好的代码帮不到他们。多个助手可以同时找出旧调用，却无法替团队决定，要不要逼老用户今天升级。

Fridman 追问，几个助手一起想，会更聪明吗？

01:00:54，Cherny 提到能用上更多词元，也提到「context windows that are separate」，即彼此独立的上下文窗口。

一个助手先认定问题出在后端，另一个没见过这份判断，就有机会沿手机端单独查下去。

独立思考仍可能得出同一个错误答案。按他的观察，多数时候更明显的收益是少等一会儿。这是经验判断，节目没有提供同条件对照实验。

## 代码都写完了，团队还在等什么？

12 月 21 日，Cherny 在署名长文《We are entering the software singularity》里回忆，Claude Code 团队最初按半年排计划。

第一份做了四到六个月，第二份两到三个月，接下来一份只用了一个月。

他写道，「As a team we set a goal, agree on a shared approach」。团队先定目标、商定共同做法，再让个人和小组决定实现路径。

他列了三件更难说清的事。产品究竟解决谁的问题，系统大体怎么搭，又拿什么证明最初的设想成立？

按他的自述，大型基础设施工程、牵涉很多用户或团队的改动仍可能耗时很久。他把不少延误归于跨部门协调和公司流程。

Stripe 在 2 月 9 日介绍内部编程助手 Minions 时，也写到了工程师同时启动多个任务。

一次典型流程从 Slack 消息开始，最后交出通过自动检查、等人审阅的合并请求。后面的审阅和上线决定依然有人负责。

想知道自己的工作值不值得拆，可以在练习仓库试一轮，不接生产服务。

1. 先让一个助手找出旧接口的所有调用，记下从开工到读完报告的时间。
2. 从同一版本重来，网页和手机端各派一个助手，只读查找，最后把两份清单合在一起。
3. 比较漏掉的调用、重复项、总用时和额度消耗，把自己合并清单的时间也算进去。

多开线程会额外消耗额度，隔离目录也不能消除合并冲突。本文未上手核实账户资格、当前界面和费用，具体订阅范围以当期文档为准。

决定再开一个助手前，先试着说清它能独立交回什么，以及谁在等这份结果。

## 来源

- [Lex Fridman 第 507 期节目](https://lexfridman.com/boris-cherny-katelyn-lesse/)
- [带时间码的官方文字稿](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/)
- [节目视频 · 多智能体讨论](https://www.youtube.com/watch?v=Ghu6Od2nCuA&t=3527)
- [Boris Cherny《We are entering the software singularity》](https://borischerny.com/ai/2026/12/21/software-singularity.html)
- [Anthropic 介绍 Projects](https://claude.com/resources/articles/projects-redesigned)
- [OpenAI 介绍 Codex 应用](https://openai.com/index/introducing-the-codex-app/)
- [Stripe 工程团队介绍 Minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
