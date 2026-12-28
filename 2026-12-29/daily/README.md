---
title: "特朗普称不签芯片出口法案，Claude 桌面版两份新包移除 Umber Finch | AI 日报 | 2026-12-29"
date: "2026-12-29"
weekday: "星期二"
slug: "ai-daily-2026-12-29"
category: "ai-daily"
description: "美国 AI 芯片出口法案仍待落定。第三方仅确认 Claude Desktop 20.3155.2 的 macOS arm64 和 Windows x64 两份安装包已移除 Umber Finch。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261229-daily.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# 特朗普称不签芯片出口法案，Claude 桌面版两份新包移除 Umber Finch | AI 日报 | 2026-12-29

据 The Verge 转述，特朗普称不签 AI 芯片出口法案，但会让它成为法律。研究者在两份 Claude 桌面版新版安装包中都没找到 Umber Finch。

## 要点速览

- 美国官方记录仍停在送签，未见成法或否决记录。
- 第三方仅确认 Claude 桌面版两份新包移除了 Umber Finch。
- Codex Cloud 可预览 iPhone、iPad 原型，仅支持部分 SwiftUI。构建、签名和安装原生应用仍需 Mac 和 Xcode。
- 新加坡起诉云算力公司 Megaspeed，涉及 576 台服务器，指控尚待裁决。
- 81 款终端通过 L3 辅助级测试。L3 是终端标准中的等级，不是自动驾驶等级或强制认证。

## 海外大厂

### 特朗普不签字，芯片出口法案还能过吗？

特朗普此前曾表示愿意签署《2026 年出口管制现代化法案》。

S.6088 拟要求向特定受关注国家相关实体出口、再出口或境内转让某些芯片时，先取得许可。

按美国宪法，总统收到法案后有十天时间，周日不计。如果他既没签署也没退回，且国会休会没有妨碍退回，法案仍可成法。

截至今晨，GovInfo 最新记录为当地时间 12 月 21 日送交总统。

### Claude 桌面版移除了哪个组件？

12 月 28 日晚，LiteLoaderCC 检查了 Claude Desktop 20.3155.2 的 macOS arm64 和 Windows x64 两份安装包，均未发现设备检查组件 Umber Finch。

Anthropic 员工 Addy Osmani 说，测试只涉及部分账号，用于识别批量运营和转售账号的行为，未读取聊天，现已停测。

![Anthropic 4 月公布的 Claude Code 桌面界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-05-claude-desktop.jpg)

*图片来源：Anthropic，2026-04-14。*

实际涉及多少账号、旧版传过哪些字段、数据保留多久，均未核实。

### 在浏览器里试 iPhone 应用

北京时间 12 月 29 日凌晨，OpenAI Developers 演示了给滑雪游戏加后空翻，再接手试玩的过程。

![Codex Cloud 滑雪游戏预览](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-06-codex-iphone-preview.jpg)

*图片来源：9to5Mac，2026-12-28。*

有 Codex Cloud 权限的 ChatGPT Plus、Pro 和 Business 用户可通过浏览器私有链接试用 iPhone、iPad 原型，随时提修改意见。

预览仅支持部分 SwiftUI。构建、签名和安装原生应用仍需 Mac 和 Xcode。演示来自官方，编辑部未实测。

### Mistral 提醒部分 Vibe 用户更换密钥

Mistral 向 BleepingComputer 确认，11 月初，Vibe 部分云端临时工作区遭未授权访问，仅涉及 11 月 3、4 日创建且事发时仍活跃的部分工作区。公司 12 月 24 日通知受影响客户，28 日公开说明处置情况。

工作区销毁后，凭证可能仍有效。收到通知的客户应撤销或更换曾存入工作区的密钥。受影响客户数量、哪些数据遭复制仍不清楚。

### 576 台服务器牵出两项刑事指控

新加坡警方 12 月 28 日通报，Megaspeed 因涉嫌与 Aperia International 合谋向 Superphi 非法转移 576 台装有英伟达芯片的服务器，被控两项罪名。

