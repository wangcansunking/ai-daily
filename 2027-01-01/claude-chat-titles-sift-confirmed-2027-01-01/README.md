---
title: "Claude 确认误传聊天标题逾两年，官方道歉"
date: "2027-01-01"
weekday: "星期五"
slug: "claude-chat-titles-sift-confirmed-2027-01-01"
category: "big-tech-models"
description: "Claude 网页和桌面端把聊天等标题误传给反欺诈商；一行标题有时就含有提示词原话。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20270101-claude-chat-titles-sift-confirmed-2027-01-01.png"
batch: "evening"
cover_style: "minimal-still-life"
---

# Claude 确认误传聊天标题逾两年，官方道歉

你让 Claude 帮忙想一份收购方案，聊天关掉了，侧栏里却还留着一行标题。1 月 1 日，Anthropic 确认，Claude 网页端和桌面端曾把聊天、项目和 Artifact 的标题误传给反欺诈服务商 Sift，时间跨度超过两年。争议起初来自研究者在桌面端公布的样本，官方披露把范围扩大到了网页。

## 要点速览

- 误传的 Claude 网页端和桌面端标题，涉及 2024 年 6 月至 2026 年 12 月，覆盖所有订阅方案。
- 聊天标题可能逐字引用提示词；部分页面地址可能带着提示词，部分已授权定位的手机用户还可能涉及设备位置。
- 工程负责人 Rahul Patil 道歉，承认对外沟通太慢，承诺检查供应商和 Anthropic 自己的数据收集。
- 官方建议手机端升级、网页刷新、桌面端重启；正在修复和配合删除，并不表示旧数据已经撤回。

## Claude 误传的标题里，可能就有你写过的话

北京时间 1 月 1 日 10:04，Claude 帮助中心披露：Sift 收到了聊天、项目和 Artifact 的标题。Artifact 是 Claude 把代码、文稿等内容放到对话之外单独展示的产物。这次公告说的是这些产物的标题，不是说它们的内容都被传了过去。

![Claude 帮助中心披露误传标题和有限情况下的移动位置](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-evening-claude-help.png)

*图片来源：Claude 帮助中心。*

Claude 通常会自动写一行短摘要当标题，用户也可以自己改。Anthropic 特别指出，标题有时会逐字引用提示词。举个虚构例子：聊天列表里要是出现「给北港收购案草拟报价」，看到这一行的人用不着读谈判过程，也知道有这么一件事。

给代码产物起名时，你可能会写清功能或项目，好让团队之后找得到。「结算页原型」没透露多少，把还没官宣的产品代号添进去，就多了一条别人原本不知道的消息。

页面地址同样不只是一串导航字符。带预填提示词的链接，可能把提示词放进网址；Claude Console 的地址有时还含有搜索文字、用量筛选条件，或分享的 Playground 链接所带的提示词开头。打开网页控制台和程序通过 API 发出请求，是两个不同的入口。

## Anthropic 道歉：用户先从别处知道了

帮助中心发文 20 分钟后，Anthropic 工程负责人 Rahul Patil 用公司的 X 账号发帖道歉。他说，团队过去几天复查隐私与反欺诈系统时发现了错误；一周内披露的两起隐私事件，用户很可能先在别处读到。他承认公司的沟通太慢。

![Rahul Patil 在 Anthropic 的 X 账号就 Claude 隐私事件道歉](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-evening-claude-apology.png)

*图片来源：Anthropic 的 X 原帖，2027-01-01。*

截至当天约 14:00，记者记录的道歉帖已有约 180 万浏览、3,900 条回复。Hacker News 上，更早那条研究者样本帖拿到 1,349 分。路透、IT 之家和 Unite.AI 随后分别跟进，报道的重点从社区发现转向了公司承认的范围和补救措施。

Sift 是 Anthropic 用来识别虚假账号和欺诈的供应商。Anthropic 说，供应商不需要收到这么多数据，并转述 Sift 的保证：不会用这些标题训练模型，正在配合从其系统删除相关数据。这里的保证来自 Anthropic 披露。

![Sift 官网页面宣传反欺诈服务的品牌图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-evening-sift.png)

*图片来源：Sift 官网。*

