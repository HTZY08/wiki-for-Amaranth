---
title: "openai/math 12 月 31 日批次（family 388–391）— 一天内塞进 3D Navier–Stokes 爆破解、真空宇宙监督失效、牛顿引力算不了停机问题、以及 19,125 页的算术张量曲线；「一批就是一个 theory stack」"
date: 2026-12-31
source: "https://github.com/openai/math/blob/main/history.md"
---

# 2026-12-31 批次：四个 family（388 / 389 / 390 / 391）

**发布日期：** 2026-12-31（history 条目；稿件日期为 12-28 / 12-29 / 12-30）
**来源：** 变更记录 https://github.com/openai/math/blob/main/history.md ｜ 第 389 族阅读指南 https://github.com/openai/math/blob/main/preprints/The-arithmetic-tensor-curve-December-30-2026/guide/README.md ｜ 仓库 https://github.com/openai/math
**工程范式：** 批次粒度从"一批几篇论文"升级成**一批几条完整理论栈**：每族自带 I–V/VI 或 I–XXIX 的序列稿、一篇阅读指南、一篇标注"没有优先权主张"的注记。模型不是被用来"解一道题"，而是被用来**把一个方向铺成一条可顺着读的链**。

## 设计哲学

**核心约束：** 这些结果的**体量已经不是单篇论文形态**——第 389 族里最长的单篇 2,888 页（Paper XXVI），按 guide 表格里的页数逐条相加，**29 篇编号论文 + 10 篇字母伴随共 19,125 页**。这种体量下，可读性和可验证性都不能靠评审流程解决。

仓库的应对保留了前三批的做法，并在这个批次露出了新特征：

- **按"族"而不是按"结果"组织**：一族里可以同时放主链、伴生论证、推论、替代证明；编号带字母（VII.A / VII.B、XVI.A–D、XXVI.A）表示"主线分叉"。
- **给大型族单独配阅读指南**（第 389 族有 61 页级 guide：先讲"从有限域上曲线 + Frobenius 作用求 zeta 函数，到数域上找这样一套几何"的问题动机，再按依赖顺序排 39 篇）。
- **把「优先权 ↔ 结论」的边界明确写出来**：389 族末尾注记——"Proofs of some of the results have also been established elsewhere. We make no priority claim for those results. This series develops a common geometric approach to them using the arithmetic tensor curve." 也就是**卖的是统一路径，不是抢首发**。

**放弃的东西：**

- **放弃「一次交付一件」**：一天四族、共 21 篇稿件（388 族 5 篇、389 族 39 篇、390 族 6 篇、391 族 5 篇合计 55 篇 PDF）。
- **放弃「所有结果都形式化」**：本批次 history 条目（12-31）**没有出现新的 Lean formalization 记录**——这批是纯稿件；仓库 README 的公开水位仍是「约 42% 主线结果已形式化」。
- **放弃「摘要能读懂」**：history 里四段简介最短的一篇是 391 族（约 5 句），最长的是 389 族（一句话包掉 GRH + GRC + Langlands + Bloch–Kato）。

## 关键架构决策（本批四族分别做什么）

**第 388 族 — Robust blowup in unforced 3D Navier–Stokes（5 篇，稿件 12-28）**
- Paper IV 给出 **ℝ³ 上、每个正黏度下**都成立的稳定有限时间爆破构造，方法是接上前三篇（vorticity preparation、vortex layer 生成的调和场、黏性剪切流里的压力反馈）把级联维持到一个奇点。
- Paper V 构造无穷多个在重标度变量下"差一个转动就重复"的稳定轮廓。
- 工程含义：不追求"反例存在"，而是**稳定、可参数化、跨黏度可控**的爆破族——这是可被后续工作反复引用的形态。

**第 389 族 — The arithmetic tensor curve（29 篇 + 10 篇伴随，稿件 12-30）**
- 宣称结果：对 number field 上 GL_n 的 unitary cuspidal representations **证明大 Riemann 假设（GRH）与广义 Ramanujan 猜想（GRC）**；由这条曲线给出 **global Langlands group 及 GL_n 的互反与函子性**；应用包括强 Artin 猜想、光滑射影簇的 Hasse–Weil、Hodge–Tate 权重 0/1 的 Fontaine–Mazur、以及关于消失阶的 Bloch–Kato 猜想。
- 结构看点：从 I（曲线与 Euler 乘积的零点）、II（Hecke L 函数的调和形式与 Hilbert–Pólya 算子）一路到 XXV–XXVIII（p-adic 局部 Langlands、整性 Hecke 作用、Shimura tower 的整同调）、XXIX（周期的选择）——**一条从头到尾明示依赖顺序的链**，且带 guide。

**第 390 族 — Failure of weak and strong cosmic censorship in vacuum（6 篇，稿件 12-30）**
- Paper I 构造四维时空里**开集**的 光滑 vacuum 初值，其上弱、强两种宇宙监督都失效。
- Paper V 用曲率增长率区分稳定吸引子；Paper VI 给出"黑洞可以形成，同时来自任意大曲率的光仍能到达整个天空"。

