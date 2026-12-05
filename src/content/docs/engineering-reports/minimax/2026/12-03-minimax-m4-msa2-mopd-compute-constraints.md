---
title: MiniMax-M4 — 2.74T 跑在算力只有 GB300 13% 的卡上：把「买不到算力」写进架构假设
date: 2026-12-03
source: "https://github.com/MiniMax-AI/MiniMax-M4"
---

# MiniMax-M4：算力约束下的模型智能扩张

**发布日期：** 2026-12-03（技术报告 PDF 元数据生成时间 2026-12-03 23:21 CST，同日在 GitHub 开源报告；权重尚未发布，仓库写「We will release the weights soon」）
**来源：** 仓库 https://github.com/MiniMax-AI/MiniMax-M4 ｜ 技术报告 https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf（78 页）
**工程范式：** 不把算力短缺当事故处理，当成设计输入。整套架构、训练基础设施、推理框架都围绕一个前提重写：HBM 容量与带宽只有英伟达旗舰的一半、FP4 峰值算力只有 13%，而且训练与推理要跑在国产 supernode 上。结果是 MiniMax 用「全层稀疏注意力 + KV 卸到 SSD + RL 专家分头训练再蒸馏合并」三条腿，把 2.74T 的模型塞进这条窄路里。

## 设计哲学

报告标题就是立场：*Scaling Model Intelligence Under Compute Constraints*。摘要里的两句关键话——「通过深度模型–系统协同设计最大化算力效率，同时在更广泛的加速器上扩大可用算力容量」「把训练与推理负载推到硬件功耗墙」——说明优化目标不是「用更少算力做同样的事」，而是「让每瓦、每 GB HBM 都换回能力」。

约束的具体形状（报告 Figure 1b 自己列的对比，M4 所在平台 vs NVIDIA GB300）：

- HBM 容量：144 GB vs 288 GB，0.50×
- HBM 带宽：4 TB/s vs 8 TB/s，0.50×
- FP8 峰值：1 PF vs 5 PF，0.20×
- FP4 峰值：2 PF vs 15 PF，0.13×

在这个硬件盘面上，常规做法（MoE + 全注意力 + KV 常驻 HBM）会直接死在两处：长上下文的缓存容量，和稀疏注意力的 kernel 效率。

**放弃的东西**（原文明确）：

1. **放弃「先训小上下文再扩」的常规做法**。M4 从预训练第一步就用稀疏注意力（24K 序列），不是先全注意力再改。理由是不能让模型先适应全注意力再换骨架。
2. **放弃「一个模型打天下」的 RL 组织方式**。后训练拆成 28 个领域专家分头训练，再用蒸馏合并——承认单一 RL 环境无法同时逼近多个领域前沿。
3. **放弃「KV 必须在 HBM」的默认假设**。大部分历史 KV 放到本地或远程 SSD，HBM 只留活跃会话的压缩索引、pinned sink/local blocks 和缓存的历史 KV。
4. **放弃全精度训练**。路由专家的线性层用 block-scaled FP4 量化，索引器的 query/key 也走 block-scaled FP4。

## 关键架构决策

**注意力：68 层全部 MSA2，没有任何一层退回全注意力。** 这与 Qwen4 的「30 层线性 + 10 层稀疏」是两条相反的路。MSA2 的四项设计：

- **Shared-KV MQA + 无旋转的 value**。128 个 query 头共享 1 个 KV 头（$H_q=128$、$H_{kv}=1$），每层每 token 只缓存一个 $d_h=256$ 的共享向量。相对 MSA，per-token KV 占用降到 1/4，同时把 kernel 算术强度提高一个数量级以上。关键的工程细节：**value 只取 192 维非旋转子空间**。DeepSeek-V4 用 VO-RoPE 反向旋转来抵消注意力输出里的绝对位置信息，但报告指出这种抵消只在精确算术下成立——BF16/FP8 存储中间表示时，旋转对内的离群通道会产生不可逆的舍入误差，在自注意力位置（$j=i$）上尤其严重。M4 的解法是不做逆旋转：key 保留完整 256 维，value 只取非旋转部分。
- **细粒度块稀疏**。MSA 用大块（$B_k=128$、$k=16$）来维持 kernel 算术强度；MSA2 因为 shared-KV MQA 已经在 query 头维度拿到算力密度，可以解耦块大小，改成 $B_k=16$、$k=128$——同样 2048 token 的注意力预算，选择粒度细 8 倍。为什么不用 token 级（$B_k=1$）：16 token 的块能显著缩小候选池和 top-k 的索引位宽，并保证连续内存段对齐 HBM 与 SSD 的传输粒度。1M 上下文下 16-token 块产生 65,536 个候选，块 ID 正好塞进 16 bit；每个分数用保序的 16-bit 编码与块 ID 打包成一个 32-bit key，用原生 32 位比较和子组归约一起处理分数与 ID。
- **压缩多头索引器**。128 个 query 头共享同一份块选择 $A_i$，所以索引分支用 16 个索引 query 头 + 1 个索引 key 头（$d_I=128$）来捕捉多头之间的不同检索模式。全上下文索引仍是二次复杂度，因此对每 4 个连续索引 key 做池化压缩成一个代表 key（学习的每层 query），压缩比 4×。
- **索引前瞻（lookahead）**。第 $n$ 层的主分支在 $x_n$ 上做稀疏注意力时，索引分支用 $x_{n-2}$ 提前选块——这给了 I/O 与计算两个层的窗口来重叠。

