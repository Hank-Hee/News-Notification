---
layout: default
title: "AI产品情报 · 2026-12-04"
date: 2026-12-04
lang: zh
---

**日期**：2026-12-04　 **更新时间**：2026-12-04 09:04 北京时间

> 从 173 条内容中筛选出 10 条重要资讯。


<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- The Verge 记者在黑色星期五实测多家 AI 购物智能体，结果它们没能替她完成购买，暴露出自主购物在真实场景中的短板。
- Google 发布实验性 AI 游戏创作工具 Pillowfort，用 Gemini 4 让用户和 AI 一起搭建、修改并发布 2D 和 3D 游戏。
- Intuit 与 OpenAI 合作构建 NightFalcon，用 AI 自动调查安全事件并指导修复，值得看是企业安全场景的 AI 落地案例。
- 律所 Pillsbury 用 OpenAI 让律师调用所内过往工作成果，同时保留法律判断，值得看是法律垂直场景的 AI 知识复用案例。
- Anthropic 推出 Claude Science AI Workbench，帮科研人员用 AI 处理科学工作，值得看是因为这是模型公司直接做垂直科研产品的案例。

<a id="product-teardown"></a>
## 产品拆解

### 1. [黑色星期五实测：AI 购物智能体集体翻车](https://www.theverge.com/report/1049633/black-friday-cyber-monday-agentic-ai-shopping-test){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：The Verge 记者在黑色星期五实测多家 AI 购物智能体，结果它们没能替她完成购买，暴露出自主购物在真实场景中的短板。

**评分**：8.5 / 10　 **证据**：一手信息

**产品 / 团队**：未公开（涉及多家公司的 AI 购物智能体，文中未逐一列明具体产品名） / Mia Sato

**目标用户**：希望在购物季让 AI 自动比价、下单的消费者

**它是什么**：The Verge 记者对多家科技公司推出的消费级 AI 购物智能体进行的一手实测报道，记录它们在真实大促场景中未能完成代购的结果

**用户问题**：黑色星期五促销密集、商品库存变化快，用户想省时间，让 AI 自动搜索商品、走完结账流程并完成购买

**使用流程**：
1. 用户向 AI 智能体提出购物需求（如想买的商品、预算）
2. AI 读取用户邮件或自行浏览电商网站，搜索匹配商品
3. AI 尝试将商品加入购物车并推进结账流程
4. 用户收到确认请求后批准，AI 理论上应自动完成支付

**AI 在做什么**：AI 负责浏览网页、比价、填地址、推进结账，并在获得用户批准后尝试完成最终购买

**怎么实现**：这类智能体本质是&#x27;能操作浏览器的 Agent&#x27;——Agent（智能体）就是 AI 不只回答问题，还能自己决定下一步动作，比如点击网页、填表单。它需要结合 RAG（让 AI 能查用户邮件里的历史偏好）和 Function Calling（让 AI 能调用&#x27;打开网页&#x27;&#x27;点击购买&#x27;等外部工具），但实测中它们在复杂的真实电商页面上频繁卡住

**需要理解的知识点**：
1. Agent：不只是聊天的 AI，而是能自主规划步骤、调用工具去执行任务的系统
2. Function Calling：让大模型能&#x27;动手&#x27;操作外部程序（如浏览器），而不是只输出文字
3. RAG（检索增强生成）：让 AI 先查用户的私有信息（如邮件、历史订单），再基于这些记忆来做推荐

**动手练习**：30 分钟练习：用 Claude 或 GPT-4 的&#x27;Projects&#x27;功能，上传一份你自己的购物清单（模拟 RAG），然后尝试让它一步步写出&#x27;买某款耳机&#x27;的执行计划，观察它在哪一步会要求你补充信息——这能体会真实 Agent 需要处理多少模糊决策

**已知限制**：文中未公开具体测试了哪几家公司的哪几款产品；未公开失败的技术根因（是网页反爬虫、支付安全验证、还是 AI 规划错误）；未公开各产品的具体完成率数据

