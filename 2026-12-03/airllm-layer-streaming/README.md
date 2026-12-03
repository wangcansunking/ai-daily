---
title: "AirLLM 日增 77 星，作者实测 3.72GB 显存跑 Kimi K3"
date: "2026-12-03"
weekday: "星期四"
slug: "airllm-layer-streaming"
category: "github-trending"
description: "AirLLM 把模型权重拆成小块搬进 GPU。先用短提示跑通，再算显存、磁盘和等待时间。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/air-cover.png"
batch: "noon"
cover_style: "conceptual-3d"
repos: ["lyogavin/airllm"]
---

# AirLLM 日增 77 星，作者实测 3.72GB 显存跑 Kimi K3

一张显卡只留出不到 4GB 显存，能跑多大的模型？AirLLM 维护者在 RTX 6000 Ada 上跑了 2.8 万亿参数的 Kimi K3，记录到 3.72GB 显存占用。12 月 3 日午班抓取时，AirLLM 登上 GitHub Trending Jupyter Notebook 日榜第 5，累计 43,832 星，榜单显示今日新增 77 星。

## 要点速览

- AirLLM 分批把模型权重送进 GPU，算完一部分再接着搬下一部分。
- 3.72GB 来自维护者的一套 Kimi K3 环境，显卡型号、权重格式和分层策略都影响结果。
- 初次下载和拆分权重要占用磁盘，生成越长，反复搬运的时间越明显。
- 先用仓库的 7B 示例跑一条短提示，再决定要不要试更大的模型。

![AirLLM 仓库的累计星标曲线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/airllm-star-history.png)

*图片来源：AirLLM 官方 README 星标曲线，2026-12-03 查阅。*

## 显卡一次只接手模型的一小段

常见的推理部署会尽量把权重常驻显存。AirLLM 换了个做法，先把原始权重拆成可单独读取的分片。GPU 算完当前层，就能释放那部分权重，再把下一个分片拿进来。每生成一个新 token，模型还要再走一轮。

Kimi K3 还用到稀疏专家模型的特点。路由器为一次计算挑选部分专家，维护者又为这个模型实现了按专家流式加载，分批把当前计算选中的专家带进显存。整套权重仍要放在机器可读取的位置，主机内存、磁盘和数据通路都要留出余量。

| 仓库记录 | 显存 | 硬件或条件 |
| --- | ---: | --- |
| Kimi K3 2.8T | 3.72GB | RTX 6000 Ada，按专家流式加载 |
| Qwen3.8-Flash-Next 125B | 5.95GB | RTX 4090，主机端映射嵌入表 |
| Qwen3.8-27B | 3.33GB | RTX 3090，要求 Transformers 5.8+ |

拿 Qwen3.8-Flash-Next 那组记录来说，仓库还写了约 360GB 的检查点磁盘需求。一个模型出现在「6GB 显存」这一栏，下载量和磁盘账单照样可以很大。维护者用 RTX 6000 Ada 得到的 3.72GB，也不能直接当成消费级 4GB 卡的兼容承诺。

![AirLLM 仓库保留的 CUDA 显存不足报错](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/airllm-oom.png)

*图片来源：AirLLM 官方仓库 assets 中的 CUDA 报错截图，2026-12-03 查阅。*

## 第一条回复只生成 16 个 token

在已装好兼容 PyTorch 的 NVIDIA 环境里，新建 Python 虚拟环境，再运行 `python -m pip install airllm`。第一次挑仓库对话示例里的 `Qwen/Qwen2.5-7B-Instruct`。如果手边已有下载好的兼容权重，可以把模型参数换成本地目录。

1. 用 `AutoModel.from_pretrained` 加载模型。给缓存盘留出下载与拆分空间。仓库提供 `layer_shards_saving_path`，可以把分片放到空闲的 SSD。
2. 给模型一条固定的短消息，用 `model.tokenizer.apply_chat_template` 套用对话模板，把输入张量移到模型设备。先把 `max_new_tokens` 设成 16，再慢慢拉长。
3. 保存首次准备时间，再用同一条输入跑第二次，记录首字等待、总耗时和峰值显存。用仓库示例里的 `TextStreamer`，回复开头出来时就能看见输出。

第一次下载、分片和生成挤在一起，终端只给出一个总耗时，你很难分辨下一轮该换磁盘、缩提示词，还是先缩模型。用相同输入再跑一次，可以把准备工作和日常请求的等待分开。正式用途如果会收长文本，再加一条实际长度的输入，观察显存与首字延迟是否跟着抬头。

## 显存降下来了，速度还要算一次

生成每个新 token 都要过一遍模型的层。即使系统缓存能帮忙，权重搬运和 GPU 计算仍然要协调。长文生成会把这项成本重复很多次。高频聊天、多人并发或交互式补全，最容易让你感受到这一段等待。

仓库的块量化示例中，未压缩、8 位和 4 位三种配置的用时分别是 449、237、157 秒。那是项目展示的一组结果。换模型、磁盘或输入长度，比例都可能改变。试压缩时，用同一条提示留存生成内容，才能把速度和结果质量放在一起比较。

![AirLLM 官方示例对比三种压缩配置的推理用时](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/airllm-airllm2-time.png)

*图片来源：AirLLM 官方 README 块量化用时图，2026-12-03 查阅。*

比配置时可以再记两项：缓存盘实际增长了多少、显卡跑完一条之后多久能接第二条。前者决定能同时常备几套权重，后者决定实验能否做成日常工作。主模型固定后，只换输出长度或分片所在磁盘，每轮改一个条件，差异更容易解释。

最适合先试的是偶尔才需要的大模型结果。例如让大模型和常驻显存的小模型各写一条相同格式的回复，比较谁更容易遵守约束。又或者把一批允许慢慢生成的离线任务交给它，看看输出差异值不值得等待。跑个极大的模型截图容易四处转发，选出一个每天愿意用的配置才需要这些记录。

AirLLM 把本地推理的选择从「这张卡装得下多大」推到了「我肯用多少磁盘和等待时间，换一次大模型输出」。

## 🔗 引用链接

- [GitHub Trending Jupyter Notebook 日榜](https://github.com/trending/jupyter-notebook?since=daily)
- [AirLLM 官方仓库与上手文档](https://github.com/lyogavin/airllm)
- [AirLLM 仓库 CUDA 报错原图](https://raw.githubusercontent.com/lyogavin/airllm/94396687508b09af5696556755e21e89b55b5035/assets/oom.png)
- [AirLLM 发布记录](https://github.com/lyogavin/airllm/releases)
