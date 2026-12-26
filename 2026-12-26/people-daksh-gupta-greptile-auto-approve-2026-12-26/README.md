---
title: "AI 给了满分，谁按合并键？Greptile CEO 的顾虑"
date: "2026-12-26"
weekday: "星期六"
slug: "people-daksh-gupta-greptile-auto-approve-2026-12-26"
category: "people"
description: "Greptile 联合创始人 Daksh Gupta 谈客户如何先用上自动合并，以及另一位 AI 为什么会放大误报的代价。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261226-gupta.png"
batch: "evening"
cover_style: "data-viz"
---

# AI 给了满分，谁按合并键？Greptile CEO 的顾虑

卖 AI 代码审查工具的 Daksh Gupta 发现，客户比他更敢放手。按他的回忆，早在 Greptile 推出相应功能之前，就有客户把它接进了自己的自动合并流程。

## 要点速览

- 北京时间 12 月 25 日上线的 Latent Space 访谈里，Gupta 把「自动合并」纠正为「自动批准」。具体客户、使用范围和配置暂未证实。
- 他愿意让低风险改动走快些，现阶段反对 Greptile 自动批准高风险改动。让银行自动合并资金流改动仍是愿景。
- 自动批准还在 Beta 阶段。即便只批准拿到 5/5 的改动，不设风险上限时，最高风险等级 Critical 也在许可范围内。
- 12 月 23 日公布的 v6 分批开放。厂商自测的找错成绩目前未见独立复测，不能拿来推算一次合并有多安全。

## 主持人追问了一个按钮

节目快到一小时时，主持人追问了一个细节。客户让 AI 自动合并代码，究竟是 GitHub 等各项检查通过后动手，还是 Greptile 得到了额外的权限？

“So actually auto approve is the right word.”

Gupta 在 59 分 53 秒开始的这轮问答里改了口，「所以其实说『自动批准』才准确。」

要读懂这处改口，可以想象有人想给购物网站改一行字。他先递交一份修改提案，程序员叫它 PR。接下来，一句「我同意」究竟管多大用，取决于它落在哪个地方。

| 动作 | 实际发生了什么 |
| --- | --- |
| 评论 | 留下意见，作者可以解释或修改 |
| 批准 | 审查者正式表示同意，能否算一票由规则决定 |
| 合并 | 这组改动进入目标分支，何时上线另有安排 |

![GitHub 审查窗口里的 Comment、Approve 和 Request changes 选项](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/evening/20261226-evening-approve.png)

*图片来源：GitHub Docs，2026-09-09。*

按 GitHub 的常规自动合并规则，仓库先要启用这项功能。对一份打开了自动合并的提案，必需的审查和状态检查都通过，平台就能把它并进去。

假如团队规定必须有负责人签字，机器人点头以后，提案还得等。如果团队已经允许机器的批准生效，其他条件又都满足了，最后这一票就可能让代码直接进主分支。

![GitHub 中仍缺审查批准时的自动合并菜单 Enable auto-merge](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/evening/20261226-evening-merge.png)

*图片来源：GitHub Docs，2024-05-20。*

这也解释了为什么同一套工具，在两家公司手里差别会很大。GitHub 自家的 Copilot 审查默认不计入必需批准，适用的设置允许团队开启计票。只想听建议的团队可以先保留默认值。

## 两次走在产品前面的客户

Gupta 是 Greptile 的联合创始人兼 CEO。节目在北京时间 2026 年 12 月 25 日 03:22 上线，录制早于 v6 发布，具体录制日没有公布。

他回忆，公司起初做了个能让人向陌生代码库提问的工具。2024 年夏天，接口刚开放，伦敦一家医疗科技公司的开发者就拿它搭了个机器人，专门审查别人交来的代码。

你问一句「这个函数在哪儿用」，助手得顺着项目去找。换成「这次修改会让谁出错」，它也得找到那些地方，再判断旧用法还成不成立。

04:46，Gupta 谈到代码越写越多，验证代码似乎成了主要瓶颈。他在节目里说，“it seems like validating the code seems to be the primary bottleneck.”

写代码的助手知道自己想解决哪个问题，另找一个审查者，可以让它从受影响的地方反过来读。

