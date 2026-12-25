---
title: "百灵 3.3 Flash 涨 11 分，输出单价涨近半"
date: "2026-12-26"
weekday: "星期六"
slug: "ant-ling-3-3-flash-2026-12-26"
category: "china-ai"
description: "百灵维持 560B 总参数，长文档全要求达标率升至 38%，缓存读取降价 45%。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261226-ling33.png"
batch: "morning"
cover_style: "minimal-still-life"
---

# 百灵 3.3 Flash 涨 11 分，输出单价涨近半

把同一份长报告交给百灵反复追问，换新版可能省钱。让它读完就写一篇长文，在同等输入与输出用量、无缓存的条件下，账单却可能涨三成以上。

蚂蚁百灵 Ling-3.3-flash 保持了上一代的 560B 总参数，改了注意力架构，也改了三项单价。

## 要点速览

- 12 月 24 日已有权重上传记录，25 日团队补齐模型说明，魔搭随后公开推介。商业 API 开通时间未确认。
- AA 两个模型页同版指数 30→41；所引任务数字据模型卡，部分项目采用团队修订的规则和环境，未独立复测。
- 模型支持 1M 上下文，托管平台另有限制。官方部署示例用到 8 张 H200 或 4 张 GB300。文档功能测试未覆盖满窗，亦未给视频实测结果。
- 百灵官网普通输入 2.00→2.20 元／百万词元，每百万词元输出涨至 8.80 元，缓存读取降至 0.22 元。以下费用按标价举例，实际开支随用量变化。

![Ling 百灵与其他模型智能指数对比图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261226-ling33-ling33-intelligence-index.png)

*图片来源：inclusionAI 模型卡，2026-12-25。*

## 先有 53 份权重，再有一张成绩单

北京时间 12 月 24 日 17 时 50 分，Hugging Face 仓库的一次批量提交已经带上了 53 个权重分片。当时点开那个版本的说明文件，只能读到 MIT 许可信息。

直到 25 日 18 时 20 分，inclusionAI 才在模型卡里写明新一代 Flash 能处理哪些输入、跑了哪些测试，以及开发者怎样启动服务。

当天 22 时 42 分，魔搭在 X 上公开介绍了它。

文件树记录了权重版本，却无法证明公众最早何时能下载，也无法确定商业接口开通时间。

旧模型卡里的综合成绩沿用了当时的指数版本。评测机构更新了指数，直接拿两份发布说明相减，就会把计分口径的变化也算进模型进步里。

把两代都放到 Artificial Analysis（AA）智能指数 v5.1.1 下，分数分别是 30 和 41。评测机构的两个模型页面也列出了这组成绩。

## 总参数没涨，72 层里的 9 层换了做法

百灵 3.3 Flash 可以在同一段上下文里接收文字、图像和视频。比如读一份扫描报告，正文写着「见下图」，模型还得把图中的坐标、图例和前面的论述联系起来。

处理这样的长输入，模型得在读到新内容时利用前文。百灵保留了前一代的层数和配比，每组 7 层 KDA 搭配 1 层其他注意力模块，共重复 9 次。

| 架构 | 3.2 Flash | 3.3 Flash |
| --- | --- | --- |
| 主体部分 | 63 层 KDA | 63 层 KDA |
| 其余部分 | 9 层 Gated MLA | 9 层 CSA |

两代都采用混合专家架构。模型每处理一个词元，会把计算分派给部分专家。按官方标称，总参数有 5,600 亿，每个词元激活约 250 亿。

这解释了为什么模型名字里带着 Flash，下载量却依然很大。这个词元没用上的专家，下个词元可能就要用。要把服务跑起来，部署方仍得为整套权重安排存储和加载空间。

至于这 9 层究竟贡献了多少分，公开的两代对照无法单独回答。要分清架构和训练变化各自的作用，还需要保持其他条件相同、只替换模块的对照实验。

## 长文档任务，只有 38% 满足全部要求

据团队模型卡中的比较表，模型在终端环境中完成科学任务的成绩提高了 19.9 个百分点。换成办公自动化，分数也拉开了距离。

| 模型卡列出的测试 | 3.2 Flash | 3.3 Flash |
| --- | --- | --- |
| Terminal-Bench-Science 0.1 | 19.1% | 39.0% |
| AutomationBench-AA | 64.4 | 78.7 |
| GDP.pdf 全要求达标 | 24.8% | 38.0% |

假设你让助手从年报里抽出三年数据，统一币种，保留脚注，再把重述过的数字标出来。它交回的表格可能很工整，却漏了最后一个要求。

