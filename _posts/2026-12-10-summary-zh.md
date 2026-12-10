---
layout: default
title: "AI产品情报 · 2026-12-10"
date: 2026-12-10
lang: zh
---

**日期**：2026-12-10　 **更新时间**：2026-12-10 22:27 北京时间

> 从 188 条内容中筛选出 9 条重要资讯。


<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- 两位篮球教练在 Lenny 播客中展示他们用 AI 产品 Hoopsalytics 分析比赛数据，辅助决定谁上场和怎么训练，是垂直 AI 产品落地的真实案例。
- Google 全球推出工作版 Gemini 代理，能在 Workspace 和 Slack 里执行任务，还允许用户自建专用 Minis 代理，值得看 AI 代理如何落地办公场景。
- 马自达与 OpenAI 合作，用 Astra 代理在汽车设计中做碰撞部件仿真和空气动力学改进，探索 AI 辅助工程设计。
- OpenAI 给 ChatGPT 加了暴力风险对话干预功能，会警告、结束对话甚至暂停账户，测试中风险消息减少 43%，值得看 AI 产品如何做安全干预。
- Google 与南非合作设计 Policy Compass，一个帮助政策制定者测试草案政策的 AI 研究助手。

<a id="product-teardown"></a>
## 产品拆解

### 1. [两位篮球教练如何用 AI 决定谁上场、怎么训练](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：两位篮球教练在 Lenny 播客中展示他们用 AI 产品 Hoopsalytics 分析比赛数据，辅助决定谁上场和怎么训练，是垂直 AI 产品落地的真实案例。

**评分**：8.2 / 10　 **证据**：一手信息

**产品 / 团队**：Hoopsalytics / Lenny Rachitsky

**目标用户**：篮球教练（从职业队到业余队）

**它是什么**：一个篮球数据分析平台，用 AI 把比赛统计数字转成教练能直接用的上场建议和训练方案

**用户问题**：一场比赛产生约 120 个数据点，但大多数教练不懂数据分析，看不懂这些数字该用来做什么；以前做一次对手球探分析要花 6 小时

**使用流程**：
1. 上传比赛数据或 box score（技术统计表）
2. AI 自动生成球探报告、阵容推荐、球员评估
3. 教练查看报告，用球员熟悉的术语理解该练什么
4. 教练根据实际判断覆盖或修正 AI 建议，再让模型重新生成

**AI 在做什么**：把原始数据翻译成教练语言：识别关键模式、推荐五人阵容、指出球员优缺点、生成对手分析；本质是&#x27;会篮球的翻译&#x27;

**怎么实现**：核心思路是&#x27;领域知识装进提示词里&#x27;。教练把自己看重的指标、术语、判断逻辑写成详细指令（prompt），让大模型按教练的思维方式解读数据，而不是让模型自己瞎猜数字什么意思

**需要理解的知识点**：
1. Prompt Engineering（提示工程）：给 AI 的指令质量直接决定输出有没有用，同一组数据，提示词不同，结果可能从废话变成 actionable 建议
2. RAG（检索增强生成）：把领域知识（比如&#x27;pace 这个数字越大代表越慢&#x27;）提前告诉 AI，避免模型凭常识猜错
3. Function Calling（函数调用）：AI 不只是聊天，可以按固定格式输出结构化报告（阵容名单、训练要点），方便下游直接使用

**动手练习**：找一个你熟悉的领域（如健身、游戏、股票），用 Claude 或 ChatGPT：① 收集 10 行原始数据；② 写一段详细提示词，说明每个数字什么意思、你关心什么；③ 让 AI 输出一份&#x27;给外行看的建议报告&#x27;；④ 故意说一个判断错误，看 AI 会不会纠正你

**已知限制**：未公开具体使用的大模型版本、未公开定价模式、未公开数据上传方式（手动输入还是 API 对接）、Claude Code 在开发中的具体角色未详述

**原始来源**：newsletter · Lenny Rachitsky · 12月8日 00:01 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"}

