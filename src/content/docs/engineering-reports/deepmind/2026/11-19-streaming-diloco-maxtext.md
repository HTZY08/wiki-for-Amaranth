---
title: Streaming DiLoCo in MaxText — 把"跨城训练"从论文变成一行 config，代价是把同步粒度切到层
date: 2026-11-19
source: "https://developers.googleblog.com/en/distributed-llm-training-across-metros-streaming-diloco-in-maxtext"
---

# Streaming DiLoCo in MaxText

**发布日期：** 2026-11-19（Google Developers Blog）
**来源：** https://developers.googleblog.com/en/distributed-llm-training-across-metros-streaming-diloco-in-maxtext
**作者：** Mohit Khatwani、Chris Zuo、Nova Fallen、Zachary Garrett、Zachary Charles、Alex Shraer、Deepak Patil、Andi Gavrilescu（Google DeepMind / Google Research）
**工程范式：** 不造新模型，改造训练系统——把"同步一次全模型"换成"每步同步一层"，用一个 config flag 把跨数据中心训练的地板从 85 Gbps 降到 1.3 Gbps。

## 设计哲学

约束是物理的，不是算法的。Google 的原话是"physical and cost constraints make scaling a single slice increasingly difficult"——单集群越堆越大这件事，先在供电和造价上撞墙，然后才在网络上撞墙。要往上走，只能把多个 slice 分散到不同数据中心甚至不同城市。

问题是标准数据并行在这种链路上会当场瘫痪：每一步都要做全局梯度 all-reduce，60 秒以上的传输塞不进 6 秒的计算窗口，MFU 直接崩掉，几万张卡坐在那里等数据过窄管子。

DiLoCo（Distributed Low-Communication）的原始想法是降低通信**频次**：分成 M 个 learner，每个本地跑 H 步不通信，每 H 步交换一次权重增量。通信量除以 H，收敛基本不掉。这解决频次，不解决尖峰。

Streaming DiLoCo 解决的是尖峰：既然每 H 步要传整个模型的增量会形成一次大堵车，那就把模型切成 P 个 fragment，在 H 步里每个 fragment 各同步一次。总通信量不变，"一次性传 65.5 GB"变成"每步传 1.0 GB"。

放弃的东西有两样，都很明确：
1. **每步完全一致的参数视图**。learner 之间在 H 步内会各自漂移，靠外层优化器（SGD + Nesterov）把它们拉回同一条轨迹。这是用"近似同步"换"通信可行"。
2. **与数据并行的数值等价**。原文只说"comparable convergence"和"matches the baseline loss"，在 26B–32B、4,000 步的尺度上成立，没有声称在万亿参数、数周训练上等价。

## 关键架构决策

- **注意力机制**：与本工作无关——这是训练系统层的工作，模型侧沿用 Qwen3 / Gemma4 的公开架构做验证载体。
- **MoE 设计**：不设计，但专门测了 MoE 的失效模式。作者担心的正是 MoE 特有的风险：各 learner 独立更新时，expert router 可能各自漂移。这一点用 Qwen3-30B-A3B 和 Gemma4-26B-A4B 做了实测（见下）。
- **训练策略（核心）**：
  - **内层**：每个 learner（通常一个 TPU slice）在本地数据分片上跑标准优化器（典型是 AdamW），连续 H 步。实验中 H = 37–65。
  - **外层**：每 H 步，各 learner 算出"当前权重 − 区间起始全局权重"的 delta，跨网 all-reduce 平均，再用外层优化器（SGD + Nesterov momentum，β=0.9，η_outer 0.3–0.7）更新全局权重，作为下一区间的起点。
  - **碎片化**：P = N_layers + 1。一个 fragment 装所有非 scanned 参数（token embedding、final layer norm、输出 head），其余每个 scanned decoder layer 各占一个 fragment。
  - **错峰同步**：每 Δh = max(1, round(H/P)) 步同步一个 fragment。设 H = P 时 Δh = 1，正好每步一个 fragment。
  - **跨深度交错**：不是按 0、1、2、3 顺序同步，而是 interleaved（Fragment 0 → Layer k → Layer 2k …），保证每轮同步触及不同深度，不会出现"某一段模型长期陈旧、另一段频繁刷新"的不平衡。
  - **embedding 负载均衡**：Fragment 0 因词表维度可能远大于其他 fragment，直接同步会形成单步流量尖峰。做法是把这部分里的大矩阵均分、合并进各层 fragment，剩下的小向量留在 Fragment 0。
