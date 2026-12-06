---
title: "Claude Code × Obsidian，3 列看板收住会议决定"
date: "2026-12-06"
weekday: "星期日"
slug: "claude-code-obsidian-decision-board"
category: "ai-tools-practice"
description: "让 Claude Code 起草决策笔记，用 Obsidian 原生看板推进并追溯拍板依据。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/practice.png"
batch: "noon"
cover_style: "data-visual"
---

# Claude Code × Obsidian，3 列看板收住会议决定

会议纪要写得越勤，越容易发生一件怪事：上周为什么拍板，大家却得重新开个会才能想起来。用 Claude Code 把纪要里的候选决策写成独立 Markdown，再用 Obsidian Bases 挂上三列看板，原话、决定和后续动作就都能点开追。

## 要点速览

- 准备一份脱敏纪要，每条决策用一个 Markdown 文件，并链接回原始记录。
- Claude Code 起草事实和待定项，Obsidian Bases 用文件属性把它们排成表格、卡片或看板。
- 三列用「待澄清、待拍板、已决定」。拖动卡片会改对应属性，所以归档前先写下拍板依据。
- 用一个独立练习库起步。Obsidian 在本地读文件，Claude Code 是否把内容送往模型取决于使用的服务。

## 第一步，拿一份纪要做出三张卡

在 Obsidian 建一个新库，建 `inbox/` 和 `decisions/` 两个文件夹。把可以交给模型处理的纪要放到 `inbox/weekly.md`。没有现成材料，可以用一场虚构的搜索项目会议：讨论灰度比例、重试次数和上线日期，其中至少一项尚未拍板。

![Obsidian Properties 笔记属性编辑区](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/practice-properties.png)

*图片来源：Obsidian Help 属性示例（取图日期），2026-12-06。*

先定义四个字段。 `status` 表示决策进度，`owner` 表示负责补信息或推进的人，`source` 指向纪要，`next_step` 写一句下一步动作。来源属性里的双链用引号包住，比如 `"[[inbox/weekly]]"`。没有明确负责人的条目可以留空，避免把发言人自动写成负责人。

在库的顶层写一个简短的 `CLAUDE.md`，让 Claude Code 每次打开项目都能读到这些约定。启动前确认当前目录是练习库，给助手这一段任务：

> 只读 inbox/weekly.md，在 decisions/ 里写最多三条候选决策，每条一个 Markdown。字段用 status、owner、source、next_step。未明确拍板的使用「待澄清」或「待拍板」。每条正文分为问题、依据和下一步；用很短的原话说明依据。明确负责人缺失时留空，不补造数据，不改纪要。

收到结果后先开最模糊的那条。假如纪要原文说「下周考虑把灰度比例提到 10%」，文件应记为讨论中的方案，并指出还差什么条件。真正的「已决定」最好同时有明确选择和具体范围。否则一张看似整洁的卡，反而会让团队以为另一个人已经点过头。

## 第二步，把 Markdown 变成可拖动的看板

在 Obsidian 的核心插件里打开 Bases。右键 `decisions/`，选 New base，在 All views 下加一条文件夹过滤条件，让同一个 Base 的各个视图只取这个目录，再排除非 Markdown 文件。表格视图中把 `status`、`owner`、`source` 与 `next_step` 加进可见属性。点进来源链接就能读到会议上下文。

![Obsidian Bases 表格视图示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/practice-table.png)

*图片来源：Obsidian 1.9.10 发布说明，2025-08-18。*

接着在同一个 Base 添加 Kanban 视图。Obsidian 桌面端 1.14 起提供原生看板。分组字段选 `status`，将分组顺序设为 Manual，再按工作顺序排好三列。若某列还没有卡，可在分组菜单添加它。只要移动后的列能对应同一条状态属性，就能用拖动来推进决策。

| 看板列 | 适合放 | 推进动作 |
| --- | --- | --- |
| 待澄清 | 依赖、负责人或证据还缺 | 明确谁补哪一项 |
| 待拍板 | 选项和取舍已写进正文 | 约定有权拍板的人和时间 |
| 已决定 | 已记录选择及其生效范围 | 写下会触发重议的条件 |

![Obsidian Bases 看板分组演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/practice-kanban.png)

*图片来源：Obsidian 1.14 发布说明的 Kanban 演示，2026-10-05。*

拖卡之前把结果写进正文。例如「只将内部账号的灰度提到 10%，周五回看错误率」，同一句话包含范围和回看时间。否则卡片从左拖到右，后面的人还是得猜「决定了什么」。好用的习惯是打开笔记写一句，然后回到看板拖动它。

## 第三步，让同一批卡长出另一种读法

周会需要看整体趋势，可以保留表格视图，按负责人排序。回顾某个项目时，可以另加卡片视图，把来源和下一步摆出来。三个视图共享同一批 Markdown，改了一次负责人，回到其他视图也会看到更新。

![Obsidian Bases Cards 卡片布局示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/practice-cards.png)

*图片来源：Obsidian 1.9.10 发布说明，2025-08-18。*

给下次会议做准备时，不妨先让 Claude Code 从三张卡里找一条「还缺负责人」的，把待补信息写成一个问题。每场会问清一个阻塞，决策库比一开始就批量导入几十份旧纪要更容易长期维护。对已经拍板的条目，让助手只提出更新建议，再由负责的人写进正文并移动卡片。

团队扩大后，可以加一个团队确实会用的字段，比如生效日期。实际工作里，一个字段如果连续几轮没人填，就先从常用视图拿掉。来源、当前状态和下一步留在眼前，历史依据仍完整留在可搜索的 Markdown 里，迁移工具时也能带走。每条卡片的标题用问题本身命名，比如「登录失败后重试几次」，隔一个月搜索时也找得着。

用起来以后只需要养成一个动作：纪要里每出现一项值得回头追的决定，就给它一张连得回原话的卡。

## 来源

- [Claude Code 项目说明与记忆文档](https://code.claude.com/docs/en/memory)
- [Obsidian Bases 指南](https://obsidian.md/help/bases)
- [Obsidian 创建 Base 的操作说明](https://obsidian.md/help/bases/create-base)
- [Obsidian Bases 视图说明](https://obsidian.md/help/bases/views)
- [Obsidian 1.14 看板发布说明](https://obsidian.md/changelog/2026-10-05-desktop-v1.14.4/)