---
### 2. [Google 全球推出面向工作的 Gemini AI 代理，支持自建 Minis 专用代理](https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Google 全球推出工作版 Gemini 代理，能在 Workspace 和 Slack 里执行任务，还允许用户自建专用 Minis 代理，值得看 AI 代理如何落地办公场景。

**评分**：8.2 / 10　 **证据**：一手信息

**产品 / 团队**：Gemini agent（工作版） / Jay Peters

**目标用户**：企业用户、团队、个人办公者；需要 Google Workspace 环境

**它是什么**：Google 发布的云端 AI 代理，能在 Workspace、Slack 等办公工具里自动执行任务，还能让用户或团队创建小型专用代理（Minis）。

**用户问题**：日常办公要在多个工具（邮件、日历、聊天、文档）之间反复切换，手动处理重复性任务（整理邮件、安排会议、查找信息）耗时且容易遗漏。

**使用流程**：
1. 用户在 Gemini 界面用自然语言下达任务指令，比如&#x27;整理本周重要邮件并安排跟进&#x27;
2. AI 代理自动调用 Workspace、Slack 等连接服务的权限，在云端执行多步骤操作
3. 用户收到执行结果，可确认、修改或撤销
4. 进阶：用户或团队配置专用 Minis 代理，针对特定重复场景自动化

**AI 在做什么**：理解用户意图、拆解任务步骤、调用外部工具 API 执行操作、汇总结果返回给用户。

**怎么实现**：核心思路是&#x27;大模型 + 工具调用&#x27;：Gemini 作为大脑理解你说的话，然后像调度员一样自动调用 Gmail、Calendar、Slack 等工具的接口来完成动作，不需要你逐个打开 App 手动操作。Minis 则是把这套能力打包成针对特定场景的小模板。

**需要理解的知识点**：
1. Agent（智能体）：不只是聊天回答，而是能&#x27;动手&#x27;执行多步骤任务的 AI，会自己调用工具完成目标
2. Function Calling（函数调用）：AI 识别出需要做什么后，自动触发外部程序接口（如发邮件、查日历）的机制
3. RAG（检索增强生成）：未明确提及，但办公场景常涉及先搜索企业内文档再回答，属于可能的支撑技术

**动手练习**：30 分钟体验：打开 Gemini（个人免费版），尝试用自然语言指令让它帮你&#x27;总结这封邮件的重点并创建待办&#x27;，观察它是否能调用 Gmail/Calendar。若无法执行，记录它给出的回应方式，对比工作版 Agent 的自动化差异。

**已知限制**：具体支持哪些 Workspace 功能未详细列出；Minis 的创建方式、权限管控细节未公开；是否额外收费、企业版与个人版能力差异未说明；&#x27;云端运行&#x27;的具体数据安全机制未披露。

**原始来源**：rss · Jay Peters · 12月9日 22:30 北京时间 · [打开原文](https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

### [两位篮球教练如何用 AI 决定谁上场、怎么训练](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

两位篮球教练在 Lenny 播客中展示他们用 AI 产品 Hoopsalytics 分析比赛数据，辅助决定谁上场和怎么训练，是垂直 AI 产品落地的真实案例。

**对做产品的启发**：Lenny Newsletter 的 How I AI 节目，两位篮球教练展示 Hoopsalytics 如何用 AI 辅助决定上场阵容和训练安排，属于有真实产品、真实用户场景的一手案例，能让初学者理解 AI 在垂直场景中解决什么问题，符合高价值标准。

**继续验证**：关注 Hoopsalytics 的产品功能细节、用户反馈和是否公开 Demo。

**原始来源**：newsletter · Lenny Rachitsky · 12月8日 00:01 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"}

### [How Metaview hit 90% AI adoption company-wide \| Nick Mayhew \(CTO, Metaview\)](https://www.lennysnewsletter.com/p/how-metaview-hit-90-ai-adoption-company){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

Metaview CTO 讲述公司如何用 Claude Code 和内部编码代理 Rook 把 AI 采用率做到 90%，并演示用自然语言查询实时公司数据。

**对做产品的启发**：Metaview CTO 一手分享公司内部 AI 采用率达到 90%的实践，包含用 Claude Code 迁移数据、MCP 查询、内部 Slack 编码代理 Rook（3500+会话、1600+合并 PR）等可验证细节，对构建者理解 AI 落地有迁移价值，给 8.2 分。

**继续验证**：关注 Metaview 是否公开 Rook 的实现细节或开源相关工具。

**原始来源**：newsletter · Claire Vo · 12月9日 21:02 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/how-metaview-hit-90-ai-adoption-company){:target="_blank" rel="noopener noreferrer"}


