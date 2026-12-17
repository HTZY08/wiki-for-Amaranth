---
title: "MiniMax M4 的 RL 与 MOPD — 3T 参数 FP4 自采样循环里，算法只剩三行，天花板在算子对齐和优化器 ε 上"
date: 2026-12-16
source: "https://www.minimax.io/blog/m4-rl-mopd"
---

# MiniMax M4 后训练：算法很简单，是数值栈在决定上限

**发布日期：** 2026-12-16
**来源：** https://www.minimax.io/blog/m4-rl-mopd （MiniMax Research，M4 技术报告之后的方法篇；上一篇 Forge 讲系统侧）
**工程范式：** 把「算法」和「数值噪声」拆成两个可分别归因的层——**算法的复杂度被封顶（三行公式），剩下的天花板全部交给算子栈一致性和优化器超参**。文中明确指出：训练曲线上看着像 objective 设计错了或数据脏了的异常，往往追下去是数值偏差或长尾 rollout 噪声。

## 设计哲学

**核心约束是两个：post-training 的计算几乎全花在独立专家的探索上，而专家的迭代速度彼此不同步；以及 RL 用的是 FP4。**

第一条约束推出的架构选择是**两段式**：从同一个 SFT checkpoint 出发，按能力轨道并行训练专用专家（主要是 RL，部分轨道 RFT），再用 **MOPD（Multi-Teacher On-Policy Distillation）** 把专家压成一个学生模型。官方给的理由不止一条，主因是**迭代速度解耦**：

- 不同 agent 垂直领域的数据策展、环境稳定性、verifier 质量成熟节奏不同；
- 如果所有轨道共享一个 RL job，「一个坏掉的 sandbox 或一个 reward exploit 会卡住整条 run」，新就绪的领域也没法中途加入；
- 拆成独立专家后，各轨道按自己的排期迭代调试，MOPD 分阶段把增益折进去：强专家替换旧版本、新验证的轨道进下一轮、合并后的学生成为下一轮更好的起点。

**28 个专家**是最终合入发布模型的 cohort（来自技术报告，覆盖 Coding、Terminal、Computer Use、Design、Science、Finance 等垂直），完整开发周期里过手迭代的专家远多于此。

第二条约束（FP4）推出的是**「必须分离算法效应与系统伪影」**这条方法论要求。作者把这一点写成结论：没有严格的 train–inference 算子对齐、高吞吐异步调度和容错执行，"even to separate real algorithmic effects from systems artifacts" 都很难做到。

**放弃的东西：** 所有更花哨的 objective 变体，包括 top-k token supervision、batch 级的 advantage centering/normalization、正负 gap 的非对称权重——在大规模多领域下**都没带来有意义的增益**，生产保留最简的 uncentered、unnormalized 形式（只保留两侧裁剪抑制尾部方差）。作者原话是：在 ~3T 参数、FP4、十万 token 自采样循环里，"clever add-ons rarely produced durable gains and often introduced new distribution shifts or hyperparameter coupling"。

## 关键架构决策

**规模与精度布局（原文给出）**

- M4 总参数 **2.74T**，每 token 激活 **66B**，每个 MoE 层 **1 个共享专家 + 384 个路由专家**。
- QAT 从 **1M 上下文的 mid-training 阶段**开始，同一套量化方案贯穿 SFT、Expert RL、MOPD、在线服务。
- 路由专家线性层（占参数 **>98%**）用 **FP4**。
- Attention 投影、初始 dense MLP 层、共享专家线性层、**MSA2 主分支的 Q/K/V** 用 **FP8**；MSA2 Indexer 的 Q/K 量化到 FP4 再反量化回 BF16 做 block-selection 打分；线性层反向用 BF16 GEMM 跑在反量化后的前向张量上，以和前向保持对齐。

**RL 算法：CISPO**

单领域专家 RL 建立在自研 **CISPO（Clipped IS-weight Policy Optimization）**上：token 级重要性采样比带**单侧上限 c**，`sg[·]` 停梯度，归一化用组内总 token 数 `Σ|y_i|`，让不同长度轨迹的每个有效 token 等权。作者称它在前几代模型上已被充分验证，在 M4 的 ~3T 规模、半异步训练框架下**继续支持长程稳定训练**。

