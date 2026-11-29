---
layout: default
title: "AI产品情报 · 2026-11-29"
date: 2026-11-29
lang: zh
---

**日期**：2026-11-29　 **更新时间**：2026-11-29 15:24 北京时间

> 从 76 条内容中筛选出 6 条重要资讯。

> 今日高质量增量有限，因此未使用低质量内容补足数量。

<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- 开发者 nathan\_f77 因同时跑多个 Claude Code 会话遇到账号切换和跨机器代理无法互通的问题，于是做了 Fleetlayer，用控制平面加节点程序统一管理多台机器上的 AI 代理。
- 开发者发布开源浏览器代理 WebBrain，让用户用 Ollama 或 llama.cpp 的本地模型在浏览器里自动操作网页，解决不想把浏览数据交给云端 Claude 的问题。
- DeepSeek 首次限制 C 端用户免费额度，创始人梁文锋可能走向收费，引发用户关注。
- 财联社报道 DeepSeek 客户端更新功能，用户可查看对话使用资费，可能预示收费模式变化。
- Simon Willison 实测用 Gemini 4 Neon 以代码生成可编辑的 SVG 海报，说明代码驱动的 AI 插图比专用图像模型更实用、更好改。

<a id="product-teardown"></a>
## 产品拆解

### 1. [Fleetlayer：把多台机器上的 AI 代理串成一个舰队](https://fleetlayer.ai/){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：开发者 nathan\_f77 因同时跑多个 Claude Code 会话遇到账号切换和跨机器代理无法互通的问题，于是做了 Fleetlayer，用控制平面加节点程序统一管理多台机器上的 AI 代理。

**评分**：8.2 / 10　 **证据**：一手信息

**产品 / 团队**：Fleetlayer / nathan\_f77

**目标用户**：同时跑多个 Claude Code 会话的开发者，需要在笔记本、虚拟机、家用服务器之间调度 AI 代理的人

**它是什么**：一个自托管的控制平面，让你在不同电脑和虚拟机上的 AI 代理能互相发消息、共享工具和浏览器会话

**用户问题**：1\) 多开 Claude Code 很快用完额度，多账号切换导致浏览器里的 artifacts 和扩展失效；2\) 不同机器上的代理互相看不见，远程代理无法帮忙操作浏览器里已登录的服务

**使用流程**：
1. 在 Fleetlayer 控制平面注册账号，给每台机器/VM 装上节点程序
2. 节点自动接入你已有的会话管理器（如 Herdr），代理开始互相可见
3. 通过统一界面管理哪个代理能访问哪台机器的工具、浏览器、密钥
4. 需要时把组件从笔记本迁移到家用服务器，无需重新配置

**AI 在做什么**：Claude Code 等 AI 代理仍是实际干活的&quot;工人&quot;；Fleetlayer 是&quot;调度中心&quot;，负责让它们跨机器通信和共享资源

**怎么实现**：想象一个微信群，但群成员是各台电脑上的 AI。Fleetlayer 在每个设备上装一个&quot;小喇叭&quot;（节点程序），所有喇叭连到同一个&quot;总台&quot;（控制平面）。代理想调用另一台电脑的浏览器或文件时，总台检查权限后帮忙转接，而不是让它们直接硬连

**需要理解的知识点**：
1. Agent（AI 代理）：能自主调用工具、执行多步任务的 AI 程序，不只是聊天
2. 控制平面（Control Plane）：分布式系统里的&quot;总台&quot;，负责知道有哪些节点在线、该把请求路由给谁
3. Source Available：代码公开可见但许可证可能有限制，不等同于开源（Open Source）

**动手练习**：30 分钟：在本地起两个 VS Code 窗口，分别用不同 Claude Code 会话问同一个问题，观察它们互不感知；然后读 Fleetlayer 的 GitHub README，画出&quot;如果用了 Fleetlayer，这两个会话会如何交换信息&quot;的简单示意图

**已知限制**：GitHub 仓库显示为&quot;source available&quot;但具体许可证限制未公开；是否支持除 Herdr 外的其他会话管理器仅说&quot;soon&quot;未确认时间；Anthropic 多账号订阅的条款允许范围存在社区争议（有用户质疑 ToS 细节）

