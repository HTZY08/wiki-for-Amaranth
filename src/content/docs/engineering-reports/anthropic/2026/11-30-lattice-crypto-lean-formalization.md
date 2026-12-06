---
title: Anthropic 格密码四篇论文 — 结果由内部模型发现，可信度交给机器内核而不是作者签名
date: 2026-11-30
source: "https://github.com/anthropics/formal-math/tree/main/lattices"
---

# Anthropic 的格问题四篇论文与 Lean 4 形式化

**发布日期：** 2026-11-30（GitHub `anthropics/formal-math` 仓库内 `lattices/` 目录公开）
**来源：** 目录 https://github.com/anthropics/formal-math/tree/main/lattices ｜ 仓库根 README https://github.com/anthropics/formal-math ｜ 联合声明（与 OpenAI，2026-12-05） https://www.anthropic.com/news/joint-statement-cryptography
**工程范式：** 当结果的生成者是不可审计的模型时，可信度的来源必须从"作者是谁"迁移到"内核检查通过"。这批论文的工程实质不是密码学发现本身，而是把**声明–证明–独立内核重放**这条链做成了可复现的流水线：132 条主定理 + 190 条中间陈述，全部由 Lean 编译，再由独立内核 `nanoda` 重放，并打印出依赖的公理清单。

## 设计哲学

这批工作的约束很特别：既不是算力，也不是数据，而是**署名**。

`lattices/README.md` 第一句就是："The results were discovered by an internal research Claude model. The formalization was written by AI models." 这句话把两个身份分开：结果的发现者、结果的证明者，都不是人。传统学术信任链在这里断掉了——没有可以访谈的作者，没有可以追问"你当时怎么想到的"的过程记录。

面对这条约束，Anthropic 的选择是**把可验证性做成产品**，具体是三件事：

1. **不要求读者相信论文，要求读者相信编译器。** 所有主张落到 Lean 声明上，声明之外的东西（文字论述、直觉、动机）不进入信任边界。
2. **把"论文里说了什么"和"Lean 里证了什么"的差异显式列账。** 目录里有一份 `docs/departures.md`，逐条列出 Lean 陈述与论文原文的偏离。技术报告里承认：因为运行时间按机器步数计，若干界与印刷版差对数因子；论文里引用而未给出的子程序，程序里用自己的一份替代；两条 remark（一条启发式、一条含开放问题）没有形式化。
3. **不用自定义公理。** 检查脚本 `PrintAxioms.lean` 打印结果，依赖被限定在 `propext`、`Classical.choice`、`Quot.sound` 三条标准公理上。

放弃的东西同样清楚：

- **放弃"实用性"叙事。** README 原话：结果是渐近的，"算法对 ML-KEM 与 ML-DSA 的参数集不可行"。
- **放弃把这件事塞进 Palomar 提交体系。** 仓库里 `lattices/` 明确"暂不提交 Palomar"，没有 `formalization.yaml`，CI 只在手动触发时验证，且用自己的工具链 pin。这是有意识的例外，其他五个项目（zeta23、3sum-apsp、eth、vp-vnp、isp-hilbert-spaces）都走常规 CI。

## 关键架构决策

**问题的选择：一组"互相咬合"的结论，不是一篇短文。** 四篇的分工是围着格密码的可证明安全性搭的：

| # | 标题 | 主陈述 | 中间陈述 |
|---|---|---|---|
| 1 | Galactic quasi-polynomial quantum algorithms for integral and module lattices | 81 | 104 |
| 2 | Approximate search SVP reduces to SIS and SIVP and, quantumly, to LWE and GapSVP | 24 | 35 |
| 3 | A converse of the dual attack, and a quantum equivalence of SIVP and LWE at small noise rates | 19 | 35 |
| 4 | PKE from GapSVP within Õ(n), classically: an adaptive reduction to decision LWE in dimension kn with exponential modulus | 8 | 16 |

第一篇是攻击面（量子算法解 search Module-LWE），后三篇是"归约面的两侧"：既有从 search SVP 到 SIS/SIVP/LWE 的归约，也有对偶攻击的逆命题（说明对偶攻击在什么条件下是紧的），还有一条经典的公钥加密构造。这种"攻防同批发布"的结构，本身是对"AI 找到攻击会不会悄悄留着"这一质疑的回应方式。

**语句的严格程度：不假设任何猜想，也不假设任何已发表定理。** README 写：主定理"不假设猜想、不假设已发表定理；证明引用的结论也同样形式化，并附证明"。这一条把形式化的工作量从"翻译"抬到了"重建"——因为一旦允许 `axiom` 引用文献，整条链就退化成"相信文献"。

