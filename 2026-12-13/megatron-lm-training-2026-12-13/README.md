---
title: "Megatron-LM 日榜第7，2张GPU跑训练"
date: "2026-12-13"
weekday: "星期日"
slug: "megatron-lm-training-2026-12-13"
category: "github-trending"
description: "从英伟达双卡样例入门，拆解四种并行策略和流水线里的 GPU 空转。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261213-megatron.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# Megatron-LM 日榜第7，2张GPU跑训练

模型塞不进一张 GPU，工程师可以把一层切成几份，也可以把很多层分给不同 GPU。到了多机训练，这两刀切在什么位置，往往决定显卡是在算，还是在等。

北京时间 12 月 13 日约 09:50 的榜单快照中，NVIDIA Megatron-LM 位列 GitHub Trending Python 日榜第 7，累计 18,715 星，榜单显示当天新增 14 星。想读懂大模型怎么分给一排 GPU，可以从它的双卡样例入手。

## 要点速览

- Megatron-LM 面向生成模型的分布式预训练与后训练，Megatron Core 是其中可复用的训练基础库。
- TP 切层内运算，PP 切模型深度，DP 把不同样本分给模型副本。
- 官方第一跑用两张 GPU 和模拟数据，跑通环境后还有 8 卡 Llama 3 8B 示例。
- 组合并行策略能对付不同瓶颈。日榜只记录当时的热度，具体上榜原因未公开。

## 同样是 4 张卡，可以切出两种分工

英伟达的示意图只画了两层 Transformer，却把四张 GPU 的分工说明白了。两张卡合作算第一层，另外两张合作算第二层。卡组内部是张量并行，卡组之间是流水线并行。

![两层 Transformer 在四张 GPU 上结合张量和流水线并行](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/megatron-lm-training-2026-12-13-mega-split.png)

*图片来源：NVIDIA 技术博客（NVIDIA 两层 Transformer 并行图），2021-04-12。*

| 并行方式 | 切开的对象 | 主要取舍 |
| --- | --- | --- |
| 张量并行 TP | 同一层中的权重或计算 | 层内频繁通信，优先考虑快互联 |
| 流水线并行 PP | 模型的层与阶段 | 阶段之间交接，首尾会有空转 |
| 数据并行 DP | 训练样本批次 | 副本各吃不同样本，再同步梯度 |
| 上下文并行 CP | 输入序列的长度维度 | 分摊长序列激活，注意力仍需跨卡交换 |

如果显存卡在单层的大矩阵，TP 是直接的切法。如果一层能放下、很多层加起来放不下，PP 更贴近问题。序列一拉长就爆显存，则值得单独看 CP。先搞清楚是哪一块挤爆了显存，才知道下一张卡该帮哪一段。

同样四张卡，用更多 TP 还是更多 PP，会改变通信发生的位置。TP 的层内协作通常比 PP 的阶段交接更频繁。多机上一个常见起点是把 TP 放到互联更快的节点内，再结合模型结构考虑跨节点 PP。

这些切法还会改变你排查问题时看的日志。单卡显存峰值揭示哪一组难装下，阶段耗时能让你发现哪里拖慢交接。某个阶段同时负责嵌入层和末端输出时，也要留意它跟其他阶段的负载是否对称。

## 显卡明明有空，为什么还在排队

把一批样本拆成微批后，第一阶段可以处理后面的微批，同时把前一个交给下一阶段。不过刚启动时，尾部还没领到活。最后一批流出去时，前端也会陆续停下来。时间轴上的空白就是流水线气泡。

![GPipe 调度中的前向、反向和流水线空闲区](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/megatron-lm-training-2026-12-13-mega-gpipe.png)

*图片来源：NVIDIA 技术博客（NVIDIA GPipe 调度图），2021-04-12。*

传统 GPipe 示例把一批前向排完再进入反向。1F1B 在预热后交替安排前向与反向，让较早的微批更早完成反向传播，释放其保留的激活。显存也要留给参数、梯度和优化器状态，这部分空间很值钱。

![1F1B 调度在稳态交替执行前向和反向](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/megatron-lm-training-2026-12-13-mega-1f1b.png)

*图片来源：NVIDIA 技术博客（NVIDIA 1F1B 调度图），2021-04-12。*

微批大小和微批数量是两根不同的旋钮。微批太大容易顶到显存。每个全局批次里的微批太少，流水线更难填满。改动调度时，把序列长度和全局批大小写进实验记录，才分得清收益来自排程还是输入变了。

![不同批大小和流水线规模下的每卡吞吐量](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/megatron-lm-training-2026-12-13-mega-throughput.png)

*图片来源：NVIDIA 技术博客（NVIDIA 流水线吞吐量图），2021-04-12。*

英伟达当年的弱扩展实验里，流水线阶段增加时模型也同步加深，每卡计算吞吐下降，批大小为 8 时更明显。这张图适合用来找调参方向。当前硬件、模型和互联都可能改写收益，实际吞吐要用同一口径重新量。

## 双卡第一跑，先把训练循环跑起来

1. 从仓库根目录按 NVIDIA 的安装指南准备 GPU 环境。先让两张 GPU 对当前进程可见，并确认当前版本的依赖与驱动匹配。
2. 用官方模拟数据启动 **torchrun --nproc_per_node=2 examples/run_simple_mcore_train_loop.py**。第一轮用来熟悉进程启动、显存占用和训练日志。
3. 有相应硬件再看官方同样使用模拟数据的 8 卡 Llama 3 8B FP8 示例。换成自己的语料时，文档给出了从含 text 字段的 JSONL 预处理成 .bin 和 .idx 的路径。

第一次调参，可以在同样的模型、序列长度和有效全局批大小下，只调整一个并行维度，记录峰值显存和稳态每步耗时。启动或编译阶段单独记，避免把一次性成本当成长时间的训练速度。

有一台多卡机器、想熟悉分布式训练的人，可以先把双卡模拟实验当作锚点。再跑同样数量的训练步，比较吞吐的波动。若性能时快时慢，同时记录进程分别跑在哪张卡以及是否跨节点，方便回溯。

有一组本地基线后，才值得动到更重的配置。比如继续加长序列，可以先记录峰值显存出现在哪个阶段，再决定要换并行策略还是减少微批大小。否则一口气把 GPU 数量、批次和序列都改了，下次很难复现。

Megatron-LM 适合已经着手训练模型、需要在多卡之间分配计算和显存的团队。只想在个人电脑上聊天、跑推理或做应用原型，部署推理服务会更顺手。训练时关注的重点是正反向计算与参数更新。

先从双卡样例摸清每一段训练在等谁，再决定把下一笔 GPU 预算花在显存、并行策略还是互联上。

## 来源

- [GitHub Trending Python 日榜](https://github.com/trending/python?since=daily)
- [NVIDIA Megatron-LM 仓库](https://github.com/NVIDIA/Megatron-LM)
- [Megatron Core 并行策略指南](https://docs.nvidia.com/megatron-core/developer-guide/latest/user-guide/parallelism-guide.html)
- [Megatron Core 第一次训练](https://docs.nvidia.com/megatron-core/developer-guide/latest/get-started/quickstart.html)
- [NVIDIA 技术博客原文及图表](https://developer.nvidia.com/blog/scaling-language-model-training-to-a-trillion-parameters-using-megatron/)
