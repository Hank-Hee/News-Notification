---
layout: default
title: "AI产品情报 · 2026-11-30"
date: 2026-11-30
lang: zh
---

**日期**：2026-11-30　 **更新时间**：2026-11-30 16:18 北京时间

> 从 120 条内容中筛选出 3 条重要资讯。

> 今日高质量增量有限，因此未使用低质量内容补足数量。

<nav class="daily-toc">
<a href="#daily-focus">今日重点</a> · <a href="#product-teardown">产品拆解</a> · <a href="#newsletter-picks">Newsletter 精选</a> · <a href="#how-they-build">他们怎么做</a> · <a href="#model-company-news">模型公司动态</a> · <a href="#learn-today">今天学什么</a> · <a href="{{ '/products/' | relative_url }}">产品情报库</a> · <a href="#archives">历史日报</a>
</nav>

<a id="daily-focus"></a>
## 今日重点

- Joshua Wolk 用 Claude 辅助分析天文数据并发现一颗矮行星候选，Claude 主要帮忙找出轨道计算代码的 bug，展示了 LLM 在科研流程中的辅助角色。
- 开发者 valliveeti 发布 Wideband，按速度而非 token 收费提供 DeepSeek V4.1 Flash 推理 API，试图解决重度用户被按量计费压垮的问题，目前仍在早期。
- Simon Willison 在 Lenny 播客中谈编码 Agent 普及一年后工程师角色变化，认为写代码在退场、判断力和权衡能力更重要，对理解 AI 产品边界有参考价值。

<a id="product-teardown"></a>
## 产品拆解

### 1. [业余爱好者用 Claude 排查代码 bug，辅助发现矮行星候选体](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：Joshua Wolk 用 Claude 辅助分析天文数据并发现一颗矮行星候选，Claude 主要帮忙找出轨道计算代码的 bug，展示了 LLM 在科研流程中的辅助角色。

**评分**：7.2 / 10　 **证据**：已核验

**产品 / 团队**：Claude / nhatcher

**目标用户**：有编程基础的业余天文爱好者、需要处理公开天文数据的科研辅助人员

**它是什么**：一篇个人博客记录：业余天文爱好者 Joshua Wolk 借助 Claude（Anthropic 的 LLM）检查轨道计算代码，从公开望远镜数据中筛选出一颗可能的矮行星

**用户问题**：从海量巡天数据中筛选移动天体时，自己写的轨道拟合代码有 bug，导致结果不可靠；同时需要快速遍历大量轨道假设

**使用流程**：
1. 从 Vera Rubin 天文台的公开数据库下载巡天图像数据
2. 用 Python 写代码提取移动天体、拟合轨道参数
3. 把代码贴给 Claude，让它帮忙检查逻辑错误和 bug
4. 用修复后的代码重新跑数据，锁定一颗高置信度的矮行星候选体，再交给专业天文学家验证

**AI 在做什么**：代码审查员：Claude 没有直接&#x27;发现&#x27;天体，而是帮作者定位了轨道计算代码中的一个 bug，使后续筛选结果变得可信

**怎么实现**：本质是把 LLM 当&#x27;会说话的 linter&#x27;——作者把 Python 函数和预期逻辑描述给 Claude，Claude 用其代码理解能力指出变量名混淆、公式写错等低级错误。这和让 LLM 直接算天文轨道完全不同，前者是 LLM 的强项（读代码找 bug），后者是弱项（数值计算易幻觉）

**需要理解的知识点**：
1. LLM 的&#x27;代码审查&#x27;能力：让模型读代码、找 bug，比让它从零写复杂科学计算更靠谱
2. RAG（检索增强生成）：这里虽未使用，但类似思路可扩展——把天文数据库文档&#x27;喂&#x27;给模型，让它帮写查询语句
3. Function Calling（函数调用）：LLM 不直接算轨道，而是调用你写好的专业函数，模型只负责生成参数或检查调用逻辑

**动手练习**：30 分钟练习：找一段自己写过、但已知有 bug 的 Python 脚本（50 行以内），故意不告诉 Claude bug 在哪，只描述&#x27;输出和预期不符&#x27;，让它逐行审查。对比它找出的问题与实际 bug 是否一致，体会 LLM 在&#x27;读代码&#x27;和&#x27;算数字&#x27;上的能力边界

**已知限制**：Claude 的具体版本号未公开；轨道 bug 的具体细节和修复方式未公开；最终候选体是否被国际天文学联合会（IAU）正式编号未公开；Vera Rubin 天文台数据的具体发布批次未公开

**原始来源**：hackernews · nhatcher · 11月30日 07:39 北京时间 · [打开原文](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate){:target="_blank" rel="noopener noreferrer"}

---
### 2. [Wideband：按速度而非 token 收费的 LLM 推理服务](https://wideband.dev/app?promo=HACKERNEWS){:target="_blank" rel="noopener noreferrer"}

**一句话看懂**：开发者 valliveeti 发布 Wideband，按速度而非 token 收费提供 DeepSeek V4.1 Flash 推理 API，试图解决重度用户被按量计费压垮的问题，目前仍在早期。

