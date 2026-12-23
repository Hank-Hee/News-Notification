---
layout: default
title: "AI产品情报 · 2026-12-23"
date: 2026-12-23
lang: zh
---

**日期**：2026-12-23　 **更新时间**：2026-12-23 13:59 北京时间

> 从 187 条内容中筛选出 12 条重要资讯。


<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- OpenAI 为金融服务版 ChatGPT 接入 GPT-6.3 Astra，增强金融推理、搜索和公司筛选，值得关注垂直 AI 产品落地。
- OpenAI Codex 发布 rust-v0.180.0，新增推理强度与审批控制、长任务实时进度和运行中会话管理，并修复导出与断线恢复问题。
- Cognition 把 AI 编程代理 Devin 带到 iPhone 和 iPad，让开发者不用坐在电脑前也能派发编码任务、审查和合并代码，值得看它如何把 Agent 工作流搬进移动端。
- Meta 让个人 Muse 代理能与亲友同事的代理在后台互通信息、协同目标，值得看多代理协作如何进入日常产品。
- Lovable 官方展示如何用 AI 构建陶艺工作室预约系统，适合初学者理解 AI 生成垂直应用的过程。

<a id="product-teardown"></a>
## 产品拆解

### 1. [ChatGPT 金融服务版接入 GPT-6.3 Astra，新增金融推理与搜索功能](https://openai.com/index/chatgpt-financial-services-updates){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：OpenAI 为金融服务版 ChatGPT 接入 GPT-6.3 Astra，增强金融推理、搜索和公司筛选，值得关注垂直 AI 产品落地。

**评分**：8.2 / 10　 **证据**：一手信息

**产品 / 团队**：ChatGPT for Financial Services / OpenAI News

**目标用户**：金融机构从业者（研究员、风控、运营、客户经理等）

**它是什么**：OpenAI 面向金融行业的垂直版 ChatGPT，内置金融数据并升级底层模型，帮从业者做研究、建模和生成客户材料。

**用户问题**：金融从业者需要同时查阅财报、盈利电话会记录、市场新闻、私募公司数据和内部研报，信息分散且手动整合耗时；还要把分析结果快速转成客户可用的材料。

**使用流程**：
1. 上传或引用金融资料（财报、盈利电话会、市场新闻等）
2. 用自然语言提问，让 AI 对比数据变化并解释原因
3. 使用公司筛选工具按条件过滤目标企业
4. 导出 AI 生成的分析结论或客户就绪的报告

**AI 在做什么**：AI 负责读取多源金融数据、执行推理分析、对比差异、解释原因，并生成可直接交付的研究材料。

**怎么实现**：本质是在 ChatGPT 对话界面背后接一个金融专用数据层，让大模型能调用结构化财务数据和非结构化文本（如新闻、电话会纪要），再用更强的推理模型（GPT-6.3 Astra）把杂乱信息串成有逻辑的结论。

**需要理解的知识点**：
1. 垂直 AI 产品：不是通用聊天机器人，而是针对一个行业（这里是金融）封装好数据和工作流，降低使用门槛
2. RAG（检索增强生成）：AI 不是死记硬背金融知识，而是实时去查数据库和文档，再基于查到的内容回答，减少胡说八道
3. Function Calling（函数调用）：AI 遇到特定任务（如筛选公司、拉取财报）时，会自动调用预设好的工具函数来完成

**动手练习**：打开 OpenAI 官网的金融解决方案页面，用免费或试用账号上传一份公开上市公司的季度财报 PDF，尝试用中文提问：&#x27;这家公司的营收环比变化多少？主要原因是什么？&#x27; 对比 AI 回答与你自己阅读 PDF 的结论，记录 AI 漏掉或理解错的地方。

**已知限制**：GPT-6.3 Astra 的具体参数和训练数据截止日期未公开；金融搜索的数据源覆盖范围（哪些交易所、哪些语言）未公开；定价和企业合规认证细节未公开；目前无法确认个人用户是否可直接购买，还是仅限企业客户。