**双惩罚：推理长度 + 交互轮数**

部署要给用户一个干净的旋钮来换推理成本与能力，所以跨 **low / medium / high / xhigh / max 五档 effort** 联合训练。第一版只惩罚总推理 token 数 ℓ（权重随 effort 衰减），巡检 rollout 立刻看到捷径：**模型把每轮内部的思考缩短，但交互轮数 n 几乎没动**，改用更多工具调用和试错编辑推任务。这种碎片化风格省下的总 token 很少，实际体感更慢——每多一轮要付命令执行、环境延迟、再对增长的上下文跑一遍；而且 coding/agent 轨道要在 **MCode、Codex CLI、OpenCode、mini-SWE-agent** 多个 harness 上训和评，碎片化习惯跨 harness 泛化差。

于是改成联合惩罚 ℓ 与 n，按 prompt–effort 子组取**下分位基线** `q_ℓ, q_n`：

```
r_eff = -min(C_max, k(b) · ( [ℓ - q_ℓ]_+ / L_norm + γ · [n - q_n]_+ / N_norm ))
```

- 下分位基线：agent 轨迹长度重尾，减去基线能推迟 `C_max` 饱和，保留长尾轨迹间的惩罚差异；
- 上界 `C_max` 严格低于正负结果之间的原始奖励间隔（二值奖励下 `C_max < 1`），保证**任何成功轨迹仍排在任何失败轨迹之上**。

从同一 checkpoint 分叉对比的结果：加轮数惩罚后训练奖励更高、总交互轮数骤降、剩余每轮花掉的 token 变多（每轮推理与编辑更完整），**总响应 token 仍比「只罚长度」基线少约 20%**；评测上，DeepSWE v1.1 在 mini-SWE-agent 和 OpenCode 下、**每一档 effort** 都是更高 pass rate 加更短输出。

**MOPD：采到哪个 token 就监督哪个 token**

OPD 的立场是：离线蒸馏里学生始终被条件在教师前缀上，一旦早期偏离就进入训练从未覆盖的上下文，误差逐轮累积（exposure bias）。OPD 让学生自己在环境里 rollout，冻结专家只在**学生真实访问到的前缀**上打分。对每个前缀 `(x, y_<t)` 最小化 token 级 reverse KL，取负梯度后可以改写成以学生自己采样 token 为期望的形式——**正好是策略梯度的形状**，所以「采样 token 上的 expert–student log-prob 差」可以直接当 token 级蒸馏信号。

生产做法：**复用 CISPO 的更新，只换掉 advantage**

```
A_{i,t} = clip( log π_E(y_{i,t} | ·) - log π_roll(y_{i,t} | ·), -c_A^-, c_A^+ )
```

gap 和 IS 比都做裁剪，以在异步更新下保持稳定。

**为什么只监督采样 token、不拉全词表算精确 KL：** 一是 ~3T 参数 + ~200K 词表 + 数十个专家并发在线打分，把全词表 logits 物化并跨节点搬运的系统开销很大；二是实验证明没必要——在大 global batch、紧密对齐的 train–inference 栈和稳健基座支撑下，采样 token 的 log-prob gap **能追平、在若干领域还略优于**单领域专家。

**MOPD 相对 outcome-reward RL 的三条吞吐优势（原文列举）**

1. **无在线 reward 评估**：多轮 agent RL 通常要在 rollout 结束后跑容器测试、终态 verifier 或 judge model，占墙钟和 sandbox 容量；MOPD 的监督全部来自一次冻结专家 prefill。
2. **几乎没有组过滤浪费**：GRPO 式方法在一组全过或全挂时丢弃整组（zero_std），各 RL 轨道平均 decoded-to-trained token 比约 **1.25×**；MOPD 除环境报错外每条轨迹都进训练，**>97%** 的学生生成 token 转成有效梯度。
3. **早期截断 + 超时尾部回收**：outcome-reward RL 难以中途终止慢轨迹（缺终态奖励）；MOPD 每个 token 都带专家 log-prob，**任何已完成前缀本身就是有效训练样本**，可以截断生成长度、按 P99 掐掉最慢 1% 的轨迹并把已完成前缀回收。