**评分**：7.2 / 10　 **证据**：早期信号

**产品 / 团队**：Wideband / valliveeti

**目标用户**：重度使用 LLM API 的开发者和小团队，尤其是被按 token 计费压垮、需要可预测成本的用户

**它是什么**：一个提供固定月费、不限 token 数量的 DeepSeek 模型 API 服务，用限速代替按量计费。

**用户问题**：主流 API（如 Claude、OpenAI）按 token 收费，重度用户账单不可预测且容易飙升；订阅制产品（如 Claude Pro）只给网页聊天，不给 API 调用权限

**使用流程**：
1. 注册账号（目前推广期可免费试用一天，无需绑卡）
2. 获取 API key，按文档接入自己的应用或脚本
3. 调用 DeepSeek V4.1 Flash 模型进行推理
4. 受限于套餐速度档位，不限制总 token 用量

**AI 在做什么**：提供文本生成、代码补全等推理能力，用户通过 API 直接调用

**怎么实现**：作者自比&quot;拨号上网时代 vs 自来水模式&quot;：不是转卖 Claude 等闭源 API（那样会被重度用户亏死），而是自己部署开源模型 DeepSeek V4.1 Flash，通过控制每个用户的推理速度（比如每秒处理多少 token）来平衡成本，换取固定月费的商业模式。

**需要理解的知识点**：
1. Token 计费：LLM 通常按输入+输出的字数（token）收费，长对话或高频调用会很贵
2. 开源模型 vs 闭源 API：DeepSeek 等开源模型可以自行下载部署，不用按调用次数给上游交钱，是&quot;固定成本&quot;模式的基础
3. 量化（Quantization）：一种压缩模型减少显存占用的技术，作者明确承诺不做量化以保证输出质量

**动手练习**：对比实验：用同一个 prompt 分别调用 OpenAI/Claude 的按量计费 API 和 Wideband 的免费试用，记录 100 次调用的总成本、平均响应速度、输出质量差异，估算自己项目每月用量下哪种模式更划算

**已知限制**：目前仅支持单一模型 DeepSeek V4.1 Flash；底层托管在 Azure 上，作者承认这仍是过渡方案而非最终自建基础设施；无公开定价页，具体速度档位和月费金额未公开；社区反馈注册后直接跳转到登录页、无产品信息预览；未公开是否会有并发数、总调用次数等隐性限制

**原始来源**：hackernews · valliveeti · 11月30日 02:35 北京时间 · [打开原文](https://wideband.dev/app?promo=HACKERNEWS){:target="_blank" rel="noopener noreferrer"}

---

<a id="newsletter-picks"></a>
## Newsletter 精选

_最近 7 天没有达到收录标准的新 Newsletter 内容；请查看数据源日志。_

<a id="how-they-build"></a>
## 他们怎么做

### [Lenny&#x27;s Podcast: Coding is solved—now what do we do? - Simon Willison](https://simonwillison.net/2026/Nov/29/lennys-podcast/){:target="_blank" rel="noopener noreferrer"} ⭐️ 8.2/10

Simon Willison 在 Lenny 播客中谈编码 Agent 普及一年后工程师角色变化，认为写代码在退场、判断力和权衡能力更重要，对理解 AI 产品边界有参考价值。

**对做产品的启发**：Simon Willison 一手分享其对编码 Agent 普及后工程师角色变化的判断，观点可直接迁移到 AI 产品经理对能力边界的理解，属高价值构建者洞察。

**继续验证**：播客完整版中关于 Agent 工作流的具体案例

**原始来源**：rss · Simon Willison · 11月30日 07:58 北京时间 · [打开原文](https://simonwillison.net/2026/Nov/29/lennys-podcast/){:target="_blank" rel="noopener noreferrer"}


<a id="model-company-news"></a>
## 模型公司动态

_今天没有值得单独展开的模型公司一手动态。_

<a id="learn-today"></a>
## 今天学什么

- **知识点**：LLM 的&#x27;代码审查&#x27;能力：让模型读代码、找 bug，比让它从零写复杂科学计算更靠谱
- **知识点**：RAG（检索增强生成）：这里虽未使用，但类似思路可扩展——把天文数据库文档&#x27;喂&#x27;给模型，让它帮写查询语句
- **知识点**：Function Calling（函数调用）：LLM 不直接算轨道，而是调用你写好的专业函数，模型只负责生成参数或检查调用逻辑
- **知识点**：Token 计费：LLM 通常按输入+输出的字数（token）收费，长对话或高频调用会很贵
- **动手练习**：30 分钟练习：找一段自己写过、但已知有 bug 的 Python 脚本（50 行以内），故意不告诉 Claude bug 在哪，只描述&#x27;输出和预期不符&#x27;，让它逐行审查。对比它找出的问题与实际 bug 是否一致，体会 LLM 在&#x27;读代码&#x27;和&#x27;算数字&#x27;上的能力边界
- **动手练习**：对比实验：用同一个 prompt 分别调用 OpenAI/Claude 的按量计费 API 和 Wideband 的免费试用，记录 100 次调用的总成本、平均响应速度、输出质量差异，估算自己项目每月用量下哪种模式更划算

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
