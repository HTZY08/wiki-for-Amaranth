---
title: "GLM-5.4 开放权重 + vLLM day-0 — 循环层被「展开成执行槽」：权重只存 78 层、每个 token 走 106 层，服务栈不用改注意力与 MoE 内核"
date: 2026-12-23
source: "https://vllm.ai/blog/2026-12-23-glm54-day0"
---

# GLM-5.4 on vLLM: Day-0 Support for Large Looped Model

**发布日期：** 2026-12-23（Z.ai 于 15:49 UTC 宣布 `GLM-5.4 is now open-weight`；vLLM 同日发 day-0 支持文）
**来源：** https://vllm.ai/blog/2026-12-23-glm54-day0 ，权重 https://huggingface.co/zai-org/GLM-5.4
**工程范式：** 循环（looped）架构真正落地的前提不是模型，而是**服务栈肯为它写一层「槽位调度」**：vLLM 把 78 个存储层**展开成 106 个执行槽**，第二遍的槽指向同一份权重——**权重只加载/量化/均衡一次，KV 只在自己那一遍额外留 128 token**。加上 day-0 的「零失配 RL」，开放权重当天就能进训练闭环。

## 设计哲学

**核心约束：** 循环架构把「深度」当算力用，但**存储的参数量与执行的计算量脱钩**会给推理栈带来三处麻烦——权重重复加载、KV 随环数线性膨胀、MoE 专家负载均衡被算两遍。vLLM 的解法是**不改注意力内核、不改 MoE 内核，只改「层怎么排」这一层抽象**：
> `vLLM unrolls the 78 stored layers into 106 execution slots` — 每个执行槽只拥有自己的注意力层与 KV cache，第二遍的槽与第一遍的**共享权重指针**，EPLB 只做一次。

原文对硬件无关性的表述也很明确：`Everything that makes GLM-5.4 — the slot schedule, damp gates, index groups and the dual-bank later-cycle attention — is hardware-independent model logic.` **换平台只换底下的稀疏 MLA 内核、KV 格式、MoE 路径与融合通信**。

**放弃的东西：**
- **放弃了「环数 = 显存」的直觉模型**，但**没有**放弃第二遍的 KV：第二遍仍留自己的滑动窗口（128 token），只是不再持有整段前缀。
- **放弃跨平台统一内核**：同一份模型在 NVIDIA（FlashInfer sparse MLA + NVFP4 KV + MegaMoE）、AMD MI350（ROCm gfx950）、Ascend、真武 PPU 上各写各的适配；day-0 支持靠的是**多个团队并行补硬件**，不是一套代码通吃。
- **开放权重不等于通用可跑**：本页给出的性能数字全部建立在 GB300 上；第三方对显存底线的判断是**至少 4 块 GB300 才能起**（见「社区评价」）。

## 关键架构决策

**模型（来自 vLLM 的架构表，均可核对）**

| 项 | GLM-5.4 |
|---|---|
| 总参数 / 激活 | **754B / ~32B** |
| 存储的解码层 | **78**（3 dense + 75 MoE） |
| 每 token 执行层 | **106**（26 prelude + 2×28 loop + 24 coda） |
| 隐藏维 / 专家 | **6144** / **256 routed + 1 shared，top-8** |
| 注意力 | **MLA + DSA**，64 heads，`kv_lora_rank` 512，top-k **2048** |
| Indexer | 每 4 层一个 full indexer，其余三层复用它的 top-k |
| 上下文 | **1,048,576** |
| 模态 | 文本 / 图像 / 视频（24 层 ViT，MRoPE） |
| 投机解码 | MTP（1 层）+ DFlash2 drafter |
| 权重精度 | **MXFP8**（E4M3，1×32 UE8M0 scale） |

