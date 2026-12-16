---
title: "OpenAI称证明比尔猜想，17.6万行Lean过关"
date: "2026-12-16"
weekday: "星期三"
slug: "openai-beal-conjecture-2026-12-16"
category: "big-tech-models"
description: "MIT 数学家完成两项形式化检查，论文采用另一条证明路线，仍待同行评审。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261216-eve-beal.png"
batch: "evening"
cover_style: "minimalist-still-life"
---

# OpenAI称证明比尔猜想，17.6万行Lean过关

两个正整数分别乘方，相加正好等于第三个正整数的乘方。假如三个指数都至少是三，有没有一个素数一定能整除这三个底数？

这道悬赏 100 万美元的数学题，OpenAI 说它的内部模型做出来了。

## 要点速览

- OpenAI 在落款 12 月 14 日的预印本里称证明了比尔猜想，费马大定理也有了一条新的证明路径。
- 截至 12 月 15 日，麻省理工学院数学家 Andrew Sutherland 已完成检查。两道题涉及的 925 个模块、176,218 行 Lean 代码，全部通过。
- OpenAI 另有一份说明，明确说计算机读的证明与论文里的证明走了不同的路。论文仍待同行评审。

## 八加八等于十六，为什么不算反例

先算一笔小学生也会的加法，8 加 8 等于 16。把它写成乘方，就成了 2³ + 2³ = 2⁴。三个指数都不小于三，这个等式完全符合比尔猜想的条件。

而三个底数都是二，当然也就都能被素数二整除。要打破这个猜想，你得找出另一组等式，让三个底数连一个共同的素因子也没有。

![OpenAI 比尔猜想的论文摘要与形式化入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-eve-openai-alpha.png)

*图片来源：alphaXiv，2026-12-15。*

用数学家的写法，等式是 x^i + y^j = z^k。

六个字母都取正整数，三个指数 i、j、k 至少是三，彼此可以不同。猜想断言，只要等式成立，三个底数就一定有共同的素因子。

“至少是三”几个字不能丢。熟悉的勾股数组 3、4、5 就能说明原因。三的平方加四的平方等于五的平方，这三个底数没有共同的素因子，指数却都只有二。

如果改用电脑搜索，找到一个合格的反例就能结束比赛。反过来，哪怕把搜索上限从三位数推到十位数，始终一无所获，也回答不了更大的数里会不会藏着一个例外。

OpenAI 给出的答案写在《比尔猜想与三阶素数》的定理 1.1 里。

论文英文标题是 Beal’s conjecture and primes of order three，作者栏署名 OpenAI。

![OpenAI 定理 1.1 与计算材料入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-eve-openai-math.png)

*图片来源：openai/math 预印本页，2026-12-14。*

仓库首页交代了来历。原有数学测试逐渐分不出模型水平后，团队把更多公开的研究难题放进评测。这批数学手稿和证明材料来自一个没有公布名字的内部模型。

OpenAI 自己把手稿称为原始研究数据。如今读者能同时拿到论文排版用的源文件、复现有限范围搜索的计算材料，以及另一套能交给证明助手 Lean 检查的文件。

## 费马大定理，怎么只多写了一个短模块

费马大定理说，当指数相同且大于二时，三个正整数不可能满足那个加法等式。看上去，它比“有公共素因子”还多走了一步。既然三个数都有公因子，为什么连一个解都留不下来？

假设真有一组解，三个底数都是某个素数的倍数。把三个底数同时除以这个素数。因为指数相同，等式的每一项都缩小了相同的倍数，等号依旧成立。

这样除下去，正整数越来越小，总有一步得停。那时等式还在，三个底数却已经没有共同的素因子了。这就和比尔猜想的结论撞上了。

再回头算开头的八加八。把三个底数都从二除到一，左边成了一加一，右边却只有一。指数一换，各项缩小的倍数就不同，刚才的推理也就走不通了。

这解释了 Sutherland 页面上两行绿色结果之间的关系。

Lean 的数学库已经备好了把问题化到互素情形的工具，证明费马大定理只需在比尔猜想的基础上再接一个很短的模块。

![Lean 两项挑战的通过结果和检查范围](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-eve-lean-mit.png)

*图片来源：MIT 数学系，2026-12-15。*

## 第一次跑，机器把内存耗光了

