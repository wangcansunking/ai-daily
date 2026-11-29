---
title: "谷歌让 AI 研发下一代 Gemini，Meta 拿下 53% 代理订单 | AI 日报 | 2026-11-30"
date: "2026-11-30"
weekday: "星期一"
slug: "ai-daily-2026-11-30"
category: "ai-daily"
description: "DeepMind 让代理使用部分算力运行实验，Meta Muse 拿下过半样本代理订单，另有星辰 285B 与 5 个 GitHub 日榜项目。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/11/ai-daily-2026-11-30.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# 谷歌让 AI 研发下一代 Gemini，Meta 拿下 53% 代理订单 | AI 日报 | 2026-11-30

谷歌让 AI 代理拿着一部分算力，给下一代 Gemini 跑实验。黑五购物车里，Meta 的 Muse 已经出现在超过一半的样本代理订单中。中国电信则公开了星辰 285B 权重和训练细节，让外界看到一套能在国产集群上跑起来的方案。

## 要点速览

- DeepMind 将近期 Gemini 能力跃升部分归功于 AI 参与研发，Neon 已经能调度 Hydrogen 子代理。
- Forter 统计中，11 月 22—28 日的代理订单有 53% 来自 Muse，Grok 与 ChatGPT 分别占 19% 和 18%。
- 中国电信星辰 4.1 披露 8,192 张昇腾 910C 的训练规模，开放 285B 权重。
- Qwen Code 让托管任务在服务故障后续跑，另有开发者用 24 KB 的系统直接启动 Qwen3 对话。

## 大厂头条

### Gemini 的下一代，上一代已经开始帮着做

11 月 29 日，《金融时报》刊出对 DeepMind 负责人 Koray Kavukcuoglu 的采访。他把近期 Gemini 的能力进步与递归自我改进的进展联系起来。过去数月，谷歌接连推出 Argon、Carbon、Hydrogen 和 Neon 四款模型。

他在谷歌自家播客给过更具体的描述。代理已经能调用部分算力，给下一代模型跑实验。对研究团队而言，这能把一批原本要排队盯着的实验交给代理，研究员得以更早拿到结果，再决定哪些思路值得扩大规模。

谷歌也把分工做进了产品。Antigravity 可以让 Neon 担任协调者、让 Hydrogen 子代理并行执行。按谷歌公布的数据，Neon 在 SWE-sweep 的 mini-SWE 环境拿到 12.8%，换成 Antigravity 是 39.0%。工作台的差异足以改写同一个模型的成绩。

![谷歌展示 Gemini 4 家族各模型的定位](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/gemini-line.png)

*图片来源：Google 官方博客，2026-11-18。*

### 黑五购物车里，Meta Muse 拿走 53% 的代理订单

支付风控公司 Forter 追踪的 11 月 22—28 日数据里，Muse 占代理订单的 53%，Grok 占 19%，ChatGPT 占 18%。这是 Forter 网络内的订单构成，统计范围包括它覆盖的商户和识别出的代理交易。

更有意思的是结账路径。Muse 和 Grok 可以照着商店原来的网页点选、加购和结账，Forter 单列的 ChatGPT 协议通道则通过 ACP 交接结账。商家即使没接新协议，也可能已经在接待会操作网页的购物代理。

### SpaceX 要把数据中心送上轨道，首颗目标在 2033 年

《华尔街日报》报道，美国联邦通信委员会已授权 SpaceX 的轨道数据中心计划，规模上限达 100 万颗卫星。Tom’s Hardware 援引报道给出的节点是 2033 年前发射首颗，2040 年前完成拟议星座部署。

先把一颗做出来，就有足够多的难题。地面机房能换板卡、接水冷、拉光纤；轨道设备要靠散热面把热量辐射出去，维护要重新考虑，跨节点传输也得过星间链路。百万是计划上限，首颗设备的实际吞吐和寿命会比数字本身更能说明进展。

## 🇨🇳 国内 AI 观察

### 中国电信把 8,192 卡的训练摊开讲

11 月 27—29 日，中国电信连做三晚训练直播。随技术报告和开放模型卡一起公开的，是一套能具体讨论的 285B 方案。Xing4.1-Preview 每个 token 激活约 17B 参数，原生上下文上限 100 万 token，预训练使用 8,192 张昇腾 910C。

开放权重也把门槛摆到了桌上。官方 BF16 示例仅权重就按约 8 张 80 GB 卡估算。想试长文档和多轮工具任务，可以先用 API；要自托管，长输入和并发还会继续吃掉显存余量。

![星辰 285B 代表模型架构](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/xing-arch.png)

*图片来源：中国电信星辰技术报告 arXiv v2，2026-11-23。*

