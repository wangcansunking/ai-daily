---
title: "OpenAI 开口控 Mac，DeepSeek 终端跑分 61.1 | AI 日报 | 2026-12-15"
date: "2026-12-15"
weekday: "星期二"
slug: "ai-daily-2026-12-15"
category: "ai-daily"
description: "六条要闻和五个 GitHub 日榜项目，覆盖桌面智能体、国内模型与开发工具。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261215-daily.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# OpenAI 开口控 Mac，DeepSeek 终端跑分 61.1 | AI 日报 | 2026-12-15

今早，AI 把手伸向了三个原本需要你亲自盯着的地方。OpenAI 让 ChatGPT 看着 Mac 屏幕动鼠标，谷歌让 Gemini 在后台盯邮箱和日程，DeepSeek 则让编程代理同时派出几路工具。顺手关注 GitHub 日榜，今天有五个值得打开 README 的项目。

## 要点速览

- Skydive 把官方 OSWorld 2.1 桌面任务用时从约 11 分钟压到约 2 分钟。
- 谷歌的主动式 Gemini Agent 在四国免费开启推送，手机上的 Gemini Live 同步扩能。
- DeepSeek Flash 新版终端评测从 39.2 升至 61.1，并披露昇腾 950DT 参与训练。
- Copilot 到期退役六个模型，Kimi K3 的推荐替代仍待公布。

## OpenAI：从 11 分钟到 2 分钟，Mac 可以边说边动

Skydive 进入 ChatGPT 的 macOS 客户端。它能看实时屏幕、移动鼠标、点击和输入，语音与文字可以在同一会话里切换。人一动鼠标就有优先权，连按两次 Esc 可以结束会话。

OpenAI 用同一 GPT‑6.1 Terra 做了对照，OSWorld 2.1 准确率相近，整题用时约 11 分钟降到约 2 分钟。首发面向符合地区条件的 Pro 与全球 Business Premium。此时屏幕上卡着一段正在渲染的视频，AI 也得等软件把它跑完。

![Skydive 实时视频与音频流和旧截图循环的对照](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-skydive-pipeline.jpg)

*图片来源：OpenAI《Meet Skydive》工作流程图，2026-12-14。*

![Skydive 在图像编辑软件中工作的官方演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-skydive-demo.jpg)

*图片来源：OpenAI《Meet Skydive》图像编辑产品演示，2026-12-14。*

## Google：Gemini 免费在四国接活，找邮件还能顺手拉日历

Google 推出消费者版 Gemini Agent，首批覆盖美国、加拿大、澳大利亚和韩国。新入口能在同一条对话里处理横跨多天的事，例如从邮箱捞出学校活动通知，草拟确认邮件，再提议把活动放进日历。

![Gemini Agent 主动提示学校活动并提议草拟邮件与添加日历](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-gemini-demo.jpg)

*图片来源：Google《Meet the new Gemini agent》产品演示，2026-12-14。*

升级后的移动端 Gemini Live 也开始推送，支持 70 多种语言，英国和欧洲经济区暂除外。这里的四国指 Agent 标签的起始范围。想要后台办事和想要边说边找屏幕里的东西，现在有不同入口。

## Meta：第三方助手离开 WhatsApp，Instinct 先搬去短信

据 Instinct 首席执行官向 TechCrunch 透露，Meta 从 12 月 14 日起限制该公司个人助手在 WhatsApp 上的接入，欧洲、巴西和土耳其有例外。Instinct 已在美国接入 RCS，也推出了 Android 应用。用惯原有聊天入口的人可能要换地方继续对话。

平台握着消息入口，助手厂商握着任务和会话。两者一旦拆开，便捷性马上取决于替代入口在哪里、有没有覆盖你的设备和地区。这比换一个模型版本更直接。

## GitHub Copilot：六个模型到期，Kimi K3 等待接班

