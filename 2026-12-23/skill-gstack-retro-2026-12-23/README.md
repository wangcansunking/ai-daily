---
title: "/retro 算出两种修复占比，20% 还是 26%？"
date: "2026-12-23"
weekday: "星期三"
slug: "skill-gstack-retro-2026-12-23"
category: "skill-daily"
description: "Garry Tan 的工程复盘工具能读普通英文提交，还会把多次跟进合并成一组返工线索。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261223-retro.png"
batch: "evening"
cover_style: "data-viz"
---

# /retro 算出两种修复占比，20% 还是 26%？

一周有多少提交在修 bug？Garry Tan 的 gstack 给同一批提交算出了两个修复占比，20% 和 26%。在同一份报告里，还能看到一个比这两个百分数更值得追问的数字，35 条提交没能归类。

## 要点速览

- 北京时间 2026 年 12 月 23 日 07:28，gstack 正式发布 v1.113.3.0，发布说明列出 `/retro` 的 #5720 功能更新与 #5727 兼容修补。已有的工程复盘 Skill `/retro` 现在也能从普通英文提交说明里辨认修复。
- 上游 7 天样例共 161 条提交，识别出 33 条修复。分母换成能分类的 126 条，修复占比就高了约 6 个百分点。
- 同一个文件连改几次，可能只为解决一个问题。脚本会合并相关记录，证据太少时放弃排名。
- 本文未做本机安装与实测，依据上游仓库原文、PR 与发版说明拆解。

## 漏掉的修复藏在提交标题里

假设同事修好了导出空文件时的崩溃，提交标题写的是 “Fix crash on empty export”。另一位同事习惯在标题前加 `fix:`。两人都在修错，按前缀统计却可能只算进后者。

Garry Tan 在 PR #5720 里记下了这种偏差。有些仓库一直用普通英文写提交说明，过去跑出来的修复占比竟然是 0%。周会上用它解释团队为什么没空做新功能，显然说不通。

![GitHub 上的 retro 目录和模板文件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261223-retro-github-skill-dir.png)

*图片来源：garrytan/gstack 仓库，2026-12-17。*

去 GitHub 找这次更新，很容易翻错地方。`retro/` 目录里装着指令、模板和报告格式，决定助手按什么顺序取数、到哪里找证据、最后怎么讲给人听。

这次变动落在目录外的 `bin/gstack-retro-metrics` 及其调用的分类程序。只复制一份 `SKILL.md`，拿不到那套统计工具。文件头写的 2.0.0 也是指令自身的版本号。截至北京时间 12 月 23 日 13:26，`garrytan/gstack` 整仓累计 145,460 星、21,504 forks，并非 `/retro` 单独统计或安装量。

## 33 条修复，两种算法

PR 贴出了 gstack 自己跑出的 7 天结果。这一周没有合并提交，能归类的记录里有 43 条新功能、31 条重构，还有那 33 条修复。余下的类别包括文档、测试、发布等。

| 指标 | 计算 | 上游显示 |
|---|---|---|
| 全部提交中的修复占比 | 33 ÷ 161 | 20% |
| 已分类非合并提交中的修复占比 | 33 ÷ 126 | 26% |
| 非合并提交的分类覆盖率 | 126 ÷ 161 | 78% |

老字段 `FIX_RATIO` 继续用全部提交当分母，方便接着读历史周报。新增的 `FIX_RATIO_CLASSIFIED` 回答另一个问题，能看懂用途的非合并提交里，修复占多少？

![为 retro 加入两种修复占比的合并请求](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261223-retro-github-retro-pr.png)

*图片来源：garrytan/gstack 仓库 PR #5720，2026-12-22。*

那 35 条没归类的提交，会把结果往哪边推？假如其中大部分是紧急补丁，两个比例都会漏掉修复。倘若它们全是杂务，单看 26% 又容易高估修复在全部提交里的分量。

下次遇到两个数字相差很大，可以先抽几条没分出来的标题，回到代码差异里找原因。要是大家都把改动叫作 “update”，下周先把提交说明写具体，往往比追一个比例更管用。

