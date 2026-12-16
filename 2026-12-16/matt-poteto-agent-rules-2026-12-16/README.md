---
title: "Matt 和 Poteto 如何精简 AI 指令？"
date: "2026-12-16"
weekday: "星期三"
slug: "matt-poteto-agent-rules-2026-12-16"
category: "ai-tools-practice"
description: "从五个粗原型到一次完整审查，用订单导出示范哪些提醒该写进测试。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261216-trial-practice.png"
batch: "special-skill-trial"
cover_style: "photorealistic-editorial"
---

# Matt 和 Poteto 如何精简 AI 指令？

AI 写错一次日期格式，你就在 AGENTS.md 里加一句提醒。下次它漏审了前两次提交，你又补一段。文件越写越长，下一次助手究竟读了哪条，谁也说不准。

## 要点速览

- 12 月 4 日，Poteto 给 pstack 加入 /no-prose，把能自动执行的项目规矩交给代码，剩下的再做盲测。
- 12 月 14 日，Matt Pocock 给教学技能加了一句引用限制，同一天又从代码审查技能里删掉了 400 词上限。
- 12 月 15 日，他把“审查工作”改成了“审查本次会话的所有提交”。前后只差几个词，检查范围变了。

## 先让助手画五张完全不同的草图

12 月 16 日，Poteto 在 X 上聊起速写。画师先用大刷子随手抹几笔，等杂乱的笔触里冒出有意思的形状，再挑一个继续画。她也这样用编程助手。

她给了个很具体的提示思路。先列出十种最常见的设计，全都绕开。做五份差别尽量大的粗原型，放在同一个切换器后面，方便人挑出有趣的部分再改。

![Poteto 用速写解释原型探索](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-poteto-5.png)

*图片来源：X：Poteto，2026-12-16。*

比如做订单导出界面，可以把同一批虚构订单交给五个原型。切换时只试一件事，能不能在下载之前发现某一列选错了。选定交互以后，原型里临时凑的规则怎么办？

## 哪些话可以从项目说明里删掉

Lauren Tan，也就是 Poteto，在 12 月 4 日合入 Cursor 插件仓库的一组改动里，专门写了一个精简项目说明的技能。她把它叫作 /no-prose。

只要管住风险的代码还没真正生效，助手就不能凭一份设想删掉运行限制。

![Poteto 对文档删减的说明](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-poteto-1.png)

*图片来源：GitHub：cursor/plugins，2026-12-04。*

拿一个导出订单的项目试试。假设仓库里有三句常驻提醒，每次助手开工都能读到。三句话写在同一个文件里，去处却各不相同。

| 原来的提醒 | 可以先做的事 | 文字如何处理 |
| --- | --- | --- |
| 导出字段必须符合现有类型 | 找出类型定义，确认编译会拦错 | 已经覆盖的重复说明可删 |
| 导出的日期一律补齐两位月份 | 给三月写一个失败用例 | 测试能拦下错误再删 |
| 客户原始订单不得放进演示环境 | 查演示环境的数据入口 | 没有可靠限制就保留 |

拿日期那一行来说。假设导出函数返回的是字符串，三月写成 3 或 03 都能通过类型检查。你把格式要求交给类型系统，得先证明它真能分出两者。

用一笔日期为三月八日的虚构订单，让测试读最终导出的文件。临时拿掉补零逻辑，观察测试能不能指出那一格的错误。要是依旧全绿，先查测试是不是只读了中间对象。

等这条测试能稳定抓住问题，项目说明里那句提醒就可以退休了。以后有人换了导出库，即使没翻过旧文档，也会在跑测试时遇到同一个例子。

## 把没法写成测试的话单独拿出来试

“客户能看懂列名”就难办得多。把数据库里的缩写翻译成中文，有时反而会丢掉老客户一直沿用的业务叫法。多写两段背景，到底能不能让助手选对词？

Poteto 的办法是做删减实验。先选一两个仓库里的真实任务，写好评分标准和淘汰规则，然后再给不同的助手分发材料。

![Poteto · 三组盲测与评分方法](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-poteto-2.png)

*图片来源：GitHub：cursor/plugins，2026-12-04。*

- 第一组拿全套现行指令和技能。
- 第二组只拿业务领域相关的说明。
- 第三组只留最少的根目录指令，不给额外文档和技能。

每种条件各跑三次，用干净、彼此隔离的环境。按一道题算就要九次。评分的人只拿到代码差异和构建产物，分支名、提交编号和助手自述都要拿掉。

她还要求回头查运行记录。某份术语表明明放在仓库里，助手一次也没打开过，那就很难把用词准确归功于这份文件。反过来，精简组读了其他分支，也会搅乱比较。

