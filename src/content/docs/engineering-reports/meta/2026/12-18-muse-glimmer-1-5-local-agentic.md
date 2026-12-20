---
title: "Muse Glimmer 1.5 — 30B dense 停在 22 GiB：用 4-bit KV 把 1M 上下文塞进 32GB 内存，并把「少用 token」写成和分数同级的目标"
date: 2026-12-18
source: "https://research.meta.ai/blog/muse-glimmer-1-5"
---

# Muse Glimmer 1.5：本地 agent 模型的账本（显存 / token / 上下文）比分数更能说明路线

**发布日期：** 2026-12-18
**来源：** https://research.meta.ai/blog/muse-glimmer-1-5
**工程范式：** **架构不换、只换权重和编码器**（原文：`same efficient architecture as Muse Glimmer 1.0`），把全部工程量压在**三个可数的账目**上：权重+KV 的 **GiB 数**、**1M 上下文**、**跑完一整套评测用了多少 output token**。这张表里唯一进入「帕累托前沿」的维度是 **AA Intelligence Index vs. Output Tokens**（34 分 / 88.65M tokens），不是裸分。

## 设计哲学

**核心约束：全精度 30B 要 55GB 以上的内存，而消费级显卡只有 24GB。** 这是原文自己给的起点（1.0 叙事里同一条：`At full precision, a 30-billion parameter model would require over 55 GB of memory`）。所以它不是「训更强的模型」，是**在固定显存里同时装下权重、KV cache、视觉编码器和投机解码草稿模型**。

**换掉的东西：**
- **换成 dense 而不是 MoE**：MoE 省激活不算省显存，30B dense 的目标是「一次性全装进卡」。原文不在这句上辩论，直接用数值说话（约 22 GiB）。
- **换成「token 效率」当一等指标**：`Muse Glimmer 1.5 doesn't just generate tokens quickly, it also needs fewer tokens to solve tasks.` —— 主图不是分数柱状图，是**分数 × 输出 token 的散点**，并把「更少 token 换更高分」定义为前沿方向。
- **放弃的东西**：**不追总参数**。同表对比对象里有 Qwen4-35B-A3B、Kimi K3.1 Pro、DeepSeek V4.1 Flash、Mistral 5 Nano 等——它在「30B 这一档」争夺位置，不参与 1T 以上的比大小。

## 关键架构决策

（架构描述取自 Meta 开发者文档 dev.meta.ai/docs/muse-glimmer，博客正文只强调「同架构、新权重」）

- **注意力**：**52 层 decoder**，滑动窗口注意力与 **13 层 full attention** 混排；**只有 full-attention 层为全上下文保留 KV cache**。这是「1M 上下文还能塞进 32GB」的第一个来源——把长上下文的 KV 成本砍到只剩部分层。
- **KV 量化**：**4-bit KV cache**。原文写得很直接：`With 4-bit KV-cache quantization, 32 GB of RAM is enough for a million tokens of context`。
- **权重用量化三档**：BF16 / **INT4** / **NVFP4**；每档各配一个 **DFlash-2** 投机解码草稿模型（`one DFlash2 draft model per checkpoint`）。
  - INT4（面向 Apple Silicon、pre-Blackwell NVIDIA、AMD/Intel GPU、CPU）：**权重 + 1M KV ≈ 22.1 GiB**，**退化 2.0%**（口径：16 个基准的准确率均值）。
  - NVFP4（面向 Blackwell+，如 RTX 50 系）：**≈ 21.8 GiB**，**退化 1.3%**。
  - 两档都**不含** runtime 计算/激活缓冲（约 **2.5–3.5 GiB**）；脚注：**24 GiB 卡可跑 512K 上下文**，1M 需要把视觉编码器 offload 到 CPU。
- **上下文 / 模态**：**1,048,576 tokens**（1.0 默认 128K）；输入 **文本 + 图像 + 视频**，输出文本。**视频输入是 1.5 相对 1.0 的主要能力增量**（1.0 只有 text + image）。
- **姿态**：保留 **low → xhigh 的可调推理档位**；沿用 1.0 的 scaffold / harness 兼容性。
- **蒸馏来源**：**1.5 从 Muse Wonder 蒸馏**（1.0 从 Muse Spark 蒸馏）——**换老师比换架构带来的提升大得多**（见下：DeepSWE 4.4 → 74.1）。
- **推理引擎开源**：`muse-inference` 以开源包发布（PyTorch + ExecuTorch + Helion），另支持 llama.cpp / ExecuTorch / vLLM / SGLang / TorchTitan。

## 关键结果

（全部为 Meta 自报；xhigh 档成绩，括号内为 Muse Glimmer 1.0 (high)）

**Agent 任务**
- AA-Briefcase v1.1 **Elo 1,547**（480）
- AutomationBench-AA **65.0**（6.8）
- ALE v1.1 **39.7**（13.2）
- GDP.pdf-AA **26.8**（10.0）
- Terminal-Bench-Science 0.1-AA **18.1**（0.0）

**Coding**
- DeepSWE v1.1 **74.1**（4.4）
- FrontierCode-AA 2.0 **26.2**（1.3）
- Terminal-Bench 4.1-AA **34.9**（0.5）