- **循环块的写入是门控的**：每进一个区域算 β = σ(gate(RMSNorm(x)))，出区时按 β 把本轮输出写回残差流（damp gate）。**第二次循环复用第一次的权重，所以多出来的深度只花算力与 KV，不花参数。**
- **跨环稀疏注意力 = 两个 KV bank 合一个 softmax**：第二遍的层读 ①配对的第一遍层在第一次 top-k 位置上的 KV（prefix bank）②自己最近 **128** token 的 KV（`loop_swa_window`，window bank）。**第二遍不做 indexer**——直接复用第一遍的 top-k 选择。
- **合并发生在 512 维潜空间**：两次 sparse MLA 调用后用 `merge_attn_states` 合并，**在 `W_UV` 上投影之前**完成 → 等价于一次 softmax，但上投影只跑一次。
- **多模态**：24 层 ViT（patch 14 / 空间 merge 2 / 时间 patch 2）投到 6144 维文本流；位置用交错的 MRoPE（T/H/W 段 8/12/12）；所有 MLP（含专家、MTP、ViT 块、patch merger）用普通 SwiGLU。
- **模型侧之外，vLLM 的四处服务化改动**：
  1. **槽位调度**：78 → 106 槽；权重只加载/量化/EPLB 一次；运行时仍是「按槽循环」，唯一新增是**区域入口的一个 damp-gate 钩子**；top-k 复用也在建图期配好，**DSA 注意力代码一行不改**。
  2. **later-cycle 层按滑动窗口层管理**：只保 128 token 的 KV，旧页可释放；其余层保留全 KV。
  3. **低延迟专用 TP decode**：把一个层边界（all-reduce + 残差 + RMSNorm + 下一层量化 + 环边界更新）融成**一个 CuTe DSL kernel**；Blackwell、TP≥2、无 DP/EP/PP 时自动启用；**只在 ≤128 token/step 时走这条路**，超过回落到常规路径。
  4. **长上下文 prefill 用 PCP×DCP**：AgentX 中位 prompt ≈ **340K** token，一个实例用 4 GPU tray 分摊（TP1×PCP4×DCP4，带 EP），DCP 按 **64 token stripe** 分 KV（`--cp-kv-cache-interleave-size 64`）。
- **投机解码**：DFlash2 drafter 每步提 5 个 token，读**第 82/88/94/100/106 执行槽**的隐藏态（**按槽计数而不是按存储层**，因为循环层会跑两遍）；分离式推理时 prefill 实例也会构建 drafter 的 KV（`prefill_context_kv_only`）并经 NIXL 传给 decode 实例，**decode 从第一个 token 就能投机**。
- **未披露**：循环训练的算力与数据配比（架构博客有 30B 对照，但开放权重页不谈）；许可证条款细节（第三方称是带「大模型托管方安全审查」条款的定制许可，本页未列）。

## 关键结果

**服务性能（GLM-5.4 MXFP8，GB300 NVL72，Dynamo + vLLM，AgentX 回放 393 个 Claude Code 会话，≈300K prompt / ≈97% prefix cache 命中 / ≈2K 输出）**

- **单会话**：一个 PCP4×DCP4 prefill 节点 + 一个 TP8 decode 组（共 12 GPU，DFlash2 K=7）→ **P90 465 tok/s/user**，**P90 TTFT 1.19 s**。
- **高并发**：5 个 prefill 实例 + 一个 DEP16 decode 实例，512 会话下 **65.6K tok/s per GPU**，P90 交互性仍 **>100 tok/s/user**。
- **专用 decode 的收益（TP8 + DFlash2 K=5，32K prompt，NVFP4 KV，GB300，中位步时）**：
  - 1 会话（6 tok/step）：12.80 ms → **8.90 ms**（**1.44×**）
  - 2 会话：14.65 → 11.00 ms（1.33×）
  - 4 会话：18.46 → 14.08 ms（1.31×）
  - 8 会话：21.83 → 18.53 ms（1.18×）
  - 16 会话（96 tok/step）：28.64 → 24.69 ms（1.16×）
  → **收益随并发衰减**：这是「小内核融合」类优化的典型形状，原文也没有回避（>128 token/step 直接回落常规路径）。
- **零失配 RL（day-0）**：LoRA RL（verl）+ vLLM rollout + Megatron-LM(mLite) trainer；开 `VLLM_BATCH_INVARIANT=1` 后 **前 41 步、全部 18.6M 生成 token 的 log-prob 完全一致，每步 PPO KL 精确为 0**。rank-32 LoRA 覆盖注意力投影与 MoE 专家，每步合并进基权重、重新量化到 MXFP8 并经 **CUDA IPC** 传给 vLLM。规模：**32 块 GB200**，DAPO-Math-17K，每步 256 条 response。**循环的两遍、双 bank 注意力、DSA top-k 全部对上**（含超过 2048 token top-k 的序列）。
- **接受长度是合成口径**：AL 4.34（K=5）/ 5.02（K=7）来自 SPEED-Bench coding，**不是回放流量上的实测**——原文自己标注了。

## 范式对比

