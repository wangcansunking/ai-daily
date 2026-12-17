---
title: "Mistral 5 Nano 单卡装下 950 亿参数？"
date: "2026-12-18"
weekday: "星期五"
slug: "mistral-5-nano-flash-2026-12-18"
category: "big-tech-models"
description: "Mistral 给出单卡配置，Flash 预览单价翻倍，在内部代码和表格测试中的优势相差悬殊。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261218-nano.png"
batch: "morning"
cover_style: "minimal-still-life"
---

# Mistral 5 Nano 单卡装下 950 亿参数？

Mistral 称 Nano 可在单张 Hopper GPU 运行。模型卡列出单张 H100 或 H200（硬件栏标注 FP8），权重精度栏为 MXFP4。本文未做单卡实测。

## 要点速览

- 12 月 17 日，Mistral 5 Nano 和 Flash 开放预览权重。厂商称 Nano 可在单张英伟达 Hopper GPU 上运行，本文未做单卡实测。47.6 GB 不是部署所需显存。
- Mistral 从自家代码库挑出 200 个任务，Flash 首次尝试通过率为 77.2%，Nano 为 68.3%。换到内部电子表格测试，两者只差 1 个百分点。
- 预览期内，Flash 的输入和输出单价都是 Nano 的两倍。
- 两款是预览版，按带商业条件的定制开放权重许可发布；自建前先看 MaaS 与收入门槛及其例外。

## 70 亿参数在忙，另外 880 亿放在哪儿？

Mistral 把新模型起名叫 Nano，很容易让人想起三年前的 Mistral 7B。两个模型都和“70 亿”沾边，可要把它们装进显卡，差别就大了。

Mistral 7B 的名字说的是整个模型的规模。Nano 采用混合专家架构，处理每个 token 时，路由器挑出一部分专家参与计算。换个词，可能就要请另一批专家出场。

所以，机器需要随时能取到那些暂时没派上用场的权重。模型卡给出了比发布会整数更细的数字，Nano 共有 952 亿参数，每个 token 激活 67 亿，约占 7%。

| 发布公告的约数 | Nano | Flash |
|---|---|---|
| 总参数 | 950 亿 | 4220 亿 |
| 每个 token 激活 | 70 亿 | 240 亿 |

按十进制计算，Nano 的 952 亿个参数若每个用 16 位保存，光权重就要 190.4 GB。

47.6 GB 是把全部 952 亿参数按 4 位等宽存储的理想裸权重估算，不含量化元数据、KV 缓存和运行时开销，不能据此判断 48 GB 卡可部署。

## 百万上下文和单卡，能一起用吗？

官方推荐用 Mistral 维护的 vLLM 分支。它带有配套的量化和稀疏注意力算子，启动示例显式指定加载格式，并把最大序列长度设为 1,048,576。这个设置不能证明所有配置都能在该长度下稳定运行或维持并发。

这个上限给读长文档的人留了空间。把一套代码库交给助手查错，前面读过的文件会影响后面的回答。为避免每次都从头计算，推理引擎会把一部分中间结果留在显存里。

再来一位用户，读的是另一套代码，服务就要为第二段对话留空间。同一张卡处理十个短问题和十份长卷宗，能同时接下的请求数可能差很多。

对代码助手来说，等待还有两种。打开仓库、读完文件，用户等的是第一个字。开始出补丁后，用户在等整段代码写完。单报一个每秒生成多少 token，很难讲清前一段等了多久。

## Flash 单价翻倍，写代码和改表格差多少？

Mistral 和英伟达的团队共同完成预训练，后训练由 Mistral 负责。为了知道新模型能不能接手自家工程师的活，团队把已合并的 200 个代码改动还原成任务，并在训练时留出了这些题。

![Mistral 代码库 200 个任务首次通过率](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-mistral.png)

*图片来源：Mistral 官方博客，2026-12-17。*

在这组内部测试里，上一代 Mistral Large 4 首次尝试通过率是 60.5%。Nano 提到 68.3%，Flash 达到 77.2%。两款新模型相差 8.9 个百分点。

这些题有一个好处，工程师已经交过可用的答案，团队可以回头检验模型的改动。局限也很具体，别家公司的代码风格、测试覆盖率和工具权限都可能不同。

![AutomationBench-AA 自动化任务成绩](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-automationbench.png)

*图片来源：Mistral 官方博客，2026-12-17。*

换到 AutomationBench-AA，Nano 和 Flash 分别拿到 70.2% 和 71.4%。差距缩至 1.2 个百分点。

再把任务换成新建、编辑和修复复杂表格与文档。Mistral 的内部测试给 Nano 打了 68.5%，Flash 拿到 69.5%。两者只差 1 个百分点。

![Mistral 内部电子表格测试 Spreadsheet Benchmark](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-spreadsheet.png)

*图片来源：Mistral 官方博客，2026-12-17。*

假设财务团队最常碰到的是跨工作表引用出错，可以把一份改过列名的旧表交给两款模型。除了总数，还要打开公式，看看下一次换掉源数据，汇总页能否跟着变。

如果模型把算好的数字直接填进单元格，今天交出去的报表也许完全正确，下个月还得有人重新算一遍。这样的返工，最容易被一次性的分数漏掉。

## 一万次请求，预览价差 16.5 美元

按每百万 token 计，Nano 预览期普通输入 0.105 美元，输出 0.30 美元。Flash 分别收 0.21 和 0.60 美元。两者命中缓存的输入另有低价。

假设每次读入 1 万个 token，输出 2000 个，全部按普通输入算。一万次就是 1 亿个输入、2000 万个输出。Nano 的费用为 10.5 加 6，合计 16.5 美元，Flash 为 33 美元。

这笔差价只在用量相同的前提下成立。代码助手如果第一次改错了文件，第二轮还要读测试日志、再生成补丁。对团队来说，把重试用量也摊到最终合并的改动上，才知道哪款划算。

若被许可方或任一关联方经营条款定义的 MaaS，或被许可方与关联方在任意连续 12 个月内合计收入超过 10 亿美元，除第 3 条所列例外，须在使用模型或衍生物前另签商业许可。

仅把模型嵌入终端产品特定功能、或仅转发请求给别人托管的模型，不属于这里的 MaaS，但收入门槛仍适用；仅供内部临时测试、评估或跑分且不向第三方开放，以及通过 Mistral 官方产品访问的使用，则不受第 2 条要求限制。

对已经有一张空闲 Hopper 的团队，最值得先跑的是上周那批没能一次合并的补丁，看看 Nano 能替同事省下多少轮返工。

## 来源

- [Mistral 发布公告、评测与预览价](https://mistral.ai/news/mistral-5/)
- [Hugging Face 官方模型卡与运行示例](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
- [Mistral 5 Nano 技术规格](https://docs.mistral.ai/models/mistral-5-nano)
- [Nano 许可第 2–3 条](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)
- [Flash 许可第 2–3 条](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md)
- [TechCrunch 发布报道](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)
- [WIRED 报道](https://www.wired.com/story/mistral-nano-flash-5-ai-models-china/)
- [Hacker News 部署讨论](https://news.ycombinator.com/item?id=50940325)
