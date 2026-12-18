---
title: "OpenCode 定时任务改点，不用删掉重建了"
date: "2026-12-18"
weekday: "星期五"
slug: "opencode-automation-workbench-2026-12-18"
category: "ai-tools-practice"
description: "在桌面工作台找回脚本和上次输出，按原任务 ID 调整时间，保留运行次数。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261218-noon-opencode.png"
batch: "noon"
cover_style: "minimal-still-life"
---

# OpenCode 定时任务改点，不用删掉重建了

早会从九点挪到十点，原来八点半生成的代码摘要也得往后推一小时。要是 AI 新建了一条计划，旧的那条还在跑，下个工作日早上你就可能收到两份。

## 要点速览

- OpenCode Desktop 从 v2.6.0 起把任务列表和详情并排摆开，脚本、上次输出和下次运行时间都能在工作台里找到。
- 用 `/automation` 找回旧任务，按 ID 改时间，运行次数接着记。对处于活动状态的定时任务，点 Run now 会额外执行一次，不改原计划。
- 操作依据官方文档、源码和维护者示例图整理，未经本机实测。代码和 shell 动作可以自定超时，提示词动作不适用。

## 先找出那份八点半的摘要

想象一下，项目里有个叫“早会摘要”的任务，每周一到周五早上八点半，列出最近的代码提交。几周过去，你还记得它叫什么，至于当初在哪个会话建的，早忘了。

同一个项目要是还排着周报和测试任务，光靠翻聊天记录就得找好一阵。OpenCode 这次把找任务和读任务放进了同一个窗口。

![OpenCode 自动化列表与任务详情并排显示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-opencode-wide.png)

*图片来源：OpenCode 仓库 PR #70829，2026-12-14。*

以下步骤依据 OpenCode 官方文档和版本源码整理，编辑部没有在本机试跑。三张截图都来自维护者 PR #70829 的界面示例，不是编辑部操作截图。

宽屏下左边选任务，右边展开动作和详情。切换左侧条目时，留意右侧脚本有没有跟着变，尤其是列表里有两个近似名字的时候。

这套布局随 12 月 17 日发布的 v2.6.0 上线，无需额外开关。现在安装可以从官网下载 12 月 18 日凌晨发布的 v2.6.3，这一版恢复了桌面 Home，设置入口也移到了那里。

已有自动化的读者，可以沿着会话往回找。

1. 打开当初安排任务的会话，展开 Details → Automations。这里列的是跟这个会话关联的任务。
2. 点任务名称，直接跳到工作台对应条目。如果当前会话里没有，点 All automations，到完整列表里找。
3. 选中目标后，先读 Action，再到 Details 里找 Next run。把任务名、执行内容和下一次的日期时间记下来。

遇上同名任务，先别点 Run now 试探。对处于活动状态的定时任务，这个按钮会额外跑一次。假如脚本最后一步是往群里发消息，消息就可能马上发到群里。

## 名字叫摘要，里面可能只写了一行命令

点开 Action，先弄明白摘要是怎么来的。OpenCode 支持三种常见动作，名字都可以叫“早会摘要”，真正执行的内容相差很大。

| 动作 | 打开后重点读哪一段 |
| --- | --- |
| 提示词 | 发给哪个会话，要求模型总结哪段时间 |
| 代码 | 程序的完整逻辑，另传了哪些参数 |
| shell | 固定执行的命令，是否包含写入或发送操作 |

![OpenCode 代码动作的脚本与参数区](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-opencode-script.png)

*图片来源：OpenCode 仓库 PR #70829，2026-12-14。*

这张官方示例图展示了代码、参数和输出的位置。图中的代码和日期只用于演示界面，下面用一条只读命令解释它们之间的关系。

假设任务跑的是 `git log -5 --oneline`。这条命令取最近五条提交。周五一下合入十几个改动，周一开会时，你得到的仍然只有五条。

再翻一下上次输出。如果你确实看到了五行提交记录，说明原来那条命令就只打算列五条。把时间改到九点半，名单依然可能少掉大半。

这时就有两个不同的需求了。一个是把发送时间推迟，另一个是把“最近五条”改成“上次早会以来”。建议先改时间，保留一份熟悉的输出，等新计划跑过一次再动筛选条件。

