---
title: Claude 的 VP ≠ VNP 证明 — 把"生成证明"变成工程问题之后，瓶颈落在"证明的是不是那句话"上
date: 2026-11-23
source: "https://github.com/anthropics/formal-math/tree/main/vp-vnp"
---

# VP ≠ VNP over every field

**发布日期：** 2026-11-23（仓库 commit 20:04 UTC，21:43 UTC 合并）
**来源：** https://github.com/anthropics/formal-math/tree/main/vp-vnp
**镜像：** Hexagon 2611.00954v1（70 页）；**未上 arXiv**
**工程范式：** 不做"让模型顺手写点数学"，而是把一条从问题到形式化证明的流水线固定下来——模型出证明、Lean 4 逐行核验、第二个独立内核复检、CI 跑 Comparator 比对命题与证明；同时把"命题是否就是人想说的那句话"明确标记为无人校验的缺口。

## 设计哲学

核心约束有两条，都不是模型能力问题。

第一条：**数学结果的信任成本不由生成速度决定，由核验协议决定。** 仓库 README 的写法直接把这条摆在第一段："The result was discovered by an internal research Claude model. This folder holds the paper and its Lean 4 formalization. Both were written by AI models, and no human mathematician has checked the proof."（结果由内部研究版 Claude 发现；本目录存放论文与 Lean 4 形式化；两者均由 AI 模型撰写，无人类数学家检查过证明。）往下四行又补了一句更硬的："Research artifact. Not maintained and not accepting contributions."（研究归档物，不维护，不接受贡献。）

第二条：**能被机器核验的东西和不能被机器核验的东西必须分开报。** README 第二节原话："Lean checks the proofs, but no machine checks that this file says what is claimed."（Lean 检查证明，但没有机器检查这份文件说的是不是所声称的东西。）这不是谦辞，是架构划分——证明项、命题、命题与自然语言的对应关系，三者被拆成三段，只有前两段进了 CI。

**放弃的东西：** 放弃"Kernel 通过 = 结果成立"的叙事。也放弃常规发布路径——没有 anthropic.com 的公告贴，没有署名评审，没有 arXiv 提交，直接落在代码仓库里。它把这条结果当成工程产物提交，而不是当成论文发表。

## 关键架构决策

- **命题落地方式**：仓库顶部有一个 98 行的 `Statement.lean`，只 import Mathlib，把要证的定理写成人可读的形式陈述。五人以下的选项被刻意排除：陈述不藏在生成文件里，而是单独抽出来，让"命题"成为一个可以被人对着论文逐条读的文件。
- **双内核复检**：CI 跑 `.github/scripts/comparator-check.sh`，Comparator 把已证明的定值与 `Challenge.lean`（只有陈述、没有证明的文件）比对，再用**第二个独立编写的内核 nanoda** 重新检查证明项。单内核通过不算通过。
- **公理白名单**：构建结束时不允许出现 propext、Classical.choice、Quot.sound 三条之外的公理。这条约束的作用是堵住"偷偷加一条强假设"的路。
- **sorry 的唯一合法位置**：`sorry` 只允许出现在 `Challenge.lean`。形式化规模为 324 个文件、约 72,932 行（AI Weekly 统计，非 Anthropic 自报）。
- **缺口显式登记**：Appendix Q 用表格列出论文中每个编号命题与 Lean 对应命题的映射，并标出二者不一致的地方；该附录自述这些陈述"only judged by AI readers"（仅由 AI 读者判定）。

## 关键结果

**命题（原文表述）**：对每个域，Hamiltonian cycle polynomial 的电路、以及特征不为 2 时 permanent 的电路，对所有足够大的 m 需要超过 m^(c·(log m)^(1/3)) 个门。近似电路同样成立。因此 VP 是 VNP 的真子集，且 VNP 不包含于 VP 的闭包。README 明确加了一句："This does not settle P vs NP."——不解决 P vs NP。

**这个下界有多弱，原文没藏：** 把未指定的常数 c 取 1 作示意，界在 m = 256 处才越过 m²，要越过 m³ 得等到 m 超过 1.34 亿；而证明实际给出的常数至多为 1/2,560,000。这与"多项式下界"的既有最好结果（无限制电路上是 Strassen 与 Baur–Strassen 的 n log d 阶，对 permanent 约 m² log m）相比，在交叉点以下是**更弱**的；真正的变化在于越过交叉点之后它是超多项式的，而此前超多项式下界只在受限模型里存在（如 2021 年 Limaye–Srinivasan–Tavenas 的常数深度结果）。换句话说：这不是"更好的常数"，是"换了一个增长区间"。

