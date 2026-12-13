---
title: "OpenAI连发12篇手稿，挑战扩展黎曼猜想"
date: "2026-12-13"
weekday: "星期日"
slug: "openai-math-lean-2026-12-13"
category: "big-tech-models"
description: "OpenAI公开未具名模型的12篇数学手稿，MIT与滑铁卢大学的研究人员独立复跑扩展黎曼猜想证明。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261213-openai-math.png"
batch: "evening"
cover_style: "photorealistic-editorial"
---

# OpenAI连发12篇手稿，挑战扩展黎曼猜想

北京时间 12 月 13 日凌晨 1 点 28 分，OpenAI 在 GitHub 一口气放出 12 篇数学手稿，声称给出了扩展黎曼猜想、abc 猜想和 Schanuel 猜想的证明。当天清晨，MIT 和滑铁卢大学研究人员的结果页均已更新：同一提交中扩展黎曼猜想相关的两项 Lean 挑战，通过了两边已完成的检查。

## 要点速览

- 12 篇手稿分成三组，覆盖超越数论、丢番图问题和扩展黎曼猜想。
- 作者是 OpenAI 一款未公开、未具名的内部模型。读者可以下载手稿和配套 Lean 文件。
- 扩展黎曼猜想拿到两组独立的机器复核结果；abc 和 Schanuel 相关材料的进度各不相同。
- OpenAI 还公开了把多篇手稿串起来的研究方法：用算术张量几何处理数论问题。

## 凌晨合入的 12 篇手稿，瞄准了什么？

12 篇里，8 篇围绕超越数，3 篇处理丢番图问题，另 1 篇聚焦戴德金 ζ 函数。GitHub 的合并记录给出了时间和版本；外部团队也把各自的结果绑定到同一次提交。

![OpenAI 数学仓库第 8 号合并请求](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/openai-math-github-pr.png)

*图片来源：OpenAI GitHub 仓库第 8 号合并请求界面，2026-12-13。*

| 研究方向 | 手稿数 | 代表性主张 |
| --- | --- | --- |
| 超越数论 | 8 | Schanuel 猜想及奇数 ζ 值的代数独立性 |
| 丢番图问题 | 3 | abc 显式界、Vojta 与强 Bombieri–Lang、Zilber–Pink |
| 扩展黎曼猜想 | 1 | 戴德金 ζ 函数临界带内的零点都落在临界线上 |

黎曼猜想可以想成一道关于「排队」的题。一个复数可以画成平面上的一点。把令黎曼 ζ 函数取零的非平凡点标出来，猜想说它们全都排在实部等于 1/2 的竖线上。看见再多点排齐，也代替不了对全部零点的证明。

扩展版把同一道题问到了每个数域的戴德金 ζ 函数上。有理数域是其中最熟悉的一站，回到这一站就得到经典黎曼猜想。论文里的论证如果站得住，覆盖范围会比经典问题更广。

![NIST 绘制的黎曼 ζ 函数绝对值曲面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/openai-math-zeta-nist.png)

*图片来源：美国 NIST《数字数学函数图书馆》图 25.3.3，2026-12-13 查阅。*

## 192 核服务器跑起了证明

MIT 的 Andrew Sutherland 用一台 192 核服务器运行 Lean。扩展黎曼部分连同从这座仓库引入的依赖有 1,081 个模块、199,784 行，另外还使用了通用数学库 Mathlib。两组公布的挑战都通过了他完成的检查。

![MIT 研究人员发布的扩展黎曼猜想运行结果表](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/openai-math-mit-erh.png)

*图片来源：Andrew Sutherland 的 MIT 扩展黎曼猜想结果页，2026-12-13 查阅。*

滑铁卢大学的 Michael Rubinstein 也公布了独立结果。他的页面记录了编译、比较器和多套证明检查器的结果，其中一次从头重放覆盖了 820,536 条声明，包含 Mathlib。他还把阅读定理陈述单独列出来，标为已人工阅读。

