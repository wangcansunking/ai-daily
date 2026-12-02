---
title: "Step 5 DeepSWE 74.8%，少45%输出"
date: "2026-12-03"
weekday: "星期四"
slug: "step-5-agent-efficiency"
category: "big-tech-models"
description: "阶跃星辰发布 Step 5，同配置 DeepSWE 升至 74.8%，办公室成品盲评也占优。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/step-5-agent-efficiency.png"
batch: "morning"
cover_style: "editorial-still-life"
---

# Step 5 DeepSWE 74.8%，少45%输出

一个编程智能体能把题做对，还可能在仓库里兜好几圈，反复翻文件、重写补丁。阶跃星辰这次升级旗舰 Step 5，把「少兜圈子」也变成了发布会上能摊开的数字。DeepSWE 成绩从 62.0% 升到 74.8%，每题输出 token 同时少了 45%。

## 要点速览

- Step 5 已通过阶跃星辰 API 提供，Artificial Analysis 综合指数从 29 升到 40。
- 同一套 mini-swe-agent 配置下，DeepSWE 增加 12.8 个百分点，Terminal-Bench 4.1 的成功率从 33.8% 到 44.4%。
- 办公盲评中，103 道任务的成品对比有 68% 偏向 Step 5，另有 25.2% 打平。

## 先看一张图，得分上去，输出下来

阶跃星辰公布的 Artificial Analysis 数据显示，Step 5 平均每题输出 token 比预览版少 53%，加权平均 API 任务成本低 36%。两个百分比差了 17 个百分点，也提醒人别把输出量直接当成账单：输入、缓存和不同任务的调用过程都可能改变两者的关系。

![Artificial Analysis 指数与每题输出量对照图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/step-index.jpg)

*图片来源：阶跃星辰 Step 5 发布页，2026-12-01。*

尤其是代码任务，模型每多走一轮，都可能再读一次文件、再等一轮测试。减少生成量能挤掉其中一部分时间。碰上测试套件启动慢，或等远端服务返回，一轮省下的生成时间会被外部等待稀释。真正决定手感的，是整趟任务需要来回多少次。

## DeepSWE 增加 12.8 个百分点，前提是同一个外壳

| 编程评测 | Step 5 Preview → Step 5 | 每题输出变化 |
|---|---:|---:|
| Terminal-Bench 4.1 | 33.8% → 44.4% | −63% |
| FrontierCode-AA 2.0 | 11.6% → 25.1% | −44% |
| DeepSWE | 62.0% → 74.8% | −45% |

预览版曾被公布过一个 67.7% 的 DeepSWE 成绩，那次用的是 swe-agent。这次公布的 62.0% 来自 mini-swe-agent，正式版的 74.8% 也用同一套工具外壳。代码模型拿到多少上下文、如何调用终端、何时结束，都受外壳影响，拿同一配置作纵向对比才有意义。

阶跃星辰还报告，在 12 套编码智能体外壳上，平均通过率从 59.8% 升到 69.2%，其中包括 Claude Code、Codex 和 OpenCode。这是厂商给出的整体对比。迁移到实际仓库时，工具权限、依赖环境和既有代码习惯，仍会影响一次提交到底省下多少人工。

这次团队还把补丁质量纳入自己的工程评估，关注改动是否干净、够小，以及是否符合仓库原有的架构。这个方向很贴近日常：两个补丁都让测试变绿，其中一个顺手重写半个模块，维护成本仍然完全不同。

具体到 Terminal-Bench 4.1，阶跃星辰报告平均每题 API 开销从 8.69 美元降到 5.30 美元，降幅约 39%。这是基准任务上的平均数。一个只改一处配置的小任务，与一个要运行构建、读日志、修复几轮的大任务，费用分布会很不同。

还有一个有意思的反差。FrontierCode-AA 上的 25.1% 已是预览版两倍多，绝对分数仍只有约四分之一。进步很大，棘手的代码任务依然棘手。模型更值得交给它的是重复出现、反馈明确的工作，陌生代码库里的关键改动仍需要工程判断。

## 同一份办公室任务，谁的成品更能直接用？

阶跃星辰给两版模型同样的素材，做过面向公众的街道改造演示，也做过柴油采购数据表。评委比较的是匿名成品，103 道办公室任务中，68% 偏向 Step 5，25.2% 打平。另一套 Office Core 内部评分也从 55.9 升到 65.8。

![DeskWork Arena 办公成品盲评](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/step-deskwork.jpg)

*图片来源：阶跃星辰 Step 5 发布页，2026-12-01。*

同一个数据表，公式能继续计算、单位一致、决策人打开就知道差异在哪，比首屏是否漂亮更能说明模型替团队做了多少活。盲评给成品质量一个更直观的侧面，得分仍依赖这批任务和评审偏好。换成企业常用模板、密集脚注或长周期财务表，结果可能不同。

## 科学终端题涨到 22.9%，离稳定交付还有距离

在 Terminal-Bench-Science 0.1 上，Step 5 的一次尝试通过率由 2.4% 升到 22.9%，每题输出 token 少 59%。接近十倍的相对提升很亮眼，但 22.9% 更能描述绝对表现：在这套题上，一次尝试仍会漏掉超过四分之三的任务。

![Terminal-Bench-Science 成功率与输出量](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/step-science.jpg)

*图片来源：阶跃星辰 Step 5 发布页，2026-12-01。*

发布页还展示了把一篇数论论文的七个主要结果写进 Lean 的案例，产出约 3.1 万行形式化代码。它与办公室任务的差异很大：格式和排版可以凭成品判断，形式化证明能交给证明助手处理，原论文结果有没有被完整表达仍要由研究者确认。

![阶跃星辰公开展示的 Lean 形式化工作](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/step-lean.jpg)

*图片来源：阶跃星辰 Step 5 发布页，2026-12-01。*

对准备接入 Step 5 的团队，最直观的起点是挑一项真实且边界明晰的工作，比如改一个有回归测试的接口，或做一份有原始数据的对账表。固定素材和外壳，把两版输出留在手边，补丁大小、成品可编辑程度和中途来回次数通常一眼就能看出差别。

Step 5 这次交出的最实际的升级，是把更多能交付的结果装进更少的生成量里。

## 来源

- [阶跃星辰 Step 5 发布页、基准说明与 API 入口](https://www.stepfun.com/step-5/)
- [阶跃星辰 Step 5 Preview 发布页](https://www.stepfun.com/step-5-preview/)
