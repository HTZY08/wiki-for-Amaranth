---
title: "Stem Fission — 冻结编码器当前置条件：57M 分离器 + 840M 冻结特征，四轨 cSDR 14.97 dB"
date: 2026-12-17
source: "https://arxiv.org/abs/2612.27694"
---

# Stem Fission：把「有 stem 标注的数据少」这个约束，用冻结的自监督特征绕过去

**发布日期：** 2026-12-17（arXiv 2612.27694，cs.LG / cs.SD，v1）
**来源：** https://arxiv.org/abs/2612.27694
**代码与权重：** https://github.com/facebookresearch/stem-fission · https://huggingface.co/facebook/stem-fission （MIT，含继承自 PupuM2D 的 encoder 权重）
**工程范式：** 架构不追求新奇，**在数据侧换条件源**——用一个在约 10 万小时无标注音乐上预训练的冻结音乐基础模型（PupuM2D-Huge，840M）给一个 57.4M 的 Mel-Band RoFormer 分离器供条件特征，再用三阶段课程把单 pass 模型转成 3-pass MIMO。

## 设计哲学

**核心约束（原文原话的逻辑）：** 有干净分轨的 multitrack 数据，比可做自监督学习的混合音频少几个数量级。原文给的数量对照是：自家私有分轨库约 **17,000 首歌**，而 PupuM2D 的预训练音频约 **100,000 小时（约 150 万首歌）**——差两个数量级。此前多数 SOTA 分离器（Mel-Band RoFormer、BS-RoFormer、HT Demucs）是在「最多一两千首带 stem 的歌」上从零训的。

**做的架构选择：** 不换分离器主干，给主干**加一个冻结特征的条件通路**。作者明确写出这是与既有工作（SoniDo 在 HT Demucs 上拿到 +0.22 dB vocal SDR）的同路线，但结果是「**well over +1.0 dB SDR** on a 47M Mel-Band RoFormer baseline」「**+0.73 dB** even on top of a stronger 57M SFC-RoFormer trained in a data-rich regime」。

**放弃的东西：**
- 放弃「用半监督伪标签把无标注音频用起来」：原文实测**在富数据区伪标签自训练是负收益**（`unlabeled pseudo-label self-training degrades performance`）。
- 放弃「跨歌 remix 增强防过拟合」这条 100 首歌时代的经典经验：实测在 17k 首的真实混音上 **hurts from-scratch training**。
- 放弃 transformer dropout：实测**关掉 dropout 反而收敛更快、测试 SDR 更高**。
- 放弃为 "other" 单独训第四个模型：other 直接取残差 `mix − (vocals+drums+bass)`，比专门训的 other 基线高 **+1.33–2.11 dB**。

## 关键架构决策

- **注意力机制 / 主干：** Mel-Band RoFormer，**L=8 个轴向 transformer 阶段**（宽 d=512，8 头 × 64 维，RoPE，FFN 4× 扩张），时间轴与频带轴注意力交替。输入 44.1 kHz 立体声复数 STFT（n_fft=2048，hop=441，1025 个频点，8 秒片段 801 帧）。
- **频带前端换成 SFC-CA：** 用 Cross-Attention Spectral Feature Compression —— 共享卷积 stem 把复数谱投到 d_sfc=192，**256 个可学习 band query 对每帧全部 1025 个 STFT bin 做交叉注意力**（8 头、mel 初始化可学习位置偏置）+ SwiGLU + 投影到 d=512，再用对称的 1025-bin 解码器输出全分辨率复数 mask。**前端只占 7.0M 参数**（原文对比：band-split 前端 `>100M`），无条件分离器 57.4M。
- **条件通路（论文的核心）：** 冻结 **PupuM2D-Huge**（840M，32 层，音乐域 Masked Modeling Duo，约 10 万小时无标注音乐预训练），输入 24 kHz 单声道 log-mel、25 Hz 帧率，**每帧保留 8 个独立频带表示**而不是塌成 1D 向量。33 个 hidden state（patch embedding + 32 个 block）各自平均池化到 8×128 通道，线性插值到 100 Hz 的 STFT 网格，然后在 **9 个轴向注入位（stage 1 之前 + 8 个 stage 之后）**通过**零初始化的门控 MLP adapter** 融合：adapter 内部对各层做可学习 softmax 加权（33 层），投影（hidden 512，depthwise 时间核 3）后加到 band token 上。adapter 仅 **8.0M 可训练参数**，总可训练 **65.5M**。零初始化沿用 Flamingo / ControlNet 的 gated residual 设计，原文说这样「模型起点与无条件分离器完全相同」。
- **MoE 设计：** 不适用。每个 stem（vocals / drums / bass）各训一个独立的单 pass 模型，不是 MoE，也不是一个多头联合模型。
- **训练策略：** 三阶段课程。**Stage 1**（60 epoch）单 pass 基础预训练，只用真实成品混音（无 remix、无 stem 增强），损失 = 波形 L1 + 5 尺度多分辨率复数 STFT L1；**2D hidden 矩阵用 Muon**（峰值 LR 6e-4，500 步 warmup，余弦退到 1e-5），其余参数 AdamW，dropout 0.0，EMA 0.999，torch.compile，8 张 H200。原文定义 1 个「epoch」= 固定 2,048 次优化器更新、全局 batch 48（98,304 个 8 秒片段，约 1.5k 首歌），所以 60 epoch ≈ 对 17k 首语料约 5 遍。**Stage 2**（30 epoch）把收敛的 EMA checkpoint 做 **MIMO 转换**：3-pass 结构用零初始化反馈投影 + 每 pass embedding，在 mixture consistency 下保证 step 0 与单 pass 基底在 float32 舍入内等价，再用 pass 权重 1:2:3 微调（余弦 1.5e-4 → 1e-5）。**Stage 3**（40 epoch）在 MIMO 上做 stem-aware 增强课程：每个 crop 做 1–4 个增强（概率 35/30/20/15%：分源增益、EQ、压缩、混响、宽度/声像、偏移、极性、±5% 变速、全局增益、声道交换、部分/全量 remix）。
- **推理优化：** 推理用 3-pass MIMO + 8 秒 overlap-add，不做 TTA。实测第 4 pass（复用 pass-3 embedding）平均增益 +0.05 dB，统计不显著（95% CI 跨 0）。代价是每步成本 **1.39×–1.51×**。
- **Post-training：** 没有 RL/偏好优化。唯一接近 post-training 的是 vocals 的 Stage 3 起点用了一个 5-epoch 的逐源判别器继续训练（+0.03 dB uSDR，不显著；drums/bass 跳过这步）。

