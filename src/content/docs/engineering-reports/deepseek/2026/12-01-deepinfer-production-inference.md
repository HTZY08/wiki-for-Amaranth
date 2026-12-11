---
title: DeepInfer — 把生产推理栈连同数字一起开源：一个集群每天 155 万亿 token，算力账直接以「每卡每小时营收」为单位
date: 2026-12-01
source: "https://github.com/deepseek-ai/DeepInfer"
---

# DeepInfer：DeepSeek V4.1-Flash 的生产推理系统

**发布日期：** 2026-12-01（GitHub 提交 `update: inference runtime, dependencies and docs`，2026-12-01T11:03Z；仓库 2026-10-16 首建，当时只有离线推理；部署 Q&A 文档随此次更新上线，最后一次更新 2026-12-10）
**来源：** 仓库 https://github.com/deepseek-ai/DeepInfer （Apache-2.0）｜部署 Q&A https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md ｜配套开源 https://github.com/deepseek-ai/deepseek-recipe
**工程范式：** 不写论文，直接开源跑着真流量的代码，并把经济指标写进 README——「单集群每天 155 万亿 token，错峰价下每加速器小时营收 $17.6（950DT-PC16 UBL128）/ $47.5（SM100）」。这是把推理系统当产品成本表公开，而不是当性能秀。

## 设计哲学

Q&A 开头一句就是立场：**模型定义上限，把这个能力以合理成本服务给海量用户，才是推理框架要解决的核心问题**。然后给了三条自设目标：

1. **支持多厂商加速器**，并在每家的硬件上都把性能吃满。
2. **按商用硬件组织 prefill 与 decode**：普通 8 卡机跑 prefill，普通 64–128 卡 supernode 跑 decode，计算、通信、调度全按两阶段的负载特征分别设计。
3. **KV cache 保留超过 72 小时**，提高上下文复用窗口；同时承认长保留带来的容量与管理开销。

第三条是整个系统的题眼。报告给的理由很朴素：agent 流量的 72 小时 TTL **跨过了周末**，可以让下周工作日的请求复用缓存。这不是「缓存越长越好」的浪漫，是按生产环境实测的前缀复用间隔反推出来的。

**放弃的东西**（Q&A 明确列出）：

1. **放弃 TP 与 CP**。TP 通信开销高；CP 会把长序列切到多卡降低尾部 TTFT，但实测端到端比 DP **慢至多 5%**，而且倾向恶化专家并行负载均衡，还引入 kernel/通信/CPU 开销。前提是 V4.1 在完全缓存未命中时尾部 TTFT 也可接受——先承认问题不够痛，才敢不用药。
2. **放弃前缀亲和路由**。块 KV cache 不放本地内存，而放专用 3FS 存储集群，让任何 prefill 机都能命中任何前缀——否则「前缀亲和」与「负载均衡」会互相打架。
3. **放弃 decode 阶段的 KV offload**。decode 不受缓存容量约束，所以不做卸载，也不用 Hi-Sparse；但 decode 产生的 KV 仍然写盘，纯粹为了提高后续命中率。
4. **放弃「一次把所有组件开完」**。开源版明确不含：KV cache 系统、VE/Prefill/Decode 分离（引擎侧大部分已实现）、DP 副本间负载均衡。KV 管理与负载均衡和内部基建强耦合，未开源，只给了一篇知乎架构文。

## 关键架构决策

**整体形态**：E/P/D 分离（Vision Encoder / Prefill / Decode）+ 专用存储节点。TTFT 与 TBT 分阶段独立控制。

**并行策略**（这是全文最反直觉的一段）：

- Prefill：**EP2–8 / DP2–8，取 HBM 允许的最小值**。理由是 prefill 每专家 batch 已经够大，小 DP/EP 组反而同时改善数据并行与专家并行负载均衡，并减少 NVLink 流量。
- Decode：**EP64–128 / DP64–128（Wide-EP），取 GPU 允许的最大值**。Wide-EP 大幅降低 MoE 专家部分的每步访存，配合 EPLB 直接抬 TPS。
- 注意力用 DP，且 **#DP = #EP**。

**专家并行负载均衡（EPLB）**：每卡除负责的专家外，额外持有若干「冗余专家」作为热点专家副本；按最近 N 步的专家负载，每 M 步重排专家到卡，权重通过 NVLink `symm_mem` 在组内 shuffle。

- Prefill：起始 4 个冗余专家/卡（向上取整使专家总数是 `ep_size` 的倍数）、100 步统计窗、每 1,000 步重排；实测 `moe_lb`（最慢 rank / 均值）= **1.074（EP4DP4）/ 1.045（EP2DP2）**。
- Decode：起始 1 个冗余专家/卡（EP64 取整后为 7 专家/卡，不含共享专家）、1,000 步统计窗、每 10,000 步重排；实测 `moe_lb` = **1.090**。

**数据并行负载均衡**：

