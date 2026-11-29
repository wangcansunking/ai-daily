---
title: "谷歌连发 4 款 Gemini，AI 已在给下一代跑实验"
date: "2026-11-30"
weekday: "星期一"
slug: "gemini-4-research-agents"
category: "big-tech-models"
description: "DeepMind 让代理给下一代 Gemini 跑实验，四款 Gemini 的分工与 Neon 在两套工作台的 26.2 个百分点差距。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/11/gemini-4-research-agents.png"
batch: "morning"
cover_style: "magazine-collage"
---

# 谷歌连发 4 款 Gemini，AI 已在给下一代跑实验

下一代 Gemini 还在实验室，上一代已经能帮它跑实验。11 月 29 日，Google DeepMind 负责人 Koray Kavukcuoglu 向《金融时报》谈起最近的能力跃升，把部分功劳归给递归自我改进的进展。同一时期，谷歌已经拿出四款 Gemini 4，把负责复杂研究的模型和日常干活的模型排进了同一条产品线。

## 要点速览

- Kavukcuoglu 在 11 月 19 日的官方播客中说，代理已经能使用部分算力，为下一代 Gemini 执行实验。
- Argon、Carbon、Hydrogen、Neon 先后亮相。Neon 夹在高强度工作和日常快速执行之间，还能协调 Hydrogen 子代理。
- Neon 在 Google 公布的 SWE-sweep 中用 mini-SWE 得 12.8%，放到 Antigravity 得 39.0%。同一模型，两套工作环境，差了 26.2 个百分点。
- 研发提速来自 DeepMind 负责人的归因。实验成功率、节省的训练时间和代理贡献比例仍未公开。

## 实验室里，代理拿到了一部分算力

一个研究想法，从写进笔记到值得上大训练，通常要过几道关。它先得变成能跑的代码，再用规模较小的实验排除明显的坏点子。碰到不稳定的结果，还得重跑，分清究竟是方法没用，还是数据、实现或配置出了问题。

Kavukcuoglu 在 11 月 19 日的 Google DeepMind 播客里，把这条链拆到了实验执行这一环。按他的描述，代理已经能自己使用部分算力，给下一代模型跑实验。并行跑不同方案，意味着研究团队可以更快筛掉走不通的路。

实验跑完还需要能说清结果。一个小规模实验可能多拿两分，换数据、拉大模型或放长训练就失效。把执行交给代理之后，研究团队仍要判断变化来自哪里，以及值不值得为了它多排一轮昂贵的训练。

到 11 月 29 日接受《金融时报》采访时，他把谷歌最近几个月的能力跃升与递归自我改进联系起来。这是负责人对团队进展的解释。播客里描述的实际做法，仍处在代理参与研究循环的阶段，离系统自行闭环迭代还有距离。

![谷歌官方 Gemini 4 系列模型定位图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/gemini-line.png)

*图片来源：Google 官方博客《Introducing Gemini 4 Neon》，2026-11-18。*

## 四款 Gemini 分工，Neon 卡在最忙的一档

Argon 的公开公告强调代码迁移、研究等需要较长推理链的工作。谷歌给 Carbon 的定位是最难、持续最久的项目，Hydrogen 负责快速执行。11 月 18 日登场的 Neon，面向复杂、但需要高频使用的任务，像跨文件重构、带数据的分析和多步骤交付。

| 型号 | 谷歌公布的主要定位 |
| --- | --- |
| Argon | 深度推理、复杂工程与研究 |
| Carbon | 最难的长周期项目 |
| Hydrogen | 快速执行日常任务 |
| Neon | 高频复杂任务，在速度和推理深度间取平衡 |

Neon 的原生上下文上限是 100 万 token。谷歌用第三方的任务评测展示它的位置，Chartography 读图得到 73.5%，AutomationBench 得到 56.3%。对团队有价值的是把表格、报告和图表放在同一轮工作里，减少在工具之间搬运材料。

![Gemini 4 Neon 在企业分析、代理任务等项目的基准数据](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/gemini-bench.png)

*图片来源：Google 官方博客《Introducing Gemini 4 Neon》，2026-11-18。*

## 同一个 Neon，换工作台多拿 26.2 个百分点

在 SWE-sweep 上，谷歌给 Neon 报出两个结果。用 mini-SWE 得 12.8%，用 Antigravity 得 39.0%。同一个模型走两个入口，分数相差约三倍。这一组数字既展示 Neon 的潜力，也提醒团队，跑分会受到工具接口、上下文管理和执行环境的共同影响。

Antigravity 里的分工更直观。Neon 把任务拆开，可以把其中一部分发给多个 Hydrogen 子代理并行执行，再把结果收回来。谷歌展示过用这种方式在 Blender 里搭实验台，也演示过从档案照片重建图灵书房。那些案例展示了工具如何配合，结果来自谷歌挑选的官方演示。

日常写一个小脚本时，分给多个子代理还要花时间交接。迁移大仓库就不同，能把依赖梳理、测试分析和局部改动分开，再用同一套约束汇总。模型越善于掌握全局，这类工作越能从并行中受益。

谷歌已经把 Neon 部署到 Gemini API、AI Studio 和 Antigravity 等入口。聊天窗口里的 Neon 可以消化一批材料；接入开发环境时，它能往下走到调用工具、修改文件和汇总进展。交给它的权限和工具，直接决定它能把任务推进到哪一步。

## 32% 的任务成本差，能省在每天都要做的活上

谷歌披露，Neon 在默认 high 思考档位下，在所用 Artificial Analysis 测试集合的单任务成本比 Carbon 低 32%。用轻一些的模型频繁处理常规任务，再把真正难啃的任务交给更强的一档，是这条产品线直接给团队的选择。

这个比例取决于基准任务和模型设置。一段跨多个系统的迁移，成本还要算工具调用、重试和工程师重新接手的时间。评价一套代理时，最终提交了什么、多久交回来，通常比它每秒打出多少字更贴近实际体验。

![Neon 在 Artificial Analysis Intelligence Index v5.01 的表现与单任务成本图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/gemini-cost.png)

*图片来源：Google 官方博客《Introducing Gemini 4 Neon》，2026-11-18。*

谷歌眼下值得关注的变化，是模型开始同时出现在实验室和工作台里，既给下一代模型跑实验，也能分派手头这一个项目的任务。

## 来源

- [《金融时报》对 DeepMind 负责人的采访](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) · [Techmeme 采访摘要](https://www.techmeme.com/261129/p2)
- [Google DeepMind 官方播客，24:40 起讨论递归自我改进](https://www.youtube.com/watch?v=FORdPIWOH5k&t=1480s)
- [Google 发布 Gemini 4 Neon](https://blog.google/intl/en-in/products/introducing-gemini-4-neon/)
- [Google 发布 Gemini 4 Argon 开发者入口](https://blog.google/innovation-and-ai/technology/developers-tools/build-with-gemini-4-argon/)