**多模态 / 长上下文**
- OSWorld v2.1 **32.1**（1.9）
- Chartography（原始 / 带 Python）**29.8 / 78.0**（13.0 / 13.5）
- VideoMME v2 **66.0**（52.3，1.0 仅图像输入）
- ScreenSpot Pro（原始 / 带 Python）**72.6 / 83.9** —— **这一项落后于同表的 Inkling 2 Mini（76.5 / 87.7）**，是原文表里少数非第一的格子。

**推理 / 多语**
- HLE Diamond-AA **24.7**（9.1）
- MLCR-AA **23.3**
- Omnilingual GAIA en / non-en **84.0 / 73.0**
- AA-Omniscience v1.1 **−5.9** —— 这一格**同表最好的是 Qwen4-35B-A3B（2.0）**，Glimmer 1.5 为负分，原文未做解释。

**效率（这篇真正的卖点）**
- Artificial Analysis Intelligence Index v5.0.2：**34 分 / 88.65M 输出 tokens（xhigh）**，在「15 个开放权重模型」的分数-输出token 散点图上被标为帕累托前沿。
- 吞吐（token/s，按输入长度 128 → 128K；NVFP4/RTX 5090）：**4.0K / 10.4K（512）/ 12.9K（2K）/ 11.6K（8K）/ 10.0K（32K）/ 6.8K（128K）**；INT4：**5.4K / 8.5K / 9.7K / 8.8K / 7.8K / 5.4K**；A100：3.2K → 5.4K（峰值在 2K）→ 3.4K（128K）。
- 安全：按 **Meta Superintelligence Scaling Framework** 评估，达到发布阈值，细节在 model card。

## 范式对比

- **对比 Mistral 5 Nano / Flash（12-17，前一天）**：同一天区间、同一主张——**用激活参数/显存给「单位美元智能」定价**。Mistral 用 MoE **95B 总参 / 7B 激活** 打单张 Hopper；Meta 用 **30B dense + 4-bit KV** 打单张消费卡。**两家都不谈总参数榜。**
- **对比 Qwen4-35B-A3B（12-04）**：Qwen 走 **MoE + 35B/3B 激活 + 1M 上下文**，靠 N-gram 嵌入表和 MTP 模块扩容量；Meta 走 dense + KV 量化。**MoE 与 dense 在「本地可跑」这个约束下给出了两条不同的帕累托曲线**，且原文表格里两家互有胜负（AA-Omniscience Qwen 赢，ScreenSpot 上 Glimmer 领先 Qwen4-35B-A3B）。
- **对比自家 Muse Ember 1.1（12-08）**：Ember 是「把长上下文的成本曲线压平」的云端路线；Glimmer 1.5 是同一目标在**单卡本地**的实现。**Meta 现在是一条价格线两个端点：Ember（API）+ Glimmer（本地）。**
- **对比封闭前沿（GPT-6.3 Astra / Opus 5.5 / Gemini Helium）**：完全不在一个参数档，但原文所有对照表的对手都是**开放权重模型**——**它的竞争场是开放权重，不是 API 榜。**
- **对比自家 1.0（8-10 发布）**：架构不变、老师换人（Spark → Wonder）、上下文 128K → 1M、模态加视频，DeepSWE 4.4 → 74.1。**四个月里提升几乎全部来自蒸馏老师与后训练数据，不是架构。**

## 社区评价

未取得可核查的 HN / Reddit 原帖。第三方报道（ai-tldr、ai.info、llmlearner）高度一致地抓三件事：**30B dense、单张消费 GPU、1M 上下文 / 32GB RAM**；并普遍标注其分数为厂商自报。有一条值得记的二手观察（IdeaBosque）：1.0 的 agent 分数低得异常（4.4），1.5 的 74.1 更像是**换了蒸馏老师后的重新对齐**，而不是增量改进——这篇博客没有解释这个跳跃。

## 可复用的工程经验

1. **把「跑完评测用了多少 token」和分数并排画**。这不是营销图，是**成本口径**——同分不同 token 的模型在长 agent 循环里差的是几十倍的账单。
2. **量化的退化用「16 个基准的均值」报，别只报一个基准**。原文：INT4 2.0%、NVFP4 1.3%，并写明测量方法。**报方法比报数字重要。**
3. **显存账要算全**：权重 + 1M KV + 视觉编码器 + 草稿模型 + runtime buffer（2.5–3.5 GiB）。**只报权重体积是骗自己**——24 GiB 卡按脚注只能 512K，1M 要 offload 视觉编码器。
4. **「只让部分层保留全上下文 KV」是长上下文的廉价杠杆**：52 层里只有 13 层 full attention 存全量 KV。**每多一步 QC 要注意：这个技巧同样会限制远距离检索的上限**（原文未就此给消融）。
5. **同架构换代时，先换蒸馏老师再动参数**：1.0 → 1.5 的分数跃迁证明「老师 + 后训练数据」的边际收益远大于改层数。
6. **开源推理引擎和开源权重一起发**（muse-inference）：**本地部署的体验下限由引擎决定，不由权重决定**——不配套引擎，权重就是一堆需要自己调环境的东西。
