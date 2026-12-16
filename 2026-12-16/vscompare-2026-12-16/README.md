---
title: "VS Code 双模型修 Bug，一个表情难倒谁？"
date: "2026-12-16"
weekday: "星期三"
slug: "vscompare-2026-12-16"
category: "ai-tools-practice"
description: "用八字昵称框练习并排改代码、对比两份实现，再把好用的部分合成一版。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261216-vscompare.png"
batch: "noon"
cover_style: "concept-3d"
---

# VS Code 双模型修 Bug，一个表情难倒谁？

昵称最多 8 个字。你填了 7 个汉字和一个点赞表情，页面却说超长。把这个小 Bug 交给 VS Code 里的两个 AI 同时修，最有意思的一刻，是你给那只手换了个肤色。

## 要点速览

- VS Code 的 Agents 窗口能把同一道题同时交给 2 至 10 个模型尝试，结果并排显示。
- 同一个模型也能上场两次，前提是它支持选择不同的思考力度。
- 只聊方案可以不开文件夹。要改代码，每次尝试都会拿到一份独立的 Git 工作树。
- 自动评委能列出推荐理由，合成器还能另写一版。两项都要在开跑前选好。

## 先用两行输入，把问题逼出来

打开浏览器开发者工具的控制台，输入 `"一二三四五六七👍".length`。你会得到 9。JavaScript 的字符串长度按 UTF-16 代码单元计算，最后那个表情占了两个。

把表达式换成 `Array.from("一二三四五六七👍").length`，结果变成 8。到这里，很容易以为修完了。再把表情换成 👍🏽，同一段代码又会给出 9。

| 输入末尾的内容 | 连同前面 7 个汉字按码点数 | 按字素簇数 |
| --- | --- | --- |
| 一个汉字 | 8 | 8 |
| 👍 | 8 | 8 |
| 👍🏽 | 9 | 8 |
| 两个汉字 | 9 | 9 |

肤色修饰符自己占一个码点，却和前面的手势组成一个字素簇。做昵称框时，我们可以把一个字素簇算作一格。这样就有了一个能区分两种实现的例子。

## 打开天平，先派两位选手

在 VS Code 里打开 **Agents** 窗口。平时停在编辑器旁边的聊天面板里找不到这个入口。新建会话，打开模型选择器，找到带天平图标的 **Compare Models**。

![VS Code 模型选择器中的天平入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-code-1.jpg)

*图片来源：VS Code 官方文档 · Compare model results · VS Code 模型选择器中的天平入口（访问），2026-12-16。*

如果只想讨论方案，先用支持快速聊天的代理开一场不带文件夹的对话。它不会创建工作树。把上面的四种输入贴进去，要求双方各给一个函数和一段解释。

想直接改项目，就从 New 选一个 Git 仓库。第一次建议用没有密钥、没有生产连接的练习项目。当前从比较入口启动的仓库任务采用 **Allow all**，工具执行会跳过批准提示。

工作树能把两份改动分开放，代理仍可能访问机器和网络。先安排好沙箱和权限，只有题目需要的文件才放进去。对运行环境没把握时，留在纯对话模式也能做完这道题。

1. 从可用列表选两项。想比较模型就固定题目，想摸清思考力度的影响，就选同一模型的两个档位。这里不能选 Auto。
2. 想让第三个模型点评，提前打开 Configure Judge。还想合成代码，就再选 Configure Synthesis。第一次手动选也完全够用。
3. 点 Done，输入任务。按钮上的数字代表本轮尝试次数，两项对应 Run 2 Attempts。

![VS Code 提示输入框与并发运行按钮](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-code-2.jpg)

*图片来源：VS Code 官方文档 · Compare model results · VS Code 提示输入框与并发运行按钮（访问），2026-12-16。*

## 把这段话交给两边

假设练习项目里已有一个昵称输入框和配套测试。把下面三句一起贴进去，补上组件和测试文件的路径，别提前告诉模型用哪个函数。

> 只改个人资料页的昵称长度判断和对应测试。昵称最多 8 个用户感知字符，超过时沿用已有的行内报错，保留原输入。

> 7 个汉字加 👍 或 👍🏽 都应该通过，9 个汉字应该报错。计数提示与提交按钮必须使用同一条规则。

> 不增加依赖，不动其他表单。请运行相关测试，说明还有哪些浏览器兼容性问题。

点下运行，窗口会把两路会话平铺开。此时先别催进度。如果一边说找不到昵称组件，先回原目录看看，这个文件是不是刚写完还没提交。

![VS Code 两路会话并排运行](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-code-3.jpg)

*图片来源：VS Code 官方文档 · Compare model results · VS Code 两路会话并排运行（访问），2026-12-16。*

仓库比较从已经提交的版本起步。原工作区里那几行刚改的代码不会跟过去，被 Git 忽略的依赖也可能缺席。两边都卡在启动阶段时，先补好工作树环境，换模型往往白花力气。

## 谁赢了，加一个重音符就知道

这里给一个可以自己跑的参考解法。在支持该接口的 JavaScript 环境里，先创建分段器，再统计它切出的片段数。

`const seg = new Intl.Segmenter("zh", {granularity: "grapheme"})`

`const count = s => Array.from(seg.segment(s)).length`

再输入 `count("一二三四五六七e\u0301")`。末尾由字母 e 和组合重音符构成，结果应该是 8。这个例子没写进提示词，刚好能区分通用解法和只给表情打补丁的写法。

如果某个方案计数全对，按提交却仍然被拦住，去找输入框上有没有旧的 maxlength 限制。浏览器原生长度限制也按 UTF-16 代码单元算，可能在自定义逻辑之前就挡住输入。

![VS Code 评委推荐结果和合成入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-code-4.jpg)

*图片来源：VS Code 官方文档 · Compare model results · VS Code 评委推荐结果和合成入口（访问），2026-12-16。*

## 选一份继续写，还是再合一版

开了评委，评分卡会列出推荐项、耗时、Token 用量和判断依据。用量可能只是下限，也不能直接换算成账单。点 Open Attempt 进入具体会话，顺着改动文件找到测试。

假设一边把计数器和提交逻辑收进同一个函数，另一边补齐了组合重音的测试。提前配置过评委和合成器，就可以点 Synthesize，指定保留前者的实现和后者的用例。

合成会新开一份工作树，原来的两份仍在。再跑一次测试，试着在输入框里真正粘贴那串文字。选中结果不会自动合并、推送或创建拉取请求。

每多一个选手、一次评分或一次合成，都会增加模型用量。对一个八字昵称框来说，两份实现加一个没提前透露的重音符，往往就足够帮你选出值得留下的代码。

## 来源

- [VS Code 官方文档 · Compare model results](https://code.visualstudio.com/docs/agents/run/compare-models)
- [MDN · Intl.Segmenter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter)
- [MDN · 字符串长度](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length)
- [MDN · maxlength 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/maxlength)
