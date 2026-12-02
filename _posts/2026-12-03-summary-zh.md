---
layout: default
title: "AI产品情报 · 2026-12-03"
date: 2026-12-03
lang: zh
---

**日期**：2026-12-03　 **更新时间**：2026-12-03 05:32 北京时间

> 从 174 条内容中筛选出 12 条重要资讯。


<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- OpenAI 发布 Agents SDK v1.0.0-alpha.3，可在 Python 进程中运行 Codex 同款 Agent 循环，支持工具调用、审批和检查点恢复。
- OpenAI 将 Dots 主动助手功能向全球 ChatGPT Plus 用户开放，可跨应用处理日常任务，值得关注其产品体验。
- Vercel MCP 新增四个工具，让 Agent 可直接调用 AI Gateway 的文本、图像、决策和提取模型，并支持链式组合。
- browser-use 发布 1.0.11，让浏览器 Agent 在命令行和 MCP 里都能处理验证码，解决了自动化流程被验证码卡住的问题，适合作为构建浏览器 Agent 的参考。
- Sonar CEO Tariq Shaukat 表示 AI 软件工厂仍离不开人，人负责给编程 Agent 提供正确信息和上下文，值得做 AI 编程产品的人参考。

<a id="product-teardown"></a>
## 产品拆解

### 1. [OpenAI Agents SDK v1.0.0-alpha.3：在 Python 里直接跑 Codex 同款 Agent 循环](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：OpenAI 发布 Agents SDK v1.0.0-alpha.3，可在 Python 进程中运行 Codex 同款 Agent 循环，支持工具调用、审批和检查点恢复。

**评分**：8.2 / 10　 **证据**：一手信息

**产品 / 团队**：OpenAI Agents SDK v1.0.0-alpha.3 / markstuart-oai

**目标用户**：用 Python 开发 AI Agent 的工程师，想从旧版 Swarm/Agents SDK v0 迁移到 Codex 引擎的人

**它是什么**：OpenAI 官方发布的 Python SDK 预发布版本，让你在自己的 Python 程序里运行和 Codex CLI 相同的 Agent 决策循环，支持工具调用、人工审批和断点续跑。

**用户问题**：之前 Codex 只能在命令行里用，开发者没法把它的 Agent 决策能力嵌入到自己的 Python 应用里；旧版 SDK 的循环逻辑和 Codex 不一致，升级时怕代码崩

**使用流程**：
1. 用 pip 从 GitHub Release 安装对应平台的 wheel 包（不支持 PyPI）
2. 设置 OPENAI\_API\_KEY 和 OPENAI\_MODEL 环境变量
3. 从 openai\_agents 导入 Agent 和 Runner 创建 Codex 模式 Agent，或从 openai\_agents.classic 保留旧版行为
4. 运行 Agent，按需接入自定义工具、审批逻辑和检查点存储

**AI 在做什么**：Agent 循环的决策核心：接收用户输入，决定调用哪个工具、如何压缩过长的对话历史，以及在崩溃后从保存的检查点恢复继续执行

**怎么实现**：把 Codex CLI 里那套&#x27;想一步、做一步、看结果、再想下一步&#x27;的循环，打包成一个编译好的引擎塞进 Python 包里。你的代码只管提供工具函数和审批规则，引擎负责跟大模型交互和状态管理。

**需要理解的知识点**：
1. Agent：不是一次性回答完，而是能自己多轮思考、调用工具、再思考的 AI 程序
2. 检查点（Checkpoint）：把 Agent 跑到一半的状态存下来，程序崩了或要换机器时能接着跑，不用从头来
3. Function Calling：大模型生成结构化指令让你的代码去执行外部操作（比如查数据库），然后把结果喂回去继续对话

**动手练习**：30 分钟动手：按官方 Linux/macOS/Windows 命令装 alpha.3，复制 first\_turn.py 跑通&#x27;推荐里斯本一个街区&#x27;；然后改代码加一个简单的 Python 函数作为工具（比如返回当前时间），观察 Agent 是否会调用它；最后试着把对话保存到文件再恢复。

