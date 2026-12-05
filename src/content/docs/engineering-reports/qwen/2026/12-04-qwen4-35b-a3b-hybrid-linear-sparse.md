---
title: Qwen4-35B-A3B — 把「1M 上下文」从旗舰特权变成单卡默认：30 层线性注意力 + 10 层稀疏注意力
date: 2026-12-04
source: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
---

# Qwen4-35B-A3B：Qwen4 系列首个开源权重模型

**发布日期：** 2026-12-04（权重仓库 12-03 02:45 UTC 先行开放，官方公告与模型卡 12-04 更新）
**来源：** 模型卡 https://huggingface.co/Qwen/Qwen4-35B-A3B ｜ 服务侧实测 https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b
**工程范式：** 不做「小号旗舰」，做「旗舰架构的下沉发行版」。Qwen4-Max 的超稀疏骨架原封不动搬到 35B，用一个 3:1 的 Gated DeltaNet : Qwen Sparse Attention 混合把 1M 上下文的 KV 缓存从 80 GiB 压到 8 GiB——代价是承认「35B」是市场口径，实际要按 57B 规划内存，且训练数据与训练代码不随权重发布。

## 设计哲学

Qwen 这次没有从零设计一个小模型，而是把 Qwen3.8-Flash-Next 的架构（社区已经在本地部署里跑了大半年）直接推进到 Qwen4-Max，再原样缩下来。模型卡写得很直白：社区先在 Qwen3.8-Flash-Next 上「以惊人的创造力」把 Qwen4 架构用开了，Qwen 随后把同一套架构推到 Qwen4-Max，现在把它开放给所有人。

真正的约束不是参数量，是**部署面的显存算术**。1M 上下文如果按常规做法（40 层全注意力 + BF16 KV），单是缓存就要 80 GiB——这已经超过单张卡，等于把 1M 上下文锁死在多卡旗舰里。要让它变成「单卡默认」，只有两条路：压缩 KV，或者让大部分层根本不保留 KV。Qwen 选了后者作为主结构，前者作为量化补充。

**放弃的东西**（原文可查）：

1. **放弃「35B 就是 35B」的直白命名**。模型卡自己写明：35B 主参数 + 20B n-gram 嵌入 + 2B MTP，Hugging Face 仓库元数据统计存储参数约 56.8B。买卡之前必须按 57B 算，不然显存会翻车。
2. **放弃训练透明度**。权重 Apache 2.0 开放，但训练数据与训练代码不在此次发布范围内。
3. **放弃「小模型低推理成本=低成本任务」的默认叙事**。模型卡专门提醒：在多轮 agent 任务里，降低 reasoning_effort 不一定缩短总时长——单轮变快但分析不足、失败变多、重试变多，总延迟和 token 消耗反而上升。

## 关键架构决策

**层布局：3 线性 : 1 稀疏。** 40 层 = 10 个块，每块是 3 ×（Gated DeltaNet → MoE）+ 1 ×（Qwen Sparse Attention → MoE）。原文结构串写为 `10 × (3 × (Gated DeltaNet → MoE) → 1 × (Qwen Sparse Attention → MoE))`。

- **Gated DeltaNet（30 层）**：线性注意力，把上下文压进固定大小的状态，**不留 KV 缓存**。32 个 V 头、16 个 QK 头、头维 128。
- **Qwen Sparse Attention（10 层）**：唯一保留 KV 的地方。16 个 Q 头、2 个 KV 头、头维 256、RoPE 维 64。索引器是 MQA 结构（4 query 头 + 1 共享 key 头，头维 128），按 4-token 的块打分，每 token 只 attend top-512 块（2048 token）+ 当前未满块。
- **为什么要留 10 层全注意力**：线性注意力的固定状态在精确检索上是近似的，稀疏注意力层提供「能被显式索引回来的历史」。这是混合架构的通行权衡——不是所有层都需要精确检索，但一层都不要会掉召回。

**MoE 与稀疏度**：256 个路由专家，每 token 激活 8 个 + 1 个共享专家，专家中间维 512。激活率约 3/35。

**n-gram 嵌入表（20B）**：在第 2 层，对哈希后的 bigram/trigram 查一张 20B 参数的表（10,000,000 条），再经门控投影 + 短卷积折回残差。每个 token 只读几行。这是「用查表换掉一部分算力」的设计——提升质量但几乎不加算力，代价是显存里多一张表，vLLM 的做法是把它放主机内存（FP8 精度下这张表本来要占 20.5 GB 显存）。

**Gated residual**：残差是 4 路流，每个注意力和 MoE 子层外围有一个 rank-256 的门把 4 路混进输入、写回输出。

**MTP**：1 层，多步训练，每个解码步提 3 个 draft token 给主模型验证。vLLM 实测单请求下平均 2.25 个被接受。

