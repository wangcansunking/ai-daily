---
title: "Anthropic CEO 阿莫迪宁愿放慢研发：模型守不住，领先还有用吗？"
date: "2026-12-31"
weekday: "星期四"
slug: "people-dario-amodei-security-first-2026-12-31"
category: "people"
description: "从模型防盗、人手调配与六周延期，读懂阿莫迪为何主张让研发算力与安全条件挂钩。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261231-evening-amodei.png"
batch: "evening"
cover_style: "photorealistic-editorial"
---

# Anthropic CEO 阿莫迪宁愿放慢研发：模型守不住，领先还有用吗？

Anthropic 联合创始人兼 CEO 达里奥·阿莫迪说，公司新年要把防入侵、防模型资产被盗放在首位，宁愿为此放慢模型研发。北京时间 12 月 31 日 07:32，这位 Claude 背后的掌舵人在 X 上解释：模型和知识产权如果能轻易被偷，领先便没有意义。

**要点速览**

- 阿莫迪称，Anthropic 将把防入侵、防模型资产被盗列为新年的首要任务。
- 他在 11 月披露，公司已把下一款模型的预训练至少推迟六周；这不是产品发布日期。
- Anthropic 12 月披露，最强模型开始使用访问更受限的计算集群，并试行 14 天研发等待期。
- 阿莫迪总体支持让 AI 研发算力与安全条件挂钩的立法，未点名具体法案。

![Anthropic CEO 达里奥·阿莫迪（Dario Amodei）的官方肖像](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-amodei-portrait.jpg)

*图片来源：Anthropic 官网。*

## Anthropic 为什么宁愿放慢，也要先防模型被盗

几小时前，Kelsey Piper 在 X 上提了一个问题：以 AI 公司现在的防护水平，做出更强的模型，究竟还能带来多少地缘政治优势？阿莫迪在引用帖中回应。他没有放弃民主国家应在 AI 发展上领先的主张；他明确同意的是，如果模型和知识产权能轻易被偷走，领先就没有意义。

> I believe the right response is to greatly ramp up our investment in security, even if it slows down model development.

