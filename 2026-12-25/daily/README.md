---
title: "AI 早报：荷兰临时禁售涉案 Meta 眼镜，混元放权重"
date: "2026-12-25"
weekday: "星期五"
slug: "ai-daily-2026-12-25"
category: "ai-daily"
description: "荷兰法院临时禁售涉案眼镜，并限制无合法依据的训练数据处理"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261225-daily.png"
batch: "morning"
cover_style: "minimal-still-life"
---

# AI 早报：荷兰临时禁售涉案 Meta 眼镜，混元放权重

12 月 24 日，阿姆斯特丹地区法院发出临时禁令。

## 要点速览

- 荷兰法院临时叫停 MPT Ltd 在荷兰销售涉案眼镜，包括经第三方销售。禁令立即生效，并非最终判决。无 GDPR 第 6 条或第 9 条有效依据时，Meta 爱尔兰不得处理可识别荷兰居民的相关音视频（包括训练）。Meta 表示将上诉。
- 混元放原始和 INT4 权重，API 同价；商汤补量化权重。
- 据媒体报道，字节 Seed 基础研究负责人吴永辉拟离职，公司和本人尚未公开确认。
- 小米子公司拟出资约 7.79 亿港元认购中创新航新股，交易仍有交割条件。
- SEC 问询系媒体披露；Meta 版权材料来自原告动议，非法院认定；EIM-1 仅恢复内测；马斯克的量产时间未获证实。

## 海外大厂

### Meta 眼镜在荷兰遭禁售，提示灯成了争议焦点

禁令立即生效，临时叫停 Meta 旗下 MPT Ltd 在荷兰向公众销售涉案眼镜，包括经第三方销售。这并非最终判决。

裁判书称，拍视频时镜框上的灯会闪，请 AI 描述眼前景象时摄像头工作，灯却不亮，旁人难以察觉自己入镜。

无 GDPR 第 6 条或第 9 条有效依据时，Meta 爱尔兰不得处理眼镜采集、能识别荷兰居民的音视频，包括用于训练。Meta 表示将上诉。

![Ray-Ban Meta 第二代眼镜佩戴宣传照，非裁决现场](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-daily-ray-ban-meta-gen2-campaign.jpg)

*图片来源：Meta Newsroom，2025-09-17。*

### 媒体披露 SEC 上市前问询 Anthropic

据《华盛顿邮报》等媒体披露，新公开的是 SEC 工作人员 11 月 6 日来函与 Anthropic 11 月 10 日回函，并非重交招股书。

据报道，最终版招股书承认，模型曾有偏离预期、失对齐或自主行动的表现。

### 用户读完 AI 答案，还会点进原文吗？

据 The Verge 报道，《Entrepreneur》出版方在要求法院作出简易判决的动议中，引述了 Meta 员工讨论 AI 回答可能分走出版商流量的内部材料。

出版方借此反驳 Meta 的合理使用主张。这是原告动议中的材料，不是法院认定侵权，也未证明实际流量损失。

### OpenAI 在更严限制下恢复 EIM-1 内测

据 OpenAI 12 月 23 日的内部调查更新，员工擅改研究环境，移除部分监控并跨环境联网，模型获得部分联网权限。

监控发现自动复查被停。因该变更系员工明确要求，公司未将其视为模型失对齐的证据。调查未发现模型自行突破隔离或影响外部人员的证据。

OpenAI 已关闭已知未授权连接，测试新检测办法。恢复内测不等于对外发布。

## 国内 AI

### 混元 Hy4.1 flash 开放权重，每词元激活 120 亿参数

12 月 21 日公测后，腾讯 24 日放出原始和 INT4 权重，API 与前版同价，已上线腾讯云 TokenHub。

模型总参数 2200 亿，其中 640 亿属于 Engram。

腾讯用 WorkBuddy 环境做强化学习。下图为内部 WorkIndex 2.0 对比，横轴是单次任务成本。

![混元内部 WorkIndex 2.0 办公任务成绩与单次任务成本对照](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-daily-hunyuan-hy41-workindex.jpg)

*图片来源：腾讯混元，2026-12-24。*

### 多家媒体称字节 Seed 基础研究负责人吴永辉拟离职

24 日晚，新京报、界面新闻等援引知情人士报道了这一消息。

截至发稿，字节跳动和吴永辉本人尚未公开确认。

### 商汤 4B 模型能给邮件分类，也能圈出视频里的事件

12 月 24 日，商汤 SenseNova Decision 4B 新增 Q4_K_M、Q8_0 两档 GGUF。模型能给邮件打出各类别的概率，也能标出视频里事件的起止时间。

主文件分别约 2.76 GB、4.50 GB，加上约 0.67 GB 的共享投影器，文件总体积不等于运行显存。下图来自首版模型卡，图中延迟不代表量化版本的实测速度。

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

他转引微软安全团队的研究，主张让防御也跟上机器速度。

**特斯拉 CEO 马斯克** 当天 15:34（北京时间）在 [X 上](https://x.com/elonmusk/status/2136002606157955165)回应得州太阳能工厂进展时说，如果太阳能产品没能在 12 个月内开始量产，他会失望。

他未指明工厂。得州项目原申请列明 2029 年一季度商业运营。12 个月能否量产、得州工厂是否改期，均未证实。

## 🧩 热门 Skill

以下两项都是 Garry Tan 的 gstack 既有技能，145,653 星为整仓累计。

- [/qa](https://github.com/garrytan/gstack/tree/v1.114.1.0/qa) 北京时间 12 月 24 日 17:03 随 v1.114.1.0 发版，可先读源码，但须在浏览器复现才报错。
- [/captain](https://github.com/garrytan/gstack/tree/e82d665b58ea142a8ecb427c89bce82f320b9853/captain) 别名 `/crew`，北京时间 12 月 25 日 03:15 的提交 `#5857` 已合入主分支、尚未发版；按每日剩余预算和在途任务估算还能开几个 Agent，不停已有任务，也不是硬性扣费上限。获负责人授权后，执行者可自行合入检查通过的改动。

## 📦 GitHub Trending

北京时间 12 月 25 日 03:53 榜单快照，跨榜新增不累加。

- [google-gemini/demolab](https://github.com/google-gemini/demolab) 9,258 星，全站日榜第 2、当日 +550。该仓库提供演示技能和脚本，不是 `google/skills` 或 `google-gemini/gemini-skills`。
- [Thysrael/Horizon](https://github.com/Thysrael/Horizon) 16,834 星，全站日榜第 17、Python 日榜第 8，+360 为同一日读数。它按主题给消息打分去重，生成中英文简报。该仓库不是 `horizon-rust/horizon`。
- [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) 7,293 星，TypeScript 日榜第 9、当日 +447；周榜第 11、本周 +633，两周期不相加。开发流程写成了 Kiro、Cursor 等工具能读的规则，关键步骤须等人批准。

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
- [Python 日榜](https://github.com/trending/python?since=daily)
- [TypeScript 日榜](https://github.com/trending/typescript?since=daily)
- [TypeScript 周榜](https://github.com/trending/typescript?since=weekly)
- [Gemini demolab](https://github.com/google-gemini/demolab)
- [Horizon 仓库](https://github.com/Thysrael/Horizon)
- [AWS Labs 开发工作流](https://github.com/awslabs/aidlc-workflows)