GitHub 在 12 月 14 日按计划停用六个 Copilot 模型，范围涵盖 Chat、补全、内联编辑和 Agent 模式。Claude Fable 5、Gemini 4 Argon 和 Grok 4.6 等已有建议替代，Kimi K3 对应一栏仍写着待公布。

Claude Haiku 4.5 对个人年付订阅者有保留例外。对在设置里固定过模型的开发组，最现实的变化是个人和团队的可选模型可能分叉，平时常用的那套组合需要重新选档。

## 🇨🇳 国内 AI 观察

### DeepSeek：Flash 工具并行，昇腾参与训练

V4.1-Flash-1214 已上 Web、App 和 API，并发布 MIT 权重。DeepSeek 自测的 Terminal-Bench 4.1 从 39.2 升至 61.1。公开曲线同时显示，新版能用更少时间完成终端任务。跨文件检索、拉取多份日志一类能并行展开的工作，尤其吃得到这种改进。

![新版和旧版 Flash 的编程及终端任务速度和通过率曲线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-deepseek-time.jpg)

*图片来源：DeepSeek《DeepSeek-V4.1-Flash-1214》评测速率曲线，2026-12-14。*

中文公告还披露英伟达 GPU 与华为昇腾 950DT 联合参与训练。官方未披露两种硬件的配比和分工，这次可以确定的是昇腾进入了模型迭代的训练链路。

### 字节 Seed3D 3.0 上即梦：4K 几何、8K 纹理，还能单修零件

字节 12 月 14 日发布 Seed3D 3.0，接受 1–6 张参考图，几何精度有五档，最高 4K，纹理贴图最高 8K。现在可以先用正侧背图出一版低精度白模，形体满意后再升档做细节，或者选中一个部件重修。

对电商和游戏美术，侧面标签和背面结构尤其值得试。多视角输入把它们从模型自行猜测的细节，变成可单独提供的参考。模型已上线即梦，火山引擎 API 将随后开放。

## 📦 GitHub Trending

北京时间 12 月 15 日早班抓取 GitHub 全站、Python 与 TypeScript 日榜。表中为累计星标和 GitHub 页面给出的日增。

| 项目与榜位 | 星标 / 日增 | 值得点开的地方 |
| --- | --- | --- |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) · Python 第 15 | 9,145 / +93 | 从历史会话学习常用命令，并减少重复加载的工具。 |
| [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) · 全站第 13 | 157,728 / +310 | 在电脑端镜像和操作 Android，演示手机界面不用举着拍。 |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) · TS 第 4 | 121,916 / +352 | 把多个 Agent 放进同一工作台，项目和任务都能找到负责人。 |
| [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) · Python 第 7 | 33,601 / +54 | 面向长文档的一次性解析，适合先用多页 PDF 试阅读顺序。 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) · TS 第 8 | 7,783 / +317 | 95 个 Blender 技能，把粗模、制作和引擎导出拆成可复用步骤。 |

今天的变化很具体：AI 正从回答你要做什么，走到能在你看得见的界面里把活往前推。

## 来源

- [OpenAI｜Meet Skydive](https://openai.com/index/meet-skydive/)
- [Google｜新版 Gemini Agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)
- [TechCrunch｜Instinct 迁移与 WhatsApp 限制](https://techcrunch.com/2026/12/10/ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal/)
- [GitHub Changelog｜12 月 Copilot 模型退役](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/)
- [DeepSeek｜V4.1-Flash-1214 公告](https://api-docs.deepseek.com/zh-cn/news/news261214/)
- [字节跳动 Seed｜Seed3D 3.0 正式发布](https://seed.bytedance.com/zh/blog/introducing-seed3d-3-0-finer-detail-more-control)
- [GitHub Trending｜全站日榜](https://github.com/trending?since=daily)
- [GitHub Trending｜Python 日榜](https://github.com/trending/python?since=daily)
- [GitHub Trending｜TypeScript 日榜](https://github.com/trending/typescript?since=daily)