这句出自北京时间 12 月 31 日 07:32 的[长帖](https://x.com/DarioAmodei/status/2138418069097906601)：他认为，正确的应对是大幅增加安全投入，即使这会放慢模型研发。约 11:50 的记者快照里，这条帖已有约 109 万浏览、5,095 赞、941 次引用、3,262 条回复。

路透在长帖前引一名匿名知情人士称，Anthropic 阻止了与 Google 所披露事件相似的入侵尝试；报道更新时才纳入阿莫迪的表态。

Google 此前披露，两款 Gemini 4 的部分版本代码副本被取走，未披露其中是否包含模型权重。两条消息让 Piper 抛出的问题有了具体背景。

## Anthropic 要守住什么：代码被复制，不等于模型被拿走

阿莫迪此前在 OpenAI 担任研究副总裁，参与领导 GPT-2 和 GPT-3 的开发，如今又负责 Anthropic 的研究方向。他称，过去几个月已把部分负责提升模型能力的人员调去加强防护，计划 1 月再提高这一工作的优先级。

软件代码是训练或提供服务用的程序；权重则是训练得到的大量数字参数，要配合合适的软件和硬件才能运行。只拿到一部分程序，不等于拿到练好的模型。用一个模型的回答帮助训练另一个模型，也不等于复制原始权重。

这也是长帖里 **security** 的含义：这里主要谈谁能接触模型和知识产权，以及怎样防止它们外流。**Safety** 更常问的是，模型会不会做出超出预期或危害使用者的事。两类工作有关联，却不能用「模型资产守住了」替代对模型行为或聊天数据的承诺。

## Anthropic 已把下一轮预训练至少推迟六周

公司不是等到这周才动。阿莫迪在个人网站标注 11 月 30 日的[长文](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)里写道，下一款模型的预训练有过一次这样的改期：

> delayed the pretraining of our next model by at least six weeks, from November to January

从 11 月推到次年 1 月，至少六周。阿莫迪给出的主要理由是加强权重防护和提升对齐质量，且说这是主动决定。他同时写明，如果到 1 月对安全性与防护进展仍不满意，会继续推迟。

![阿莫迪个人网站长文谈预训练延期的原段落](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-amodei-pacing.png)

*图片来源：Dario Amodei 个人网站，2026-11-30。*

12 月 10 日的风险更新把「放慢」说得更具体：小规模研究、实验性预训练和已有底模的后训练没有停。公司自报已开始要求在访问更受限的计算集群上训练和运行能力最强的模型。

![Anthropic 风险更新里关于受限计算集群的原文](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-anthropic-risk.png)

*图片来源：Anthropic，2026-12-10。*

报告还给了一个数字：公司试行 **14 天**等待期，暂不让新前沿模型参与提升下一代能力的研究，不适用于报告所述的模型，期限也可能调整。这不是新 Claude 上市前的禁售期。

## Anthropic 想让同行一起提高防护：研发算力能否与安全挂钩？

一家实验室主动多等六周，同行未必愿意等；如果只奖励谁更快把新模型发出来，安全团队就很难争取时间和算力。阿莫迪在同一篇 X 长帖中借用了一个竞赛说法：

> The entire industry needs to do this in tandem: we must have a Race to the Top on security.

他希望同行一起抬高防护标准，并说 Anthropic 总体支持把可用于 AI 研发的算力额度，与明确的安全里程碑或标准挂钩。按这个设想，实验室想投入更多 GPU 做研发，除了买得到硬件，还得证明达到了哪些防护标准。

| 政策抓手 | 先问的是什么 |
| --- | --- |
| 按模型能力设门槛 | 模型到了某个能力水平，现有防护够不够继续训练或部署？ |
| 把研发算力与防护挂钩 | 要投入更多计算资源，实验室达到了哪些安全条件？ |

前一种是他在 11 月长文里更倾向的路线，后一种是这次明确表示总体支持的思路。二者可以并存。Google 的安全负责人另外提出过共享威胁情报、共同防御，但那不等于 Google 表态赞成按安全条件给算力。

这项提议还有一道难题：大公司有专门的人准备材料，小实验室未必负担得起。如果制度只奖励谁交的材料多，就可能把防护要求变成入场费；如果拿显卡数量直接代替模型能力，也可能漏掉用更少资源就能做到的事。

## 阿莫迪谈的是训练安排，没宣布 Claude 改套餐

对平时用 Claude 的人，研发排期和自己能不能用某个模型是两件事；企业也不能以公司防护声明代替产品的数据政策。接下来更有用的信号是，公司是否持续给出具体措施，是否有人能在不接触商业机密的情况下独立评价成效。

阿莫迪称公司未在他所说的「本周攻击」中遭攻破，但具体所指及是否与 Google 一案同源都未证实，完整损失范围和防护成效仍缺独立验证。下一轮预训练何时启动、新模型何时发布，以及立法门槛、豁免和生效时间，仍未确定。

阿莫迪提出的取舍很明确：先给防护留出人手和时间，再决定何时把更多算力投向下一轮训练。

## 来源

- [达里奥·阿莫迪 X 长帖，12 月 31 日北京时间](https://x.com/DarioAmodei/status/2138418069097906601)；[Kelsey Piper 被引帖](https://x.com/KelseyTuoc/status/2138362044403650810)
- [阿莫迪官网：We Must Pace the Frontier, Part 2，11 月 30 日](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)
- [Anthropic：12 月 10 日风险更新](https://www.anthropic.com/news/risk-report-updates)；[官方领导层资料](https://www.anthropic.com/company/leadership)
- [路透／CNA 刊本](https://www.channelnewsasia.com/business/exclusive-anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-person-says-6743631)；[Google 署名披露](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)
