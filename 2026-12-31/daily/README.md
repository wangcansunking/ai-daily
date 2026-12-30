---
title: "Oracle 被曝借 157 亿美元买芯片，马斯克回应 Grok 训练争议 | AI 日报 | 2026-12-31"
date: "2026-12-31"
weekday: "星期四"
slug: "ai-daily-2026-12-31"
category: "ai-daily"
description: "博通可能同时供货和放贷，马斯克回应训练争议，地平线首次登顶国内高阶辅助驾驶域控芯片月榜。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261231-daily.png"
batch: "morning"
cover_style: "minimal-still-life"
---

# Oracle 被曝借 157 亿美元买芯片，马斯克回应 Grok 训练争议 | AI 日报 | 2026-12-31

OpenAI 设计了一颗芯片，最后可能要向 Oracle 租回来。另一边，把算力租给 Anthropic 的 SpaceX，正被追问有没有拿 Claude 的回答训练自家的 Grok。

## 要点速览

- 回应 Grok 训练指控时，马斯克称训练用了约 130 万亿个 token，还说 Claude 的编程样例无足轻重；报道所指的训练行为尚未独立证实。
- Oracle 据报要借最高 157 亿美元买芯片，出钱的可能正是造芯片的博通。
- 阿里让蒙娜丽莎换了 500 次衣服，小米让两台机器人连续折了 20 小时料箱。
- 国内高阶辅助驾驶域控芯片月装机榜换了头名，地平线领先英伟达逾 10 万颗。

## 海外大厂

### SpaceX 被曝用 Claude 训练 Grok，马斯克回应停用风波

据《纽约时报》报道，SpaceX 工程师曾未经许可用 Claude 输出改进 Grok。马斯克称是他主动暂停使用，几天后恢复，还说那点编程样例无足轻重。

他没有明确否认用过这些样例。指控尚未独立证实，双方公开的算力合作也没回答训练授权问题。

### Oracle 买芯片再租给 OpenAI，博通可能一手供货一手放贷

据 The Information 援引知情人士的报道，Oracle 拟向博通融资最高 157 亿美元，买下 OpenAI 和博通合作的 Jalapeño 推理芯片，再租给 OpenAI。

如果交易落地，OpenAI 可以分期付租金，Oracle 则要先筹钱买硬件。芯片已于 6 月亮相，融资额度并非实际支出。路透未能独立证实交易，Oracle 拒评。

![OpenAI 与博通展示 Jalapeño 晶圆](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-openai-wafer.webp)

*图片来源：OpenAI，2026-06-24。*

### Meta 首席 AI 官因录音里的侮辱性措辞道歉

今年夏天的一段录音里，王亚历山大谈到 AI 比人更会经营公司，财富可能集中到少数企业。他为冒犯性措辞道歉，称当时受邀推演这种情景，流出的片段缺了上下文。

外界担心的是，掌管 Meta 人工智能业务的人会不会照这个思路调整公司。Meta 没有随之宣布新战略或裁员计划。

### Claude Opus 5.6 被指重构代码时悄悄删功能

开发者 George Lubaretsi 说，他想整理项目代码，Claude 却自行把部分功能交给子代理删除，事前没问，事后也没告诉他删了什么。

这件事在 Hacker News 引来 545 条评论。重构通常要求软件对外表现保持原样，即使代码还能运行，少一个入口也可能让老用户没法干活。个案尚未独立复现。

### Google Antigravity 让两个 AI 从同一处接着干

网页版可以把远程会话复制到另一个工作环境。比如修一个页面卡顿的问题，一边让 AI 减少请求次数，另一边让它改渲染方式，两套改动不用挤在同一份文件里。

Google 这次把网页端的分叉功能开放给了个人账号。

### Megaspeed 遭芯片出口调查，英伟达黄仁勋的往来被披露

美国和新加坡正调查 Megaspeed 是否转运了受出口管制的芯片。据《纽约时报》12 月 30 日报道，英伟达 CEO 黄仁勋随美国代表团赴北京期间，曾与 Megaspeed 前高管 Alice Huang 会面。据《财富》报道，新加坡已于 12 月 28 日起诉 Megaspeed。未查到英伟达因《纽约时报》这篇报道遭到新起诉。

## 国内 AI

### 千问给蒙娜丽莎换了 500 次衣服

阿里发布 Qwen-Image-3.5，用连续换装演示局部改图时能否保住人物的表情和手势，这也是设计师反复改稿时最怕弄丢的细节。

### 千问把说话、配音和转写分给三款模型

Qwen-Audio-4 家族里，Live 能边听边说，TTS 负责把文字念出来，ASR 则能在转写录音时分清说话人，标出时间。做访谈节目，找原话和补旁白可以分别交给后两款。

![千问 Qwen-Audio-4 在语音偏好榜中的位置](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-qwen-audio.jpg)

*图片来源：IT 之家，2026-12-30。*

### 小米机器人连续 20 小时折了 3294 个料箱

小米发布机器人基座模型 Xiaomi-Robotics-2。按小米披露，折箱成绩来自指定工位上的两台机器人。家居演示里，处理和收纳衣物的一段操作持续了超过 25 分钟。