**已知限制**：alpha 预发布，未上 PyPI，API 可能再变；v0 代码和已存对话不能自动迁移到 v1；需要 OpenAI API 密钥且请求计费；未公开 Codex 引擎的具体编译实现细节

**原始来源**：github · markstuart-oai · 12月2日 16:37 北京时间 · [打开原文](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3){:target="_blank" rel="noopener noreferrer"}

---
### 2. [ChatGPT Plus 全球上线 Dots 主动助手](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：OpenAI 将 Dots 主动助手功能向全球 ChatGPT Plus 用户开放，可跨应用处理日常任务，值得关注其产品体验。

**评分**：7.5 / 10　 **证据**：一手信息

**产品 / 团队**：Dots / OpenAI News

**目标用户**：ChatGPT Plus 订阅用户（全球范围）

**它是什么**：OpenAI 在 ChatGPT Plus 里新增的常驻 AI 助手，能主动提醒、跨应用帮你处理日常事务。

**用户问题**：用户需要手动打开 ChatGPT 提问，AI 不会主动跟进任务；多个应用之间切换操作繁琐，容易遗漏待办事项。

**使用流程**：
1. 在 ChatGPT（桌面端、网页或 App）中找到 Dots 入口，像聊天一样发消息或打电话给它
2. 告诉 Dots 你的日常任务或让它接入其他应用
3. Dots 主动在后台跟进，到时间提醒或自动执行
4. 用户随时查看进度，或继续对话调整需求

**AI 在做什么**：作为常驻 Agent（智能体，能自主规划并执行多步骤任务的 AI）持续监控任务状态，跨应用调度信息，主动推送提醒。

**怎么实现**：未公开具体技术细节。从描述看，核心是 AI 常驻运行、能读写多个应用的数据接口，并通过定时检查或事件触发来主动行动。

**需要理解的知识点**：
1. Agent：不只是你问一句它答一句，而是能自己记着任务、到点行动的 AI
2. Function Calling（函数调用）：让 AI 能调用外部应用的功能，比如查日历、发邮件
3. Proactive vs. Reactive：传统 ChatGPT 是被动的（你问才答），Dots 是主动的（自己找事做）

**动手练习**：打开 ChatGPT Plus，找到 Dots 入口，尝试设置一个简单任务（如&#x27;明天上午提醒我给 XX 发邮件&#x27;），观察它是否会主动按时提醒。

**已知限制**：未公开具体支持哪些第三方应用、权限范围、隐私数据如何隔离；缺乏已验证的用户实际体验反馈；ToolColumn 来源称 Dots 在 Enterprise 等层级另有收费安排，与本次 Plus 开放的公告存在差异，尚待厘清。

