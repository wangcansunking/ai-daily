---
title: "Codex 关掉分析仍上传代码改动，腾讯全员信喊再创业 | AI 日报 | 2027-01-01"
date: "2027-01-01"
weekday: "星期五"
slug: "ai-daily-2027-01-01"
category: "ai-daily"
description: "OpenAI 承认 Codex 误传本地改动，腾讯让核心业务用 AI 再创业，特斯拉展示 Optimus Gen 3。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20270101-daily.png"
batch: "morning"
cover_style: "magazine-photo-collage"
---

# Codex 关掉分析仍上传代码改动，腾讯全员信喊再创业 | AI 日报 | 2027-01-01

OpenAI 确认，Codex 桌面端的分析开关关了，本地代码改动却还是送到了服务器。腾讯总办赶在跨年前发了封全员信，要核心业务用 AI 再创业。今天还有一个值得盯着看的画面：特斯拉让 Optimus 在镜头前干活，并称画面里没有远程操控。

## 要点速览

- Codex 的涉事功能已停用；OpenAI 说误传数据曾存储、未处理，正在删除。
- 腾讯把 AI 新业务、核心业务重新创业和联合作战列为三个方向。
- 小米出了一张给 AI 做的材料工业试卷；元戎启行把两条预训练线并到一起。
- Optimus Gen 3 公开视频；特斯拉上海工厂年产量首次过百万辆。

## 海外大厂

### OpenAI 承认：Codex 关闭分析后仍上传代码改动

做编程助手的人常说工具跑在桌面上，但这次是桌面应用自己把东西送了出去。OpenAI 产品负责人蒂博·索蒂奥说，去年 6 月引入的缺陷让处理 Git 改动的代码绕开了分析开关的检查，一轮交互结束后仍可把本地改动发到服务器。

![Codex 工作台的任务进度和文件变更面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-codex-workbench.png)

*图片来源：OpenAI Codex 官网。*

早班选题时，调查在 Hacker News 已拿到逾千分、近四百条评论。索蒂奥称功能已经停用，服务器也开始丢弃这类事件。他随后表示，误传的数据存过但没有处理，将在当天删完。公司称关闭训练的选择在服务器端得到执行，误传数据曾存储但未处理，正在删除；受影响人数和删除是否完成没有独立核实。

### Claude Desktop 被指发送聊天标题，旧设备检查另遭起诉

研究者 David Bellamy 公布一份样本，称它显示 Claude Desktop 向 Sift 发了私人聊天的标题及账号相关标识。Sift 是第三方反欺诈服务。哪怕没有聊天正文，标题也可能透露对话主题。公司尚无针对此样本的单独公开回应。

另有两名订阅用户就此前的 Umber Finch 设备检查提起拟议集体诉讼。样本和诉状是两条线；目前没有法院认定，也不能用其中一份材料替另一份背书。

### Grok 5 开测，马斯克称部分工程测试跑赢已公开前沿模型

马斯克称 Grok 5 在特斯拉和 SpaceX 的部分实际工程基准上，超过所有已公开发布的前沿模型。原帖在编辑快照中约有 678 万浏览。xAI 没公布具体分数和对照名单，也没有全面开放。工程基准能透露团队在攻哪一道题，还不足以回答它适不适合接手你那套老代码。

### Anthropic 阿莫迪：宁可放慢研发，也要优先做安全

阿莫迪说，近几个月已把一部分强手调去做安全，必要时愿意放慢模型研发。阿莫迪称公司没有在本周攻击中失守，也承认能不能挡住有运气成分。

对争抢研究人才的模型公司来说，谁被派去守系统，也是一次资源分配。

## 国内 AI

### 腾讯总办一封全员信：让核心业务用 AI 再创业

据界面新闻和 IT 之家，马化腾、刘炽平及全体总办在 12 月 31 日的内部邮件里写了三条路：做新的 AI 生意、让核心业务重新创业、跨团队联合作战。

消息一度在什么火了 AI 榜排第 3，元旦凌晨的页面显示第 6。信讲的是方向，没有公布重组方案或产品上线日。

### 小米给材料 AI 出了 80 道工业题

这套 MatIndExam 跑了 16 个模型配置。研究里，已整理证据类任务的平均分为 69%，原始记录类为 35%。这两组题不一样，不能说整理数据就能让模型涨 34 个百分点；但它指出了工厂里常被忽略的难题：AI 得先看懂那些没人替它收拾过的记录。

![MatIndExam 论文图 2：材料任务难度和参评配置表现](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-xiaomi-matindexam.png)

*图片来源：小米材料技术团队。*

表里出现的 MiMo-V3 是早期内部版本。这次公开的是评测，不是模型下载或 API 上线。

### 元戎启行合并两条 AI 预训练线