**机器模型先立起来。** `CryptoDefs/` 用约 1,000 行定义了一个量子 word RAM：语言、编译器、电路。`Challenge/Machine.lean` 里另有 63 条定理，定义标准 P、BPP、PSPACE、BQP，以及模拟、oracle、资源。所有算法都是这台机器上的程序，运行时间就是步数。这是全套工程里最容易被低估的一层：**没有统一的计算模型，"拟多项式时间"就是一句没有指称的话。**

具体的定理形态（原文 `PaperDefs/P01/Cases.lean` 给出，八个结果每个只有几行）：

```lean
def ModuleLWETheorem : Prop :=
  ∃ program : QuantumProgram, ∃ c : ℕ, ∀ rank ≥ (1 : ℕ),
    ∀ᶠ n : ℕ in largePowersOfTwo, ∀ noise ≥ 1, ∀ q ∈ Set.Icc (11 * rank * noise ^ 2 * n) (2 ^ n),
      ForAllButFraction (2 ^ (-(n : ℝ) / (240 * rank))) fun A : Fin rank → Fin rank → Fin n → Fin q =>
        program.SolvesEveryInstance (moduleLWE A noise) (told := [n, rank, rank])
          (time := 2 ^ (c * rank ^ 8 * n.log2 ^ 2))
```

注意几条量词：rank 固定、n 取充分大的 2 的幂、模数 q 有下界、对"几乎所有方阵 A"成立（例外比例 2^(−n/(240·rank))）、时间界 2^(c·rank⁸·log₂²n)。这就是"galactic"的具体形状——rank⁸ 在指数上。

**验证链：三道闸，逐级收紧。** 按 README 的表：

1. `lake build`——Lean 编译通过，且 `Challenge/` 之外不允许出现 `sorry`。规模：12 核、12 GB 内存、21 GB 磁盘，约 1 小时以上。
2. `PrintAxioms.lean`——打印每条被比较定理依赖的公理，应只有 `propext`、`Classical.choice`、`Quot.sound`。
3. Comparator（`leanprover/comparator`）——验证 `Solution/` 证明的正是 `Challenge/` 里的语句（而不是被悄悄改弱的版本），并把证明在 **Lean 内核和独立内核 `nanoda`** 里各重放一遍，中间套 `landrun` 沙箱。三套配置分别约 60、40、5 分钟，峰值 14 GB 内存。通过时打印 `Your solution is okay!`。

第三道是关键的设计决策：**双内核**。如果只信 Lean 自己的内核，一旦内核有 bug 或被污染，全套证明作废；引入一个独立实现的检查器，等于把单点信任换成两个独立实现的同时失效。

**信任边界的显式声明。** README 里有一段罕见的"读者必须相信什么"清单：语句及其依赖的定义（`CryptoDefs/`、`PaperDefs/`、`PaperDetails/`、`ConsistencyDefs/`、Mathlib）、`Challenge/`、配置文件、以及检查器本身；并且"这些语句是否说了论文说的意思，由读者判断；AI 读者已经比对过文本"。这是把形式化验证一直存在的空洞（形式化的是形式化者选的语句）摆到台面上，而不是用"机器验证通过"盖过去。

**同一仓库里还有更硬的几个结果。** 这不是孤立的密码学事件：`formal-math` 项目表里还包括 zeta23（Riemann zeta 超过三分之二的零点单重且落在临界线上，arXiv:2608.13637）、3sum-apsp（3SUM 的 O(n^1.9992) 等，arXiv:2610.06783）、`eth/`（构造单一确定型图灵机反驳指数时间假设）、`vp-vnp/`（VP ≠ VNP）、`isp-hilbert-spaces/`（可分复 Hilbert 空间上不变子空间问题的否定答案）。全部在表格里署名 "Claude"。

## 关键结果

**数学结论（均为渐近界）：**

- 存在量子程序在拟多项式时间 2^(c·rank⁸·log₂²n) 内解 search Module-LWE，对每个固定 rank、充分大度数、模数超过多项式下界、几乎所有方阵成立。
- search SVP 的近似版本归约到 SIS 与 SIVP；量子情形下归约到 LWE 与 GapSVP。
- 对偶攻击的逆命题成立；小噪声率下 SIVP 与 LWE 量子等价。
- 可从 GapSVP（Õ(n) 内）经典地构造公钥加密：自适应归约到维度 kn、指数模数下的 decision LWE。

