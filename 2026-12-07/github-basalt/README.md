---
title: "Basalt 冲上 GitHub 第 5，模型权重借道 RAM"
date: "2026-12-07"
weekday: "星期一"
slug: "github-basalt"
category: "github-trending"
description: "拆解 Basalt 在 Blackwell 上分层存放 MoE 专家，并给出单卡起步与调参路线。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/github-basalt.png"
batch: "noon"
cover_style: "photorealistic-editorial"
---

# Basalt 冲上 GitHub 第 5，模型权重借道 RAM

一张 Blackwell 显卡装不下全部权重，还能把大模型留在本机吗？Basalt 的做法是把常用的数据放在显存，把部分 MoE 专家放进系统内存，推理时按需取用。12 月 7 日午班截稿时，它排在 GitHub 全语言日榜第 5，页面显示累计 3,446 星、今日新增 304 星。

## 要点速览

- **瞄准 Blackwell**：官方支持的入口包括 NVIDIA Blackwell 桌面显卡和 DGX Spark，安装前先对照计算能力与系统。
- **显存加内存**：MoE 专家可落在主 GPU、第二张卡或系统 RAM，具体取决于模型和配置。
- **一个本地服务**：内置网页界面，服务端提供 OpenAI 和 Anthropic 兼容接口。
- **先从单卡短上下文起步**：模型装得下、回答够快、多人用得顺，是三个不同的目标。

![Basalt 单请求运行面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/basalt-dashboard.webp)

*图片来源：Basalt 官网单请求面板（取图日期），2026-12-07。*

## 一枚 token 为什么只找几位专家

MoE 模型每层可以有许多专家。路由器为当前 token 选出一小部分参与计算，所以「文件里一共有多少参数」和「每个 token 用多少参数」是两回事。没被这枚 token 选中的专家仍需存放，下一枚 token 可能就会用到它们。

Basalt 把这道容量题落实成了几层存储。显存能留住一批专家时，请求可以就近取权重。多卡机器可以拿第二张卡承担一部分专家存储。显存之外还有系统内存这一层，但传输与计算路径的成本会随命中位置变化。

![MoE 层中的专家访问图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/basalt-moe.png)

*图片来源：Basalt 官网 MoE 图解（截图日期），2026-12-07。*

日榜只能告诉我们开发者正在关注这个项目。从设计上看，它的吸引力在于把「显存不够怎么办」变成可调的问题。眼下手里有 Blackwell、又想拿本地模型读代码或长文档的人，可以先从资源分配着手，再考虑要不要加卡。

| 资源 | 开始时怎么分配 | 牵动的体验 |
| --- | --- | --- |
| GPU 显存 | 留给活跃权重、运行缓冲和 KV 缓存 | 首字延迟和持续出字 |
| 系统 RAM | 容纳放不进显存的专家 | 可加载的模型规格 |
| 第二张卡 | 确认可用后再启用 peer 专家层 | 显存余量与跨卡代价 |

## 从单卡跑起来，再动两个旋钮

第一步是查平台。项目文档列出 Linux x86-64、Windows x64 上的 Blackwell（计算能力 12.0），另有 DGX Spark 等 Arm64 入口。发布档案对 Linux 的 glibc 有要求，Ubuntu 22.04 用户应照平台页选择容器或源码构建。

第二步是从 Release 下载对应系统的发行档，再打开模型表选择 Basalt 模型包。预编译包仍需 CUDA 13 运行库和 Python 3.12 以上版本。按平台文档创建虚拟环境，再用 pip 安装项目的 `requirements.txt`。通用下载站上的同名 GGUF 和项目文档列出的包有各自用途。第一次可以用官方的单卡示例，保留模型条目里的 `gpu: "0"`，换成自己的模型文件路径。

把配置保存为 `basalt_config.json`，在解包后的目录运行下列命令。Windows 按发布档案中的可执行文件路径调用。示例服务使用回环地址和 8080 端口，在同一台机器打开即可。

```bash
bin/basalt serve --config basalt_config.json
```

![Basalt 官方演示中的流式请求面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/basalt-chat.png)

*图片来源：Basalt 仓库演示动图（取图日期），2026-12-07。*

第三步用两种输入。先给一个短问题，确认回复能流式输出。再把你日常会用的一份长文档交进去，问同一个可定位的问题，例如「列出配置迁移涉及的文件」。这样既能感知等待时间，也能回到原文判断答案有无漏项。

如果短问题顺畅、长文迟迟不出字，先把上下文预算调到常用文档长度附近。官方低显存示例用 65,536 上下文、`q4_0` KV 和预留显存；把它当作调参起点，具体档位要跟模型包及自己的工作负载走。

## 把首字延迟和出字速度分开看

长文档读完之前，模型在做 prefill。开始回答之后，才进入逐 token 的 decode。两段的瓶颈可能不同。一个能稳定快速出字的配置，读入长代码库时也可能等很久。官方配置页和面板都提供分段信息，可以顺着读入和生成分别定位。

做一次更有用的比较时，固定模型包、提示词和输出长度。冷启动与第二次请求分开记录，再看专家命中与 PCIe 读取比例。缓存可能让第二轮明显轻松，把冷、热结果混成一个平均值会掩盖首次打开大文档时的体感。

还有一笔空间常被忽略：KV 缓存会随着对话推进而增长。准备把模型接给编辑器时，可以用同一段代码追问两轮，观察请求变长后，显存余量和响应节奏是否还适合日常使用。

![Basalt 并行处理四路请求的面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/basalt-parallel.webp)

*图片来源：Basalt 官网并行运行面板（取图日期），2026-12-07。*

有多人共用或后台工具并发时，再发两到四个请求。先看单个请求排了多久，再看总吞吐。官方运行文档描述了请求上限与 KV 池，多会话共享显存预算。工作台里的顺畅感，往往取决于这个配置能否在长短请求交错时稳住等待时间。

选型上，有 Blackwell 和富余 RAM 的用户，可以优先试「一份长文档、两轮追问」这个小场景。硬件还没买的读者，可以先读项目的配置与对比页，重点看硬件拓扑、模型量化和上下文一致时的成绩，给自己的预算留下余量。

Basalt 值得上手的地方，是让一台 Blackwell 工作站能按自己的文档长度和并发需求，逐步找到显存与系统内存的合适分工。

## 来源

- [GitHub 全语言日榜](https://github.com/trending)
- [Basalt 项目与模型包索引](https://github.com/jesdga95/basalt)
- [平台条件](https://github.com/jesdga95/basalt/blob/main/docs/platforms.md)
- [配置示例](https://github.com/jesdga95/basalt/blob/main/docs/configuration/examples.md)
- [运行与监控文档](https://github.com/jesdga95/basalt/blob/main/docs/running.md)
- [项目主页与图解](https://basalt.jgulfo.com/)
