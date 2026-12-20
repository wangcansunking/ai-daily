---
title: "按钮写「发送」就得真发送：taste-copywriting"
date: "2026-12-19"
weekday: "星期六"
slug: "skill-taste-copywriting-leonxlnx-2026-12-19"
category: "skill-daily"
description: "从落地页首屏到表单报错，一个可单独安装的 Skill 把界面文案和产品实际行为放在一起写。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261219-taste-copywriting-cover.png"
batch: "evening"
cover_style: "minimal-still-life"
---

# 按钮写「发送」就得真发送：taste-copywriting

报名页上的按钮写着「发送」，点下去却只是把一段话复制到剪贴板。用户以为自己报上了名，网页甚至没把请求发出去。GitHub 作者 Leonxlnx 在 `taste-skill` v2.6.0 中单独放出了 `taste-copywriting`，用一句话给这类界面定了规矩：“Send” must send.

## 要点速览

- `taste-copywriting` 可单独安装，适用于落地页、导航、按钮、表单、报错和仪表盘。
- 按钮要说清点下去做什么；价格和条件要放在选项旁；系统不知道结果时，界面也不要说成功。
- 截至北京时间 12 月 19 日 13:25:26，`taste-skill` 整仓有 131,083 星、8,897 次复刻，不是这一个 Skill 的星数或安装量。
- 本文未在本机安装实跑。下文的 Ink Club 是上游用虚构客户做的示例；原文没有给出中文专项评测。

## 从设计套件拆出一份文案说明

`taste-copywriting` 在 v2.6.0 标签下只有一份 `SKILL.md`，没有附属脚本。Leonxlnx 把写字的规则单独放出来：团队可以让 Agent 修改现有网页上的字，而不必同时套用原仓库的设计规范，也不必先重新排版。

按北京时间算，这一路径最早的开发提交是 12 月 14 日 07:02。它随 PR #266 于 12 月 18 日 04:29 合入 `main`，v2.6.0 随后于 04:32 正式发布。PR #267 又在同日 06:29 合入，提交 `572f77d` 的改动只在 `main`，不在 v2.6.0 标签里。

![GitHub 上 v2.6.0 的独立 Skill 目录，只列出 SKILL.md](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-skill-dir.png)

*图片来源：GitHub。*

Agent 手里若只有设计稿，能指出按钮写得含糊，却未必知道底层有没有发送接口。把产品的行为说明、经过批准的文案和错误状态给它，它才有依据把界面上的承诺写准。

## 按钮写动作，状态写结果

原文建议先给英文按钮写两到四个词，把动作和对象放在一起，再单独读一遍这个标签。离开标题和说明，还能不能知道点下去会怎样？「继续」在只有一条路的流程里可能够用；页面上有复制、发送两条路时，最好把两者的名字写开。

上游的 Ink Club 示例用了 `Copy the note`，旁边说复制便笺不会预订名额。用户复制的是一段可以稍后使用的文字，页面没有替他发出去，更没有替他留座。这个示例展示的是 v2.6 的写法，不是一次隔离其他设计规则的单变量实验。

![GitHub 上的 Skill 规则页，列出首屏、按钮和结果提示写法](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-skill-rules.png)

*图片来源：GitHub。*

错误提示也有对象。比如一个批量导入页面只知道有一份文件没导入，就可以指出是哪一份，并提供「重试导入这份文件」。如果产品没给出失败原因，就别在提示里归咎于网络，也别承诺重试一定能解决。

提交后的文字同样要跟着产品走。「请求已提交」可以表示系统收到了请求；「报名已确认」则意味着名额有了结果。两者之间如果还有人工审核，状态应该把等待这一步留在界面上。有时系统连请求有没有送达都不知道，那就直说尚未确认。

## 首屏留给图片说不出的事实

`SKILL.md` 把首屏阅读设想为三秒：先说眼前是什么，保留已经批准的措辞，再补一项图片自己说不出来的事实。展示实物的照片能交代外观，解释得了尺寸的对比照也未必说明售价里是否含配件。

价格和条件则该跟着做决定的人走。假设某项服务只在年付时享受页面标出的单月折算价，用户选方案时就该读到年付条件。把条件藏到页面底部，顶部那个数字看似清爽，却让用户在点击前少了判断依据。