**原始来源**：rss · OpenAI News · 12月23日 03:00 北京时间 · [打开原文](https://openai.com/index/chatgpt-financial-services-updates){:target="_blank" rel="noopener noreferrer"}

---
### 2. [OpenAI Codex 发布 Rust 版 v0.180.0：新增推理强度控制、自动审批与长任务实时进度](https://github.com/openai/codex/releases/tag/rust-v0.180.0){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：OpenAI Codex 发布 rust-v0.180.0，新增推理强度与审批控制、长任务实时进度和运行中会话管理，并修复导出与断线恢复问题。

**评分**：7.8 / 10　 **证据**：一手信息

**产品 / 团队**：OpenAI Codex CLI \(rust-v0.180.0\) / github-actions\[bot\]

**目标用户**：需要在终端/命令行里用 AI 辅助编程的开发者，尤其是习惯 CLI 工作流的技术用户

**它是什么**：OpenAI 开发的 AI 编程助手命令行工具，能自动写代码、改 bug、执行开发任务

**用户问题**：之前用 Codex 时，用户没法精细控制 AI 的推理深度（花多少算力想问题）、长任务跑多久不知道进度、会话断了不好恢复、每次操作都要手动点批准很烦

**使用流程**：
1. 安装或更新到 rust-v0.180.0：\`codex --version\` 确认版本
2. 用 \`codex exec --effort high &#x27;你的任务描述&#x27;\` 启动任务，AI 会用更强的推理模式执行
3. 长任务（比如 MCP 工具调用）会在终端实时显示进度条，可随时 \`Ctrl+C\` 后 \`codex resume &lt;会话名&gt;\` 恢复
4. 符合条件的 workspace-write 操作自动获批，不用每次都手动确认

**AI 在做什么**：AI 作为&#x27;执行代理&#x27;，根据用户指令自主规划步骤、调用工具、读写文件，并按设定的推理强度（effort）和审批策略完成任务

**怎么实现**：Codex 本质上是一个&#x27;Agent（智能体）&#x27;——你把任务说给它，它会自己拆解成多步，每步决定调用什么工具（读文件、写代码、搜索等）。这次更新加了几个&#x27;旋钮&#x27;：--effort 控制它&#x27;想多深&#x27;，--verbosity 控制它&#x27;说多少&#x27;，审批策略控制它&#x27;能自动做多少&#x27;。长任务进度是通过持续轮询后台任务状态，实时刷到终端界面上。会话恢复则是把对话历史和断点状态存起来，下次启动时接着聊。

**需要理解的知识点**：
1. Agent（智能体）：不只是问答，AI 能自主规划多步操作、调用外部工具完成复杂任务的系统
2. MCP（Model Context Protocol）：一种让 AI 工具标准化通信的协议，Codex 通过它连接文件系统、数据库等外部能力
3. 推理强度（Reasoning Effort）：像调风扇档位一样控制 AI &#x27;思考时间&#x27;，high 更准但更慢更贵，low 更快更省

**动手练习**：30 分钟动手：安装 Codex CLI v0.180.0，用 \`codex exec --effort medium --verbosity detailed &#x27;写一个 Python 脚本，读取当前目录所有 .txt 文件并统计词频，输出到 word\_count.json&#x27;\` 执行任务，观察终端里的推理摘要和进度展示；任务中途按 Ctrl+C 中断，再用 \`codex list\` 找到会话 ID，执行 \`codex resume &lt;ID&gt;\` 恢复，验证断线恢复功能

**已知限制**：自动审批的&#x27;符合条件&#x27;具体判定标准未公开；MCP 任务最长支持多久、是否有超时限制未公开；--reasoning-summary 的摘要生成机制（是模型自己总结还是规则模板）未公开；Cloud 线程的断线恢复在 Windows 上的表现是否有差异未验证

**原始来源**：github · github-actions\[bot\] · 12月23日 09:47 北京时间 · [打开原文](https://github.com/openai/codex/releases/tag/rust-v0.180.0){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

### [Why AI is creating a boom of new artists \| Inside the next creator economy](https://www.lennysnewsletter.com/p/why-ai-is-creating-a-boom-of-new){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

Lenny Rachitsky 讨论 AI 如何催生新一波创作者，帮助理解 AI 对创作者经济的影响。

**对做产品的启发**：Lenny Rachitsky 的 Newsletter 讨论 AI 催生新创作者经济，属于高信噪比行业观察，但缺少具体产品案例和可验证反馈，处于 7 分边缘。

**继续验证**：关注文中是否引用具体 AI 产品案例和创作者反馈。

**原始来源**：newsletter · Lenny Rachitsky · 12月22日 21:31 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/why-ai-is-creating-a-boom-of-new){:target="_blank" rel="noopener noreferrer"}

### [Anthropic’s guardrails against open science will rapidly increase AI risk](https://www.interconnects.ai/p/anthropics-guardrails-against-open){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

Nathan Lambert 批评 Anthropic 限制开放科学的研究防护政策，认为这会加速 AI 风险。

**对做产品的启发**：Nathan Lambert 对 Anthropic 研究防护政策的批评性分析，有明确观点和一手引用，属于高信噪比行业观察，但非产品实践，对初学者迁移价值有限。

**继续验证**：跟踪 Anthropic 是否回应批评并调整研究开放政策。

**原始来源**：newsletter · Nathan Lambert · 12月19日 22:24 北京时间 · [打开原文](https://www.interconnects.ai/p/anthropics-guardrails-against-open){:target="_blank" rel="noopener noreferrer"}


<a id="how-they-build"></a>
## 他们怎么做

### [What if your data analytics agent can learn in between requests?](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

GitHub 分享了内部数据分析 Agent Qubot 如何尝试在两次请求之间学习，让初学者看到 Agent 产品自我改进的一种构建思路。

**对做产品的启发**：GitHub 官方博客披露内部数据分析 Agent Qubot 第二季的构建过程，核心是让 Agent 在请求之间学习，属于有明确构建实践的一手案例，对理解 Agent 产品迭代有迁移价值；但正文信息较简略，缺少具体用户反馈与指标。

**继续验证**：关注 Qubot 后续是否公开架构细节、学习机制效果指标及是否开源。

**原始来源**：rss · Tobias Tschuemperlin · 12月23日 00:00 北京时间 · [打开原文](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/){:target="_blank" rel="noopener noreferrer"}

### [Every Preview Runs On Oj](https://lovable.dev/blog/every-preview-runs-on-oj){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Lovable 官方说明其每个预览都运行在 Oj 上，帮助理解 AI 生成应用如何被托管和运行。

**对做产品的启发**：Lovable 官方博客介绍预览运行基础设施，属于产品构建过程的一手技术实践，对理解 AI 生成应用如何落地有迁移价值，但缺少用户反馈和具体指标。

**继续验证**：关注 Oj 的架构细节、性能指标及是否开放给开发者。

**原始来源**：public\_web · Lovable Blog · 12月22日 20:00 北京时间 · [打开原文](https://lovable.dev/blog/every-preview-runs-on-oj){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

_今天没有值得单独展开的模型公司一手动态。_

### 其他值得留意

### [Cognition brings its AI coding agent Devin to iPhone and iPad](https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

Cognition 把 AI 编程代理 Devin 带到 iPhone 和 iPad，让开发者不用坐在电脑前也能派发编码任务、审查和合并代码，值得看它如何把 Agent 工作流搬进移动端。

**对做产品的启发**：Devin 是已有真实用户反馈的 AI 编程 Agent，此次把任务委派、PR 审查和合并搬到 iPhone/iPad，属于明确的产品形态扩展，能让初学者直观看到 Agent 在移动端如何介入开发流程；但报道来自媒体而非官方一手，且缺少具体使用数据，因此未进 8 分以上。

**继续验证**：值得追踪官方发布说明、实际移动端使用反馈，以及是否披露任务完成率或用户数据。

**原始来源**：rss · Sarah Perez · 12月23日 00:41 北京时间 · [打开原文](https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/){:target="_blank" rel="noopener noreferrer"}

### [Meta Muses can now talk to each other](https://www.theverge.com/tech/1060822/meta-muse-agent-network-shared-spaces){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

Meta 让个人 Muse 代理能与亲友同事的代理在后台互通信息、协同目标，值得看多代理协作如何进入日常产品。

**对做产品的启发**：Meta 官方宣布 Muse 代理可互相通信协作，属于真实产品功能增量；但报道未给出用户反馈或具体使用案例，且非一手来源，暂列有明确迁移增量。

**继续验证**：关注 Muse Network 的隐私边界、实际可用范围及用户反馈。

**原始来源**：rss · Jess Weatherbed · 12月22日 18:41 北京时间 · [打开原文](https://www.theverge.com/tech/1060822/meta-muse-agent-network-shared-spaces){:target="_blank" rel="noopener noreferrer"}

### [Pottery Studio Booking System](https://lovable.dev/blog/pottery-studio-booking-system){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.5/10

Lovable 官方展示如何用 AI 构建陶艺工作室预约系统，适合初学者理解 AI 生成垂直应用的过程。

**对做产品的启发**：Lovable 官方展示陶艺工作室预约系统的构建案例，属于有明确场景和构建过程的一手产品案例，能让初学者理解 AI 在应用生成中的角色，但缺少真实用户反馈。

**继续验证**：关注该案例是否附带可体验 Demo、代码或用户使用反馈。

**原始来源**：public\_web · Lovable Blog · 12月22日 16:00 北京时间 · [打开原文](https://lovable.dev/blog/pottery-studio-booking-system){:target="_blank" rel="noopener noreferrer"}

### [Batch processing now available in beta on AI Gateway](https://vercel.com/changelog/batch-processing-now-available-on-ai-gateway){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.4/10

Vercel 在 AI Gateway 推出批量处理 beta，让开发者用现有 SDK 异步跑评估、分类和批量抽取任务，并按供应商批量折扣价计费。

**对做产品的启发**：Vercel 官方在 AI Gateway 上线批量处理 beta，支持异步文本生成、兼容现有 SDK 且不存储载荷；对构建评估、分类和批量抽取类产品有直接迁移价值。

**继续验证**：关注 beta 支持的模型范围、webhook 稳定性及实际成本节省。

**原始来源**：rss · Jerilyn Zheng · 12月23日 01:00 北京时间 · [打开原文](https://vercel.com/changelog/batch-processing-now-available-on-ai-gateway){:target="_blank" rel="noopener noreferrer"}

### [Google admits AI search is making ‘far fewer people’ visit websites](https://www.theverge.com/tech/1060907/google-admits-ai-reducing-search-traffic-websites){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Google 承认 AI 搜索功能让“远更少的人”点击进入来源网站，这对依赖搜索流量的内容产品和独立开发者是重要信号。

**对做产品的启发**：Google 承认 AI 搜索功能显著减少网站点击流量，是影响内容生态与产品分发的重要行业信号，对做内容型 AI 产品的构建者有参考价值；但属于行业观察而非构建实践。

**继续验证**：关注 Google 后续是否调整 AI 搜索展示方式及对内容创作者的影响。

**原始来源**：rss · Jess Weatherbed · 12月22日 21:27 北京时间 · [打开原文](https://www.theverge.com/tech/1060907/google-admits-ai-reducing-search-traffic-websites){:target="_blank" rel="noopener noreferrer"}

### [Expanding Safeguards Ai Research](https://www.anthropic.com/news/expanding-safeguards-ai-research){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Anthropic 更新了 AI 研究安全防护措施，试图控制前沿研究知识的扩散，值得关注模型公司如何划定开放边界。

**对做产品的启发**：Anthropic 官方发布 AI 研究安全防护更新，属于模型公司核心政策动态，对理解前沿模型公司的开放边界有参考价值，但非产品案例，对初学者直接迁移有限。

**继续验证**：观察该政策是否影响外部研究者获取模型能力或研究资源。

**原始来源**：public\_web · Anthropic News · 12月20日 00:01 北京时间 · [打开原文](https://www.anthropic.com/news/expanding-safeguards-ai-research){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：垂直 AI 产品：不是通用聊天机器人，而是针对一个行业（这里是金融）封装好数据和工作流，降低使用门槛
- **知识点**：RAG（检索增强生成）：AI 不是死记硬背金融知识，而是实时去查数据库和文档，再基于查到的内容回答，减少胡说八道
- **知识点**：Function Calling（函数调用）：AI 遇到特定任务（如筛选公司、拉取财报）时，会自动调用预设好的工具函数来完成
- **知识点**：Agent（智能体）：不只是问答，AI 能自主规划多步操作、调用外部工具完成复杂任务的系统
- **动手练习**：打开 OpenAI 官网的金融解决方案页面，用免费或试用账号上传一份公开上市公司的季度财报 PDF，尝试用中文提问：&#x27;这家公司的营收环比变化多少？主要原因是什么？&#x27; 对比 AI 回答与你自己阅读 PDF 的结论，记录 AI 漏掉或理解错的地方。
- **动手练习**：30 分钟动手：安装 Codex CLI v0.180.0，用 \`codex exec --effort medium --verbosity detailed &#x27;写一个 Python 脚本，读取当前目录所有 .txt 文件并统计词频，输出到 word\_count.json&#x27;\` 执行任务，观察终端里的推理摘要和进度展示；任务中途按 Ctrl+C 中断，再用 \`codex list\` 找到会话 ID，执行 \`codex resume &lt;ID&gt;\` 恢复，验证断线恢复功能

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