**第 391 族 — Newtonian explosions, computation and the semiclassical limit（5 篇，稿件 12-29）**
- Paper I 解决 Simon 的几乎处处整体运动猜想；给出**六个体起**有限时间逃逸有正相体积、**五个体**时完全超线性逃逸的相体积阈值。
- Paper IV：六个等质量体、标准 Gauss 初值下，**t=1 时的存活概率等于一个通用停机概率**。
- Paper V：在半经典极限下选择探测器尺寸以逼近存活率，**等价于解停机问题**；并在 ħ→0 时给出每个固定正时刻的纠缠熵发散。

## 关键结果

- 批次总量：**4 个 family、55 篇稿件 PDF**（5 + 39 + 6 + 5）。
- 第 389 族 guide 表格页数合计 **19,125 页**（29 篇编号 + 10 篇字母伴随；最长单篇 XXVI 为 2,888 页，另有 XXII 1,780 页、XXV 1,473 页、XXVIII 1,285 页、XXI 1,197 页）。
- 仓库自述（抓取于 2027-01-01）：**821 篇稿件、386 个 family、约 42% 主线结果已形式化**；平均每个结果 **3 小时 ChatGPT Pro 思考算力**，评估共喂约 **4,000 个问题**。
  - 口径不一致处：history 已出现 **family 389/390/391** 的编号，而 README 写「386 families」——**官方未解释**（可能编号不连续或统计滞后），引用时须注明两个口径不同源。
- 12 月整条时间线（history）：12-04（Poincaré 反例）→ 12-12（family 382）→ 12-14（family 385，Beal）→ **12-19（family 386，BSD rank）→ 12-25（family 387，强 BSD）** → **12-31（family 388–391）**。

## 范式对比

**vs Anthropic**：Anthropic 同日前后走的是**窄而深**（四篇 lattice，541 页，一篇 blog 说清边界，配 Lean 4）；OpenAI 走**宽而铺**（一天 55 篇，无 blog，边界交给 scope 文档与 history）。两种路线共同点是都把 Lean 当唯一硬闸门；区别是 OpenAI 的发布面**不含任何人类可读的总述**（第 389 族只给技术性 guide），也没有对"这些结果意味着什么"的外部说法。

**vs DeepMind Cogentic**：DeepMind 的数学产出走**具名人类 steering + 预印本 + 社区仓库**；OpenAI 全程匿名内部模型、零署名、以 comparator 挑战换取验证意愿。**谁会先被数学界接受，取决于采用速度，而不取决于形式化完成度。**

**vs 自家上一批（12-14 / 12-19）**：新增变量是**规模本身**——从"一族 4 篇"到"一族 39 篇"，一条 1.9 万页的链在没有人类合著者的情况下很难被任何审稿流程消化；这条批次的真正争论因此从"对不对"转向"**谁来读**"。

## 社区评价

- 迄今最集中的外部反应仍来自 12-19 那族（BSD）：MIT Andrew Sutherland 的 comparator 挑战 48/48 通过、3 小时内给出判定，社区讨论随之落在"机器验过了，接下来是人"。
- 对 12-31 这批，第三方报道稀薄；可见的噪声点是 389 族宣称的 **GRH + GRC + Langlands** 级别的结论与"没有优先权主张"这句注记之间的张力——**宣称范围极大、同时放弃优先权**，在数学社会学上是一种少见的发布姿态。
- 12-07 的撤回先例仍被引用作为风险锚：一次符号错误导致三篇撤稿、14 篇修订——**流水线的下游质量取决于修正机制，而不是发布速度**。

## 可复用的工程经验

1. **一条依赖链超过几十篇时，必须自带阅读指南**（动机 → 依赖顺序 → 页码表）。这不是文档礼仪，是让外部验证者能切出"最小可检查单元"的唯一办法。
2. **把「这项结果我们不做优先权主张」显式写出来**，能同时换来两件事：不必承担首发责任、且把卖点从"新结论"挪到"统一路径"——**对 AI 产出成果尤其重要**。
3. **大族的发布要能拆出「可形式化的最小子集」**：12-31 这批没有新增 Lean，等于把验证成本整体推给读者；更好的做法是每批**先给 1–2 个核心命题的形式化**，其余标为未形式化。
4. **批次要按「族」提交 PR，而不是按「篇」**：一族内主链 + 伴随一起进仓库，保证依赖闭合，外部引用不会指向半张图。
5. **计数类字段（篇数 / family 数 / 形式化比例）要单一来源**：README 与 history 的口径已经对不上（386 families vs 已出现 391），任何自动化统计都应读 history 而不是 README 自由文本。
6. **规模化产出必须有撤回纪律**：撤稿告知要写明"哪一条论证出错、影响哪几篇依赖"，并保留旧版可访问（12-07 的样例是模板）。
7. **异常结果要给出"可被反驳的接口"**：391 族那条"存活概率 = 停机概率"若成立，必须有明确的模型假设（六个等质量体、标准 Gauss 初值）——**结果越像悖论，假设的写法越要精确**。