### Qwen Code 给跑到一半的任务接上断点

Qwen Code v0.29.0 在 11 月 28 日发布。Hosted Harness 现在能在 Broker 故障转移后核对检查点与工具结果，再继续原来的任务轮次。官方 Helm 部署也把托管运行组件默认设为双成员。

任务只需要回答一句时，断线大可再发。要是代理已经搜索过半个仓库、运行几轮测试、改了一串文件，重来既慢，也可能重复做已经执行的操作。这个版本把改进落在长任务的后半程。

![Qwen Code Web Shell 的计划任务界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/qwen-ui.png)

*图片来源：Qwen Code v0.29.0 发布记录，2026-11-28。*

### 24 KB 开机就进 Qwen3 聊天

周末继续受到关注的 llm.asm 用纯汇编做了一个 x86-64 系统。作者周中公布的早期版本只有 24,252 字节，在 KVM 中最快 74 毫秒启动至聊天界面，并运行 Qwen3-0.6B。

这 24 KB 装的是程序，模型权重仍单独存放。把操作系统和推理路径压成这么小的实验，最大的看点是能亲眼看到从机器上电到模型吐字，到底有哪些软件层可以省掉。

![llm.asm 在 KVM 中运行 Qwen3 的终端界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/30/llm-terminal.png)

*图片来源：llm.asm 作者 GitHub 演示，2026-11-30 抓取。*

## 📦 GitHub Trending 五个项目

11 月 30 日早间抓取 GitHub 官方各语言日榜，新增使用页面显示的 stars today。语言榜名次各自独立。

| 仓库与日榜 | 总星标／今日新增 | 值得点开的原因 |
| --- | ---: | --- |
| [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) · JavaScript 第 9 | 35,531／+22 | 在 Claude Code 里调用 Codex 复看改动，或把子任务交给它。 |
| [vercel-labs/fx](https://github.com/vercel-labs/fx) · Zig 第 1 | 4,071／+14 | 把编程代理做成 Unix 风格命令，适合从终端起手处理小任务。 |
| [ddalcu/mlx-serve](https://github.com/ddalcu/mlx-serve) · Zig 第 2 | 2,682／+18 | 让 Apple Silicon 上的本地推理服务接入两种常见 API 客户端。 |
| [TencentCloud/CubeSandbox](https://github.com/TencentCloud/CubeSandbox) · Go 第 10 | 13,490／+9 | 给并行代理分配独立环境，适合运行构建和测试。 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) · Rust 第 8 | 9,312／+9 | 用 Rust 把模型接口、工具和检索组合到同一个应用。 |

今天最值得留意的变化，是代理开始接手研发实验、商店结账和长时间编程任务，而产品竞争也随之延伸到算力调度和掉线恢复。

## 来源

- [《金融时报》对 DeepMind 负责人的采访](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) · [Techmeme 采访摘要](https://www.techmeme.com/261129/p2)
- [Google DeepMind 官方播客](https://www.youtube.com/watch?v=FORdPIWOH5k) · [Gemini 4 Neon 公告](https://blog.google/intl/en-in/products/introducing-gemini-4-neon/)
- [Forter 黑五与网一代理交易数据](https://ai.forter.com/agentic-bfcm)
- [《华尔街日报》SpaceX 轨道数据中心报道](https://www.wsj.com/business/fcc-authorizes-spacex-to-build-1-million-data-centers-in-space-0eb20ee7) · [Tom’s Hardware 整理的部署节点](https://www.tomshardware.com/tech-industry/space/fcc-approves-elon-musks-1-million-satellite-starmind-orbital-data-center-plan-first-747-sized-compute-unit-due-by-2033-despite-kessler-syndrome-fears)
- [新华网星辰训练直播预告](https://www.xinhuanet.com/info/20261126/2f916e41ad0642829a17f44ab11b0217/c.html) · [星辰技术报告](https://arxiv.org/html/2611.22115v2) · [官方模型卡](https://huggingface.co/XingChen-AGI/Xing4.1-Preview)
- [Qwen Code v0.29.0 发布记录](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0)
- [llm.asm 作者仓库](https://github.com/alesha-pro/llm.asm) · [Tom’s Hardware 对早期构建的报道](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-enthusiast-deletes-linux-to-run-qwen3-on-a-24kb-pure-x86-64-assembly-os-28-000-times-smaller-than-model-system-boots-in-74-milliseconds-runs-llms-up-to-54-percent-faster)
- GitHub Trending 日榜 · [JavaScript](https://github.com/trending/javascript?since=daily) · [Zig](https://github.com/trending/zig?since=daily) · [Go](https://github.com/trending/go?since=daily) · [Rust](https://github.com/trending/rust?since=daily)
