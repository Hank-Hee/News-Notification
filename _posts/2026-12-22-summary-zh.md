---
layout: default
title: "AI产品情报 · 2026-12-22"
date: 2026-12-22
lang: zh
---

**日期**：2026-12-22　 **更新时间**：2026-12-22 14:43 北京时间

> 从 180 条内容中筛选出 11 条重要资讯。


<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- Instinct 与亚马逊达成合作，成为首个获准在推荐中接入亚马逊商品列表的第三方个人 AI 助手，值得看 AI Agent 如何进入电商购物场景。
- Simon Willison 发布 Datasette 文件管理插件 datasette-files，解决数据表与文件附件关联存储的问题，并提供浏览器内可试用的预览。
- OpenAI 发布 openai-agents-python v0.29.0，新增可选 A2A Agent 执行器、非流式任务协作取消，并在 GPT-Live 示例中加入摄像头辅助服装库存检查。
- Claire Vo 用一周时间实测 Claude Opus 5.6 和 Sonnet 5.6 做真实业务与副业项目，分享了成本、自主运行和失败案例，对产品选型有参考价值。
- GitHub 员工分享日常使用的 Copilot skills 和自建方法，展示了具体工作流和自动化场景，对构建 AI 产品有参考价值。

<a id="product-teardown"></a>
## 产品拆解

### 1. [Instinct 成为首个获准接入亚马逊商品列表的第三方 AI 助手](https://www.theverge.com/tech/1060096/amazon-shopping-instinct-ai-agent-integration){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Instinct 与亚马逊达成合作，成为首个获准在推荐中接入亚马逊商品列表的第三方个人 AI 助手，值得看 AI Agent 如何进入电商购物场景。

**评分**：8.2 / 10　 **证据**：媒体报道

**产品 / 团队**：Instinct / Jess Weatherbed

**目标用户**：未公开

**它是什么**：一个个人 AI 助手（Agent），能直接在对话里给你推荐亚马逊上的真实商品，而不是只给文字建议。

**用户问题**：以前想让 AI 帮忙买东西，AI 只能泛泛推荐&#x27;买某某牌子的耳机&#x27;，给不出具体链接、价格、库存；或者像 Meta 的 Muse 这类工具直接被亚马逊封掉，根本进不去平台。

**使用流程**：
1. 用户向 Instinct 提出购物需求（比如&#x27;推荐一款降噪耳机&#x27;）
2. Instinct 的 AI Agent 理解意图，去亚马逊查商品列表
3. AI 把符合条件的真实商品（带链接、价格等）推荐给用户
4. 用户点击跳转亚马逊完成购买

**AI 在做什么**：负责理解用户想买什么，然后去亚马逊平台筛选、匹配具体商品，再把结果整理好告诉用户。

**怎么实现**：Instinct 和亚马逊签了正式合作，拿到了官方 API 或数据接口的权限，所以它的 Agent 能实时查到亚马逊的商品库。其他没合作的 AI 要么只能爬网页（容易被封），要么完全进不去。

**需要理解的知识点**：
1. AI Agent：不只是聊天，还能自己执行任务的 AI，比如帮你搜商品、比价、下单
2. Function Calling（函数调用）：AI 判断&#x27;用户要买东西&#x27;后，自动调用一个查商品的外部工具，而不是只靠训练时的死知识
3. 平台授权 vs 爬虫：大平台（如亚马逊）的数据不是谁都能用，正式合作和偷偷爬取有本质区别

**动手练习**：打开 ChatGPT/Claude，试着让它&#x27;推荐一款 200 元以内的蓝牙音箱并给出京东/淘宝链接&#x27;，观察它是否能给真实链接，还是只能泛泛描述。然后思考：如果 AI 要给出真实链接，平台方需要开放什么？

**已知限制**：未公开具体是 API 接入还是其他技术方式；未公开用户规模或覆盖商品类目；未公开是否支持直接下单还是仅推荐跳转；未公开亚马逊是否对推荐结果有排序干预或商业分成。

