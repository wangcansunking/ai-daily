---
title: "Poteto 谈 PR 数：拿来找经验，别拿来打分"
date: "2026-12-17"
weekday: "星期四"
slug: "people-poteto-pr-count-2026-12-17"
category: "people"
description: "从 Shopify 的双轴图谈起，Poteto 解释了如何从交付量找到值得向同事学的本事。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261217-poteto.png"
batch: "evening"
cover_style: "magazine-collage"
---

# Poteto 谈 PR 数：拿来找经验，别拿来打分

Lauren Tan（Poteto）9 月在 X 上自称，此前一个月把 2,500 个 PR 交付到生产环境。看到这样的数字，工程负责人该先问什么？

报出这个数字的 Lauren Tan，网名 Poteto，12 月 17 日在 X 上谈起了数 PR 这件事。她想知道，一个人如果真能又快又稳地做完项目，团队还有什么大活不敢接？

## 要点速览

- 北京时间 12 月 17 日 11:07，Poteto 建议工程负责人找出交付量异常的人聊一聊。用 PR 数给个人打绩效分，超出了她的建议。
- 引发讨论的 Shopify 双轴图由 Jean-Michel Lemieux 个人发布，未见官方底表。右轴末点低于峰值，不能据图推算黑五或全部事故表现。
- 2,500 个是她自报的个人数字，11,000 个是她自报的团队数字。两者都缺少可独立核实的统计明细。

## 让一位老工程师等了 35 年的图

12 月 16 日上午，Shopify 的 Jean-Michel Lemieux 发了一张图。他说，自己干软件这行 35 年，一直梦想见到这样的图。

![Shopify 每周合并量与四周滚动事故率完整双轴图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-pr.jpg)

*图片来源：X：Jean-Michel Lemieux，2026-12-16。*

橙色虚线读右轴，单位是每周合并多少千个 PR。PR 是开发者请求把一组改动并入代码库的记录。图的右侧，橙线一度冲过每周 7 万个，收尾时又落了下来。

蓝色实线对应左轴。它只算标为 Bad 和 Worst 的两档事故，按事故创建周统计，图上显示每万个合并 PR 对应的事故数，按四周滚动计算。图上最后一个标注是 0.08。

图上，后段的每周合并量整体更高，Bad 和 Worst 两档事故的每万合并 PR 四周滚动比率整体更低。两条线都有波动，蓝线也不是事故总数。

假设某团队一个月合并一万个 PR，发生两起事故。下个月合并四万个，发生四起。每万 PR 的事故数从二降到一，值班工程师接到的事故却翻了倍。

这个算例与 Shopify 的实际事故数无关。Lemieux 发的是个人图表，未见官方底表，两档事故的划分有没有变、最后一周是否完整，都无从确认。

因此，不能拿右轴末点当峰值，也不能用两条线推算黑五期间或全部事故的表现。至于 AI 在其中起了多大作用，图里甚至没有一条线记录使用量。

## 榜首的人，可能省掉了哪一步

第二天，Poteto 引用了这张图。她在主帖里用了一个很具体的短语，「start conversations with outliers」，找那些明显偏离常态的人谈谈。

她举的那个人既交了更多 PR，也完成了更多项目，成品还得经得起细看。只把合并记录导出来排个序，后两件事一件也看不出来。

回复里，Leo Vance 提醒，同一个排在前面的人，可能最会交付，也可能跳过了审查。William Huster 又追问了一层，凭什么假定每份 PR 都有用？

拿一次结账改版来说，两个人各合并了十份改动。一个人修好了支付超时后的重复扣款，另一个人反复调整按钮间距。仅凭那两个「十」，连该请谁来分享经验都很难决定。

如果负责支付的工程师能在几分钟内重放一次超时，谈话就有了方向。让他演示一次失败请求怎样重放，问问隔壁团队能否复用这套工具，比请他分享一天开几个 PR 更有用。

## 从 2,500 到 11,000，中间换了主语