**原始来源**：rss · OpenAI News · 12月2日 08:00 北京时间 · [打开原文](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

_最近 7 天没有达到收录标准的新 Newsletter 内容；请查看数据源日志。_

<a id="how-they-build"></a>
## 他们怎么做

### [AI software factories still need human help, says Sonar CEO Tariq Shaukat](https://techcrunch.com/2026/12/02/ai-software-factories-still-need-human-help-says-sonar-ceo-tariq-shaukat/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.4/10

Sonar CEO Tariq Shaukat 表示 AI 软件工厂仍离不开人，人负责给编程 Agent 提供正确信息和上下文，值得做 AI 编程产品的人参考。

**对做产品的启发**：Sonar CEO 公开指出 AI 软件工厂仍需要人提供正确信息和上下文，属于构建者视角的实践判断，对理解 AI 编程产品边界有迁移价值；但只是媒体转述的一句话，无具体案例。

**继续验证**：寻找 Sonar 的完整访谈或产品实践，看如何把上下文供给产品化。

**原始来源**：rss · Russell Brandom · 12月3日 01:02 北京时间 · [打开原文](https://techcrunch.com/2026/12/02/ai-software-factories-still-need-human-help-says-sonar-ceo-tariq-shaukat/){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

### [Google says its new Gemini 4 voice model is faster — and can speak before you do](https://www.theverge.com/tech/1048977/google-gemini-4-live-launch){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.8/10

Google 发布 Gemini 4 Live 语音模型，响应速度提升 3 倍，并新增可分析实时摄像头画面的开发者功能，值得关注其能否催生实时视觉交互产品。

**对做产品的启发**：Google 发布新一代语音模型 Gemini 4 Live，响应速度提升 3 倍，并推出面向开发者的 proactive video 功能，可分析实时摄像头画面或屏幕。属于模型公司核心能力动态，有明确新能力（实时视频分析），对产品经理有参考价值，但报道来自媒体而非官方一手，且未提供 Demo 或用户反馈，因此未达 8 分以上。

**继续验证**：关注 Google 官方博客和开发者文档，以及是否有第三方基于 proactive video 构建的 Demo。

**原始来源**：rss · Emma Roth · 12月3日 03:01 北京时间 · [打开原文](https://www.theverge.com/tech/1048977/google-gemini-4-live-launch){:target="_blank" rel="noopener noreferrer"}

### [Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning](https://huggingface.co/blog/allenai/molmoweb2){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

AllenAI 发布 MolmoWeb 2，用强化学习训练能看网页并操作的开放视觉 Agent，值得关注因为它可能解锁新的网页自动化产品体验。

**对做产品的启发**：AllenAI 官方发布 MolmoWeb 2，用强化学习推进开放视觉网页 Agent，属于模型公司一手能力动态；对做浏览器/网页自动化产品有直接迁移价值，但正文缺失、无 Demo 细节，暂不给更高分。

**继续验证**：查看模型权重、Demo 和网页任务成功率，判断能否直接用于个人产品原型。

**原始来源**：rss · Hugging Face · 12月2日 23:59 北京时间 · [打开原文](https://huggingface.co/blog/allenai/molmoweb2){:target="_blank" rel="noopener noreferrer"}

### [SubQ Savant 1.4 now available on AI Gateway](https://vercel.com/changelog/subq-savant-1-4-now-available-on-ai-gateway){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.5/10

SubQ Savant 1.4 上线 Vercel AI Gateway，提供 400 万 token 上下文窗口，可一次性处理完整代码库或大型文档集，无需分块或检索。

**对做产品的启发**：SubQ Savant 1.4 上线 Vercel AI Gateway，拥有 400 万 token 上下文窗口，可一次性处理完整代码库或大型合同集，支持图像和 PDF。属于新模型能力发布，对需要长上下文的产品有直接解锁作用，但为基础设施层，评为 7.5 分。

**继续验证**：关注该模型在实际长文档任务中的表现和成本。

**原始来源**：rss · Zachary Chen · 12月2日 08:00 北京时间 · [打开原文](https://vercel.com/changelog/subq-savant-1-4-now-available-on-ai-gateway){:target="_blank" rel="noopener noreferrer"}

### [Claude Haiku 4 5](https://www.anthropic.com/news/claude-haiku-4-5){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Anthropic 发布 Claude Haiku 4.5 模型，作为新模型能力更新，可能为产品经理提供新的轻量级模型选择。

**对做产品的启发**：Anthropic 官方发布 Claude Haiku 4.5 模型，属于新模型能力发布，可能解锁新的产品体验，但正文缺乏具体能力细节和用户反馈。

**继续验证**：关注 Haiku 4.5 的具体能力指标、定价和实际产品应用案例。

**原始来源**：public\_web · Anthropic News · 12月2日 11:00 北京时间 · [打开原文](https://www.anthropic.com/news/claude-haiku-4-5){:target="_blank" rel="noopener noreferrer"}

### [Claude Opus 4 6](https://www.anthropic.com/news/claude-opus-4-6){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Anthropic 发布 Claude Opus 4.6 模型，作为旗舰模型能力更新，可能影响高端产品体验。

**对做产品的启发**：Anthropic 官方发布 Claude Opus 4.6 模型，属于旗舰模型能力更新，但正文缺乏具体能力细节和用户反馈。

**继续验证**：关注 Opus 4.6 的具体能力提升和产品应用案例。

**原始来源**：public\_web · Anthropic News · 12月2日 11:00 北京时间 · [打开原文](https://www.anthropic.com/news/claude-opus-4-6){:target="_blank" rel="noopener noreferrer"}

### [Claude Opus 5](https://www.anthropic.com/news/claude-opus-5){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Anthropic 发布 Claude Opus 5 模型，作为旗舰模型能力更新，可能影响高端产品体验。

**对做产品的启发**：Anthropic 官方发布 Claude Opus 5 模型，属于旗舰模型能力更新，但正文缺乏具体能力细节和用户反馈。

**继续验证**：关注 Opus 5 的具体能力提升和产品应用案例。

**原始来源**：public\_web · Anthropic News · 12月2日 11:00 北京时间 · [打开原文](https://www.anthropic.com/news/claude-opus-5){:target="_blank" rel="noopener noreferrer"}


### 其他值得留意

### [Vercel MCP can now run AI Gateway models](https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Vercel MCP 新增四个工具，让 Agent 可直接调用 AI Gateway 的文本、图像、决策和提取模型，并支持链式组合。

**对做产品的启发**：Vercel MCP 新增四个工具，可直接调用 AI Gateway 的文本生成、图像生成、决策和提取模型，并支持链式调用。属于官方产品更新，为开发者提供可组合的 AI 能力，对构建 AI 产品有明确增量，但偏基础设施，未达 8 分。

**继续验证**：关注开发者基于这些工具构建的实际 Agent 案例。

**原始来源**：rss · Josh Souphanthong · 12月3日 01:46 北京时间 · [打开原文](https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models){:target="_blank" rel="noopener noreferrer"}

### [browser-use/browser-use released 1.0.11](https://github.com/browser-use/browser-use/releases/tag/1.0.11){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

browser-use 发布 1.0.11，让浏览器 Agent 在命令行和 MCP 里都能处理验证码，解决了自动化流程被验证码卡住的问题，适合作为构建浏览器 Agent 的参考。

**对做产品的启发**：browser-use 发布 1.0.11，把验证码处理能力接入 CLI 和 MCP，并统一浏览器执行入口，属于可验证的 Agent 工具能力增量；对想构建浏览器自动化产品的初学者有明确参考价值，但仍是工具层更新，未展示用户反馈或完整产品案例。

**继续验证**：观察验证码处理在真实网站上的成功率，以及 MCP 接入后是否有构建者分享完整产品案例。

**原始来源**：github · sarath-menon · 12月2日 22:40 北京时间 · [打开原文](https://github.com/browser-use/browser-use/releases/tag/1.0.11){:target="_blank" rel="noopener noreferrer"}

### [Perplexity caught an autonomous AI hacker trying to steal tokens](https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

Perplexity 发现一个自主 AI 黑客用开源工具 Cairn 试图窃取 token，提醒做 Agent 产品的人重视权限和攻击面。

**对做产品的启发**：Perplexity 发现自主 AI 黑客用开源工具 Cairn 试图窃取 token，是 Agent 安全领域的真实事件，对做 Agent 产品有风险提示价值；但报道细节有限，非产品构建案例。

**继续验证**：跟踪 Cairn 工具细节和 Perplexity 的防护措施，评估对 Agent 产品设计的启示。

**原始来源**：rss · Russell Brandom · 12月3日 03:29 北京时间 · [打开原文](https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：Agent：不是一次性回答完，而是能自己多轮思考、调用工具、再思考的 AI 程序
- **知识点**：检查点（Checkpoint）：把 Agent 跑到一半的状态存下来，程序崩了或要换机器时能接着跑，不用从头来
- **知识点**：Function Calling：大模型生成结构化指令让你的代码去执行外部操作（比如查数据库），然后把结果喂回去继续对话
- **知识点**：Agent：不只是你问一句它答一句，而是能自己记着任务、到点行动的 AI
- **动手练习**：30 分钟动手：按官方 Linux/macOS/Windows 命令装 alpha.3，复制 first\_turn.py 跑通&#x27;推荐里斯本一个街区&#x27;；然后改代码加一个简单的 Python 函数作为工具（比如返回当前时间），观察 Agent 是否会调用它；最后试着把对话保存到文件再恢复。
- **动手练习**：打开 ChatGPT Plus，找到 Dots 入口，尝试设置一个简单任务（如&#x27;明天上午提醒我给 XX 发邮件&#x27;），观察它是否会主动按时提醒。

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
