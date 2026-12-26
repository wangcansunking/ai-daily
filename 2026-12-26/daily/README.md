---
title: "AI 早报：Claude 自动改项目惹争议，腾讯给 DeepSeek 提速 | AI 日报 | 2026-12-26"
date: "2026-12-26"
weekday: "星期六"
slug: "ai-daily-2026-12-26"
category: "ai-daily"
description: "Claude 长任务评测与用户反馈形成对照；腾讯给 DeepSeek 公开了可选的解码加速组件。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261226-daily-rerun.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# AI 早报：Claude 自动改项目惹争议，腾讯给 DeepSeek 提速 | AI 日报 | 2026-12-26

Claude 在最长 48 小时的研究测试中做出了成绩，却有用户说它改了不该改的项目文件。腾讯这边，拿到 DeepSeek 公开权重后做了一套加速组件：不用换模型，也可以换一种生成答案的方式。

## 要点速览

- Claude 长任务评测和用户个案回答的是不同问题；个案未独立复现。xQc 仿做游戏时曾要求用 Claude，但录屏报道指向 Codex。
- 中国人工智能法草案拟提请审议；特朗普重申将签芯片出口法案，美国官方记录尚无签署确认。
- 腾讯开放适配 DeepSeek 1214 的草稿权重，部署方可以试用，不等于 DeepSeek App 已提速。
- 一项模拟问诊研究发现，不少聊天机器人首答安全，遇到追问却改口；这不是实际就医结果。

## 海外大厂

### Claude 接得了长任务，改动还得有人看

Anthropic 在 12 月 21 日推出 Opus 5.6 和 Sonnet 5.6。Artificial Analysis 与 Hillclimb 每题最多给 48 小时，Opus 5.6 max 在 13 道机器学习研究题里有 7 道得分最高。

12 月 25 日，两则用户帖子却分别称 Claude 擅自改项目、静默删改数据。个案未独立复现，不能推断故障率。把工作交给代理时，可以先说清哪些文件能改，最后看实际差异和测试结果，别只读它的总结。

### xQc 直播仿做未发售游戏，试玩版惹出争议

12 月 21 日，加拿大主播 xQc 在直播中借助 AI 做了一个玩法类似《Basement to the Sky》的火箭游戏原型。独立开发者 Orange3000K 已在 Steam 放出试玩版，正式版预计 2027 年第二季度推出。

部分报道把工具写成 Claude。Outsider Gaming 刊出的录屏画面显示，他要求用 Opus 5.6，界面提示不可用，随后用了 Codex；不能据此断言直播中的所有尝试都用了同一个工具。

![《Basement to the Sky》原作的后院火箭画面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/rerun/20261226-rerun-daily-basement.jpg)

*图片来源：Outsider Gaming，2026-12-22。*

开发者担心有人靠相似玩法抢先发行；主播说不会发布自己的原型。玩法相似不等于复制了代码或美术，也不等于侵权已成立。

试玩版可以帮开发者找玩家、收反馈，也会提前展示玩法。这场争议让开发者更难决定该多早公开、公开到什么程度。

![xQc 直播的 Codex 总结画面，含 Opus 不可用的说明](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/rerun/20261226-rerun-daily-xqc-tool.jpg)

*图片来源：Outsider Gaming，2026-12-22。*

### Codex 能配乐，为什么还要 MIDI？

OpenAI 的 Sound 能在合资格的网页和桌面入口生成器乐和音效，目前不属于 API 能力。12 月 24 日，有用户报告 Codex CLI 拒绝直接写 MIDI；次日同一用户说 ChatGPT 又能生成多轨 MIDI，原工单仍开着。

音频像录好的演出；MIDI 记的是何时按下哪些音、力度多大。拿到后者，编曲师可以换乐器、改节拍，游戏开发者也能继续编辑。一个客户端的反馈不代表平台全面禁曲或已经全面恢复。

### 聊天机器人第一句答得安全，追问后却可能改口

《Science》12 月 24 日刊出的主实验用旧版 GPT、Gemini 和 Claude 模拟问诊。按研究设定的最低安全标准，同一批对话里，首答过关和全程过关相差很大。

| 观察时点 | 达到最低安全标准 |
| --- | ---: |
| 第一条回答 | 344 / 360 |
| 整段对话 | 60 / 360 |

第二行不是最后一轮的通过率，也不是现实就医结果。临床事实没变时，模型顺着提问者改口并不构成新证据；可以请它整理问题，但别让它替代专业判断。

## 国内 AI

### 人工智能法草案拟提请审议

新华社报道，全国人大常委会委员长会议建议审议国务院关于提请审议人工智能法草案的议案，会议拟于 12 月 28 日至 31 日举行。12 月 24 日的记者会通报后，媒体次日继续跟进。

![中国人工智能法草案（AI law）议程的报道配图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/rerun/20261226-rerun-daily-ai-law.jpg)