Patil 承诺公布用户隐私原则、排查全部供应商关系并报告发现，也要检查 Anthropic 自己在收集什么、去掉不需要的部分。他还说会增加负责这块的人员与基础设施投入。

![Sift 产品宣传图展示工作流、人工决策和拒付指标卡片](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-evening-sift-platform.webp)

*图片来源：Sift 平台产品页。*

## 从 Claude 桌面端的一个样本，到网页端的两年多

12 月 29 日，Claude 桌面端已因名为 Umber Finch 的旧设备检查陷入争议。12 月 31 日，研究者 David Bellamy 公布桌面端发往 Sift 的样本，Hacker News 随即出现讨论。一个客户端上看到的流量，当时还回答不了其他入口有没有发、发了多久。

到 1 月 1 日上午，Anthropic 的披露才给出了分产品的时间范围：同样叫 Claude Code，从网页打开、从 Claude Desktop 打开和从终端启动，不能归为一类。官方列出的标题误传范围如下：

| 入口 | 涉及的标题数据时段 |
| --- | --- |
| Claude 网页、Claude Desktop | 2024 年 6 月至 2026 年 12 月，所有订阅方案 |
| Claude Code 网页 | 2026 年 1 月至 5 月 |
| Claude Desktop 内的 Claude Code | 2026 年 1 月至 12 月 |
| Claude Duet 网页、桌面 | 2026 年 9 月至 12 月 |

同一个人在终端写代码，转头也可能开 Claude 网页讨论需求。官方说终端里的 Claude Code CLI 没有发送标题；这句话只回答了终端这一条路径，不能替同一批人用的网页或桌面客户端回答。

公司还把 Claude API、Amazon Bedrock、Google Vertex AI、Microsoft Foundry、第三方模式下的 Claude Desktop 和 Claude for Government 列为没有发送标题的入口，并称没有分享 API 请求或响应。

移动端的位置另算：如果用户给过 Claude 手机应用定位权限，Sift 可能通过 2025 年 9 月至 2026 年 7 月发布的应用版本收集设备位置。这里说的是一段时间内发布的版本，不是在说这段时间里打开过 Claude 的每部手机。

## 今天用 Claude，该刷新哪一端？

Anthropic 给出的操作很短：iOS 或 Android 上把 Claude 更新到 **1.260709 或更高版本**；用网页端 Claude 或 Claude Duet 的，刷新还开着的标签页；用 Claude Desktop 的，完全退出再打开。

如果团队同时买了订阅、接了 API，有人还用终端写代码，可以先分清平时的活在哪个入口做。看账单只能知道买了什么，分不出同事是在网页里开项目，还是由内部工具调用 API。手机也要按手机端的版本处理，电脑重启不会替手机完成更新。

以上操作针对现在用的客户端，不会把此前已经传给供应商的记录收回来。若要判断哪些工作可能出现在标题里，可以先想想平时会不会把客户名、内部项目代号直接放在对话开头，或用它们给项目与产物命名。

Anthropic 称未分享完整聊天；「所有订阅方案」不等于每个账号都受影响，人数和删除是否完成均未核实。Umber Finch 的拟议集体诉讼是另一件事，相关指控尚未证实。

这次最值得记住的细节是：聊天记录的第一行，有时已经足以说出你正在做什么。

## 来源

- [Claude 帮助中心：数据误传范围与更新指引](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)
- [Anthropic 工程负责人道歉原帖](https://x.com/AnthropicAI/status/2138823724597948788)
- [Hacker News：研究者样本讨论](https://news.ycombinator.com/item?id=51130170)
- [Sift 官网](https://sift.com/) · [反欺诈平台产品页](https://sift.com/platform/)
- [路透报道，经 The Hindu BusinessLine 转载](https://www.thehindubusinessline.com/info-tech/anthropic-to-audit-data-practices-vendor-ties-after-privacy-incidents/article71878943.ece)
- [IT 之家](https://www.ithome.com/1/050/742.htm) · [Unite.AI](https://www.unite.ai/anthropic-cto-apologizes-for-claude-privacy-lapses-and-launches-audits/)
- [Umber Finch 诉状资料页](https://www.hallattorneys.com/dockets/anthropic)