**MSA2 kernel 实测吞吐**（相对 MSA，注意力 kernel 本体，不含索引与 top-k）：BF16 前向 3.98×、BF16 反向 1.54×、FP8 prefill 4.48×、FP8 decode 8.00×。四类负载下 MSA2 是报告对比的所有实现里最高的（对比对象含 QSA、GLM DSA、DeepSeek-V4-Pro CSA、MSA）。

**MoE**：hidden 7168，68 层，**前 4 层 dense**，其余 64 层 MoE；每层 384 个路由专家 + 1 个共享专家，**top-4 路由**，专家 FFN 中间维 5120（单个专家 hidden 7168 / intermediate 5120）。视觉 token 用 block-wise expert-choice 路由。2.74T 总参 / 66B 激活 ≈ 2.4% 激活率。

**训练策略**：zero-centered RMSNorm，QK-Norm 参数加 weight decay；WSD 学习率调度，峰值 $2\times10^{-5}$，weight decay 0.1。视觉侧 ViT 先按 CoCa 框架在自建图文数据上预训练（图文对比 + 自回归描述），进入 VLM 时把绝对位置编码换成 3D RoPE；M4 只迁移视觉编码器权重，多模态投影器从零初始化，ViT 学习率设为 LLM 的 1/10。

**上下文扩展路径**：预训练 24K → mid-training Stage 1 扩到 192K（同时大规模引入 agent 轨迹数据）→ Stage 2 扩到 1M。YaRN 的 scale factor 相对原始 24K 预训练长度设定，不级联。**算力账**：mid-training 与 RL 分别只占预训练算力预算的 **20%** 和 **21%**。

**Post-training（scale-out → scale-in）**：
- **Scale out**：跨多个集群并行训练 **28 个领域专精 RL 专家**，覆盖 7+ 领域。
- **Scale in**：用 multi-teacher on-policy distillation（MOPD）把 28 个专家合并成一个通用模型，报告称在远低于常规蒸馏算力的情况下达到或略超单个专家的上限。
- 配套基建：MSynth（自动化 RL 任务合成，把真实失败转成训练燃料）、Forge（异构加速器池上的 RL 执行与断点续训、基于 delta 的专家热切换、AFlow 接入任意外部 harness 与沙箱）。
- FP4 训练的一个实操坑：FP32 master 权重的小更新在同步为 FP4 参数时可能丢失，报告给了对应处理来提升更新敏感度、加速收敛。

**推理框架**（这是报告最有工程价值的部分）：
- **MFlashKV**：SSD 承载的 KV。完整历史在本地或远程 SSD，HBM 只留活跃会话的压缩索引、pinned sink/local blocks 与缓存的历史 KV。用 MSA2 前瞻产生的真实块选择提前规划读取：在同一请求的同一层内，对多个 query 位置的选择去重、解析缓存命中、为缺失的历史块预留 HBM 槽位；prefill 时的选择会预热 decode 缓存。页对齐的 KV 布局统一 4 KiB 单位；8-bit KV 缓存下 16-token 块正好对齐一个 4 KiB SSD 页，消除读放大。
- **GPU 驱动的异步 I/O**：提交 kernel 发出读取后立即返回，模型继续算；另一个完成 kernel 在消费型注意力执行前校验完成并建立可见性。没有常驻的 I/O 轮询 kernel。
- **Attention-FFN 分离（AFD）**：在非 supernode 设备上通过协调注意力与专家批处理提升并发解码吞吐。
- **功耗感知 kernel 与流水线调优**：报告实测，持续高利用率下加速器频率会在后续层逐步下降；功率感知调度就是为了对付这个。

## 关键结果

全部为自报，Max reasoning effort，temperature 1.0 / top-p 0.95。Table 2 里跨 5 个能力域。摘几行关键的（左为 M4，右为同列参照）：