这轮独立检查用了一台配有 192 个处理器核心的云服务器。

Sutherland 用 Claude Code 协助运行检查，把执行证明代码的步骤放进断网的沙箱，记录了所用版本和每一步的日志。

最初几项导出检查一起跑，机器耗尽了内存。证明里有一批规模很大的有限计算，需要交给内核执行。Sutherland 随后把导出检查从头再跑一遍，这次排好队，一个跑完再开下一个。

| 检查步骤 | 结果 | 用时 |
| --- | --- | --- |
| 沙箱构建 | 零错误 | 194 秒 |
| Lean v4.34.1 内核重放 | 925 个模块全部通过 | 224 秒 |
| lean4lean 重放 | 925 个模块全部通过 | 302 秒 |

![Lean 沙箱构建与两轮重放的运行记录](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-eve-lean-kernel.png)

*图片来源：MIT 数学系，2026-12-15。*

这里的十七万多行，算上了解题文件从同一仓库里引入的其他模块。两道题共用的部分只算一次，现成的数学库 Mathlib 另计。

重放有点像拿到一份解题过程，把每一步推导重新交给程序判断。表里的时间只对应各自那一步，不能据此算出模型用了几分钟想出证明。

还有一个常让读者起疑的英文单词。点开题目文件，比尔猜想的末尾居然写着 sorry。在 Lean 里，这个词允许作者把一段证明先空着。

这里空着的是出题人留给答题者的位置。真正的解答放在另外的文件里。检查程序把题目和解答分开读，再比对解答交出的结论能否满足原题要求。

检查还往前追了一步。假如有人偷偷把要证的结论写进基础数学库，后面的推导就有可能一路畅通。为排除这种情况，团队另取了一份干净的数学库，把题目单独编译一遍。

他们还比对了证明所用的数学库及其依赖，八个软件包目录的内容逐字节相同。两条定理最终依赖的公理也都列了出来，读者能从页面点进日志查到原始输出。

双方连调用的检查工具也有差别。

OpenAI 配置文件里关掉了名叫 nanoda 的检查器，Sutherland 还是把它打开跑了一遍，两项都通过了。

## 同一道题，有两份证明

页面最上方写着“All checks have finished.” 紧挨着结果，Sutherland 也提醒读者，程序检查的是 OpenAI 题目文件里的陈述。

它们是否准确表达了论文的主张，得另行判断。

以题目里最关键的条件为例。形式化文件把“有公共素因子”写成“三个底数的最大公约数大于一”。任何大于一的整数都至少有一个素因子，两种说法可以互相推出。

Sutherland 还把比尔猜想的陈述和用到的定义，与谷歌 DeepMind 维护的公开猜想库作了文本比对，内容相同。双方比的是源文本，没有把两套代码放在一起编译。

![OpenAI 两条证明路径和题目文件链接](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-eve-openai-scope.png)

*图片来源：openai/math 形式化文档，2026-12-15。*

即使题目对得上，也不能据此给论文每一页打勾。OpenAI 在第 385 组研究的范围说明中写明，Lean 证明和预印本的证明不同。

想沿着论文里的推导往下用，数学家仍要读那条路线本身。

至于奖金，出资人安德鲁·比尔把这笔钱交给美国数学会管理。按学会公布的规则，证明要以评奖委员会认可的形式发表，发表后至少等两年，还要得到数学界广泛接受。

所以，12 月 15 日那两行绿色的“通过”，给数学家留下了一份可以下载重跑的证明，百万美元奖金还得等。

论文本身尚未经过同行评审，Lean 核验通过不等于论文里的证明已被数学界确认。

## 来源

- [OpenAI 论文与计算材料](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/README.md)
- [alphaXiv 论文摘要](https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three)
- [OpenAI 数学研究仓库](https://github.com/openai/math)
- [Andrew Sutherland 的检查结果和运行日志](https://math.mit.edu/~drew/beal/)
- [OpenAI 第 385 组形式化范围说明](https://github.com/openai/math/blob/main/lean/docs/385.md)
- [比尔银行介绍奖金与管理机构](https://www.bealbankusa.com/who-we-are/our-founder/the-beal-conjecture/)
- [美国数学会比尔奖规则，第 95 页](https://www.ams.org/about-us/governance/council-meetings/council-minutes0114.pdf#page=95)
