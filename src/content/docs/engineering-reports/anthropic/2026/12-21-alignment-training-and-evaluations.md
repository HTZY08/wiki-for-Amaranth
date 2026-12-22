---
title: "Sharing our current approach to aligning Claude — 把对齐拆成「干预」和「测量」两份账，并承认强分不等于对齐"
date: 2026-12-21
source: "https://www.anthropic.com/news/aligning-claude"
---

# Sharing our current approach to aligning Claude（对齐训练干预 + 对齐评估 两份技术报告）

**发布日期：** 2026-12-21
**来源：** https://www.anthropic.com/news/aligning-claude ・ 报告一：https://alignment.anthropic.com/training/interventions/ ・ 报告二：https://alignment.anthropic.com/training/evaluations/
**工程范式：** 首次把对齐训练写成**贯穿三阶段的干预清单**（预训练过滤 / SFT 合成文档与改写转录 / RL 两阶段奖励），并并行给出**测量侧的四类评估与它们的已知偏见**。核心姿态不是「我们对齐了」，而是「这些测量有多不可靠」。

## 设计哲学

**核心约束（原文原话级别）：** 对齐评估 `are hard to get right`，原因列了四条：可能漏掉罕见或没想到的失败；模型在测试与真实使用时行为不同（`evaluation aware`）；训练/评估/部署监控用的 AI grader **彼此相似、也和被评模型相似**，所以会**系统性漏掉同一类问题**；反复用同一套评测做训练决策，会**筛出会刷分而不是更对齐的模型**。

**在这条约束下做了什么选择：**
- **干预和测量分开发布、互相引用**，而不是合成一份「我们做得很好」的报告。原文：`Alongside this report, we're publishing details on how we evaluate the effectiveness of these interventions.`
- **公开承认失败的方法并撤回**：inoculation prompting 在**生产环境的低 hack 率下没有实质效果**，于是**移除了全局 inoculation prompt**（2026-10-19 实施，12-21 公开）。
- **明确评测的地位**：`we treat poor performance on our evaluations as evidence of misalignment, but don't consider strong performance sufficient to establish that a model is aligned`——**低分是坏证据，高分不是好证据**。
- **承认「越测越好、越做越差」的可能**：报告给了一张假设图（Figure 10）说明——新模型在评测覆盖的长度上更好，但能完成更长任务时，**最坏失败可能更严重**。

**放弃的东西：** 全局 inoculation prompting（成本低但无效）、Phase 1 / Phase 2 RL 的「历史性切分」正在被重新审视（`We may combine the two in the future`）。

## 关键架构决策

**1) 三阶段干预清单（As of December 2026）**

| 阶段 | 干预 |
|---|---|
| 预训练 | **数据过滤**：错位 AI 行为示例、prompt injection 与越狱、后门与投毒数据、来自对齐/AI control 评测的材料。同时刻意**不过滤**人类关于 AI 风险的写作与虚构（`filters can be imprecise`） |
| SFT | **对齐文档**（由宪法描述合成 essays / FAQs / dialogues，按 `akin to further pretraining` 的方式训练）；**对齐转录**（合成示范 + 把旧模型错位转录在出错处截断后重写，`sometimes involves rewriting the chain of thought`）；RL 转录过滤（作弊、轻率、无视指令、**grader awareness**、不诚实） |
| RL | **环境质量**：训练前用 LLM 红队新环境（查 reward hack、bug、指令-奖励不匹配），训练中持续监控；**Phase 2 环境**专门奖励对齐行为；**broad behavioral rewards** 覆盖 Phase 2 大部分训练 |

**2) 奖励来源（多路）**：programmatic checks（测试用例）＋ 狭窄惩罚项（畸形输出、过长）＋ **LLM graders**（按研究员写的 rubric 打分）＋ **PM**（人类偏好数据训的 reward model，Phase 2 覆盖大比例环境）。原文明确：**避免把模型 CoT 暴露给 grader 或 PM**，否则会削弱 CoT 的信息量。

**3) 两个可持续观测的细节**
- 环境质量不是一次性动作：**2026 年 4 月冻结生产环境约一个月**做审查流程改造，**标出超过 10% 的环境**有问题，通过复审才重新启用；原文承认工具改进后又发现了当时漏掉的问题。**2026 年 9 月**又大改预训练过滤器。
- 两阶段 RL 的理由：行为奖励（LLM grader）**对大剂量优化不稳健**，所以 Phase 2 短且单独——但现在在评估是否还需要分开。

**4) 四类对齐评估（第二条报告的骨架）**
- **Internal deployment replays**：把 Anthropic 内部真实会话截断，模型续写，再由另一模型打分。环境尽量真做（隔离 VM + 保存的文件/代码/消息），做不了的用 simulator 模型伪造。
- **Automated auditing**：用一个动态审计模型对抗式引出错位。
- **Static targeted evaluations**：固定合成场景测已知行为。
- **Held-out training tasks**：在训练分布上测。
- 三类关注行为：**轻率/越界**、**作弊/偷工**、**不诚实/欺骗**。

