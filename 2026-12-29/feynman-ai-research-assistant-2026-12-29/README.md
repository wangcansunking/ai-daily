---
title: "Feynman 破 1 万星：AI 读论文，结论能溯源"
date: "2026-12-29"
weekday: "星期二"
slug: "feynman-ai-research-assistant-2026-12-29"
category: "github-trending"
description: "用两篇结论相反的论文做对照，找出计时差异，再沿 DOI 追查更正记录。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261229-feynman.png"
batch: "noon"
cover_style: "minimal-still-life"
---

# Feynman 破 1 万星：AI 读论文，结论能溯源

让 AI 找几篇证明「写代码更快」的论文，它交回一串链接。可你打算用这句话说服团队买工具，同事只问了一句，快的是写完一道题，还是把一个功能交到用户手里？

## 要点速览

- 开源 AI 研究助手 Feynman 登上 GitHub TypeScript 日榜第 13，今日新增 238 星。
- 可以搜论文、读本地 PDF，把分歧写进对照表，沿着引用回到原文。生成稿不能代替同行评审或系统综述。
- v0.5.90 会查撤稿和更正记录，查不到记录也不能断言未撤稿。最新的 v0.5.92 只恢复了 Shift+Enter 换行。
- 编辑部未安装实测。下文按项目文档演示提问方法，单次研究费用未取到。

## 同一句「更快」，可能量了两件事

假设一项研究让参与者从零写一个函数，计时到测试通过。另一项研究跟踪开发者在熟悉的仓库里修问题，读旧代码、等人评审、返工都算时间。

即使前者省时，后者费时，两组结果也完全可能同时成立。要判断自己的团队更像哪一组，得翻回方法一节，弄清作者从哪一秒开始计时。

这正是读一堆 PDF 最费劲的地方。搜索页按相关性列论文，论文按作者自己的思路写。读者却想横着读，一次只盯所有论文里的同一个问题。

Companion 把这个动作做成了终端命令。Feynman 基于 Pi 和 alphaXiv，能查找学术资料、读取文件，再把不同来源对同一问题的回答放到一起。

![Feynman 仓库主页](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-feynman-github-repository.png)

*图片来源：GitHub。*

北京时间 12 月 29 日 07:07，仓库有 10,910 星、1,150 个 fork。GitHub 的 TypeScript 日榜把它排在第 13 位，今日新增 238 星，本周新增未取到。

## 先拿两篇熟悉的论文试一遍

不妨挑一篇你读过、另一篇结论似乎相反的论文。这样，模型漏掉了限制条件，你有机会当场认出来。下面是一个示范问题，前面的两项研究也是假设情形。

1. 在交互界面先写好 `/compare`，后面列出两篇论文的 arXiv 编号。也可以先给主题，让它去找材料。
2. 在同一条消息里写明要求「按参与者经验、任务、计时起止点、通过标准分列。每格附原文依据。只有摘要的，标明只读到摘要。」
3. 如果还想调整比较项目，发送前再加一句「先把计划给我，等我确认再继续」。默认情况下，助手简述计划后就会往下跑。

![Feynman 工作流示意图：公开论文和本地 PDF 并排比较后回查结论出处](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-feynman-flow.png)

*图片：Codex 生成的示意图。*

范围大时，研究助手负责收集材料，另一个助手检查来源、补上引用。结果保存在 outputs 目录里，文件名以 `-comparison.md` 结尾，可以直接用文本编辑器改。

拿到表格，先读最影响决定的那一格。比如「交付用时」下面如果引用的是测试通过时间，就把列名改回「测试用时」，交付那一格留空。

同事再发来一篇论文，你可以把这组列名连同原来的比较要求一起交给助手。哪怕新论文的结论特别抢眼，也得先交代它量的是哪一段时间。

如果连该读哪两篇都不清楚，可以从 `/lit` 开始。它会整理共识、分歧和待解问题，另外留一份以 `.provenance.md` 结尾的记录，列出采纳和舍弃的来源。

这份记录适合交给下一个接手的人。比如发现重要论文没出现在正文里，可以先查它有没有被搜到、是否列在舍弃清单里，再决定补哪一轮搜索。

## 找到了原文，还得知道后来发生了什么

12 月 20 日，v0.5.86 给网页读取工具增加了读取本地 PDF 的能力。21 日的 v0.5.88 调整了多个助手并行工作的方式，也改进了按模型查看用量的功能。

