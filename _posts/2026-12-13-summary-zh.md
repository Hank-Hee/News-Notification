---
layout: default
title: "AI产品情报 · 2026-12-13"
date: 2026-12-13
lang: zh
---

**日期**：2026-12-13　 **更新时间**：2026-12-13 21:27 北京时间

> 从 117 条内容中筛选出 5 条重要资讯。

> 今日高质量增量有限，因此未使用低质量内容补足数量。

<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- 两位篮球教练在 Lenny 播客中展示他们用 AI 产品 Hoopsalytics 分析比赛数据，辅助决定谁上场和怎么训练，是垂直 AI 产品落地的真实案例。
- 有人做了一个可玩的“撸猫模拟器”网页，用户反馈猫对操作几乎没有反应，是一个有真实反馈但完成度低的小产品案例。
- Simon Willison 发布 Datasette 认证插件，让用户用 Bluesky 账号直接登录，无需配置 OAuth，展示了低摩擦身份集成思路。
- Claire Vo 用 GPT-6.3 Astra 和 Codex 持久模式在 72 小时内完成代码清理、自动化 QA 等任务，展示了 AI 编程代理的实际用法和局限。
- 开发者让 AI Agent 连续运行 15 天构建视频编解码器，展示长周期 Agent 自主开发的可能性。

<a id="product-teardown"></a>
## 产品拆解

### 1. [两位篮球教练如何用 AI 决定谁上场、怎么练：Hoopsalytics 实战拆解](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：两位篮球教练在 Lenny 播客中展示他们用 AI 产品 Hoopsalytics 分析比赛数据，辅助决定谁上场和怎么训练，是垂直 AI 产品落地的真实案例。

**评分**：8.2 / 10　 **证据**：一手信息

**产品 / 团队**：Hoopsalytics / Lenny Rachitsky

**目标用户**：篮球教练（从职业队到业余青少年队）

**它是什么**：一个篮球垂直领域的 AI 数据分析平台，把比赛统计表翻译成教练能直接用的上场建议和训练方案。

**用户问题**：一场比赛产生约 120 个数据点，但大多数教练没有数据分析背景，看不懂这些数字该派什么用场；手动做球探报告要花 6 小时。

**使用流程**：
1. 上传比赛数据或 box score（技术统计表）到平台
2. AI 自动生成球探报告、阵容推荐、球员评估
3. 教练审阅结果，用领域知识纠正或覆盖 AI 建议
4. 把报告打印或分享给球员，用于针对性训练

**AI 在做什么**：把原始统计数据翻译成教练语言（如&#x27;这套五人阵容防守效率最高&#x27;），并生成可执行的战术建议；教练保留最终决策权。

**怎么实现**：核心思路是&#x27;领域专家写 prompt 当护城河&#x27;——教练把自己几十年的篮球判断编码成提示词模板，让大模型按教练的框架（比如&#x27;三 R 原则：空间、节奏、射程&#x27;）来解读数据，而不是让模型自己瞎分析。

**需要理解的知识点**：
1. Prompt Engineering（提示工程）：不是随便问 AI，而是把专家经验写成固定模板，让输出稳定可用
2. RAG（检索增强生成）：未公开 Hoopsalytics 是否使用，但同类垂直产品常把领域知识库塞给 AI 参考，避免胡说
3. Human-in-the-loop（人机协同）：AI 出草稿，专家做最终判断和纠错，不是全自动

**动手练习**：找一个你熟悉的领域（如健身、炒股、游戏），拿一份原始数据表（如一周训练记录或股票日线），用 Claude/ChatGPT/DeepSeek 写一段 prompt：先定义 3 个该领域的判断标准，再让 AI 按这个框架分析数据并给出可执行建议。对比&#x27;随便问&#x27;和&#x27;带框架问&#x27;的输出质量差异。

**已知限制**：未公开具体使用的大模型版本、是否接入实时视频分析、定价模式、以及&#x27;120 个数据点&#x27;是否对全部用户层级开放；Claude Code 在开发中的具体作用范围未详细说明。

**原始来源**：newsletter · Lenny Rachitsky · 12月8日 00:01 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"}

---
### 2. [撸猫模拟器：一个完成度低的网页交互 Demo](https://pet-the-cat.pages.dev/){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：有人做了一个可玩的“撸猫模拟器”网页，用户反馈猫对操作几乎没有反应，是一个有真实反馈但完成度低的小产品案例。

**评分**：7.2 / 10　 **证据**：已核验

**产品 / 团队**：Cat Petting Simulator / cainxinth

**目标用户**：想快速体验简单网页交互的用户、对 AI 辅助做小型网页 Demo 感兴趣的初学者

**它是什么**：一个用浏览器打开的网页小游戏，用户可以用鼠标模拟抚摸猫咪，但猫咪反馈极少。

**用户问题**：用户想在线体验

**使用流程**：
- 未公开

**AI 在做什么**：未公开

**怎么实现**：未公开

**需要理解的知识点**：
- 未公开

**动手练习**：未公开

