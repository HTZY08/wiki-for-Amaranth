---
title: DeepMind Cogentic 证明 Cohen–Lenstra 5-torsion — 把研究过程拆成"prover 群体 + 对抗验证 + 已验证账本"
date: 2026-12-03
source: "https://github.com/google-deepmind/superhuman/tree/main/cohen_lenstra"
---

# Cogentic 与 Cohen–Lenstra 5-torsion 证明

**发布日期：** 稿件日期 2026-12-03（上传 GitHub `google-deepmind/superhuman` 的时间为 2026-12-02，191 页主论文 + 70 页配套论文）
**来源：** 目录 https://github.com/google-deepmind/superhuman/tree/main/cohen_lenstra ｜ 主论文 https://github.com/google-deepmind/superhuman/blob/main/cohen_lenstra/average_5_torsion.pdf ｜ harness 论文 arXiv:2609.40324（Cogentic: Multi-Agent Orchestration for Automated Proof Discovery，2026-09-30）
**工程范式：** 不指望一次采样撞出完整证明，而是把"猜想探索"拆成可并行的搜索过程：编排器把一批独立 prover 派到不同证明方向，专门的验证组件做对抗审查，只有通过审查的中间结论才进入**持久化已验证账本**，下一轮只在这个账本上继续。人类的位置从"证明者"后撤到"方向盘 + 消化者"。

## 设计哲学

Cogentic 论文的动机句写得非常具体：前沿模型单次就能给出不错的数学想法，但开放问题需要的不是好想法，而是"探索多个互相竞争的猜想、越过细小的技术障碍、在长时程里保留中间进展"。单次生成在这三件事上都不成立。

于是 harness 的设计目标不是"更强的推理"，而是**不让进展丢失**。三条对应关系：

- 竞争猜想 → 编排器分配一个 prover 群体（population），每个 prover 走不同方向，不收敛到单一思路。
- 技术障碍 → 多轮迭代的 prove-verify 循环，卡住的那一步作为下一轮的输入。
- 中间进展 → "持久化已验证账本"（persistent verified ledger），只收已确认的中间结果，后续轮次在其上构建。

配套的验证不是自检，而是**多个专门组件的对抗式验证**（adversarial verification）。这一点决定了账本的可信度：进账本的东西不是"模型觉得对"，而是"专门找茬的组件没找出来"。

这套 harness 的早期验证跑在 Gemini 3.1 Pro 或早期 Gemini 4 Argon 上，在在线学习、拍卖理论、机制设计上出过结果，每条都由领域专家独立核验。Cohen–Lenstra 这一批用的是**内部版 Gemini 4**。

**放弃的东西：**

- **放弃了"端到端一次成型"**。191 页的证明被切成多次突破（论文 §1.5 自述至少四段），每段都是一次独立的胜负判断。
- **放弃了人类逐步跟读**。作者明确写：直到第三次突破之后，"我才理解了足够多的证明"，才能把 agent 的策略重新表述为"用 Z^N 的指数 ℓ 子格参数化 ℓ-torsion 元素"。人类的理解发生在中途，不在开头。
- **放弃了"证明代码同批发布"**。Lean 4 形式化已完成，但 README 写"代码稍后加入此处"，截至 2026-12-06 尚未公开。

## 关键架构决策

**分工：Cogentic 造证明，Aletheia2 做消化与改写。** README 与论文脚注写得很细：初始突破与后续推进都由 Cogentic 完成，由数学家 Carlo Pagano（DeepMind + Concordia University）掌舵；Pagano 借助 Aletheia2（Aletheia 的后继，Aletheia 见 arXiv:2602.10177）找到了 Cogentic 概念的一个可推广形式，用它把 harness 引到这批结果上；在消化 Cogentic 输出、扩展结果以及改写手稿的阶段，也使用了 Aletheia2。整个工作属于 Thang Luong 领导的 Discovery Strike。

这一分工值得单独记一笔：**两个 harness 承担不同职能**——一个负责"发现"，一个负责"理解与重写"。在人类研究者这里，这两件事通常由同一个人在不同时间做；拆开之后，人只保留判断。

**Cogentic 的建造者明确署名**：Yang Cai、Vineet Gupta、Yanchen Jiang、Christopher Liaw、Aranyak Mehta、Grigoris Velegkas、Di Wang（Google Research 与 Google DeepMind；Yang Cai 另属 Yale）。harness 本身是独立论文，不是内部黑箱。

**推进过程被完整记账（论文 §1.5），这是最可复用的一段：**

1. 第一突破：Cogentic 证明平均 5-torsion 至多 $O(\log(X)^C)$。
2. 第二次迭代：收紧到 $O(1)$。
3. 人（Pagano）提出要渐近式；agent 证明平均值严格大于 1。
4. 第三次突破：用遍历论收尾，得到渐近。
5. 人在此时才理解全貌，把策略重述为"用指数 ℓ 子格参数化 ℓ-torsion"，然后反过来给 agent 派新任务：重证 Davenport–Heilbronn、用这套一般方法探索更多平均值。
6. Cogentic 重证了 Davenport–Heilbronn，并建立了 3-torsion 二阶矩有界。
7. 7-torsion 的界由 Aletheia2 获得（论文正文给出 $O(X^{6379/5000})$）。
8. 拿到最终稿后，用 Cogentic 的 Lean harness 做形式化。

这条链里最重要的一步是第 5 步：**人类的价值不在产出证明步骤，而在"把已产出的东西重述成一个可推广的接口"，再用这个接口反向驱动 agent。** 这是 steering 的具体含义，不是抽象的"人类监督"。