![滑铁卢大学研究人员发布的 Lean 证明运行状态面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/openai-math-waterloo-erh.png)

*图片来源：Michael Rubinstein 的 OpenAI ERH Lean Check 页面，2026-12-13 查阅。*

Lean 内核像个专查推导的编译器，从定义和公理一路检查到指定命题。比较器把解答的陈述与题面逐条对照。手稿的关键构造能否讲清、这套方法能否推广，则留给数学家继续讨论。

## abc 只用加法出题，Schanuel 连上了 e 和 π

abc 猜想从互素正整数的等式 a＋b＝c 出发。把 abc 的不同质因子各乘一次，得到一个量，再用它限制 c 的大小。比如 1＋8＝9，乘积是 72，但不同质因子只剩 2 和 3，它们相乘等于 6。猜想认为，无论选多小的正数 ε，都能找到一个只依赖 ε 的常数，使 c 小于这个常数乘以质因子乘积的 1＋ε 次方。

OpenAI 的 abc 手稿进一步给出了显式界。Sutherland 的页面上，经典 abc、有效版本和一个高维相关挑战通过了全部检查。四项和式的例外情形卡在两个版本的比较器上。Sutherland 报告说，工具发现的差异落在辅助命题的证明项，相关陈述和定义相同。

Schanuel 猜想追问复数和它们的指数值能有多少代数独立性。有了它，就能推出 e 和 π 之间不存在非零有理系数多项式关系。分别知道这两个数都是超越数，仍然无法直接得到这条关于两者的结论。

截至北京时间 06:01，Sutherland 页面上的 9 个挑战逐项显示通过。整套依赖已用 lean4lean 重放成功，Lean 原生内核的整套重放仍在运行。材料有多大？把该组在仓库里用到的依赖算上，约 141 万行 Lean，外加 Mathlib。

## 两条路线撞在同一批题上

12 月 7 日，数学家 Levent Alpöge 已宣布与同事借助 Claude 在本批部分重合问题上得到结果，并公开了 Lean 题面。OpenAI 在更新记录里注明了这段前情，并在仓库说明中把优先权判断交给数学界。

OpenAI 这次强调的是一条从张量几何走进数论的路线。它在 11 月公开的部分工作原本用张量几何研究矩阵乘法等算法的复杂度。这回把方向推向算术张量几何，才有了超越数那一组手稿。接下来，数学家可以追问哪些构造只为这一批题服务，哪些能搬到下一道题上。

论文把一条证明讲成读者能追问的故事，Lean 则把它拆成精确的命题和依赖。这两个版本一起放出来，外部团队可以从同一份提交独立重跑，也能把意见落到某条定义、某个引理或手稿里的具体论证上。对后来想沿这条路做研究的人，这些材料比只公布最终定理更有用。

仓库把手稿定位为原始研究材料，部分结果没有形式化。读者今天已经能追着同一版本看论文、定理声明和两家外部团队的运行记录，这比只看到一句「模型攻克难题」多出了整条推导可以讨论。

**这次真正的新进展，是未公开模型交出了别人能拿去运行的证明，而数学界已经开始沿着代码追问背后的新方法。**

## 来源

- [OpenAI 数学仓库第 8 号合并请求](https://github.com/openai/math/pull/8)
- [OpenAI 数学仓库更新记录](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/history.md#december-12-2026)
- [OpenAI 对手稿及内部模型的说明](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/README.md)
- [Andrew Sutherland 的扩展黎曼猜想结果](https://math.mit.edu/~drew/erh/)
- [Michael Rubinstein 的 Lean 运行记录](https://mrubinst.github.io/openai-erh-lean-check/)
- [Andrew Sutherland 的 abc 猜想结果](https://math.mit.edu/~drew/abc/)
- [Andrew Sutherland 的 Schanuel 猜想结果](https://math.mit.edu/~drew/schanuel/)
- [NIST 的黎曼 ζ 函数图表](https://dlmf.nist.gov/25.3#F3)
