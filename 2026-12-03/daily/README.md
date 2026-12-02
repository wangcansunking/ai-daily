---
title: "ChatGPT Plus 迎来主动助理，英伟达要把 72 颗 GPU 送上轨道 | AI 日报 | 2026-12-03"
date: "2026-12-03"
weekday: "星期四"
slug: "ai-daily-2026-12-03"
category: "ai-daily"
description: "OpenAI 扩大 dots 覆盖，英伟达公布轨道计算与拆分推理，另有国内模型动态和五个 GitHub 热榜项目。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/ai-daily-2026-12-03.png"
batch: "morning"
cover_style: "magazine-collage"
---

# ChatGPT Plus 迎来主动助理，英伟达要把 72 颗 GPU 送上轨道 | AI 日报 | 2026-12-03

ChatGPT Plus 开始接手持续任务：同一个助手可以追订单、盯降价，把进度集中放进活动页。另一边，英伟达公布两套截然不同的算力方案，一套为卫星而造，一套把推理任务拆给两家芯片。

## 要点速览

- OpenAI 扩大 dots 覆盖，Plus 用户也能交给它持续跟进的任务。
- 英伟达联手 SpaceX 设计搭载 72 颗 Rubin GPU 的轨道平台，同时联手 Cerebras 拆分推理。
- Ai2 连发研究与浏览两种开放智能体，阶跃星辰的 Step 5 把 DeepSWE 做到 74.8%。

## 大厂头条

### OpenAI 把主动助理 dots 下放给 Plus

12 月 2 日，OpenAI 宣布向全球支持市场的 ChatGPT Plus 用户开放 dots，并把覆盖范围扩到欧洲经济区、英国和瑞士。它能盯住一个会变化的目标，隔段时间找新信息，再把有用的变化汇报回来。官网演示的是追踪一件迟迟未到的家具。

![ChatGPT dots 活动视图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/dots-activity.jpg)

*图片来源：OpenAI dots 发布公告，2026-12-02。*

从一问一答走到持续代办，产品设计也跟着变了。用户需要随时知道哪件事在跑、已经查到了什么、下一步是否需要拍板。以网购为例，OpenAI 说每次通过 Wallet 付款都需用户批准，Wallet 当下只向美国 Plus 和 Pro 用户提供。

### 英伟达和 SpaceX 为 72 颗 GPU 设计轨道平台

GTC 华盛顿场上，两家公司公布面向低轨的 Kyber Galaxy。英伟达给出的配置是 72 颗 Rubin GPU 配 36 颗 Vera CPU，采用针对航天部署的紧凑设计，并规划借太阳能供电、通过可展开的散热器放热。

![Kyber Galaxy 轨道平台官方效果图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/nvidia-space.jpg)

*图片来源：NVIDIA Newsroom 轨道计算公告，2026-12-01。*

最直接的场景是让卫星图像在数据产生的附近处理，例如先筛出可能值得地面人员复看的灾害画面。发布的是联合设计与参考架构，后续部署和实际运行数据仍待公布。电力和散热也由航天器解决，地面机房的成本结构很难照搬。

### 英伟达读长提示，Cerebras 接力生成

英伟达和 Cerebras 宣布多年合作。初始方案里，GB300 NVL72 负责把输入变成模型可用的状态，Cerebras CS-3 负责逐个生成 token，中间由 NVIDIA Dynamo 调度。Cerebras Cloud 正实施这套参考设计。

同样是长任务，读完几十份文件的等待和一段段生成答案的等待来自两个阶段。拆开部署让两边各自扩容，实际体验还取决于跨设备传输、排队和应用自身的工具调用。

## 模型前沿

### Ai2 用 40 亿参数拿下 9 项开放研究智能体对比

DR-Tulu2-4B 从 Qwen3.5-4B 出发，先在可控的本地搜索环境练习，再到真实网页上做题。Ai2 披露，它在 10 项深度研究测试中的 9 项领先所比较的开放研究智能体。研究团队同时开放权重和训练资源，让别人能在自己的材料上尝试同一套路。

### MolmoWeb 2 盯着网页截图做事，27B 版做到 75.3%

