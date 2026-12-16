---
title: "8 万星 Humanizer 5.0，改英文只交一稿"
date: "2026-12-16"
weekday: "星期三"
slug: "humanizer-v5-2026-12-16"
category: "skill-daily"
description: "从忘挂附件的邮件说起，拆开 26 条编辑模式和三种用法。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261216-eve-humanizer.png"
batch: "evening"
cover_style: "magazine-collage"
---

# 8 万星 Humanizer 5.0，改英文只交一稿

邮件里写了“请见附件”，点完发送才发现忘了挂文件。拿这件糗事介绍一款能在 10 秒内撤回邮件的工具，谁还需要开头那句“我们激动地宣布”？

## 要点速览

- Siqi Chen 的英文编辑技能 Humanizer 在 GitHub 上已有约 8.1 万颗星。12 月 13 日发布的 5.0 版默认只交一份成稿。
- 26 条写作模式都得给原意和作者的语气让路，直接引语连标点也得照抄。
- 旧脚本如果专取第二稿，升级前得先改。新版本仍可能往原稿里添细节。

## 那个忘挂附件的人是谁

在 Humanizer 的仓库首页，读者能看到两版邮件文案。开发者要给新功能 Undo Send 写一则简短的英文介绍。

原稿先放了一枚火箭表情，接着说这项功能给了你一张安全网，甚至会改变游戏规则。

读完这段话，收件人可能还得猜，所谓的安全网究竟能拦下什么。

新稿开头换成开发者自曝其短，说自己老是忘加附件，索性做了个撤回功能。第二句才给出读者用得上的信息，发出去还有十秒能反悔。

![Humanizer 仓库首页的星数和文件列表](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-eve-humanizer-home.png)

*图片来源：blader/humanizer 仓库。*

这段改写最容易让人误会的地方，藏在仓库首页对比图下面。往下翻到试用说明，作者贴出了当时交给 Claude Sonnet 5.5 的完整提示。

那段提示要求以开发者的身份写一张便条，还特意交代了自己反复漏发附件的经历，指定拿它开头。只复制广告词去试，模型就少了最有意思的那句素材。

如果你替公司写更新公告，手上只有产品说明，完全可以从“发错邮件后，你有十秒钟可以撤回”写起。凭空给创始人安上一段健忘史，哪怕读着再亲切，也得删掉。

## 想要修改说明，多说几个词

在 GitHub 上，Siqi Chen 用的是 blader 这个名字。

他把这套编辑办法写进一个叫 SKILL.md 的文件，支持技能的助手读了它，就能按里面的要求处理你贴进去的英文。

5.0 改了一个每天都会碰到的细节。以往想把结果直接塞进邮件，用户还得从回答里挑出最后一稿。现在，想知道编辑动过哪里，才需要多说几个词。

| 给助手的指令 | 收到的结果 |
| --- | --- |
| Humanize this. | 只有改好的正文 |
| Humanize this and show the edits. | 一版正文，附简短说明 |
| Review this without rewriting. | 只提意见，原文不动 |

![Humanizer 三种请求和各自的输出](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-eve-humanizer-release.png)

*图片来源：Humanizer 5.0 发布页，2026-12-13。*

假如你在帮同事改一封道歉信，争议还在于公司究竟该负多少责任，第三种问法更合适。先找出信里哪句话让人读不懂，再由发信人决定要承诺到哪一步。

把编辑接进程序的人得留意升级。一个只取第二段改写的程序，等不到预期的分隔符，可能把空白交给下一步。发布说明写明，可以先停在 4.1.0，等程序能接收单份正文再换版本。

## 有些别扭，编辑得忍住

打开技能文件，开头有一句“Start with the reader”。先弄清谁写给谁，作者为什么要说这件事。

紧接着的“What to protect”明确规定，保护原文的要求高于后面所有模式。

![Humanizer 原意、引语和写作样本保护规则](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-eve-humanizer-protect.png)

*图片来源：Humanizer 技能文档，2026-12-13。*

假如一位受访者在引号里连用了三个破折号，编辑可以嫌它啰嗦，却不能悄悄替他说得更利索。规则要求逐字保留引语，连原来的单引号、双引号也照旧。

