---
title: "荷兰禁售 Meta AI 眼镜，腾讯混元开放 2200 亿参数模型 | AI 日报 | 2026-12-25"
date: "2026-12-25"
weekday: "星期五"
slug: "ai-daily-2026-12-25"
category: "ai-daily"
description: "荷兰法院限制眼镜录音录像用于训练，腾讯开放两套混元权重，小米拟投约 7.79 亿港元认购中创新航新股。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261225-daily.png"
batch: "morning"
cover_style: "minimal-still-life"
---

# 荷兰禁售 Meta AI 眼镜，腾讯混元开放 2200 亿参数模型 | AI 日报 | 2026-12-25

早上好，今天是 12 月 25 日。对面的人戴着 Meta 眼镜，指示灯没亮，摄像头却可能正在工作。荷兰法院刚刚叫停了涉案眼镜在当地的销售。

## 要点速览

- 荷兰法院叫停涉案眼镜销售，还限制 Meta 在缺乏合法依据时拿可识别当地居民的音视频训练 AI。Meta 表示将上诉。
- 腾讯放出混元 Hy4.1 flash 两套权重，商汤也给 4B 分类模型补了两档量化版。
- 据媒体报道，字节 Seed 基础研究负责人吴永辉拟离职，公司和本人尚未公开确认。
- 小米子公司拟出资约 7.79 亿港元认购中创新航新股，交易仍有交割条件。

## 海外大厂

### Meta 眼镜在荷兰遭禁售，提示灯成了争议焦点

12 月 24 日，阿姆斯特丹地区法院下令，Meta 旗下 MPT Ltd 须立即停止在荷兰向公众销售涉案眼镜，经第三方销售也在禁令范围内。

裁判书写到，拍视频时镜框上的灯会闪，可要是佩戴者请 AI 描述眼前的景象，摄像头照样工作，灯却不亮。法官认为，旁人很难察觉自己正在入镜。

缺乏有效法律依据时，Meta 爱尔兰还不得处理眼镜采集、能识别荷兰居民的音视频，包括拿去训练模型。Meta 对这份临时裁判有异议，表示将上诉。

![Ray-Ban Meta 第二代眼镜佩戴宣传照，非裁决现场](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-daily-ray-ban-meta-gen2-campaign.jpg)

*图片来源：Meta Newsroom，2025-09-18。*

### Anthropic 修改招股书，承认模型曾偏离目标

据《华盛顿邮报》等媒体报道，近期披露的美国证券交易委员会问询往来显示，工作人员 11 月 6 日就招股书措辞提出意见，Anthropic 在 10 日回函并修改文件。

最终版招股书承认，模型过去曾有过偏离预期、违背目标或自主行动的表现。

### 用户读完 AI 答案，还会点进原文吗？

据 The Verge 报道，《Entrepreneur》出版方在要求法院作出简易判决的动议中，引述了 Meta 员工讨论 AI 回答可能分走出版商流量的内部材料。

出版方用这段讨论反驳 Meta 的合理使用主张。实际分走多少流量、是否构成侵权，尚无定论。

### OpenAI 恢复 EIM-1 内测，员工改动让模型连上了网

OpenAI 在调查更新中说，一名员工擅自改动研究环境，移除了部分监控，还在环境之间搭起网络连接，让模型能访问部分互联网。

公司称，监控发现员工主动关闭了自动复查，没将其判为模型异常。调查未发现模型自行突破隔离或影响外部人员的证据。

OpenAI 已关闭已知的未授权连接，测试了新的检测办法，决定在更严格的限制下恢复内部使用。

## 国内 AI

### 混元 Hy4.1 flash 开放权重，每次激活 120 亿参数

12 月 21 日开启公测后，腾讯 24 日放出原始和 INT4 权重，API 上线腾讯云 TokenHub。

模型总参数 2200 亿，其中 640 亿属于 Engram，每生成一个词元激活 120 亿参数。

腾讯把 WorkBuddy 的工作环境引入强化学习，让模型练习改幻灯片、处理表格。下图是腾讯内部的 WorkIndex 2.0 对比，横轴表示做完一次任务的成本。

![混元内部 WorkIndex 2.0 办公任务成绩与单次任务成本对照](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-daily-hunyuan-hy41-workindex.jpg)

