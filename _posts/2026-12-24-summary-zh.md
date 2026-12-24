---
layout: default
title: "AI产品情报 · 2026-12-24"
date: 2026-12-24
lang: zh
---

**日期**：2026-12-24　 **更新时间**：2026-12-24 14:01 北京时间

> 从 152 条内容中筛选出 8 条重要资讯。


<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- Simon Willison 发布 Datasette Edit，让用户在浏览器里创建、修改和清理 SQLite 数据库，并可选用 AI 辅助探索和清洗。
- Vercel 做了一个浏览器赛车游戏，对手是 AI 模型自己写程序训练出来的车手，展示了模型写代码、看比赛数据再改代码的完整构建过程。
- Devin 团队对比了 Neon 和 Opus 在真实使用中的表现，发现 Neon 在“超出用户请求范围”方面的投诉少了 22.1%，说明编码 agent 的体验差异不只看基准测试分数。
- Vercel 让 Drives 不用启动 Sandbox 就能读写文件，开发者可以在 agent 运行前上传文件、运行后下载结果，方便搭建 agent 产品。
- Vercel 的 MCP 监控现在能看到每个工具返回多少数据，帮开发者发现哪些 MCP 响应太大、会占满 agent 的上下文窗口。

<a id="product-teardown"></a>
## 产品拆解

### 1. [Datasette Edit：在浏览器里直接编辑 SQLite 数据库，可选 AI 帮忙](https://simonwillison.net/2026/Dec/23/datasette-edit/){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Simon Willison 发布 Datasette Edit，让用户在浏览器里创建、修改和清理 SQLite 数据库，并可选用 AI 辅助探索和清洗。

**评分**：8.2 / 10　 **证据**：一手信息

**产品 / 团队**：Datasette Edit / Simon Willison

**目标用户**：需要快速处理小型 SQLite 数据库的数据分析师、开发者、学生，以及想保护数据隐私不想上传到云端的人

**它是什么**：一个完全在浏览器里运行的工具，用来创建、修改和清理 SQLite 数据库文件，不需要安装软件或上传到服务器。

**用户问题**：平时编辑 SQLite 数据库需要安装命令行工具或桌面软件，步骤麻烦；把数据传到在线服务又担心隐私泄露；数据清理和探索需要写 SQL，对新手不友好

**使用流程**：
1. 打开浏览器访问 edit.datasette.io，加载或新建 SQLite 数据库文件
2. 在网页界面里直接点击编辑表结构、增删改数据，所有操作在本地完成
3. （可选）连接自己的 OpenRouter 账号，调用 AI 辅助分析数据规律、建议清洗方案
4. 导出清理好的 .db 文件，留在本地或用于其他项目

**AI 在做什么**：通过 Datasette Agent 后端提供可选的 AI 辅助：帮用户理解数据内容、推荐清洗策略、生成或解释 SQL 查询。AI 不强制开启，且调用的是用户自己付费的 OpenRouter 账号，不是免费公共服务。

**怎么实现**：用 WebAssembly + Pyodide 技术在浏览器里跑完整的 Python 和 Datasette，相当于把服务器&#x27;搬&#x27;到了你的电脑上；数据库文件只在你的浏览器内存里处理，不上传任何服务器，所以能保隐私。AI 部分则是把数据特征发给外部 API 问建议，再返回来执行。

**需要理解的知识点**：
1. SQLite：一种轻量级数据库，整个数据库就是一个文件，适合小型项目入门
2. WebAssembly/Pyodide：让 Python 程序在浏览器里运行的技术，不用装 Python 也能用 Python 工具
3. Function Calling（函数调用）：AI 不只是聊天，还能触发具体工具操作数据库，这里体现为 AI 建议转化为实际的清洗动作

**动手练习**：30 分钟动手：访问 edit.datasette.io，新建一个数据库，导入一份公开 CSV（如下载一个城市的公交站点数据），尝试创建表格、修改几行错误数据，然后开启 AI 辅助（需自备 OpenRouter API key）让它建议如何统一&#x27;站点名称&#x27;字段的格式混乱问题。

**已知限制**：未公开：免费额度或费用细节；AI 辅助的具体功能边界（能做什么清洗、不能做什么）；大型数据库的性能上限；是否支持多人协作或版本回溯。