- **推理优化**：不适用（训练侧）。但有一个值得记的副作用：因为 P = N_layers + 1，模型越深，每步计算时间越长，而每步通信量固定在 1/P，**深模型反而更容易把通信藏在计算后面**。这是一个随规模变好而不是变坏的 scaling 方向。
- **Post-training**：不涉及。

**实现细节**（这部分才是把论文变成可用系统的关键）：权重增量的同步被下放到 **learner 宿主机的 CPU 上的 M 路分片 syncer worker**。这些 worker 在后台跑 fragment 的分布式 all-reduce，同时 TPU 继续跑内层训练步；算完由各 shard 本地施加外层 Nesterov 更新，再把更新后的 fragment 写回同机的 TPU learner。**没有中心参数服务器**——这一点决定了它不会在规模上被单点带宽卡住。

## 关键结果

全部为 Google 自测，来源为上述博客原文。

**带宽需求（Qwen3-32B, bfloat16, t_step ≈ 6.2 s, P = H = 65 的 roofline 推算）**

| 方法 | 每步跨 slice 传输 | 避免 stall 所需带宽 |
| --- | --- | --- |
| Data Parallel | ~65.5 GB（≈524 Gb） | ≥ ~85 Gbps |
| Vanilla DiLoCo (H=65) | 每 65 步一次 ~65.5 GB | 平均低，但有周期性尖峰 |
| Streaming DiLoCo (P=H=65) | ~1.0 GB / 步 | ~1.3 Gbps |

**实测（2× TPU v5p-32，用 Linux `tc` 限速三种链路状态；Qwen3-32B，64 层，P=65）**

| 链路状态 | Data Parallel | Vanilla DiLoCo | Streaming DiLoCo |
| --- | --- | --- | --- |
| 不限速 | 5.58 s/step | 5.87 s/step | 5.76 s/step |
| 30 Gbit/s | 19.41 s/step | 6.39 s/step | 5.76 s/step |
| 10 Gbit/s | 55.11 s/step | 7.55 s/step | 5.76 s/step |

- 30 Gbit/s 下相对 DP 加速 **3.37×**；10 Gbit/s 下加速 **9.57×**（步时 −89.5%，绝对减少 49.35 s）。
- 不限速时三者基本重合（5.6–5.9 s），说明这不是"任何情况下都更快"的技术，只在高拥塞区段生效。
- 65 步内跨 slice 通信量：**4,258.8 GB → 67.0 GB**，即 64×–65× 降幅。

**收敛（关键的一节）**

- Qwen3-30B-A3B（MoE）与 Gemma4-26B-A4B（MoE），4,000 步：前约 800 步有 warmup 期的调整，之后 Streaming DiLoCo 贴合并略优于 Data Parallel 的 loss 曲线。
- Dense Qwen3-32B（65 fragments）：与同步 DP 基线 loss 匹配，"no degradation in model quality"。
- 稳定性的两个来源写得非常直白：外层 Nesterov momentum 作用在 **fragment 伪梯度**上而不是朴素平均权重；内层优化器"保温"——同步只更新参数，不动各 learner 的 AdamW 一二阶矩，所以 learner 不会在 fragment 同步后丢掉动量。

