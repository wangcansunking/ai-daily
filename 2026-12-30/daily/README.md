---
title: "两款 Gemini 4 代码被复制，Claude 停了手机端设备检查 | AI 日报 | 2026-12-30"
date: "2026-12-30"
weekday: "星期三"
slug: "ai-daily-2026-12-30"
category: "ai-daily"
description: "Gemini 测试环境代码被复制，Claude 停止手机端类似设备检查，字节 SeedWorld 开放受邀预览。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261230-daily.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# 两款 Gemini 4 代码被复制，Claude 停了手机端设备检查 | AI 日报 | 2026-12-30

Google 确认，入侵者拿到了两款 Gemini 4 的代码副本，但没说里面有没有模型权重。Anthropic 则把 Claude 的设备检查风波从桌面带到了手机：iOS 和 Android 上的类似测试也已关闭，采到的数据正在删除。

## 要点速览

- Gemini 的代码从独立测试环境被复制；Google 称线上产品仍正常运行。
- 美众议院委员会宣布，OpenAI、Anthropic 等五家公司的掌门人将出席听证。
- 字节 SeedWorld 能控制场景相机；面壁开放 MiniCPM-o 5.5 权重。
- 腾势 Z 三个版本同日上市；长鑫存储被移出美国国防部 1260H 名单。

## 海外大厂

### Google：两款 Gemini 4 的代码被复制

12 月 29 日，Google 披露，12 月 24–25 日有人进入独立云测试环境，取得 Gemini 4 Hydrogen 和 Carbon 部分版本的代码副本。公司称已阻断访问。截至北京时间 12 月 30 日清晨，官方帖在 Hacker News（HN）获 1,204 分、627 条评论。

测试服务器不直接面向用户，却可能存着足以暴露产品设计的研发材料。Google 没交代副本是否包含训练好的权重；在聊天框里能正常使用 Gemini，也不能反推研发材料没有外流。下图是 Google 资料照片。

![Google 资料照片，非事发环境](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-gemini-photo.jpg)

*图片来源：Reuters／CNA，2026-12-29。*

### Claude 手机端也停了设备检查

此前，Claude 的桌面反欺诈试验因设备检查范围过宽受到质疑。Anthropic 首次在帮助中心说清手机端的情况：iOS 和 Android 也有类似反欺诈试验，公司称已关闭采集，正在删除相关数据，后续版本才会移除代码。官方说明在 HN 获逾千分，员工 Addy Osmani 也公开道歉。

桌面试验触及使用该应用的四种个人套餐账号中不到一成。公司称没有读取聊天或文档；它也承认，写进应用的代码能触及的范围比试验实际需要更广。手机覆盖人数和删数完成日期未披露。

![Claude 帮助中心说明 iOS 与 Android 测试已关闭](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-claude.png)

*图片来源：Claude 帮助中心。*

### OpenAI 等五家掌门人将同赴国会

美国众议院能源与商务委员会拟于美国当地 2027 年 2 月 9 日听取 OpenAI 的奥特曼、Anthropic 的阿莫迪、Google／Alphabet 的皮查伊、Meta 的扎克伯格和 SpaceX 的马斯克作证。委员会候任主席希望借这场听证推动可执行的 AI 监管规则。NBC、《金融时报》等跟进；目前公布的是听证安排，尚无立法结果。

### Grok 4.8 还在特斯拉等机构内测

马斯克此前说，圣诞节后不久会发测试版；这次他澄清，Grok 4.8 目前只在 SpaceX、特斯拉和受信合作伙伴测试。截至北京时间 12 月 30 日清晨，他的澄清帖浏览量接近百万；xAI 的公共 API 清单仍列 4.7，未公布 4.8 的公测时间。马斯克同时在推介能接任务的 Grok Bot，那不是 4.8 已向公众开放的信号。

### #DeClaude：研究者质疑 Claude 使用未刊成果

一名研究者称自己的未刊成果被使用，相关两条 HN 讨论都超过 2,000 分。The Crosscheck 找到了内容重合，却未找到证据说明重合来自 Claude 对话，也无法证实账号因此被封。这与设备检查是两件事。

## 国内 AI

### 字节 SeedWorld 把相机交给用户

字节发布 SeedWorld 1.0 Preview。普通视频生成交付的是一段画面；这里可以让场景里的时间停住，再继续移动相机，也能指定物体怎么动、事件何时发生。对做预演的人，同一个场景可以换个机位继续试，而不必每改一处就重做整段。现在仅向受邀企业伙伴开放，候补名单不是公开试用。

![SeedWorld 官方发布页模型演示画面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-seedworld.png)

*图片来源：字节 Seed 官网，2026-12-29。*

### 京东规划五年采购约 300 万台机器人

据每日经济新闻等现场报道，京东在宿迁介绍了五年采购规划，也公开了面向一线员工的转训安排。仓库里多一台机器，就多一台要调度、维修的设备，碰上异常订单还得有人接手。300 万台是规划，不是已下单或已部署的数量，更不能全算成人形机器人；转训也不等于承诺不裁员。

![京东运控场景，非许冉发言现场](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-jd.jpg)

*图片来源：大河报，2026-12-29。*

### MiniCPM-o 5.5 从托管调用走到开放权重

