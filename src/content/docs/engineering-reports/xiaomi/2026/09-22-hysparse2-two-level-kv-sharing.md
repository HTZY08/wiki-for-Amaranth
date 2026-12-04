---
title: HySparse2 — 两级 KV 共享：让 prefill 在 self-decoder 之后就能退出
date: 2026-09-22
source: "https://arxiv.org/abs/2609.26368"
---

# HySparse2：两级 KV 共享的混合稀疏注意力

**发布日期：** 2026-09-22（arXiv 2609.26368；团队负责人罗福莉 9 月 23 日公开确认 MiMo-V3 将采用该架构）
**来源：** https://arxiv.org/abs/2609.26368
**作者：** LLM-Core Xiaomi（Jianyu Wei、Yizhao Gao 等 15 人，通讯作者 Shijie Cao、Fuli Luo；Fuli Luo 为团队负责人）
**工程范式：** 不换模型、不拼参数，改的是**注意力的拓扑**。把骨干拆成 self-decoder 与 cross-decoder，用 YOCO 式 KV Bridging 只桥接全注意力层，从而让 KV 缓存全部由 self-decoder 的隐状态构造——prefill 可以在 self-decoder 结束后直接退出，跳过整个 cross-decoder。这是「用结构性跳层换 prefill 算力」而不是「用稀疏度换精度」。

## 设计哲学

出发点是一个被 agent 改写的负载画像，而不是通用语言建模：长程、多轮的 agent 每轮只生成很短的 action 或工具调用，却要吃进很长的观测（搜索结果、执行日志、文档）。结果是推理越来越**输入主导**——工具返回的 token 数远多于产生它的动作。

这类负载同时压三个指标：prefill 要便宜、KV 缓存要小、长上下文检索要准。前代 HySparse 已经用「全注意力层 + 稀疏注意力层交错」把注意力和 KV 压下来了，并且不需要蒸馏一个辅助 indexer 模块；但对 agentic 推理仍有三个缺口：prefill 路径仍要走完所有层、KV 还能再小、检索精度还能再提。

**核心洞察**：注意力的计算成本与 KV 的存储成本可以解耦——只要让**所有** cross-decoder 的 KV 缓存都由 self-decoder 的隐状态投影出来，那么 cross-decoder 的层就不再是 prefill 的必经之路。

**放弃的东西**：

1. 放弃稀疏层里那条独立的 SWA 分支。为了让「强制窗口」与「稀疏选择」共用同一份共享 KV 缓存，改用 Forced SWA——把最近若干 token 强制塞进稀疏选择集合，不再单独维护一条局部注意力分支。代价是明确的：相对 Gated SWA，GSM8K 低 5.08 分、MRCR-v2 低 4.99 分、LongPPL 高 1.50%。作者判定这是可接受交换，理由是它省掉了额外投影参数、省掉了局部 KV 缓存，从而让「prefill 提前退出」在工程上成立。
2. 放弃块级稀疏，换成 token 级稀疏。粒度更细、检索更准，但选择开销与索引管理的复杂度上升。

## 关键架构决策

- **两级 KV 共享**：
  - **外层 KV Bridging**：采用 YOCO 式 self-decoder / cross-decoder 结构，但**只桥接全注意力层**。self-decoder 用「全注意力 + 滑窗」混合，cross-decoder 用「全注意力 + 稀疏注意力」混合；cross-decoder 中每个全注意力层对**对应的** self-decoder 全注意力层的输入隐状态做自己的 K/V 投影。对照试验里与 KV Mirror（U 形首尾层配对，$1\rightarrow n$、$2\rightarrow n-1$）比较，KV Bridging 在预训练中取得更高的 RULER。
  - **内层 KV Reuse**：保留 HySparse 的核心设计——每个混合块内，全注意力层把 KV 缓存与 top-k 选择索引共享给后面的稀疏层。
- **token 级稀疏选择**：在相同注意力预算下，把预算更精确地分配到相关 token。消融显示 RULER-v2 **+6.57**、双针 MRCR-v2 **+8.14**、GraphWalks **+5.55** 分，且这些增益在 32k 训练上下文内就已出现。
- **Forced SWA 取代 Gated SWA**：把最近 token 的滑窗强制并入稀疏选择，使局部与全局 token 共用同一份共享 KV。
- **prefill 提前退出**：因为所有 cross-decoder 的 KV 都可由 self-decoder 隐状态构造，prefill 在 self-decoder 结束后即可退出，跳过全部 cross-decoder 层。这是整套设计的收益落点，也是所有其他取舍存在的理由。
- **实验骨架**：80B-A3B MoE，49 层 Transformer，hidden 2048，使用简化版 mHC（残差混合矩阵固定为单位阵）。预训练约 500B token、上下文 32k；轻量后训练再加约 100B token、混入 agentic 数据、上下文扩到 256k。优化器用 Muon + WSD 调度，峰值学习率预训练 $10^{-3}$、后训练 $5\times10^{-5}$。三个对比模型（HySparse2 / HySparse / Hybrid SWA）共享同一数据混合与训练日程——这一点很关键：差异只能来自注意力拓扑。

## 关键结果

全部在 80B-A3B、同等数据与日程下测得；**这是架构实验结果，不是 MiMo-V3 的评测成绩**（MiMo-V3 至今未发布，参数、上下文、许可、价格均未确认）。