## 给旧任务换时间，带上它的 ID

回到所属会话，单独输入 `/automation`，后面不加要求。按 v2.6.3 内置命令的定义，默认会列出项目里的自动化，给出名称、触发条件、状态和下次运行时间。

如果列表没展示 ID，可以接着问“列出早会摘要的任务 ID 和所属目录，只列出，不修改”。从两个同名任务里挑出所需的那条，再把实际 ID 填进下面这段话。

> /automation 先确认 ID 为〈任务 ID〉的早会摘要是处于活动状态的定时任务。若不是，只报告任务类型和状态，不更新。确认后原地更新，只把触发时间改到北京时间每周一至周五 09:30，保留原动作。不要新建，也不要立即运行。

这里的“周一至周五”很重要。日历上遇到调休，星期六有可能要上班，普通的周一至周五计划不会自动跟着放假通知走。

想把要求说得更精确，可以补上时区 `Asia/Shanghai` 和 cron 表达式 `30 9 * * 1-5`。前两个数字分别是分钟和小时，末尾的范围指定星期一到星期五。

OpenCode 提供的 `automation.update` 能直接修改旧任务。任务 ID、所属会话和运行次数都会保留，没指定要替换的字段沿用原值。更新时可能需要你批准。

换了触发器，系统会重新计算下一次运行时间。对标为 done 的已完成任务，换触发器或改到期时间还会重新激活它。正在跑的那一轮仍按旧设置完成。如果任务本来就暂停了，改完时间也会继续暂停，要恢复运行得另发指令。

![OpenCode 窄屏模式下任务与详情上下排布](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261218-opencode-narrow.png)

*图片来源：OpenCode 仓库 PR #70829，2026-12-14。*

维护者给出的窄窗口样例里，列表和详情改成上下排列。把窗口贴到屏幕一侧时，往下滚到详情区，确认选中的还是刚才那条任务。

假设你在周五下午改好计划，下次应当落在下周一上午九点半。若仍然能找到一条八点半的活动任务，先弄清它属于哪个项目和会话，别凭名字删掉。

## 旧脚本总在 30 秒停下，先翻上次输出

过去代码动作有固定的 30 秒上限。新版给代码和 shell 动作提供了可选的 `timeout`，文档允许写成 `10 minutes`，不设置时这项配置不限定时长。

假如摘要生成前要跑一组测试，先读上次输出的最后几行。若错误是目录不存在，多给十分钟也找不到文件。确认工作确实需要更久，再给这条任务单独设置时限。

提示词动作没有这个参数。如需调用模型，费用取决于所选提供方和模型。桌面工作台可以直接用，自己写程序去接的 `/api/experimental/automation` 仍标为实验接口。

下次早会改点，拿着原任务的 ID 改一次时间，再看看下次运行日期有没有落到你预想的那个早晨。

## 来源

- [OpenCode 下载](https://opencode.ai/download)
- [v2.6.0 发行说明](https://github.com/anomalyco/opencode/releases/tag/v2.6.0)
- [v2.6.3 发行说明](https://github.com/anomalyco/opencode/releases/tag/v2.6.3)
- [桌面工作台改版](https://github.com/anomalyco/opencode/pull/70829)
- [维护者界面示例](https://github.com/anomalyco/opencode/commit/7a0bb5af7d6b3475c3a0e4baf839b71f7250bca8)
- [会话详情入口源码](https://raw.githubusercontent.com/anomalyco/opencode/v2.6.3/packages/desktop/plugins/details/automations.js)
- [内置命令说明](https://raw.githubusercontent.com/anomalyco/opencode/v2.6.3/packages/core/src/plugin/command/automation.txt)
- [自动化接口文档](https://raw.githubusercontent.com/anomalyco/opencode/v2.6.3/packages/core/src/plugin/skill/opencode/api/automation.md)
- [原地更新](https://github.com/anomalyco/opencode/pull/69833)
- [超时设置](https://github.com/anomalyco/opencode/pull/69595)
- [模型计费说明](https://opencode.ai/docs/zen/)
