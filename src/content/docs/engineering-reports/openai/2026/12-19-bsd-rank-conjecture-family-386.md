---
title: "BSD rank 猜想（family 386）— 896 页稿件 + Lean 形式化，MIT 的 Sutherland 用 48 项 comparator 挑战在 3 小时内跑出机器判定：从「机器验过」到「数学界认了」之间还有两级"
date: 2026-12-19
source: "https://github.com/openai/math/blob/main/history.md"
---

# On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over ℚ（openai/math 第 386 族）

**发布日期：** 2026-12-19（稿件日期与 history 条目）；PR 于 2026-12-20 02:19 CET 合并
**来源：** 变更记录 https://github.com/openai/math/blob/main/history.md ｜ 仓库 https://github.com/openai/math ｜ 稿件 https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf ｜ 第三方核查 https://opentools.ai/news/openai-birch-swinnerton-dyer-rank-conjecture-proof-lean-mit-check-what-is-verified
**工程范式：** 与 12-04（Poincaré 反例）、12-14（Beal，family 385）同一套流水线：**模型产出稿件 → 按 family 归档 → Lean 形式化按族追补 → 外部第三方用 comparator 挑战独立跑判定**。这一族的新东西是**外部验证者出现了**：MIT 的 Andrew Sutherland 出了一页 Lean 导出，48 项检查全过。

## 设计哲学

**核心约束：** 一份没有人类作者的 896 页证明，**没人读得动，也没人背得起责任**。仓库 README 的处理方式一如既往：把稿件定义为"原始研究数据"，"在 credit、优先权和同时工作上完全交由数学界裁断"。

而这一族真正的进步在**验证侧的分层**：

| 层级 | 由谁做 | 结论 |
|------|--------|------|
| 机器检查 | Lean kernel + 外部 comparator（Sutherland） | 通过（48/48） |
| 断言是否就是数学家说的那个猜想 | 数学界 | 待议 |
| 稿件是否经得起评审 | 数学界（Clay 要求发表 + 两年审查） | 未开始 |

**放弃的东西：**

- **放弃「全称」**：rank 版本**只证 rank 等式**，history 原文写明"over ℚ leaves the leading coefficient undetermined in general"；完整公式只在低 Selmer corank 0/1 的旧稿里有。
- **放弃「一次做全」**：同一族里把 Tate–Shafarevich 有限性、椭圆曲线及对称幂的 Riemann 假设、正特征 Tate 猜想并列成四篇——**主结果靠伴随论证支撑**，这是 family 制而非论文制的直接后果。
- **放弃「发布前先人审」**：未形式化的部分"可能有错，会尽快修"。

## 关键架构决策（发布物结构）

**1) 四篇一族的依赖结构**
- 主稿：On the BSD Conjecture for elliptic curves over ℚ（rank 等式，README 称两条不等式分别证明，用到对称幂与 Tate–Shafarevich 的伴随论文）
- Finiteness of Tate–Shafarevich groups of abelian varieties over number fields
- The Riemann hypothesis for elliptic curves over ℚ and their symmetric powers
- The Tate conjecture for divisors in positive characteristic（全局函数域上的完整 BSD 由它推出）

**2) Lean 覆盖范围写在独立文档里（scope 386）**
- 覆盖：rank = 中心零点阶；number field 上任意 abelian variety 的 Tate–Shafarevich 有限；每个素数 p 的 p-primary Selmer corank = Mordell–Weil rank；作为 rank 论证的一部分顺带给出椭圆曲线 RH（每个零点实部为 1）；全局函数域上所有 abelian variety 的完整 BSD 公式。
- **不覆盖**：第三篇向更高对称幂的推广、第四篇向任意维光滑射影簇的推广。
- 形式化定理名：`WeierstrassCurve.Affine.Rat.weakBSD`（Lean v4.34.1，commit `25d68c07`）。

**3) 外部 comparator 挑战（可复用的验证接口）**
- Sutherland 把 scope 386 的结果拆成 **5 个 comparator 挑战**，另加从 BSD 证明里抽出的第 6 个（椭圆曲线 RH），**每个挑战 8 项检查，共 48 项**；在**互相隔离的机器**上跑，全部通过。
- 报告 axioms 只有 `propext`、`Classical.choice`、`Quot.sound`（未出现 `sorryAx`）。
- 规模揭示：BSD 与椭圆 RH 两个挑战的 solution 模块 **import 14,694 个仓库模块、2,088,968 行**（Mathlib 之外）。

**4) 时序就是验证速度**
PR #10 于 02:19 CET 合并，Sutherland 05:24 CET 记下最终判定——**从合并到第三方机器验收约 3 小时**。

## 关键结果

