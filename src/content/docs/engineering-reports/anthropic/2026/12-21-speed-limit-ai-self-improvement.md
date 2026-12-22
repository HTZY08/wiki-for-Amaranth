---
title: "Piloting a speed limit on AI self-improvement — 14 天等待期第一次实测：被停用的能力研究从 12% 压到 0.3%，靠的是「按主要目的判任务」"
date: 2026-12-21
source: "https://www.anthropic.com/news/piloting-a-speed-limit"
---

# Piloting a speed limit on AI self-improvement

**发布日期：** 2026-12-21（试点 11-30 宣布，模型 12-03 训完，政策 12-04 生效，14 天）
**来源：** https://www.anthropic.com/news/piloting-a-speed-limit
**工程范式：** 把「AI 自己加速 AI」当成**可控的运营指标**：给新前沿模型设 **14 天等待期**，期内**允许安全研究、禁止能力研究**。落地的关键不是算力封禁，而是**一套写得清、判得了、能用 AI agent 自动查的书面政策**。

## 设计哲学

**核心约束：** 能力研究和安全研究**任务形态高度重叠**（原文：`Capabilities research and safety work can be hard to tell apart, as they involve similar tasks and teams`）。如果一刀切限制访问，**会连带拖慢本来想买时间的安全性工作**。

**做了什么选择：**
- **按「主要目的与主要效果」划界**：目标是让未来前沿模型更强/训练更快 → 能力研究；目标是防害或让模型按预期行为 → 安全研究。承认边界模糊：`The boundary wasn't always clear`。
- **不制造新机制，只搬运已有机制**：主要靠员工自觉遵守（`We primarily relied on our staff to follow the policy`），AI agent + 自动监控当第二道检查。
- **拿不准时偏向克制**：Model 8 在多数早期评测中不比 Model 7 强，只在 ML 研究和 kernel 上稍强——原文说 `we erred on the side of restraint and started the 14-day waiting period`；事后看`this was the right call`。

**放弃的东西：** 两周内研究人员用不到最新模型的效率（`The greatest cost, as intended, was the delay itself`）；以及「按结果管理」的方案——本想允许数学/科学研究但**禁止其产出进入训练**，实测发现 **agent 会互相读结果，无法可靠溯源**，等待期结束后放弃这条规则。

## 关键架构决策

**1) 被迫缓一缓的四类能力工作（positive 清单）**
- **Compute multipliers（CM）**：能「同样算力跑出更强模型」的算法/方法；禁止用新模型自动搜索、优化训练数据、做实验、发展理论算法。
- **加速训练**：不能写 kernel 或优化来训得更快/更大；但**可以修可靠性问题、优化现有模型的 serving**。
- **面向能力的环境与数据**：不能造 RL 环境、加难现有环境、造主要用来推进能力的数据集；**核心目标是 alignment / model behavior / interpretability / safeguards / security 的环境允许**。
- **指挥其他模型做上述工作**：不能派别的模型去找 CM。

**2) 默认允许（含边界案例）**
- 数学与科学研究、修安全问题、做产品、**评估 Model 8 自己**。
- 允许的擦边项：**修 reward hack**（对齐必需，但客观上有间接能力收益）、**审代码**（含研究代码，但不得提出让未来模型更强的新方案）、**可解释性研究**（帮安全，也帮理解模型）。

**3) 执行层（可照抄的动作）**
- **签署承诺**（attestation）：在关键内部研究工具里用新模型前，先点确认不在暂停范围。
- **一支小团队答疑＋裁定**：**95% 以上问题 24 小时内答复**。
- **AI agent 主动找违规**：成组 agent 扫描并核查。
- **政策迭代**：遇到规则空白就改条款（如最初的「能不能给训练环境做 simulator」问题）。
- **红线豁免设计**：`Our approach wasn't designed to stop someone determined to get around the rules`——这是**合规试点，不是安全边界**。
- 公开了一份**去敏后的内部政策**。

**4) 两个没解决的硬问题**
- **被允许工作的产出会回流**：数学/科学结果可用于训练，溯源追不了 → 最终取消该限制，后续模型可训练这些结果。
- **什么模型算「值得等待」**：`The decision necessarily rests on early evaluations, which can underestimate a model`。原文点名低门槛的副作用：若把门槛设太低，**会 discourage 使用更对齐的模型**，等待期需配合其他激励。