**原始来源**：rss · Jess Weatherbed · 12月21日 22:00 北京时间 · [打开原文](https://www.theverge.com/tech/1060096/amazon-shopping-instinct-ai-agent-integration){:target="_blank" rel="noopener noreferrer"}

---
### 2. [Datasette Files：给数据表加上文件附件管理功能](https://simonwillison.net/2026/Dec/21/datasette-files/){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Simon Willison 发布 Datasette 文件管理插件 datasette-files，解决数据表与文件附件关联存储的问题，并提供浏览器内可试用的预览。

**评分**：7.2 / 10　 **证据**：一手信息

**产品 / 团队**：datasette-files / Simon Willison

**目标用户**：用 Datasette 做数据发布、数据探索的开发者、数据记者、小型团队

**它是什么**：Datasette 的一个开源插件，让数据库里的行（row）能关联存储和管理文件

**用户问题**：以前 Datasette 只擅长管结构化数据表，但没法把图片、PDF、文档等文件和表里的某一行绑在一起存储和展示

**使用流程**：
1. 安装插件并配置存储后端（数据库 BLOB、本地磁盘或 S3 等对象存储）
2. 上传文件，选择挂到现有某一行，或批量上传自动生成新行
3. 在 Datasette 网页界面里浏览、下载、管理这些文件
4. （可选）用 Datasette Lite 在浏览器里直接试用，无需安装

**AI 在做什么**：未公开；本产品不涉及 AI 模型调用

**怎么实现**：插件给 Datasette 加了一层&quot;文件源（source）&quot;抽象，每个源就是一个存储后端的连接配置。文件内容实际存在哪（数据库、硬盘、S3）由后端插件决定，但对外暴露统一的 slug 和接口，让表里的行能通过外键或关联机制指向具体文件

**需要理解的知识点**：
1. BLOB：数据库里存二进制大对象（比如图片、视频）的字段类型，适合小文件直接塞数据库
2. 对象存储（Object Storage）：像 S3 这种把文件当独立对象、通过 HTTP 存取的云服务，适合大文件或需要公网访问的场景
3. 插件架构：Datasette 本身不硬编码功能，而是通过插件扩展，这是开源工具常见的&quot;核心轻、生态重&quot;设计

**动手练习**：打开 https://lite.datasette.io/?install=datasette/datasette-files@37b8563&amp;root=1&amp;data=1\#/-/files，在浏览器里上传一张图片并创建一行记录，然后观察 URL 结构和存储方式；再尝试用 GitHub 上的 datasette-files 仓库在本地跑一个 Datasette 实例，对比浏览器版和本地版的文件持久化差异

**已知限制**：未公开具体支持的文件大小上限、并发上传性能、权限控制粒度；S3 后端插件 datasette-files-s3 的成熟度未经验证

**原始来源**：rss · Simon Willison · 12月22日 04:27 北京时间 · [打开原文](https://simonwillison.net/2026/Dec/21/datasette-files/){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

### [My honest Opus 5.6 and Sonnet 5.6 review](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.4/10

Claire Vo 用一周时间实测 Claude Opus 5.6 和 Sonnet 5.6 做真实业务与副业项目，分享了成本、自主运行和失败案例，对产品选型有参考价值。

**对做产品的启发**：Claire Vo 在 Lenny&#x27;s Newsletter 分享一周真实业务测试，包含 Devin clone 在 Vercel Sandbox 上每次 0.14 美元、自主运行 12 小时等具体案例和失败经验，属于有身份可核验的从业者一手实践，对产品经理理解模型能力边界和成本有直接迁移价值。

**继续验证**：关注她后续是否公开 Devin clone 的代码或更多提示词修复细节。

**原始来源**：newsletter · Claire Vo · 12月22日 04:38 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas){:target="_blank" rel="noopener noreferrer"}


<a id="how-they-build"></a>
## 他们怎么做

### [These are the Copilot skills GitHub employees use every day](https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.9/10

GitHub 员工分享日常使用的 Copilot skills 和自建方法，展示了具体工作流和自动化场景，对构建 AI 产品有参考价值。

**对做产品的启发**：GitHub 官方博客分享五名员工日常使用的 Copilot skills 及如何自建 skill，属于产品创建者一手实践，能帮助初学者理解具体工作流和自动化场景，有明确可迁移增量。

**继续验证**：关注 GitHub 是否发布 skill 模板或开发者案例。

**原始来源**：rss · Ashley Wolf · 12月22日 00:00 北京时间 · [打开原文](https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

### [Anthropic debuts new models with controversial restrictions on AI research](https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.0/10

Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6 并限制模型协助部分 AI 研究，值得关注其能力提升与使用限制对产品设计的影响。

**对做产品的启发**：Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6 并限制模型参与部分 AI 研究，属于模型公司能力与使用政策的重要动态，对产品设计有直接约束。

**继续验证**：关注限制条款的具体范围、开发者反馈与实际可用性。

**原始来源**：rss · Hayden Field · 12月22日 03:00 北京时间 · [打开原文](https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions){:target="_blank" rel="noopener noreferrer"}

### [OpenAI Voyager](https://openai.com/index/voyager/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.8/10

OpenAI 发布 Voyager 模型，社区讨论其访问限制和芯片设计能力，值得关注其能力边界与开放策略。

**对做产品的启发**：OpenAI 官方发布 Voyager，HN 有 611 分、404 条讨论，社区讨论集中在访问限制和 EDA 能力，属于模型公司一手能力动态且有高热度真实反馈，对判断新模型能力边界有参考价值。

**继续验证**：关注 Voyager 的访问权限、定价以及是否有开发者获得实际使用反馈。

**原始来源**：hackernews · thm · 12月21日 21:58 北京时间 · [打开原文](https://openai.com/index/voyager/){:target="_blank" rel="noopener noreferrer"}

### [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

Kimi 发布 K3.2 Flash 模型，社区讨论其价格与 DeepSeek 的对比及本地运行可能性，值得关注其产品定位。

**对做产品的启发**：Kimi 官方发布 K3.2 Flash 模型，HN 有 414 分、92 条讨论，社区关注价格、本地运行可能性和已知限制，属于模型公司一手能力动态且有真实讨论反馈，对产品选型有参考价值。

**继续验证**：关注模型尺寸、定价细节以及是否有开发者将其集成到实际产品中。

**原始来源**：hackernews · tocariimaa · 12月22日 10:10 北京时间 · [打开原文](https://www.kimi.ai/blog/kimi-k3-2-flash){:target="_blank" rel="noopener noreferrer"}

### [OpenAI is loosening restrictions on its models for cybersecurity pros](https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

OpenAI 因企业客户抱怨而发布新的网络安全模型，帮助防御者更快修补系统，值得关注其能否催生安全类 AI 产品。

**对做产品的启发**：OpenAI 发布面向网络安全防御者的新模型并放宽限制，属于模型公司能力动态，能直接催生安全类 AI 产品，但报道细节有限。

**继续验证**：关注模型的具体能力边界、定价与安全团队的实际使用反馈。

**原始来源**：rss · Tim Fernholz · 12月22日 05:35 北京时间 · [打开原文](https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/){:target="_blank" rel="noopener noreferrer"}


### 其他值得留意

### [openai/openai-agents-python released v0.29.0](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

OpenAI 发布 openai-agents-python v0.29.0，新增可选 A2A Agent 执行器、非流式任务协作取消，并在 GPT-Live 示例中加入摄像头辅助服装库存检查。

**对做产品的启发**：官方 SDK 版本发布，含 A2A Agent executor、协作式取消与 GPT-Live 示例等可验证代码增量，对构建 Agent 产品有直接参考价值，但属常规版本迭代。

**继续验证**：关注 A2A 执行器在真实多 Agent 场景中的采用情况与后续版本稳定性。

**原始来源**：github · openai-sdks\[bot\] · 12月22日 05:11 北京时间 · [打开原文](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0){:target="_blank" rel="noopener noreferrer"}

### [How Y Combinator Reinvented Itself for AI \| Jared Friedman, Y Combinator](https://latent.space/p/how-y-combinator-reinvented-itself-for-ai-jared-friedman-y-combinator/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.4/10

Latent Space 访谈 YC 合伙人 Jared Friedman，讨论 YC 如何为 AI 重构自身，以及下一波机会是为 Agent 而不是为人做产品。

**对做产品的启发**：有身份可核验的播客访谈，涉及 YC 公司批次内达到 200 万美元 ARR 与为 Agent 而非人构建产品的判断，属于高信噪比行业观察，但缺少具体产品案例细节。

**继续验证**：关注访谈中提到的具体 YC 公司案例与 ARR 数据来源。

**原始来源**：rss · Basil Chatha · 12月22日 03:58 北京时间 · [打开原文](https://latent.space/p/how-y-combinator-reinvented-itself-for-ai-jared-friedman-y-combinator/){:target="_blank" rel="noopener noreferrer"}

### [Expanding Safeguards Ai Research](https://www.anthropic.com/news/expanding-safeguards-ai-research){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Anthropic 更新了 AI 研究安全防护措施，试图控制前沿研究知识的扩散，值得关注模型公司如何划定开放边界。

**对做产品的启发**：Anthropic 官方发布 AI 研究安全防护更新，属于模型公司核心政策动态，对理解前沿模型公司的开放边界有参考价值，但非产品案例，对初学者直接迁移有限。

**继续验证**：观察该政策是否影响外部研究者获取模型能力或研究资源。

**原始来源**：public\_web · Anthropic News · 12月20日 00:01 北京时间 · [打开原文](https://www.anthropic.com/news/expanding-safeguards-ai-research){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：AI Agent：不只是聊天，还能自己执行任务的 AI，比如帮你搜商品、比价、下单
- **知识点**：Function Calling（函数调用）：AI 判断&#x27;用户要买东西&#x27;后，自动调用一个查商品的外部工具，而不是只靠训练时的死知识
- **知识点**：平台授权 vs 爬虫：大平台（如亚马逊）的数据不是谁都能用，正式合作和偷偷爬取有本质区别
- **知识点**：BLOB：数据库里存二进制大对象（比如图片、视频）的字段类型，适合小文件直接塞数据库
- **动手练习**：打开 ChatGPT/Claude，试着让它&#x27;推荐一款 200 元以内的蓝牙音箱并给出京东/淘宝链接&#x27;，观察它是否能给真实链接，还是只能泛泛描述。然后思考：如果 AI 要给出真实链接，平台方需要开放什么？
- **动手练习**：打开 https://lite.datasette.io/?install=datasette/datasette-files@37b8563&amp;root=1&amp;data=1\#/-/files，在浏览器里上传一张图片并创建一行记录，然后观察 URL 结构和存储方式；再尝试用 GitHub 上的 datasette-files 仓库在本地跑一个 Datasette 实例，对比浏览器版和本地版的文件持久化差异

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
