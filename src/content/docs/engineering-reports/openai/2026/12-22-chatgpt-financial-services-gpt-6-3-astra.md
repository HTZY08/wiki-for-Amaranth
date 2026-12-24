---
title: "ChatGPT for Financial Services — 自建金融检索索引，再用真实交易任务训「怎么搜」：厂商 eval 给全信息，只测判断"
date: 2026-12-22
source: "https://openai.com/index/chatgpt-financial-services-updates/"
---

# The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra

**发布日期：** 2026-12-22
**来源：** https://openai.com/index/chatgpt-financial-services-updates/
**工程范式：** 垂直行业版本不去换模型，而是**换检索层**：在与 ChatGPT 网页搜索同一套基础设施上新建一份金融索引，先把文档加工完再让人搜，并且**用真实交易任务训练模型使用这份索引**。

## 设计哲学

**核心约束：** 金融工作的价值不在通用推理，而在**几百页 filing 里的一条脚注**。原文给的例子：年报显示明年到期债务 8 亿美元，随后季报的脚注会披露其中 5 亿已经再融资、期限延长五年——找到这条披露，分析结论就变了。

**做了什么选择：**

- **索引是自己造的**：`We've built a new financial search index on the same infrastructure that powers ChatGPT's web search`。
- **把「预处理」前移**：`our models now spend more time processing and summarizing financial documents before users search them`——更贵的模型工作放在索引构建期，而不是查询期。
- **训模型用索引**：`We also trained GPT-6.3 Astra to search our financial index more effectively`，训练任务`drawn from real financial transactions`，学的是跨文档找信息再 reconcile。
- **评测用「全信息」控制变量**：56 个内部投行任务里`Each model received all the information needed to complete the assignments`——这样测的只有"推理与判断"，不掺检索能力。

**放弃的东西：**

- 放弃「一个通用搜索框能解决金融检索」的假设（脚注级召回需要专门的索引）。
- 评测口径的代价写在明处：给全信息的分数**不能外推到端到端**（端到端还要叠检索、工具、文件格式）。
- 行业数据的作者权交给合作方：LSEG、Grata、PitchBook、Daloopa、LSEG News、Quartr、Crunchbase、Nasdaq、FMP、Fiscal.ai 等内置数据是接入而非自产。

## 关键架构决策

**1) 检索层：新索引 + 模型侧搜索训练 + 五个 reasoning effort 逐档验证**

- 用两套索引做 A/B（旧/新），在两份**外部**基准上比较：**FrontierFinance** 与 **Vals AI Finance Agent v2.1**。
- 结果口径：`on both benchmarks, GPT-6.3 Astra scored higher with the new index at all five reasoning effort levels we tested`。

**2) 推理层：GPT-6.3 Astra 承载判断**

原文说模型发布时就`trained it to use financial search tools more effectively`——模型训练与工具/索引是配套的，不是事后拼装。

**3) 工具层（按工作流而不是按功能命名）**

- **Company Screeners**：按投资条件筛公司（例：营收增速 >10% 且营业利润率转正的美股软件公司），然后追问增长来源，**带引用**到原始披露。
- **Email with ChatGPT**：把 lender 的原始与修订版 term sheet 转进来，做并排对比（利率、费用、借款上限变动）。
- **Excel / Word / PowerPoint 加载项**：共享 ChatGPT 历史、skills、plugins、账户记忆与建议 prompt——在 ChatGPT 里做完研究，到 Excel 里接着跑估值敏感性，到 PowerPoint 里套公司模板出材料。
- **Earnings Calls & Live Events**：从电话会记录的一行**跳到录音的对应时刻**（用来核实管理层说的是"确认了新的发货日期"还是"只是给了个估计"）。
- **数据接入**：LSEG I/B/E/S 一致预期、Grata Intelligence（私有公司画像/股权/营收估计），以及 10,000+ 插件的目录；并通过 S&P Global、MSCI、Moody's 等让企业用已有订阅权限取数。
- **Datasite 集成**：受邀 deal team 通过 **MCP** 在 ChatGPT 内打开并分析尽调文档，`ensures access permissions and keeps the content securely within Datasite`（权限与内容留在数据源头）。

