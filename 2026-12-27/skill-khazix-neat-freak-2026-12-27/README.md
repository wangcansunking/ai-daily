---
title: "AI 又记错数据库？卡兹克的「洁癖」Skill 来收尾"
date: "2026-12-27"
weekday: "星期日"
slug: "skill-khazix-neat-freak-2026-12-27"
category: "skill-daily"
description: "数据库迁走了，旧指令还在。neat-freak 如何让文档和 AI 记忆跟上代码？"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261227-ev-neat.png"
batch: "evening"
cover_style: "minimal-still-life"
---

# AI 又记错数据库？卡兹克的「洁癖」Skill 来收尾

项目已经换用 PostgreSQL，AI 却一开工就去找 SQLite 文件。上次会话明明亲手改过数据库，这次怎么又忘了？

卡兹克给编程助手写了一份叫 neat-freak 的 Skill，中文名叫「洁癖」。它从一个容易漏掉的地方下手，去找上次收工时留下的那句旧指令。

## 要点速览

- 12 月 26 日更新的是技能包 v1.4.4，「洁癖」自身版本为 4.0.1。编辑部依据 README、SKILL.md 和发版说明解读，未安装、未运行技能或脚本。
- 换数据库和 test_inventory 软链用例分别出自项目文档和测试，都不是生产案例，编辑部也没实测。
- 盘点脚本只读，分类仅供筛选，不能决定规则是否生效。希望整轮只读，请明确说「先别改」。
- 整理请求不授权删文件、对外发消息、停服务或改权限。代码合并也无法证明已部署或用户已看到改动。

## 同一个项目，怎么会有两个正确答案？

SQLite 换成 PostgreSQL 是作者在 SKILL.md 开篇举的例子。顺着它想下去，假如你在更新日志里补一句「数据库已迁移」，人沿着日期往下读，很容易理解发生了什么。

可新开的 AI 助手可能先读项目根目录里的 AGENTS.md。假如这份文件还要求它先建一个本地数据库，它甚至不必犯任何推理错误，就能把第一步做错。

会话摘要也有类似的麻烦。它可以把昨晚试过的三种办法记得很全，早上换一个同事接手，对方打开的却是 README。那条复制就能跑的命令，才是他最需要的东西。

![neat-freak 目录中的脚本、参考资料和规则文件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-ev-neat-dir.png)

*图片来源：GitHub KKKKhazix/khazix-skills 仓库。*

卡兹克在规则里写得很直接，「找到旧条目就地改，不在旁边追加新版本。」

同样写着 SQLite，有的地方该改，有的地方得留。启动指南要写今天连接哪个库，迁移记录要讲当初从哪个库搬过来。把旧名字一键替换，连历史也改错了。

「洁癖」要求助手先读这轮改动和未提交的差异，再拿旧名字去搜。搜到一处，就要弄清这句话是在指挥人现在做事，还是在解释过去的决定。

## 当记忆和代码打架，听谁的？

按这份 Skill 的顺序，先读现有代码、配置和运行中的服务，再看用户本轮明确做出的决定。文档排在后面，记忆最后。旧记忆能提醒你去哪里找问题，却没法给自己作证。

比如负责人说「以后统一用新库」，这足以记下团队的决定。要写「已经迁完」，还得回头查实际连接配置。如果生产环境仍在用旧库，两条信息都该留下，各自标明适用范围。

代码托管平台上的合并请求（PR）显示已合并，只能说明改动进了目标分支。部署记录指向哪次提交，用户访问的地址返回了什么，才关系到能不能写「已上线」。

![neat-freak 左侧按可信度排列证据，右侧按读者分配数据库迁移说明](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-ev-neat-map.png)

*图片：Codex 生成的示意图。*

接下来要选一个地方，把同一件事讲全。拿迁库来说，可以这样分工。

| 放在哪儿 | 下一位读者需要的内容 |
| --- | --- |
| AGENTS.md 或 CLAUDE.md | 运行项目必须遵守的命令和限制 |
| README 或 docs | 如何配置连接、启动和排错 |
| 助手可维护的项目记忆 | 容易忘的教训和指向配置说明的链接 |
| Git 历史或更新日志 | 哪次迁移，为什么换库 |

