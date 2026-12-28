---
title: "特朗普改口不签 AI 芯片出口法案，Claude 两款安装包移除设备检查组件 | AI 日报 | 2026-12-29"
date: "2026-12-29"
weekday: "星期二"
slug: "ai-daily-2026-12-29"
category: "ai-daily"
description: "美国芯片出口法案仍待落定，Claude 桌面版两款安装包移除设备检查组件，Codex Cloud 开放 iPhone 原型预览。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261229-daily.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# 特朗普改口不签 AI 芯片出口法案，Claude 两款安装包移除设备检查组件 | AI 日报 | 2026-12-29

特朗普改口说不签 AI 芯片出口法案，却仍打算让它成为法律。另一场争议也有了进展，研究者在两份 Claude 新版安装包里都没找到此前的设备检查组件。

## 要点速览

- 美国官方记录仍停在送交总统，尚未见法案成法或遭否决的记录。
- 第三方只抽查了两份 Claude 安装包。Codex Cloud 开放 iPhone 原型预览。
- 新加坡起诉云算力公司 Megaspeed，涉及 576 台服务器，指控尚待法院裁决。
- 国内又有 81 款终端通过 AI 辅助级测试。零跑称全球年交付突破百万辆，世界模型上车仍是明年计划。

## 海外大厂

### 特朗普不签字，芯片出口法案还能过吗？

据 The Verge 转述，特朗普称不会签署《2026 年出口管制现代化法案》，但会让它成为法律。他此前曾表示愿意签字。

S.6088 拟要求向特定受关注国家相关实体出口、再出口或境内转让某些芯片时，先取得许可。

按美国宪法，总统收到法案后有十天时间，周日不计。如果他既没签署也没退回，且国会休会没有妨碍退回，法案仍可成法。

截至今晨，GovInfo 列出的最后进展是当地时间 12 月 21 日送交总统。

### Claude 桌面版的设备检查去哪了？

12 月 28 日晚，LiteLoaderCC 检查了 Claude Desktop 20.3155.2 的 macOS arm64 和 Windows x64 安装包，两者都已找不到 Umber Finch 组件。

Anthropic 员工 Addy Osmani 此前说，公司只对部分账号做了测试，用来辨认批量经营和转售账号的行为，没有读取聊天，测试已经关闭。

![Claude 桌面版 Code 界面演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-05-claude-desktop.jpg)

*图片来源：Anthropic，2026-04-14。*

旧版传过哪些字段、保留多久，单靠新版安装包无从得知。

### 在浏览器里试 iPhone 应用

29 日凌晨，OpenAI Developers 演示了如何给滑雪游戏加后空翻，再接手操作，试试手感。

![Codex Cloud 滑雪游戏预览](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-06-codex-iphone-preview.jpg)

*图片来源：9to5Mac，2026-12-28。*

有 Codex Cloud 权限的 ChatGPT Plus、Pro 和 Business 用户可在浏览器里点开私有链接，边试 iPhone、iPad 原型边提修改意见。

预览只支持部分 SwiftUI。要构建、签名、安装原生应用，仍需 Mac 和 Xcode。以上来自官方演示，编辑部未实测。

### Mistral 提醒部分 Vibe 用户更换密钥

Mistral 向 BleepingComputer 确认，Vibe 云端临时工作区曾遭未授权访问。事件发生在 11 月，公司 12 月 24 日通知受影响客户，28 日公开说明处置情况。

临时工作区销毁后，凭证可能仍有效。收到通知的客户应按提示更换密钥。受影响客户数量、哪些数据遭复制仍不清楚。

### 576 台服务器牵出两项刑事指控

新加坡警方 28 日通报，Megaspeed 涉嫌与 Aperia International 合谋，向 Superphi 非法转移一批装有英伟达芯片的服务器。

警方估算这批整机价值约 1.6184 亿美元。被起诉的是 Megaspeed，英伟达并非本案被告。法院尚未认定这些服务器最终流向中国。

## 国内 AI

### 企业付款出现异常，金蝶、用友提示风险

据第一财经和上海证券报报道，部分企业出现对公付款异常，金蝶、用友向客户发出风险提示。厂商通知全文尚未取得，现有信息也不足以证明 AI 独立完成了整个过程。

银企直联允许财务系统直接提交付款指令。放款前宜保留人工复核，收款账户临时变更时，通过原有联系方式向对方确认。

### 81 款 AI 终端过了 L3，音箱也在其中

12 月 25 日至 27 日的南昌智能穿戴产业活动公布第三批结果，11 家企业的 81 款产品通过 L3 辅助级测试，累计达到 218 款。

手机、电脑、眼镜、汽车座舱和音箱均在其列。L3 在这里指终端辅助能力，与自动驾驶分级无关。

### 想在本地跑千问，又多了一批文件可选

Unsloth 28 日晚为 Qwen4-35B-A3B 推出 Dynamic v3.5 GGUF 量化文件。这是第三方压缩的权重，千问基座没换。

![Unsloth 对不同量化版本的自测](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-unsloth-qwen4-benchmark.png)

*图片来源：Unsloth，2026-12-28。*

上图是发布方自测。量化能压缩权重，选文件时仍要给长对话留出内存。

## 硬件科技

### 零跑全年全球交付突破 100 万辆

零跑 28 日宣布，2026 年全球交付量已突破 100 万辆。