**形式化规模：** 132 条主定理 + 190 条中间定理/注记/细节形式，另有 63 条关于机器与复杂性类的定理；量子 word RAM 约 1,000 行；证明库按主题分层（`proof/QL/` 下数学从 `Tactic/` 到 `Lattice/`，计算从 `Tree/` 到 `Quantum/`）。

**外部评估：** 独立的 Cryptography Incident Review Group（21 位密码学家）在 11-30 当日给出初步判断：攻击是理论性的，需要"galactic"量级的量子算力，远未威胁 NIST 现行标准。CIRG 同时指出另外三篇的结论"强化了非结构格密码的理论基础"。

**必须在同一段说清的一件事：** 2026-12-05 的 Anthropic–OpenAI 联合声明讲的是**另一件事**——两家在测试未发布模型时，各自在"保护互联网的现有密码学"里发现了弱点，已上报美国政府，并支持加快后量子迁移（两家自身的迁移从数年后提前到 2027 上半年）。声明明确写："这些弱点与 Anthropic 近期关于格密码的论文无关。" 把两件事混成"AI 破了 RSA"是错的。

## 范式对比

- **对比 OpenAI `openai/math`**：两边都在做"AI 产数学 + Lean 形式化"，但披露结构相反。OpenAI 走体量路线（736 篇稿件、376 个 family、约 42% 主线结果已形式化，定位是"raw research data"）；Anthropic 走单点纵深（四篇互锁论文 + 完整可复现构建 + 双内核验证 + 偏离清单）。前者像数据集发布，后者像一次递交。
- **对比 DeepMind Cogentic（Cohen–Lenstra）**：DeepMind 的 Lean 形式化由 harness 自动产生，但截至 12-06 代码尚未公开，只有"无自定义公理"的口头声明；Anthropic 把构建脚本、公理打印、Comparator 配置全放出来了。可验证性在这里是可比较的工程指标，不只是姿态。
- **对比自家 11-23 的 VP ≠ VNP 形式化**：那一篇的核心教训是"形式化完成之后，缺口落在'证的是不是那句话'"。这批论文的 `departures.md` 和"读者必须相信什么"清单，正是对同一教训的工程回应。
- **对比传统密码学论文**：常规流程是"人类作者 + 同行评审 + 若干年"。这里压缩到"模型发现 + 机器验证 + 当天公开"，代价是**没有人类理解作为兜底**——评审环节被形式化替代了一部分，但"这个定理值不值得关心"这层判断仍然空缺。

## 社区评价

HN 上关于这一系列事件的高热讨论集中在三处：NSA 12-02 建议加速后量子迁移（1151 分）、Anthropic/OpenAI 联合声明（869 分）、以及"AI 是不是重新发现了 NSA 2015 年就知道的攻击"（981 分）。技术社区的争论重点不是 Lean 证明对不对，而是**披露时机与真实威胁的错位**：CIRG 说 "galactic"、论文说不可行，同时 NSA 说"赶快迁移"。这种错位本身有信息量——它说明真正被改变的不是密码学的安全性，而是"发现速度 vs 迁移速度"的比例。也有密码学从业者的保留意见：形式化验证的是证明，不是参数选择；渐近结论对具体参数集不构成任何保证。

## 可复用的工程经验

1. **生成者不可审计时，把信任放到检查器上，并且要两个独立检查器。** 单内核通过只能证明"这个内核认为它对"；双内核（Lean + nanoda）才把单点故障摊开。凡是把 LLM 输出当生产输入的系统，这条可以直接照搬：不要信模型，也不要只信一个校验器。
2. **把"形式化的语句是否忠实原文"单列成一份偏离清单。** `docs/departures.md` 是这批工程里性价比最高的文件——它把"我知道哪里不一样"变成可查的账，而不是留给读者去发现。任何"自然语言规格 → 机器可执行规格"的转换都该有这份文件。
3. **先定计算模型，再谈复杂度。** 1,000 行定义一台量子 word RAM，看起来是浪费；但没有它，"拟多项式"无法被反驳。对 Agent 系统同理：先定"什么算一次调用、什么算一次重试"，否则所有性能声明都没有指称。
4. **不要把文献当公理。** 一旦允许 `axiom cited_theorem`，形式化就退化成引用检查。代价是工作量翻几倍，收益是整条链自洽。
5. **攻防结论同批发布。** 四篇里既有攻击也有归约与构造，这消解了一部分"AI 找到了却不说"的猜疑。做安全类 Agent 产出时，同样应该把"能利用的"和"能防御的"打包交付。
6. **诚实标注"暂不纳入常规验证"的例外。** `lattices/` 不走标准 CI、没有 `formalization.yaml`，README 直接写明。例外不可怕，隐形的例外才可怕。
