---
title: "VS Code Agent Skills 用 2 个文件写周更"
date: "2026-11-30"
weekday: "星期一"
slug: "vscode-agent-skills"
category: "ai-tools-practice"
description: "把发版说明的范围、模板与交付约定存进仓库，让团队一键调用。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/11/vscode-agent-skills.png"
batch: "noon"
cover_style: "editorial-still-life"
---

# VS Code Agent Skills 用 2 个文件写周更

每周写发布说明，最费劲的常常是把同一句要求重输五遍：用中文、分三栏、每条附 PR、拿不准就标出来。VS Code 的 Agent Skills 能把这套操作存进仓库，下一次在聊天框里只用输入一个名字和比较范围。再配一份 Markdown 模板，同事换电脑打开项目，也能沿用一样的格式。

## 要点速览

- Copilot harness 的项目技能目录是 `.github/skills/`，每个技能一个文件夹，入口叫 `SKILL.md`。
- 用一个描述明确的技能处理每周发布说明，让它读取有限范围内的提交，然后按模板输出。
- 从版本库取事实，从模板取结构。PR 号看不到就留空，提交标题含糊就写待确认。
- 旧 `.prompt.md` 文件仍属于 Local harness 的手动快捷命令。微软文档给出的迁移路径是把重复任务写成 Skill。

![VS Code Agents 的自定义入口与编辑器](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/vs-agents-window-customizations.png)

*图片来源：微软 VS Code Agent Customizations 官方文档（取图），2026-11-30。*

## 第一步，把发布说明拆成两个文件

在仓库创建 `.github/skills/release-notes/`，里面放 `SKILL.md` 和 `template.md`。前者说明何时用、从哪里读、读完怎么交付。后者只留用户看得懂的三个标题，例如「新功能」「修复」「升级提醒」。某个分类没有内容时，模板可以约定跳过，而不是让模型硬补三条。

在 `SKILL.md` 的 YAML 头写 `name: release-notes`，让名字与目录一致。`description` 同样必填，可以用一句完整的话：“根据指定 Git 提交范围生成中文发布说明。仅在用户明确要求起草发布说明或版本更新记录时使用。” 如果团队希望每次手动点选，在头部加 `disable-model-invocation: true`，技能仍可以在聊天里显式调用。

![VS Code Skills 页的工作区新建入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/vs-create-skill.png)

*图片来源：微软 VS Code Agent Skills 官方文档（取图），2026-11-30。*

不想手动建文件，也可以打开 VS Code 命令面板，运行 **Chat: Open Customizations**。进 Skills 页，在 Workspace 旁新建技能。官方文档里的入口取决于选中的 harness。创建完成后，在文件树确认它落在团队打算提交的目录里。

## 第二步，给助手一个窄小的任务

技能正文只需要几条约定。让调用者给出两个边界，例如上一个版本 tag 与当前 HEAD。缺少边界时，先请用户补充。边界齐全后，可让助手用 `git log --oneline v1.8.0..HEAD` 读取对应提交。这里的 tag 是示例，替换成仓库中的实际版本即可。

在技能正文里用 `[模板](./template.md)` 指向模板，告诉助手照它排版，只输出草稿和待确认项，给每条能追踪的变更附上提交短哈希。提交信息如有 PR 号，可以保留；遇到模糊的信息，例如“fix export”，就引用提交并等同事补业务描述。生成过程中不提交文件、不写 tag，也不用替你发公告。

模板还可以放一个短例子：“修复 CSV 导出在日期为空时中断（示例提交 `abc1234`）”。把它写明为示例。这样助手知道一条说明的颗粒度，也知道不能把演示条目拿去填充真稿。等大家统一叫法，只需要改模板和必要的规则。

| 文件或入口 | 装进去的内容 | 适用场景 |
| --- | --- | --- |
| `SKILL.md` | 启用条件、输入范围、交付动作 | 一类经常重复的任务 |
| `template.md` | 标题、格式和短示例 | 团队共享一套输出样式 |
| 仓库级自定义指令 | 全局命名和工程约定 | 适用于不同开发任务 |

## 第三步，在一条小分支上跑两次

打开仓库，新建一次 Copilot 聊天。在输入框键入 `/`，找 `release-notes`，加上一个只有几条真实变更的范围。如果历史里没有合适的 tag，可以直接给起止提交。第一次得到的草稿，最好能把一条用户可见修复和一条内部重构分开，说明哪些信息仍需要人补齐。

第二次换个只有内部整理的范围。看看它是否自然省掉三栏里空着的部分，有没有把目录重命名夸成新功能。如果没有任何面向用户的变化，一句“本范围内没有明确的用户可见变化”已经够用。让模型在材料少的时候写得短，常比加更多文风指令有效。

技能没出现在菜单里，就回到目录名和 YAML 的 `name`。官方要求两者一致，名字用小写字母、数字和连字符。再确认当前项目已经正确打开、所选 harness 支持这个位置。显式调用能出现后，再决定是否允许模型自动匹配。对于发版任务，手动选择范围通常更顺手。

## 还在用旧提示词文件？先搬最常用的一个

![VS Code Local 聊天里的旧提示词推荐](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/vs-prompt-file-recommendations.png)

*图片来源：微软 VS Code Prompt files 官方文档（取图），2026-11-30。*

这张图是微软文档中的旧版 Local 提示词推荐界面。按当前文档，`.prompt.md` 只能在 Local harness 的聊天里运行，Local 已进入弃用流程，官方文档列出的移除月份为 2027 年 2 月。新建团队工作流，可以直接从 Copilot harness 的 Skills 开始。迁移现有提示词时，先把任务正文与模板搬过去，再补齐技能的名称和触发描述。若原文件指定了 `agent`、`model` 或 `tools`，迁移后要重新处理这些依赖，内置转换会省略这些字段。

差异在下一次协作时最明显：同事切到新分支，调用同一个技能，用自己的版本范围和提交内容，就能起草格式统一的说明。将来模板加一栏「数据迁移」，改动也会跟着仓库进入下一次发布。

把发布说明的写法存成两个文件之后，每周需要重新提供的，就只剩这次到底发了哪些改动。

## 来源

- [VS Code 官方文档：Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [VS Code 官方文档：Agent Customizations](https://code.visualstudio.com/docs/agent-customization/overview)
- [VS Code 官方文档：Prompt files](https://code.visualstudio.com/docs/agent-customization/prompt-files)
- [VS Code 官方文档：迁移已有自定义项](https://code.visualstudio.com/docs/agent-customization/migrate-customizations)