- Prefill LB 用**拉取式**：请求按总上下文长度分四档（<16K / 16–64K / 64–256K / ≥256K），各档分配的引擎数按上一轮算力配额需求动态重分配；跨 DP 组按剩余算力配额拉活，**不做前缀亲和**；单卡内不定长 chunk，而是用拟合的二次成本模型 `cost(q, c)`（q=序列 token 数，c=已算前缀长度）反解：给定每步纳秒级时间预算 `compute_quota_limit`，解出在 32,768 token 上限内最大且刚好用完预算的 q，预算再由 DP 组内 all-reduce MIN 收紧。
- Decode LB 用**派发式**（需要全局视角）：同时平衡「请求数」（决定每步 batch）与「KV 总长度」（决定注意力代价）两个维度——短请求给「并发低但 KV 总长」的卡，长请求给「KV 总长短」的卡。
- 效果：**达到完美均衡离线段约 80%**。

**KV cache 分层**（这是最有工程价值的部分）：

- **块 KV cache（主 KV + indexer K）**：放专用 3FS 存储集群，不进本地内存。收益有三：任意 prefill 机可命中任意前缀；存储扩容与计算扩容解耦；KV 不受计算节点故障影响（计算节点故障率比存储节点高一个数量级以上）。
- **SWA KV cache**：放本地主机内存的 state cache，按序列占一个固定 `StateBlock`，切成「存储区 [SWA] / 丢弃区 [YOCO consumer SWA + 压缩边界累加器]」。V4.1 存前 20 层，格式 MXFP8、**528 B/token**，每序列 `20 × 134 × 528 = 1,415,040 B`。只存 128 token 整数倍位置；块内预填充中途不存，只在最后一个 chunk 存；跨机命中靠 Entrypoint 内存目录 + 400G VLAN 回拉。
- **3FS**：约 **100 PiB** SSD 容量；10+2 纠删码，同时容忍 2 个节点故障；读请求打给组内全部 11 个节点，任意 10 个返回即可解码；每节点一个 GC Worker 按 LRU 回收。
- **TTL**：agent 流量 3 天，chatbot 流量 7 天。实测 3 天 TTL 会让 chatbot 命中率损失 **0.5%–1%**——所以 chatbot 给到 7 天，因为它的长尾「少量 KV 被读很多次」，丢了代价更大。
- **开销重叠**：匹配（hash 链前缀匹配，仅元数据）无法隐藏，因为命中长度必须在路由前知道；取 KV 在独立进程异步搬到主机共享内存；换入（shared→HBM）在引擎线程内做，逐层 H2D 与前向计算重叠，且因为 CUDA copy engine 对细粒度块拷贝表现差，改用 **GDR + RDMA NIC 打满 PCIe 而不占 SM**。

**SWA 有界重放（bounded replay）**：只重算最近 128 token，并把注意力窗截断在重放段内（位置 i 只对 `max(s, i−127)…i` 计算），得到近似 SWA KV——重算代价变成**与上下文长度和层数无关的常数**。两个用法：编码器侧（SWA 缺失时重算命中前缀末 128 token）、解码器侧（CED 架构下精确重建需要把最后 2,560 token 过 20 个 decoder 层；只重算 128 token 后**预填充总算力近乎减半**，该结果只用于 decode，不进前缀缓存）。命中策略：命中长度由块 KV 决定，末块是否重算由 SWA 决定，SWA 缺失就退一个块；输入长度 L 的最大命中为 **L − 134**（128 窗 + 6 token 投机回溯）。README 里对应开关 `DEEPINFER_YOCO_PREFILL_TRUNCATION_MODE=compact`、`DEEPINFER_YOCO_PREFILL_KEEP_TOKENS=140`。

**低精度**：主 KV 用 per-16、e4m3（类似 NVFP4 但去掉 global scale）；indexer KV 用 per-32、ue8m0、MXFP4；MoE 路由专家权重用 per-32、ue8m0、MXFP4。

**投机解码**：DSpark + 置信度调度验证，draft 长度默认 5（`DEEPINFER_USE_NEXTN_DECODE`）。

**确定性与可复现**：batch-invariant 推理（不同 batch 组成结果一致）与确定性采样在 NVIDIA 与 Ascend 上都支持——这条在 2026 年已经是评测可信度的基础设施，不是锦上添花。

**Engram**：独立并行组 ENP，按词表维切分；GPU 上词表放主机内存、每 rank 只持 `1/ENP` 分片并注册 RDMA 读，前向开始时一个 kernel 发单边 RDMA 把数据在后台搬进显存，scales 小到留在显存走 NVLink；NPU 上暂不支持 CPU offload，全留 NPU 内存。

**最小部署单元**：1P+1D 可部署，但推荐 decode 用 EP64+，所以最小「高效」单元是 **64 卡 prefill + 64 卡 decode**，P:D ≈ 1:1。

## 关键结果