Lauren Tan 参与 React Compiler 开发，也是 pstack 的作者。她曾在 X 上晒出两份交付记录。

| 发帖时间（北京时间） | 她说的上个月 | 范围 |
| --- | --- | --- |
| 9 月 21 日 | 2,500 个 PR | 个人交付到生产环境 |
| 11 月 10 日 | 11,000 个 PR | Grok @Bot 团队交付 |

第二个数字出现在 AI Engineer 的演讲预告里。她认为团队在这个过程中保持了代码质量。具体起止日、机器人贡献怎么算、多少次合并对应一次部署，都没有独立底表可查。

![Lauren Tan 在 AI Engineer CODE 主舞台展示倒金字塔](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-tan.jpg)

*图片来源：AI Engineer，2026-11-11。*

当地时间 11 月 11 日，她在 AI Engineer CODE 大会上讲了《All Code Is Slop (Except Mine)》。台上的投影片画着一个倒金字塔，和她此前在 X 上贴出的图相呼应。

她在 10 月连发的几条帖子，恰好解释了这张图的来历。

## 如果明天把整个应用重写一遍

10 月 8 日，Poteto 提出一个思想实验。假设把应用交给 Agent，全程不插手，多久能重写完？她把这个时间叫 TTR，还特意提醒，别真的拿它给不同项目排名。

假如你答「多久都不敢上线」，理由可能是没办法证明新旧应用在用户眼里行为一致。这个缺口今天就会拖慢一次小改动，根本不用等到重写那天。

10 月 13 日，她写道，「your codebase is a form of memory to agents!」代码库本身就是 Agent 的一种记忆。项目里散落着十种超时处理办法，新来的助手也会照着其中一种抄。

10 月 17 日，她给出了纠错时分配精力的顺序。

![从代码库到人工审查的倒金字塔（inverse pyramid）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-pyramid.jpg)

*图片来源：X：Poteto，2026-10-16。*

倒金字塔最宽的一层是代码库。继续用支付举例，可以把重试收进一个共用入口，让调用方必须提供能识别同一笔订单的标识。

下一层是静态分析，拦住绕开共用入口的写法。再往下才轮到文字说明，最后留给人工审查。每次都靠同事在评论区提醒「别重复扣款」，人就得永远守在最窄的那一层。

12 月 17 日，Poteto 把这个想法推到极端。Poteto 说，即使平时没打算交付数千个 PR，能有把握地做到、又能保持质量，也会让一些原本可能不考虑的项目进入视野，比如由一名工程师独自用另一种语言重写整个应用。

这是她设想的项目。据 Shopify 工程团队 12 月 8 日披露，Rust 渲染器迁移通过了超过 3.4 万项规格测试，还与 Ruby 版本进行了逾 10 亿次线上比对。

下次有人提议把整个应用重写一遍，最值得借来的经验，或许就是他们怎样让新旧两套程序对着同一份输入交卷。

## 来源

- [Poteto 12 月 17 日原帖](https://x.com/poteto/status/2133398629218210138)
- [Lemieux 图帖](https://x.com/jmwind/status/2133007274528379291)
- [Poteto 9 月自述](https://x.com/poteto/status/2102050467505430555)
- [TTR 原帖](https://x.com/poteto/status/2107913381751730352)
- [代码库与记忆](https://x.com/poteto/status/2109699980248408574)
- [倒金字塔](https://x.com/poteto/status/2111133080526495985)
- [团队数字与演讲预告](https://x.com/poteto/status/2119841446308221152)
- [AI Engineer 场次](https://ai.engineer/code/2026/talks/lauren-tan)
- [React 团队](https://react.dev/community/team)
- [pstack 作者说明](https://github.com/cursor/plugins/blob/main/pstack/README.md)
- [关于有效改动的质疑](https://x.com/whusterj/status/2133407287196754103)
- [关于审查的回复](https://x.com/leovancex/status/2133410596305637672)
- [Shopify 工程博客](https://shopify.engineering/rust)