**可用性**：MaxText v0.2.5（PyPI）、对应 Docker 镜像、GitHub main 分支即日可用。配置就是 `enable_diloco: true` + `enable_streaming_diloco: true` + `num_diloco_fragments`/`diloco_sync_period` 设成 N_layers+1（Qwen3-8B 用 37，Qwen3-30B-A3B 用 49，Qwen3-32B 用 65）+ `dcn_diloco_parallelism`。另外给了 `dcn_bandwidth_limit: "10gbit"`，用 `tc` 在快集群上模拟慢链路——这是很实用的一步，等于让任何人在租第二机房之前先做压力测试。

## 范式对比

- **对 DeepSeek / MiniMax 一派（稀疏注意力 + KV 压缩）**：那边省的是**推理**端的 KV 和算力；这边完全不动模型，省的是**训练**端的网络。两条线不冲突，但在"单位算力产出"这个总账上会互相压制——如果训练侧的地板降到 1.3 Gbps，那么"为了省通信而扭曲架构"的动机就弱一分。
- **对 NVIDIA 阵营的 RDMA/InfiniBand 路线**：Google 的选择是承认单集群有上限，然后改软件去适配烂网络；NVIDIA 系更多是在硬件层把网络修好。前者把成本推给算法和系统，后者推给资本开支。
- **对 Prime Intellect 一类去中心化训练**：同一族方法（DiLoCo 系）。区别在 Google 的验证仍是在自有 TPU 机房内限速模拟，不是真实的跨城异构链路。真实 WAN 的抖动、丢包、不对称带宽，`tc` 模拟不出来，这是最该被外部复现的一点。

## 社区评价

- explainx.ai 的拆解（2026-11-20）抓得最准的一点：**65× 这个数字是 P=H=65 这个设定的产物，不是方法的固有属性**。同步周期更大降得更多，更小降得更少。同时指出三个"未展示"：真实长距离链路、4,000 步以上/32B 以上的规模、以及成本（原文只给时间和流量，不给美元）。
- 有二手摘要称"可在相距数百英里、无需专用光纤的城市间工作"，这个说法在 Google 原文中找不到，属于外部推断，不引用为事实。
- 值得一提的是这条工作本身不新：DiLoCo 论文 2023 年，Streaming DiLoCo 论文 2025 年 1 月。2026-11-19 新增的是 MaxText 原生实现 + CPU syncer 设计 + embedding 负载均衡 + 公开配置配方。

## 可复用的工程经验

1. **先算 roofline，再改代码。** 原文的推理链条是：2|Θ|b / t_bwd 得 85 Gbps → 现实只有 10 Gbps → 所以必须把单步载荷降到 1/65。这个顺序反过来（先写实现再测）通常做不出正确设计。
2. **通信优化的正确单位是"单步载荷"，不是"总量"。** Vanilla DiLoCo 总量已经降了 65×，仍然慢 7.55 s，因为它把 65 步的量攒成一次尖峰。总量和峰值是两个指标，只优化前者只拿到一半收益。
3. **交错比顺序更重要。** 按深度 interleaved 同步 fragment，避免某段参数长期停在旧值。这条在任何分片同步的系统里都通用（分片 checkpoint、分片 all-gather 同理）。
4. **大对象的负载均衡要单独做。** embedding 比单层参数大一个量级，不拆开就会在它同步的那一步造出新的尖峰——总量降了，峰值没降。
5. **把优化器状态"保温"。** 只同步参数、保留各 learner 的 AdamW 矩估计，是低通信训练不掉点最容易忽略的一条。丢掉矩估计等于每次同步都重启动量。
6. **给一个模拟开关。** `dcn_bandwidth_limit` 这种"在快集群上模拟慢链路"的能力，应该成为分布式训练框架的标配——它把"要不要租第二个机房"从几百万的决策变成半小时的实验。
7. **别把 vendor benchmark 当承诺。** 这里的 9.57× 是 30B 级、4,000 步、限速模拟下的数字。上生产前必须自己复现，尤其是收敛这一项。

## 未披露 / 不适用

- 真实跨城链路（含抖动、丢包、非对称带宽）的表现：原文未展示。
- 4,000 步以上的长期收敛：原文未展示。
- 万亿参数级模型：原文未展示。
- 成本对比（美元）：原文未给。
