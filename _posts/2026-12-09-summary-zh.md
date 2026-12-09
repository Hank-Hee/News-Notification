---
layout: default
title: "AI产品情报 · 2026-12-09"
date: 2026-12-09
lang: zh
---

**日期**：2026-12-09　 **更新时间**：2026-12-09 19:16 北京时间

> 从 150 条内容中筛选出 11 条重要资讯。


<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- 两位篮球教练在 Lenny 播客中展示他们用 AI 产品 Hoopsalytics 分析比赛数据，辅助决定谁上场和怎么训练，是垂直 AI 产品落地的真实案例。
- Microsoft Foundry 支持托管 OpenCode 等编码代理，每个会话有独立沙箱，方便开发者安全运行 AI 编码工具。
- Canva 推出 AI 智能体 Cora，可跨平台设计演示文稿、文档、网站和视频，解决多格式内容创作效率问题。
- Robert Wittams 把语音识别模型压缩到约 290MB 并跑在浏览器里，实现设备端实时转写，值得看端侧 AI 产品如何落地。
- Doan 让用户先用编码代理设计界面再写代码，试图解决设计与开发脱节的问题，但细节有限。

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
### 2. [Microsoft Foundry 托管代理：直接运行 OpenCode、Pi 等开源编码工具](https://devblogs.microsoft.com/foundry/coding-harnesses-hosted-agents/){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Microsoft Foundry 支持托管 OpenCode 等编码代理，每个会话有独立沙箱，方便开发者安全运行 AI 编码工具。

**评分**：8.2 / 10　 **证据**：一手信息

**产品 / 团队**：Microsoft Foundry hosted agents / Muzz Imam

**目标用户**：需要在企业环境里安全部署 AI 编码工具的开发者、IT 管理员

**它是什么**：微软 Foundry 平台的一项新功能，让开发者不用自己搭服务器，就能直接跑开源 AI 编码助手（比如 OpenCode、Pi），每个用户会话都有独立的隔离运行环境。

**用户问题**：以前开发者想跑 AI 编码代理，得自己配服务器、管 API 密钥、做权限隔离，既麻烦又有安全风险，尤其企业里谁都能调模型的话容易出事故。

**使用流程**：
1. 在 Foundry 平台选一个开源编码工具（如 OpenCode 或 Pi）作为托管代理
2. 系统自动给这个代理分配 Entra 身份（微软的企业账号体系），不用手动填 API key
3. 开发者开始一个会话，系统自动创建独立沙箱，代码和文件互不影响
4. 代理直接调用 Foundry 里的模型完成编码任务，全程走内部通道，不经过外部网关

**AI 在做什么**：作为编码助手，根据用户指令写代码、改代码、运行测试；但这里的关键是 Foundry 平台负责托管和隔离，AI 本身还是原来的开源工具。

**怎么实现**：相当于给每个开发者开了一台一次性虚拟机，里面预装好编码工具，连上企业内部的模型服务。用完即走，文件不会串到别人那里，权限也由企业统一管。

**需要理解的知识点**：
1. Agent（代理）：能自主执行任务的 AI 程序，不只是聊天，还能调用工具、读写文件
2. Sandbox（沙箱）：一个封闭的试运行环境，代码在里面折腾不会破坏真实系统
3. Entra ID：微软的企业身份系统，用来管谁能进、能调什么资源，替代了传统的 API 密钥

**动手练习**：如果你有 Azure/Foundry 账号：创建一个托管代理，选 OpenCode，发起一个会话，让它写一段 Python 并运行，观察 home 文件夹是否保留；再开一个新会话，确认文件没串。没有账号的话，在本地用 Docker 模拟沙箱概念，跑一个开源编码工具对比体验。

**已知限制**：未公开：具体定价、沙箱资源限制（CPU/内存/时长）、支持的开源工具完整清单、企业合规认证细节。注意原文日期写 2026 年 12 月 3 日，明显是未来日期，可能是笔误或前瞻表述，实际可用性需核实。

