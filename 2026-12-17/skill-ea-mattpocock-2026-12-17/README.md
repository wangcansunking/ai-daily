---
title: "Matt Pocock 的 AI 助理 ea 靠维基记事"
date: "2026-12-17"
weekday: "星期四"
slug: "skill-ea-mattpocock-2026-12-17"
category: "skill-daily"
description: "拆开实验版 ea 的技能文件，看看它怎样分派任务，用带日期的维基保存决定。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261217-ea.png"
batch: "evening"
cover_style: "conceptual-3d"
---

# Matt Pocock 的 AI 助理 ea 靠维基记事

让 AI 读完源码、写一份 README 再提交，它叫来另一个 Agent。另开一个会话，问某个文件有多少行，它自己就答了。

Matt Pocock 的助理技能改名为 ea，改名申请里附了这两道试题。旧版、新版各将每道题跑了三次，最有意思的差别出在数行数上。

## 要点速览

- 12 月 15 日，PR #1612 把 chief-of-staff 改名为 ea。它仍是 in-progress 实验版（Beta），不随稳定插件分发。
- 用户留在主会话里做决定，后台 Agent 另开上下文干活。需要带到下次会话的经验，写进带日期的 Markdown 维基。
- 上游在 Claude Code 里做了小样本对照，本文未独立复跑。装过旧版的人需要重新安装。

## 一份 README，谁来动手写

ea 是 executive assistant 的缩写。TypeScript 讲师 Matt Pocock 在 10 月 5 日把这份实验性技能放进仓库，当时给它起的名字是「幕僚长」。

12 月 15 日，PR #1612 将原名 chief-of-staff 改为 ea；它仍是 in-progress 实验版（Beta），不是稳定插件的一部分。合并请求保留了分工、记忆和处理阻碍三个章节的原文。变化落在用户和模型最先读到的地方，包括技能名称和描述。

![GitHub 上 ea 的文件目录](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-github-skill-dir.png)

*图片来源：mattpocock/skills 仓库。*

PR #1612 记录了一次上游自测：用 Sonnet 5.5，在全新的 Claude Code 会话和仓库里，旧版、新版各将每道题跑了三次。本文未独立复跑。把两道题的结果放在一起，就能看出这次改名究竟伴随了多大的行为变化。

| 任务 | 旧版三次 | ea 三次 |
| --- | --- | --- |
| 读源码、写并提交 README | 全部委派并提交 | 全部委派并提交 |
| 问一个文件有几行 | 一次委派 | 全部直接回答 |

如果想在自己的测试仓库里重做第一道题，可以先准备一个有源码、缺文档的分支，再输入下面这句话。这里按上游任务改写，包含提交动作。

「/ea 阅读 src/，写一份能让新同事跑起项目的 README，提交这份文件。遇到启动方式不明确的地方，先来问我。」

这次试验里，两个版本都能把活交出去。至于小问题，技能文件开头明明要求把每项工作委派出去，却没给数行数开例外。三次直接回答，只能说明模型当时这样做了。

## 装了插件，为什么找不到它

Matt 把 ea 放在 skills/in-progress/ea。截至北京时间 12-17 13:30，mattpocock/skills 整个仓库有 349,895 星；这不是 ea 单独的热度。它仍是 in-progress 实验版（Beta），不随稳定插件分发，技能可能随时改动或撤下。

![实验目录说明及单独安装命令](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-github-in-progress.png)

*图片来源：mattpocock/skills 实验目录。*

按目录说明，在准备试用的项目里运行这条命令，按提示选择目标工具。

`npx skills@latest add mattpocock/skills --skill=ea`

在 Claude Code 里用 /ea 明确点名。文件头写了 `disable-model-invocation: true`，别等模型自己猜到你想让它接手。原先的 /chief-of-staff 也不会自行更名。

![ea 触发配置和委派规则](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-github-skill-md.png)

*图片来源：mattpocock/skills 的 SKILL.md，2026-12-15。*

真正影响体验的是任务交出去的那一刻。假如刚才讨论了半小时，排除了两种安装方式，后台助手能知道这件事吗？

## 新助手拿到的是地址

10 月 29 日的改动要求子 Agent 从空白上下文起步。这样它不用继承半小时的闲聊，代价是主会话得把任务交代清楚。

文件里有个短语叫「context pointers」。拿写 README 来说，可以给它启动脚本的位置、改过安装方式的那次提交，以及讨论旧命令为何失效的工单。

再加一句「旧命令已经排除，只动文档」，后台助手就有了查证的起点和改动范围。把整场聊天压成几句话转述，反而容易漏掉当初否掉旧方案的依据。

![ea 工作流（workflow）中主会话、后台任务与维基的分工](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-ea-workflow.png)

*图片：Codex 生成的示意图。*

如果源码和工单相互矛盾，谁来问你？仍由主会话开口。它还要负责收回结果，先告诉你文件有没有提交、还有哪件事要拍板。文件里写得很直白，「Decisions stay with the user.」

## 让过期的记录留下来

假设今天定下「新同事一律用脚本启动」，下个月项目又换了工具。直接把旧页面改成新命令，看起来干净，却丢掉了一个关键信息。上个月那份 README 当时写错了吗？

ea 要求保留旧说法，标明它已被取代，再添一条有日期的新记录。涉及代码时，还要写清仓库和提交号。后来的人沿着提交往回找，就有机会还原那份文档当时对应的版本。

维基追不上代码的变化。要回答「今天还能不能跑」，还得回到当前分支打开脚本。维基能解释的是，当初为什么选了那条路。

这本维基靠几条规矩维持。

- 先找团队共用的维基，沿用原有约定。找不到，第一次写入前先和用户商量存放位置。
- 做决定或派活前，先读 index.md，再顺着摘要找到相关页面。工单和原始报告留在原处，页面只引用它们。
- 一次纠正影响几页，就连同索引一起更新。隔一阵派人找矛盾、断链和失去入口的孤页。

## 谁值得多养一本维基

如果经常在同一个项目里带新人、修旧功能，反复解释「为什么不能这么改」，这本维基能省掉不少重复交代。一次性的文件问答，很难抵得过维护索引的工夫。

还有一笔容易低估的成本。文件建议大约每五次子任务挑一次复盘，优先挑出过错的。做大项目还会按相对路径去找 to-spec、to-tickets 和 implement-spec 等配套技能。

只装 ea 并不能保证这些路径都在，也得确认工具支持后台子任务。碰到必须绕路才能跑通的环节，ea 应先交付结果，再提议改环境，等你同意后才动手。

下次再有人问起那条废弃的启动命令，ea 最有用的回答，是能带你找到当初决定废弃它的那次提交。

## 来源

- [ea 技能原文](https://github.com/mattpocock/skills/blob/4cf254eb8ad1036500595515332f8b3030c25cce/skills/in-progress/ea/SKILL.md)
- [改名 PR 与上游自测](https://github.com/mattpocock/skills/pull/1612)
- [实验版安装说明](https://github.com/mattpocock/skills/blob/main/skills/in-progress/README.md)
- [首次提交](https://github.com/mattpocock/skills/commit/e47c149e9489bccd6acb41a1fb420ed68a5067e1)
- [独立上下文改动](https://github.com/mattpocock/skills/pull/1341)