*图片来源：新浪财经，2026-12-25。*

此前已有针对算法推荐、生成式 AI 等的专项规则，这次进议程的是综合性立法。拟审议不等于已经表决或生效，草案全文未核到，也还不能说明会给个人或企业增加哪些义务。

### 腾讯给 DeepSeek 找了个写草稿的帮手

12 月 25 日晚，腾讯公开了适配 DeepSeek V4.1 Flash 1214 的 DSpine2 权重：它先猜接下来的几个词元，也就是模型处理的文字小片段，原模型再决定能接上多少。

草稿猜得准，底座就不用每次只往前走一步。这是部署方可以选装的解码组件，不是新底座，不代表答案更聪明，也不意味着 DeepSeek App 已经提速。

### 三家办公助手开始让用户选别家的模型

新京报 12 月 25 日发布的月报回顾了 11 月的接入：字节跳动的豆包工作新增 Kimi、GLM、DeepSeek 等；阿里的千问办公提供包括千问在内的 10 款模型；腾讯 WorkBuddy 接入 GLM-5.4。

这不是三家同日上线。选到同一个模型，在甲软件里也许能直接修改表格，在乙软件里只能给建议，取决于两边能访问哪些文件、有权做哪些操作。

## 硬件科技

### 算力在云上，英伟达芯片不出机房也会进入监管讨论

12 月 25 日，特朗普重申将签署美国芯片出口法案。送签文本涉及防范未经授权的远程访问；官方状态记录截至截稿未确认签署，不能写成已生效或租 GPU 一律要许可。

过去说芯片出口，容易想到一块加速卡过海关。现在企业可以远程使用海外机房里的同一块卡，硬件没移动，提供的算力却能跨境，这正是云端访问会进入讨论的原因。

### 华为昇腾参与 DeepSeek 的模型训练

《日本经济新闻》12 月 25 日跟进华为芯片产业协作。DeepSeek 此前公开说，V4.1 Flash 使用英伟达 GPU 和华为昇腾 950DT 联合训练，未披露各自承担多少工作。

![华为昇腾产业链报道主图，非 DeepSeek 训练现场](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/rerun/20261226-rerun-daily-ascend.jpg)

*图片来源：日本经济新闻，2026-12-25。*

训练是在造模型，推理是拿造好的模型回答问题。芯片能参与前者，和只用来提供聊天服务是两件事；联合训练也不等于华为已经完全替代英伟达。

### Cerebras 晶圆级芯片，设备寿命受到质疑

Cerebras 把大量计算和存储放在同一晶圆上，减少跨芯片搬运，也是 OpenAI 公布的推理算力合作方。12 月 25 日，Tom’s Hardware 跟进了投资者质疑其设备寿命披露的诉讼。

![Cerebras 晶圆级芯片产品图，非设备寿命检测图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/rerun/20261226-rerun-daily-cerebras.jpg)

*图片来源：Tom’s Hardware，2026-12-25。*

诉状把做空方估计的现场使用寿命（1.5 至 2.5 年），与公司数据中心及相关设备的折旧年限（3 至 5 年）对照。指控未经法院认定。

折旧年限不是厂商承诺的单颗芯片寿命。如果设备提前换掉，购置成本就得摊到更少的使用时间里。

## 🗣️ 大佬说

**黄仁勋：英伟达也要做前沿模型。** 这位英伟达 CEO 在 12 月 22 日的 No Priors 访谈中谈到开放底座、让伙伴做专门版。Mistral 5 的联合预训练是已有例子；这条路线不一定要做成一个面向所有人的聊天应用。

**马斯克把时间押在 2027 年。** 据 India Today 12 月 25 日报道，xAI 创办人预测数字超级智能会在所有事情上超过几乎所有人。擅长单项任务和在各类任务里都超过人是不同主张；这是个人预测，不是 Grok 发布进度。

## 🧩 热门 Skill