**Staged Horizon Expansion（分阶段扩视野）**

蒸馏 192K / 512K 的长程专家时，直接从满长度开跑会：每步慢、早期 benchmark 增益迟滞、容易被长尾噪声拖住。作者给的诊断是**汇总指标会骗人**：128K 多专家合并 run 里，0–128K 全轨迹均值 **-0.080** 看起来比 0–32K 均值 **-0.125** 更接近零，但按上下文位置分桶后，gap 集中在**早期前缀**、随交互历史累积变平；按位置对齐后，全长和短窗在共享前缀上几乎一致。开满窗太早还会引入上下文漂移：学生自采样、专家只评学生访问到的状态，早期动作和工具输出的偏差经几十轮复合，把后期上下文推到专家自己不会去的 OOD 区；而这些 OOD 尾部带系统性上下文偏差，token 级损失聚合又给撞上长度上限的轨迹更大权重，噪声尾部会稀释前面干净的对齐信号。

做法：先在 32K 或 64K 的截断窗上蒸馏（保留更长 rollout 的已完成前缀），短窗分布对齐后再扩。**算账：** 在 DeepSWE v1.1、ProgramBench、AutomationBench 上，前缀阶段只用**全长 GPU 时长的 10%–15%** 就补掉了到专家的 **>80%** 分数差；分阶段扩展在 **40%** 全长预算内追平或略超领域专家；从头全长训练即使花掉 **>2.5×** 分阶段的算力，在 DeepSWE v1.1 和 ProgramBench 上仍达不到专家水平。

## 训练现象与机理分析（这篇的真正主体）

**A. 只看起来变差的 gap 曲线（Simpson 悖论）**
MOPD 前 ~30 步，全局平均 unclipped log-prob gap 从 **-0.46** 掉到 **-0.50** 以下，像是学生在发散。按结构标签把 assistant 输出切成 reasoning（thinking 块内）、tool_call、plain text（通常 <5% token），相对 step 0 **每个区域都在平滑收敛**。原因是 token 配比在变：tool_call token 被 schema 和命令语法强约束，起始 gap 只有开放式 reasoning 的**约三分之一**且对齐快；学生早早学到专家更深的推理习惯后，每轮思考变长，大 gap 的 reasoning token 在固定截断窗里占比上升，挤掉小 gap 的 tool_call token，把加权平均往下拉。**推论：多轮 agent OPD 里 schema 约束的工具调用容易对齐，真正拉开学生与专家差距、提供大部分学习信号的是 thinking 块里的开放推理与规划。**

**B. 采样 token 上的 train–inference 算子差（单向负偏差）**
两套算子栈（rollout 引擎 vs 冻结专家 prefill / trainer 前向）在 GEMM 归约顺序、router 权重乘法位置、sparse-attention block 选择精度上略有差异。直觉上误差应随机抵消——**在采样 token 上不成立**：由 `log u ≤ u-1` 可直接得 `E_{y~p_roll}[log p_recomp(y) - log p_roll(y)] = -KL(p_roll ‖ p_recomp) ≤ 0`，即单向负偏差，**加大 batch 平均不掉**。二阶展开给出同一结论：`E[δ] ≈ -½ E[δ²]`。同权重自比的实验里这个负 gap 在约束强的多轮任务上只有 **~-0.01**，但在几万 token 长上下文或经长程 RL 锐化过的分布上，**翻掉 top-k 专家路由或 sparse-attention block 选择的量化舍入差**会把负 gap 放大数倍。结论：**batch invariance 和 train–inference 算子对齐必须在进超低精度训练之前建立。**

