---
title: "DeepSeek 并行调用工具，终端跑分 39.2→61.1"
date: "2026-12-15"
weekday: "星期二"
slug: "deepseek-flash-1214-2026-12-15"
category: "big-tech-models"
description: "新版 Flash 提升终端和桌面操作能力，昇腾 950DT 与英伟达 GPU 共同参与训练。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261215-deepseek.png"
batch: "morning"
cover_style: "data-visual"
---

# DeepSeek 并行调用工具，终端跑分 39.2→61.1

DeepSeek 刚把 Flash 的一项终端实测成绩从 39.2 拉到 61.1，交卷还更早了。12 月 14 日发布的 V4.1-Flash-1214 能把多项独立工具调用一起发出去，同时把电脑操作推到更长的任务上。更耐人寻味的变化发生在机房，这次英伟达和华为昇腾 950DT 都参与了训练。

## 要点速览

- 新版已上 Web、App 与 API，原有 API 调用方式继续可用，模型权重以 MIT 许可发布。
- DeepSeek 自测的 Terminal-Bench 4.1 从 39.2 到 61.1，官方曲线同时显示端到端用时下降。
- OSWorld 2.1 的官方离线子集有 82 道题，新版在其中得 83.3，旧版 74.9，Claude Opus 5.5 为 87.2。
- 官方中文公告披露英伟达 GPU 与昇腾 950DT 共同参与训练，芯片分工和训练规模仍未披露。

## 在终端里少等几轮

想象让一个编程助手查三条互不相干的失败用例。串行做法下，它读完第一份日志才会去读第二份。并行调用允许它同时发起三个读取，再汇总结果。只要调用之间没有依赖，省下的就是前几次等待，输出的代码甚至可以一样长。

DeepSeek 的公开曲线把整题完成时间放在横轴，把一次尝试的通过率放在纵轴。Terminal-Bench 4.1 的 Max 档，新版接近 1 小时，旧版约 1.45 小时。DeepSWE v1.1 的新版 High 档也移到了左上方，同图里甚至比新版 Max 档略高。跑得更久和得分更高，显然是两件事。

![DeepSWE v1.1 和 Terminal-Bench 4.1 的端到端用时与通过率曲线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-deepseek-time.jpg)

*图片来源：DeepSeek《DeepSeek-V4.1-Flash-1214》评测速率曲线，2026-12-14。*

这里的小时数来自图中读数，指评测任务的端到端用时。工具并行能解释部分改进。模型如何分解任务、何时继续推理、什么时候直接发工具请求，也会改变终点到来的时间。若流程必须等数据库返回才能决定下一步，这段依赖仍会卡在原地。

## 电脑操作冲到 83.3，差距落在不同题上

新版在 DeepSeek 公布的 Terminal-Bench 4.1 表格里逼近 GPT‑6.2 Sol 的 61.5，落后 K3.1 Pro 的 68.2。OSWorld 2.1 的 82 道离线题上，新版超过同口径的 GPT‑6.2 Sol，仍低于 Claude Opus 5.5。换到研究数学，官方私有题集给出的差距明显拉大。

| 官方评测 | Flash 1017 | Flash 1214 |
| --- | --- | --- |
| Terminal-Bench 4.1 | 39.2 | 61.1 |
| OSWorld 2.1 离线子集 | 74.9 | 83.3 |
| THU-ResearchMath | 42.7 | 65.7 |

![DeepSeek 公布的新旧版本与多款头部模型对比表](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-deepseek-benchmark.jpg)

*图片来源：DeepSeek《DeepSeek-V4.1-Flash-1214》模型评测表，2026-12-14。*

新版编程成绩来自 Claude Code 框架，数学成绩来自清华大学的 65 道非公开研究数学题。离线桌面子集也只覆盖指定场景。现实中的办公电脑还会遇到登录、弹窗和网页卡死，一次基准的结果适合拿来筛候选，决定是否批量使用还得看自己的应用。

## Blender 演示背后，框架决定它能动哪台电脑

官方演示里，模型能在 Blender 中逐步操作界面。要让 API 里的模型做同类任务，开发者仍需要提供能传回屏幕、执行鼠标动作的代理框架，并设定权限。先给一份示例文件和一件能撤回的小任务，能更快看出模型对软件界面理解到哪一步。

![新版 Flash 操作 Blender 的官方演示画面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-deepseek-demo.jpg)

*图片来源：DeepSeek《DeepSeek-V4.1-Flash-1214》电脑操作演示，2026-12-14。*

服务默认版本已升级，模型卡还给出百万 token 上下文和 MIT 权重。团队若要横比更新前后的效果，可以固定工具、模型版本和任务输入，再分别记录完成时间与成功率。依赖 API 默认版本的结果会随服务升级变化，下载明确版本的权重则方便重复对照。

## 昇腾出现在训练记录里，也进了考题

公开信息确认两种芯片共同参与这次训练。英伟达卡的型号、两边的配比和各自承担的阶段没有公布。因而最扎实的进展是昇腾进入了这次迭代的训练链路。至于从早期权重到最终模型分别由哪些硬件完成，目前仍缺少细节。

![DeepSeek 对训练基础设施和昇腾算子开发的内部测试](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-deepseek-infra.jpg)

*图片来源：DeepSeek《DeepSeek-V4.1-Flash-1214》内部评测图，2026-12-14。*

模型也被拿来写面向昇腾 950DT 的底层算子。官方内部算子题一次通过率从 50.0% 到 65.3%。图中的 3.57 倍是这项内部评测里相对 1017 版本的几何平均加速指标。它不代表整个训练集群变快了 3.57 倍，也不代表模型现在可以不经人工评审修改训练系统。

这次 Flash 把三件通常分开报道的事放在了一起：更早交卷，更长时间地操作软件，以及在真实训练链路中引入另一家芯片。

## 来源

- [DeepSeek｜12 月 14 日中文发布公告](https://api-docs.deepseek.com/zh-cn/news/news261214/)
- [DeepSeek｜英文发布公告与原始图表](https://api-docs.deepseek.com/news/news261214/)
- [DeepSeek｜Hugging Face 模型卡与 MIT 权重](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
- [南华早报｜英伟达与昇腾共同参与训练](https://www.scmp.com/tech/big-tech/article/3378051/deepseek-reveals-new-ai-model-trained-both-huawei-and-nvidia-chips)