## 关键结果

**MUSDB18-HQ 四轨（50 首，全部 OOD——训练时没用任何 MUSDB18-HQ 或 MoisesDB 曲目）**

- **平均 cSDR 14.97 dB**：vocals 15.30 / drums 16.84 / bass 15.68 / other 12.05
- 最严的 all-four-joint museval 口径下 **14.48 dB**；museval standard 口径 14.66 dB（三个数字口径不同，见下）
- 相对已发表/商用系统（each-stem-alone 口径）：**比 BS-RoFormer L=12 高 +2.98 dB**、比 **Apple Logic Pro 13.0.1 Stem Splitter 高 +2.83 dB**、比 **iZotope Photon（4 Stem Ultra）高 +3.15 dB**
- 在最严 all-four-joint 口径下仍是每个 stem 第一：**+2.76 dB over Logic Pro（11.72 dB）**、**+3.08 dB over Photon（11.40 dB）**

**盲听测试（ vocals，11 名听众 × 30 段随机 10 秒片段 × 10 首歌，共 330 个评分）**

- Stem Fission 均分 **3.89**（SD 1.06）；HT Demucs（htdemucs_ft, v4）**2.85**；ground-truth 分轨 **3.86**
- 对 Demucs：+1.05 星（95% CI [+0.81, +1.28]，Wilcoxon p=1.3×10⁻¹¹）；对 ground truth：+0.03 星，p=0.85（**统计上不可区分**）
- 4–5 星占比：Stem Fission **65%** vs ground truth **62%** vs Demucs **32%**

**关键消融**

- 条件编码器对比（固定 46.7M 60-band Mel-Band RoFormer，15 epoch）：PupuM2D 增益 **+1.06–1.23 dB**（MUSDB）/ **+1.02–1.16 dB**（私有评测集）；**ACE-Step 1.5 VAE 增益最小（+0.36 / +0.29 dB）**；1D 编码器里 MusicFM 优于 MOSS-Music，多编码器集成「adds little」（说明音乐语义比波形重建能力更重要）。
- **同样容量的随机初始化 PupuM2D-Huge（冻结）只给 +0.20 / +0.12 dB**，预训练权重给 +1.23 / +1.16 dB → 增益来自预训练内容，不是容量。
- 编码器规模：Large(403M)→Huge(840M) 再 +0.18 / +0.14 dB；**Huge→Giant(1.51B) 在 MUSDB 饱和、私有集回退 −0.20 dB**。
- 阶段增益（四轨平均）：Stage 1 → Final **+1.25 dB cSDR**（vocals +0.95、drums +1.07、bass +1.92、other +1.07）；其中 Stage 2（MIMO）vocals +0.43 dB、Stage 3（增强）再 +0.27 dB。
- **评测口径本身影响分数**：同一模型，each-stem-alone 14.97 / museval standard 14.66 / all-four-joint 14.48。原因：all-four-joint 会丢掉 12,446 个 1 秒窗中的 3,907 个（31%），而这些被多丢的窗口恰恰是稀疏、高 SDR 段落（vocals 中位 SDR 18.93 vs 保留窗口 14.55），把中位数拉低。

