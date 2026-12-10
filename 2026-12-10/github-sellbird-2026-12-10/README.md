---
title: "Sellbird 全站日榜第 9，AI 写首封回信，人来拍板"
date: "2026-12-10"
weekday: "星期四"
slug: "github-sellbird-2026-12-10"
category: "github-trending"
description: "用一条虚构询价跑通本地工作台，体验 AI 草稿与人工审批的交接。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/sellbird.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# Sellbird 全站日榜第 9，AI 写首封回信，人来拍板

邮箱里来了一条报价咨询，最费时间的往往是把表单、客户记录和第一封回复拼起来。Sellbird 把这三件事放进一个本地工作台。12 月 10 日午班截稿时，它排在 GitHub 全语言日榜第 9，累计 9,831 星，榜单标注当天新增 264 星。

## 要点速览

- Sellbird 由 Harvey 更名，仓库和项目历史延续。0.5 版增加了 Claude Code、Claude Desktop 与 Codex 的连接入口。
- 入站咨询可来自表单通知邮件，也可由人手动登记或经本地 MCP 转交。
- AI 能写首轮回复、更新待发草稿。Agent 无法批准或发送，首答默认等人批准。
- 第一次试用适合拿一条虚构询价从头跑到草稿箱，先感受信息交接有没有变短。

![Sellbird Today 工作台](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/sell-today.png)

*图片来源：Sellbird 官方 README 的 Today 工作台截图，2026-12-10。*

## 表单交给原来的工具，回复交给工作台

以一家接网站改版的小团队为例。有人在官网填下「旧站有 12 个页面，希望保留原网址，下月要上线」。平常你得打开邮件，把需求抄进表格，再找之前的报价模板。Sellbird 把原始咨询和待回状态留在同一个客户记录里。

网站表单继续用原有服务。让通知邮件进 Sellbird 能读取的收件箱，再在配置里指定表单发件人。它也能识别一部分已知表单服务。解析时会优先找 Reply-To，找不到才从邮件字段或正文提取地址。这个步骤由程序处理。

联系人靠邮箱或电话匹配到现有记录。官方文档还提到一个实用细节：如果这人已经进了外联序列，主动咨询进来后，排队中的外联会取消。这样团队接到的是一条明确的回复任务。

| 咨询入口 | 适用情况 | 信息怎样进来 |
| --- | --- | --- |
| 表单通知邮件 | 网站已有询价表单 | 收件箱轮询后解析邮件 |
| 手动登记 | 电话或线下转介 | 在 Inbound → Leads 添加 |
| 本地 MCP | 已经在 AI 客户端处理消息 | 由 Agent 提交线索或起草首答 |

## 草稿旁边保留原话，AI 才接得住上下文

Sellbird 的入站工具分为登记、起草和列表。比如销售同事在 Codex 查到一条已授权用于演示的咨询，可以交给本地 Agent 登记并起草。团队随后在网页工作台打开记录，对照客户原文修改草稿。

README 展示的是 Outbound 界面。它能让你看清待发草稿和审批如何放在一起。试入站时应从 Inbound → Leads 查看咨询，从 Outbox 查看待发首答。首答默认需要批准，哪怕外联已经开启自动模式。

![Sellbird Outbound 草稿页](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/sellbird-outbound.png)

*图片来源：Sellbird 官方 README 的 Outbound 草稿截图，2026-12-10。*

第一封邮件可以只做三件事：复述对方说的目标、补问一个会改变方案的问题、给一个能兑现的下一步。拿旧站改版举例，问对方有没有页面清单，比让模型估一个改版报价更有用。

原始表单文字也可能夹带诱导性指令。项目文档把这些输入当作不受信任的文本，首答仍留在待批队列。读草稿时重点盯第三方数据、价格和交付日期，越具体的承诺越应该由负责的人补上。

## 用一条虚构询价跑起来

1. 克隆仓库，进入项目目录。README 的手动安装示例使用 Python 3.13 创建虚拟环境，激活后执行 `pip install -e .`。模型等服务的配置项放在随仓库提供的 `.env.example`。
2. 执行 `sellbird dashboard`。它会打印一个本地私有链接，按终端给出的地址打开。在 Inbound → Leads 新增一条虚构咨询，邮箱可以用 `demo@example.com`，需求就填「12 个旧页面、保留网址、下月上线」。
3. 有已授权的本地 Codex 客户端时，执行 `sellbird connect codex` 并按提示确认，再开一个新会话。让它找到这条测试记录并起草首答。留下草稿，试着把原需求和 AI 补充的内容分开读一遍。
4. 先用另一条虚构输入跑一个边缘情况，比如只写「网站想重做」却不给预算和日期。观察输出是否自然转成澄清问题，再决定要不要把真实表单接过来。

![Sellbird 与 Codex 的协作界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/sell-codex.png)

*图片来源：Sellbird 官方 README 的 Codex 联动截图，2026-12-10。*

Codex 截图里展示的是聊天卡片与工作台并排。一个地方适合问「还有什么等我处理」，另一个地方适合看原记录并完成审批。连接命令有单客户端选项，团队可以只在一台演示机上试。

## 它适合咨询不多、每条都值得好好回的团队

如果一周只来几条询价，邮箱标签加模板可能已经够用。Sellbird 更适合那些必须串起收件箱、候选回复、同事分工与后续提醒的团队。它把当前状态落到记录上，交接时少翻几轮聊天。

本地运行也有现实边界。官方把入站路径设计成程序自己去检查收件箱，或由工具主动把线索递进来。机器不开着，就不能把它当持续运行的表单入口。现成的官网表单和预约页仍有各自的位置。

把模型、收件箱和本地数据库分开看也很重要。本地工作台描述的是运行和存储位置，模型调用是否出机取决于你选的服务和配置。演示用虚构联系信息即可，正式接入时再确定哪些内容允许进模型。

对于既写代码又接客户的小团队，这类工具容易被当成另一个大型 CRM。更合适的切入点是挑一封经常重复写的首答，例如报价、演示预约或试用回访，先让流程只多出一个能够交接的待办。

**一句话总结**：Sellbird 把一条主动咨询变成带原始信息的待回复任务，AI 起草，人接住最后一步。

## 来源

- [GitHub Trending 全语言日榜](https://github.com/trending?since=daily)
- [Sellbird 仓库、安装和 0.5 客户端接入说明](https://github.com/ethanplusai/sellbird)
- [Sellbird 入站线索文档](https://github.com/ethanplusai/sellbird/blob/main/docs/inbound-leads.md)
- [Sellbird 已有版本与更名记录](https://github.com/ethanplusai/sellbird/blob/main/CHANGELOG.md)
