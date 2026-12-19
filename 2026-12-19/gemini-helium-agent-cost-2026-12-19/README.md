---
title: "Gemini Helium 单价不变，Google 内测估算中档编程成本低两三成"
date: "2026-12-19"
weekday: "星期六"
slug: "gemini-helium-agent-cost-2026-12-19"
category: "big-tech-models"
description: "Google 内部编程测试显示，中等思考档每轮估算成本低 20% 至 30%，提速上限来自另一档。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261219-helium.png"
batch: "morning"
cover_style: "concept-3d"
---

# Gemini Helium 单价不变，Google 内测估算中档编程成本低两三成

Google 让 25 个 Gemini Helium 同时进入一款 3D 网页游戏找漏洞。收齐报告后，负责带队的 Gemini Neon 修了 4 个问题，又在浏览器里把每个修复都跑了一遍。

新模型和上一代 Hydrogen 单价相同，同时派出这么多助手，钱能省在哪儿？

## 要点速览

- Gemini Helium 每百万输入 token 收 1.50 美元，输出收 7.50 美元。输入、思考和输出合计可用 1,048,576 个 token。
- Google 称默认思考档追平 Hydrogen 的最高智能分，输出 token 少逾 40%。
- Google 内部编程对照中，中等思考档每轮估算成本低 20% 至 30%，xhigh 档完成一轮的速度最高为原来的 2 倍。两项来自不同设置，实际收益随任务变化。文中账单为假设算例，非实测。
- GitHub Copilot 分批接入，仍按 premium requests 计费的年度套餐不含该模型。

## 输出单价是输入的 5 倍

北京时间 12 月 19 日零点，Google 发布 Gemini Helium。它瞄准的是一天要反复做很多次的工作，比如查找文件、修一个报错，或者替主模型试跑一条操作路径。

写代码时，模型读进来的文件和指令按输入计费，生成的内容按输出计费。输出单价是输入的 5 倍，节省同样数量的 token，省在输出端更值钱。

拿一轮调用举例，假设每轮读入 10 万个 token，生成 2 万个计费输出 token。按公告基础价格，两边各花 0.15 美元，加起来 0.30 美元。

把输入保持不变，输出减四成，剩下 1.2 万个 token，输出费就降到 0.09 美元。总价从 0.30 降到 0.24 美元，降幅只有两成。

| 每轮用量假设 | 原用量 | 输出减四成 |
| --- | --- | --- |
| 输入费 | 0.15 美元 | 0.15 美元 |
| 输出费 | 0.15 美元 | 0.09 美元 |
| 1 万轮合计 | 3000 美元 | 2400 美元 |

这个例子没有计入缓存折扣、工具费或重试，和 Google 的内部测试互相独立。如果每轮都要读很长的文件，最后只回几个字，输出再短一些，对总价也影响有限。

## 同样拿 50 分，输出 token 少了四成多

Google 给了两组容易混淆的成绩。默认思考档的 Helium 追平了 Hydrogen 的最高智能分，同时少用了超过 40% 的输出 token。

把思考强度调到 xhigh，成绩还会提高。在 Artificial Analysis 智能指数 v5.1 上，Helium 拿到 55 分，Hydrogen 的最高分为 50 分。55 分对应的是新模型多花力气推理时的表现。

![Gemini Helium 和 Hydrogen 的多项测试成绩](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-helium.png)

*图片来源：Google 官方博客，2026-12-18。*

公司在内部编程任务中估算，中等思考档每轮少花 20% 至 30%。调到 xhigh，完成一个编程轮次的速度最高为原来的 2 倍。

这两行数字不能拼成“花七折的钱，两倍速交付”。工程师等一份改动提交，还要等工具执行、测试跑完。模型快了一倍，测试服务器照样可能要排队。

## 重复读文件，费用也跟着涨

假设要修购物车里的折扣错误。助手先找到计算金额的函数，看完测试又把同一个文件从头读了一遍。接着它顺手重排了旁边几段代码，开发者只好撤回改动，重新交代范围。