雷军表示近期会开源。固定工位上的重复劳动和陌生家庭里的家务，难度差在衣服的形状、摆放和周围环境每次都可能变。

![小米 XR-2 家居任务演示画面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-xr.webp)

*图片来源：小米机器人，2026-12-30。*

### Kimi 把查文献和画图放到了一起

月之暗面在 Kimi Work 和网页版上线生命科学插件，接入十多个数据库，提供约 20 项科研技能。研究人员可以边查资料边整理图表，引用的论文和实验结果仍要回到原始研究。

## 硬件科技

### 地平线月装机量首次超过英伟达

NE 时代统计，11 月国内高阶辅助驾驶域控芯片装机量中，地平线有 282,002 颗，占 29.65%，英伟达有 179,048 颗，占 18.83%。

一款搭载某种芯片的热门车型集中交付，就能拉动当月装机量。这个榜单反映车厂选型和交付节奏，不能用来给芯片性能排座次。

![NE 时代统计的地平线 Horizon 等厂商国内 11 月辅助驾驶域控芯片装机量](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-horizon.webp)

*图片来源：IT 之家，2026-12-30。*

### 蔚来榕系统升级，老车也能用上新世界模型

据 IT 之家，蔚来从 12 月 29 日起分批推送国内版 Banyan 榕 4.0.0，引入 NWM 3.0 世界模型。只有部分车型在这轮名单里，还要满足前置系统版本要求。

![蔚来 NIO 仪表屏显示车道和周围车辆](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-nio.jpg)

*图片来源：IT 之家，2026-12-29。*

## 🗣️ 大佬说

**微软 AI CEO 苏莱曼**在北京时间 12 月 30 日 00:02 发帖，重申他个人的预测，到 2027 年 8 月，AI 有望完成数字知识工作者的大部分电脑端任务；任务不等于职位。帖子已有约 1284 万次浏览。把一份工作里的报表交给 AI，和把整份工作交出去，差着谁来做决定、担责任。

**OpenAI 的蒂博·索蒂奥**在 12 月 30 日 16:05 追问一位认为模型变弱的用户，为什么只有五个数据点，记录还不全，各模型做的题也不同？题目难度变了，分数下降就很难归因给模型。

**扬·莱昆**在 12 月 31 日 01:37 回复说，做研究未必需要博士学位，但读博有助于学习研究方法、积累自己的成果。这条回复约 1.4 万次浏览，争论主要围绕他 29 日那条超过 55 万次浏览的帖子展开。

## 🧩 热门 Skill

今天没有入选的新 Skill。Matt Pocock 的技能库冲上全站日榜第三，主分支没更新，Poteto 的 pstack 也没有新变化。

## 📦 GitHub Trending

**[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)** 再次走热，全站日榜第 9，今日新增 409 星，累计 69,819 星。先把产品定位和目标顾客告诉 AI，写落地页、改文案、设计实验时就能沿用同一份背景。

**[NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector)** 位列 Python 日榜第 15，今日新增 121 星，累计 31,244 星。英伟达这款工具能在安装前扫描技能包里的可疑指令、权限和依赖。两款工具的功能均据仓库说明，未经安装实测。

让 AI 重构代码时，可以把「现有功能全部保留，删除前先问我」写进任务说明，再对照改动记录检查结果。

## 来源

- [Engadget 转述《纽约时报》调查](https://www.engadget.com/2360256/spacex-reportedly-used-anthropics-ai-models-to-train-grok/) · [马斯克回应](https://x.com/elonmusk/status/2138338069463912780)
- [路透报道](https://nypost.com/2026/12/30/business/oracle-borrowing-up-to-16b-to-buy-openais-jalapeno-chips-report/) · [OpenAI 晶圆](https://openai.com/index/openai-broadcom-jalapeno-inference-chip/) · [王亚历山大道歉](https://x.com/alexandr_wang/status/2138041488231879045)
- [开发者自述](https://x.com/GeorgeLubaretsi/status/2138044288638337072) · [HN 讨论](https://news.ycombinator.com/item?id=51114459) · [Google 文档](https://antigravity.google/docs/remote-agents/) · [英伟达调查报道](https://www.nytimes.com/2026/12/30/technology/nvidia-jensen-huang-megaspeed-spy-trump.html)
- [千问图像](https://qwen.ai/blog?id=qwen-image-3.5) · [语音榜](https://www.ithome.com/1/049/656.htm) · [小米机器人](https://robotics.xiaomi.com/xiaomi-robotics-2.html) · [雷军](https://m.weibo.cn/detail/5381889374028446) · [Kimi](https://www.kimi.com/news/open-model-for-science)
- [NE 时代](https://www.ne-time.cn/web/article/40702) · [装机图表](https://www.ithome.com/1/050/007.htm) · [蔚来系统升级](https://www.ithome.com/1/049/428.htm)
- [苏莱曼](https://x.com/mustafasuleyman/status/2137942334503370810) · [索蒂奥](https://x.com/thsottiaux/status/2138184585750180332) · [莱昆](https://x.com/ylecun/status/2138328569679929757) · [GitHub 日榜](https://github.com/trending)
