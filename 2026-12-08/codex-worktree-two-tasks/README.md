---
title: "一套仓库并行两件活，Codex Worktree 从开工到接回的 4 步"
date: "2026-12-08"
weekday: "星期二"
slug: "codex-worktree-two-tasks"
category: "ai-tools-practice"
description: "在 Codex 用两条独立会话推进改动，分别处理依赖、分支和收尾。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/worktrees.png"
batch: "noon"
cover_style: "photorealistic-editorial"
---

# 一套仓库并行两件活，Codex Worktree 从开工到接回的 4 步

修一个样式时，手里还有半截没提交的重构，最难受的操作是两边都抢同一个目录。Codex 桌面端的 Worktree 可以从指定分支开出独立检出，把两个任务放在不同目录里推进。只要把分支落点、依赖和最后的接回路径定好，一次可以并行交给它两件事。

## 要点速览

- Git 仓库里的每个 Worktree 有独立文件目录，共享同一个仓库的 Git 元数据。
- 在新会话选 Worktree 和起始分支；Codex 默认从分离的 HEAD 开始。
- 工作树能直接开分支；需要回常用 IDE 时，可以用 Handoff 把会话和改动带回 Local。
- 新环境的依赖、端口和本地专用配置要提前安排，目录分开后仍会共用机器资源。

![Codex 工作区和会话侧边栏](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/worktrees/codex-worktree-two-tasks-parallel.png)

*图片来源：OpenAI Codex 产品页 · 桌面端工作区，2026-12-08。*

## 先拆两个任务，每个只动一片

比如商城页面有两件事堆在今天：一处空状态提示要改文案并加测试，README 要补上本地预览流程。把前者交给工作树 A，把后者交给 B。它们分别碰页面和文档，最后合回来时，也能按两条独立的改动检查。

如果两项需求都要重写同一个公共组件，先用一条会话决定组件接口，再让另一条接文档或测试。工作树可以隔开本地写入，两条改动若落在同一文件的同一段，合并时仍可能冲突。拆分任务时把「哪些文件或目录可以动」写进开头，能少一次人工整理补丁。

## 两次新会话，把主目录留给自己

1. 打开 ChatGPT 桌面端的 Codex，在同一个 Git 项目里新建会话。输入框下选择 Worktree，选择你希望的起始分支，有本地环境时一并选上。
2. 给 A 一个窄任务，比如「只改空购物车的按钮文案和对应测试，结束时给出运行的测试命令」。发送后，应用会为会话创建工作树。
3. 另开一条新会话，同样选择 Worktree，给 B 一个独立任务，比如「更新 README 的本地预览步骤，依据现有脚本，列出命令对应的文件」。
4. 想读文件时，在会话顶部点 Open，用 IDE 打开该工作树；也可以在它的集成终端里运行 `git status --short` 和 `git diff --stat`，先看改动指向哪些文件。

如果起始分支选的是带本地未提交改动的当前分支，官方说明 Codex 会将这些改动应用到新工作树。两个任务想从齐整的基线出发，就明确选合适的起点。否则两边都可能带进你手里那一半重构，改动边界就很难一眼分清。

![Codex 编辑文件与审阅界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/worktrees/codex-worktree-two-tasks-review.png)

*图片来源：OpenAI Codex 产品页 · 改动审阅，2026-12-08。*

## 依赖装不上，先看启动目录

新检出有 Git 追踪的文件。像依赖目录、本地配置和缓存这种忽略项，往往只在你平时用的目录里出现。依赖安装和初始化可以写进 Local Environment 的设置脚本，项目用锁文件固定版本时，就沿用项目已有的安装命令。

少量 Git 忽略的开发配置确实需要复制时，可在仓库根目录用 `.worktreeinclude` 精确列出路径，比如只含测试开关的 .env.test.local。该机制适用于桌面端本地托管工作树。模板已经够用的项目，可以让脚本从模板建立配置。

端口也容易撞车。两边都启动默认端口时，后开的进程可能失败，或者你在浏览器里读到前一条会话的页面。最简单的办法是一个任务只跑单测；两边都要开预览时，可以分别监听 3000 和 3001，把各自的 URL 写回会话。

## 收尾有两条路，先选改动最后住哪儿

| 你打算在哪继续 | 界面里选哪项 | 常见用途 |
| --- | --- | --- |
| 留在该工作树 | Create branch here | 直接在独立目录里复跑测试和提交 |
| 回常用 IDE 和本地服务 | Hand off → Local | 用现有调试器继续修改或跑集成测试 |

默认是 detached HEAD，也就是当前检出指向提交，尚未挂在一个普通开发分支上。准备长期保留 A 的改动，可以在 Worktree 里创建分支，再按项目的习惯提交。B 只需要在常用编辑器扫两眼，就可以先看本地有没有未提交工作，再走 Handoff。

![Hand off thread to local 对话框](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/worktrees/codex-worktree-two-tasks-handoff.png)

*图片来源：OpenAI Worktrees 官方指南 · Handoff 界面演示，2026-12-08。*

Git 同一条分支只能在一个工作树中检出。假如 A 已把分支留在自己的目录，Local 直接检出同名分支可能报占用。Handoff 会协调检出位置，切过去之后，用 `git status` 和实际目录确认当前站在哪边，再打开熟悉的启动命令。

收尾时还可让两个会话各留三行：改了哪里，哪些命令真的跑过，还有哪一处需要人工决定。你接回来的既有差异，也有把改动写成什么样的上下文；下一次打开同一个会话，还能继续追文件和原因。

临走前可以在每个目录运行 `git worktree list`，把当前路径和分支记下来。第二天想继续修 A，就从对应会话的 Open 回去。只在窄任务里动过两三个文件的改动，重新打开时通常只需要读一遍 diff，就能接着做。

Codex Worktree 最适合一开始就能讲清文件边界的两件事：各自在独立目录里推进，到最后再决定哪条分支值得带回手边。

## 来源

- [OpenAI 官方 Worktrees 指南](https://developers.openai.com/codex/app/worktrees)
- [OpenAI 官方本地环境与设置脚本](https://developers.openai.com/codex/environments/local-environment)
- [OpenAI 官方代码审阅指南](https://developers.openai.com/codex/app/review)
- [OpenAI Codex 产品页](https://openai.com/codex/)
