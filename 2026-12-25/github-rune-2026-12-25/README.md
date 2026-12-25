---
title: "Rune 周涨 3396 星，不开窗口也能截图"
date: "2026-12-25"
weekday: "星期五"
slug: "github-rune-2026-12-25"
category: "github-trending"
description: "从带动画的开关入手，用截图、元素树和输入脚本定位界面问题。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261225-rune.png"
batch: "noon"
cover_style: "magazine-collage"
---

# Rune 周涨 3396 星，不开窗口也能截图

让编码 Agent 把开关往右挪 8 个像素，它改完了代码，编译也过了。可一换成中文，开关会不会压住旁边那行字？

Rust 界面框架 Rune 给了开发者一个省事的办法。哪怕运行程序的机器没开桌面，也能让它把这一屏画出来，存成 PNG 交给 Agent。

## 要点速览

- 北京时间 12 月 25 日 07:02，Rune 有 14,458 星、659 次 fork。全站周榜第 12、Rust 周榜第 3，周增 3,396 星只算一次。
- 两张日榜都没上，今日增星未知。Rune 不内置模型或 Agent，外部工具可用截图、元素树和输入回放检查界面。README 的 OpenCode 画面是静态 Fixture，不是编辑部实测对话，也不能据此判断模型支持或费用。
- 默认分支是 dev，README 标注项目仍处于预发布阶段，暂无 GitHub Release。fe9b5cf 是功能提交，不是发版。编辑部未安装、编译或做跨框架性能测试。

## 开关打开了，动画走到哪一帧？

Rune 的入门例子叫 hello。画面主角是个带弹簧动画的开关，示例还给它安排了无障碍角色和标签。

程序记录的状态已经是“开”，滑块还可能在半路上。要是每次截屏的时机不同，前后两张图叠起来，即便没人动过布局，也可能看出一圈重影。

Rune 在无头模式下用自己的布局引擎和渲染器画图，由虚拟时钟控制时间。开发者可以选定某一刻，也可以等动画稳定下来再保存画面。

想把这个开关交给编码助手，先留一张改动前的图。按官方示例，在固定版本的源码仓库根目录运行下面这条命令。

cargo run -p hello -- --snap target/hello.png --scene on

这里的 hello 是仓库里的示例包，on 是它提供的场景。自己新建的应用要用自己的场景名，可以先用 --list-scenes 列出可选项。

把原图另存一份，再请助手改间距。第二次保持窗口尺寸、缩放比例和场景一致，才容易分辨究竟是滑块挪了位置，还是整张图换了比例。

![OpenCode 会话界面的静态样例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-rune-rune-readme-opencode.png)

*图片来源：anomalyco/rune 仓库 README，2026-10-23。*

README 的 OpenCode 画面是静态 Fixture，不是编辑部实测对话，也不能据此判断模型支持或费用。

## 一张图找不到的毛病

假设把设置页缩窄，最右边的开关只剩半个。截图能让人一眼看到缺口，想知道该改哪一层，还得回到控件的位置和大小。

| 想弄清的问题 | Rune 提供的线索 |
| --- | --- |
| 字有没有被盖住 | --snap 保存最终画面 |
| 哪个容器挤占了空间 | --tree 导出布局和绘制矩形 |
| 输入之后才出错怎么办 | --script 重放带时间的动作 |

比如让程序输出 --tree tree.json，在文件里找开关的标签，再向上找包住它的容器。对照两层的边界，能缩小排查范围。树里还列出辅助技术能读到的内容。

这也能反过来用。图上两个图标都画得很清楚，可如果读屏软件只能读出两个同名的“按钮”，光把截图发给助手，它很难知道要改标签。

![左右两栏并排显示代码增删的组件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-rune-rune-readme-split-diff.png)

*图片来源：anomalyco/rune 仓库 README，2026-10-26。*

上图是项目展示左右分栏差异的组件示例。长代码行、行号和增删标记挤在同一行，特别适合拿来讨论窄窗口的取舍。它展示的是组件效果，与最近一次提交的代码改动无关。

