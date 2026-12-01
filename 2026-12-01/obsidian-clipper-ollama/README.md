---
title: "Obsidian 接上 Ollama，3 行中文摘要和原文一起入库"
date: "2026-12-01"
weekday: "星期二"
slug: "obsidian-clipper-ollama"
category: "ai-tools-practice"
description: "把网页原文、来源链接和本机生成的中文摘要写入同一条 Obsidian 笔记。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/clipper-cover.png"
batch: "noon"
cover_style: "magazine-collage"
---

# Obsidian 接上 Ollama，3 行中文摘要和原文一起入库

浏览器里收藏了二十篇发布说明，下周真要升级时，还得一页页找迁移警告。Obsidian Web Clipper 配上本机 Ollama，可以在剪网页时请模型写三行中文摘要，同时把提取的正文和链接存进同一条笔记。以后从摘要跳回原文，版本号和命令都有出处。

## 要点速览

- Web Clipper 负责抓取网页并写入 Obsidian，Interpreter 默认把整页 HTML 和提示交给所选模型，也能用 Context 指定输入。
- 用 `{{url}}` 和 `{{content}}` 保存来源与正文，只让模型整理需要理解的内容。
- Ollama 可以在本机处理摘要，浏览器扩展需要获得访问本地服务的权限。
- 用一套模板先处理公开发布说明，再推广到论文摘要、产品文档或技术文章。

![Obsidian Web Clipper 的网页剪藏面板界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/clipper-safari.png)

*图片来源：Obsidian Web Clipper 官方仓库，网页剪藏界面，访问于 2026-12-01。*

## 第一步：先把网页装进笔记库

安装 Obsidian 和官方 Web Clipper 浏览器扩展，建一个 `Inbox/Web` 文件夹。打开一篇公开发布说明，点扩展图标、挑选保管库，再点 Add to Obsidian。先用默认模板试一次，确认从浏览器点一下就能在正确保管库里看到笔记。

再去扩展设置新建模板，把笔记名设成 `{{title}}`，保存位置设成 `Inbox/Web`。新增一个名为 `source` 的属性，值填 `{{url}}`。标题和网址都能直接从页面拿到，发布日期同样可试用 `{{published}}`，但有些网页没有提供对应元数据，空着就好。

源链接尤其值得单独存一份。三个月后搜索“弃用”时，你可能只看到一条旧笔记。点开来源便能分清是在读当时的发布说明，还是后来已经补过勘误的文档。

| 信息 | 从哪里来 | 放在哪里 |
| --- | --- | --- |
| 标题、网址 | Clipper 的预设变量 | 笔记名、来源属性 |
| 变更、影响、下一步 | 本机模型生成三行 | 笔记开头 |
| 网页正文或选区 | Clipper 提取 | 笔记下半部分 |

![Obsidian Web Clipper 在 iPad 上的剪藏界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/clipper-ipad.png)

*图片来源：Obsidian Web Clipper 官方仓库，iPad Safari 上的普通网页剪藏示例，访问于 2026-12-01。*

## 第二步：给浏览器接一台本地模型

扩展设置里启用 Interpreter，点 Add provider 选 Ollama，再点 Add model。显示名可以自取，Model ID 要和 Ollama 里的名字一致。下面用 `qwen2.5:3b` 举例。Ollama 模型页列出的下载大小约 1.9 GB，实际运行还需要额外的内存。

以 Chrome 和 Bash 为例，安装 Ollama 后，先退出已运行的 Ollama 应用或服务，再用下面的命令启动它。其他浏览器可参考官方帮助换成相应扩展协议。后面的命令在另一个终端执行。

```bash
OLLAMA_ORIGINS='chrome-extension://*' ollama serve
```

```bash
ollama pull qwen2.5:3b
ollama list
```

把服务留在本机。在扩展中挑好模型，再打开一页公开文档试跑。遇到 403，常见原因是正在监听的旧进程没有带扩展来源配置。模型找不到时，用 `ollama list` 对比模板里选择的模型名，尤其留意冒号后的标签。

机器一时跑不动时，可以先换更小的模型，把 Context 缩到选中的几段，再对比第一行有没有抓到关键变更。下载体积、运行内存和长文速度是三件事。可以先用 `ollama ps` 观察实际加载了哪一个模型，再返回剪藏面板。第一次拿十几页网页来试，很难立刻分清到底卡在哪。

![Obsidian Web Clipper 的模板编辑界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/clipper-highlight.png)

*图片来源：Obsidian Web Clipper 官方仓库，模板编辑界面，访问于 2026-12-01。*

## 第三步：让三行摘要能直接拿来用

在模板的 Note content 中，先放提示变量，再放原文。发布说明的三行可以分别回答“改了什么”“谁会受影响”“下一步做什么”。让模型遇到没有说清的地方写“原文未说明”，比让它把每格都填满更好用。

```markdown
## 三行摘要
{{"仅依据给定内容，用中文分三行写出变更、影响对象和下一步。保留原文版本号。没有依据就写原文未说明。"}}

## 原文
{{content}}
```

打开扩展面板，选择配置好的 Ollama 模型，点 Interpret。看过摘要行数、版本号和影响范围后，再点 Add to Obsidian 保存。起步时，建议专挑一篇短发布说明。把版本号和范围与原文对一遍，读者最容易误用的往往是“哪个版本开始”或“是不是所有人都受影响”，而这正是摘要中最值得保留的限定词。

网页很长时，可以在模板的 Context 字段填 `{{content|slice:0,1000}}`，让模型只处理开头最多一千字符。要是关键的迁移说明埋在底部，就先用鼠标选中那几段，再把 Context 改成 `{{selection}}`。有选区时，`{{content}}` 也可能优先使用选区。想同时保留整篇，可以另存一份完整剪藏，或者取消选区后用页面选择器为模型提供指定段落。

同一份模板也能用来读论文。把问题换成“研究对象、主要发现、重要局限”，仍保留链接和可回看的原文。网页如果没提实验规模，笔记就把这个问题留着，等打开论文再补。用本机模型生成摘要时，也应留意保管库原有的同步设置，笔记写入本机之后仍可能按你的设置同步。

把重复摘录交给模型，把来源和原句留在笔记里，下次真正要用这条信息时，三行就能带你回到正文。

## 来源

- [Obsidian Web Clipper 官方产品页](https://obsidian.md/clipper)
- [Obsidian 官方帮助：Interpreter 与 Ollama](https://obsidian.md/help/web-clipper/interpreter)
- [Obsidian 官方帮助：模板变量](https://obsidian.md/help/web-clipper/variables)
- [Ollama 模型库：Qwen2.5](https://ollama.com/library/qwen2.5)
