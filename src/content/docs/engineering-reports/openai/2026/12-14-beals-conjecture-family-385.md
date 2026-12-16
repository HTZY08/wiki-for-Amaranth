---
title: "Beal 猜想与算术张量几何 — 仓库按「每两三天一批」的节奏长到 752 篇，更新由 Codex 开 PR 送进来"
date: 2026-12-14
source: "https://github.com/openai/math/blob/main/history.md"
---

# Beal's conjecture and powerful progressions：openai/math 第 385 族（2026-12-14 批次）

**发布日期：** 2026-12-14（稿件日期与目录名；同批 4 篇）
**来源：** 变更记录 https://github.com/openai/math/blob/main/history.md ｜ 仓库 https://github.com/openai/math ｜ 稿件 https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf
**工程范式：** 模型产出的数学稿件被当成**持续交付的数据集**，而不是一篇篇论文：每两三天一个批次、每批进 PR 由 `openai/codex/update-<日期>` 分支提交、版本历史保留、Lean 形式化按族追补。12 月 14 日这批（第 385 族，4 篇）是把 Beal 猜想和 Erdős–Mollin–Walsh 猜想纳入这个流水线。

## 设计哲学

延续 10 月 6 日首发的设定：内部**未命名模型**在约 4,000 个开放研究问题上产出的稿件，按「族（family）」组织，以 **原始研究数据** 的身份公开——README 原话：「最好被理解为一种原始研究数据，而不是打磨过的学术论文」，用词上把「credit、优先权、同时工作」完全交给数学界。

但这一批值得单独看的是**节奏**。仓库的提交历史显示：

| 日期 | 批次 |
|---|---|
| 2026-10-06 | 仓库建立（首发） |
| 2026-11-23/24 | 「VP != VNP」稿件 + Lean；11-24 一批（矩阵乘法指数 9/4、整数乘法、有限傅里叶变换） |
| 2026-12-04 | 6 篇（四维光滑 Poincaré 反例） |
| 2026-12-12 | 12 篇（第 382 族 Transcendence） |
| 2026-12-14 | 4 篇（第 385 族，Beal 猜想） |

二月内有 5 个批次。提交信息是 `Add December 14 mathematics manuscripts and Lean formalizations`，合并自 PR #9，分支名 `openai/codex/update-12-14`——**更新这条流水线本身是 agent 在跑的**。

**放弃了什么：**

- 放弃「一篇一论证」的论文体。同一发现被拆成主结果 + 伴随论证 + 推论 + 替代证明，装进同一个 family。
- 放弃「等验证完再发」。仓库自陈：结果处于不同验证阶段，未形式化的结果可能有错，会尽快修。
- 放弃「所有结论都由人审」——用 Lean 形式化当作可机器检查的部分兜底，README 写当前**约 42% 的主线结果已形式化**。

## 关键架构决策

**1. family 是组织单位，不是论文。** 一个 family 可以包含一个主结果、伴随论证、推论或替代证明；每个 family 按数学分支分类。

**2. 形式化的状态是公开字段，不是宣传。** `lean/` 库 + `formalization.yaml` 目录列出可用的形式化证明、对应稿件、验证配置；另附 Comparator 的使用说明。README 直接标出「~42% 主线结果已形式化」。

**3. 版本历史不可覆盖。** 更正与修订以新版本记录，旧版本仍可访问；每篇稿件有一个 BibTeX 块作为引用入口。撤回的稿件的 README 要解释缺口并指向被撤稿件。

**4. 推理摘要只放 10 个案。** 对 10 个 family（007 乘法函数的二点相关、017 π 的无理性指数、087 Mahler 猜想、102 半正定阈值处的 NP-hardness、159 算术级数的拟多项式界、197 特征 2 下的 Kaplansky 直接有限性猜想、221 稀释自旋玻璃的 Mézard–Parisi 公式、271 量子 Heisenberg 铁磁体的自发磁化、287 自由群因子的同构、362 三维相对论 Vlasov–Maxwell 系统）给出**删节过的推理摘要**——抽查入口，不是全量。

**5. 生产流程被写明。** 平均每个结果约 **3 小时 ChatGPT Pro 级别的思考算力**，整个过程喂了约 **4,000 个问题**；例外项另行标注（黎曼 ζ 函数无零点区域、CM 阿贝尔簇的 Hodge 猜想），其中 `Re(s) > 11/12` 那篇为可读性做过人工编辑。

**6. 「家族合并」是一道过滤器。** 原文说「把输出聚成结果族和稿件、并要求达到适当的显著性水平，才得到上面这个目录」——即不是所有产出都进库。

## 关键结果（12-14 批次，第 385 族）

原文变更记录摘述：这四篇把**算术张量几何**（arithmetic tensor geometry）继续往前推，研究完全幂之和与 powerful integers 之间的间隔。声称：