还可以把任务写得更具体一些。比如请助手保留行号列宽，允许正文换行，把改动前后相同宽度的图片和对应元素的位置一起交回来。

## 把鼠标操作也存进仓库

有些问题只在第二次点击后出现。开发者平时会录一段屏给同事，对方看懂之后，还得照着再点一遍。Rune 能把动作本身也留下来。

官方 settings 示例带了一份 demo.json。编好这个示例后，用它的可执行文件加载脚本，就能把连续画面排成一条图带。

target/debug/settings --script examples/settings/scripts/demo.json --frames 24 --every 3 --strip strip.png

值得留心的是键盘焦点。脚本里给 type 动作填一个控件名，并不会把字送进那个输入框。它只会向当前拥有焦点的元素发按键。

1. 先用 tap 点中输入框，或者用 focus_key 指定焦点。
2. 再用 type 输入一段足够长的文字，观察换行后底部按钮有没有被挤走。
3. 保留这份脚本，下一次改字体或内边距时，仍从同一个场景开始回放。

要排查鼠标点偏的问题，第一步就该保留真实点击。直接指定焦点虽然方便，却可能绕过你原本想找的那个错误。

## 先锁住版本，再决定用在哪儿

![Rune 仓库首页的分支、许可和发布状态](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-rune-github-repository.png)

*图片来源：GitHub。*

北京时间 12 月 25 日 07:02，Rune 在 GitHub 收获了 14,458 星和 659 次 fork。

全站周榜第 12 和 Rust 周榜第 3 显示同一笔周增 3,396 星。两个日榜都没列出 Rune，当日新增数未知。

12 月 24 日的 fe9b5cf 是功能提交，不是发版。这次提交给居中排版的 Markdown 正文增加了控制换行宽度的选项。默认分支仍是 dev，README 标明预发布，仓库尚无 GitHub Release。

准备新建项目，可以按 README 把完整提交 SHA 写进 Cargo.toml 的 rev。

也可以先安装命令行工具，把下面的 DEV_SHA 换成完整提交 SHA。

cargo install --git https://github.com/anomalyco/rune --rev DEV_SHA rune-cli

再用 rune new my-app 建项目，进入目录运行 rune dev。

Rune 自带 GPU 渲染器、文字排版和动效。项目方列出的平台包括三大桌面系统、iOS、Android 和 Web。编辑部未安装或编译 Rune，也没有做跨框架性能实测。

调试构建默认带无头参数，发布构建要主动开启 tooling。无头运行省掉了显示服务器，Linux 仍有系统依赖，Windows 也得备好 MSVC 或 GNU 工具链。

按 MIT 许可分发副本要保留版权和许可声明，第三方材料另见仓库的许可清单。

Rune 不自带 AI 模型或 Agent，下次请外部助手修界面时，倒是可以把“帮我挪一下”改成“把同一帧的前后两张图也给我”。

## 来源

- [Rune 仓库与许可](https://github.com/anomalyco/rune)
- [GitHub 全站周榜](https://github.com/trending?since=weekly)
- [Rust 周榜](https://github.com/trending/rust?since=weekly)
- [Markdown 排版功能提交](https://github.com/anomalyco/rune/commit/fe9b5cfd5409a32d66958d3ecad4645197ae2c75)
- [Rune 固定版本说明](https://github.com/anomalyco/rune/blob/fe9b5cfd5409a32d66958d3ecad4645197ae2c75/README.md)
- [hello 和 settings 示例](https://github.com/anomalyco/rune/blob/fe9b5cfd5409a32d66958d3ecad4645197ae2c75/examples/README.md#basics-and-state)
- [无头运行、焦点与输入脚本](https://github.com/anomalyco/rune/blob/fe9b5cfd5409a32d66958d3ecad4645197ae2c75/crates/rune/README.md#agent-tooling)
- [Rune 命令行工具](https://github.com/anomalyco/rune/blob/fe9b5cfd5409a32d66958d3ecad4645197ae2c75/crates/rune-cli/README.md)
- [第三方许可](https://github.com/anomalyco/rune/blob/fe9b5cfd5409a32d66958d3ecad4645197ae2c75/THIRD_PARTY_NOTICES.md)