- **单集群每天 155 万亿 token**（原文：A single cluster currently serves 155 trillion tokens per day）。
- **错峰价下每加速器小时营收**：950DT-PC16 UBL128 = **$17.6**；SM100 = **$47.5**。这是把「每卡经济产出」直接当指标，而不是报吞吐曲线。
- **负载均衡达成度**：约完美均衡离线基准的 **80%**。
- **EPLB 均衡质量**：prefill `moe_lb` 1.045–1.074；decode 1.090。
- **benchmark 配置**（可复现口径）：SM100 用 4 卡 prefill + 64 卡 decode；Ascend 950 用 8 NPU prefill + 64 NPU decode；各自在单个 scale-up 域内。
- **存储配比**：每个 KV 存储服务器建议 20 × 30.73 TB SSD，≥40 GB/s 读、5 GB/s 写；按每在线 GPU 约 **14.4 TB 逻辑容量**配比（物理容量更大）。
- **跨机房**：因 V4.1 KV 压缩充分，P/D 拆到不同数据中心技术上可行，预算约 **每 8 卡 400 Gbps** 互联带宽；实际部署在相邻机房。
- **Ascend 950DT 侧的具体优化**（README News，2026-11-28）：融合注意力、Mega Gate、Mega-MHC、FP8 einsum 输出、原生 DeepSelect、batch-invariant、确定性采样；EPLB 专家 shuffle 用 UDMA；KV cache 用 hugepages 分配。
- 原文**未**在仓库中给出具体的 TTFT / TPS 数字表，只有 Pareto 曲线图（prefill 非缓存输入吞吐 vs 延迟，decode 输出吞吐 vs 每用户速度）。第三方媒体转述过 P50 TTFT 277 ms、138 token/s 等数值，**未在 README / Q&A 中找到一手出处，不采信**。

## 范式对比

- **对 vLLM / SGLang**：DeepInfer 自述「最初主要基于 vLLM 构建，受 SGLang 与 TensorRT-LLM 启发」。但方向相反：vLLM 追求通用性与易用，DeepInfer 是**单模型、单业务、深度定制**——只为 DeepSeek-V4.1-Flash 服务，把 batch-invariant、确定性采样、EPLB、SWA 有界重放这些「通用框架不敢默认开」的东西全部默认化。
- **对 MiniMax**：MiniMax 这一周的工程报告在**训练/推理的模型侧**（M4 的 MSA2 + SSD KV）与 **agent 壳侧**（12-08 的 harness 报告）下注；DeepSeek 下注在**服务化系统**——同样的算力约束叙事，一个往架构里塞，一个往调度与存储里塞。两家的 M4 / V4.1-Flash 都被 MiniMax 的 harness 报告当作对照模型跑过。
- **对 Google / AWS 的推理栈**：那两家不发这类账本。DeepSeek 把「每卡每小时营收」写进 README，等于把推理系统的经济性公开成一个可比较的量。
- **对 Ascend 生态**：CANN 9.3、原生 DeepSelect、UDMA 版 EPLB、hugepage KV——不是「跑通」，是针对 NPU 重写热点 kernel（融合注意力、Mega Gate/MHC、FP8 einsum 输出）。开源生产代码在国产卡上，这件事本身比性能数字更值得记。

## 社区评价

- 12 月 1–3 日多家媒体与聚合站报道了 Ascend 950DT 开源与营收数字（CASRAI、SCMP 转述、DigIntoAI、explainx 等）。explainx 明确提醒：**这些延迟与营收数字属于 DeepSeek 口径的转述，不是独立 benchmark**。
- 未检索到可核实的 HN / Reddit 深度技术讨论。这一条要等社区真正把 64+64 卡的配置跑起来才会有。

## 可复用的工程经验

1. **并行度分段取极值**：prefill 取**最小**可用 EP/DP（改善均衡、降 NVLink 流量），decode 取**最大**（降每步专家访存）。中间值通常两边都不占优。
2. **先证明「不用」是安全的，再不用**。不用 CP 的前提是「完全缓存未命中时尾部 TTFT 仍可接受」，不用 TP 的前提是「模型装得下且 SLA 能满足」。这些是条件性决策，不是教条。
3. **把 KV 放专用存储集群，而不是本地内存**，可以让「任意机器命中任意前缀」，从而取消前缀亲和路由——路由策略与缓存策略就此解耦。代价是 400G 级网络与 3FS 这类高可用文件系统。
4. **TTL 按业务长尾定，不按平均值定**。chatbot 7 天 vs agent 3 天，差在「少量 KV 被读很多次」；3 天 TTL 对 chatbot 的命中率损失已达 0.5%–1%。72 小时还有个副作用：跨周末，周一的请求能复用。
5. **细粒度拷贝别用 copy engine**。KV 块换入用 GDR + RDMA NIC 打满 PCIe，不占 SM；CUDA copy engine 在细粒度块上表现差。
6. **重算代价可以做成常数**：只要接受近似（只重放最近一个窗口），SWA 重建就不随上下文长度和层数增长；解码器侧这一招能近乎砍半预填充算力。
7. **batch-invariant + 确定性采样要默认开**，否则同一条请求换 batch 组成就变结果，线上问题和评测结果都对不上。
8. **开源时把「没开源的边界」写清楚**（KV cache、P/D 分离、DP LB 未含），比假装完整更有用——照着 README 部署的人不会在扩容时才发现缺件。