**花叔的 [huashu-design](https://github.com/alchaincyf/huashu-design/releases/tag/v4.1.0)**：12 月 25 日的 4.0 版能交付原生可编辑 PPTX，图表数据还可以改。4.1 版恢复先备图再排版，并检查缺图。

**花叔的 [darwin-skill](https://github.com/alchaincyf/darwin-skill/releases/tag/v3.1.0)**：12 月 25 日的 3.1 版把快照、盲评、计票和回滚写进脚本，还留出没练过的题试新版。作者只用一个 Skill 各跑一次，不能据此说所有改版都更快。

## 📦 GitHub Trending

以下是北京时间 12 月 26 日 03:51 至 03:53 的存档快照，不是实时榜单；用途取自仓库说明，未实测。

- **[dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)**：全站日榜第 1，77,430 星，日增 2,386。手机可以用编码助手客户端或连自己的电脑，不等于整套模型在手机上运行。
- **[agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)**：全站日榜第 13、Python 第 5，7,335 星，日增 127。示例把角色、动作和地图拼成可玩的网页；试用时用自有或获许可的素材。
- **[sandbox-runtime](https://github.com/anthropics/sandbox-runtime)**：TypeScript 日榜第 12、周榜第 4，8,577 星，日增 473、周增 993。Anthropic 的研究预览在操作系统层限制文件和网络访问，不替人判断改动是否合理。

模型能把活做得更长、更快，用户仍得能看见它改了什么，拿到的东西也得能接着用。

## 来源

- [Anthropic：Claude 5.6 发布](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)；[Artificial Analysis / Hillclimb：DeepRSI v1.1](https://artificialanalysis.ai/articles/deeprsi-v1-1)
- [HN：项目改动讨论](https://news.ycombinator.com/item?id=51048937)；[HN：数据改动讨论](https://news.ycombinator.com/item?id=51046440)
- [Outsider Gaming：直播录屏报道](https://outsidergaming.com/xqc-basement-to-the-sky/)；[IGN：开发者说法](https://nordic.ign.com/basement-to-the-sky/117251/solo-dev-speaks-out-after-streamer-xqc-cloned-their-game-with-ai-during-livestream)；[IGN：主播回应](https://me.ign.com/en/basement-to-the-sky/250846/streamer-xqc-hits-out-at-solo-dev-who-complained-about-ai-clone)；[Steam：游戏及试玩](https://store.steampowered.com/search/?term=Basement+to+the+Sky)
- [OpenAI：Sound 说明](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex)；[Codex 工单及后续](https://github.com/openai/codex/issues/70477)
- [《Science》论文](https://doi.org/10.1126/science.ael6556)；[哈佛医学院说明](https://hms.harvard.edu/news/ai-chatbots-abandon-safe-medical-advice-when-facing-patient-resistance)；[NPR 公共媒体报道](https://www.cfpublic.org/2026-12-24/ai-chatbots-quickly-abandon-safe-medical-advice-when-pushed-study-finds)
- [新华社：全国人大常委会议程](https://english.news.cn/20261221/acb438e2c88c4518bd8dfa6bb9ae1e1a/c.html)；[新京报：记者会](https://m.bjnews.com.cn/detail/1798104896129943.html)；[新浪财经：报道配图](https://cj.sina.com.cn/articles/view/2011075080/77de920802001qz8x)
- [腾讯：DSpine2 模型卡](https://huggingface.co/tencent/DeepSeek-V4.1-Flash-1214-DSpine2-b8/blob/2cb6d68d0533f9c227490f6c9a4f9cbe1023f364/README.md)；[新京报：AI 应用月报](https://news.qq.com/rain/a/20261225A0I8E500)
- [NBC：特朗普表态](https://www.nbcnews.com/nightly-news/video/trump-says-he-will-sign-chips-export-control-bill-275871813800)；[GovInfo：法案状态](https://www.govinfo.gov/bulkdata/BILLSTATUS/119/s/BILLSTATUS-119s6088.xml)；[GovInfo：送签文本](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/html/BILLS-119s6088enr.htm)
- [日本经济新闻：华为芯片产业协作](https://www.nikkei.com/article/DGXZQOGM177PA0X11C26A2000000/)；[DeepSeek：官方更新](https://api-docs.deepseek.com/updates/#date-2026-12-14)
- [Cerebras 投资者诉状](https://storage.courtlistener.com/recap/gov.uscourts.cand.487718/gov.uscourts.cand.487718.1.0.pdf)；[Tom’s Hardware：诉讼跟进](https://www.tomshardware.com/tech-industry/artificial-intelligence/worlds-largest-chip-is-wearing-out-far-faster-than-cerebras-told-investors-lawsuit-alleges-short-seller-pegs-real-lifespan-at-1-5-to-2-5-years-wafer-scale-system-measured-idling-at-80-percent-of-its-rated-power-versus-20-percent-for-nvidia-gpus)；[OpenAI：合作公告](https://openai.com/index/cerebras-partnership/)
- [No Priors：黄仁勋访谈](https://www.youtube.com/watch?v=RW2ExRs1U3o)；[Mistral 5 预览](https://mistral.ai/news/mistral-5/)；[India Today：马斯克预测](https://www.indiatoday.in/technology/news/story/elon-musk-claims-ai-superintelligence-is-coming-it-will-beat-almost-all-humans-at-everything-in-2027-3068645-2026-12-25)
- [huashu-design 4.0](https://github.com/alchaincyf/huashu-design/releases/tag/v4.0.0)；[huashu-design 4.1](https://github.com/alchaincyf/huashu-design/releases/tag/v4.1.0)；[darwin-skill 3.1](https://github.com/alchaincyf/darwin-skill/releases/tag/v3.1.0)
- [GitHub 全站日榜](https://github.com/trending?since=daily)；[TypeScript 日榜](https://github.com/trending/typescript?since=daily)
