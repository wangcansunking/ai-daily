---
title: "Claude Code × VS Code，3 步把小修复收进一个 diff"
date: "2026-12-02"
weekday: "星期三"
slug: "claude-vscode-small-fix"
category: "ai-tools-practice"
description: "用带行号的引用、可批注的计划和逐块 diff 完成一项边界清楚的代码修复。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261202-claude-vscode-cover.png"
batch: "noon"
cover_style: "editorial-still-life"
---

# Claude Code × VS Code，3 步把小修复收进一个 diff

给 Claude Code 丢一句“把空搜索修一下”，等你回过神，它可能已经碰了路由、缓存和三份快照。把这次修复放进 VS Code，可以用行号圈出入口，让它先在编辑器写计划，再逐块决定哪些改动留下。装好扩展后，引用、计划和审查都在编辑器里完成。

## 要点速览

- 选中代码后按 Option+K 或 Alt+K，把带行号的文件引用塞进提示框。
- 用 Plan 模式先拿到可批注的 Markdown 计划，适合涉及调用方或测试的修复。
- 切到 Manual 执行，VS Code 会显示文件修改前后的对照。较新版还支持逐块接受或拒绝。
- Git 分支负责保留最终提交，扩展里的 checkpoint 适合回到本次对话的某个编辑点。

![Claude Code 在 VS Code 编辑器侧边栏](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/claude-panel.jpg)

*图片来源：Anthropic Claude Code 官方 VS Code 文档，扩展侧栏界面，访问于 2026-12-02。*

## 第一步，把三句话和几行代码交给它

在 VS Code 1.94.0 或更新版本装上 Anthropic 的 Claude Code 扩展，用付费 Claude 订阅或 Claude Console 账户登录。打开一个有测试的练习仓库。在项目根目录开小分支，先看一下 `git status --short`。已有编辑可以先按你的习惯保存好，后面才能清楚地分辨自己和 Claude 各写了哪些行。

假设页面在输入空格时仍然发起搜索。打开处理输入的函数，选中构造请求的几行，按 macOS 的 Option+K，或 Windows/Linux 的 Alt+K。扩展默认会读取选区，这组快捷键还会把带文件路径和行号的引用插进提示框。还知道相关测试文件的话，再用 @ 加上它。

![Claude Code 提示框引用 VS Code 选中行](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/claude-reference.png)

*图片来源：Anthropic Claude Code 官方 VS Code 文档，选中行与 @ 引用截图，访问于 2026-12-02。*

可以直接写：“全空白查询应该沿用空字符串的行为。请顺着选中的函数找到触发请求的位置，先用一个断言描述现有问题。保留非空查询的行为，优先在当前模块解决。”工单里若已经讲清楚空查询要返回什么，把那个动作也补进去。

引用给了 Claude 一个起点。它要从这里读到调用方，才能弄明白空结果、清空历史搜索和取消正在执行的请求是不是一回事。你写得越具体，就越少收到一段围绕假设绕圈的回复。对更大的仓库，先给入口文件和最贴近的测试，比把整个目录交给对话框省上下文。

## 第二步，让计划在代码旁边打开

点提示框底部的权限模式，选 Plan。Claude Code v2.1.280 起也可以键入 `/plan`。扩展会把计划作为 Markdown 文档在编辑区打开。你可以直接在有分歧的那一行留评语，例如“不要在公共 HTTP 客户端改行为，空白查询只在搜索入口折叠”。

有三件事最好在动手前谈清楚：改哪个入口、哪条原有路径要保留，以及新测试要触发什么。比如原先输入全空白还会调用 API，新测试就应当说清楚“没有请求”，而非只是“返回空数组”。后者即便通过，也可能没拦住请求。

| 模式 | 何时用 | 编辑器里的表现 |
| --- | --- | --- |
| Plan | 入口多或改动边界还没定 | 先给可评论的计划 |
| Manual | 希望逐个决定哪些文件改 | 提议修改时显示 diff 并请求确认 |
| Edit automatically | 范围清楚的批量机械改动 | 工作区内的多数编辑可自动进行 |

计划如果给了两种改法，让 Claude 解释它们对调用方的影响。比如在组件里加判断容易读懂，但同一个请求函数还有命令面板调用；若产品希望两个入口一致，判断放置位置就值得斟酌。答案明确后再让它动手，往往能省掉一轮整文件回退。

## 第三步，用 diff 把补丁收成一个提交

执行时选择 Manual，并确认提示框底部显示的是这个模式。Claude 请求编辑文件时，在 VS Code 的并排对照里看原始和拟改内容。版本达到 v2.1.275 后，支持的 diff 还会在改动块旁提供逐块接受或拒绝。大于 100 处改动的 diff 只提供整文件操作。

![Claude Code 的拟议修改和文件编辑许可](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/claude-diff.png)

*图片来源：Anthropic Claude Code 官方 VS Code 文档，拟议编辑和文件许可截图，访问于 2026-12-02。*

先留住修输入判断的代码和能复现问题的测试。如果它顺路改了整个文件的格式，拒绝那一块即可。逐块接受会标记已审查，逐块拒绝会撤掉该处提议。最后确认整个文件，再让 Claude 跑项目的搜索测试，自己也打开终端检查 `git diff`。补丁应同时覆盖空字符串、全空白和一条正常查询，让下一位读提交的人能看见行为边界。

发现方向错了，可以把鼠标悬停到之前的消息上，用 rewind 菜单回退 Claude 跟踪的文件修改，也可以只分叉会话，或同时分叉并回退。Git 仍负责保留可提交历史。涉及终端写文件等扩展无法完整追踪的操作时，回到 Git 查看实际工作区状态。

如果扩展未展示逐块按钮，先确认版本和改动数量。遇到跨度太大的改动，可以要求它先单独提交测试补丁的建议，再给实现。面板里连续看两个小 diff，比在一张横跨多个目录的大图里找无关格式调整轻松得多。

这套流程最适合已有明确行为的微改动。遇到需求还摇摆的任务，把那句用户可见的效果定下来再写计划；碰上纯拼写修正，选中一行让它给出改法就可以。每次都省下来的，是在同一个窗口里反复解释“我指的是哪几行”的时间。

从一条有行号的引用开始，用一份能批注的计划决定范围，再用 diff 留下愿意提交的代码。

## 来源

- [Anthropic Claude Code 官方 VS Code 指南](https://code.claude.com/docs/en/vs-code)
- [Anthropic Claude Code 权限模式](https://code.claude.com/docs/en/permissions)
- [Anthropic Claude Code Checkpointing](https://code.claude.com/docs/en/checkpointing)