<a id="how-they-build"></a>
## 他们怎么做

### [Running local LLMs like Qwen inside Datasette to analyze data and build custom apps \(Advent Day 9\)](https://simonwillison.net/2026/Dec/9/running-local-llms/){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.8/10

Simon Willison 发布 Datasette 插件，让本地 Qwen 模型在数据工具里回答问题并搭建自定义应用，有代码和视频演示，适合学习 LLM 如何嵌入产品。

**对做产品的启发**：Simon Willison 发布 datasette-llama-server 插件，演示在 Datasette 内运行 Qwen 本地模型分析数据并构建自定义应用，有代码、视频和明确构建过程，完全离线可运行。属于构建者一手实践，能让初学者理解本地 LLM 如何嵌入数据工具，给 8.8 分。

**继续验证**：关注插件后续更新、社区使用案例和本地模型在数据分析场景的反馈。

**原始来源**：rss · Simon Willison · 12月10日 07:56 北京时间 · [打开原文](https://simonwillison.net/2026/Dec/9/running-local-llms/){:target="_blank" rel="noopener noreferrer"}

### [What You Can Build in 24 Hours with Small Language Models on a Lenovo ThinkStation PGX \(NVIDIA GB10\)](https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.5/10

Hugging Face 分享在 Lenovo ThinkStation PGX 上 24 小时内用小语言模型构建项目的黑客松经验。

**对做产品的启发**：Hugging Face 博客介绍在 Lenovo ThinkStation PGX 上 24 小时内用小型语言模型构建项目的黑客松实践，属于可迁移的构建案例，但正文为空，信息有限，给 7.5 分。

**继续验证**：关注具体项目 Demo 和代码是否公开。

**原始来源**：rss · Hugging Face · 12月10日 03:14 北京时间 · [打开原文](https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

_今天没有值得单独展开的模型公司一手动态。_

### 其他值得留意

### [How Mazda and OpenAI are rethinking automotive design with Astra](https://openai.com/index/mazda-openai-automotive-design-astra){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

马自达与 OpenAI 合作，用 Astra 代理在汽车设计中做碰撞部件仿真和空气动力学改进，探索 AI 辅助工程设计。

**对做产品的启发**：马自达与 OpenAI 合作使用 Astra 代理进行汽车设计仿真，属于垂直行业 AI 应用案例，展示了 AI 在碰撞部件测试和空气动力学改进中的具体作用，对产品经理有迁移参考，但细节有限，给 7.2 分。

**继续验证**：关注是否有更详细的技术实现或效果数据披露。

**原始来源**：rss · OpenAI News · 12月10日 00:00 北京时间 · [打开原文](https://openai.com/index/mazda-openai-automotive-design-astra){:target="_blank" rel="noopener noreferrer"}

### [OpenAI says ChatGPT has new interventions for conversations involving a ‘risk of violence’ to others](https://www.theverge.com/ai-artificial-intelligence/1053443/openai-chatgpt-violent-conversations){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

OpenAI 给 ChatGPT 加了暴力风险对话干预功能，会警告、结束对话甚至暂停账户，测试中风险消息减少 43%，值得看 AI 产品如何做安全干预。

**对做产品的启发**：OpenAI 为 ChatGPT 新增针对暴力风险对话的干预措施，包括警告、结束对话和暂停账户，并给出测试中风险消息减少 43%的指标。属于产品安全功能更新，有具体机制和量化结果，对理解 AI 产品安全设计有参考价值，但非构建者一手长文，给 7.2 分。

**继续验证**：关注该干预机制的具体触发逻辑、误判率和用户申诉流程。

**原始来源**：rss · Stevie Bonifield · 12月10日 07:19 北京时间 · [打开原文](https://www.theverge.com/ai-artificial-intelligence/1053443/openai-chatgpt-violent-conversations){:target="_blank" rel="noopener noreferrer"}

### [We’re co-designing an AI research assistant for policymakers.](https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

Google 与南非合作设计 Policy Compass，一个帮助政策制定者测试草案政策的 AI 研究助手。

**对做产品的启发**：Google 与南非合作设计政策研究助手 Policy Compass，属于垂直领域 AI 产品共创案例，展示了 AI 辅助政策测试的应用场景，但细节较少，给 7 分。

**继续验证**：关注该助手的实际使用效果和是否扩展到其他国家。

**原始来源**：rss · Google AI · 12月10日 01:00 北京时间 · [打开原文](https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/){:target="_blank" rel="noopener noreferrer"}

### [Tavus PAL Portal](https://www.producthunt.com/products/tavus){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

Tavus 发布 PAL Portal，一个能对话、倾听和接单的线下 AI 终端，展示 AI 在实体门店点单场景的用法。

**对做产品的启发**：Tavus 在 Product Hunt 发布 PAL Portal，一个能对话、倾听和接单的线下 AI 终端。属于已发布产品，场景具体（线下点单），对理解 AI 在实体场景的落地有参考价值，但缺乏用户反馈和细节。

**继续验证**：查看 Tavus 官网 Demo，确认实际交互效果和部署成本。

**原始来源**：rss · Rohan Chaubey · 12月10日 01:58 北京时间 · [打开原文](https://www.producthunt.com/products/tavus){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：Prompt Engineering（提示工程）：给 AI 的指令质量直接决定输出有没有用，同一组数据，提示词不同，结果可能从废话变成 actionable 建议
- **知识点**：RAG（检索增强生成）：把领域知识（比如&#x27;pace 这个数字越大代表越慢&#x27;）提前告诉 AI，避免模型凭常识猜错
- **知识点**：Function Calling（函数调用）：AI 不只是聊天，可以按固定格式输出结构化报告（阵容名单、训练要点），方便下游直接使用
- **知识点**：Agent（智能体）：不只是聊天回答，而是能&#x27;动手&#x27;执行多步骤任务的 AI，会自己调用工具完成目标
- **动手练习**：找一个你熟悉的领域（如健身、游戏、股票），用 Claude 或 ChatGPT：① 收集 10 行原始数据；② 写一段详细提示词，说明每个数字什么意思、你关心什么；③ 让 AI 输出一份&#x27;给外行看的建议报告&#x27;；④ 故意说一个判断错误，看 AI 会不会纠正你
- **动手练习**：30 分钟体验：打开 Gemini（个人免费版），尝试用自然语言指令让它帮你&#x27;总结这封邮件的重点并创建待办&#x27;，观察它是否能调用 Gmail/Calendar。若无法执行，记录它给出的回应方式，对比工作版 Agent 的自动化差异。

## 数据与筛选说明

- 每天 08:30（北京时间）处理公开来源；Newsletter 回看 7 天，其他来源回看 24 小时。
- 优先级依次为：真实 AI 产品、构建实践、模型公司核心人员、新能力、精选 Newsletter。
- 纯算力、GPU、底层推理优化和学术论文默认降权，除非能直接解释新的产品机会。
- Top 2 由 Kimi 做初学者版产品拆解；失败时只对该条使用 DeepSeek Pro，所有模型均关闭思考。
- 同一事件执行语义去重和最近 7 天历史去重；结果缓存并同步到 JSON、CSV 和可筛选数据库页面。

[打开产品情报数据库]({{ '/products/' | relative_url }}) · [下载 JSON]({{ '/data/product-intelligence.json' | relative_url }}) · [下载 CSV]({{ '/data/product-intelligence.csv' | relative_url }})

<a id="archives"></a>
## 历史日报

[返回首页查看按日期归档]({{ '/' | relative_url }})