- **对比 11-23 的 GLM-5.4 架构博客**（见 [GLM-5.4 — 循环 Transformer](2026/11-23-glm-5-4-loop-transformer/)）：那篇是**模型侧**（为什么从已训底座改循环、门控怎么防激活爆炸、30B 等参数对照）；这篇是**发布与系统侧**（权重真放出来了、vLLM 怎么把循环塞进现有调度）。**同一模型的两份工程文档，刚好一份讲「为什么」，一份讲「怎么上线」。**
- **对比 Qwen4-35B-A3B（12-04，Apache 2.0）**：那是「开放权重 + 多种运行时（llama.cpp/Ollama/MLX/vLLM/SGLang）当天可用」的端侧路线；GLM-5.4 开放权重**只对大集群有意义**（第三方判断最低 4×GB300 起），**「开放」的受众是服务商而不是开发者笔记本**。
- **对比 MiniMax M4（12-03）**：同样走「非 NVIDIA 硬件」叙事（Ascend 950DT + SSD KV offload）；GLM-5.4 的做法是**同一天给 NVIDIA/AMD MI350X/Ascend/真武 PPU 各自的内核与配方**，是「多平台并行适配」而不是「单一替代硬件押注」。
- **对比 DeepSeek 的 MLA/DSA 血统**：GLM-5.4 用的是 **MLA + DSA 稀疏注意力**（64 heads、kv_lora_rank 512、top-k 2048）；循环层的双 bank 注意力是建在这套稀疏选择之上的**增量改造**，不是新注意力机制。
- **对比「投机解码」的常规用法**：这里 DFlash2 drafter 要吃**跨执行槽的隐藏态**，并且**在分离式部署下由 prefill 实例构建 drafter KV**——**把 drafter 当成了调度对象**，这是分离式推理里较少见的做法。

## 社区评价

- 第三方对**显存门槛**的讨论最集中：有评测指出验证过的服务底线是**4 块 GB300**，MXFP8 权重 + 1M 上下文让个人/小团队基本无缘（situ 的评测标题即「硬件账单随模型一起来」）。
- 对**架构**的评价：循环深度被承认为「用算力换参数」的可行路线，且 **day-0 vLLM 支持被当作「循环架构不再是实验品」的信号**——因为服务栈愿意为它改调度。
- 对**训练闭环**的关注点落在「**零失配 RL**」上：bit 级一致的 log-prob 意味着 looped 模型第一次能进标准 RL 流水线；这条被第三方（fosswire）与硬件适配（AMD/Ascend 配方）并列为「可复用参考」。
- **许可证**：第三方称是**带「大模型托管方需安全审查」条款的定制许可**（本页未列）——属第三方解读，**引用前应回查 HF 仓库的 LICENSE 原文**。

## 可复用的工程经验

1. **循环/共享权重的模型，服务端最优解是「展开成槽位」**。别去复制权重或复制 KV——**把「存储层」与「执行槽」解耦**，第二遍的槽指同一份权重，EPLB/量化/加载各只一次。这条可以直接抄。
2. **让第二遍只多付一个滑动窗口**。第二遍复用了第一遍的 top-k 选择，自己只保留 128 token KV——**循环架构能不能在 1M 上下文下部署，全看这一条**。
3. **合并要在最省的那一维做**。双 bank 注意力在 512 维潜空间合并、上投影只跑一次——**凡是「两次注意力一次输出」的结构，都应把合并点压到投影之前**。
4. **内核融合的收益随并发衰减，要报整张曲线**。1.44×（1 会话）→ 1.16×（16 会话），并且 >128 token/step 就回落——**只报单会话加速比是不诚实的。**
5. **新架构要 day-0 支持，代价是「模型逻辑」与「硬件内核」的边界必须画清楚**。槽位调度/damp gate/index 分组/双 bank 注意力是硬件无关的；换平台只换稀疏 MLA kernel、KV 格式、MoE 路径与融合通信。
6. **投机解码的 drafter 要按「执行槽」而不是「存储层」取隐藏态**。循环层跑两遍时，按层数取数会取错位置——**这类索引错位是新架构落地最典型的坑**。
7. **「零失配 RL」要作为发布项**。`VLLM_BATCH_INVARIANT=1` + 逐 token log-prob 比对（18.6M token 全一致、KL 为 0）是可复用的验收方法；**没有这个，RL 的 off-policy 偏差会被误判成模型能力问题。**
8. **性能口径要自查**。AL 用的是 SPEED-Bench 合成接受长度（非回放流量）——**引用这类吞吐数字时务必连「接受长度怎么来的」一起引**。