- **Agentic Coding**：FrontierCode-AA 2.0 = 33.0（Kimi K3.1 Pro 25.5、GLM-5.3 21.6、Claude Fable 5.2 48.8、Opus 5.5 46.9）；Terminal Bench 4.1 = 56.6（Kimi K3.1 Pro 68.2、Fable 5.2 61.6）；SWE-Marathon v1.2 = 44.0（Kimi 39.2、Opus 5.5 72.5）；Code Arena (WebDev) = 1725（Fable 5.2 1819）。
- **研究与系统工程**：Terminal Bench Science 42.9、FrontierCS 2 (FCI) 46.6、Posttrain Bench v1.2 38.2、RSI-Infra Bench 22.5。
- **通用 Agent**：Agent Arena 1194、Vals Index v2.2 61.7、OSWorld v2.1 80.0、GDPx v1.0 5.3。
- **芯片工程**：Analog Design Bench 88.7、Razavi-Bench 94.3。
- **金融商务**：Finance Agent v2 66.7、Frontier Finance **64.1**（高于 Claude Opus 5.5 的 57.2 与 GPT-6.2 Sol 的 47.0，低于 Gemini 4 Neon 的 66.6）、Tax Agent Bench 44.5、YC-Bench 净资产 2.9M USD。

**服务效率**：M4 在 Ascend 950DT 上，以 100 tps/用户的条件下达到 **1,589 tps/芯片**，与 GB300 上的同侪模型相当，并超过全部 GB200 基线（Figure 1b 中 GB300 同侪约 1,440–1,466 tps、GB200 约 1,335–1,402 tps）；而 950DT 的 HBM 容量/带宽只有 GB300 的一半、FP4 峰值只有 13%。GB200/GB300 数据引自 SemiAnalysis InferenceX。

**明确的弱项**：报告自己承认仍是编码方向落后于顶级闭源模型——Terminal Bench 4.1 上输给 Kimi K3.1 Pro 7.6 分，SWE-Marathon 输给 Opus 5.5 近 30 分。

## 范式对比

- **vs Qwen4-35B-A3B（同期开源）**：结构假设相反。Qwen4 让 30/40 层不留 KV（线性注意力），用层配比消灭长上下文成本；M4 让 68/68 层都是稀疏注意力，用系统层的 SSD 卸载和 kernel 优化去扛。前者是架构解，后者是架构 + 系统解。两者都把「1M 上下文」当默认配置而非旗舰特权。
- **vs Kimi K3.1 Pro（2.8T）**：同为 3T 级开源 MoE、同打长程 agent。M4 的市场差异点不在基准第一，而在「跑得动」——用国产加速器拿到接近 GB300 的吞吐。
- **vs DeepSeek-V4 系列**：报告直接承认在 value 的位置处理上走了不同的路（VO-RoPE vs 无旋转 value），并给出了对手方案在 BF16/FP8 下的失效论证。这是少见的、指名道姓的数值精度对比。
- **vs 闭源前沿（Fable 5.2 / Opus 5.5 / GPT-6.2 Sol / Gemini 4 Neon）**：编码、设计、通用 agent 全面落后一段；金融与芯片设计这两个垂直域反超部分闭源旗舰。

## 社区评价

发布当天的讨论集中在三处：①「2.7T 在 950DT 上跑出 1,589 tps/芯片」这个数字的真实性——因为对比基线取自第三方（SemiAnalysis InferenceX）；②权重「即将发布」但报告先出，等于先占开源心智；③少数第三方架构解读（如 Sebastian Raschka 的架构图集）确认了 68 层 / 384 专家 top-4 / 38.25 KiB per-token KV 的细节。本次检索未捕获 HN 上的深度讨论串。

## 可复用的工程经验

1. **先把硬件盘面写进设计文档**。HBM 0.5×、FP4 0.13× 这种数字一旦摆在第一页，后面的每个架构选择都有了判据：MSA2 用 shared-KV 提算术强度、用 16-token 块对齐 4 KiB 页、用 32-bit 打包做 top-k——全都是「在带宽和算力都只有一半」的前提下才想得出的招。
2. **索引前瞻是长上下文服务的免费午餐**。用第 $n-2$ 层的隐藏状态去选第 $n$ 层要读的块，等于给 I/O 留出两个层的预算。任何「先选后读」的系统都值得内建这个延迟。
3. **把 KV 卸到 SSD 的前提是块对齐 + 异步 I/O**。8-bit KV、16 token 一块 = 4 KiB，正好一个页；提交/完成两个 kernel 分离，避免常驻轮询。这两条不满足，卸载会变成读放大和延迟抖动。
4. **稀疏注意力的选择粒度要跟着 kernel 走**。MSA 用 128-token 大块是为了算术强度；一旦换了 shared-KV 结构，就应重新算一遍最优块大小——MSA2 把它缩到 16 token 换来 8 倍细的选择粒度，同一 2048 token 预算下精度更高。
5. **RL 算力只占预训练 21% 却还能不饱和**。这是对「后训练只能微调」直觉的反驳：算力分配上，mid-training 20% + RL 21% 是一个值得参照的配方。
6. **领域专家分训 + on-policy 蒸馏合并**，比单条混合 RL 更容易并行扩算力。代价是要有 28 条能各自收敛的训练轨道和一套合并时不掉点的蒸馏方案。