**C. FP4（E2M1）的冷启动舍入死区**
FP4 除符号位只有 **8 个非负离散量级**（0 + 7 个正幅值），实测网格间距约 **1e-3**；而 on-policy RL / MOPD 的学习率远小于 SFT，单步更新 FP32 master weight 只有 **~1e-5**。若从已量化的低精度权重冷启动，每个参数起点都正好落在网格点上、量化残差为零；前几十步多数路由专家权重攒不到跨越相邻舍入边界的位移，每次 rollout 权重同步又被舍回原值，于是只有 BF16 的 lm_head 和 FP32 的 router 在传播早期更新。前 ~20 步 benchmark 增益落后、entropy/perplexity 几乎不动，就是这套机制。两条缓解（基于经验增益启用）：**从高精度 SFT master weights 初始化**（保留 SFT 结束时落在相邻可表示点之间的量化残差）；**权重同步时用随机舍入**（按各权重到相邻格点的距离成比例地概率同步，期望无偏，恢复早期收敛速度）。文中也提醒：低精度 RL 中途奖励/评测平台期**不一定**是算法、数据或奖励设计问题，要给足步数与算力预算。

**D. AdamW 的 ε 与「没被采样的 token」的残余漂移**
M4 的优化器分包：**Muon** 更新语言 backbone 的 2D 权重矩阵；**AdamW** 更新 embedding、RMSNorm 和输出 lm_head（`V×H`）。作者复盘一条旧线索（稀疏 token 遗忘）：早期 checkpoint 能答出某歌手的组合和出道日期，却死活吐不出其名里的那个罕见合并 token，还会偶尔在日语对话里漏出异体片段；对比 SFT 前后，输入 embedding 几乎没动（输入行只有该 token 真出现在 prompt 里才拿梯度），**损害全在输出 lm_head**——softmax 每步在全词表上归一，那些后训练数据里几乎不出现的稀有 token 每步都被小扰动，漂到把邻近稀有 token 挤走、模糊跨语种边界。

在 on-policy RL/MOPD 里每步只有**被采样的那一个 token** 拿直接监督，其余词表行只吃 softmax 归一化残差：

```
g_{t,k} = -A_t (1 - π_θ(y_t)) h_t      (k = y_t)
        = +A_t π_θ(k) h_t               (k ≠ y_t)
```

~200K 词表下稀有 token 很少吃到第一行，却持续吃第二行；由于 `A_t` 与 `h_t` 相关，残差不完全抵消，会沿某些坐标方向持续累积。**把事情放大的是 AdamW 的逐坐标归一**：lm_head 上 **>90% 坐标的 sqrt(v̂) < 3e-7**，稀有 token 行中位数约 **1e-12**；在 pretraining 式 `ε = 1e-15 << sqrt(v̂)` 下，ε 几乎不提供阻尼，`m̂/√v̂` 会把 1e-12 与 1e-3 量级的梯度拉成同量级更新。

**证据与修复：** 早期内部 **400B** 模型的一次 MOPD（ε=1e-15）产出重复循环 + OOD 退化的 checkpoint。**只**把 lm_head 中 L2 位移最大的 **5,000 行**（约 200K 词表的 2.5%，占模型总参数 <0.01%）重置回初始值，backbone 一律不动，通用办公和工具调用评测上的重复循环率从 **33.0% 降到 1.2%**，OOD benchmark 基本恢复；对同样的 RL checkpoint 做同样重置也几乎消掉循环。根治是把 **ε 提到 1e-7 – 1e-6**（M4 生产取值）：当 `sqrt(v̂) << ε` 时 AdamW 退化为 `-η m̂/ε`，弱残差只走与其真实梯度成比例的小步。受控 code-RL 重放里只改 adam_eps（1e-15 → 1e-6~1e-5），AdamW 参数上弱信号驱动的漂移**降了 >98%**、跨领域重复循环归零、若干 OOD benchmark 出现正迁移。

作者另附一条**经验观察（自述非受控因果实验）**：对出现循环的 rollout 保留负惩罚，往往能让偶发循环在几十步内自己死掉；直接 mask/丢弃循环轨迹，反而可能在评测时复现——从上面的分段梯度看，正常 rollout 的 softmax 残差一直在悄悄抬高稀有 token 行，只有真的爆成循环才触发强直接项，负 advantage 把该行压回去，而过滤掉坏轨迹就抽走了这个纠偏推力。