这样安排，下次配置再变，只需在一处重写完整步骤。其他地方只放链接，省得几份说明各自变旧。

同包还有一个叫 leader 的技能。开工前，用它写清目标和完成条件。等事情做完，「洁癖」才来查实际做到了哪一步，给下一班人留一份能接着用的说明。

![neat-freak 的触发条件、证据顺序与知识存放规则](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-ev-neat-md.png)

*图片来源：GitHub KKKKhazix/khazix-skills SKILL.md。*

## 一份文件，可能有两扇门

「洁癖」早在 2026 年 4 月 29 日就加入了仓库。北京时间 12 月 26 日 16:50:26，卡兹克发布技能包 v1.4.4，这次主要改了找文件的办法。

SKILL.md 里的 metadata.version 仍单独标作 4.0.1。此次 GitHub API 记录的 24,753 星、2,548 forks 属于整个 khazix-skills 仓库。

![neat-freak 所在技能包 v1.4.4 更新说明和可下载的技能包](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-ev-neat-release.png)

*图片来源：GitHub khazix-skills v1.4.4 发布页，2026-12-26。*

新版一次递归扫描，就能分出规则候选、文档、归档和样例。它还修正了 macOS 中文路径和文件名中换行符的显示，连一次提交都没有的新 Git 仓库也能盘点。

项目公开的 test_inventory 回归用例，演示了新版怎样处理软链接。软链接像一扇门，打开这个文件名，读到的其实是另一个文件的内容。

测试里，子目录的 AGENTS.md 指向存在的 CLAUDE.md，预期标为 valid。旁边的 SKILL.md 指向不存在的 gone，预期标为 broken。测试还检查那条断链依然留在原地。

这和开头的迁库例子一样，都是项目方公开的样例，未提供生产案例。编辑部只阅读了 README、技能原文、发布说明与测试源码，未安装，也未运行技能或脚本。

盘点脚本只读，遇上目录链接也不会一路追进去。至于分类，只能拿来筛选。样例目录里的规则可能专供测试，具体哪条生效，还要查客户端从哪里加载、对哪个目录生效。

## 第一次用，先把改动范围说小一点

两种装法选一种。按 README，在 Claude Code 内依次输入下面两条命令，会安装整套插件，技能名带插件前缀。

1. `/plugin marketplace add KKKKhazix/khazix-skills`
2. `/plugin install khazix-skills@khazix-skills`

只想用这一项，可以从 v1.4.4 发布页下载 neat-freak-1.4.4.zip，核对校验清单后解压，把完整的 neat-freak 目录放进项目的 `.claude/skills/`。

只复制主文件会漏掉脚本和参考资料。

点名 neat-freak、说「洁癖」或用「/neat」都在触发说明里。单说「整理一下」容易让助手摸不着头脑。第一次可以这样提要求。

「洁癖，先别改。只查当前项目里还让人使用 SQLite 的说明，列出证据、建议改法和需要我确认的地方。迁移历史保留。」

想让整轮都只读，「先别改」很关键。等看过建议，再指定允许修改的文档。一般的整理请求没授权它删文件、对外发消息、停服务或改权限。

常换会话、多人接手的项目更用得上它。碰到 Codex 自动生成的记忆，它也只能标出过时内容，交由平台提供的入口纠正。没有线上访问权的事，就该留在未核实一栏。

收工时最值得改的，往往是下一个人打开项目后会照着执行的第一句话。

## 来源

- [卡兹克的安装说明](https://github.com/KKKKhazix/khazix-skills/blob/v1.4.4/README.md)
- [neat-freak 原文](https://github.com/KKKKhazix/khazix-skills/blob/v1.4.4/neat-freak/SKILL.md)
- [技能目录](https://github.com/KKKKhazix/khazix-skills/tree/v1.4.4/neat-freak)
- [v1.4.4 发布说明及下载](https://github.com/KKKKhazix/khazix-skills/releases/tag/v1.4.4)
- [项目方的软链接测试](https://github.com/KKKKhazix/khazix-skills/blob/v1.4.4/tests/test_inventory.py)
- [仓库主页](https://github.com/KKKKhazix/khazix-skills)
