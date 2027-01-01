---
title: "Claude Code 从终端搬上云：合盖后，云端任务还在跑"
date: "2026-12-31"
weekday: "星期四"
slug: "claude-code-cloud-workflow-2026-12-31"
category: "ai-tools-practice"
description: "Boris Cherny 怎样把工作交给云端 Projects；从报名页示例讲到项目互发消息和限时额度。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261231-evening-claude.png"
batch: "evening"
cover_style: "minimal-still-life"
---

# Claude Code 从终端搬上云：合盖后，云端任务还在跑

把任务交给 Claude Code 的云端项目，合上笔记本也能接着跑。对它的创建者 Boris Cherny 来说，这比多开几个终端更有用：他在 12 月 24 日发了 12 条工作流经验，自述约 95% 的工作放在 Projects，剩下的在 Slack 里点名叫 Claude。

**要点速览**

- Boris 用云端项目接长任务，让 Claude 拆分执行，自己处理关键决定。
- 给任务附上能运行的测试，比把每个操作写进提示词更有用。
- 可以让自己的一个 Claude 项目问另一个项目；首次联系要授权，测试版面向 Pro、Max、Ultra。
- 符合条件的订阅可享假日用量优惠，持续到北京时间 2027 年 1 月 4 日 08:00。

## Claude Code 搬上云，先省下的是切窗口

Boris 以前会开一排终端，每个窗口用同一仓库的一份工作副本。他在标签页之间来回切换，等某个会话卡住就去帮一把。并行任务越多，要收拾的工作副本越多；笔记本要一直开着，几份 TypeScript 检查同时跑还可能把机器拖垮。

他现在从 Claude 桌面应用的 **Code** 标签创建项目，把一件较大的工作交进去。按他的描述，Claude 会把工作分给不同的执行线程，需要他做决定时再来问。变化是从「盯着几个会话别卡住」变成「等几个具体问题找上门」。

![Claude Code 的云端和本地执行选择菜单](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-boris-cloud.png)

*图片来源：Boris Cherny 的 X 原帖，2026-12-24。*

原帖发于北京时间 12 月 24 日 03:36，编辑部 12 月 31 日约 09:20 留存的快照约有 1,315 万浏览、8.37 万赞。这里的 95% 是 Boris 自己的用法，不是团队统计，也不是速度提升了 95%。这套方法已经有人在用，并非今天首发。

本地终端仍有它的优势：要排查家里的 Wi-Fi、清理自己的硬盘，就得在那台电脑上做。反过来，代码和测试数据都能安全放进云环境的长任务，才适合借 Projects 把工作从开着的笔记本上拿走。

同样改一张报名页，若是例行修补、改完要交同事审阅，Claude Code 的云端项目可以按仓库组织，任务各用自己的分支，需要时提交改动供审阅。若想从同一份未完成页面并行试两种布局，Google Antigravity 的网页远程会话分叉更直接：把正在做的代码和文件复制到新沙箱，让两路各自接着改。这里比的是工作方式，不是模型胜负。

## 让 Claude Code 跑一遍报名页

第一次试，挑一个出了错也不会影响用户的任务。比如测试分支上有个报名页，空提交时只弹「提交失败」，用户不知道漏了哪一项。给 Claude 的任务可以这样写：

> 把报名页的必填提示移到对应字段下方。空填、邮箱填错和全部填对各走一次。用测试数据，别动线上服务；最后给我改动、测试结果和截图。

这里给了目标、边界和三个能操作的场景，却没规定它先改哪个文件。第一次跑时，把怎么启动测试环境、用什么数据、成功时会出现哪条提示写清楚。单元测试能证明规则触发了，点过表单才知道提示落在什么位置。

| 交给 Claude 的事 | 人留在手里的事 |
| --- | --- |
| 跑通失败与成功路径，记录没跑到的场景 | 看改动是否超出任务，决定是否合并 |
| 在测试环境截图，报告可见的前后变化 | 确认提示符合产品措辞，保留上线决定 |
| 用项目已有的测试数据复跑 | 决定哪些数据和工具可以进云 |

Boris 建议把反复使用的自查办法写成 `verify` Skill，放进项目的 `.claude/skills/`。报名页的项目说明还可以多写一句「失败后保留已填字段」：否则助手可能把提示做漂亮了，顺手清空用户刚填好的表。