**推理优化（第三方实测，非厂商原文）**：vLLM 首日支持报告，FP8 checkpoint 由 39.7 GB 模型 + 20.5 GB n-gram 表组成；BF16 是 72.7 GB + 41 GB。NVFP4 KV 缓存比 BF16 小 3.6 倍，配合 Gated DeltaNet，1M 上下文只需 8 GiB 缓存。单张 B300、FP8、单请求：514 tok/s，P50 TPOT 1.91 ms，P50 TTFT 46 ms；4 并发时 336 tok/s/请求。

**Post-training**：Qwen 未在模型卡披露具体 RL 算法或 reward 设计。模型卡只披露了推理侧的 thinking 控制面：`reasoning_effort` 四档（xhigh/high/low/off），默认 high，另有 `preserve_thinking` 保留前轮思考。原文未公开具体数字的部分，一律不补。

## 关键结果

模型卡列出的基准，来源分三类，必须分开读：

- **引自 Artificial Analysis**：Terminal Bench 4.1、FrontierCode-AA 2.0、AA-Briefcase v1.1、AutomationBench-AA。
- **引自 Mercor 榜单**：APEX-Agents v1.1。
- **Qwen 自建**：Work360（面向工业与专业工作流的内部基准）、ChartoGraphy。

Qwen 的定性表述：超越 dense 的 Qwen3.8-27B，以约三分之一的体量追平 Qwen3.8-Flash-Next。Hugging Face 页面侧边栏的评测小组件显示 DeepSWE 61.8、GPQA Diamond 86.9（HF 平台评测聚合，非模型卡正文数字）。**模型卡正文未给出逐项 benchmark 数值表**，第三方媒体转述的「$0.06/$0.36 每百万 token」是 Artificial Analysis 的标价记录，Qwen 官方博客未标注价格，此处不当作官方定价。

## 范式对比

- **vs Qwen4-Max（同门旗舰）**：同一架构，Max 是 2.4T 主干 / 71B 激活 + 328B n-gram 嵌入、API-only；35B-A3B 是开放权重版，把「能不能下载」当作产品差异化而不是能力差异化。这是 Qwen 一贯的双轨：旗舰吃闭源溢价，同架构小号吃生态。
- **vs MiniMax M4（同期开源旗舰）**：M4 走的是「全部 68 层都用稀疏注意力 + KV 卸载到 SSD」的重系统路线，用软硬协同把 2.74T 塞进 HBM 只有 GB300 一半的国产卡；Qwen4 走的是「大部分层不要 KV」的轻架构路线。两者的赌注方向不同：M4 赌存储层级调度，Qwen4 赌注意力层数配比。
- **vs Kimi K3.1 Pro / GLM-5.4**：那两家这一代把「长程 agent + 1M 上下文」放在旗舰闭源位；Qwen 把 1M 上下文做成 35B 开源档的默认配置，打的是本地部署和自托管场景。

## 社区评价

首日生态支持是这次发布最硬的信号：vLLM、SGLang、llama.cpp、Ollama、Transformers、Unsloth、MLX 同步上线，阿里自研的 TokenSpeed 也在列。中文社区最集中的讨论点是「名为 35B 实藏 57B」——即参数量口径与实际显存需求不符，以及「35B 一台 16G 卡能不能跑」。vLLM 的 day-0 报告给了明确答案：FP8 是 39.7 GB 模型，单卡 16GB 不可能装完整精度，量化后另算。原文未收录官方对参数量口径争议的回应。

## 可复用的工程经验

1. **长上下文的成本主要在层配比，不在压缩算法**。40 层里只留 10 层带 KV，就把 1M 上下文的缓存从 80 GiB 打到 8 GiB（vLLM 实测）。做长上下文服务时，先问「哪些层真的需要精确检索」，而不是先上更激进的量化。
2. **大嵌入表放主机内存**。20B 的 n-gram 表放显存要 20.5 GB，放 pinned host memory 只牺牲一点带宽——vLLM 用旁路 stream 在上一层计算时预取。凡是「每 token 只读几行」的大表，都可以这么搬。
3. **小激活模型的服务瓶颈不在矩阵乘，在调度**。3B 激活下单次解码只有约 4 ms，CPU 间隔、kernel 启动间隙、采样都显形。对应手段：把 MTP 后两步 replay 成一张 CUDA graph、把 top-k/top-p 掩码拆到多个 SM、用 PDL 重叠依赖 kernel。
4. **RL 与推理的 bit 级一致性是可选的性能税**。vLLM 实测：关掉 batch invariance，rollout 与 trainer 有 97.8% token 分叉；打开后 0/682,536 不一致，代价是 rollout 吞吐降到 92.7%。需要训练稳定复现的团队，这个 7% 该买。
5. **发布顺序可以当信号读**：仓库先开、公告后发（12-03 建仓，12-04 公告），意味着权重就绪早于传播节奏。追踪模型发布的人应该盯 HF 仓库创建时间，不是盯博客。
