---
title: "Concat 登 Rust 榜第 4：离线字幕接上 AI 粗剪"
date: "2026-12-12"
weekday: "星期六"
slug: "concat-local-video-2026-12-12"
category: "github-trending"
description: "用一段 30 秒录屏跑通本地字幕和导出，再用 MCP 为重复剪辑搭粗剪。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261212-concat.png"
batch: "noon"
cover_style: "photorealistic-editorial"
---

# Concat 登 Rust 榜第 4：离线字幕接上 AI 粗剪

录完一段产品演示，最耗手的可能是给二十句旁白卡字幕、去掉重录的停顿，再把同一段素材改成竖版。开源剪辑器 Concat 把这些活放进一个本地时间线，还给 Claude Code 等工具留了一扇门。12 月 12 日上午，它在 GitHub Trending 的 Rust 日榜排第 4，26,513 星，榜单显示今日新增 379 星。

## 要点速览

- **本地字幕直接进轨道**，识别后可逐条改字、拖时间，字幕能跟着项目继续剪。
- **素材和项目留在桌面编辑器**，官方称字幕等 AI 模型首次下载后可离线运行。
- **MCP 可以另起一份粗剪**，代理能读时间线、摆素材、看预览帧和导出。
- **仍处于 Beta**，第一次用自己的机器、小样片和目标格式跑通全流程。

## 字幕为什么应该进时间线

用独立转写工具时，得到的往往是一个文本文件或一份带时间戳的字幕。后来删掉五秒重录，后面的字幕要跟着挪。Concat 内置的自动字幕会生成可以编辑的标题片段，摆在时间线上。改到哪句，画面、音轨和字都在眼前。

本地推理对屏幕录制尤其有吸引力。录屏里可能闪过内部界面，剪辑前还来不及打码。桌面端的字幕识别可以在模型下载完成后离线工作，素材无需交给转写网站。通过第三方代理使用 MCP 时，代理读到的文本和预览帧仍可能随请求发给其模型服务。

![Concat 编辑器的预览、素材区与多轨时间线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261212-concat-editor.png)

*图片来源：Concat GitHub 仓库 README 编辑器截图（查阅），2026-12-12。*

真正拉住工作流的是时间线本身。画面、旁白、标题能分别调整，可以先完成一版横屏讲解，再在同一个项目里安排别的时间线做竖版。项目支持帧级剪切、关键帧、代理素材和硬件编码，碰到重素材时有具体的工具可用。

## 拿一段 30 秒录屏开工

1. 从 GitHub Releases 下载匹配系统和芯片架构的版本。官方列有安装包和校验值，Windows ARM 当前暂停供包。先准备一段带清晰旁白的小样片。
2. 导入录屏，拖进时间线，先剪掉开头找按钮、结尾关录屏的部分。选中含语音的片段，在时间线工具栏打开生成字幕面板。
3. 首次先到设置的 Transcriber 下载模型。再回字幕面板选模型、位置和字号，点 Generate captions。中英混录可以先用多语言模型跑一段术语密集的片段。

![生成字幕面板和模型选择](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261212-concat-setup.png)

*图片来源：Concat 官方自动字幕指南的 0.2.7 界面（查阅），2026-12-12。*

![字幕转写模型加载和处理进度](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261212-concat-progress.png)

*图片来源：Concat 官方自动字幕指南的生成进度截图（查阅），2026-12-12。*

4. 生成后沿时间线放一遍。优先改产品名、命令和数字，必要时拆掉挤在一屏的长句。准备竖屏版时，给底部控件可能遮挡的区域留白。
5. 先输出一个短段落，在目标设备上听旁白、读字幕，再决定整条导出参数。官方列出的上限是 4K 60 帧，编码格式包括 H.264、HEVC 和 AV1，具体组合取决于本机编码能力。

![官方示例中，字幕落在新轨道](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261212-concat-result.png)

*图片来源：Concat 官方自动字幕指南的字幕轨道截图（查阅），2026-12-12。*

| 任务 | 桌面时间线 | MCP |
| --- | --- | --- |
| 做一条教程短片 | 拖轨道、逐句顺字幕 | 按时间点汇总素材和标题 |
| 给一批片尾加同款页 | 手动调整样式和位置 | 重复应用同一组编辑操作 |
| 输出发给同事 | 对照预览调整节奏 | 导出候选版本和预览帧 |

## 让 AI 摆一版粗剪，人来调节奏

Concat 复用了编辑引擎的命令。MCP 客户端启动应用二进制，并传入 `--mcp`。代理可以创建项目、导入媒体、拆片、加标题、读取轨道和导出。以 macOS 上的 Claude Code 为例，官方给的连接方式是：

```bash
claude mcp add concat -- /Applications/Concat.app/Contents/MacOS/concat --mcp
```

给代理一份素材副本，再把指令写成可以落到时间线的动作，例如「每段只保留指定起止时间，按文件名顺序摆放，片头留两秒加标题，保存为新的项目」。先请它给首尾预览帧，确认构图，再打开项目接手。

这里有个容易误会的地方。窗口模式需要打开 Settings → Automation → Scripts and apps。默认自动选择模式，未连到窗口服务时独立运行。两种模式下，代理编辑的都是独立项目，默认只在用户主目录下写项目、导出和预览帧。无窗口运行时，项目锁也会阻止两个进程同时打开同一份项目。一个项目交给一个操作者，做完保存，再换手。

粗剪任务越机械，交给代理越省事。固定开场、按指定时段切三段、批量加标题，都能说清楚。要处理笑点和呼吸，直接用时间线来回试听更顺手。半成品的价值在于轨道还在，后面有人能继续改。

Beta 阶段，遇到插件、编码器和跨系统字体差异，先保留原素材和项目副本。尤其是交付同一款字体的字幕或特定编码格式时，短段试导出的几分钟比整段重渲染便宜。普通录屏可以先跑一遍「剪掉废话、出字幕、导短片」，再把重复步骤交给 MCP。

还有一条容易忽略的成本：字幕虽然在机器上生成，素材的收音质量依然决定你要返工多少。访谈如果左右声道分别录了两个人，先试选旁白素材出字幕，再把背景音乐压回合适的音量。教程里遇到一串命令时，可用标题单独展示完整拼写，让自动字幕保留自然口语。

做第二条同类视频时，把素材目录、片头和导出规格留成一份简单约定。这样换成另一个人剪，或者稍后让代理操刀，大家给文件起名和排顺序的方式都一致。起步时先复用三项固定动作，一条片里需要临场判断的切点仍由剪辑者掌握。

Concat 的吸引力在于把离线字幕、手工剪辑和可编程操作接在同一份可继续编辑的项目上。

## 来源

- [GitHub Trending Rust 日榜](https://github.com/trending/rust?since=daily)
- [Concat 仓库与平台支持](https://github.com/jub0t/Concat)
- [Concat Releases](https://github.com/jub0t/Concat/releases)
- [Concat 自动字幕官方指南](https://concatapp.com/guides/auto-captions)
- [Concat MCP 文档](https://github.com/jub0t/Concat/blob/main/docs/MCP.md)