12 月 24 日的 v0.5.90 更值得留意。核对助手会拿论文的永久标识符 DOI 到 Crossref 和 OpenAlex 查询撤稿、撤回、移除或更正记录。

一篇论文可能仍然能下载，作者后来却改过表里的数字。发现更正，先点开通知，分清改的是作者单位还是你打算引用的那一列。没查到记录，也不能据此认定论文未撤稿。

12 月 28 日 22:48 发布的 v0.5.92 只恢复了 Shift+Enter 换行。

![Feynman 恢复换行快捷键的 v0.5.92 发布页](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-feynman-github-release-v0.5.92.png)

*图片来源：GitHub，2026-12-28。*

## 已经有研究工具，值得再装一个吗？

| 手里的任务 | 可以从这里开始 |
| --- | --- |
| 结合网页和上传文件写报告 | ChatGPT 深度研究，先调整研究计划 |
| 手机上临时追问一条消息 | Perplexity，顺着答案打开来源 |
| 围绕一组讲义反复学习 | NotebookLM，把资料做成音频概览 |
| 按统一条件筛论文、抽取变量 | Elicit 的系统综述流程 |
| 用同一套问题反复比论文 | Feynman，保留可编辑的对照表和来源记录 |

Google 的帮助页使用 Gemini Notebook 这个名字。NotebookLM 也能在网上做深度研究，把报告和找到的材料放回笔记本。只想围绕资料问答，留在浏览器里就很方便。

![Google NotebookLM 的 Deep Research 入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-feynman-google-notebooklm.png)

*图片来源：Google 官方博客，2025-11-13。*

如果要把文献对照表跟实验笔记放在同一个文件夹，交给同事接着改，Feynman 的本地文件就派得上用场。代价是得自己管运行环境和模型。

## 从安装到第一份文件

- 官方独立包自带 Node。走 npm 路线需要 Node ≥22.22.0，运行 `npm install -g @companion-ai/feynman@latest`。Windows 还需要 Bash。
- 运行 `feynman setup`，可填自己的 OpenAI 或 Anthropic API Key，用符合条件的 ChatGPT、Claude（如 Max）或 Copilot 账号登录，也可接本地模型。
- 在项目目录运行 `feynman`。遇到登录或环境问题，用 `feynman doctor` 排查。

项目代码采用 MIT 许可，调用模型和获取论文全文各有条件。单次研究费用未取到。选云端模型前，先弄清手里的未公开文稿能否发给服务商。

项目文档还提醒，小模型或过短的上下文可能让助手聊完就停，没往目录里写文件。编辑部未安装实测，建议先用公开材料跑个小问题，打开输出文件读一遍。

一张有出处的对照表依然代替不了同行评审或系统综述，但它能帮你把「写代码更快」改成一句说得清谁在什么任务上省了时间的话。

## 来源

- [Feynman 仓库](https://github.com/Companion-Inc/feynman)
- [GitHub TypeScript 日榜](https://github.com/trending/typescript?since=daily)
- [v0.5.92](https://github.com/Companion-Inc/feynman/releases/tag/v0.5.92)
- [v0.5.90](https://github.com/Companion-Inc/feynman/releases/tag/v0.5.90)
- [v0.5.88](https://github.com/Companion-Inc/feynman/releases/tag/v0.5.88)
- [v0.5.86](https://github.com/Companion-Inc/feynman/releases/tag/v0.5.86)
- [来源对照](https://raw.githubusercontent.com/Companion-Inc/feynman/3e3d6e558b3533ad91785dcd4b45514f71435c7b/website/src/content/docs/workflows/compare.md)
- [文献综述](https://raw.githubusercontent.com/Companion-Inc/feynman/3e3d6e558b3533ad91785dcd4b45514f71435c7b/website/src/content/docs/workflows/literature-review.md)
- [安装](https://raw.githubusercontent.com/Companion-Inc/feynman/3e3d6e558b3533ad91785dcd4b45514f71435c7b/website/src/content/docs/getting-started/installation.md)
- [模型配置](https://raw.githubusercontent.com/Companion-Inc/feynman/3e3d6e558b3533ad91785dcd4b45514f71435c7b/website/src/content/docs/getting-started/setup.md)
- [ChatGPT 深度研究](https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt)
- [Perplexity](https://apps.apple.com/us/app/perplexity-ask-anything/id1668000334)
- [Google 帮助](https://support.google.com/notebooklm/answer/16215270?hl=en)
- [NotebookLM 深度研究](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-deep-research-file-types/)
- [Elicit](https://elicit.com/solutions/systematic-review)
