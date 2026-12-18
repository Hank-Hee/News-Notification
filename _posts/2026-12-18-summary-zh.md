---
layout: default
title: "AI产品情报 · 2026-12-18"
date: 2026-12-18
lang: zh
---

**日期**：2026-12-18　 **更新时间**：2026-12-18 13:19 北京时间

> 从 174 条内容中筛选出 12 条重要资讯。


<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- Lovable 宣布支持原生移动应用，让用户用 AI 生成可直接上架的移动端产品，值得关注其如何把网页生成能力延伸到移动端。
- Anthropic 在 Claude 桌面端推出 quick write 测试功能，用户说话后 AI 可直接把文字输入其他应用和网页，省去复制粘贴。
- Vercel 的 Workflow SDK 新增 QuickJS 运行时快照恢复，让 agent 和聊天会话等长时运行任务不再受 25,000 事件上限限制，恢复速度也不再随日志增长而变慢。
- Google 在 iOS 上线 Google Finance 应用，提供实时行情和 AI 洞察，值得看其如何把 AI 能力嵌入个人投资工具。
- LangChain 的 Harrison Chase 和 Julia Schottenstein 讨论 agent 工程现状，用“给 agent 一个目标，它删掉整个仓库”等思想实验说明 agent 可靠性问题，值得构建者理解 agent 设计的真实难点。

<a id="product-teardown"></a>
## 产品拆解

### 1. [Lovable 宣布支持原生移动应用生成](https://lovable.dev/blog/native-mobile-apps-in-lovable){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Lovable 宣布支持原生移动应用，让用户用 AI 生成可直接上架的移动端产品，值得关注其如何把网页生成能力延伸到移动端。

**评分**：8.2 / 10　 **证据**：一手信息

**产品 / 团队**：Lovable / Lovable Blog

**目标用户**：不会写代码的产品经理、设计师、创业者，以及想快速验证移动应用想法的团队

**它是什么**：一个让用户用自然语言描述就能生成完整全栈网页应用的 AI 平台，现在扩展到了原生移动应用。

**用户问题**：做原生移动应用需要学 Swift/Kotlin 或找原生开发团队，从想法到上架 App Store/Google Play 周期长、成本高

**使用流程**：
1. 用自然语言描述你想要的移动应用功能和界面
2. AI 生成可运行的原生移动应用代码
3. 在平台预览测试，或直接导出到 GitHub
4. 打包提交到 App Store 或 Google Play 上架

**AI 在做什么**：把用户的文字描述转成完整的应用代码（前端界面 + 后端逻辑 + 数据库），并处理原生移动端的适配

**怎么实现**：未公开。已知 Lovable 原本做网页应用时是把自然语言转成 React 前端 + Supabase 后端 + PostgreSQL 数据库的完整代码；移动端扩展的具体技术方案（是生成真正的原生代码还是跨平台框架）官方未说明。

**需要理解的知识点**：
1. 全栈生成：AI 不只写前端页面，还一起搞定后端 API 和数据库，让应用能真正跑起来存数据
2. 原生应用 vs 网页应用：原生应用直接安装在手机里，能调用摄像头、推送通知等手机功能；网页应用在手机浏览器里打开，功能受限
3. Function Calling（功能调用）：AI 模型不只会聊天，还能按你的指令去调用外部工具（比如生成代码、部署到服务器），这是 AI 从&#x27;说话&#x27;变成&#x27;做事&#x27;的关键机制

**动手练习**：打开 lovable.dev，用一句话描述&#x27;一个记录每日心情的日记 App，能拍照和打标签&#x27;，看 AI 生成什么结构，对比它输出的网页版和移动端版有什么区别（注意：移动端功能可能需要订阅或排队）

**已知限制**：官方博客仅发布预告，未说明：生成的是真正原生代码（Swift/Kotlin）还是跨平台框架（如 React Native/Flutter）；是否支持 App Store 审核自动通过；实际用户成功案例和上架数据未公开；与现有网页应用生成能力的具体差异未详细对比