- **预训练（500B token / 32k）**：通用能力整体持平（HySparse2 在 BBH、MMLU-Pro 领先，HySparse 在 DROP 上仍有优势），长上下文一侧明显更好——RULER **+5.88**、NoLiMa **+9.49** 分（相对 HySparse），Repo Code PPL **1.1570**（HySparse 1.1588、Hybrid SWA 1.1578）。
- **轻量后训练（+100B token / 256k）**：四个指标在**所有评测长度**上都领先两个基线。检索端提升最大——平均 MRCR-v2 **+11.30**、RULER-v2 **+19.81** 分（相对 HySparse）；相对 Hybrid SWA 为 **+6.44** 与 **+18.65**。在 256k 处 RULER-v2 达 **58.45**，而 HySparse 为 32.61、Hybrid SWA 为 35.74。同时 AgentPPL 与 LongPPL 全程更低（AgentPPL 随上下文变长而上升，LongPPL 下降——作者解释为「上下文变长既带来更多相关信息，也带来更多需要跨轮检索的干扰」）。
- **效率（1M token，FP8 KV 缓存）**：prefill FLOPs 相对 HySparse 降低 **2.92×**、相对 Hybrid SWA 降低 **5.02×**；KV 缓存占用 **2.69 GB**，对 HySparse 的 6.72 GB 与 Hybrid SWA 的 12.09 GB（即约 **4.5×** 更小）。
- **消融（KV Bridging 保不保质量）**：加与不加相比，MMLU 与 TriviaQA 略升，RULER 只差 0.31 分，Repo Code PPL 几乎不变，LongPPL 从 3.6053 改善到 3.4202；代价是 BBH 与 GSM8K 各降约 1 分，DROP 从 71.37 降到 68.17。

## 范式对比

- **对 DeepSeek 的 MLA**：DeepSeek 在**头维度**上压缩 KV（把 K/V 压成 latent），是一次性、全局生效的表示层改造；HySparse2 在**层维度**上共享（KV Bridging）并在**序列维度**上稀疏选择（token-level top-k）。前者让「每个 token 的缓存更小」，后者让「需要缓存与计算的层/位置更少」。两者正交，论文本身也把 MLA 列在「头级压缩」这一格里。
- **对 YOCO（微软）**：YOCO 的 self-decoder 构造一份全局 KV 供 cross-decoder 层共用，本质是「一份缓存、所有层读」。HySparse2 只桥接全注意力层，并在每层做自己的 K/V 投影——牺牲一点「完全共享」的极致压缩，换回层间的表达差异，这是它相对 YOCO 的取舍点。
- **对自家前代 HySparse 与 MiMo-V2.6 的 Hybrid SWA**：HySparse 的 prefill 仍要跑完所有层；Hybrid SWA 则是「滑窗 + 全局按比例交错」的常规省钱路线，KV 最贵（1M 处 12.09 GB）。HySparse2 把两者的短板同时收掉，代价是多了一套 self/cross 双解码器结构与 forced 窗口带来的那几分检索/数学损失。
- **对同期长上下文路线（Kimi 的线性注意力混合、MiniMax 的 MSA）**：Moonshot 走「Kimi Delta Attention + 门控 MLA」的线性/二次混合，MiniMax 走「轻量 index 分支先选 KV 块、主注意力只处理选中块」。三家都在做「别让 1M 上下文全额付费」，但 HySparse2 是唯一把「prefill 可以提前退出」当成一等目标的——它优化的不只是 decode 期注意力，而是 agent 场景里真正的大头：输入侧。

## 社区评价

发布同期在 r/LocalLLaMA 与 X 上有成规模的讨论，关注点集中在三条可感知的数字上：1M 处 prefill FLOPs 降 5.02×、KV 缓存降 4.5×（12.09 GB → 2.69 GB）、以及 MRCR-v2/RULER-v2 反而更高。社区把「三个指标同时变好」当作这条路线最反直觉的地方——通常压 KV 会伤检索。也有评论指出论文的对照模型是自家 Hybrid SWA 与 HySparse，缺少与外部架构（如 MSA、Kimi Linear）在同等数据下的横评，这是评估泛化性时的主要保留意见。

（以上为 X / Threads / r/LocalLLaMA 与 PanDaily、TechNode 等转述的汇总；未找到 HN 上的长篇复盘。）

## 可复用的工程经验

1. **把 prefill 与 decode 的成本分开优化**。agent 负载是输入主导的，但多数注意力改造只盯 decode 期的 KV 大小。把「prefill 能不能提前退出」设为目标，会导出一套完全不同的结构（这里是 self/cross 双解码器）。
2. **共享要有层级，不要一刀切**。全部层共享一份 KV 压得最狠，但层间表达差异被抹平；只桥接全注意力层，把稀疏层留在共享体系内做局部复用，是精度与体积之间的可用折中。
3. **稀疏粒度是检索精度的直接旋钮**。块级 vs token 级，在同等注意力预算下差出 6.57 分 RULER-v2 与 8.14 分双针 MRCR-v2——预算没变，只是分配得更准。
4. **为了结构简化，接受可量化的性能税**。Forced SWA 用 5.08 分 GSM8K、4.99 分 MRCR-v2、1.50% LongPPL 换来「无额外投影参数、无局部 KV 缓存、prefill 可早退」。这种交换要写在论文里、量出来，而不是藏着。
5. **对照实验必须锁死数据与日程**。三个模型共享同一数据混合、同一训练调度、同一优化器，差异才能归因到注意力拓扑——否则规模化的架构对比全是噪声。
6. **不要拿架构实验的模型当产品评测**。论文里的 80B-A3B 是架构验证平台，不等于 MiMo-V3 的参数规模或最终成绩；引用时把这条边界写清楚，能省掉后续大量误传。