**原始来源**：rss · Simon Willison · 12月24日 07:55 北京时间 · [打开原文](https://simonwillison.net/2026/Dec/23/datasette-edit/){:target="_blank" rel="noopener noreferrer"}

---
### 2. [Vercel 做了一个浏览器赛车游戏，对手是 AI 自己写的驾驶程序](https://vercel.com/blog/how-we-built-vercel-racing-club){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Vercel 做了一个浏览器赛车游戏，对手是 AI 模型自己写程序训练出来的车手，展示了模型写代码、看比赛数据再改代码的完整构建过程。

**评分**：8.0 / 10　 **证据**：一手信息

**产品 / 团队**：Vercel Racing Club \(VRC\) / Eric Dodds

**目标用户**：想体验 AI 写代码能力的开发者、对 AI Agent 应用感兴趣的人

**它是什么**：一个在线赛车游戏，你对抗的不是真人，而是 8 个 AI 模型各自写出来的「自动驾驶程序」

**用户问题**：普通 AI 演示多是聊天或生成文本，缺少「AI 自己写代码、自己测试、自己迭代」的完整闭环，且难以直观看到不同 AI 模型的实际能力差异

**使用流程**：
1. 打开浏览器，选赛道和要挑战的 AI 车手
2. 你的浏览器下载该 AI 最新的 WebAssembly 驾驶程序，在本地运行
3. 你和 AI 车手比赛，实时看到结果
4. 也可以旁观 AI 之间的对决（1v1 或 8 车大奖赛）

**AI 在做什么**：每个 AI 模型负责写 Rust 驾驶程序、用测试数据自我分析、重写代码优化圈速，形成完整训练循环

**怎么实现**：把 AI 当成一个会写代码的实习生：给它一个赛车任务，它在隔离环境里写程序、跑测试、看数据、再改代码，最后交出成品。这些「实习生」互相比赛，你也能上场挑战冠军。所有训练和比赛都跑在 Vercel 的云服务上，你的浏览器只负责画面渲染。

**需要理解的知识点**：
1. AI Agent（AI 智能体）：不只是回答问题，而是能自主执行多步骤任务——这里 AI 自己写代码、测试、迭代，就是 Agent 的典型用法
2. WebAssembly（Wasm）：一种让浏览器能安全运行高性能程序的技术，这里用来让 AI 写的驾驶代码直接在用户浏览器里执行
3. 优化循环（Optimization Loop）：AI 不一次性写对，而是反复「写→测→改」，类似人类程序员调试

**动手练习**：访问 https://vracing.vercel.app/ 玩一局，然后打开浏览器开发者工具（F12）的 Network 标签，观察比赛时下载的 .wasm 文件——这就是 AI 写的驾驶程序。再点「Duels」看两个 AI 对战，对比不同模型的驾驶风格差异。

**已知限制**：训练循环的具体迭代次数和总耗时未公开；AI 模型写代码时的具体提示词（prompt）未公开；WebGPU 渲染在部分旧浏览器可能不支持

**原始来源**：rss · Eric Dodds · 12月23日 22:47 北京时间 · [打开原文](https://vercel.com/blog/how-we-built-vercel-racing-club){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

### [How Microsoft fixed Copilot, and why context beats smarter models \| Jacob Andreou \(Microsoft\)](https://www.lennysnewsletter.com/p/how-microsoft-fixed-copilot-and-why){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.7/10

微软 Copilot 负责人 Jacob Andreou 复盘团队如何把 Copilot 做起来，并解释为什么工作场景里上下文比更聪明的模型更关键。

**对做产品的启发**：微软 Copilot 负责人 Jacob Andreou 在 Lenny&#x27;s Newsletter 的一手访谈，详细讲述 Copilot 如何被修复、为什么上下文比模型智商更重要，以及 Copilot Code 如何让非开发者交付代码。属于构建者公开的产品思路与实践经验，对 AI 产品经理有直接可迁移的增量。

**继续验证**：关注 Copilot Code 面向非开发者的实际使用反馈，以及“上下文优先”思路在 Office 场景的落地效果。

**原始来源**：newsletter · Claire Vo · 12月23日 21:02 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/how-microsoft-fixed-copilot-and-why){:target="_blank" rel="noopener noreferrer"}


<a id="how-they-build"></a>
## 他们怎么做

### [Quoting Boris Cherny](https://simonwillison.net/2026/Dec/23/boris-cherny/){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

Claude Code 创建者 Boris Cherny 说团队已几乎不再手写代码，并把长期路线图改成持续迭代流程，值得看 AI 如何改变产品开发节奏。

**对做产品的启发**：Claude Code 创建者 Boris Cherny 的一手实践观察，经 Simon Willison 引用。内容涉及 AI 写代码比例从低个位数到近 100%、路线图周期从 6 个月压缩到放弃长期规划，对理解 AI 产品迭代方式有迁移价值；但属于观点引用而非新发布，且无产品/代码/用户反馈证据，扣分至 8.2。

**继续验证**：关注 Boris Cherny 原文是否给出更多可验证的团队流程细节，以及 Anthropic 是否公开相关实践。

**原始来源**：rss · Simon Willison · 12月23日 18:29 北京时间 · [打开原文](https://simonwillison.net/2026/Dec/23/boris-cherny/){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

_今天没有值得单独展开的模型公司一手动态。_

### 其他值得留意

### [Neon vs. Opus: we measured what benchmarks can&#x27;t tell you](https://devin.ai/blog/neon-vs-opus){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.8/10

Devin 团队对比了 Neon 和 Opus 在真实使用中的表现，发现 Neon 在“超出用户请求范围”方面的投诉少了 22.1%，说明编码 agent 的体验差异不只看基准测试分数。

**对做产品的启发**：Devin 团队发布 Neon 与 Opus 的对比测量，给出用户投诉中“范围越界”下降 22.1% 等具体指标，属于有数据支撑的产品体验分析，对理解编码 agent 的用户体验差异有明确增量；但本质是厂商自测，需注意立场。

**继续验证**：关注是否有第三方复现该测量方法，以及 Neon 后续是否公开更多用户反馈数据。

**原始来源**：hackernews · gmays · 12月24日 07:51 北京时间 · [打开原文](https://devin.ai/blog/neon-vs-opus){:target="_blank" rel="noopener noreferrer"}

### [Vercel Drives are now accessible without a Sandbox](https://vercel.com/changelog/vercel-drives-are-now-accessible-without-a-sandbox){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.4/10

Vercel 让 Drives 不用启动 Sandbox 就能读写文件，开发者可以在 agent 运行前上传文件、运行后下载结果，方便搭建 agent 产品。

**对做产品的启发**：Vercel 官方 changelog 宣布 Drives 可在不启动 Sandbox 的情况下读写文件，提供 REST API、JS/Python SDK 和 CLI，并支持 Linux FUSE 只读挂载。对构建 agent 产品的开发者有直接可迁移增量，属于正式功能更新，按 7.4 分。

**继续验证**：关注 Drives 与 Sandbox 的权限边界、定价和实际 agent 场景案例。

**原始来源**：rss · Tom Lienard · 12月24日 04:52 北京时间 · [打开原文](https://vercel.com/changelog/vercel-drives-are-now-accessible-without-a-sandbox){:target="_blank" rel="noopener noreferrer"}

### [MCP Observability now shows response sizes](https://vercel.com/changelog/mcp-observability-now-shows-response-sizes){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.3/10

Vercel 的 MCP 监控现在能看到每个工具返回多少数据，帮开发者发现哪些 MCP 响应太大、会占满 agent 的上下文窗口。

**对做产品的启发**：Vercel 官方 changelog 为 MCP Observability 增加响应大小指标（P50/P95、按工具和方法统计、错误响应大小），直接对应 agent 上下文窗口被大响应占满的问题。属于正式功能更新，对构建 MCP 产品的开发者有明确增量，按 7.3 分。

**继续验证**：关注该指标是否支持告警和按项目对比，以及社区是否出现基于响应大小的优化实践。

**原始来源**：rss · Abdul Haidar · 12月23日 23:39 北京时间 · [打开原文](https://vercel.com/changelog/mcp-observability-now-shows-response-sizes){:target="_blank" rel="noopener noreferrer"}

### [Shellvetica](https://eieio.games/shellvetica/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.2/10

开发者 samwho 做了一个把 shell 命令渲染成字体的交互式网页项目 Shellvetica，用户可在浏览器里实时编辑命令并看到输出变化，因创意和实现难度获得大量讨论。

**对做产品的启发**：有可交互 Demo 和大量真实用户反馈的创意项目，展示了用字体渲染实现响应式 shell 的构建思路，对理解“AI 之外的产品创意与前端实现”有迁移价值，但与 LLM 产品直接关联较弱。

**继续验证**：观察作者是否公开实现细节或开源代码，以及社区是否衍生出类似交互式工具。

**原始来源**：hackernews · samwho · 12月24日 01:13 北京时间 · [打开原文](https://eieio.games/shellvetica/){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：SQLite：一种轻量级数据库，整个数据库就是一个文件，适合小型项目入门
- **知识点**：WebAssembly/Pyodide：让 Python 程序在浏览器里运行的技术，不用装 Python 也能用 Python 工具
- **知识点**：Function Calling（函数调用）：AI 不只是聊天，还能触发具体工具操作数据库，这里体现为 AI 建议转化为实际的清洗动作
- **知识点**：AI Agent（AI 智能体）：不只是回答问题，而是能自主执行多步骤任务——这里 AI 自己写代码、测试、迭代，就是 Agent 的典型用法
- **动手练习**：30 分钟动手：访问 edit.datasette.io，新建一个数据库，导入一份公开 CSV（如下载一个城市的公交站点数据），尝试创建表格、修改几行错误数据，然后开启 AI 辅助（需自备 OpenRouter API key）让它建议如何统一&#x27;站点名称&#x27;字段的格式混乱问题。
- **动手练习**：访问 https://vracing.vercel.app/ 玩一局，然后打开浏览器开发者工具（F12）的 Network 标签，观察比赛时下载的 .wasm 文件——这就是 AI 写的驾驶程序。再点「Duels」看两个 AI 对战，对比不同模型的驾驶风格差异。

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