**E. Muon 动量在 MOPD 早期过冲**
Muon 对 Nesterov 调整后的 2D 动量矩阵做归一化、用 Newton–Schulz 迭代把非零奇异值推向 1；每步矩阵更新范数大致固定，孤立低频坐标不会被放大到满步长，更新质量主要取决于动量矩阵方向上的信噪比。离线预训练/SFT 下默认 **β=0.95** 可靠；直接搬到多领域 MOPD，**前 20–30 步明显过冲**：mean log-prob gap 开局急跌、缓慢回升、平台在 **-0.060**。分解随机梯度 `g_s = μ_s^signal + μ_s^bias + ξ_s` 得两个原因：高动量把采样噪声压得太狠，使弱系统性偏置在固定范数正交化下凸显，同时相邻更新的时间相关性让步间抵消变弱；再叠上半异步的 staleness，以及 OPD 特有的**缺少回拉信号**（学生自己采样，一旦过冲进入低质量状态，冻结专家只评这些新状态，没有把策略拉回健康分布的纠正梯度）。降到 **β=0.80** 基本消除早期过冲，稳态 gap 抬到 **-0.048**；64 个 MoE router 层上 100 步累积位移降到 β=0.95 时的 **0.464×**。继续降到 0.50 与 0.80 的稳态平台几乎无差别，因为 Muon 在正交化前做了 Nesterov：`u_s = (1-β²) g_s + β² m_{s-1}`，β=0.80 时当前步已占 **36%** 线性权重、在稳态等方差独立噪声下贡献 **74%** 的 u_s 方差。

## 关键结果

| 项 | 数字 | 条件 |
|---|---|---|
| M4 规模 | 2.74T 总参 / 66B 激活；每 MoE 层 1 共享 + 384 路由 | 原文 |
| FP4 覆盖 | 路由专家线性层 >98% 参数用 FP4 | QAT 自 1M 上下文 mid-training 起贯穿到服务 |
| 联合长度+轮数惩罚 | 总响应 token 比只罚长度**少约 20%**，训练奖励更高、轮数骤降 | 同 checkpoint 分叉 |
| 评测一致性 | DeepSWE v1.1 / mini-SWE-agent 与 OpenCode / **每一档 effort** 都更高 pass rate 且更短输出 | 自报 |
| MOPD token 利用率 | **>97%** 学生生成 token 成为有效梯度；对比 GRPO 式 ~1.25× decoded-to-trained | 各 RL 轨道均值 |
| 分阶段扩视野（前缀阶段） | 补掉到专家的 **>80%** 分数差，花 **10–15%** 全长 GPU 时 | DeepSWE v1.1 / ProgramBench / AutomationBench |
| 分阶段扩视野（完整） | **40%** 全长预算内追平或略超专家；从头全长训练 >2.5× 算力仍不达标 | 同上 |
| gap 均值（128K 合并） | 0–32K 前缀 **-0.125** vs 0–128K 全轨迹 **-0.080** | 按位置对齐后两者几乎一致 |
| 同权重算子差 | ~**-0.01** 负 gap | 约束强的多轮任务；长上下文/锐化分布会放大数倍 |
| FP4 网格 | E2M1 共 8 个非负量级，间距 ~1e-3；单步 master weight 更新 ~1e-5 | 冷启动前 ~20 步滞后 |
| lm_head 稀有行 | 重置 5,000 行（2.5% 词表，<0.01% 参数）→ 重复循环率 **33.0% → 1.2%** | 内部 400B、ε=1e-15、只改 lm_head |
| ε 修复 | 1e-15 → 1e-6~1e-5：弱信号漂移 **-98%+**、跨域循环归零 | 受控 code-RL 重放，仅改 adam_eps |
| Muon β | 0.95 → 0.80：早期过冲消失，稳态 gap -0.060 → **-0.048**；router 层 100 步位移 **0.464×** | MOPD |

## 范式对比