**原始来源**：rss · Mia Sato · 12月4日 01:42 北京时间 · [打开原文](https://www.theverge.com/report/1049633/black-friday-cyber-monday-agentic-ai-shopping-test){:target="_blank" rel="noopener noreferrer"}

---
### 2. [Google 推出 AI 协作游戏创作实验工具 Pillowfort](https://www.theverge.com/tech/1049659/google-pillowfort-labs-ai-experiment-gaming){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Google 发布实验性 AI 游戏创作工具 Pillowfort，用 Gemini 4 让用户和 AI 一起搭建、修改并发布 2D 和 3D 游戏。

**评分**：8.2 / 10　 **证据**：媒体报道

**产品 / 团队**：Pillowfort / Jay Peters

**目标用户**：想快速做原型或完整游戏、但不太会写代码的个人开发者和小型游戏工作室

**它是什么**：Google 的一个实验性网页工具，让用户用自然语言和 AI 一起从零开始做 2D/3D 游戏，做完还能直接发布。

**用户问题**：传统游戏开发门槛高：要学引擎、写代码、做美术，从想法到可玩原型周期长；单人或小团队资源有限，迭代慢。

**使用流程**：
1. 用自然语言描述游戏想法，AI 生成初始 2D/3D 游戏原型
2. 通过对话让 AI 修改规则、美术、关卡等，反复迭代
3. 人工测试玩法，随时调整需求
4. 完成后直接发布游戏，让别人能玩

**AI 在做什么**：AI（Gemini 4）负责把用户的文字描述转成可运行的游戏代码和资源，并在迭代中根据反馈持续修改。

**怎么实现**：本质是把 LLM 当&#x27;翻译&#x27;和&#x27;工人&#x27;：用户说人话，AI 理解后调用游戏引擎的能力生成画面和逻辑。用户不需要懂编程，只需要会描述和提修改意见。

**需要理解的知识点**：
1. Prompt Engineering（提示工程）：怎么把游戏想法说清楚、说具体，让 AI 生成结果更准
2. 多模态模型：Gemini 4 能同时理解文字指令、生成代码和图像，不是只会聊天
3. AI 协作创作：人负责创意和决策，AI 负责执行，边界在哪、怎么验收质量

**动手练习**：打开 Pillowfort（如已开放），用 3 句话描述一个简单游戏（如&#x27;玩家控制小球躲障碍，碰到就输&#x27;），观察 AI 生成的第一版；然后故意提出 2 个修改（如&#x27;改成太空主题&#x27;、&#x27;加血条系统&#x27;），记录 AI 理解对了哪条、哪条需要重新描述，30 分钟完成并截图对比。

**已知限制**：未公开具体是否已全面开放注册、免费还是付费、支持导出到哪些平台、Gemini 4 的具体版本号、生成游戏的性能上限和版权归属。

**原始来源**：rss · Jay Peters · 12月4日 02:00 北京时间 · [打开原文](https://www.theverge.com/tech/1049659/google-pillowfort-labs-ai-experiment-gaming){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

### [My recent talks on the state of post-training &amp; open models](https://www.interconnects.ai/p/my-recent-talks-on-the-state-of-post){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Nathan Lambert 整理自己关于后训练和开源模型现状的系列演讲，指出后训练与开源模型正深度交织，适合了解模型能力演进方向。

**对做产品的启发**：Nathan Lambert 汇总其关于后训练与开源模型的演讲，属于高信噪比行业观察，但内容偏研究综述，对 AI 产品经理的直接可迁移增量有限，且输入为摘要截断。

**继续验证**：关注 Trillium Labs 后续是否产出可复用的后训练实践。

**原始来源**：newsletter · Nathan Lambert · 11月30日 22:15 北京时间 · [打开原文](https://www.interconnects.ai/p/my-recent-talks-on-the-state-of-post){:target="_blank" rel="noopener noreferrer"}


<a id="how-they-build"></a>
## 他们怎么做

### [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](https://latent.space/p/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Octant 创始人 Sri Kosuri 在播客里说，LLM 可能先学会挑下一个实验、再理解细胞内部机制，这对做生物医药 AI 产品的人有思路参考。

**对做产品的启发**：Octant 创始人 Sri Kosuri 在 Latent.Space 播客中提出 LLM 可能先学会科学方法（选择下一个实验）再理解生物学，属于构建者一手思路，对做垂直 AI 产品有迁移价值；但为访谈观点、无产品 Demo 或用户反馈，且非医药产品案例本身，故给 7.2。

**继续验证**：关注 Octant 是否公开实验选择相关的产品、Demo 或论文证据。

**原始来源**：rss · Latent.Space · 12月3日 10:15 北京时间 · [打开原文](https://latent.space/p/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant/){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

### [vercel/ai released ai@7.1.0](https://github.com/vercel/ai/releases/tag/ai%407.1.0){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

Vercel AI SDK 7.1.0 让开发者能统一接入 Cline、Cursor、Copilot 等编程 Agent，并新增类型化决策、实时音频和持久化 Agent 等能力，方便快速搭 AI 产品。

**对做产品的启发**：Vercel AI SDK 7.1.0 新增 harness 适配器（Cline、Cursor、Copilot 等）、类型化决策、批处理、实时音频、代码模式与工具搜索、异步视频生成、持久化 Agent 等，是能直接催生新 AI 产品体验的开发者工具能力，对构建者价值高；但偏 SDK 层，给 7.6。

**继续验证**：关注 harness 适配器和持久化 Agent 的官方示例与社区 Demo。

**原始来源**：github · github-actions\[bot\] · 12月4日 04:32 北京时间 · [打开原文](https://github.com/vercel/ai/releases/tag/ai%407.1.0){:target="_blank" rel="noopener noreferrer"}

### [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.4/10

Google 在 Gemini API 中预览对话中途修改指令和工具的能力，让开发者能构建更动态的对话产品，值得关注其产品化用法。

**对做产品的启发**：Google 官方开发者博客宣布 Gemini API 支持对话中途修改指令和工具，属于能直接催生新交互产品的能力更新，但输入仅为预告性一句话，成熟度有限。

**继续验证**：关注该能力正式上线时间、定价和开发者实测案例。

**原始来源**：rss · Daniel Kyme · 12月4日 02:00 北京时间 · [打开原文](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/){:target="_blank" rel="noopener noreferrer"}

### [Molmo 3: Bringing 3D understanding and grounding to an open vision-language model](https://huggingface.co/blog/allenai/molmo3){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

AllenAI 发布开源视觉语言模型 Molmo 3，加入 3D 理解和定位能力，可能催生空间交互类 AI 产品。

**对做产品的启发**：AllenAI 在 Hugging Face 发布 Molmo 3 开源视觉语言模型，新增 3D 理解和定位能力，属于可解锁新空间交互产品的能力，但输入正文为空，无法判断产品化细节。

**继续验证**：关注模型权重开放情况、Demo 和社区应用案例。

**原始来源**：rss · Hugging Face · 12月3日 23:55 北京时间 · [打开原文](https://huggingface.co/blog/allenai/molmo3){:target="_blank" rel="noopener noreferrer"}


### 其他值得留意

### [Intuit and OpenAI build NightFalcon to secure complex workflows](https://openai.com/business/customer-stories/intuit){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.8/10

Intuit 与 OpenAI 合作构建 NightFalcon，用 AI 自动调查安全事件并指导修复，值得看是企业安全场景的 AI 落地案例。

**对做产品的启发**：OpenAI 官方客户案例，Intuit 用 OpenAI 能力构建 NightFalcon 安全调查产品，有明确问题、使用场景和合作方，属于可迁移的企业 AI 产品案例，但为营销性质客户故事，细节有限。

**继续验证**：关注 NightFalcon 的具体工作流和效果指标是否公开。

**原始来源**：rss · OpenAI News · 12月3日 22:00 北京时间 · [打开原文](https://openai.com/business/customer-stories/intuit){:target="_blank" rel="noopener noreferrer"}

### [Pillsbury is rethinking access to its collective legal knowledge](https://openai.com/business/customer-stories/pillsbury){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

律所 Pillsbury 用 OpenAI 让律师调用所内过往工作成果，同时保留法律判断，值得看是法律垂直场景的 AI 知识复用案例。

**对做产品的启发**：OpenAI 官方客户案例，律所 Pillsbury 用 AI 盘活内部法律知识库，属于专业服务垂直场景，对做垂直 AI 产品有参考价值，但内容为营销型客户故事，缺少产品细节。

**继续验证**：关注其 AI 知识检索产品的具体形态和律师使用反馈。

**原始来源**：rss · OpenAI News · 12月3日 16:00 北京时间 · [打开原文](https://openai.com/business/customer-stories/pillsbury){:target="_blank" rel="noopener noreferrer"}

### [Claude Science Ai Workbench](https://www.anthropic.com/news/claude-science-ai-workbench){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.5/10

Anthropic 推出 Claude Science AI Workbench，帮科研人员用 AI 处理科学工作，值得看是因为这是模型公司直接做垂直科研产品的案例。

**对做产品的启发**：Anthropic 官方发布面向科学研究的 AI 工作台产品，属于模型公司推出的垂直产品案例，对理解 AI 在科研场景的落地有参考价值，但输入仅有一句官方描述，缺少功能细节和用户反馈，暂未达到 8 分。

**继续验证**：关注产品具体功能、是否开放试用、有无科研用户反馈。

**原始来源**：public\_web · Anthropic News · 12月4日 07:47 北京时间 · [打开原文](https://www.anthropic.com/news/claude-science-ai-workbench){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：Agent：不只是聊天的 AI，而是能自主规划步骤、调用工具去执行任务的系统
- **知识点**：Function Calling：让大模型能&#x27;动手&#x27;操作外部程序（如浏览器），而不是只输出文字
- **知识点**：RAG（检索增强生成）：让 AI 先查用户的私有信息（如邮件、历史订单），再基于这些记忆来做推荐
- **知识点**：Prompt Engineering（提示工程）：怎么把游戏想法说清楚、说具体，让 AI 生成结果更准
- **动手练习**：30 分钟练习：用 Claude 或 GPT-4 的&#x27;Projects&#x27;功能，上传一份你自己的购物清单（模拟 RAG），然后尝试让它一步步写出&#x27;买某款耳机&#x27;的执行计划，观察它在哪一步会要求你补充信息——这能体会真实 Agent 需要处理多少模糊决策
- **动手练习**：打开 Pillowfort（如已开放），用 3 句话描述一个简单游戏（如&#x27;玩家控制小球躲障碍，碰到就输&#x27;），观察 AI 生成的第一版；然后故意提出 2 个修改（如&#x27;改成太空主题&#x27;、&#x27;加血条系统&#x27;），记录 AI 理解对了哪条、哪条需要重新描述，30 分钟完成并截图对比。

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
