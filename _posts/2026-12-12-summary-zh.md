---
layout: default
title: "AI产品情报 · 2026-12-12"
date: 2026-12-12
lang: zh
---

**日期**：2026-12-12　 **更新时间**：2026-12-12 00:19 北京时间

> 从 183 条内容中筛选出 2 条重要资讯。

> 今日高质量增量有限，因此未使用低质量内容补足数量。

<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- 两位篮球教练在 Lenny 播客中展示他们用 AI 产品 Hoopsalytics 分析比赛数据，辅助决定谁上场和怎么训练，是垂直 AI 产品落地的真实案例。
- Anthropic 发布 Claude Code v2.1.345，新增失败工作流恢复、企业身份登录和托管权限设置等功能；它展示了 AI 编程工具如何补全工作流和权限管理，对做 AI 产品有参考价值。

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
### 2. [Claude Code v2.1.345：失败工作流可恢复、企业身份登录与托管权限设置](https://github.com/anthropics/claude-code/releases/tag/v2.1.345){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Anthropic 发布 Claude Code v2.1.345，新增失败工作流恢复、企业身份登录和托管权限设置等功能；它展示了 AI 编程工具如何补全工作流和权限管理，对做 AI 产品有参考价值。

**评分**：7.2 / 10　 **证据**：一手信息

**产品 / 团队**：Claude Code / claude-code-publisher\[bot\]

**目标用户**：需要在终端里用自然语言操作代码的开发者，以及需要集中管控权限的企业团队

**它是什么**：Anthropic 出品的终端 AI 编程助手，能在命令行里理解代码库、改文件、跑命令

**用户问题**：AI 编程时工作流中途崩溃或手动停止后得从头重来；企业里谁用什么模型、能访问哪些网站、哪些命令能跳过沙箱，缺乏统一管控入口

**使用流程**：
1. 在终端装完 Claude Code 后运行 \`claude login\`，企业用户可选 Workforce Identity 或 Microsoft Entra ID 登录
2. 用自然语言让 Claude 改代码、跑测试或启动子 Agent 并行处理任务
3. 若工作流失败或按 \`Ctrl+C\` 停止，进 \`/workflows\` 按 \`p\` 恢复，已完成的 Agent 不会重复跑
4. 企业管理员在后台设好权限规则（如允许自动访问哪些网站、谁能绕过沙箱），终端自动生效

**AI 在做什么**：在终端里扮演&#x27;能读能写能跑命令的协作者&#x27;，同时受企业策略约束（模型切换、权限审批、沙箱限制）

**怎么实现**：把 Claude 模型包进一个终端应用里，通过 MCP（Model Context Protocol，一种让 AI 调用外部工具的开放协议）连接代码编辑器、文件系统、Git 等工具；企业管控靠&#x27;托管设置&#x27;从云端下发权限策略，本地终端实时校验

**需要理解的知识点**：
1. Agent：不只是聊天，而是能自己规划步骤、调用工具、执行动作并记住状态的 AI 系统
2. MCP（Model Context Protocol）：让 AI 安全地调用外部工具（如读文件、跑命令）的标准接口，相当于 AI 的&#x27;USB 扩展坞&#x27;
3. 托管权限（Managed Settings）：企业从云端统一控制终端行为，而非每个开发者自己配置

**动手练习**：30 分钟：在本地终端装 Claude Code（\`npm install -g @anthropic-ai/claude-code\`），让它帮你新建一个 Python 项目、写个简单函数、跑测试；然后手动 \`Ctrl+C\` 中断，进 \`/workflows\` 按 \`p\` 恢复，观察已完成的步骤是否跳过

**已知限制**：子 Agent 并行时的任务拆分逻辑未公开细节；&#x27;自动模型切换&#x27;（如 Fable 5.2 切到 5.1）的触发阈值和 cryptanalysis 判定标准未公开；部分修复项（如 MCP 服务器 15 分钟跳过问题）的具体根因未说明

**原始来源**：github · claude-code-publisher\[bot\] · 12月11日 06:04 北京时间 · [打开原文](https://github.com/anthropics/claude-code/releases/tag/v2.1.345){:target="_blank" rel="noopener noreferrer"}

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

_今天没有值得单独展开的模型公司一手动态。_

<a id="learn-today"></a>
## 今天学什么

- **知识点**：Prompt Engineering（提示工程）：给 AI 的指令质量直接决定输出有没有用，同一组数据，提示词不同，结果可能从废话变成 actionable 建议
- **知识点**：RAG（检索增强生成）：把领域知识（比如&#x27;pace 这个数字越大代表越慢&#x27;）提前告诉 AI，避免模型凭常识猜错
- **知识点**：Function Calling（函数调用）：AI 不只是聊天，可以按固定格式输出结构化报告（阵容名单、训练要点），方便下游直接使用
- **知识点**：Agent：不只是聊天，而是能自己规划步骤、调用工具、执行动作并记住状态的 AI 系统
- **动手练习**：找一个你熟悉的领域（如健身、游戏、股票），用 Claude 或 ChatGPT：① 收集 10 行原始数据；② 写一段详细提示词，说明每个数字什么意思、你关心什么；③ 让 AI 输出一份&#x27;给外行看的建议报告&#x27;；④ 故意说一个判断错误，看 AI 会不会纠正你
- **动手练习**：30 分钟：在本地终端装 Claude Code（\`npm install -g @anthropic-ai/claude-code\`），让它帮你新建一个 Python 项目、写个简单函数、跑测试；然后手动 \`Ctrl+C\` 中断，进 \`/workflows\` 按 \`p\` 恢复，观察已完成的步骤是否跳过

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