**原始来源**：public\_web · Lovable Blog · 12月17日 22:00 北京时间 · [打开原文](https://lovable.dev/blog/native-mobile-apps-in-lovable){:target="_blank" rel="noopener noreferrer"}

---
### 2. [Claude 桌面端新增「quick write」语音输入功能，说话就能在任意应用里打字](https://www.theverge.com/ai-artificial-intelligence/1058421/anthropic-claude-quick-write-dictation){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Anthropic 在 Claude 桌面端推出 quick write 测试功能，用户说话后 AI 可直接把文字输入其他应用和网页，省去复制粘贴。

**评分**：8.0 / 10　 **证据**：一手信息

**产品 / 团队**：Claude 桌面端（Claude desktop app） / Stevie Bonifield

**目标用户**：需要频繁在多个应用间输入文字、希望减少打字负担的桌面端用户，如写邮件、填表单、写文档的办公人群

**它是什么**：Anthropic 在 Claude 桌面端测试的新功能，让用户按住快捷键对着麦克风说话，AI 直接把识别后的文字输入到其他应用的光标位置，不用来回复制粘贴。

**用户问题**：以前用 Claude 语音输入后，需要手动复制文字、切换到另一个应用、再粘贴到对应位置，步骤繁琐，打断工作流

**使用流程**：
1. 在 Claude 桌面端设置里开启 quick write 测试功能
2. 点击其他应用里想要输入文字的位置（如邮件正文框），让光标就位
3. 按住快捷键（Mac 是右 Command，Windows/Linux 是右 Ctrl）并开始说话
4. 松开后，AI 将语音转成文字并直接输入到该光标位置

**AI 在做什么**：把用户的语音实时转成文字，并模拟键盘输入到用户指定的外部应用文本框中

**怎么实现**：本质上是 Claude 桌面端获得了系统级输入权限：监听全局快捷键 → 采集麦克风音频 → 语音识别 → 通过模拟键盘事件把文字&#x27;敲&#x27;进当前光标所在的应用。相当于给 Claude 装了一个&#x27;虚拟键盘&#x27;，让它能跨应用替用户打字。

**需要理解的知识点**：
1. Agent（智能体）：AI 不只是回答问题，还能主动操作外部工具（这里是模拟键盘输入），帮你完成多步骤任务
2. Function Calling（函数调用）：AI 判断要执行什么动作（如&#x27;输入文字到光标处&#x27;），并调用对应的系统功能来完成
3. 工作流嵌入：好的 AI 产品不是让用户来 AI 的界面，而是让 AI 出现在用户本来就在用的工具里

**动手练习**：打开 Claude 桌面端，找到设置里的 quick write 选项并开启；打开邮件客户端或记事本，点击正文区域，按住右 Command/Ctrl 说一段话，观察文字是否直接出现；对比传统方式（在 Claude 里语音输入 → 复制 → 粘贴）的步骤数和时间，记录体验差异。

**已知限制**：目前为 beta 测试功能，未公开是否支持中文语音、是否需要订阅特定套餐、Linux 支持是否完整、对第三方应用的兼容性边界；未公开语音识别具体由哪家引擎提供

**原始来源**：rss · Stevie Bonifield · 12月18日 02:12 北京时间 · [打开原文](https://www.theverge.com/ai-artificial-intelligence/1058421/anthropic-claude-quick-write-dictation){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

_最近 7 天没有达到收录标准的新 Newsletter 内容；请查看数据源日志。_

<a id="how-they-build"></a>
## 他们怎么做

### [The State of Agent Engineering — Harrison Chase &amp; Julia Schottenstein, LangChain](https://latent.space/p/langchain-agents/){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

LangChain 的 Harrison Chase 和 Julia Schottenstein 讨论 agent 工程现状，用“给 agent 一个目标，它删掉整个仓库”等思想实验说明 agent 可靠性问题，值得构建者理解 agent 设计的真实难点。

**对做产品的启发**：LangChain 创始人 Harrison Chase 与 Julia Schottenstein 的一手实践讨论，涉及 agent 工程中的真实失败模式与设计思路，对构建者有明确可迁移增量；但为访谈/播客形式，非产品发布。

**继续验证**：关注 LangChain 后续是否发布对应的 agent 工程框架、评估方法或产品更新。

**原始来源**：rss · Latent.Space · 12月17日 22:07 北京时间 · [打开原文](https://latent.space/p/langchain-agents/){:target="_blank" rel="noopener noreferrer"}

### [How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.0/10

GitHub 官方解释 Copilot Fusion 如何为不同任务选择模型，并分享代码审查微调、自动化构建和成本控制的实践，适合学习 AI 编程产品的设计思路。

**对做产品的启发**：GitHub 官方博客解释 Copilot Fusion 如何选择模型，并回答代码审查微调、自动化构建和成本控制等问题，属于构建者公开的产品思路与实践经验，对 AI 产品经理有明确迁移价值。

**继续验证**：关注 Copilot Fusion 的模型选择策略是否公开更多细节及用户反馈。

**原始来源**：rss · Cami Williams · 12月18日 07:34 北京时间 · [打开原文](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/){:target="_blank" rel="noopener noreferrer"}

### [UK mountains in the Grand Canyon](https://simonwillison.net/2026/Dec/17/fits-in-grand-canyon/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.8/10

Simon Willison 用 GPT-6.3 Astra 做了个小工具，回答“英国山脉能否放进大峡谷”，并公开了提示词和演示视频。

**对做产品的启发**：构建者 Simon Willison 用 GPT-6.3 Astra 做出可访问的小工具，并公开提示词和视频 Demo，完整展示“想法—提示—产品”的过程，对初学者有直接借鉴价值。

**继续验证**：查看其公开的提示词和工具源码，观察类似小工具能否复用。

**原始来源**：rss · Simon Willison · 12月18日 06:32 北京时间 · [打开原文](https://simonwillison.net/2026/Dec/17/fits-in-grand-canyon/){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

### [Introducing EmbeddingGemma for Biomedicine](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

Google 发布面向生物医学的 EmbeddingGemma 嵌入模型，帮助医疗健康场景做语义检索，值得关注其能否催生垂直 AI 产品。

**对做产品的启发**：Google 官方发布面向生物医学的 EmbeddingGemma，属于垂直领域模型能力更新，符合医药健康垂直 AI 的优先方向；但正文信息极少，缺少具体使用案例和产品化路径。

**继续验证**：查看模型卡、基准表现及是否有医疗产品集成案例。

**原始来源**：rss · Shanfeng Zhang · 12月18日 01:00 北京时间 · [打开原文](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/){:target="_blank" rel="noopener noreferrer"}

### [Thinking Machines launches its real-time AI model in limited preview, about seven months after first showing it](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

Murati 的 Thinking Machines 在首次展示约七个月后，把实时 AI 模型开放给有限用户预览，值得关注其能否落地为可用产品。

**对做产品的启发**：模型公司首次将实时 AI 模型推进到有限预览，属于真实产品化进展；但报道未给出具体能力、使用方式或用户反馈，增量有限。

**继续验证**：关注预览用户反馈、模型具体能力边界和正式开放时间。

**原始来源**：rss · Connie Loizos · 12月18日 09:32 北京时间 · [打开原文](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/){:target="_blank" rel="noopener noreferrer"}

### [\[AINews\] Gemini Titanium: frontier blue/red team cybersecurity](https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

Google 的 Gemini Titanium 安全能力在 Chromium 中发现 140 个此前未知漏洞，目前仅向获批合作伙伴开放，展示了前沿模型在网络安全红蓝队场景中的实际能力。

**对做产品的启发**：模型公司能力动态，Google 报告在 Chromium 中发现 140 个此前未知漏洞，属于可验证的安全能力增量；但访问仅限获批合作伙伴，对普通产品构建者的直接可用性有限。

**继续验证**：关注 Google 是否公开更多漏洞细节、开放范围是否扩大，以及是否有第三方复现或评估。

**原始来源**：rss · swyx .ai · 12月17日 16:45 北京时间 · [打开原文](https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/){:target="_blank" rel="noopener noreferrer"}

### [People are going viral turning GPT-6.3 Astra into a surveillance machine](https://www.theverge.com/ai-artificial-intelligence/1058449/openai-gpt-astra-surveillance-machine){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

网友用 OpenAI 新旗舰模型 GPT-6.3 Astra 做猜密码、读唇、还原碎纸等实验并走红，显示模型可能带来新的隐私风险。

**对做产品的启发**：展示新模型在猜 PIN、读唇、还原碎纸等任务上的意外能力，能启发隐私与安全类产品思路；但报道基于病毒视频，证据强度有限。

**继续验证**：核实病毒视频的真实性，观察 OpenAI 是否回应或限制相关能力。

**原始来源**：rss · Robert Hart · 12月18日 02:53 北京时间 · [打开原文](https://www.theverge.com/ai-artificial-intelligence/1058449/openai-gpt-astra-surveillance-machine){:target="_blank" rel="noopener noreferrer"}

### [\[AINews\] Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads](https://latent.space/p/ainews-claude-conjectures/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

AINews 汇总称，Claude 相关研究从 230 万条 AI 生成线索中筛出数百个研究假设，并投入最高 1 亿美元测试，还提到 Anthropic 未发布模型。

**对做产品的启发**：AINews 汇总 Claude 相关研究线索与初步实验结果，并提及 Anthropic 未发布模型，信息密度较高；但属于聚合 Newsletter，原始证据需进一步核实。

**继续验证**：核实原始来源、实验细节及 Anthropic 未发布模型的信息。

**原始来源**：rss · swyx .ai · 12月18日 11:39 北京时间 · [打开原文](https://latent.space/p/ainews-claude-conjectures/){:target="_blank" rel="noopener noreferrer"}


### 其他值得留意

### [Workflow SDK now supports unlimited events per run](https://vercel.com/changelog/workflow-sdk-now-supports-unlimited-events-per-run){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.8/10

Vercel 的 Workflow SDK 新增 QuickJS 运行时快照恢复，让 agent 和聊天会话等长时运行任务不再受 25,000 事件上限限制，恢复速度也不再随日志增长而变慢。

**对做产品的启发**：Vercel 官方更新，Workflow SDK 支持 QuickJS 运行时快照恢复，解除单次运行 25,000 事件上限，直接利好长时运行的 agent 和聊天会话；属于底层基础设施改进，对产品构建者有明确迁移价值。

**继续验证**：关注 QuickJS 运行时的兼容性限制、定价变化以及社区在长时 agent 场景中的实际使用反馈。

**原始来源**：rss · Nathan Rajlich · 12月18日 04:12 北京时间 · [打开原文](https://vercel.com/changelog/workflow-sdk-now-supports-unlimited-events-per-run){:target="_blank" rel="noopener noreferrer"}

### [Try the new Google Finance app on iOS for real-time market data and instant insights.](https://blog.google/products-and-platforms/products/search/google-finance-ios-app/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

Google 在 iOS 上线 Google Finance 应用，提供实时行情和 AI 洞察，值得看其如何把 AI 能力嵌入个人投资工具。

**对做产品的启发**：Google 官方发布 Google Finance iOS 应用，属于正式产品发布，有实时行情和 AI 洞察功能；但内容偏营销推广，缺少用户反馈和 AI 具体作用说明，按规则扣分。

**继续验证**：观察 AI 洞察的具体实现方式及用户反馈。

**原始来源**：rss · Barine Tee · 12月18日 01:00 北京时间 · [打开原文](https://blog.google/products-and-platforms/products/search/google-finance-ios-app/){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：全栈生成：AI 不只写前端页面，还一起搞定后端 API 和数据库，让应用能真正跑起来存数据
- **知识点**：原生应用 vs 网页应用：原生应用直接安装在手机里，能调用摄像头、推送通知等手机功能；网页应用在手机浏览器里打开，功能受限
- **知识点**：Function Calling（功能调用）：AI 模型不只会聊天，还能按你的指令去调用外部工具（比如生成代码、部署到服务器），这是 AI 从&#x27;说话&#x27;变成&#x27;做事&#x27;的关键机制
- **知识点**：Agent（智能体）：AI 不只是回答问题，还能主动操作外部工具（这里是模拟键盘输入），帮你完成多步骤任务
- **动手练习**：打开 lovable.dev，用一句话描述&#x27;一个记录每日心情的日记 App，能拍照和打标签&#x27;，看 AI 生成什么结构，对比它输出的网页版和移动端版有什么区别（注意：移动端功能可能需要订阅或排队）
- **动手练习**：打开 Claude 桌面端，找到设置里的 quick write 选项并开启；打开邮件客户端或记事本，点击正文区域，按住右 Command/Ctrl 说一段话，观察文字是否直接出现；对比传统方式（在 Claude 里语音输入 → 复制 → 粘贴）的步骤数和时间，记录体验差异。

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