**开源配置**（HF 模型卡）：`v1-Large` 1034M 总参数 / 4.1 GB 存储 / bf16 需 7 GB 显存；`v1-Small` 444M / 1.8 GB / 4 GB 显存；另有 `dereverb-v1-Large`（909M，输入为人声、输出 vocals+reverb）。MIT 许可。

## 范式对比

- **对 Demucs / HT Demucs（从零监督、波形域）**：同一条「从零训」路线，但 Demucs 没吃无标注语料；Stem Fission 用冻结特征把 10 万小时音乐的先验灌进一个 57M 的谱域模型。
- **对 BS-RoFormer / Mel-Band RoFormer 系列（频带分割 + band-split）**：结构同族，两点不同：一是把固定频带边界换成**可学习 band query 的 SFC-CA**（参数从 >100M 降到 7M，band 数可几乎零成本扩张）；二是把无标注音乐作为条件源而不是作为 query 编码器（原文批评既有做法多只用预训练编码器当「指定目标源」的 query encoder）。
- **对 SoniDo（生成式音乐基础模型特征 + HT Demucs）**：同思路，但增益差一个量级（+0.22 dB vs >+1.0 dB）。作者给的解释是编码器的**频率感知**（8 个频带表示 + 33 层融合）和 44.1 kHz 复数谱域主干的组合。
- **对 Apple Logic Pro / iZotope Photon（商用黑箱）**：作者用同一份 museval v0.4.1 代码重打了商用系统，明确区分「厂商自报 vs 实测」。
- **开源姿态对比**：代码 + 权重同时 MIT，连继承自 PupuM2D 的 encoder 权重也沿用 MIT——比多数「只放权重、不放训练代码」的音乐分离开源更彻底（但训练代码未放出，见社区反馈）。

## 社区评价

- HN **Show HN: Stem Fission, a new music source separation model**（2026-12-28，**159 分 / 52 条评论**），链接为 GitHub 仓库；次日另有 Show HN 的衍生应用 Spillover（8 分）。
- 一作 **Reubend（Reuben Dunn）在帖内回复**：确认「kick 会落在 drums 轨里，模型不单独分 kick」；确认「**没有发布训练/微调代码**」（原话：we didn't release any training code to fine tune with at the moment），但认为其可微调性应该很好；被要求听感样例后补了 stemfission.com 演示页。
- 社区诉求集中在**更细粒度分轨**（把 kick 从 toms/hi-hat 里拆出来、增加 guitar/piano 等），作者回应「更多 stem 的模型肯定在后续路线里」。
- 有用户当场表示要拿 hardcore 等难例自测，也有人直接称赞 MIT 许可。

## 可复用的工程经验

1. **冻结大编码器 + 零初始化门控 adapter，是最低风险的条件注入方式。** 起点与无条件模型逐位等价，所以「加条件没变好」时可以直接归因到特征而不是训练噪声；8.0M 适配器参数换来 >1 dB。
2. **先验证「预训练内容」再谈规模。** 同容量随机初始化只 +0.20 dB，预训练 +1.23 dB；840M→1.51B 无收益还在私有集回退。条件编码器的价值在学到的先验，不在参数量——先用随机初始化做对照，再决定要不要放大。
3. **老 recipe 要在新数据区重测。** 跨歌 remix、伪标签自训练、dropout 在「一千首歌」时代是小数据集的正则化，在 17k 首真实混音上全部反转。用配对 bootstrap 的单变量消融逐条验证，而不是继承。
4. **迭代精炼要「等价初始化 + 分阶段」，不是从零训多 pass。** 从零训 3-pass MIMO 在同等算力下几乎不赢（matched-FLOPs 增益不显著），而把收敛的单 pass 模型零初始化转换成 MIMO 再微调，+0.43 dB。
5. **报 SDR 必须连口径和丢窗规则一起报。** 同一模型 14.97 / 14.66 / 14.48 三个数字只源于 museval 的窗口丢弃协议差异；跨系统比较前先确认对方用的是哪一种（本文附了 12,446 窗的逐口径统计）。
6. **用一个残差替掉一个模型：** other = mix − 三轨，省掉一个训练/推理管线，还比专门训的 other 高 1.33–2.11 dB；代价是 other 本身安静的歌会继承前三轨误差——适合当默认，不适合当唯一选择。
7. **许可会继承：** 用到上游编码器权重时，要先确认它的许可能不能跟着往下发（本文的 encoder 权重沿用 PupuM2D 的 MIT）。