警方估算整机总值约 1.6184 亿美元。指控尚待法院裁决。英伟达并非被告，服务器最终流向也未获法院认定。

## 国内 AI

### 企业付款出现异常，金蝶、用友提示风险

据第一财经和上海证券报报道，部分企业出现对公付款异常，金蝶、用友向客户发出风险提示。厂商通知全文尚未取得，现有信息也不足以证明 AI 独立完成了整个过程。

银企直联让财务系统直接提交付款指令。付款前宜保留人工复核，收款账户临时变更时，通过原有联系方式向对方确认。

### 哪些 AI 终端通过了 L3 测试？

12 月 25 日至 27 日，南昌智能穿戴产业活动公布测试结果。11 家企业的 81 款产品通过终端 AI 辅助能力标准第三批符合性测试，累计 218 款。

通过 L3 辅助级测试的产品包括手机、电脑、眼镜、汽车座舱和音箱。测试并非强制认证或购买推荐，与自动驾驶分级无关。完整名单未取得。

### 本地跑千问有了新选择

Unsloth 28 日晚为 Qwen4-35B-A3B 推出 Dynamic v3.5 GGUF 量化文件。这是第三方压缩的权重，千问基座没换。

![Unsloth 对不同量化版本的自测](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-unsloth-qwen4-benchmark.png)

*图片来源：Unsloth，2026-12-28。*

上图为发布方自测。量化用较低精度保存权重，长对话另占内存。

## 硬件科技

### 零跑全年全球交付突破 100 万辆

零跑 28 日宣布，2026 年全球交付量已突破 100 万辆。

![零跑 Leapmotor 全球交付里程碑海报](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-daily-20261228-leapmotor-official-announcement.png)

*图片来源：IT 之家，2026-12-28。*

公司计划在 2027 年推动自研世界模型量产上车，用于辅助驾驶。首批车型和推送日期仍待公布。

### 荣耀邀请用户到 MWC 试折叠屏

荣耀全球首席营销官关海涛 28 日在微博邀请读者到 2027 年世界移动通信大会上手阔折叠手机。售价和开售时间未公布。

## 🗣️ 大佬说

### Poteto 的三项技能

北京时间 29 日 03:23，pstack 作者 Lauren Tan 在 X 上说，她在新项目里用了三项技能，记录长期设计原则、定义成功标准、用实际观察检验新想法。

她预计，到 2027 年或许只需这三项就能让智能体更自主。她说，人起初仍要完善原则和目标，之后还要评估效果。实际效果未证实。

### 马斯克预测星舰运力

北京时间 29 日 00:29，马斯克在 X 上预测，三四年后，星舰一天送入轨道的载荷将超过地球上其他发射系统一年的总和。

这取决于每天能飞几趟。马斯克未给出对比基准。

## 🧩 热门 Skill

本期暂无新 Skill 推荐。

## 📦 GitHub Trending

北京时间今晨近 4 点，累计星数取自 GitHub API，排名和新增取自 Trending。跨榜、日周均不相加。功能据 README，编辑部未安装实测。

### NVIDIA/warp

8,603 星，全站日榜第 5、Python 日榜第 4，今日新增 680 星。Python 周榜第 17，本周新增 553 星。

英伟达 Warp 把 Python 函数编译成 CPU 或 GPU 代码，可并行模拟多种机器人碰撞。

### Companion-Inc/feynman

10,892 星，TypeScript 日榜第 13，今日新增 238 星，本周新增未取到。

这款研究助手能搜论文、读本地 PDF，保留引用和对照记录。v0.5.92 主要修复输入换行问题。

### google/or-tools

16,444 星，全站日榜第 7，今日新增 604 星，本周新增未取到。

谷歌开源的 OR-Tools 是运筹优化求解器。排班时，大模型可先读请假条，求解器再按休假日期和最低在岗人数排出班表。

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