按全部要求都得满足的算法，这份表格就过不了关。百灵新版每百项任务约有 38 项全部达标，其余约 62 项任务各有至少一项未达标。究竟有几项要求未达标、补起来费多少工夫，单凭这个比例无法判断。

![Ling 百灵多项任务基准表](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261226-ling33-ling33-benchmarks.png)

*图片来源：inclusionAI 模型卡，2026-12-25。*

据模型卡，在 AA-Omniscience 上，幻觉率从 34.7% 降到 20.8%，下降 13.9 个百分点。准确率从 31.8% 升到 34.0%，增加了 2.2 个百分点。

少给错误答案，并不保证相同比例的问题都能答对。把这项测试的降幅直接用来估计财报摘录会少错几行，也缺少依据。

![Ling 独立评测机构模型分享卡](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261226-ling33-ling33-aa-card.png)

*图片来源：Artificial Analysis。*

Artificial Analysis 独立页面能对照综合成绩。模型卡还收录了团队按修订方案跑出的结果，本文未独立复测。仅 SkillsBench 一项，团队就在 87 道任务里改过 32 道。

其中 19 道调整了评分细则，另 13 道修正了指令、教程或配套材料。Toolathlon 的执行环境也有调整。要跟其他模型比，这些项目得先对齐测试版本。

## 读十遍报告和写一篇报告，谁更省钱？

百灵官网把普通输入、生成输出和读取缓存分开计费。按每百万词元的人民币标价，新版写字贵了 46.7%，读缓存便宜了 45%。

| 每百万词元 | 3.2 Flash | 3.3 Flash |
| --- | --- | --- |
| 常规输入 | 2.00 元 | 2.20 元 |
| 输出 | 6.00 元 | 8.80 元 |
| 缓存读取 | 0.40 元 | 0.22 元 |

先算一次长文生成。假设输入 1 万词元，输出也有 1 万词元，缓存一次都没命中。旧版收 0.08 元，新版收 0.11 元，同样的用量贵了 37.5%。

再把一份 10 万词元的报告读十遍。假设只有第一次算常规输入，后九次同一段内容都命中缓存，十次合计输出 1 万词元，忽略额外提问开销。

旧版三笔费用分别是 0.20、0.36 和 0.06 元，合计 0.62 元。新版算下来是 0.22、0.198 和 0.088 元，共 0.506 元，反而省了约 18%。

两笔都是用量固定的算例。实际使用时，如果每轮都改动报告开头，能复用的内容可能变少。模型多写几轮解释，或者漏了脚注需要重做，也会增加输出量。

## 1M 上下文，在哪儿能用上？

模型卡标称的上下文长度约 100 万（配方标 1,048,576）词元。据第三方平台 DeepInfra，这款 FP4 服务的上下文上限为 262,144 词元。处理几十万词元的资料时，是否得拆文档取决于接入的端点。百灵官网标价不等于自营 API 已开通，第三方服务规格也不能证明这一点。

自行部署则要选硬件和推理配方。SGLang 给出的示例包括 8 张 H200、8 张 B200 或 4 张 GB300。文档中的功能测试没有跑满 1M，多模态部分测了图片，未覆盖视频。

对每天反复读同一批报告的团队，升级前最值得从旧账单里找出的两个数，是有多少输入命中过缓存，以及为补齐遗漏又生成了多少字。

## 来源

- [权重文件树](https://huggingface.co/api/models/inclusionAI/Ling-3.3-flash/tree/037cf3efb220eee7b91369802473d9aff8ed2cf3?expand=false)
- [模型提交时间线](https://huggingface.co/api/models/inclusionAI/Ling-3.3-flash/commits/main)
- [首版模型说明](https://huggingface.co/inclusionAI/Ling-3.3-flash/blob/cd7875178645285ff1b35f5bf8289a4197d890ae/README.md)
- [魔搭推介](https://x.com/ModelScope2022/status/2136472607000289625)
- [新版模型卡及测试说明](https://huggingface.co/inclusionAI/Ling-3.3-flash/blob/dc830a57e4d00d675978946b7a48f33115a6af6c/README.md)
- [前代模型卡](https://huggingface.co/inclusionAI/Ling-3.2-flash)
- [Artificial Analysis 前代](https://artificialanalysis.ai/models/ling-3-2-flash)
- [Artificial Analysis 新版](https://artificialanalysis.ai/models/ling-3-3-flash)
- [百灵人民币价表](https://developer.ant-ling.com/zh-CN/docs/models/price/)
- [DeepInfra 服务规格](https://deepinfra.com/inclusionAI/Ling-3.3-flash)
- [SGLang 部署配方](https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash)