- **对 DeepSeek（GRPO 系）**：DeepSeek 的 RL 侧主线是 GRPO 加后续的各种组内归一化变体，本机的 memory 通道是组过滤。MiniMax 这次明确把**组过滤浪费**当成 MOPD 的对照项量化（1.25× decoded-to-trained），并用"每个 token 都有专家 log-prob ⇒ 前缀本身就是样本"的论证把截断与超时回收变成合法操作。这是把 **rollout 经济学**写进算法选型的少数案例。
- **对 Qwen / 小米 MiMo 的全量 RL 路线**：MiMo-V2.6 把 RL 算力当主变量（见本站 10-08 条目）；MiniMax 方向相反——**把 RL 的算法面收窄**，把复杂度挪到「多专家分阶段合并 + 数值栈」。两家都把 harness 当变量（MiniMax 要求跨 MCode / Codex CLI / OpenCode / mini-SWE-agent 一致），但 MiniMax 是唯一公开把"碎片化轮次习惯跨 harness 泛化差"写成惩罚项动机的。
- **对 OpenAI / Anthropic 的系统卡路线**：这两家公开的是能力与风险账本，训练配方只给摘要；MiniMax 这边给的是**可复现的失败机理**——Simpson 悖论、`-KL` 单向负偏差、FP4 舍入死区、AdamW ε 与 lm_head 稀有行漂移。工程信息的密度上不在同一层。

## 社区评价

本次扫描未检索到对这篇方法帖的独立技术讨论（HN / Reddit 无对应条目；转载集中在模型发布新闻，不是方法层）。社区侧能查到的仍集中在 M4 模型本身的发布面（见本站 12-03、12-06 条目），方法层的这篇尚未见第三方拆解。

## 可复用的工程经验

1. **先假设"算法没坏，是数值栈在动"**：训练曲线出现单调恶化时，先按结构标签（reasoning / tool_call / text）或按位置分桶重算指标。亏掉的一步往往是一个加权平均被 token 配比改写，而不是分布真的散了。
2. **在采样 token 上，两套算子之间的差是有符号的**（恒 ≤ 0，等于 -KL）。想验证自己的 train–inference 栈有没有偏，就拿**同权重**跑一次自比：看 `mean(log p_recomp - log p_roll)` 是否显著低于 0。这一项是免费的健康检查，且加大 batch 不会救。
3. **FP4 冷启动要先给权重留残差**：从高精度 master weights 进 FP4，别从已量化的低精度权重进；权重同步用按格点距离成比例的随机舍入。判据：前 20 步 gain 迟滞 + entropy/perplexity 不动 = 舍入死区，不是学习率太小。
4. **给 AdamW 一个 ε 下限**（本案例 1e-7–1e-6）：只要优化器里有"极少被采样"的参数行（词表输出层是典型），ε=1e-15 会让 1e-12 的残余梯度和 1e-3 的正常梯度产出同量级更新。诊断手段很直接：**只看 lm_head 的 sqrt(v̂) 分布**和 L2 位移最大的几千行。
5. **怀疑词表尾部漂移时，先做最小回滚验证**：只重置 lm_head 位移最大的那 2.5% 行，backbone 全不动。如果重复循环率从两位数掉到个位数，问题定位就完成了，再谈改超参。
6. **Muon 搬到自采样目标要把 β 降到 0.8 附近**。理由与矩阵规模无关：OPD 没有"固定数据上的回拉梯度"，高动量把采样噪声压掉后剩下的偏置会在正交化下被放大。判断标准看 MoE router 层的累积位移。
7. **长上下文蒸馏先在短窗对齐**。判据是把 gap 按上下文中位置分桶——如果 0–32K 段和全长 0–128K 段在共享前缀上一致，全长训练没有额外信息，只是多付算力；而且越早开满窗，OOD 尾部越吵。
8. **惩罚项要罚"用户真正付费的东西"**。只罚推理 token 会把模型逼成"少想多试"；轮数才是墙钟时间的驱动项，且每多一轮都要重跑一遍增长的上下文。上界要卡死在正负结果间隔之下（二值奖励取 `C_max < 1`），否则成功轨迹会被惩罚压到失败轨迹之下。
