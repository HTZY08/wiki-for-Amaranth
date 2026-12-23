---
title: "How AI is changing AI research — 用 5,597 条工作流给自家研发打分：AL4 过半，但「决定做什么」只有 14% 自动化"
date: 2026-12-21
source: "https://www.anthropic.com/research/ai-changing-ai-research"
---

# How AI is changing AI research

**发布日期：** 2026-12-21
**来源：** https://www.anthropic.com/research/ai-changing-ai-research
**工程范式：** 把「AI 在多大程度上参与自己的研发」做成可复算的指数：Epoch 的 AL0–AL5 六级尺子 + 542 条工作流 + 用 Claude 自己拉取和评分，结论按「研究的窄口在哪」来报——越靠近决策，自动化越低。

## 设计哲学

**核心约束：** 对外说「AI 加速了研发」是空的，必须给出可复核口径。原文把难点摆在两处：一是**内部模型没有公开价**，得假设替代价格；二是**没有自动化度量标准**，所以搬 Epoch AI 的 Automation Level 分级。

**做了什么选择：**
- **口径提前声明**：花费按**公开 API 标价**折算，不是内部真实成本：`measured at API list prices rather than our own cost`。
- **对不确定度直说**：因内部模型无价，替换假设不同导致增长倍数区间 **约 60×–350×**（文中主数字是 ~100×），并把方法放在 Appendix E。
- **自己承认分母问题**：`After human review, we ended up selecting about 2% of them`（Claude 三周造出大量候选 RL 环境里只有约 2% 进入生产训练）——而且明说按人时加权的平均**可能低估少数领域的巨大收益**。
- **口径纠错**：主动纠正自己此前的措辞，`we've previously referred to this level as "AI leads," we find this shortening glosses over the role of human oversight`，改用 Epoch 原文定义。
- **披露分母外的盲区**：内部渠道之外的空间（未进打分）占内部 agent token 的 `at most about 6%`。

**放弃的东西：** 不做因果结论（`we're unsure exactly how much this is speeding up the rate of AI capability increases`）；不把「任务级 AL5」当作「工作流 AL5」。

## 关键架构决策

这是**度量系统**的报告，架构即方法论：

- **指数结构**：Anthropic R&D Automation Index，542 条 AI R&D 工作流，每条按 AL0（无 AI）→ AL5（完全自主）打分。AL4 定义（引 Epoch）：`Leads, completing most of the task end to end from a high-level ask; human supervises, course-corrects, and approves outputs.`
- **第二套更宽的数据集**：全公司范围，每周抽样约 **200 名员工**，整理出 **5,597 条工作流**，在 1/4/7/10 月四个时点打分；同时跟踪样本里的**工作单元**（unit of work）全生命周期，看哪段是 agent 做的、人在哪儿介入。按人时加权（1–10 月人时，跨月固定）。
- **只用「工作痕迹」**：`work traces` —— 内部沟通渠道与文档里人和 agent 留下的记录，比 transcript 多覆盖「人怎么讨论、活从哪来、影响了什么」。
- **评分由模型做**：数据收集和打分由 Claude agent 与分类器执行；对 Automation Index，`Claude agreed with staff ratings about as often as staff agreed with each other`（即与人对人的一致性相当）；但本次未校准，**明说数字是近似值**。
- **任务分类**：用 Epoch 的 O*NET for AI R&D 的 62 个任务 / 6 类（deciding, designing, building, running, analyzing, communicating）；约 3/4 的工作能对上其中某类。
- **「自动化原料」六问**：Initiative / Remit / Access / Context / Capability / Authority —— 判断一个工作单元能不能交给 agent 的可操作清单。
- **软硬划分**：用一段 prompt 把工作流按 crisp（目标已定，只问怎么到）到 fuzzy（要在多个好东西之间权衡）排序，作为解释变量。

**未披露：** 校准后的置信区间、逐工作流明细、内部模型的具体价目假设。

## 关键结果

