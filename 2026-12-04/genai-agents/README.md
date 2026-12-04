---
title: "GenAI_Agents 2.5 万星，50+ 教程练手"
date: "2026-12-04"
weekday: "星期五"
slug: "genai-agents"
category: "github-trending"
description: "用两段聊天、一张收据和一份播客脚本，顺着 Notebook 学会 Agent 的状态与任务交接。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/genai-agents.png"
batch: "noon"
cover_style: "data-visualization"
---

# GenAI_Agents 2.5 万星，50+ 教程练手

做第一个 Agent，最容易把时间花在装框架和接模型上，最后只得到一段会答话的代码。GenAI_Agents 把从聊天记忆到多步骤任务的实现拆进 Notebook，仓库列了 50 多个教程。12 月 4 日，它在 GitHub Jupyter Notebook 日榜排第 4，累计 25,201 颗星，榜面显示今日新增 19 颗。

## 要点速览

- 仓库覆盖对话记忆、工具调用和多 Agent 流程，按问题挑一本 Notebook 就能开始。
- 入门对话教程用 LangChain 按会话 ID 保存历史记录，可以用两轮问答看懂状态怎么隔离。
- 食材管理和播客脚本示例把长任务拆成节点，适合拿来学中间数据怎样传下去。
- 多个教程要用外部 API，先选用一份固定输入的小实验，留意模型成本和依赖版本。

## 第一站，给两段聊天不同的会话 ID

从仓库的 `simple_conversational_agent.ipynb` 开始。代码里有模型、提示模板和消息存储，`RunnableWithMessageHistory` 负责把当前会话此前的消息带回下一轮。历史保存在 Python 进程的内存里，会话 ID 充当查找键。切换内核后，历史会随进程清空。

用同一段代码起两次对话。会话 A 先说「我的项目叫海风」，再问「我的项目叫什么」。会话 B 直接重复第二句。看历史字典里两组消息如何分别增加，比盯着模型有没有碰巧答对更直接。接入服务时，会话 ID 还要和实际用户身份对应，避免不同用户意外拿到同一段历史。

| 学习顺序 | 从哪本开始 | 抓住一个动作 |
| --- | --- | --- |
| 对话 | 简单对话 Agent | 用两个会话 ID 隔开历史 |
| 任务交接 | 食材管理 Agent | 让一份收据变成库存记录 |
| 流程编排 | 播客脚本 Agent | 把规划与写稿拆成两张图 |

## 第二站，让收据从一张照片走到一道菜

食材教程把任务分成四段：读收据、估算保存期限、更新库存、根据剩余食材推荐菜谱。教程可以从仓库已有的收据 Markdown 起跑，省掉一次 OCR 服务调用。理解起来也快：最早的输入先变成可读的商品列表，再交给后面的任务。

![食材管理示例的任务流图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/genai-grocery.png)

*图片来源：GenAI_Agents 官方仓库食材管理教程流程图，2026-12-04 获取。*

建议只改一项：在样本里加一条名称模糊的青菜，然后观察库存和菜谱两份输出。模型若把它自行推断成两种食材，偏差就会一路传下去。可以让库存记录带上「原始名称」和「待确认」两个字段，菜谱任务只读确定存在的食材。至于示例中的保存期限，那只是模型估计，实际应以包装标签和储存条件为准。

![GenAI_Agents 仓库的食材收据样本](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/genai-receipt.png)

*图片来源：GenAI_Agents 官方仓库食材管理教程样本数据，2026-12-04 获取。*

这也是多 Agent 示例最容易带来的错觉：多设几个角色，看起来就像分工细了。真正值得照搬的是节点之间交接了什么。把第一段输出留成可读文件，下一段出错时就能从该文件重跑，省掉前面已经花掉的调用。

## 第三站，把播客规划与成稿拆开

播客 Notebook 用 LangGraph 让规划子图先找关键词、定子题和结构，再由主图协调检索、分段写作和合稿。这里产出的重点是播客脚本。如果你只想看看选题有没有重复，停在结构那一段即可。要验证检索和写稿是否衔接，才需要继续跑后面的节点。

![LangGraph 播客脚本的编排图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/genai-podcast.jpg)

*图片来源：GenAI_Agents 官方仓库播客脚本教程流程图，2026-12-04 获取。*

如果你下一步想给流程接外部工具，仓库也提供 MCP 架构示意。先从一项能读取公开资料的工具开始，明确记录它提供了哪些原文片段。脚本里每个有争议的事实都能回到其中一条来源时，多一步检索才有实际价值。

![仓库教程展示的 MCP 架构示意](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/genai-mcp.png)

*图片来源：GenAI_Agents 官方仓库 MCP 教程架构图，2026-12-04 获取。*

## 用一次短实验替代从头到尾跑合集

1. 克隆 `https://github.com/NirDiamant/GenAI_Agents.git`，创建单独的 Python 虚拟环境，选取一份 Notebook，并按它的安装单元装依赖。需要模型密钥时从环境变量或本地 `.env` 读取。
2. 先跑固定样本，再只改一条输入，保留中间输出，看变化是在哪个节点发生的。对话实验可以用短文本，食材实验可以直接用仓库给的 Markdown。
3. 框架或模型接口报错时，先定位在哪个 Notebook 单元失败。记录环境与模型名，再替换为自己账户可用的兼容模型。播客示例还涉及搜索及其他模型服务，适合最后跑。

想继续练，可以故意让中间一步返回空结果。比如收据只有一张无法读清的图，库存步骤就该停下来找人确认。给每个节点留一个明确的结束条件，再复跑相同输入，能直观看到流程是在哪里停下来的。

准备把示例放进产品时，从运行记录、失败重试和费用上限入手。一个演示在内存里跑通，只证明这条演示路径可用。长任务重跑可能反复消耗付费调用，聊天历史无限积累则会让上下文越来越长。先用少量样本把这些边界弄清，再决定哪里需要扩展。

**这个仓库最适合把 Agent 拆开学习：先看懂一段状态怎样跑到下一步，再搭你自己的长流程。**

## 来源

- [GitHub Trending · Jupyter Notebook 日榜](https://github.com/trending/jupyter-notebook?since=daily)
- [GenAI_Agents 仓库及教程目录](https://github.com/NirDiamant/GenAI_Agents)
- [带记忆的对话教程](https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/simple_conversational_agent.ipynb)
- [食材管理教程](https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/grocery_management_agents_system.ipynb)
- [播客脚本教程](https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/generate_podcast_agent_langgraph.ipynb)