**原始来源**：hackernews · nathan\_f77 · 11月28日 16:37 北京时间 · [打开原文](https://fleetlayer.ai/){:target="_blank" rel="noopener noreferrer"}

---
### 2. [WebBrain：开源浏览器代理，让本地 LLM 自动操控网页](https://github.com/webbrain-one/webbrain){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：开发者发布开源浏览器代理 WebBrain，让用户用 Ollama 或 llama.cpp 的本地模型在浏览器里自动操作网页，解决不想把浏览数据交给云端 Claude 的问题。

**评分**：7.6 / 10　 **证据**：已核验

**产品 / 团队**：WebBrain / webbrain-one

**目标用户**：不想把浏览数据传给云端 Claude 的用户；习惯用 Ollama、llama.cpp 等本地模型的人；需要自动化网页操作但注重隐私的人

**它是什么**：一个浏览器扩展（插件），在侧边栏里放一个 AI 代理，能看懂当前网页、自动点击/输入/跳转，帮你完成任务。

**用户问题**：Claude 的浏览器插件功能强，但要把网页内容发到 Anthropic 云端处理，涉及隐私顾虑；同时没有方便的开源替代品能在本地跑

**使用流程**：
1. 安装浏览器扩展（Chrome / Firefox / Edge），在侧边栏打开 WebBrain
2. 选择连接的本地模型来源（如 Ollama、llama.cpp）
3. 对当前网页提问，或直接下达任务指令（如&#x27;把这篇文章的要点列出来&#x27;、&#x27;帮我填完这个表单&#x27;）
4. AI 代理自动分析页面、执行点击/输入/导航等操作，结果返回到侧边栏

**AI 在做什么**：作为浏览器代理（Agent），接收用户指令后，理解网页结构，自主决定点击哪里、输入什么、跳转到哪页，完成多步骤任务。Agent 这里指：能自己规划步骤并调用工具（浏览器操作）来完成目标的 AI。

**怎么实现**：本质是&#x27;把大模型接进浏览器&#x27;。扩展读取当前标签页的内容，把用户指令和页面信息一起送给本地模型；模型返回要执行的动作（比如&#x27;点击搜索框&#x27;、&#x27;输入关键词&#x27;），扩展再翻译成真实的浏览器操作。全程数据不出本机。

**需要理解的知识点**：
1. Agent（智能代理）：不只是回答问题，还能自己决定下一步操作、使用工具的 AI 系统
2. 本地 LLM（Ollama/llama.cpp）：把大模型下载到自己电脑运行，不用联网传数据给厂商服务器
3. 浏览器扩展的权限模型：扩展需要读取/修改网页内容才能自动化操作，这涉及安全沙盒和权限申请

**动手练习**：30 分钟练习：① 安装 Ollama 并下载一个 7B 级别模型（如 llama3.1）；② 从 Chrome Web Store 安装 WebBrain；③ 在扩展设置里指向本地 Ollama 地址；④ 打开任意网页，尝试让 WebBrain 总结页面内容或找一个特定信息。记录哪些指令执行成功、哪些失败。

**已知限制**：成熟度待验证：HN 讨论量小，未公开具体用户数量；是否支持复杂多页流程、错误恢复机制未明确；与&#x27;ablated cloud models&#x27;（如 abliteration.ai）的兼容性未确认；&#x27;WebBrain Compass&#x27;付费订阅的具体功能未公开细节；vLLM 支持情况仅见于用户个人反馈，非官方文档明确声明

**原始来源**：hackernews · webbrain-one · 11月29日 10:52 北京时间 · [打开原文](https://github.com/webbrain-one/webbrain){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

_最近 7 天没有达到收录标准的新 Newsletter 内容；请查看数据源日志。_

<a id="how-they-build"></a>
## 他们怎么做

### [Code-driven AI illustrations are more useful than images from dedicated image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

Simon Willison 实测用 Gemini 4 Neon 以代码生成可编辑的 SVG 海报，说明代码驱动的 AI 插图比专用图像模型更实用、更好改。

**对做产品的启发**：Simon Willison 一手实践：用 Gemini 4 Neon 通过代码生成 SVG 海报，指出代码驱动的图像可迭代编辑、优于专用图像模型，并给出具体 prompt 与迭代过程，属于可迁移的构建者经验，对做个人产品有直接启发。

**继续验证**：观察代码驱动图像在个人产品中的落地案例，以及 Gemini 4 Neon 的可用性。

**原始来源**：rss · Simon Willison · 11月29日 01:45 北京时间 · [打开原文](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

### [V4 全系列模型上线后，DeepSeek Harness 开发者预览版开放测试 - 财联社](https://news.google.com/rss/articles/CBMiSEFVX3lxTE4wd0JWNXNkT3NmUy1UV09ldm1iSXY3dTllQ1o1ZFg5MFZPS1BRY3RCTUJLc05UYWJTb1R6VHhoT0NXM3hJQU5xLQ?oc=5){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.8/10

DeepSeek 在 V4 全系列模型上线后开放了 Harness 开发者预览版测试，为开发者提供新的模型调用与编排入口。

**对做产品的启发**：DeepSeek 官方模型与开发者工具动态，V4 全系列上线并开放 Harness 开发者预览，属模型公司一手能力进展，对产品经理理解新模型能力有直接价值，但正文缺失、需官方源核实。

**继续验证**：核实 DeepSeek 官方公告，确认 Harness 的具体能力、定价和可用范围。

**原始来源**：google\_news · 财联社 · 11月29日 13:22 北京时间 · [打开原文](https://news.google.com/rss/articles/CBMiSEFVX3lxTE4wd0JWNXNkT3NmUy1UV09ldm1iSXY3dTllQ1o1ZFg5MFZPS1BRY3RCTUJLc05UYWJTb1R6VHhoT0NXM3hJQU5xLQ?oc=5){:target="_blank" rel="noopener noreferrer"}


### 其他值得留意

### [DeepSeek 首次限制 C 端用户免费额度 创始人梁文锋要会走向收费？ - 新浪网](https://news.google.com/rss/articles/CBMilAFBVV95cUxOSnBHU1ZLSHdoMGlobjMxaF9lN1RnLUg1SDdob2ZPcVNRNGJiNDhhdnA5M0NFb2k1ekZfckRtODZZb3AxbmxLYlNWODYyZ3dwOU5pU2NRalcyaEZDbTYzVUw5RW1maGtLeGIwaVQxZjlwVy1XNVVUSEpmTHRfdHhwNkpyV0xGbnBUcWRDa0QwS1kxOWhq?oc=5){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

DeepSeek 首次限制 C 端用户免费额度，创始人梁文锋可能走向收费，引发用户关注。

**对做产品的启发**：新浪报道 DeepSeek 首次限制 C 端用户免费额度，涉及产品策略重大变化，对理解 AI 产品商业化有参考价值，但缺乏官方细节。

**继续验证**：关注官方收费政策及用户反应

**原始来源**：google\_news · 新浪网 · 11月28日 15:50 北京时间 · [打开原文](https://news.google.com/rss/articles/CBMilAFBVV95cUxOSnBHU1ZLSHdoMGlobjMxaF9lN1RnLUg1SDdob2ZPcVNRNGJiNDhhdnA5M0NFb2k1ekZfckRtODZZb3AxbmxLYlNWODYyZ3dwOU5pU2NRalcyaEZDbTYzVUw5RW1maGtLeGIwaVQxZjlwVy1XNVVUSEpmTHRfdHhwNkpyV0xGbnBUcWRDa0QwS1kxOWhq?oc=5){:target="_blank" rel="noopener noreferrer"}

### [09:19:34【DeepSeek 客户端更新功能，可查看对话使用资费】 - 财联社](https://news.google.com/rss/articles/CBMiSEFVX3lxTE96eTBvV05tQlljX2xweGpXeFdsZ0E5WW9JRlBDeE0tOVQzT3NEQW4yMUV6SzJyazJtUXlvOUxGeFJERVFzQW1mWg?oc=5){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

财联社报道 DeepSeek 客户端更新功能，用户可查看对话使用资费，可能预示收费模式变化。

**对做产品的启发**：财联社报道 DeepSeek 客户端更新可查看对话使用资费，是产品功能变化，涉及定价透明化，对产品经理有参考价值，但信息简短。

**继续验证**：观察用户对资费功能的反馈及后续收费政策

**原始来源**：google\_news · 财联社 · 11月29日 10:32 北京时间 · [打开原文](https://news.google.com/rss/articles/CBMiSEFVX3lxTE96eTBvV05tQlljX2xweGpXeFdsZ0E5WW9JRlBDeE0tOVQzT3NEQW4yMUV6SzJyazJtUXlvOUxGeFJERVFzQW1mWg?oc=5){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：Agent（AI 代理）：能自主调用工具、执行多步任务的 AI 程序，不只是聊天
- **知识点**：控制平面（Control Plane）：分布式系统里的&quot;总台&quot;，负责知道有哪些节点在线、该把请求路由给谁
- **知识点**：Source Available：代码公开可见但许可证可能有限制，不等同于开源（Open Source）
- **知识点**：Agent（智能代理）：不只是回答问题，还能自己决定下一步操作、使用工具的 AI 系统
- **动手练习**：30 分钟：在本地起两个 VS Code 窗口，分别用不同 Claude Code 会话问同一个问题，观察它们互不感知；然后读 Fleetlayer 的 GitHub README，画出&quot;如果用了 Fleetlayer，这两个会话会如何交换信息&quot;的简单示意图
- **动手练习**：30 分钟练习：① 安装 Ollama 并下载一个 7B 级别模型（如 llama3.1）；② 从 Chrome Web Store 安装 WebBrain；③ 在扩展设置里指向本地 Ollama 地址；④ 打开任意网页，尝试让 WebBrain 总结页面内容或找一个特定信息。记录哪些指令执行成功、哪些失败。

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