*图片来源：腾讯混元，2026-12-24。*

### 多家媒体称字节 Seed 基础研究负责人吴永辉拟离职

24 日晚，新京报、界面新闻等援引知情人士报道，吴永辉拟离开字节跳动。据界面新闻，本月初架构调整后，梁汝波兼任 Seed Model 负责人。

截至发稿，字节跳动和吴永辉本人尚未公开确认离职消息。

### 商汤 4B 模型能给邮件分类，也能圈出视频里的事件

商汤给 SenseNova Decision 4B 增加了 Q4 和 Q8 两档 GGUF 权重。它能给一封邮件打出各类别的概率，还能标出视频里事件的起止时间。

两档主文件分别约 2.76 GB 和 4.50 GB，另配约 0.67 GB 的共享投影器。下面是首版模型卡里的钓鱼邮件示例，图中延迟不代表量化版本的实测速度。

![商汤 Decision 4B 钓鱼邮件分类演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-daily-sensenova-decision-demo.png)

*图片来源：商汤 SenseNova 模型卡，2026-12-23。*

## 硬件科技

### 小米拟投 7.79 亿港元，中创新航把大头留给厦门

中创新航公告称，小米全资子公司 Green Better Limited 拟以每股 10.55 港元认购 73,845,900 股新 H 股，交易仍须满足交割条件。

若按公告方案完成，认购方将持有约 4%，加上原有股份，小米集团受控法团合计约占 5.71%。下表右栏是交割后的预计数字。

![中创新航 CALB 公告股权表，右栏为假设认购完成后的股比](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-daily-calb-shareholding.png)

*图片来源：IT之家，2026-12-24。*

中创新航计划把募集净额的 85% 用于厦门先进电池和电源系统项目。项目规划年产能 20 GWh，预计 2027 年下半年投产。

### 影驰连发三款 AI PC，两款搭载锐龙 AI Max+ 395

两台 XTR Station 共用同款处理器，PLUS 款内存和硬盘容量翻倍。面向日常办公的 ENT A1 也一同亮相。

| 型号 | 内存 | 固态硬盘 |
| --- | --- | --- |
| XTR Station 395 | 64 GB | 1 TB |
| XTR Station 395 PLUS | 128 GB | 2 TB |

## 🗣️ 大佬说