自动测试先打分，再交给另一家厂商的模型评判，成对比较时还要调换展示顺序。最后除了中位数，也要报几次运行之间相差多大，哪些探测用例退步了。

对一份只剩几句必要操作限制的短文件，原文允许提前停手。团队若只是想找出已经重复的提醒，先指定一个目录做盘点就够了。

## Matt 为什么又往技能里添了一句

11 月 25 日，Matt Pocock 在 X 上提醒，自动检查很好，可一不留神就会把整条开发流程拖慢。他当时说在考虑做一期给持续集成提速的视频。

![Matt Pocock 提醒自动检查也会拖慢开发](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-matt-6.png)

*图片来源：X：Matt Pocock，2026-11-25。*

12 月 14 日，他在自己的技能仓库里改了 /teach。这个技能用来分多次会话教人学东西，原本就要求搜集可信资料，把来源记在 RESOURCES.md 里。

这次加进去的英文只有一句。

> Only cite URLs you have opened this session.

![Matt Pocock · 教学引用规则的新增行](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-matt-3.png)

*图片来源：GitHub：mattpocock/skills，2026-12-15。*

上一节课存下的网址，这一节课想引用就得再打开。这个要求解决的是来源从哪儿来。页面能打开，能不能支持紧挨着链接的那句话，还要读内容才能判断。

比如要给新同事讲订单导出，旧教程引用了某个库的首页。今天你讲的是日期格式，首页只列产品功能。照这条新规打开首页之后，还应继续找到具体的格式说明，或者把那句断言撤下来。

同一天，Matt 又在 /code-review 里动了相反的一刀。他删掉了给审查助手的报告长度限制。原先负责查项目规范和查需求的助手，都要把报告控制在 400 个英文单词以内。

他保留了对审查内容的要求。对照需求时，找出漏做或只做了一半的内容、额外加进去的行为，以及表面做了但实现可能有误的地方。每一处发现都要引出对应的需求原文。

如果没有规格说明，这一路审查就跳过，最终报告里要讲明。取消字数上限也没有给出任何提速或提高准确率的数字。

## 工作区干干净净，还能漏掉两次提交

12 月 15 日，Matt 又改了 /implement。按这个技能的顺序，助手先把工作提交到当前分支，再调用代码审查。旧版只说审查这次工作，新版点名要覆盖本次会话做出的全部提交。

![Matt Pocock · 审查本次会话提交的改动记录](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-matt-4.png)

*图片来源：GitHub：mattpocock/skills，2026-12-15。*

想象一下刚才的订单导出。助手第一次提交改日期，第二次把内部列名换成客户叫法，最后一次补测试。只读最后一次差异，你会以为这回只动了测试文件。

团队可以在开工时记下当前提交，收工时列出这之后的提交，再读整段差异。下面是给独立工作分支用的示例，三条命令要在同一个终端里分时执行。

- 动手前保存起点，运行 `base=$(git rev-parse HEAD)`。
- 工作提交后，用 `git log --oneline "$base"..HEAD` 查看这段历史。
- 用 `git diff "$base" HEAD` 读起点到现在的净变化。

中途如果合入了别人的工作，时间区间就不等于本次会话的贡献。先从提交列表里分清归属。还没提交的修改也不会出现在两个提交的对比里。

把两位作者的办法用在同一次导出改动上，留给助手的话可以缩到这么短。

> 请列出这次会话改过的所有提交，按客户给的字段表审查导出结果。列名有歧义就带上原句来问我，日期补零交给导出测试。

下次再想往项目说明里加一句“请务必注意”，先拿上一次出错的那笔订单写个测试。

## 来源

- [12 月 16 日 Poteto 谈原型](https://x.com/poteto/status/2132991639727849748)
- [12 月 4 日 Poteto 新增技能](https://github.com/cursor/plugins/commit/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb)
- [No prose 原文](https://github.com/cursor/plugins/blob/main/pstack/skills/no-prose/SKILL.md)
- [11 月 25 日 Matt 谈持续集成](https://x.com/mattpocockuk/status/2125561070404428270)
- [12 月 14 日教学引用规则](https://github.com/mattpocock/skills/commit/6227b3e6ec195c38463dce2f11b1ad15a4c7d383)
- [12 月 14 日审查篇幅调整](https://github.com/mattpocock/skills/commit/665a2d04a818b88e57e5f535f958794134857c25)
- [12 月 15 日审查范围](https://github.com/mattpocock/skills/commit/830563b137a12139f022e76a3cdea95617620e44)
- [Git 提交历史](https://git-scm.com/docs/git-log)
- [Git 差异比较](https://git-scm.com/docs/git-diff)
