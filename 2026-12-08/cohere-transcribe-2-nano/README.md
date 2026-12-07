---
title: "Cohere开放两款语音模型，4.5亿参数也能逐词打时间戳"
date: "2026-12-08"
weekday: "星期二"
slug: "cohere-transcribe-2-nano"
category: "big-tech-models"
description: "对比两款开放权重语音模型的远场、混语和批量表现，拆开吞吐与单条录音的等待时间。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/cohere-transcribe-2-nano.png"
batch: "morning"
cover_style: "editorial-still-life"
---

# Cohere开放两款语音模型，4.5亿参数也能逐词打时间戳

把录音转成文字，最烦的常常是剩下的那一点错：会议室里坐得远的人被漏掉，采访里的名字被写错，剪视频时还得靠耳朵找那句原话。12 月 7 日，Cohere 同时开放两款语音识别模型。小号只有 4.5 亿参数，已经在厂商的多项对照中压过更大的开源对手。

## 要点速览

- Transcribe 2 和 Nano 分别有 20 亿、4.5 亿参数，覆盖 14 种语言，权重采用 Apache 2.0。
- Cohere 公布的 CHiME-6 远场测试中，两款分别交出 13.26% 和 14.92% 的词错率。
- 两款都支持逐词时间戳、自动语言识别、逐字或清稿输出，定位覆盖本地听写与批量转录。

## 一场远场录音，拉开三个百分点

Cohere 选了一组很贴近日常的难题：几个人在家里交谈，拾音设备离说话者有一段距离。这样的音频里有回声、插话和环境声。模型要从这些声音里抓住句子，还要决定哪些词应当写进稿子。

以下数据来自同一篇 Cohere 发布稿。CHiME-6 反映远处麦克风录下的多人交谈，SwitchLingua 则混合英语和其他语言。表里的词错率越低越好，计入漏词、错词和多出来的词。

| 模型 | CHiME-6 词错率 | SwitchLingua 词错率 |
| --- | --- | --- |
| Cohere Transcribe 2 | 13.26% | 7.05% |
| Cohere Transcribe 2 Nano | 14.92% | 14.91% |
| 阿里 Qwen3-ASR-1.7B | 14.67% | 18.57% |
| 微软 MAI-Transcribe-2 | 15.47% | 5.31% |
| OpenAI Whisper large-v3 | 20.29% | 36.63% |

![Far-Field ASR 远场语音识别榜对比](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/cohere-farfield.jpg)

*图片来源：Cohere Transcribe 2 官方发布稿，2026-12-07。*

两个榜单放在一起，小模型的取舍就出来了。Nano 的远场成绩距标准版 1.66 个百分点，碰到一句话里来回切语言，差距接近 8 个百分点。对在桌边录语音备忘的人，留出更少的计算资源很有吸引力。跨国会议里，中途换语言可能会让更大的版本物有所值。

远场图和表格也在回答不同问题。图里用的是 Far-Field ASR Leaderboard，表里是 CHiME-6。即使两个测试都含远处说话的音频，录音来源、任务切分和文本处理也可能不同，分数需要放回各自的测试场景。

## 小版本保留逐词时间戳和清稿

两款都能输出带起止时间的词，做字幕的人可以直接跳到一句话对应的时间，编辑也能查出自动清稿删去了哪些口头重复。产品支持两种转录模式：逐字稿保留停顿词与复述，清稿整理出读起来更顺的文字。

和常见识别系统类似，这一代先把波形转成声学特征，再由编码器提取语音信息、解码器写出词序列。模型卡显示，编码器上还有两个用于定位词语的小组件。模型也可做强制对齐，把已有文本中的词对回音频时间轴。

![六套长音频样本平均词错率](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/cohere-longform.jpg)

*图片来源：Cohere Transcribe 2 官方发布稿，2026-12-07。*

长录音是另一回事。Cohere 在六套英语长音频数据上给出的平均词错率是标准版 7.77%、Nano 8.20%。样本包括财报电话会、访谈、播客和客服通话。平均分贴得很近，但遇到陌生专有名词时，字幕里每一个错字都可能落到搜索关键词上。

模型卡列出的中文支持是普通话。多语言平均分把各语种揉成一个数，日常使用时，普通话混入英文品牌名、地域口音或行业缩写，体验可能与干净语料差一截。清稿适合整理备忘和草稿，涉及引语、数字与专名时保留逐字稿更方便回听。

## 2 万倍实时，指一张卡能并行吞多少音频

Cohere 用 H200 和经过 GPU 优化的 Fast-GPU-ASR 测离线批量，Nano 超过 20,000 倍实时吞吐，标准版超过 8,700 倍。这里的倍数衡量单位处理时间能消化多少秒音频。大批历史音频并排处理时很有意义，单条录音从上传到拿到结果还会经历排队和数据传输。

![H200 批处理吞吐与英语词错率的关系](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/cohere-batch.jpg)

*图片来源：Cohere Transcribe 2 官方发布稿，2026-12-07。*

在另一套单卡 H100 的 vLLM 在线服务测量里，厂商给出 Nano 8,120 倍、标准版 4,310 倍，测试材料是长音频。启用逐词时间戳后，厂商报告两者吞吐分别下降 20% 和 8%。应用若既要吞吐又要字幕时间轴，这笔开销会体现在同一张卡承接的任务数量上。

![单卡 H100 的 vLLM 服务吞吐对比](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/cohere-serving.jpg)

*图片来源：Cohere Transcribe 2 官方发布稿，2026-12-07。*

部署方式也会改变实际体验。做离线语音备忘录的用户只有一两段录音，启动时间和电池消耗比服务器峰值更显眼。做节目档案的团队可能每天导入大量旧节目，批量吞吐、时间戳准确度和后续人工修改量才会一起决定成本。

两款模型都可以从 Hugging Face 下载。最容易感受到差别的素材往往就在手机里：一段贴近麦克风的独白、一段远处发言，再加上几句混用两种语言的采访。把错词和时间轴对照原音频，比只听一段挑过的演示更容易选到合适的版本。

对一家要把访谈做成字幕和搜索库的团队，逐字稿还可以用来生成索引，清稿则适合继续编辑。保留同一段录音的两种输出，能让后期人员从成稿直接跳回原句。

**一句话总结**：Cohere 把逐词时间戳和多语言识别一起带进了 4.5 亿参数，标准版则为远场和混合语言留出了更大的余量。

## 来源

- [Cohere 发布稿和完整横评图表](https://cohere.com/blog/transcribe-2)
- [Cohere API 更新公告](https://docs.cohere.com/v2/changelog/transcribe-2)
- [Transcribe 2 官方模型卡](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)
- [Transcribe 2 Nano 官方模型卡](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)
- [CHiME Challenge](https://www.chimechallenge.org/)
