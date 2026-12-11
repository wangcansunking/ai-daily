---
title: "Gemini 转写一分为二：3 分钟跑通直播字幕和会后跳转"
date: "2026-12-11"
weekday: "星期五"
slug: "gemini-transcribe-workflow-2026-12-11"
category: "ai-tools-practice"
description: "同一份录音走两条转写路线，拿小词表提升术语准确度。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261211-noon-tr.png"
batch: "noon"
cover_style: "data-visual"
---

# Gemini 转写一分为二：3 分钟跑通直播字幕和会后跳转

一场产品评审，实时字幕要跟得上抢话，会后纪要又得跳回原音找决定。12 月 10 日，Google 给了这两个需求各一款 Gemini 转写工具：Live 1 盯着正在说的话，离线版 Transcribe 1 接手录好的文件，单次最长 8 小时。

## 要点速览

- Gemini Transcribe Live 1 支持 88 种语言，面向实时字幕、语音助手和 8 kHz 电话音频。
- Gemini Transcribe 1 支持 93 种语言，可输出词级时间戳。短于 15 分钟的录音支持最多 8 位说话人分离。
- 两款都允许每次请求传入最多 1,000 个术语，提高相关词的识别概率。先用 10 个高频词起步，比从全公司词表开始更容易发现改善。
- 用同一段 3 分钟录音走一次实时、一次离线，再决定项目需要哪条链路。

## 先把需求分成两句话

「同事说出工单号，我得马上在屏幕上看到。」这是实时字幕问题。音频还在进来，字幕就要陆续出现。研发直播、跨语种演示和电话助手都关心这个时差。尤其是带字母与数字的代号，差一个字符就可能指向另一条记录。

「会后我得知道这句谁说的，从录音的哪一秒开始。」这时走离线批处理，词级时间戳能帮人直接跳回原音，短音频的说话人标签能先把发言分组。两种需求同时出现时，可以先记录实时字幕供当场使用，再从获准保存的原音单独生成会后记录。

| 任务 | 首选入口 | 输出要留住 |
| --- | --- | --- |
| 演示字幕、电话助手 | Gemini Transcribe Live 1 | 字幕出现时机、最终落定的术语 |
| 录屏、播客、会后回听 | Gemini Transcribe 1 | 原话、词级时间戳、适用时的说话人标签 |

![Voice Arena 流式转写评测](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-gemini-voice-arena.png)

*图片来源：Google 官方发布文中的 Voice Arena 流式转写评测，2026-12-10。*

## 录 3 分钟，同一段素材走两遍

**第一遍做一段能听出来对错的素材。** 找一位同事，用两台设备或一部手机在安静房间录一段虚构发布会。念出「北斗组件」「缓存迁移」「工单 A17」等约十个词，故意停顿一次、插话一次，再重复一两个代号。记下术语拼写和谁说了哪几句。

**第二遍走实时。** 从 Google AI Studio 或 Gemini API 选择发布页对应的流式入口，给它接一段获准使用的音频。用麦克风读同一脚本时，可以记下屏幕上第一条字幕出现的时机，再看停顿处怎样断句。若客户端会改写尚未落定的字幕，给这些字用淡色，最终文本再用正常色。

环境噪声也值得单独留一份。把同一段素材用稍低音量重放一次，再放一段房间背景音。Google 发布页的 SVQ 图是流式噪声条件下的比较。它提示了实验方向，你自己的麦克风、会议室距离和压缩链路仍会改变结果。

![Google SVQ 噪声下的实时转写结果](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-gemini-svq.png)

*图片来源：Google 官方发布文中的 Google SVQ 噪声下的实时转写结果，2026-12-10。*

**第三遍走离线。** 在批处理入口上传录好的文件，请求词级时间戳，也可以为符合时长要求的音频请求说话人分离，并保存原始输出。拿两句争论和一句结论，从输出标的时间跳回播放器。能快速定位原音，这份文本才有了会议纪要以外的价值。

![Gemini Transcribe 1 说话人分离界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-gemini-diarization.png)

*图片来源：Google 官方说话人分离演示截帧，2026-12-10。*

## 术语表先放十个词，再看值不值得扩

最容易入手的是产品名、项目缩写、工单格式和专有名词。把第一次转写的高频错词放进词表，用同一段文件再跑一次，对比关键术语的拼写。顺便留一句相近但不同的词，例如「缓存移交」，看看会不会被过度拉向词表里的「缓存迁移」。

实时场景也可以用这招。把人名、正式产品名或常见错误术语做成可更新的词表，让每个项目只传自己的那一份。数字上限是容量，词表越贴近当前谈话，团队越容易定位哪组词带来了变化。

如果手边只有一条音轨，也可以先让两人轮流读，每人说短短十几秒。说话人编号只是分组，用户名要靠参与者或已知语境对应。碰到重叠发言、两个远近不一的麦克风，留个需要回听的标记会比强行署名省工。

团队试用时可以留一张两行对照表，用「术语正确数」和「字幕可用的等待时间」记录实时版，用「关键句能否跳回原音」记录离线版。中文和英文混说时，额外挑一句含英文缩写的中文句子。两轮保留同一份输入，修改词表后就能看出哪段真的变好了。

## 交出去的是一份能回到原音的记录

Google 援引 Artificial Analysis 数据，Live 1 在流式测试中的词错误率为 2.6%，Transcribe 1 在非流式测试中的词错误率为 2.2%。两项来自不同测试设置。选型时把延迟、术语和跳回原音这三项放回各自场景，就能避免拿一个数字决定所有任务。

![Artificial Analysis 离线转录词错误率](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-gemini-artificial-analysis.png)

*图片来源：Google 官方发布文中的 Artificial Analysis 离线转录词错误率，2026-12-10。*

长会可以保留总录音和统一时间轴。若需要明确区分人声，可先用短于 15 分钟的片段试做，并保留片段起点用于回填时间。跨段的说话人编号单独对应，例如「片段一的说话人 2」和「片段二的说话人 2」先各自记，能认出来以后再合并。

交付给同事时，有时间点的原话和人工提炼的行动项可以并列。行动项写清负责人和截止日期，若原话没有说，就留空等补充。这样既让回看变快，也留住追问「谁在什么时候说了这句」的入口。

一句话总结：让 Live 1 顶住现场节奏，让 Transcribe 1 留下可跳转的底稿，再用一份小词表改善业务术语的识别。

## 🔗 来源

- [Google 官方发布与基准、噪声图和产品演示](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- [Google Gemini API 音频文档入口](https://ai.google.dev/gemini-api/docs/audio)
- [Google AI Studio](https://aistudio.google.com/)