- 证明 **Beal 猜想**，据此给出 Fermat 大定理的一个新证明；
- 解决关于三个连续 powerful integers 的 **Erdős–Mollin–Walsh 猜想**；
- 应用包括正的 **Nagell–Ljunggren 方程**与有理数上的带符号 **Catalan 方程**。

四篇题目：

1. *Beal's conjecture and primes of order three*
2. *The Erdős–Mollin–Walsh conjecture and gaps in powerful progressions*
3. *Simultaneous adelic comparison and arithmetic tensor geometry*
4. *Absolute spectral height inequalities on the projective line*

**仓库当前总量**（2026-12-16 读取 README）：**752 篇稿件 / 380 个 family**，主线结果约 42% 已形式化；GitHub 上约 **19,096 star、2,106 fork**，Apache-2.0。（12-04 那批时的快照是 736/376——两批合计 +16 篇 / +4 族。）

**未披露：** 该内部模型的名称、参数、训练方式，以及每跳的 Lean 形式化是否由模型自动生成（提交信息只写「and Lean formalizations」，未说明参与方）。

## 范式对比

- **对 arXiv 的论文提交模式**：arXiv 是单篇上传、作者署名、以人为单位累积声誉；openai/math 是**族 + 批次 + 版本历史 + 形式化状态字段**，把「发现」降级为数据记录。代价是没人对正确性负责到底，收益是可以按批次审计与复核。
- **对 DeepMind 的 Formal Papers / PaperLib 与 Cogentic 那条线**（见同目录 deepmind 两篇）：DeepMind 把 Lean 放在中心，把「哪里可能错」做成可枚举对象、并组织 prover 群体与对抗验证；OpenAI 这条线的中心是**批量与人力省**，用 ~42% 的形式化覆盖率换规模。前者是验证优先，后者是产量优先。
- **对 11-24 那批（矩阵乘法指数 9/4）**：那条的范式是「把开放问题改造成评测集，用 Lean 当唯一闸门」，比较克制；12-14 这批的叙事更激进——Beal 猜想直接给出 FLT 的新证明，这类宣称必须等社区复核，仓库自己的说法也只是「原始数据」。
- **对 Anthropic 的「对齐前移 / 可监控性」路线**：一边在处理「模型能不能做」，一边在处理「模型做了我们能不能验」。openai/math 选的是把验证外包给数学界 + Lean 双轨。

## 社区评价

- 12-05 那条 HN 提交（「OpenAI math papers: exotic four-spheres, smooth Poincaré conjecture false」）**98 分、1 评论**，热度来自数学结论本身而不是工程形式。
- 更长期的社区反应集中在**验证**这条线上：
  - Terry Tao 在 10 月 24 日发起 `oai-math-revised` 社区修订仓（HN 53 分、43 评论），把「由人去改 OpenAI 的写法」做成了协作项目——这恰好说明「原始数据 + 不署名」的模式把审稿成本整体推给了社区。
  - 《Scientific American》等有关于「这些证明是否构成 research misconduct」的争议报道（HN 32 分、12 评论；更早一篇 35 分、16 评论）。争议点在于**未充分验证就宣称解决开放问题**的发布伦理，而不是技术内容。
- 12-14 这批在 HN 上没有对应提交（本文写作日检索时未发现），说明「再进一批」已经不再构成新闻——这本身是这批流水线变成常态的指标。

## 可复用的工程经验

1. **把产出做成「族」而不是「件」。** 主结果 + 伴随论证 + 推论 + 替代证明放一起，读者不需要自己拼上下文；这是让机器产出具备可读性的最低组织成本。
2. **用「形式化覆盖率」当一个可公开的进度指标。** ~42% 这种数字比「我们都很仔细」有用：它同时告诉读者哪部分可机器检查、哪部分只是声称。
3. **版本历史不可覆盖。** 修错以新版本进，旧版本保留且可访问；撤回要写解释并指向被撤稿件。这是一条可以直接照抄的数据治理规则。
4. **批次节奏应由 agent 承担，人只做闸门。** 提交来自 `openai/codex/update-12-14` 分支、由 PR 合并——更新流水线本身是自动的，人保留合并权。
5. **把「显著性过滤」写进流程。** 聚合 + 显著性门槛后才进目录，等于承认「产出量大不代表都值得看」。
6. **只放少量推理摘要，并明说「删节」。** 10 个 family 的抽查入口，比全量倾倒更像可审计设计。
7. **生产参数公开到「算力当量」级别。** 「每个结果约 3 小时 ChatGPT Pro 思考算力、共约 4,000 题」是可比较的公开口径；不披露模型名与训练方式时，这个口径是读者判读「这算多大成就」的唯一锚。