即使每条标题都写得很清楚，一个下午的故障也可能拆成回滚、补丁和补测试。33 条修复既不能换算成 33 个漏洞，也算不出花了多少工时。

![retro 从 Git 历史到两种修复占比和复盘报告](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261223-retro-flow.png)

*图片：Codex 生成的示意图。*

## 一个文件改了 23 次

在同一份样例里，`lib/branch-review-rounds.ts` 被改过 23 次。脚本从中找出 6 条原始记录，归并后只剩 3 起疑似独立事件。周会讨论这个文件，起点就从 23 次改动缩到了 3 组线索。

它会找共同引用的工单，也会把同一文件上间隔不超过 72 小时的连续跟进串起来，整条链最多跨 14 天。排序还考虑文件总共被改过多少次，以及文件有多大。

锁文件、带生成标记的文件和自动生成的基准快照容易霸占榜首，脚本会把它们滤掉。否则每次升级依赖，团队都可能盯着一份机器写的清单讨论半天。

这套办法也会猜错。两位同事周一和周二分别改了同一个解析器，可能碰巧修的是两个互不相干的问题。反过来，一次计划内分批上线也会留下密集的跟进记录。

遇到浅克隆、样本太少，或实在分不清正常迭代和反复修错，报告可能给出 `ABSTAIN`。如果统计结果取不到，还可能看到 `unavailable`。两者都不能读成零缺陷。

## 第一次跑，先选对仓库

本文未在本机安装或实测，以下步骤来自上游仓库、PR 和发版说明。先准备 Git 和 Bun，Windows 还需要 Node.js。Claude Code 用户首次安装可执行：

- `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack`
- `cd ~/.claude/skills/gstack`
- `./setup`
- `~/.claude/skills/gstack/setup --add-include retro`

最后一行很关键。复盘归在默认不装的 ops 组，已经装好 gstack 的人可以单独补选。上面的浅克隆用来安装工具，真正要分析的项目得有足够的历史。

在 Codex 里，从 gstack 仓库目录执行 `./setup --host codex --add-include retro`，再用 `$` 从已安装列表提及它。下面的斜杠命令用于 Claude Code。

![retro 的 SKILL.md 指令和触发词](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261223-retro-github-skill-md.png)

*图片来源：garrytan/gstack 仓库，2026-12-17。*

- 回到项目目录，输入 `/retro` 或说 “weekly retro”，默认回顾 7 天。临时追一次发版，可用 `/retro 24h`。
- 做双周复盘，输入 `/retro compare 14d`。即使第一次用，也能直接从 Git 取前后两个 14 天窗口。
- 想回顾多个仓库，用 `/retro global`。跨仓看历史趋势时，它只和相同长度的旧快照比较。

单仓通常先拉取远端信息，再读远端默认分支。没合进去的本地成果可能缺席。离线时留意报告实际采用的引用，复盘还会在本地保存 JSON 快照。

指令里有句 “Read a section in full before doing its step”。走到哪一步，先读完对应章节。比如按小时比较时，前一段要提前一秒截止，免得边界那条提交被算两次。

谈到团队，指令还写道，“Never compare teammates against each other negatively.” 团队可以拿着三组提交找反复返工的原因，别拿修复条数给同事排座次。

## 来源

- [Garry Tan 的 gstack 与安装说明](https://github.com/garrytan/gstack)
- [retro 指令原文](https://github.com/garrytan/gstack/blob/6d3cfcb60abb8b17db1a8cdfa478a9cd579b3377/retro/SKILL.md)
- [PR #5720 与 7 天样例](https://github.com/garrytan/gstack/pull/5720)
- [PR #5727 兼容修补](https://github.com/garrytan/gstack/pull/5727)
- [v1.113.3.0 发版说明](https://github.com/garrytan/gstack/releases/tag/v1.113.3.0)
- [安装选项](https://github.com/garrytan/gstack/blob/6d3cfcb60abb8b17db1a8cdfa478a9cd579b3377/docs/install.md)