**形式化的定位：验证层的最后一环。** README 写：两篇论文主定理的 Lean 4 形式化"完全由 Cogentic harness 获得"，且"verified with no custom axioms beyond Lean 4's standard axioms"。但同一段也写"代码稍后加入此处"。这意味着目前可核对的是：两篇 191/70 页的手稿、harness 论文、以及一句关于公理的声明；不可核对的是公理声明本身。

**结果的分级用语。** 论文 §1.5 开头把这次结果归为"type [A]"——这是 Aletheia 论文提出的分类法。保留这类分级，比笼统说"AI 证明了定理"更准确：它区分了自主程度。

## 关键结果

**主论文（191 页）：** 虚二次域类群中 5-torsion 子群的平均阶等于 2，与 Cohen 与 Lenstra 1984 年的启发式预测一致。

**配套论文（70 页）：** 二次域类群中 3-torsion 的二阶矩有界；特别地，正比例（positive proportion）的实二次域与虚二次域其类数被 3 整除。

**方法侧：** 论文 §2 起构建"关系格"（relation lattice）参数化——对任意奇素数 ℓ，用 $Z^N$ 的指数 ℓ 子格参数化虚二次序的 Picard 群中的 ℓ-torsion，配合 Bhargava 立方、Plücker 坐标与一个关系簇（relation variety）做计数。沿途给出 Davenport–Heilbronn 的一个新证明。

**范围必须说清：** 这**不是**证明了 Cohen–Lenstra 猜想。猜想是关于类群分布的一族启发式（覆盖所有奇素数）；这次证明的是其中一条预测——虚二次域 5-torsion 的平均值恰为 2。多篇二手报道把标题写成"证明了 Cohen–Lenstra 猜想"，是误读。

**核验状态（截至 2026-12-06）：** 两篇稿件未经同行评审；Lean 代码未公开；"无自定义公理"目前只是声明。

## 范式对比

- **对比 OpenAI 的数学仓库（12-04）**：OpenAI 走吞吐——固定流水线、3 小时/条、736 篇批量落盘，定位"原始研究数据"，42% 主结果已形式化并公开检查入口。DeepMind 走纵深——一个问题、191 页、多轮突破、人类掌舵，Lean 已完成但不公开。一个用覆盖率换信任，一个用可读的单一故事换信任。
- **对比 Anthropic 的格密码形式化（11-30）**：Anthropic 把验证链完整披露（构建脚本、公理打印、双内核、偏离清单）；DeepMind 把研究过程完整披露（每一次突破、谁在哪一步介入），验证物尚未落地。两边的透明度取向不同：一个透明在"怎么验"，一个透明在"怎么找"。
- **对比 Aletheia（2026-02，arXiv:2602.10177）**：Aletheia 是"generate-verify-revise"的单 agent 循环；Cogentic 是群体 + 账本 + 对抗验证。前者解决"单点推理深度"，后者解决"长时程不丢进展"。Aletheia2 在这批工作里回退成辅助工具（消化与改写），说明分工已经稳定下来。
- **对比 AlphaProof / AlphaGeometry 系**：那些是"在形式系统内搜索"（Lean/几何引擎是搜索空间的一部分）；Cogentic 是"在自然语言数学里探索，最后再形式化"。前者上限受形式化覆盖面限制，后者上限受验证带宽限制。

## 社区评价

写作时未见 HN 高热独立讨论帖，讨论主要集中在数学社区与二手报道。可以确认的公众反应有两类：一是标题层面的误读（"证明了几十年前的猜想"），二是对"半自主"这一措辞的追问——论文 §1.5 自己给出的分级（type [A]）与"human–AI collaboration"小节，实际上是在回应这类追问。业界更关注的是组织结构层面的事实：**一个数学家 + 两个 harness，在两个月量级内推进到一个 1984 年提出的预测的完整证明**，这件事对"研究团队该长什么样"的冲击，大于对算术统计这个分支本身的冲击。

## 可复用的工程经验

1. **长时程任务的第一需求是"不丢中间结果"。** Cogentic 的核心不是更强的模型，是 persistent verified ledger。任何跨多轮、跨多 agent 的复杂任务（重构、迁移、漏洞挖掘）都该有等价的账本：只收已通过独立验证的中间结论，后续轮次只在其上构建。
2. **并行要按"证明方向"分，不按"任务分片"分。** 把一个问题切成 N 份并行，得到的是 N 份互不相干的半成品；派 N 个 prover 走不同方向，得到的是可以互相否决的竞争假设。前者是吞吐，后者是搜索。
3. **验证器要专门化且对抗化。** 不进账本的默认状态，比"默认进账本、事后抽查"安全一个数量级。
4. **人类的位置要重新定义成"重述接口"。** 这批工作里人最关键的一次介入，是把 agent 的成果改写成"指数 ℓ 子格参数化"这一可推广形式——有了接口，才能给 agent 派下一批任务。做 Agent 系统时同理：人的产出不是具体步骤，是可复用的抽象。
5. **分离"发现"与"理解"两个 harness。** 一个负责广搜，一个负责消化与重写。混在一个循环里，长时程任务会出现"越走越窄"。
6. **保留自主性分级。** 用 type [A] 这类标签标注每一步的自主程度，比事后笼统表述"AI 参与"有用得多。
7. **验证物与结论分开记账。** Lean 未公开时，明确写"代码稍后加入"，并在引用时当作未验证处理——这条纪律比任何"已验证"的口号都值钱。