- **花费**：中位研究员的 agent 花费从 1 月到 11 月 22 日增长**约 100 倍**（按 API 价、28 天滑动平均）；p90 研究员从上半年为**中位的 4–5 倍**扩大到 11 月底的 **11 倍**。
- **自动化水平**：到 11 月底，**约 50%** 的 AI R&D 工作达到 AL4 及以上（2 月 **<1%**，8 月 **26%**）；**没有任何工作流达到 AL5**（个别常规步骤能到 AL5，如监控训练、修常见故障、发状态更新）。
- **按任务类型（10 月，AL4+ 占比）**：Analyze **78%**、Build **74%**、Communicate **70%**、Run **64%**、Design **32%**、Decide **14%**。
- **产出指标**：11 月人均代码输出约为 **2021–2024 平均值的 150 倍**；核心训练团队的训练 run 数量约为 **2025 年的 6 倍**；10 月人均完成工作量约为 1 月的 **约 9 倍**（原文：「增长像漏斗一样从流程一端收窄」——花费 100×、人均代码 30×、人均完成工作 9×）。
- **安全/风险侧**：1–10 月模型开发人时 **+37%**，风险缓解人时**近乎三倍**（原文 `nearly tripled`，第三方读作 191%），增量主要在安全、滥用防护与 agent 监控；10 月最清晰定义的工作 **78%** 达 AL4+，而最 fuzzy 的只有 **14%**。
- **代码贡献**：5 月时 Claude 撰写代码库合并量 **>80%**；现在几乎全部合并变更由内部 agent 撰写，人更多是同时指挥多个 agent 的管理者角色。
- **权力边界**：`no area of our research is being done fully autonomously`；近期决定**推迟下一次大型预训练 run**（主要为了加强权重安全与对齐），并把 100 多名员工转到安全与安全工作。

## 范式对比

- **对比 OpenAI 12-22 安全案例**：OpenAI 报的是**闸门数据**（41 次暂停、审批时长）；Anthropic 报的是**生产率数据**（花费倍数、AL 分级）。两家在同一天把「内部研发过程」变成了公开产出。
- **对比 12-21《Piloting a speed limit on AI self-improvement》**：那篇是限速的**执行结果**（能力研究占比 12%→0.3%），这篇给了限速的**背景指标**（AL4 已过半），两篇构成「先测速再限速」的完整链条。
- **对比 12-15《Evidence scaling agents》/ 12-04《Measuring capabilities pacing frontier》**：这篇是同一套度量体系的更新版，把范围从 542 条扩到 5,597 条工作流。
- **对比 DeepMind 12-22 的「10 万工程师日常使用」**：DeepMind 用使用密度当评测信号，Anthropic 用**外部分级尺 + 自评打分**当治理信号；前者是质量回路，后者是节奏控制。
- **对比 OpenAI 的研究加速报告**（原文明引 `we were glad to see OpenAI share similar reports recently`）：OpenAI 报使用量，Anthropic 报「人在干什么」，口径更偏任务分类。

## 社区评价

未取得可核查的 HN/Reddit 原始串。第三方解读集中三点：一是「超过一半的 AI R&D 工作由 AI 主导」被广泛引用（并注明 AL4 仍有人监督）；二是 60×–350× 的区间被用来质疑单一倍数不可引用；三是「72 小时内出现多份内部生产率报告（Anthropic + OpenAI）」被读作监管压力下的透明度竞争。所有数字来自 Anthropic 原文，未经独立核验；原文亦自陈本数据集**尚未校准**。

## 可复用的工程经验

1. **度量要挂外部分级尺**（Epoch AL0–AL5）——自造等级无法横比，对齐外部定义还能防止自己「降标准」。
2. **不确定度区间必须与主数字一起给出**：100× 是主数字，60×–350× 是同一份假设变动下的范围。只报点估计的倍数基本不可引用。
3. **「自动化」要按任务类型拆**：Decide 14% vs Analyze 78%，只看总数会让人误以为研究可以全自动；瓶颈正在 fuzzy 的那一端。
4. **让人时加权，同时说明它的偏差方向**：按人时加权会低估「少数领域少数几步」的指数级收益——原文自己写了这条免责。
5. **评分者一致性测试可以「用模型代替人」但有前提**：模型与人一致度≈人对人一致度，是它能做打分的必要条件；但未校准前只能当近似值。
6. **「自动化原料六问」可直接当 checklist**：Initiative/Remit/Access/Context/Capability/Authority —— 任何 agent 化推进卡住，先看是哪一项缺。
7. **公开自己的度量盲区比例**（≤6% token 未覆盖）比声明「全覆盖」可信。
