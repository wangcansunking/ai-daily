---
title: "Reframe 把“搜不准”拆成 3 个问题"
date: "2026-12-16"
weekday: "星期三"
slug: "pstack-reframe-2026-12-16"
category: "skill-daily"
description: "用相册搜索练习区分召回、排序和结果折叠，给模糊的需求找到准确说法。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261216-trial-ref.png"
batch: "special-skill-trial"
cover_style: "concept-3d"
---

# Reframe 把“搜不准”拆成 3 个问题

“帮我把相册搜索做准一点。”你想找的那张落日大桥，其实排在第十一位，屏幕上却挤满了同一座桥的连拍。换个识图模型，第一页还可能是那十张照片。

## 要点速览

- Poteto 的 /reframe 先找出一句需求可能指向的两三种问题，再给出区分它们的线索。
- 它从项目文件和用户原话出发，按对实现的影响挑出 8 到 12 个术语，每个词都要有实例和出处。
- 作者用播放器、模型检查和命令文档试过这个技能，还让其他助手重新打开了测试中的 42 条引用。

## 一句话能让工程师改三个地方

拿开头的相册做个练习。你记得那天太阳刚好落到桥下，搜“夕阳 大桥”，翻了半天才找到。把结果页交给三位工程师，大家可能各有一套修法。

有人想给照片补标签，有人想调排序，还有人只想把连拍收起来。要分出哪种改法值得先试，得知道照片在搜索过程中走到了哪一步。

| 能观察到的现象 | 问题可能出在 | 先做一个小实验 |
| --- | --- | --- |
| 候选里压根没有目标图 | 召回 | 查目标照片的索引记录 |
| 照片入选了，分数偏低 | 排序 | 比较它和前几名的得分 |
| 同一组连拍占满首屏 | 结果折叠 | 每组只留最高分的一张 |

三种情况能同时出现。目标已经排到第十一位，至少说明这一次搜索把它找回来了。至于它为什么没进前十，还得看排在前面的照片属于几组。

![Reframe · 从相册挑出大桥连拍及落日照片](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-reframe-4.png)

*图片：Codex 生成的示意图。*

假如目标图单独成组，前十张有九张是另一组连拍，先把这九张叠成一张，按原有顺序展示，原来的第十一张就有机会挪到第三位。整个实验连评分公式都不用碰。

反过来，前十张如果各自来自不同地点，叠照片几乎帮不上忙。这时才值得追问，搜索引擎是不是给“大桥”太多分，给“落日”太少分。

## Poteto 给技能加了一道岔路

写出 /reframe 的 Lauren Tan 在网上常用 Poteto 这个名字。她在 Cursor 的插件仓库维护 pstack，也参与 React 编译器的开发。这个技能就放在 pstack 里。

11 月 23 日，她提交的第一版已经要求助手教用户行话。两个多小时后，她又补了一段，专门处理用户连问题都没说清的情况。这里按 GitHub 的协调世界时记日。

![Reframe · Poteto 增加歧义判断的提交](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-reframe-3.png)

*图片来源：GitHub：cursor/plugins，2026-11-24。*

她在第二份合并请求里写道，选错问题，助手就会认认真真地教用户一整套用错地方的词。她让助手先列出两三个解释，每个配一个能区分它们的迹象，再说明自己倾向哪一个。

她又拿三条含糊的提示试了一轮。据合并记录，每次助手都列出了三种理解，也都说了各自的辨别线索。

说“我觉得该重排”，别人只能追问理由。说“目标图一直在候选里，排在它前面的全是连拍”，做搜索的人马上就能要来那次请求的分组数据。

## 原文很短，给每个词留的作业却不少

打开 SKILL.md，最先遇到的是对输入的要求。助手要读你的文件、代码和原话。给它一份已经润过色的产品摘要，里面那句“翻了半天才找到”很可能已经被改成“提升搜索质量”。

![Reframe · 术语选择和来源要求](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-reframe-2.png)