第二次读取会把内容再次带进模型的上下文。撤回后重做，还会再产生一轮输入和输出。光看最后交上来的几行补丁，看不出有多少次返工。

Google 在内部实际编程测试中记录到，和 Hydrogen 相比，Helium 重复读取文件的次数减少 54%，开发者取消或回退改动的频率降低 40%。这是两项行为统计，不能直接折成账单上的折扣。

公开的 SWE-sweep 测试要求模型在整个代码仓库中寻找并修复问题。下图把每个任务的花费放在横轴上，纵轴标成绩，同一个模型的几个点对应不同思考档。

![SWE-sweep 仓库修复任务的得分与成本](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-swe.png)

*图片来源：Google 官方博客，2026-12-18。*

在 xhigh 档，用 mini-SWE 工具框架，Helium 得分 9.1%，Hydrogen 为 5.3%。换成能调度并行助手的 Antigravity CLI，两者分别拿到 18.9% 和 13.5%。

只盯着 18.9% 和 5.3%，很容易把工具框架带来的差别也算到模型头上。用同一套 mini-SWE 工具，两者相差 3.8 个百分点。

## 派 25 个助手，能省下多少等待？

游戏演示里，主模型可以把不同的试玩任务一次发出去。只要几个助手互不依赖，它们就能同时操作。主模型等最慢的那份报告回来，再汇总哪些问题值得修。

并行有可能缩短等待时间。假如 25 个助手都先读一遍相同的项目说明，那份说明就会出现在 25 次调用里。Google 展示了修复过程，没有给出这个游戏用单个助手完成同样工作的对照账单。

另一张图记录的是需要多步调用工具的 Agents’ Last Exam v1.1。在 Google 公布的 ALE Claw 框架下，Helium xhigh 得分 74.3%，Hydrogen 对照为 67.3%。图中往右走代表每个任务花费增加，得分未必跟着等幅上升。

![Agents’ Last Exam 多步工具调用测试中各档位的得分和费用](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-agents.png)

*图片来源：Google 官方博客，2026-12-18。*

对于要读很多资料的任务，还有一个容易忽略的限制。Google Cloud 文档把上下文上限写成 1,048,576 个 token，输入、思考和输出合用这一个窗口。

如果已经送入 90 万个 token 的资料，按总窗口相减，只剩 148,576 个位置供思考和输出共用。单段输出另有 65,536 个 token 的限制，更长的生成要用长解码功能。

## 在 Copilot 里能选到吗？

Google 正通过 Gemini API、AI Studio 和 Antigravity 等入口推出 Helium。想在原有项目里尝试，可以挑一批已经修过的故障，让两个模型从当时的同一份代码出发，用相同测试判断修复是否有效。

每轮便宜也可能经不起多试一次。沿用前面的假设，一次完成花 0.30 美元，便宜的模型如果跑两轮才成功，就要 0.48 美元。把失败重试也记进去，才知道修好一个问题平均花了多少。

GitHub 的上线公告列出了按量计费的 Copilot Pro、Pro+、Max、Business 和 Enterprise 套餐，按提供方目录价收费，分批开放。仍用 premium requests 的年订阅用户暂时选不到它。

重复读取文件的次数减少 54%、取消或回退改动的频率降低 40%，都是 Google 内部编程测试的记录。换成自己的项目，编程能否提速、并行能否缩短等待、账单能否降低，还得看实际任务。

## 来源

- [Google 发布公告与评测图](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Google Cloud 上下文和长解码规格](https://docs.cloud.google.com/gemini/platform/models/gemini/helium)
- [DeepMind 模型卡](https://deepmind.google/models/model-cards/gemini-helium/)
- [GitHub Copilot 开放范围](https://github.blog/changelog/2026-12-18-gemini-helium-in-github-copilot/)
- [9to5Google 发布报道](https://9to5google.com/2026/12/18/gemini-helium/)
