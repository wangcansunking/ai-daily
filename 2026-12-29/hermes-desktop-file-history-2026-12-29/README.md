---
title: "AI 改坏了方案？Hermes 用 4 步只恢复这份"
date: "2026-12-29"
weekday: "星期二"
slug: "hermes-desktop-file-history-2026-12-29"
category: "ai-tools-practice"
description: "先开检查点，再用两轮修改练习选旧稿、比较差异和恢复单个文件。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261229-hermes.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# AI 改坏了方案？Hermes 用 4 步只恢复这份

AI 把活动预算算对了，却顺手删掉了方案里的雨天预案。你想把方案换回上一稿，又舍不得刚改好的预算，这时发一句「撤销刚才的修改」，连你自己都得再解释一遍「刚才」指哪次。

## 要点速览

- Hermes Agent v1.1.2 稳定版给桌面端加了单文件版本历史。选中旧稿，先看差异，确认后只恢复这一份，聊天和其他文件保留。
- 检查点默认关闭。改坏以后才打开，补不回之前的版本。文件已经删掉也走不了这个入口。
- 编辑部未安装实测。配图来自维护者的 Linux 演示，下面用两份虚构的活动文档讲解操作。

## 先别点恢复，想想你要的是哪一稿

假设活动原定上午 9 点集合，茶歇预算 300 元。第一轮，AI 把集合时间推迟到 10 点，茶歇加到 350 元。第二轮，它照你的要求精简方案，删掉了雨天去处。

现在有三个版本。最初那份有雨天预案，但时间旧了。最新那份时间正确，却没地方避雨。你要的是夹在中间的那一稿。

过去，Hermes 已经能通过检查点保存项目状态，熟悉命令行的人可以用 `/rollback <N> <file>` 恢复指定文件。难点在于，你记得「有雨天预案」，未必记得检查点编号。

Nous Research 在 12 月 24 日、25 日接连发布 v1.1.0 和 v1.1.1。北京时间 28 日上午 10:40 发布的 v1.1.2，把挑版本、读旧稿和确认恢复放进了桌面界面。

从文件旁边的小钟进去，你就能对着内容选。维护者拿一份园艺计划做了演示，截图里右侧打开的就是那份文件。

![Hermes Desktop 维护者打开园艺计划预览](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-hermes-01-hermes-preview.png)

*图片来源：GitHub，2026-12-28。*

## 用两份小文件练一次

### 第一步，新建测试文件夹

安装或升级到带这项功能的 Hermes Desktop，按设置向导接好模型。新建一个空文件夹，只放下面两份 Markdown 纯文本文件，用普通文本编辑器就能写。

| 文件 | 初始内容 |
| --- | --- |
| 活动方案.md | 9 点在南门集合。下雨改去一楼大厅。签到后分组。 |
| 活动预算.md | 茶歇 300 元，物料 200 元。 |

保存好两个文件，再让 Hermes 打开这个目录。练习不需要接触真实客户资料，也不用把整个个人主目录交给助手。

### 第二步，先打开检查点

进入「设置 → 安全 → 检查点」（Settings → Safety → Checkpoints），打开开关。在测试目录新开会话，先发第一条指令。

> 请用文件编辑工具直接修改两份文件。方案的集合时间从 9 点改为 10 点，预算的茶歇从 300 元改为 350 元。其余文字原样保留。

等它完成，打开两个文件读一遍。如果它只在聊天框里写出修改建议，硬盘上的文件并没有变，请它直接编辑文件后再继续。

接着另发一条消息。这次故意做一次过头的删改，免得等 AI 自己犯错。

> 只改活动方案.md，删掉「下雨改去一楼大厅」这句话，并把「签到后分组」缩成「分组」。不要动预算。

为什么分两轮？官方手册写得很具体，Hermes 在工具动手改写前留快照，同一目录每轮对话最多留一次。把所有指令塞进一条消息，中间那份好稿可能根本没存下来。

第二轮下笔之前，方案恰好已经改成 10 点，雨天安排还在。这个时刻的快照才值得找。

### 第三步，点小钟，把旧稿和当前文件摆在一起

在聊天里的「已更改文件」卡片找到方案那一行，点小钟。已经打开方案的话，预览标题栏也有入口。选一个保存时间，切到比较视图。

![Hermes Desktop 旧版与当前文件的文本差异](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-hermes-02-hermes-compare.png)

*图片来源：GitHub，2026-12-28。*

对照的是所选旧版和磁盘上的当前文件。先在旧版里找「10 点」，再找「一楼大厅」。只找到后一句，很可能是选到了最初的 9 点版本。

Markdown 可以切换到排版后的预览，读整段更方便。部分图片也能预览。文件太大或格式不受支持时，界面可能给不出预览，别指望所有附件都能像文字一样逐行比较。

### 第四步，决定要换整份，还是只补一句

小钟能把范围缩到一个文件，但确认恢复会把整个文件换回所选版本。「签到后分组」也会跟着回来。

如果喜欢新稿的「分组」两个字，只缺雨天安排，照着旧稿把那一句补回去就够了。想保留第一轮完整方案，再点恢复，读完确认框里的文件名和版本时间后确认。

![Hermes Desktop 恢复园艺计划前的确认框](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-hermes-03-hermes-confirm.png)

*图片来源：GitHub，2026-12-28。*

按这个例子，恢复后方案应当写着 10 点集合、下雨去一楼大厅，预算仍是 350 元茶歇，聊天里也还留着删掉预案的那条指令。

下一轮记得告诉助手「雨天地点必须保留」。否则，文件回去了，对话里那条要求精简的指令还在。

## 小钟里没有旧稿，可能是哪里出了问题？

先确认改动前开了检查点，打开的是原来的项目目录，文件还在。这个入口只处理工作区内仍存在的普通文件，排除项、符号链接、沙盒文件和过期快照都可能让你扑空。

如果能看见旧稿却无法恢复，先处理预览里的未保存编辑。比较之后有人从外部改了文件，Hermes 会拒绝按刚才的差异覆盖，得重新比较。它也不会替别的编辑器记录每次保存。

## 手边已经有 Claude Code 或 VS Code 呢？

- 记得从哪条提示开始跑偏，可以在 Claude Code 用 `/rewind` 选对话节点，按需恢复代码、会话或两者。部分 Bash 改动不在可恢复范围内。
- 自己在 VS Code 里改稿，想翻某次保存，去文件时间线找 Local History，按编辑器设置留下的记录比较和恢复。
- 刚在 Hermes 里看到几份改动，只想救一份，从那一行直接进历史最顺手。

自行运行 Hermes Agent 软件免费，模型调用或托管可能另计。使用本地版本历史无需专门购买 Nous Portal 的付费套餐。

定稿照常提交到 Git 或另存备份，下次让 AI 放开手改之前，先打开检查点。

## 来源

- [Hermes v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)
- [版本历史演示与限制](https://github.com/NousResearch/hermes-agent/pull/177589)
- [检查点手册](https://hermes-agent.nousresearch.com/docs/user-guide/checkpoints-and-rollback)
- [桌面版安装](https://hermes-agent.nousresearch.com/docs/user-guide/desktop#setup-guide)
- [v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)
- [v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)
- [Nous 费用说明](https://nousresearch.com/hermes.md)
- [Claude Code 检查点](https://code.claude.com/docs/en/checkpointing)
- [VS Code 本地历史](https://code.visualstudio.com/updates/v1_66#_local-history)