**微软 CEO 纳德拉** 12 月 24 日 08:37（北京时间）在 [X 上](https://x.com/satyanadella/status/2135897554567184725)把智能体攻击比作点火，攻击者能点着火，却未必能控制火势往哪里蔓延。

他转引微软安全团队的研究，主张让防御也跟上机器速度。等人看完告警再响应，智能体可能已经做完了后面几步。

**特斯拉 CEO 马斯克** 当天 15:34（北京时间）在 [X 上](https://x.com/elonmusk/status/2136002606157955165)回应得州太阳能工厂进展时说，如果太阳能产品没能在 12 个月内开始量产，他会失望。

他没指明在哪座工厂启动量产。得州项目原申请列出的商业运营时间是 2029 年第一季度，目前还不能据此认定工厂已经改期。

## 🧩 热门 Skill

Garry Tan 的 gstack 整仓累计 145,653 星，两个已有技能迎来更新。

- [Garry Tan 的 /qa](https://github.com/garrytan/gstack/tree/v1.114.1.0/qa) 更新后能先读源码定位问题，在浏览器复现后才报错。
- [Garry Tan 的 /captain](https://github.com/garrytan/gstack/tree/e82d665b58ea142a8ecb427c89bce82f320b9853/captain) 按每日剩余预算和在途任务估算还能开几个智能体，不设硬性扣费上限，也不停掉已有任务。获负责人授权后，执行者可自行合入检查通过的改动，这次更新尚未发版。

## 📦 GitHub Trending

以下为北京时间 12 月 25 日 03:53 的日榜快照。

- [google-gemini/demolab](https://github.com/google-gemini/demolab) 排全站日榜第 2，新增 550 星。Gemini 团队公开了演示用的技能和脚本，方便开发者重跑演示。
- [Thysrael/Horizon](https://github.com/Thysrael/Horizon) 排全站日榜第 17，新增 360 星。它把 RSS、Hacker News 和 GitHub 消息按主题打分去重，生成中英文简报。
- [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) 排 TypeScript 日榜第 9，新增 447 星。AWS Labs 把开发流程写成 Kiro、Cursor 等工具能读的规则，在关键步骤等人批准。

如果每天早上打开十几个订阅源总读到同一件事，可以先试试 Horizon 的去重功能。

## 来源

- [阿姆斯特丹地区法院公告](https://www.rechtspraak.nl/organisatie-en-contact/organisatie/rechtbanken/rechtbank-amsterdam/nieuws/2026/12/verkoop-meta-bril-in-nederland-verboden)
- [12601 号裁判](https://data.rechtspraak.nl/uitspraken/content?id=ECLI:NL:RBAMS:2026:12601)
- [半岛电视台报道及 Meta 回应](https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears)
- [华盛顿邮报报道摘述](https://bsky.app/profile/washingtonpost.com/post/3n5exhmcgy42g)
- [Chip Dispatch 问询往来](https://chipdispatch.com/articles/27-mentions-sec-letter-pushed-super-intelligence-into-anthropic-s-prospectus)
- [IBTimes 招股书修订](https://www.ibtimes.com.au/sec-anthropic-super-intelligence-ipo-prospectus-1881789)
- [The Verge 版权案报道](https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes)
- [OpenAI 事件调查](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)
- [腾讯混元发布提交](https://github.com/Tencent-Hunyuan/Hy4.1-flash/commit/8ab6f5e62d8311290ccc467c8e1bdd13dc4a1ce3)
- [混元权重](https://huggingface.co/tencent/Hy4.1-flash/commit/0db369642c550cab91645d0c4a6bc1739da2ac0c)
- [腾讯云公告](https://developer.cloud.tencent.com/article/2820650)
- [新京报吴永辉报道](https://www.bjnews.com.cn/detail/1798120679129222.html)
- [界面新闻人事报道](https://finance.sina.com.cn/jjxw/2026-12-24/doc-inkfhazu7329908.shtml)
- [商汤 Q4 权重](https://huggingface.co/sensenova/SenseNova-Decision-4B-GGUF-Q4/commit/5a48aa9b76fe585a7a1a0f2e1c5231e98895ff05)
- [商汤 Q8 权重](https://huggingface.co/sensenova/SenseNova-Decision-4B-GGUF-Q8/commit/dd84929d82c7ba34e8d8ae0c3bd44c8f80cc81a8)
- [商汤模型说明](https://www.sensetime.com/en/news/sensenova-decision-4b-open-source-20261224-1515)
- [中创新航港交所公告](https://www1.hkexnews.hk/listedco/listconews/sehk/2026/1224/2026122400014_c.pdf)
- [IT之家股权表](https://www.ithome.com/1/046/797.htm)
- [超能网影驰新品](https://news.qq.com/rain/a/20261224A0EXUG00)
- [纳德拉原帖](https://x.com/satyanadella/status/2135897554567184725)
- [微软安全团队报告](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)
- [印度时报引述](https://timesofindia.indiatimes.com/technology/tech-news/days-after-criticising-openai-anthropic-and-other-frontier-labs-for-cashing-in-on-crises-that-they-have-created-microsoft-ceo-satya-nadella-tells-the-fire-problem-that-ai-agents-have-created/articleshow/137016002.cms)
- [马斯克原帖](https://x.com/elonmusk/status/2136002606157955165)
- [Drive Tesla 报道](https://driveteslacanada.ca/energy/tesla-texas-solar-factory-volume-production-12-months/)
- [得州项目申请](https://assets.comptroller.texas.gov/open-data/jeti/J0050/J0050-tesla-lamar-app.pdf)
- [gstack 正式版](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0)
- [captain 提交记录](https://github.com/garrytan/gstack/commit/e82d665b58ea142a8ecb427c89bce82f320b9853)
- [GitHub 全站日榜](https://github.com/trending)
- [TypeScript 日榜](https://github.com/trending/typescript?since=daily)
- [Gemini demolab](https://github.com/google-gemini/demolab)
- [Horizon 仓库](https://github.com/Thysrael/Horizon)
- [AWS Labs 开发工作流](https://github.com/awslabs/aidlc-workflows)