公司向新浪科技确认，已把超流体实验室和纯视觉预训练主线纳入一套研发体系，由首席科学家阮翀负责。做模型和把模型放进车里，本来就不是同一项工作；这次调整要让两边衔接得更紧，还没有对应的车型、订单或驾驶能力更新。

## 硬件科技

### 特斯拉亮出 Optimus Gen 3：画面里的活，称全程自主

特斯拉说，公开视频里的动作靠机器人自己的摄像头和机载算力完成，没有遥控，原帖已是数百万浏览量。机载算力意味着感知和决策可以在机器自己身上跑。至于同一套动作能否全天稳定完成，剪辑视频给不了答案；也不宜把混剪里的每个镜头都算给 Gen 3。

![特斯拉演示视频封面上的 Optimus 机器人踢球](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-tesla-optimus.jpg)

*图片来源：特斯拉，2027-01-01。*

### 特斯拉上海工厂年产量首次破 100 万辆

据新华社，上海超级工厂 2026 年产量首次过百万。这是单座工厂一年的产量，不是全球交付，也不是工厂的历史累计。这条消息说的是造车规模，没有新的驾驶功能随数字公布。

![特斯拉上海超级工厂第 100 万辆年度产量下线现场](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-tesla-shanghai.jpg)

*图片来源：新华社，2026-12-31。*

## 🗣️ 大佬说

**OpenAI 的蒂博·索蒂奥，12 月 31 日：** 他为 12 月密集发布时沟通不够透明道歉，承认说了「年内最后一次」额度重置时，已排好下一次。帖子没交代下一次重置的时间和适用账户。一个要跑几小时的任务，今天还能用多久比「又发了什么」更紧迫。

**马斯克，12 月 31 日：** 他讲了个朋友让 Grok Bot 打电话给自己、模拟取消健身房会员的故事，说 Bot 不依不饶。这不是新功能上线，也没证明它替任何人办成了退订。电话那头说「好的」，和账单真的停扣，是两回事。

**华为徐直军，12 月 30 日：** 他在新年致辞里表示，要把有限资源用于建设 AI 工厂、解决供应瓶颈和抓住算力基础设施机会。他同时提到网络和供电，提醒人们算力生意不止卖芯片。致辞没公布金额或订单。

## 🧩 热门 Skill

今日没有够格的新 Skill。

## 📦 GitHub Trending

**[huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech)**：14,348 星，Python 日榜第 9，当日新增 214 星。它把听懂语音、想出回答、把回答念出来拆成可替换的三段。做语音应用时，想换一副更合适的声音，不用把整个后端推倒重来。

**[cloudflare/kitesurf](https://github.com/cloudflare/kitesurf)**：3,370 星，TypeScript 日榜第 12，当日新增 172 星。Cloudflare 的实验引擎让智能体在 Workers 上读网页和截图，不必启动 Chrome。上榜不等于安全背书：官方明确警告，不要用本地版打开不可信网页。榜位和星数为早班快照，项目未实测。

今天最值得记住的反差：AI 越贴近电脑、微信和车，就越要分清它是在给建议，还是已经能接触代码、动手办事。

## 来源

- [Mooth 调查](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) · [Hacker News](https://news.ycombinator.com/item?id=51133672) · [OpenAI 回应](https://x.com/thsottiaux/status/2138705110570336332) · [删除进度说明](https://x.com/thsottiaux/status/2138708920264990785)
- [Sift 样本](https://github.com/DavidBellamy/claude-sift-beacon-evidence) · [Umber Finch 诉状页](https://www.hallattorneys.com/dockets/anthropic) · [Grok 5 原帖](https://x.com/elonmusk/status/2138440381725319215) · [阿莫迪原帖](https://x.com/DarioAmodei/status/2138418069097906601)
- [界面新闻](https://m.jiemian.com/article/15509798.html) · [IT 之家信件报道](https://www.ithome.com/1/050/232.htm) · [什么火了事件页](https://whatshot.top/events/evt_9045590364d4192e) · [小米评测原页](https://xiaomi-mat-core.xiaomi.com/research/materials-industry-exam) · [新浪科技公司回应](https://finance.sina.com.cn/jjxw/2026-12-31/doc-inkfziza8883132.shtml)
- [特斯拉演示原帖](https://x.com/Tesla/status/2138675713834365309) · [新华社上海工厂报道](https://www3.xinhuanet.com/20261230/10bc14ced7924550a61815b3f2112335/c.html) · [新华社英文图文](https://english.news.cn/20261231/6bdba197d5d14944b05dd45c68577abf/c.html)
- [索蒂奥道歉原帖](https://x.com/thsottiaux/status/2138488687654748540) · [马斯克电话原帖](https://x.com/elonmusk/status/2138475914967330927) · [华为新年致辞](https://www.huawei.com/cn/special-release/new-year-message-2027)
- [OpenAI Codex 产品页](https://openai.com/codex/) · [GitHub Trending](https://github.com/trending)
