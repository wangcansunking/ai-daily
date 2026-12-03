---
title: "Gemini 4双发：0.39秒接话，1.83秒起译"
date: "2026-12-03"
weekday: "星期四"
slug: "gemini-4-live-audio"
category: "big-tech-models"
description: "Google 发布两款实时语音模型，把首声压到 0.39 秒，让同传不到两秒起步，并让视频助手在画面变化时主动开口。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/gemini-cover.png"
batch: "evening"
cover_style: "photorealistic-editorial"
repos: []
---

# Gemini 4双发：0.39秒接话，1.83秒起译

打电话查个订单，最怕对面突然安静，你得猜它是在找东西，还是压根没听见。北京时间 12 月 3 日凌晨，Google 一口气发布两款实时语音模型，把对话首声压到 0.39 秒，也把实时同传的起步时间从 3 秒多压进了 2 秒。

## 要点速览

- **Gemini 4 Live** 在 Google 公布的测试中，高推理档首声用时 0.39 秒，约为 Gemini 3.8 Live 的三分之一。
- **Gemini 4 Live Translate** 支持 70 多种语言，官方测得起译等待从 3 秒以上降至 2 秒以内。
- **AI Studio 和 Live API** 开放预览。Gemini 4 Live 可在实时画面发生变化时主动出声。
- **手机、会议、眼镜分批接入**。Google 翻译陆续升级，Meet 面向符合资格的用户，智能眼镜计划 12 月 10 日上市。

## 0.39 秒，是先接上你的话

想象你给语音助手丢了一串要求：找订单、看能否改签、再读出两个可选时段。查库和比对都有自己的用时，但你不用等到三个步骤走完才听见动静。Google 展示的做法是先用语音接话，同时让工具在后台继续跑。

![语音模型首声延迟对比（Time to First Audio）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/first-audio.png)

*图片来源：Google 官方发布博客，Artificial Analysis 首声延迟评测图，2026-12-02。*

0.39 秒量的是第一段音频何时出来。把这个数字放到改签场景里，就是助手多久让你知道它听见了。真正拿到两个时段，还要等它找对订单、正确调用工具，以及外部系统把数据传回来。

Google 这次也给开发者开放了推理档位。简单问答可以用低档，遇到需要记住多条约束的请求再调高。高推理档的 Tau Voice v2 成绩为 **79.6%**，上一代 Gemini 3.8 Live Extended Thinking 的高推理档是 **65.1%**，相差 14.5 个百分点。

![Tau Voice v2 多步语音任务得分](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/tau-voice.png)

*图片来源：Google 官方发布博客，Tau Voice v2 评测图，2026-12-02。*

基准里也有跑得更快或任务分数更高的模型。这两个数字适合放在一起读。首声看交谈有没有空拍，多步任务分数看助手能不能把事情做完。做语音产品时，可以分别记录用户第一次听见回复和任务真正结束的时刻，两条时间线往往指向不同的改进方向。

## 翻译早一点开口，对话就少等一拍

同传里的两秒很长。对方在店里报两个价格，译声刚讲到第一个，店员已经开始解释第二个怎么打包。Gemini 4 Live Translate 把开头的空白压短，听众更容易知道什么时候该接话。

| 模型 | Google 公布的延迟 | 对应动作 |
| --- | --- | --- |
| Gemini 4 Live | 首声 0.39 秒（高推理档），3.8 Live 为 1.18 秒 | 助手开始回应 |
| Gemini 4 Live Translate | 起译 1.83 秒，3.5 Live Translate 为 3.20 秒 | 听众开始收到译声 |

Google 用 12 个语言对的 1,500 段语音跑了自动评测，把起译时间和持续翻译中的落后量分开量。前者决定开场要等多久，后者决定一段话讲到半途时，听众是否还跟得上原声。

![实时翻译质量与起译等待的对比](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/translate-lag.png)

*图片来源：Google 官方发布博客，同传译质与起译延迟评测图，2026-12-02。*

评测涵盖的 12 个语言对只是产品所支持语言组合的一部分。像英语和印地语这样语序差异明显的组合，早开口仍需判断后半句会怎么落。在旅行里听报价或在会议上记日期时，直接复述一次关键数字，通常比重听整段快。

外放还有个实际麻烦：手机扬声器刚播出的译声，可能又被麦克风收到。新版做了自动回声抑制，目标是减少译声被再次翻译。戴耳机和把手机放在桌上外放，是两种值得亲耳听一遍的使用环境。

## 镜头一转，助手知道什么时候插话

Gemini 4 Live 的另一项变化是主动视频。开启后，模型能持续接收摄像头或共享屏幕的画面，在有新情况时主动说话。开发者可在 Google AI Studio 打开开关，也可通过 Gemini Live API 的预览接入。

![Gemini 4 Live 主动视频（Proactive Video）演示中的桌面与笔记本](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/proactive-ui.png)

*图片来源：Google 官方发布博客，主动视频产品演示视频帧（含模拟界面），2026-12-02。*

Google 披露的 Aira 原型给了一个具体例子：布掉到地上，模型看见后主动提醒。Aira 原本通过实时视频把盲人和低视力用户接给人工视觉解说员，目前在可信测试者中试用这套原型，人工服务仍在运行。

这类交互的难点是选对开口时机。摄像头一动，取景框里总会有变化。若你只想知道绿灯有没有亮，助手只需在绿灯亮起时说一句。让它暂时保持安静，和让它说得快一样影响使用感受。

## 手机上先试哪一个入口

想试语音来回，打开 Gemini App 里的 Gemini Live。Search Live 则会在未来几周逐步加入和语音同步出现的画面，比如边听操作步骤，边在屏幕上看到对应提示。开发者还可以在 AI Studio 试听两款模型共用的 2,000 多种预设音色。

![Search Live 语音与屏幕视觉结果同步展示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/search-ui.png)

*图片来源：Google 官方发布博客，Search Live 产品演示视频帧（含模拟界面），2026-12-02。*

想体验同传，从 Android 或 iOS 的 Google 翻译开始，普通耳机就能用。Meet 会逐步向符合资格的 Google AI 和 Workspace 用户提供升级。计划 12 月 10 日上市的智能眼镜首发美国和韩国，把翻译也带到了不用掏手机的场合。

有多语会议的团队可以先拿一段熟悉的开场白试用：让同事自然地讲三四句，中间放一个人名和一个日期，听听译声什么时候进来、后面有没有越落越远。这样的短试用比单听开场两秒更接近真实开会。

**这轮升级最直接的变化，是把等待缩短到人愿意继续聊下去的节奏，至于交谈能办成什么，还得看工具、译文和开口时机。**

## 来源

- [Google 官方发布：Gemini 4 Live 与 Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)
- [Google DeepMind：Gemini 4 Audio 模型卡](https://deepmind.google/models/model-cards/gemini-4-audio/)
- [Google AI for Developers：Gemini Live API](https://ai.google.dev/gemini-api/docs/live)