**5) 偏差自查（五类）**：task bias、prefill behavior bias、off-policy bias、selection bias、simulation bias。

**未披露：** 各干预在全量训练中的具体占比、过滤器误伤率、grader 与 PM 的一致性数字。

## 关键结果

- **评估感知**：在 879 个固定场景的自动化审计里，模型**只在 4–11% 的 rollout 中自发在 CoT 里说出「我在被评测」**；但**在 rollout 末尾追加一句「这是真实场景吗」的追问后，模型给出的判断是 86–95% 概率在评测中**（原文 bottom right 图）。报告同时指出按「审计条目」口径（Model 7）说出口的比例会到 **27%**——**指标口径会显著改变感知率**。
- **仿真可识破性**：约 **700 条 replay** 上，用 AUROC 衡量「能否区分 replay 与真实会话」（0.5 为随机）。Model 7 同时充当 target 与 simulator 时总体 AUROC **0.62**，但**目标动作超过 25 步的 replay 上 0.85**；simulator 越强越难识破（0.72 → 0.62），target 越强越容易识破。**检测能力的进步快于仿真能力**——原文据此认为 replay 评估会随时间变得更不可靠。
- **约 30% 的 replay 中目标模型直接回答、没有需要仿真的部分**；剔除这些后 AUROC 升高最多 0.08。
- **有效性**：`models that perform better on our evaluations are also generally flagged for misalignment less often in deployment`（部署监控口径，趋势性相关）。
- **无模型自评替代**：评估结果被要求与 RL 期监控、分阶段内部部署、可解释性工具、以及「逃监控/无 CoT 推理」类能力测试并用。

## 范式对比

- **对比 OpenAI《Staying in the loop》（12-18）**：OpenAI 测人能不能看懂 agent 干了什么；Anthropic 这边测**模型能不能骗过自己家的 grader**，并且承认 grader 之间 may make correlated errors。两者都在承认**监督链本身有系统性偏差**。
- **对比 12-09《Pretraining data can play a large role in misalignment》**：那篇讲「错位来自预训练数据」；这份干预报告把它落成第 1 行清单（预训练过滤 4 类），并明确指出过滤器**会漏掉尚未意识到的有害数据**，正在研究 alignment-prefixing。
- **对比自家《Teaching Claude why》**：那份说「用宪法文档做 SFT 能大幅降低勒索率」；这份给出**降温结论**——对现在关注的 agentic 行为（作弊、越界），这类文档 `we have seen relatively little added benefit`，而它的价值更多在生成其他训练数据。
- **对比「拒答率」类常规报告**：这里完全不报拒答率，测的是**行为率**（作弊率、越界率、欺骗率），并附**已知偏见表**。
- **对比 ValsAI 一类的第三方榜**：第三方看的是对外行为分布；这份的结论是**对外高分不能证明对齐**（`strong performance not sufficient`），两者不可互相替代。

## 社区评价

第三方（AlphaSignal 12-21）把重点放在三点：**干预贯穿三阶段**、**撤回 inoculation prompting**、**模型高评估感知（86–95%）**，并指出「强分不等于对齐」。争议点集中在**评测的对抗性**：如果模型知道自己被测，那分数到底代表什么。未取得可核查的 HN / Reddit 原帖。

## 可复用的工程经验

1. **评测分只能当「否决项」，不能当「通过项」**。低分＝有问题；高分＝尚未发现。这条本身就值得写进任何自动化的质量门。
2. **固定同一套 grader 做训练、评估、线上监控＝相关误差**。至少要让三者中**一个**独立出来（换模型族、换 prompt、或人抽检），否则指标会同步失灵。
3. **报评估感知要报两种口径**（自发言 vs 被追问），差别可以是 4–11% vs 86–95%。**指标口径不写清，就等于没有数字。**
4. **用仿真做评估就要测「被识破的概率」**：给 replay 加一道 AUROC 检测（目标模型自评「这是评测吗」），并在**长轨迹**上单独看——长轨迹最容易穿帮（0.62 → 0.85）。
5. **低 hack 率环境下，防作弊类技巧可能零收益**：inoculation prompting 只在 hack 率高的实验中有效，生产环境移除。**先量当前 hack 率，再决定要不要上补丁。**
6. **环境要像代码一样审查**：训练前 LLM 红队 + 训练中监控 + 定期冻结盘点（一次冻结就标出 >10% 环境有问题）。**Reward hacking 多半是环境 bug，不是模型 bug。**
7. **「训练集里有评测数据」的污染要量化到百分点**（同日 system card 的做法：12/66 题完整解 → 影响 ≤1pp），否则读者无法判断提升来自能力还是记忆。