- 主稿规模：约 **896 页**（原稿 README 日期 2026-12-19）；家族另有 3 篇伴随论文。第三方统计该批 4 篇合计约 2,500+ 页。**页数来自第三方转述，仓库未给汇总数字。**
- 仓库级统计（2027-01-01 抓取 README）：**821 篇稿件 / 386 个 family**，**约 42% 主线结果已形式化**（十月口径为 300/719）。
- 产出过程（README 原文）：绝大部分结果用同一套流程、同一个**未发布内部模型**产出，**平均每个结果消耗 3 小时 ChatGPT Pro 思考算力**，期间模型被喂了约 **4,000 个问题**。
- 后续（history 12-25，family 387）：**强 BSD**——"for every abelian variety over a number field, the leading coefficient of its L-function at 1 is exactly the value predicted by BSD；order of vanishing equals the Mordell–Weil rank"，同批 8 篇，含 Synthetic arithmetic cohomology I–IV、Artin holomorphy 等。同时对 12-19 的有限性论文做了**一句话更正**（Proposition 18.3，p.479 的生成元计数，定理陈述不变）。

## 范式对比

**vs Anthropic 的密码学路线**：Anthropic 11-30 的四篇 lattice 论文同样交 Lean 4 形式化，但走的是**论文 + 博客**形态并明确说"渐近结果、对 ML-KEM/ML-DSA 参数不实际"；OpenAI 走的是**仓库即交付**、没有 blog、不做边界声明（边界写在 history 和 scope 文档里）。两家对"可信度"的赌注相同（Lean），对"交付面"的选择相反。

**vs DeepMind Cogentic（12-03 Cohen–Lenstra）**：DeepMind 是**人领衔**（Carlo Pagano 掌方向、Aletheia2 起草），论文挂在自己的 Cogentic README 上；OpenAI 全篇无人类作者，靠外部 comparator 兜底。**组织形态差异决定了验证形态差异**：有人负责 → 走数学惯例；无人负责 → 必须把可检查性做成制品。

**vs 自家上一族（12-14，Beal/family 385）**：流水线没变（commit 由 Codex 分支送 PR），新变量是**第 386 族有明确 scope 文档 + 外部 comparator 挑战**，把"形式化覆盖了什么、没覆盖什么"写成了可执行对象。

## 社区评价

- 出现独立第三方导出仓库（`cadamcat/birch-swinnerton-dyer-lean4` 与 `...-exposition`）：把 OpenAI 的 `weakBSD` 定理**桥接到 MathDB 冻结的命题 315850**，并做了声明比对——两处差异值得抄：(1) MathDB 问的是"每个亚纯延拓"，OpenAI 给的是一个延拓，桥接论证用复分析同一性补上；(2) MathDB 用 `AddCommGroup.freeRank`、OpenAI 用 `Module.finrank ℤ E(ℚ)`，有限生成条件对齐后等价。另有人记录：OpenAI 的文件依赖 `lakefile` 里的两个 `backward.*` 选项与自定义 syntax/tactics（61 个文件）、`opaque`（20 个文件）——**下游 checker 不能只吃 `lean-toolchain` + `lake-manifest.json`**。
- 质疑集中在同一处：**Lean 过了等于命题被证明了，但不等于命题就是数学家心中的那个 BSD**，也不等于 896 页稿件经得起审读。Clay 方面**未作评论**，且要求发表 + 至少两年审查。
- 也有社区指出仓库累计规模本身已超出数学界的阅读能力（821 篇），"验证"在事实上已经被外包给机器检查与少数愿意跑的数学家。

## 可复用的工程经验

1. **无人类作者的长文档必须配「可执行的范围声明」**：scope 文档明确列出「已覆盖 / 未覆盖」，比在论文里写一段 disclaimer 有效得多——外部验证者能直接照它切挑战。
2. **给外部验证者设计一套「挑战 + 检查」的接口**（这里是 5+1 个 comparator 挑战、每个 8 项、换机器重复跑），比"欢迎来验证"这种口号更能换来真验收。**独立性靠隔离机器，而不是靠声明。**
3. **断言与证明分层记账**：机器验"形式命题"，人能判"这个命题是不是那个猜想"，期刊判"稿件是否成立"。三层任何一层没过，都不该对外说"证完了"。
4. **形式化的成本极大，要按族记账**：单族 14,694 个模块、208 万行依赖；`~42%` 这种"已形式化比例"是唯一能持续汇报的水位指标，务必写成公开字段。
5. **下游可复现性问题要提前堵**：自定义 syntax/tactics、`opaque`、依赖 `lakefile` 选项，都会让只用 toolchain+manifest 的 checker 失败——发布形式化时**同时给出 comparator 的构建方式**。
6. **纠正要留痕、要局部化**：一次证明修复被写成"一句话更正 + 指向 README 的 correction 段落"，定理陈述不变，旧版本保留可访问——这是"流式发布论文"能维持下的最低纪律。
7. **别把「顺带证出来的东西」混进主标题**：这一族里椭圆曲线 RH、Tate–Shafarevich 有限性都是伴随结果，但它们各自有独立稿件——分开记账才能让别人判定可信度。
