---
title: "MiniCPM5上iPhone：约3GB跑30 token/s"
date: "2026-12-06"
weekday: "星期日"
slug: "minicpm5-15b-iphone"
category: "big-tech-models"
description: "拆解 MiniCPM5 的手机解码数据、官方横评和不同设备的权重入口。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/minicpm5-15b-iphone.png"
batch: "morning"
cover_style: "editorial-still-life"
---

# MiniCPM5上iPhone：约3GB跑30 token/s

一部 iPhone 能跑 150 亿参数的语言模型吗？OpenBMB 给出了一组颇有冲击力的数字：iPhone 18 Pro Max 上，约 3 GB 运行内存条件下，MiniCPM5-15B-A2.5B 的解码速度达到 30 token/s。它把小模型竞争拉到了一个很具体的地方：手机内存吃紧时，还能吐字多快。

## 要点速览

- MiniCPM5-15B-A2.5B 总参数 15B，每个 token 激活 2.5B，开放权重采用 Apache 2.0。
- 官方同机测试在不限内存条件下达到 52 token/s，约 3 GB 条件下达到 30 token/s。
- OpenBMB 的综合评测给出 64.4 分，部分长上下文项目仍落后于更大的对手。
- GGUF、MLX、GPTQ 和 LiteRT 有不同的部署入口，手机成绩采用团队自己的运行配置。

## 2.5B 负责算，15B 仍得找地方放

OpenBMB 在 12 月初推出这款面向端侧智能体的稀疏混合专家模型。在每一步生成里，路由器把 token 交给一部分专家处理。模型有更大的参数池可用，但一步只激活其中一部分，所以每步算量能比同等体量的稠密模型更低。

手机最吃紧的地方是，下一步要用的专家可能还没在内存里。OpenBMB 在 LES 1.0 基础上加入原生专家预取路由训练，团队称专家预取预测准确率平均提高约 11%。把下一步可能用到的权重提早搬过来，可以减少等待。预测落空则可能白白占用带宽和内存。

官方把两个手机数字都放在了同一款设备上。52 token/s 对应不限制内存的场景，30 token/s 对应约 3 GB 运行内存。两者都是 OpenBMB 自测的解码速度，模型卡未给出这两组测试的具体后端和量化配置。长提示词的处理、首字等待、任务中工具返回的时延，都会再加到用户体感上。

![MiniCPM5 三阶段训练](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/minicpm5-training.png)

*图片来源：OpenBMB 模型卡训练流程，2026-12-04。*

## 总分领先，长文本还有硬仗

模型卡用 36 项测试、8 个维度比较几款开放模型，MiniCPM5 得到 64.4。这个结果的看点在于 15B 模型进入了过去常由 26B 到 35B 量级占据的比较区间。总分由 OpenBMB 汇总，维度和权重会影响排序。

| OpenBMB 模型卡对照 | 总参数 | 综合得分 |
| --- | --- | --- |
| MiniCPM5-15B-A2.5B | 15B | 64.4 |
| Qwen3.6-35B-A3B | 35B | 59.9 |
| Gemma 4 26B A4B IT | 26B | 55.1 |

![MiniCPM5 官方能力雷达](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/minicpm5-bench.png)

*图片来源：OpenBMB 模型卡能力雷达图（PNG 转制），2026-12-04。*

总分把不少能力压成了一个数字。把表翻到 LongBench v2 128K，模型在该项仍落后于 Qwen3.6-35B-A3B。支持 524,288 token 的模型上下文，和在长文前后准确关联证据，是两个维度。手机上还多了一个限制，缓存会随上下文增长，理论长度能开放多大取决于本机资源。

奥赛成绩也要分开读。按 OpenBMB 披露，模型获得了 2026 年中国数学奥林匹克决赛的金牌认证，成绩 123/126。国际数学奥林匹克试题上的 32 分是团队自评，超过那一年的 29 分金牌线。模型卡没有把这场评测的运行条件等同于那组手机解码测试。

## 小模型怎么学会把事情做完

团队把模型的训练分成预训练、中训练和后训练。后训练环节先用强化学习培养擅长数学、写代码、任务执行等领域的模型，再把 22 个专门模型的能力蒸馏进同一个发布版本。卡片给出一组智能体基准，强化学习与蒸馏合起来相对监督微调基线平均提高 7.85 分。

![MiniCPM5 后训练的智能体基准变化](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/minicpm5-gains.png)

*图片来源：OpenBMB 模型卡后训练增益，2026-12-04。*

端侧任务真正需要的是，模型知道什么时候应该调用工具，并把参数交给程序。整理本地笔记是一个直观例子。模型可以发出检索请求，把不同文档里提到的同一件事归到一起。工具能拿到哪些文件、能否写回磁盘，取决于宿主应用授予的权限。

这也让端侧和云端有了不同起点。短文本改写、离线资料检索和规则较少的工具调用，适合先找出在本机承担的那一段。动辄几十万 token 或需要频繁调用远程服务的任务，仍然会碰到设备内存、连接和工具的共同约束。

## 想装到自己的机器上，先找对权重

桌面用户可以从 GGUF 进入 llama.cpp，或者在苹果芯片上考察 MLX。要给局域网内多个应用提供服务，模型卡有 vLLM、SGLang 和 GPTQ 的入口。LiteRT-LM 也有预转换权重，模型卡列出的这一路线面向桌面和服务器。iPhone 测速对应的配置以团队披露为准。能打开同一套权重，与能跑出同一组数字，隔着运行时和硬件两个变量。

权重格式也影响升级成本。桌面工程里换一个 GGUF 文件通常比给手机应用更换推理后端简单。想长期把模型嵌进产品，可以先从少量固定任务做起，再考虑把较长的内容切块交给模型，或按任务转到桌面运行。

一个能看见差别的小实验是把同一组笔记和同一个短任务分别交给手机端和桌面端，观察第一次回答的等待，以及第二轮追加上下文后的变化。需要工具时就限定在同一组只读资料，避免把联网延迟混进设备速度。

MiniCPM5 的突破是把 15B 参数规模和可用的手机解码速度放到了同一台设备上，端侧语言模型又多了一档可以认真考虑的选择。

## 来源

- [OpenBMB 官方模型页与部署入口](https://openbmb.cn/en/model/minicpm5-15b)
- [Hugging Face 模型卡、对比图和权重](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)
- [OpenBMB 更新日志](https://openbmb.cn/docs/en/changelog)
