---
title: "谷歌 AI 写歌能只改一句，英伟达 18 毫秒做选择 | AI 日报 | 2026-12-16"
date: "2026-12-16"
weekday: "星期三"
slug: "ai-daily-2026-12-16"
category: "ai-daily"
description: "七条要闻和五个 GitHub 热榜项目，覆盖音乐创作、智能体决策、三维建模与编程。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261216-daily.png"
batch: "morning"
cover_style: "magazine-collage"
---

# 谷歌 AI 写歌能只改一句，英伟达 18 毫秒做选择 | AI 日报 | 2026-12-16

早上好，今天是 12 月 16 日。谷歌让你留住一首歌最满意的主歌，只改副歌里唱错的那一句。英伟达则把一个 80 亿参数的模型训练成了选择题高手，一次判定只要约 18 毫秒。

## 要点速览

- 谷歌连发两款创作工具，Lyria 4 能写 5 分钟的歌，新版 Flow 能在一段对话里剪出 60 秒多镜头视频。
- 英伟达开放首款决策模型权重，在银行助手测试里把每条消息的多项检查从 14.2 秒缩到 0.48 秒。
- Kimi K3.1 Pro 登陆 GitHub Copilot，入口从编辑器一路铺到手机。
- 腾讯混元把三维白模的生成时间压到 20 秒，编程助手也换了名字。

## 谷歌 Lyria 4，先写时间表再写歌

一支乐队已经录好吉他，想听听副歌换成弦乐的效果。谷歌新音乐模型 Lyria 4 可以围着这条录音做编曲，听完不满意，还能单独替换一轨乐器。

它在发出第一个音之前，先把段落、速度、乐器和歌词排到时间轴上。用户能框出几秒钟重写唱词，也能保留原唱和旋律，把整首歌从海岛流行换成节奏布鲁斯。

![Lyria 4 Inpaint 局部编辑选区演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-edit-inpaint.jpg)

*图片来源：Google DeepMind Lyria 4，2026-12-15。*

成曲最长 5 分钟，按 48kHz 输出。想动分轨可以进 Flow Music。Gemini 应用的首批 Ultra 用户能上传音频，编辑功能还得等。开发者走 API，现阶段只能上传器乐素材。

## 英伟达的 80 亿参数模型，一个字也不用写

“这封投诉该派给谁？”给 Nemotron 3.5 Decision 一封邮件、一句话和几个人选，它就给每个候选项打出概率。拿不准的来信，可以交给人来分。

![决策模型输入和概率输出示意图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-n3.jpg)

*图片来源：英伟达技术博客，2026-12-15。*

在 Decision Index 测试里，一张 RTX PRO 6000 显卡跑出了约 18 毫秒的单次判定中位延迟。同一封信还要分轻重缓急、判断是否缺材料，吞吐模式能一次读完，同时回答。

![EXO Labs 在 DGX Spark 上的速度与得分对比图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-n5.jpg)

*图片来源：英伟达技术博客，2026-12-15。*

银行助手的数字更贴近等待体验。Thoughtworks 把逐项推理的 Lightning 换成 Decision，一条消息的整套检查从 14.2 秒降到 0.48 秒。66 次隐藏提示注入里，它发现了 59 次。

## 谷歌 Flow 把分镜、旁白和配乐塞进同一条对话

给一款新品剪 60 秒短片，片尾忽然要换一句广告词。新版 Flow 允许单改片尾字幕，也能换掉一个镜头、挪动旁白的入点，之前剪好的部分可以保留。

它能根据参考图规划分镜，生成多镜头画面，用 Lyria 串起连续的背景音乐，再把成片调整成横屏、竖屏和方形。预览先向符合条件的成年 AI Ultra 用户开放，入口在桌面网页。

## OpenAI 公布企业使用数据，半年间智能体占比翻倍

OpenAI 把 Codex、ChatGPT Work 和 Dots 归在智能体产品里。到 11 月底，这三类产品贡献了企业样本中超过四分之三的输出 token。

| OpenAI 企业样本 | 5 月 | 11 月 |
| --- | --- | --- |
| 智能体产品的输出占比 | 38% | 76% |
| 领先企业与典型企业的人均用量之比 | 4.9 倍 | 8.1 倍 |

分组依据是每名活跃用户产生的输出 token，领先组取前 10%，典型组取中间 10%。让代理连续改一晚代码就能拉高用量，不能由此推算工程师多交付了几倍功能。