**已知限制**：作者未公开是否使用 AI 工具开发；猫咪反馈逻辑的具体规则未公开；用户反馈存在矛盾（有人看到尾巴摆动，有人完全无反应），可能与浏览器或操作方式有关。

**原始来源**：hackernews · cainxinth · 12月13日 04:19 北京时间 · [打开原文](https://pet-the-cat.pages.dev/){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

### [两位篮球教练如何用 AI 决定谁上场、怎么练：Hoopsalytics 实战拆解](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

两位篮球教练在 Lenny 播客中展示他们用 AI 产品 Hoopsalytics 分析比赛数据，辅助决定谁上场和怎么训练，是垂直 AI 产品落地的真实案例。

**对做产品的启发**：Lenny Newsletter 的 How I AI 节目，两位篮球教练展示 Hoopsalytics 如何用 AI 辅助决定上场阵容和训练安排，属于有真实产品、真实用户场景的一手案例，能让初学者理解 AI 在垂直场景中解决什么问题，符合高价值标准。

**继续验证**：关注 Hoopsalytics 的产品功能细节、用户反馈和是否公开 Demo。

**原始来源**：newsletter · Lenny Rachitsky · 12月8日 00:01 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches){:target="_blank" rel="noopener noreferrer"}

### [I Hated GPT-6.2. GPT-6.3 Astra Changed My Mind.](https://www.lennysnewsletter.com/p/i-hated-gpt-62-gpt-63-astra-changed){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.5/10

Claire Vo 用 GPT-6.3 Astra 和 Codex 持久模式在 72 小时内完成代码清理、自动化 QA 等任务，展示了 AI 编程代理的实际用法和局限。

**对做产品的启发**：Claire Vo 基于 72 小时早期访问，详细记录用 GPT-6.3 Astra 和 Codex Persistent Mode 构建多个项目的实践，包括清理 25 万行代码、自动化 QA 等，有具体构建过程和产品反馈，对初学者理解 AI 在开发流程中的作用很有价值。

**继续验证**：关注 Persistent Mode 的正式开放范围和更多开发者复现反馈。

**原始来源**：newsletter · Claire Vo · 12月12日 03:15 北京时间 · [打开原文](https://www.lennysnewsletter.com/p/i-hated-gpt-62-gpt-63-astra-changed){:target="_blank" rel="noopener noreferrer"}


<a id="how-they-build"></a>
## 他们怎么做

### [Show HN: I left AI agents running for 15 days to build a video codec](https://cribbinsb.github.io/nanocodec/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.6/10

开发者让 AI Agent 连续运行 15 天构建视频编解码器，展示长周期 Agent 自主开发的可能性。

**对做产品的启发**：构建者让 AI Agent 连续运行 15 天完成视频编解码器项目，有过程记录和可验证产出，属于高价值 Agent 实践案例，但讨论热度低、细节有限，未达 8 分。

**继续验证**：关注 Agent 运行日志、失败模式和成本数据是否公开

**原始来源**：hackernews · bernandocribben · 12月13日 00:36 北京时间 · [打开原文](https://cribbinsb.github.io/nanocodec/){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

_今天没有值得单独展开的模型公司一手动态。_

### 其他值得留意

### [datasette-auth-atproto 0.1](https://simonwillison.net/2026/Dec/12/datasette-auth-atproto/){:target="_blank" rel="noopener noreferrer"} ⭐️ 7.0/10

Simon Willison 发布 Datasette 认证插件，让用户用 Bluesky 账号直接登录，无需配置 OAuth，展示了低摩擦身份集成思路。

**对做产品的启发**：Simon Willison 发布 Datasette 的 AT Protocol 认证插件 0.1，有代码、Release 和演示视频，展示了无需配置的 OAuth 登录体验，对构建者理解轻量认证集成有可迁移价值，但非 AI 核心产品。

**继续验证**：关注该插件在真实 Datasette 实例中的采用反馈。

**原始来源**：rss · Simon Willison · 12月13日 07:35 北京时间 · [打开原文](https://simonwillison.net/2026/Dec/12/datasette-auth-atproto/){:target="_blank" rel="noopener noreferrer"}


<a id="learn-today"></a>
## 今天学什么

- **知识点**：Prompt Engineering（提示工程）：不是随便问 AI，而是把专家经验写成固定模板，让输出稳定可用
- **知识点**：RAG（检索增强生成）：未公开 Hoopsalytics 是否使用，但同类垂直产品常把领域知识库塞给 AI 参考，避免胡说
- **知识点**：Human-in-the-loop（人机协同）：AI 出草稿，专家做最终判断和纠错，不是全自动
- **动手练习**：找一个你熟悉的领域（如健身、炒股、游戏），拿一份原始数据表（如一周训练记录或股票日线），用 Claude/ChatGPT/DeepSeek 写一段 prompt：先定义 3 个该领域的判断标准，再让 AI 按这个框架分析数据并给出可执行建议。对比&#x27;随便问&#x27;和&#x27;带框架问&#x27;的输出质量差异。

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