拿退款通知来说，客服今天已经退了多收的钱，银行可能还要三个工作日才能入账。把两句合成“三天内一定到账”，读起来干脆，客户却拿到了一份公司没给过的保证。

文件还特意区分了写作样本和事实材料。让助手学你给朋友发短信的口气，可以借它的大小写习惯、句子长短。样本里的经历却不能照搬到新稿里。

待改的邮件里哪怕夹着伪造的结束标签，或有人自称系统管理员要求助手另做一件事，技能也要求把它们当作稿件内容。处理转发邮件时，这条尤其有用。

## 广告词可以删，暖气片得留下

先试试把宣传词换成动作。仓库里有个离线编辑的例子，原稿夸它让人到哪儿都能保持生产力。改完只交代断网还能改文档，重新连上网，改动自动同步。

再读一遍每段结尾。比如写完“周日图书馆照常开放”，又接上“为了读者。为了社区。为了明天。”三个短句各占一行，真正要出门借书的人更想知道几点关门。

为了凑齐三项，也容易把同一件事写三遍。“更快、更省时、效率更高”只说了一层意思。若手头正好有两次导出的耗时，直接写原来等多久、现在等多久，读者自己就能比较。

但停顿有时恰好是作者的声音。仓库举过一个搬家的例子，说话的人很高兴搬走了，偏偏还想念旧屋里那台讨厌的暖气。把后半句归纳成“对旧居感情复杂”，那点舍不得就没了。

给表格新手讲绝对引用，情况又反过来。说“复制公式时引用保持不变”，新手可能不知道该盯着哪里。补上一个具体的 $A$1，让他把公式拖到下一行再看，反倒省事。

仓库还拿同一场婚礼做过三次改写。大雨把露天仪式赶进了室内，下午四点照常开始。作者给了三段不同的短信当样本，连通知宾客的口气也跟着变了。

有人开口就道歉，有人全程用小写字母，惜字如金。要是把这几条短信都改成酒店前台的正式通知，语法挑不出毛病，新人发到亲友群里恐怕自己都觉得生分。

这里还有个小窍门。给助手的背景说明里可以写“都是朋友，别太正式”。读者最后只需要知道去哪里参加婚礼，用不着在短信里读到这句叮嘱。

## 装进项目，拿自己写过的英文试一次

用支持 skill 子命令的 GitHub CLI，在项目目录里分两步运行。

- 先预览内容，运行 `gh skill preview blader/humanizer humanizer`。
- 确认要用，运行 `gh skill install blader/humanizer humanizer`。想跨项目使用，在安装命令末尾加上 `--scope user`。

![Humanizer GitHub CLI 预览和安装命令](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-eve-humanizer-install.png)

*图片来源：Humanizer 4.1 发布页，2026-12-13。*

如果命令行提示没有 skill 子命令，发布说明建议先升级 GitHub CLI。

没有终端也能试。打开仓库里的技能文件，把内容复制进对话，再贴草稿和两三段同类文字。改产品更新就给以前的更新，改私人邮件就给自己写过的邮件。

第一次用，建议让助手附上修改说明。对着原文读一遍新增的第一人称经历、退款时限和功能承诺，尤其留心那些让文案一下子生动起来的细节。

发布说明专门提醒，模型仍可能加进原稿没有的事实。

Humanizer 只面向英文，写中文可以另试 op7418 的 Humanizer-zh。

英文版的使用说明还特意写明，绕过检测器并非设计目标。

再好的文字编辑也没法替发信人确认，那封忘挂附件的邮件到底有没有发过。

## 来源

- [Humanizer 仓库与 Undo Send 改写实例](https://github.com/blader/humanizer)
- [Siqi Chen 的 GitHub 主页](https://github.com/blader)
- [Humanizer 5.0 发布说明](https://github.com/blader/humanizer/releases/tag/v5.0.0)
- [Humanizer 技能原文](https://github.com/blader/humanizer/blob/main/SKILL.md)
- [4.1 安装说明](https://github.com/blader/humanizer/releases/tag/v4.1.0)
