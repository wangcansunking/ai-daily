---
title: "Obsidian + Ollama，用 3 张卡把访谈做成可回溯纪要"
date: "2026-11-29"
weekday: "星期日"
slug: "obsidian-canvas-ollama"
category: "ai-tools-practice"
description: "用 Obsidian Canvas 管理来源，交给 Ollama 本地模型压缩，手动回写。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/11/obsidian-canvas-ollama.png"
batch: "noon"
cover_style: "cinematic-scifi"
---

# Obsidian + Ollama，用 3 张卡把访谈做成可回溯纪要

三段访谈各说各话，周五下午却要交一页纪要。光让 AI 总结，它很容易把一位用户的猜测写成三个人的共同结论。用 Obsidian Canvas 摆出原始资料，用 Ollama 的本地模型只处理选中的片段，可以让每句话沿着来源回到记录里。

## 要点速览

- 用 Obsidian Canvas 把三段访谈摆成三张卡，给每段附上简短编号与日期。
- Ollama 运行本地 `qwen2.5:3b`。官网给出的这一档下载体积约 1.9 GB，运行内存还受上下文和设备影响。
- 让模型按“候选结论、来源、分歧”交稿，再手动把可用内容放回 Obsidian。

## 先摆三张卡，让素材自己站住

假设你正在评估团队的每周发布流程。三位同事都说发布慢，原因却各不相同。

- 访谈甲说等反馈久，审批容易耽误时间。
- 访谈乙说合并后才发现文档缺页。
- 访谈丙说真正卡住的是没人确定当班负责人。

在 Obsidian 设置的核心插件中开启 Canvas，新建画布，把现有三篇 Markdown 笔记拖进去。还没整理的口述，可以在画布底部添加文字卡，之后通过右键的“转换为文件”保存为独立笔记。让三个来源分别待在各自卡片，今后修改一篇访谈时还能回到原处。

![Obsidian Canvas 中的文字卡、图片卡和连线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/29/canvas-canvas-hero.png)

*图片来源：Obsidian Canvas 官方产品页界面截图（取图），2026-11-29。*

每张卡开头补三个短字段：资料编号、记录日期、对象角色。用“访谈甲”“访谈乙”这一类的名字就够，内容保留原话与自己的观察之间的区别。画布上再留一块区域给纪要草稿，连线指向支撑它的记录，遇到冲突就把两张来源同时摆在旁边。

想把流程复用到下一周时，文字卡用来放临时提问，已有笔记照常从资料库拖进来。Canvas 保存为开放的 JSON Canvas 格式，普通笔记仍是可单独打开的 Markdown。分开保存对以后独立引用、移动项目资料都更方便。

## 把三段关键材料交给本地模型

装好 Ollama 并让服务处于运行状态，在终端输入 `ollama run qwen2.5:3b`。首次取得模型需要网络。打开交互会话后，只复制三张卡里直接相关的段落，长度控制在你读得完、能回到原文的位置。模型不用看到一整季的访谈背景。

![Obsidian Canvas 曲奇笔记示例的多个资料区](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/29/canvas-obsidian-canvas-cookies.png)

*图片来源：Obsidian Canvas 官方曲奇示例截图（取图），2026-11-29。*

给模型的任务可以这样写，三段材料换成当天的摘录。Obsidian 和 Ollama 在这套流程里由你手动交接，第一次上手无需额外装连接插件。

> 根据三段材料写最多三条候选结论。每条用“结论｜来源编号｜原句”输出。某条只有一个人提到，就写“单一观察”。两段说法冲突时，分别写下两种说法。材料缺少的数字留空。材料如下：访谈甲〔摘录〕、访谈乙〔摘录〕、访谈丙〔摘录〕。

| 模型交回来的内容 | 画布上放哪里 | 可以接着做什么 |
| --- | --- | --- |
| 多份材料指向同一阻塞 | 纪要候选区 | 链接原话，再压缩成一句 |
| 只有一位提到的细节 | 单一观察区 | 下轮补一个具体问题 |
| 原因互相冲突 | 分歧区 | 把两张卡拉近，保留各自条件 |

模型可能把“有时要等一天”改成“平均延迟一天”。看到这种量化措辞，凭来源编号回到原文，把说法收回到“这位受访者说有时等一天”。有直接引语时也要和原文对齐，尤其留意语气、限定词和口误转写。

## 把纪要带回画布，留下开放问题

![Obsidian 官方帮助资料库的分组与跨区连线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/29/canvas-demo-help-vault.png)

*图片来源：Obsidian Canvas 官方帮助资料库示例截图（取图），2026-11-29。*

1. 新建一张纪要卡，放三句最能代表材料的发现。每一句旁边写来源编号，把卡片连到涉及的记录。
2. 把冲突单独写成两行。比如“开发认为审批最慢，运营认为找负责人最慢”。下一轮访谈优先追问发生在哪一步，以及双方看到的是哪一批发布。
3. 需要发给同事时，把定稿转成笔记。正文按“发现、分歧、下一步”排，保留链接或引用编号。留在画布上的卡片依旧可以调整，作为下次讨论的入口。

这份交接适合每周都做的阅读简报、访谈纪要和需求复盘。最费时间的地方往往还在选材料，但这个动作压缩了上下文，也强迫写作者建立每段与来源的关系。只有三张卡时，拖动和连线的成本很低，可以大方丢掉用不上的临时分类。

资料更多时，先按一次会议或一个问题分组。把每组压成几条带来源的陈述，再跨组对照。小模型面对长段落、表格和日期时容易混淆，把金额、页码、负责人这类关键字段抄回人工稿更省事。使用明确的本地模型标签时，推理走本地，Obsidian 的同步设置仍按你自己的版本和配置运作。

还可以保留一张“交付范围”卡，记下这份纪要包含哪三次访谈和哪一天之后的反馈。有同事拿出第四段材料时，把卡片加进去并注明日期，再决定哪条陈述需要改写。这样每周都能继续积累资料，旧纪要仍能解释当时的判断。

遇到同一个词在三场访谈里意思不同，可以专门加一张术语卡。比如“发布完成”在开发侧指合并上线，在运营侧指文档和群通知都发出。先写清各自定义，下一轮整理时，模型才能把两种完成时间放回对应的语境。

**让模型负责压缩，让 Canvas 保留上下文，纪要才经得起下一轮讨论。**

## 来源

- [Obsidian Canvas 产品页与界面演示](https://obsidian.md/canvas)
- [Obsidian Canvas 官方帮助](https://obsidian.md/help/plugins/canvas)
- [JSON Canvas 格式](https://jsoncanvas.org/)
- [Ollama 快速入门](https://docs.ollama.com/quickstart)
- [Ollama 模型目录的 Qwen2.5 3B](https://ollama.com/library/qwen2.5:3b)