**原始来源**：rss · Muzz Imam · 12月8日 22:34 北京时间 · [打开原文](https://devblogs.microsoft.com/foundry/coding-harnesses-hosted-agents/){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

### [两位篮球教练如何用 AI 决定谁上场、怎么训练](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

两位篮球教练在 Lenny 播客中展示他们用 AI 产品 Hoopsalytics 分析比赛数据，辅助决定谁上场和怎么训练，是垂直 AI 产品落地的真实案例。

**对做产品的启发**：Lenny Newsletter 的 How I AI 节目，两位篮球教练展示 Hoopsalytics 如何用 AI 辅助决定上场阵容和训练安排，属于有真实产品、真实用户场景的一手案例，能让初学者理解 AI 在垂直场景中解决什么问题，符合高价值标准。

**继续验证**：关注 Hoopsalytics 的产品功能细节、用户反馈和是否公开 Demo。

**原始来源**：newsletter · Lenny Rachitsky · 12月8日 00:01 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"}


<a id="how-they-build"></a>
## 他们怎么做

_今天没有达到标准的一线构建实践；不会用泛泛观点补位。_

<a id="model-company-news"></a>
## 模型公司动态

### [Create and edit images in Search with Nano Banana 3, our best image model yet.](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.0/10

Google 在搜索中集成 Nano Banana 3 图像模型，用户可直接创建和编辑图片，展示了 AI 如何增强搜索体验。

**对做产品的启发**：Google 官方发布 Nano Banana 3 图像模型并集成到搜索，支持精确编辑和透明背景，属于新模型能力直接解锁新产品体验，对产品经理有启发。

**继续验证**：关注用户反馈和实际使用案例。

**原始来源**：rss · Google AI · 12月9日 01:00 北京时间 · [打开原文](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/){:target="_blank" rel="noopener noreferrer"}


### 其他值得留意

### [Canva’s new AI agent can design across its entire platform](https://www.theverge.com/tech/1052003/canva-cora-ai-agent-launch){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

Canva 推出 AI 智能体 Cora，可跨平台设计演示文稿、文档、网站和视频，解决多格式内容创作效率问题。

**对做产品的启发**：Canva 正式发布 AI 智能体 Cora，能跨平台生成演示、文档、网站等内容，属于已上线产品的重要功能更新，对理解 AI 智能体在创意工具中的落地有直接参考价值。

**继续验证**：关注 Cora 的实际使用体验、用户反馈和定价策略，以及是否开放 API。

**原始来源**：rss · Emma Roth · 12月9日 02:00 北京时间 · [打开原文](https://www.theverge.com/tech/1052003/canva-cora-ai-agent-launch){:target="_blank" rel="noopener noreferrer"}

### [Earshot: speech to text that stays on your device](https://simonwillison.net/2026/Dec/8/earshot/){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

Robert Wittams 把语音识别模型压缩到约 290MB 并跑在浏览器里，实现设备端实时转写，值得看端侧 AI 产品如何落地。

**对做产品的启发**：Robert Wittams 将 Cohere Transcript 2 Nano 量化并移植到 ONNX，实现浏览器内实时语音转文字，有可验证 Demo 和实际运行反馈，属于有产品、代码和用户反馈的一手案例，对初学者理解端侧 AI 产品有迁移价值，给 8.2 分。

**继续验证**：关注模型量化方法、浏览器兼容性和实际转写准确率反馈。

**原始来源**：rss · Simon Willison · 12月9日 06:38 北京时间 · [打开原文](https://simonwillison.net/2026/Dec/8/earshot/){:target="_blank" rel="noopener noreferrer"}

### [Doan](https://www.producthunt.com/products/doan){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.5/10

Doan 让用户先用编码代理设计界面再写代码，试图解决设计与开发脱节的问题，但细节有限。

**对做产品的启发**：Product Hunt 上发布 Doan，让用户在编码代理写代码前先设计界面，属于 AI 辅助设计工具，有明确使用场景，但来源为聚合平台且信息简略，需谨慎看待。

**继续验证**：查找产品官网和用户反馈。

**原始来源**：rss · Sinhyeok Kang · 12月8日 20:46 北京时间 · [打开原文](https://www.producthunt.com/products/doan){:target="_blank" rel="noopener noreferrer"}

### [Termi](https://www.producthunt.com/products/termi-3){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.3/10

Termi 为编码代理提供 macOS 终端，方便开发者管理 AI 编码任务，但缺乏详细功能说明。

**对做产品的启发**：Product Hunt 上发布 Termi，一个面向编码代理的 macOS 终端，属于开发者工具，有明确用途，但来源为聚合平台且信息简略。

**继续验证**：查找产品官网和用户评价。

**原始来源**：rss · Leonardo Lemos · 12月9日 01:51 北京时间 · [打开原文](https://www.producthunt.com/products/termi-3){:target="_blank" rel="noopener noreferrer"}

### [Scaling a coordinated response to critical vulnerabilities](https://openai.com/index/vulnerability-response-with-ai){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

OpenAI 用 Codex 协调漏洞响应和防御测试，展示了 AI 在安全运维中的实际用法，值得关注。

**对做产品的启发**：OpenAI 官方介绍使用 Codex 协调漏洞响应，属于 AI 在安全领域的应用案例，有具体实践，但非直接面向用户的产品，对产品经理有参考价值。

**继续验证**：关注 Codex 在安全领域的更多应用案例。

**原始来源**：rss · OpenAI News · 12月9日 02:00 北京时间 · [打开原文](https://openai.com/index/vulnerability-response-with-ai){:target="_blank" rel="noopener noreferrer"}

### [Invenio](https://www.producthunt.com/products/invenio){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Invenio 在 Mac 上推出离线 AI 搜索，可查找视频、照片和人脸，解决本地文件难检索的问题。

**对做产品的启发**：已上线的 Mac 端离线 AI 搜索产品，支持视频、照片和人脸搜索，解决本地隐私和检索效率问题，属于可验证的产品案例，对初学者理解端侧 AI 应用有参考价值。

**继续验证**：关注用户对离线搜索准确性和隐私保护的反馈，以及是否支持更多文件类型。

**原始来源**：rss · Igor Yusupov · 12月8日 22:18 北京时间 · [打开原文](https://www.producthunt.com/products/invenio){:target="_blank" rel="noopener noreferrer"}

### [See what worked in 2026 before you plan 2027, with Ask Advisor in Google Analytics.](https://blog.google/products/marketingplatform/analytics/end-of-year-analytics/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

Google Analytics 新增 Ask Advisor，用对话式 AI 帮助用户分析年度表现，展示了 AI 在数据分析中的落地。

**对做产品的启发**：Google Analytics 推出 Ask Advisor 功能，用对话式 Gemini 洞察诊断表现，属于 AI 增强分析工具，对产品经理有参考价值，但细节较少。

**继续验证**：关注该功能的具体使用场景和效果。

**原始来源**：rss · Google AI · 12月9日 01:00 北京时间 · [打开原文](https://blog.google/products/marketingplatform/analytics/end-of-year-analytics/){:target="_blank" rel="noopener noreferrer"}

### [⚡️ The State of Agentic Commerce — Jan Čurn, CEO of Apify](https://latent.space/p/apify/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Apify CEO 在播客里讨论 agent 自动购买 API 的商业形态，为探索 AI 产品变现提供思路。

**对做产品的启发**：Latent.Space 访谈 Apify CEO 讨论 agentic commerce，提出 agent 按结果付费购买 API 的思路，属于有身份从业者的行业观察，但缺乏具体产品数据和实践证据，给 7.2 分。

**继续验证**：关注 Apify 是否推出相关计费或 agent 支付功能。

**原始来源**：rss · Latent.Space · 12月9日 00:00 北京时间 · [打开原文](https://latent.space/p/apify/){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：Prompt Engineering（提示工程）：给 AI 的指令质量直接决定输出有没有用，同一组数据，提示词不同，结果可能从废话变成 actionable 建议
- **知识点**：RAG（检索增强生成）：把领域知识（比如&#x27;pace 这个数字越大代表越慢&#x27;）提前告诉 AI，避免模型凭常识猜错
- **知识点**：Function Calling（函数调用）：AI 不只是聊天，可以按固定格式输出结构化报告（阵容名单、训练要点），方便下游直接使用
- **知识点**：Agent（代理）：能自主执行任务的 AI 程序，不只是聊天，还能调用工具、读写文件
- **动手练习**：找一个你熟悉的领域（如健身、游戏、股票），用 Claude 或 ChatGPT：① 收集 10 行原始数据；② 写一段详细提示词，说明每个数字什么意思、你关心什么；③ 让 AI 输出一份&#x27;给外行看的建议报告&#x27;；④ 故意说一个判断错误，看 AI 会不会纠正你
- **动手练习**：如果你有 Azure/Foundry 账号：创建一个托管代理，选 OpenCode，发起一个会话，让它写一段 Python 并运行，观察 home 文件夹是否保留；再开一个新会话，确认文件没串。没有账号的话，在本地用 Docker 模拟沙箱概念，跑一个开源编码工具对比体验。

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