一小时后，他又说起客户抢先动手的事。按他在 1:12:24 的回忆，有些团队很早就根据 Greptile 的结果自动合并。哪些客户、从何时开始、哪些改动能过、怎样设置，暂未证实。

即便团队把合并键留给人，机器人发出去的一条评论，也可能已经让代码变了样。

## 收到误报的，可能是另一个 AI

“False positives matter more than people think.”

08:14，Gupta 说，误报比人们以为的更重要。十几秒后他解释了原因。

“Agents indiscriminately will resolve every single finding.”

他担心的是那种不加区分、每条意见都去处理的智能体。一个程序员读到不合理的建议可以直接跳过。换成自动改代码的助手，这条评论可能会变成下一份修改提案。

![GitHub 文件差异旁的逐行评论框与 Add comment 按钮](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/evening/20261226-evening-comment.png)

*图片来源：GitHub Docs，2024-05-20。*

举个假设的例子。商店允许顾客把购物车里的商品数量改成零，意思是移除。审查机器人说「数量必须大于零」，写代码的助手照办，把最小值改成了 1。

代码多了一道限制，顾客却删不掉最后一件商品了。要识破这条误报，得知道用户点减号时，产品答应过他什么。光盯着数字有没有越界，很容易觉得这条建议挺周到。

Gupta 在 1:13:41 讲的 Grep Loop 就把两端接了起来。审查方报出问题，写代码的一方提交修改，审查方再读一遍。每一轮都可能修掉真问题，也可能把误会留在代码里。

## 审查拿了 5 分，风险可以有多高

12 月 23 日，Greptile 宣布 v6 会组合多个模型找错，发布时只有部分客户可用。节目中关于新版的补充来自主持人，访谈录制在先。

公司公开的 Validation Bench v0.1 收录了 36 个开源仓库的 168 份提案，共 1,046 个问题。按厂商自测，重度和严重问题里，Base 找出 69.8%，Apex 找出 83.3%。

这里的分母是已知的那批重度和严重问题。你手里这份拿到满分的提案还有多大概率藏着错误，是另一个问题。公开方法方便别人重跑，目前未见独立复测。

“I think high risk changes should not be auto approved by Greptile.”

在 1:00:56 开始的这段话里，Gupta 说，他认为现阶段不该让 Greptile 自动批准高风险改动。他提到了计费和资金流。片头谈到让受严格监管的大银行也能自动合并资金流改动，那是他的远期目标。

产品给团队留下的权限比这句建议宽。自动批准仍是 Beta，要求审查拿到 5/5 且未发现问题。风险等级另算，不设上限就按 Critical 处理，连最高风险的改动也可能获批。

第一次用，可以先挑帮助页的排版修改，只让 AI 留言，让熟悉产品的人判断建议值不值得采纳。以后想试自动批准，先把风险上限设成 Low，涉及收款、退款的地方继续要求人审。

在购物车那条「最少买一件」的建议面前，最有用的审查意见，可能来自那个记得零代表删除的人。

## 来源

- [Latent Space 原节目及音频](https://latent.space/p/the_death_of_human_code_review_greptile_ceo_daksh_gupta/)、[节目方逐字字幕，时间按播客音轨](https://rss.beehiiv.com/podcasts/transcriptions/01a2a975-912c-7d6b-81a1-15fcc13107c0.vtt)
- [Y Combinator 创始人档案](https://www.ycombinator.com/companies/greptile)
- [Greptile v6 公告和评测方法](https://www.greptile.com/blog/greptile-v6)、[自动批准设置](https://www.greptile.com/docs/code-review/auto-approve-prs)
- [GitHub Copilot 审查规则](https://docs.github.com/en/copilot/concepts/agents/code-review)
- 界面原图来自 [GitHub Docs](https://github.com/github/docs/blob/main/LICENSE)，依 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 使用，未改动内容。
- [GitHub Docs 原图所在页，GitHub 审查窗口里的 Comment、Approve 和 Request changes 选项](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [GitHub Docs 原图所在页，GitHub 中仍缺审查批准时的自动合并菜单 Enable auto-merge](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request)
- [GitHub Docs 原图所在页，GitHub 文件差异旁的逐行评论框与 Add comment 按钮](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request)