**证明的骨架（据论文导览）**：几何化。一个含 L 个门的电路，迫使它所计算多项式的系数表分解成秩不超过 L 的片段；谱点再把秩转换成距离，于是"小电路"会强制出一组不可能成立的距离不等式。证明按域的行为分两支：flat 情形几何更规整，给出两个速率中较弱的那个，因此 headline 指数由 flat 支决定；contracting 情形走间接路线——先把一类计算加速，直到对角化论证产生一个满足 v = 1 + v 的值。任给一个域，至少一支成立，但**哪一支成立论文没有说明，实数域上也没有说明**。

**一个结构性不对称值得记下来**：permanent 只是通过 Valiant 的完备性归约代入，而行列式没有已知的对应归约——论文自己指出，这正是论证用在行列式上会失败的位置。结论因此是"对某一个多项式族的下界"，再靠一个只对该族存在的归约抬成类分离。

**外部核验状态（截至 11-25 的第三方追踪）**：CI 通过、Comparator 匹配五个定理、Lean 内核与 nanoda 均接受、只有三条标准公理。未发现 anthropic.com 的公告、未发现署名专家复核、未发现外部独立重跑。另有一处未解决的口径冲突：Hexagon 页面把文本标为 "a mix of human-written and AI-generated text"，与 README"论文与形式化均由 AI 撰写"的说法不一致，Hexagon 的溯源说明提到 Anthropic 研究人员与 Claude 一起改进了呈现，可以解释但不消除这个差异。

## 范式对比

- **对 OpenAI（同日）**：OpenAI 在同一天放了同题材的 30 页手稿，声称的界是 exp(Ω((log n)^(5/4)))，且其内部日志把结果日期记为 11 月 6 日，比发布早两周多。两家都选择"代码仓库 + Lean"而不是"论文 + 公告"。差别在自述口径：Anthropic 把"无人检查"写进 README 第一段，OpenAI 在仓库主页写"这些手稿应当被理解为 raw research data，而不是打磨过的学术论文"。
- **对传统数学出版**：正常的信任链是同行评审 → 期刊 → 引用。这条链在这里被替换成"内核核验 + 公理白名单 + 双内核 + CI"。链条更短、更快、更机械，但它覆盖的区间少了一段——命题与自然语言的对应关系，正好落在所有自动化工具之外。
- **对 Anthropic 自己的 system card 路线**：系统卡是"我们测了、我们披露、风险我们担"；这里是"我们生成了、机器验了一半、剩下的一半没人验"。前者把责任留在公司内，后者把责任推给了尚未发生的同行阅读。
- **仓库的序列本身就是信号**：`formal-math` 不是一次性事件，`vp-vnp` 是第四个条目——此前有 `zeta23`（黎曼 ζ 函数，Alpöge 与 Furman，arXiv 2608.13637）、`eth`（声称否证 Exponential Time Hypothesis，署名 Claude）、`3sum-apsp`（Alman 与 Vassilevska Williams，arXiv 2610.06783）。贡献者列表里有一个名为 `claude` 的账号。这说明形式化数学已经是常设流水线，不是演示。

## 社区评价

讨论量很大，但主轴偏了。r/singularity 的帖子约 1,400 分、467 条评论，X 上的帖子约 2,700 赞；Interesting Engineering 把"无人类数学家复核"放在导语——这是正确的导语，也是最不戏剧化的一个。技术侧最集中的追问不是"证明对不对"，而是"Statement.lean 里的 VP、VNP、permanent、Hamiltonian cycle polynomial 是不是 Valiant 1979 年定义的那几个对象"，而这一问只有人能答。

## 可复用的工程经验

1. **把"命题"从"证明"里拆出来单独成文件。** `Statement.lean` + `Challenge.lean` 这套结构让"人读命题"成为一个独立、可分配、可阻塞的任务，而不是混在几百个生成文件里。任何依赖形式化核验的流水线都应该这样做。
2. **单内核通过不算通过。** 第二个独立编写的内核（nanoda）存在的意义是消除"内核实现本身有 bug"这一类失败。代价很低，收益是把核验从"相信一个实现"降级为"相信两个独立实现"。
3. **公理白名单要写进 CI，而不是写进文档。** 只允许三条标准公理，是可执行的检查，不是承诺。
4. **把自动化覆盖不到的部分显式列表登记（Appendix Q），并在 CI 之外标注责任人状态。** 这里的状态是"仅 AI 读者判定"——写出来比不写出来强，因为它把"未完成"变成一个可以被追踪的条目。
5. **口径冲突要在仓库内部先对齐。** 本次唯一实质瑕疵是 README 说"全 AI 撰写"、镜像站标"人机混合"。当同一份材料在两个渠道自述不一致时，外部核验者会把整包材料的可信度打折——这跟证明本身对不对无关。
6. **核验便宜之后，要重新分配人的位置。** 现在是"机器核验步数、人核验命题"。工程上应当把人的审查排在最前面（先读 98 行的 Statement.lean），而不是排在最后当作验收。