## 🇨🇳 国内 AI 观察

### Kimi K3.1 Pro 进了 Copilot 的模型菜单

北京时间今晨，GitHub 宣布逐步开放月之暗面的 Kimi K3.1 Pro。写代码时可以在 VS Code、JetBrains、Xcode 里选，离开电脑也能从 GitHub 手机端接着用。

这次由 Fireworks AI 托管。采用用量计费的个人和组织套餐分批开放，仍按高级请求次数计费的年订阅暂不包括它。企业和商业版还得由管理员开启。

### 腾讯混元 20 秒出几何，贴纹理另算

据 IT 之家报道，Hy3D 3.6 flash 已登陆腾讯云 TokenHub 和游戏资产平台 LAP。几何模型生成用时 20 秒，纹理生成用时 60 秒。

用一张或多张图片生成几何体，腾讯给出的调用成本比 3.6 版低 60%。做游戏道具时，可以先摊开几版轮廓，让美术挑中造型再花时间做表面细节。

### CodeBuddy 更名，编程助手能自己打开网页试用

腾讯把 CodeBuddy 升级为 WorkBuddy Code 5.0。给出目标和完成条件后，助手可以持续改代码、跑测试，还能进浏览器点按钮、填表单，发现问题再回去改。

![WorkBuddy Code 写入文件授权界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-wb.jpg)

*图片来源：IT 之家 WorkBuddy Code 报道，2026-12-15。*

旧对话和项目记忆支持迁移。日常的文件读写和常规命令可以在沙箱范围内连续执行，碰到高风险操作仍会停下来问人。

## 📦 GitHub Trending

今晨从 GitHub 全站和语言日榜挑出五个项目。下表为抓取时的累计星数与榜页标注的当日新增，名次按各自榜单计算。

| 仓库与日榜名次 | 总星数 | 今日新增 |
| --- | --- | --- |
| rusty-teams · 全站第 10 | 1,779 | 616 |
| GPUI Kit · Rust 第 5 | 22,971 | 490 |
| openai/plugins · 全站第 11 | 9,122 | 232 |
| Handy · Rust 第 6 | 42,720 | 162 |
| Motion · TypeScript 第 7 | 36,669 | 157 |

- **rusty-teams** 用 Rust 做了跨平台 Teams 客户端。可以指定哪些聊天让助手读，拟好的回复仍由你发送。
- **GPUI Kit** 给 Rust 桌面应用备好超过 75 个组件和基础构件，准备做带表格和编辑器的工具，可以先翻它的示例。
- **openai/plugins** 收录 Codex 插件范例。想把团队常用的技能和应用连接打包，可以从一个插件目录里的清单文件读起。
- **Handy** 把听写搬回本机。光标停在输入框里，按快捷键说话，离线也能把语音转成文字。
- **Motion** 支持 JavaScript、React 和 Vue。做一个能拖动、松手会回弹的面板，可以直接用它的手势和弹簧动画。

今天最让人想试的一件事，是翻出手机里那段只哼了十几秒、一直没写完的旋律。

## 来源

- [Google DeepMind｜Lyria 4 发布与音频演示](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)
- [NVIDIA｜Nemotron 3.5 Decision 技术详解](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)
- [Google Labs｜新版 Flow 创作助手](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-agent-preview/)
- [OpenAI｜企业 AI 使用研究](https://openai.com/index/enterprise-ai-in-2027)
- [GitHub｜Kimi K3.1 Pro 登陆 Copilot](https://github.blog/changelog/2026-12-15-kimi-k3-1-pro-is-now-available-in-github-copilot/)
- [IT 之家｜混元 Hy3D 3.6 flash](https://www.ithome.com/1/042/208.htm)
- [IT 之家｜WorkBuddy Code 5.0](https://www.ithome.com/1/042/121.htm)
- [GitHub Trending｜全站日榜](https://github.com/trending)
- [GitHub Trending｜Rust 日榜](https://github.com/trending/rust)
- [GitHub Trending｜TypeScript 日榜](https://github.com/trending/typescript)
- [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)
- [longbridge/gpui-kit](https://github.com/longbridge/gpui-kit)
- [openai/plugins](https://github.com/openai/plugins)
- [cjpais/Handy](https://github.com/cjpais/Handy)
- [motiondivision/motion](https://github.com/motiondivision/motion)