![零跑 Leapmotor 全球交付里程碑海报](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-20261228-leapmotor-official-announcement.png)

*图片来源：IT 之家，2026-12-28。*

公司计划在 2027 年推动自研世界模型量产上车，用于辅助驾驶。首批车型和推送日期仍待公布。

### 荣耀邀请用户到 MWC 试折叠屏

荣耀全球首席营销官关海涛 28 日在微博邀请读者到世界移动通信大会上手阔折叠手机。售价和开售时间尚未公布。

## 🗣️ 大佬说

### Poteto 想让 AI 自己做决定，先写下项目目标

北京时间 29 日 03:23，pstack 作者 Lauren Tan 在 X 上说，她在新项目里用三个基础技能，分别记录长期设计原则、定义项目成功标准、用实际观察检验新想法。

她预计，2027 年或许靠这三项就能让智能体更自主，前提是人先完善原则和目标、评估效果。

### 马斯克把星舰的一天和同行的一年放在一起比

北京时间 29 日 00:29，马斯克在 X 上预测，三四年后，星舰一天送入轨道的载荷将超过地球上其他发射系统一年的总和。

这个预测还取决于每天能飞几趟。马斯克没有给出对比基准。

## 🧩 热门 Skill

本期没有值得推荐的新 Skill，不拿旧的凑数。

## 📦 GitHub Trending

以下为北京时间今晨近 4 点的榜单。项目功能据各自 README，未经编辑部安装实测。

### NVIDIA/warp

8,603 星，全站日榜第 5、Python 日榜第 4，今日新增 680 星。Python 周榜第 17，本周新增 553 星。跨榜不相加。

![NVIDIA/warp 仓库概览](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-warp.png)

*图片来源：GitHub。*

英伟达的 Warp 能把 Python 函数编译成在 CPU 或 GPU 上执行的代码。机器人开发者能并行模拟多种碰撞。

### Companion-Inc/feynman

10,892 星，TypeScript 日榜第 13，今日新增 238 星，本周新增未取到。

![Companion-Inc/feynman 仓库概览](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-feynman.png)

*图片来源：GitHub。*

这款研究助手能搜论文、读本地 PDF，保留引用和对照记录。刚发布的 v0.5.92 主要修复了输入换行问题。

### google/or-tools

16,444 星，全站日榜第 7，今日新增 604 星，本周新增未取到。

![google/or-tools 仓库概览](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-or-tools.png)

*图片来源：GitHub。*

谷歌开源的 OR-Tools 是运筹优化求解器，和大模型各有所长。比如排班时，可以让大模型先读懂员工的请假条，再把休假日期、最低在岗人数交给求解器，找出同时满足这些条件的班表。

今天，芯片出口法案仍待落定，开发者已经能在浏览器里试用手机原型。

## 来源

- [The Verge](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act)
- [GovInfo 进度](https://www.govinfo.gov/bulkdata/BILLSTATUS/119/s/BILLSTATUS-119s6088.xml)
- [美国宪法](https://www.archives.gov/founding-docs/constitution-transcript)
- [送签文本](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/html/BILLS-119s6088enr.htm)
- [LiteLoaderCC 安装包记录](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/384a163e14c9ee3724a04c7a1554b7a73936c80f/evidence/umber-finch/20.3155.2/verification.json)
- [Addy Osmani 回应](https://x.com/addyosmani/status/2137276318526148657)
- [Claude 桌面版演示](https://claude.com/blog/claude-code-desktop-redesign?cmid=92d2c7e9-2eb2-4d6f-9c72-026a31e4100e)
- [OpenAI 演示](https://x.com/OpenAIDevs/status/2137619257206976604)
- [套餐范围](https://x.com/OpenAIDevs/status/2137619269257191865)
- [Codex Cloud 帮助](https://help.openai.com/en/articles/20001545-using-codex-cloud)
- [9to5Mac](https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/)
- [新加坡警方](https://www.police.gov.sg/media-hub/news/2026/12/20261228_megaspeed_international_pte_ltd_charged_for_conspiring_to_illegally_transfer_servers_containing_nvidia_chips_which_were_benefits_of_criminal_conduct)
- [第一财经](https://www.yicai.com/news/103509435.html)
- [上海证券报](https://finance.sina.com.cn/money/bank/bank_hydt/2026-12-28/doc-inkfsswf0223988.shtml)
- [经济日报](https://www.ce.cn/xwzx//gnsz/gdxw/202612/t20261228_3345225.shtml)
- [Unsloth 发布帖](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/106)
- [IT 之家·零跑](https://www.ithome.com/1/048/298.htm)
- [IT 之家·荣耀](https://www.ithome.com/1/048/519.htm)
- [Poteto 原帖](https://x.com/poteto/status/2137630422595231887)
- [马斯克原帖](https://x.com/elonmusk/status/2137586762100748749)
- [GitHub 日榜](https://github.com/trending?since=daily)
- [Python 日榜](https://github.com/trending/python?since=daily)
- [Python 周榜](https://github.com/trending/python?since=weekly)
- [TypeScript 日榜](https://github.com/trending/typescript?since=daily)
- [NVIDIA/warp](https://github.com/NVIDIA/warp)
- [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman)
- [更新记录](https://github.com/Companion-Inc/feynman/releases/tag/v0.5.92)
- [google/or-tools](https://github.com/google/or-tools)