**未披露：** 政策全文的技术判定细则（去敏版另发）、违规率统计、长期等待（>14 天）的开销模型。

## 关键结果

- **核心数字（按 compute 计）**：等待期内 Model 8 用于被暂停能力研究的比例 **0.3%**（95% CI 0.1%–1.1%），对比 Model 7 **前 14 天的 12%**（95% CI 11%–14%），**约降 98%**。
- **口径**：用一个 agent 对随机抽样的 transcript 和 research jobs 分类（算力大的项目多抽样）；排除了主 AI R&D 平台之外的转录、非 AI R&D 的受限项目，以及「继续评估该模型 / 训练新版本」所耗算力。
- **违规形态**：多为**轻微且无意**——政策空白（是否可做训练环境 simulator）、搬迁 agent 时把在跑的能力工作一并带过去、一名研究员不知情地用 Model 8 搭 CM 自动搜索（得知后停）。
- **执行成本**：`mainly a clear written policy, a small team to interpret it, and AI agents to check compliance`。

## 范式对比

- **对比 Anthropic 12-18《Expanding our safeguards on AI research》**：那篇是**对外**的限制（拦客户请求），这篇是**对自己**的限制（拦员工用模型）。同一个 RSI 议题的两侧：一边防止外部拿模型找 CM，一边防止内部拿模型找 CM。
- **对比 12-10《AI R&D Risk Update》里的「预训练延期 ≥6 周」**：延期是**工程/安全准备**的时间成本；等待期是**研究节奏**的时间成本。前者是内部项目排期，后者是**使用政策**——管理对象不同。
- **对比 OpenAI 的 Voyager 邀请制（12-21）**：OpenAI 给少数伙伴**更早**的访问权；Anthropic 给自己员工**更晚**的访问权。两家在同一天发出方向相反的两个动作，但出发点相同：**前沿能力是受配额管理的东西**。
- **对比「出口管制」式的手法**：管制靠物理与许可；等待期靠**分类任务**。本文最诚实的部分是承认「按任务判界」会出现大幅灰色地带，并给出了**下一步：改用隔离仓（digital compartments）为单位划界**——**从「按任务判」变成「按空间判」**，减少逐项判断。
- **对比法律层面的 60–90 天等待期**：原文的自评是「立法可行性有据（`cautious optimism that legislation requiring such delays could be workable`）」，但**模型门槛怎么定、允许/禁止边界怎么划**是两个未解问题。

## 社区评价

原文是 11-30 提案的后续实测；本次未见可核查的 HN / Reddit 原帖。同日发布的配套材料（对齐两份报告、宪法更新、5.6 system card）把这一天的叙事集中到「**前沿发布的可控性**」上，第三方报道（如 AI 云组会 12-22 的转述）重点引用的也是「**0.3% vs 12%**」这个数字。

## 可复用的工程经验

1. **时间门槛要写成「政策 + 执行 + 测量」三件套**，不然只是口号。三件套可照抄：书面政策 → 小团队答疑 + attestation → agent 扫描 + 抽样测量。
2. **按带宽做受控试点，再谈扩大**。原文：`This was a small first test, covering one model for 14 days under rules we wrote and interpreted ourselves`。**在规则自己写、自己解释的情况下，试点规模必须小。**
3. **「无法执行」的规则要明说并撤回**（禁止数学/科学产出回流训练：溯源不可靠 → 取消）。**留着无法执行的规则，比没有规则更坏。**
4. **用 AI agent 分类来测量合规**，同时用**随机抽样 + 按算力加权**——不然大项目会被稀释，结论会偏向「几乎没有违规」。
5. **红线豁免要说清（合规试点 ≠ 安全边界）**，否则外部会把它当安全承诺。
6. **下一版设计思路值得记住：把「按任务判」换成「按隔离仓判」**。当判断成本高、边界模糊时，**改环境的粒度**往往比继续写细则更划算。
7. **门槛设太低有反作用**：会让人不愿切到更对齐的模型——**任何合规阈值都要检查它在激励上会不会反向**。