Ai2 还发布了 4B、9B 和 27B 三档视觉网页智能体，给出权重、训练数据和训练代码。27B 版在 Online-Mind2Web 的任务成功率达到 75.3%，而监督微调阶段为 64.8%。这个分数采用 Ai2 披露的 GPT-6 Luna 判分配置。

![MolmoWeb 2 在 Online-Mind2Web 的评测图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/molmo-mind2web.jpg)

*图片来源：Ai2 MolmoWeb 2 发布公告，2026-12-02。*

它处理的是用户在浏览器里真正会遇到的动作。页面改版、弹窗和步骤变多都会改变结果，常规网页任务和需要多次返回、跳转的复杂流程，适合分开比较。

## 🇨🇳 国内 AI 观察

### 阶跃星辰 Step 5 把 DeepSWE 拉到 74.8%

阶跃星辰发布旗舰 Step 5，通过自家 API 提供。同样采用 mini-swe-agent 的 DeepSWE 对比里，前代预览版为 62.0%，正式版为 74.8%，平均输出 token 减少 45%。开发者以往习惯看模型能解多少道题，这组数字把「解一道题要说多久」也摆到了桌面上。

![Step 5 的综合指数与输出量](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/step-index.jpg)

*图片来源：阶跃星辰 Step 5 发布页，2026-12-01。*

## 📦 GitHub Trending

以下为北京时间 12 月 3 日早间抓取的 GitHub 语言日榜。星数和榜位为同次页面快照，日增按 GitHub 页面显示。

| 项目 | 语言日榜 | 总星标／日增 |
|---|---|---:|
| Cloudflare Skills | Shell 第 8 | 3,583／+26 |
| Solid | TypeScript 第 14 | 37,073／+25 |
| Odoo | Python 第 22 | 56,272／+32 |
| Arnis | Rust 第 13 | 18,978／+25 |
| Hidden | Swift 第 1 | 15,701／+15 |

**Cloudflare Skills** 把 Cloudflare 的平台开发知识交给编码助手。第一次用 Workers，或给旧项目加数据服务，可以从涉及的产品入手，减少助手把不同运行环境的接口混在一起。

**Solid** 把细粒度响应式带到 JSX。想体会状态更新的粒度，从一个列表筛选或带派生值的小面板开始，观察改一个输入时有哪些地方跟着刷新。

**Odoo** 从销售、库存到财务组织在同一个开源应用体系。想给内部工具接入库存和订单，可以从演示库里的一条订单出发，沿着单据流转了解各模块怎么衔接。

**Arnis** 把真实地理位置生成为 Minecraft 地图。城市道路与街区格局都能成为数字沙盘的素材，适合先挑一个小街区试效果，再决定生成范围。地图细节也会受源数据覆盖影响。

**Hidden** 把挤满的 macOS 菜单栏收起来，常驻图标多的开发机尤其容易感受到差别。它在这次快照里位列 Swift 日榜第一。

今天的变化是，助手开始接手跨时间的工作，模型厂商也开始把执行一趟任务的等待和开销摆到台前。

## 来源

- [OpenAI 关于 dots 的公告](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/)
- [NVIDIA 与 SpaceX 的轨道计算公告](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)
- [NVIDIA 与 Cerebras 的合作公告](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference)
- [Ai2 DR Tulu 2](https://allenai.org/blog/dr-tulu2) · [Ai2 MolmoWeb 2](https://allenai.org/blog/molmoweb2)
- [阶跃星辰 Step 5](https://www.stepfun.com/step-5/)
- GitHub 语言日榜：[Shell](https://github.com/trending/shell?since=daily) · [TypeScript](https://github.com/trending/typescript?since=daily) · [Python](https://github.com/trending/python?since=daily) · [Rust](https://github.com/trending/rust?since=daily) · [Swift](https://github.com/trending/swift?since=daily)
- 仓库：[Cloudflare Skills](https://github.com/cloudflare/skills) · [Solid](https://github.com/solidjs/solid) · [Odoo](https://github.com/odoo/odoo) · [Arnis](https://github.com/louis-e/arnis) · [Hidden](https://github.com/consolelabs/hidden)