面壁与 OpenBMB 开放了模型权重和部署文档。上一轮用户能通过托管服务体验这款全双工多模态模型；这次开发者可以拿权重到适配机器上，自己决定服务放在哪里。全双工的直观体验是对话双方可以随时插话，但开放下载不代表普通手机能跑完整模型。

## 硬件科技

### 腾势 Z 上市：硬顶 53.99 万元，赛道版破百万

比亚迪旗下腾势把 Z 分成硬顶、敞篷和赛道三个版本，指导价分别为 53.99 万、60.99 万和 100.99 万元。零百 1.96 秒是赛道版厂商数据，不能拿来描述入门车。

![腾势 DENZA Z 上市现场与三个版本价格](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-denza.jpg)

*图片来源：IT 之家，2026-12-29。*

### 长鑫存储移出 1260H 名单

美国国防部把长鑫存储移出 1260H 名单。对这家做 DRAM 的中国厂商，变动落在一张特定名单上；芯片出口许可和采购限制另有规则，不能从这张名单的变化推导全面解禁。

![美国国防部点名移除长鑫存储 CXMT 的公告预览页](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-cxmt.png)

*图片来源：美国联邦公报公开查阅页。*

## 🗣️ 大佬说

- [穆斯塔法·苏莱曼](https://x.com/mustafasuleyman/status/2137942334503370810)（12 月 30 日）：微软 AI CEO 判断，照目前趋势，到 2027 年底 AI 会比任何一个人都聪明得多、能力也强得多。这是带时间表的个人预测，不是微软评测。
- [希瑟·阿德金斯、克里斯·贝茨](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)（12 月 29 日）：两位 Google 安全负责人说，未见模型篡改、内部人员参与或客户、用户、训练数据遭未授权访问的迹象。这里的「未见」是公司调查口径。
- [埃隆·马斯克](https://x.com/elonmusk/status/2137416651914317937)（12 月 28 日）：他建议把最难的活儿交给 Grok Bot，把它当非常聪明的员工。帖文引用的保险争议是用户转述，不能代替能力实测。
- 据[新浪科技现场报道](https://finance.sina.com.cn/jjxw/2026-12-29/doc-inkfurpq1899489.shtml)，京东 CEO 许冉 12 月 29 日在宿迁说：「AI 真正的蓝海不在云端，而在广阔的物理世界。」到了仓库，调度和故障接管也得有人负责。

## 🧩 热门 Skill

本期没有值得推荐的新 Skill，不拿旧的凑数。

## 📦 GitHub Trending

### google/langextract：40,107 星，找得到模型摘抄的出处

[LangExtract](https://github.com/google/langextract) 回到 Python 日榜第 9，今日 +122，并非新发布。Google 的这个库能把报告变成结构化字段，还能把每个字段指回原文位置。比如从合同摘出付款日期，读者可直接跳到对应条款，不必拿着模型答案重翻全文。

![LangExtract GitHub 仓库分享卡](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-langextract.png)

*图片来源：GitHub。*

### shinyobjectz/raea：7,533 星，用 React 做视频和 3D

[RAEA](https://github.com/shinyobjectz/raea) 位列 TypeScript 日榜第 1、全站日榜第 5，今日 +222。Claude 或 ChatGPT 把片段写成 React 和 TypeScript，由本机 GPU 渲染；改镜头时改代码就行。v2.0.0-rc1 是预发行版，采用 FSL，并非标准开源许可。

![RAEA GitHub 仓库分享卡](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-raea.png)

*图片来源：GitHub。*

两库本周新增未取到，功能来自 README，未安装实测。

这一天的进展有快有慢：代码已被复制，采集已停，权重已开放，采购仍在规划。

## 来源

- [Google 披露](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)；[Reuters／CNA](https://www.channelnewsasia.com/business/google-says-hacker-stole-code-two-gemini-ai-models-in-data-breach-6741601)；[HN](https://news.ycombinator.com/item?id=51104011)
- [Claude 帮助中心](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)；[Addy Osmani](https://x.com/addyosmani/status/2137782466043654191)
- [美国众议院委员会](https://democrats-energycommerce.house.gov/media/press-releases/pallone-announces-february-9-hearing-ai-ceos)；[NBC](https://www.nbcnews.com/business/corporations/musk-altman-zuckerberg-amodei-testify-house-ai-hearing-rcna616915)
- [马斯克的内测澄清](https://x.com/elonmusk/status/2137710054447194571)；[GrokMag 报道](https://grokmag.com/news/grok-4-8-private-beta/)；[The Crosscheck](https://thecrosscheck.org/factcheck/2026-12-29-anthropic-claude-research-theft-bans-declaude-factcheck/)；[#DeClaude 的 HN 讨论一](https://news.ycombinator.com/item?id=51086611)与[讨论二](https://news.ycombinator.com/item?id=51093837)
- [字节 Seed](https://seed.bytedance.com/zh/blog/seedworld-世界模型发布)；[每日经济新闻](https://www.nbd.com.cn/articles/2026-12-29/4690583.html)；[MiniCPM-o 模型卡](https://huggingface.co/openbmb/MiniCPM-o-5_5)
- [IT 之家：腾势 Z](https://www.ithome.com/1/049/404.htm)；[美国《联邦公报》预览](https://public-inspection.federalregister.gov/2026-26493.pdf)；[GitHub Trending](https://github.com/trending)