在那串帖子里，Boris 还会让例行任务追踪偶发失败的测试，让助手出代码初审意见，或拿交互演示解释复杂改动。想借用这一招，先让它定期出报告，再决定哪些可以自动改。比如把「页面快点」改成一个明确的加载目标，同时要求记录测量环境；没有同口径的前后测量，快没快只能靠感觉。

他习惯用自动模式减少一条条批准操作，也会用 MCP 把团队工具接给 Claude。小团队不必照搬：报名页只需测试分支和浏览器，就不用一并开放生产日志和客户资料。先把必要的工具给齐，比把所有工具都接上更有用。

## Claude Projects 互发消息，少搬一份文档

写报名页的人可能还要问：「退款政策刚改了哪一条？」过去容易把整份政策复制到写代码的项目里，再忘记更新副本。把「网站」和「文档」分成两个项目后，可以让网站项目去问文档项目，把回答带回当前聊天，再由人对照原文。

![Claude 的网站项目向 Newsletter 项目询问刊期并带回答复](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-claude-project-messages.png)

*图片来源：Anthropic 产品更新日志，2026-12-22。*

Anthropic 的更新日志在北京时间 12 月 22 日 22:30 已记录这项更新，ClaudeDevs 12 月 24 日 04:02 再发公告。首次联系另一个项目时会请求许可，可以只允许一次，也可以一直允许；项目设置里还能关闭。

这条消息能力和 Boris 用来安排代码工作的 Projects 要分开理解：公告说的是 **Claude 应用中的 Pro、Max、Ultra 测试版**，不是给团队成员互相开项目权限。只偶尔查一条内容，给一次许可就够了；如果里面有客户资料，先确认内容可不可以跨项目传递。

## Claude 假日双倍额度，什么时候结束

符合条件的订阅在活动期间，用量按平时一半的速率计入适用的五小时及每周上限，适用用量最多约为平时的两倍。已验证的 Ultra 没有五小时上限，只按周计。优惠在**北京时间 2027 年 1 月 4 日 08:00**结束；以账户「设置 → 用量」为准。

条件覆盖部分 Pro、Max、Ultra、Team 和按席位计费的 Enterprise；个人账户或团队组织需在北京时间 12 月 22 日 02:00 前创建，另有条款排除。免费计划、API、用量积分和第三方云平台调用不参加。

例如 Pro 或标准席位通过积分使用 Fable 时，不享受这项优惠。项目互发消息能用哪些档位，和这里的活动资格要分开看。

![Opus 5.6 与 Sonnet 5.6 官方发布头图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-claude-model-header.jpg)

*图片来源：Anthropic 官网，2026-12-21。*

上图是 Anthropic 的 Opus 5.6 与 Sonnet 5.6 发布物料，不是 Projects 界面。Boris 用模型进步解释为什么今天敢给 Claude 更大的任务，但额度宽裕不等于任务值得放大：如果一份报名页改动都无法自己在浏览器里走完，交给它整站维护，只会把没跑过的地方变多。

报名页和退款问答是示范用例，不是本班实测；公司资料能否上云也要看团队规定。第一单就挑一个可撤回的小改动，让 Claude 跑完三条用户路径，再决定要不要把下一单交给它。

## 来源

- [Boris Cherny：Claude Code 的 12 条工作流经验](https://x.com/bcherny/status/2135821781680509089)；[第 2 条：云端优先](https://x.com/bcherny/status/2135821785723757018)
- [Claude Code：Projects 官方文档](https://code.claude.com/docs/en/claude-projects)；[网页快速入门](https://code.claude.com/docs/en/web-quickstart)
- [Google Antigravity：远程智能体文档](https://antigravity.google/docs/remote-agents/)；[网页远程会话分叉官方演示](https://x.com/antigravity/status/2138005729738993972)
- [Anthropic：Projects 互发消息更新记录](https://claude.com/changelog/projects-can-message-each-other)；[ClaudeDevs 公告](https://x.com/ClaudeDevs/status/2135828462955081861)
- [Claude 帮助中心：2026 假日用量优惠条款](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion)
- [Anthropic：Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/news/claude-opus-5-6-and-sonnet-5-6)