*图片来源：GitHub：cursor/plugins，2026-11-24。*

接下来，它要把最能改变开发方向的词排在前面。每个词都得用一句大白话解释，指出它对应你说的哪句话，再找一个确实这么用的项目、系统或论文，并说清你能据此要求助手做什么。

比如 Elasticsearch 把按字段合并结果叫 collapse。官方文档写得很具体，每个分组键只选排序最高的那条。知道这个词，就可以请助手先试一版。

> 用连拍组编号折叠搜索结果，每组默认显示得分最高的一张。保留展开入口，我还想在同组里挑那张桥下有船的。

这样做，照片得有可靠的分组编号。只有拍摄时间的话，两台相机同一秒拍的照片可能被错误地叠在一起。先问清数据里有什么，比急着写查询更省事。

还要防着数字误导人。按 Elastic 的说明，折叠后返回的命中总数仍按原始匹配计算。页面显示命中一百张，却只排出十张缩略图，并不一定是另外九十张丢了。

另一个词是 rescore。Elastic 的搜索接口可以对初次检索排在前面的一批文档再打分。如果目标照片连这批候选都没进去，第二次评分也救不了它。

## 借别人的术语，连同失效条件一起借

技能还要求找两三个相邻领域，交代哪些经验能搬过来，在哪里会失效。给相册找参照，可以先去想想电商搜索和新闻聚合。

同款鞋的不同尺码可以共用一个商品入口，连拍也能共用一张缩略图。区别在于鞋码通常已有商品关系，照片之间的关系却未必存进了数据库。

新闻聚合会把同一事件的报道放在一起。相册要是照搬“同一事件”这个标准，婚礼当天的合影和交换戒指就可能只剩一个入口。用户愿意叠起哪几张，最好拿真照片问。

上面是按原文设计的相册练习。Poteto 自己在首次合并请求里记下了三个不同的试用场景。

- 给媒体播放器描述状态，助手给了 10 个术语，借了两个领域的经验。
- 排查运行很慢的模型检查循环，得到 8 个术语和三个相邻领域。
- 同一条命令在四页文档里说法不一，得到 9 个术语和三个相邻领域。

据她记录，另外的助手重新访问了这几轮引用的全部 42 条链接，都能确认。这个结果只覆盖当时的样例。原文要求每次都打开链接，找不到对应说法就删掉引用。

## 装完以后，把原话连同样本一起给它

![Reframe · Cursor 和 Claude Code 安装命令](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-trial-reframe-1.png)

*图片来源：GitHub：cursor/plugins，2026-12-04。*

在 Cursor 输入 `/add-plugin pstack`。用 Claude Code，则先运行 `/plugin marketplace add cursor/plugins`，再运行 `/plugin install pstack@cursor-plugins`。

首次使用可以按说明运行 /setup-pstack 选择模型。这个技能只在你点名时运行，Cursor 里用 /reframe，Claude Code 要加插件前缀，写成 /pstack:reframe。

找一份脱敏的返回结果，附上你原本想找的照片编号，然后试试这段话。

> /reframe 我明明搜到了那张桥，却要一直翻。请读这份结果和查询代码，告诉我该怎么向做搜索的同事描述问题。先别改代码。

如果你已经知道是哪个字段丢了，直接修数据就好。刚接手陌生项目、能说出哪里别扭却叫不出名字时，这个技能才值得花时间。没有联网条件，例子里的出处也得留到能查原文时再用。

下次再说“搜索不准”，带上目标照片的名次和前十张的分组，工程师就能从那次搜索开始查。

## 来源

- [pstack 安装与命令](https://github.com/cursor/plugins/tree/main/pstack)
- [Reframe 原文](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md)
- [11 月 23 日首次测试](https://github.com/cursor/plugins/pull/1324)
- [11 月 24 日歧义测试](https://github.com/cursor/plugins/pull/1326)
- [Elastic 结果折叠](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/collapse-search-results)
- [Elastic 二次评分](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/rescore-search-results)