**4) 企业侧控制（toB 的硬要求）**

管理员按角色限定可执行动作、按工作区做 information barriers、发布 Excel/PowerPoint 模板；可选内容存储位置与（受支持区域内）推理位置；桌面端 ChatGPT Work 可把受支持模型的请求直接发到 **Amazon Bedrock**（用客户自己的 AWS 权限）；自建应用的模型访问可走 **Microsoft Foundry on Azure** 或 **Google Cloud**；默认不用客户数据训练、可设保留策略、日志可导出到既有审计系统。

## 关键结果

- **56 个内部投行任务**（信息给全）：**GPT-6.3 Astra 平均 50.9%**，对比 **Claude Fable 5.2 的 46.8%**，同时**每任务成本约低 70%**（均为 OpenAI 自述）。
- **新索引**：在 FrontierFinance 与 Vals AI Finance Agent v2.1 两个外部基准上，**五个 reasoning effort 档位全部得分更高**。
- **原文未公开的数字**：两个外部基准的具体分数、五个档位分别是哪些、56 个任务的评分 rubric、样本分布与置信区间；也未给出端到端（含检索）的对比成绩。第三方复现所需的题目集与评分脚本均未公开。

## 范式对比

- **vs Anthropic 的「能力→护栏」披露路线**：Anthropic 在系统卡里把评测、阈值、判定理由（含 judgment call）写出来；这篇是**产品更新**体例，评测只给一个均值对比与相对成本，方法学信息最少到「给了全部信息」这一句。
- **vs Anthropic Claude 3D Builds（相邻两天）**：一个是把新能力做成 artifact（能造出来），一个是把已有能力做成行业检索 + 工作流入口（能查得到、能带引用）。两条都在做「最后一步的落地形态」，方向不同。
- **vs 第三方金融 agent 基准（Vals AI 等）**：这里出现一个可复用的范式——**同时**引用外部基准（验证索引）和自建内部基准（验证判断），但内部基准不公开，外部无法对齐；这种「外部背书 + 内部评分」的组合在金融垂直里已成惯例。
- **vs 同期的 AGI 叙事（12-21/12-22 的 AI R&D 风险讨论）**：同一周里，前沿叙事在谈自主研发风险，产品线在谈脚注级检索、加载项共享记忆、按角色限权——**同一天的两种时间尺度**。

## 社区评价

本次未检索到可引用的 HN / Reddit 独立技术讨论。可见第三方反应集中在两点：（1）50.9% vs 46.8% 是 4.1 个百分点的差距，且无误差条；（2）自建索引 + 自建评测的组合难以外部复核。原文的合作方引语（BBVA、Evercore、Millennium、Cantor Fitzgerald、a16z 等）属于客户表态。

## 可复用的工程经验

1. **垂直场景先改检索层，不动模型**：新索引 + 模型先整理再让用户搜，是把大模型算力花在「建库」而不是「每次查询」的典型权衡。
2. **脚注级召回要建专门的索引**——把「引用到脚注」当索引目标，而不是把 PDF 切块丢进向量库。
3. **评测要控制变量并承认代价**：把信息给全单测判断力，同时明说这些分数不能外推端到端。
4. **跨应用共享记忆（ChatGPT ↔ Excel/Word/PPT）比多加一个工具实用**：研究在聊天里做，量化在表格里接着做。
5. **私有数据接入走 MCP 且权限留在数据源**（Datasite 模式）：内容与权限都不离开数据持有方，接入方只拿查询结果——可复制的合规架构。
6. **企业落地的可选部署路径要写清**（Bedrock / Azure Foundry / Google Cloud / 自选存储与推理区域），因为金融客户按这四点做采购决策。