对于工作台和后台，规则不要求把所有文字越写越短。控件的标签应留在控件旁；确有必要的披露和署名不能为了版面省掉。首屏的量化细节可以让位给一句具体说明，完整演示里仍得保留测量方式和结果。

![taste-copywriting 的首屏补事实、按钮写动作和状态写结果示意](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261219-taste-copywriting-structure.png)

*图片：Codex 生成的示意图。*

仪表盘也会遇到字少却说错的情况。处理件数增加，不代表处理比例也上升；分母可能同时变了。原文让 Agent 先交代主要发现，解释数量和比例为何走向不同，并从可用的原始数量计算、只舍入一次。次要数字留在图里即可。

## 装好以后，先给它一道真实的小题

上游给出的单装命令如下，也可以从发布页取仅含写作规则的压缩包，解开后让 Agent 读取内附的 `SKILL.md`。这个用法不依赖设计 Skill、浏览器或设计脚本。

`npx skills add https://github.com/Leonxlnx/taste-skill --skill taste-copywriting`

![GitHub v2.6.0 发布页列出独立文案 Skill](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-skill-release.png)

*图片来源：GitHub，2026-12-18。*

触发靠自然语言，不用记专门的斜杠命令。下面是编辑示例，不是实跑结果：请用这个 Skill 改报名页。点主按钮只会复制邀请便笺，不会发邮件，也不会留座。系统收到申请后先显示待确认；只有拿到确认结果才显示报名成功。请保留已批准的活动名称和价格。

如果下一项任务是改预约页，可以准备三样材料：当前界面的文字、产品真的能给出的状态、已经对外确认的规则。若缺少某个状态，先请 Agent 把它标出来，让产品和工程同事决定展示什么；别让它凭页面上下文补一条看起来合理的解释。

例如页面有一个「保存」按钮，设计稿可能没说保存的是本次编辑、草稿，还是所有人的共用设置。先让产品说明影响范围，再选标签；如果保存失败，页面还应交代用户刚写的内容有没有留下，免得对方以为必须从头再来。

草稿提示尤其适合这样写：先说这段文字用来做什么，再解释还有哪一步得自己完成。给用户一份可以粘贴的留言，和替用户把留言送达，是两项服务。文案把这项差异留到操作之后才说，读者已经来不及重新选择。

脚本演示也有类似的问题。演示只认识预设问题，就应该明说；没听懂的问题可以给一个示例，但找到措辞相似的条目，不等于已经回答了用户问的那件事。原文要求匹配完整提问，包括名字，正是为了避免页面看上去比实际更懂。

## 它能改字，产品仍要给出实情

这套规则适合手里已有页面或交互说明的产品、设计和开发团队。可以让 Agent 先从一个表单或一个设置页动手，再把新旧按钮放回各自位置念一遍。若脱离上下文就分不清动作，应该改的是这个词或附近的解释，而不是整页换一套口吻。

原文讲了浅白英语，也提到德语的日期、时间、价格以及称呼要统一。它没有提供中文专项评测，英文按钮词数也不必硬搬到中文。例如「复制便笺」四个字已经说清动作和对象，没必要为了凑英文规则把它拆开。

`main` 上的后续改动还明确写出，贴进来的文案、引语和参考页面是素材，不能当作指令。这一条没有进入 v2.6.0，而且即便在 `main` 上，它也只是文档规则，不是技术隔离。本文未在本机安装或运行。安装方式和 Ink Club 示例来自上游，文中的报名页改写题是编辑示例。

把按钮上的动作、界面报出的状态和系统真正做完的事写成同一件事，是这份 Skill 最值得带进产品里的习惯。

## 来源

- [GitHub：v2.6.0 的 Skill 目录与原文](https://github.com/Leonxlnx/taste-skill/blob/v2.6.0/skills/taste-copywriting/SKILL.md)
- [GitHub：taste-skill 发布说明与仅写作版下载](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0)
- [GitHub：PR #266](https://github.com/Leonxlnx/taste-skill/pull/266)；[PR #267](https://github.com/Leonxlnx/taste-skill/pull/267)
- [上游 v2.6 示例：Ink Club](https://github.com/Leonxlnx/taste-skill/blob/v2.6.0/examples/v2.6/README.md#ink-club)
