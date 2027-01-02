---
title: "DreamLite2 — 0.39B 混合 DiT：先把生成/编辑拆成两个专家再合并，4 步 1024² 手机上 2 秒出图"
date: 2026-12-08
source: "https://arxiv.org/abs/2612.12225"
---

# DreamLite2：用「任务分治 + 多教师在线策略蒸馏」把一个 0.39B 的移动端模型撑成全能型

**发布日期：** 2026-12-08（arXiv 2612.12225，cs.CV；v2 12-09、v3 12-10）
**来源：** https://arxiv.org/abs/2612.12225
**代码 / 权重：** https://huggingface.co/ByteDance/DreamLite2 （CC BY-NC 4.0，不可商用）· 项目页 https://echrao.github.io/DreamLite2/
**工程范式：** 不改「端侧能跑」这个硬约束，用**空间压缩 + 分任务专家 + 任务路由的多教师 OPD 合并 + 两阶段步数蒸馏**把 T2I 与单图、多图指令编辑塞进同一套 0.39B 权重。

## 设计哲学

**核心约束：** 端侧生成式模型此前只能做「一件事」或「一档分辨率」。原文点名：SnapGen / SnapGen++ 只做文生图；DreamLite（前代）虽支持编辑，但**只支持单张输入图、固定输出分辨率**。同时移动端的算力/内存预算决定了不能靠加大模型解决。另一条约束是**延迟**：目标是在 iPhone 17 Pro 上用 4 步完成 1024×1024 生成与编辑、**3 秒以内**。

**架构选择：**
- 换「计算路径」不换「容量」：先让一个 2.68M 的轻量 autoencoder 把图压到 8× 下采样，再用卷积的降采样/升采样「翅膀」在 Transformer 前后各压 4×，整体达到相对原图 **32× 空间下采样**。
- 结构里混入 **linear attention**（20 个 block 里中间 16 个），只在首尾各 2 层保留 full attention。
- 文本不用 MM-DiT 的联合 self-attention，而是**独立的 cross-attention**，省掉把文本 token 塞进视觉序列的注意力开销。
- 任务层面「先分后合」：从同一个 SFT 起点长出**生成专家**（对服务器端强 teacher 做 on-policy distillation）和**编辑专家**（用奖励反馈做 RL），最后用 **task-routed multi-teacher OPD** 合并回一个学生。

**放弃的东西：** 不追参数（0.39B 去和 7B–9B 的服务器模型比同表）；不用多参考图的 MM-DiT 联合注意力；不在端上保留 CFG（mobile 版单分支、无 CFG）。**未解决**：长短语文本渲染（原文局限性一节承认「Hello」这类短词能渲染，长短语/多文本区域/艺术字体会丢字、替换字、畸形字符）；Android 多参考图延迟急剧恶化。

## 关键架构决策

- **注意力机制：** 20 个 DiT block，**2 Full – 16 Linear – 2 Full**（linear attention 用 ReLU 特征映射的线性化形式）。选型的理由来自实测：T2I 时 All-Full 的延迟惩罚「modest」，但**单图编辑时参考图 token 把序列拉长，full attention 的成本被放大**，所以混合布局在编辑场景收益最大；另外「去掉上下采样翅膀」的变体延迟最高。
- **条件路径：** 文本编码器用 **Qwen3.5-0.8B**（取最后一层 hidden），经 cross-attention 注入；文本指令按 Qwen-Image 的做法加任务专属前缀区分生成/编辑。
- **多图条件接口：** 目标图与参考图的 token 拼成**一条联合序列**，用**带来源标识的 3D-RoPE** 同时编码「来自哪张图」和「图内空间位置」；支持最多 **4 张参考图**，也支持用户手绘标注（scribble）引导编辑。
- **VAE 选型（有实测依据）：** 用 **TAEF2**（2.68M，32 通道，8× 下采样，从 FLUX.2 VAE 蒸馏）。选它的理由是**小人脸重建**：重建质量 rFID 0.085 / LPIPS 0.038 / PSNR 34.956 / SSIM 0.962，对比 TAESDXL（0.412 / 0.128 / 28.706 / 0.857）与 TAESana（0.503 / 0.139 / 26.243 / 0.777）；代价是编解码总延迟 25.46 ms（TAESDXL 20.42 ms）。
- **MoE 设计：** 不适用（dense 0.39B DiT，非 MoE）。
- **训练策略：** flow matching 目标。三阶段 progressive omni 预训练：**256px 只训 T2I → 512px 加入编辑（T2I : 单图编辑 : 多图编辑 = 6:3:1 采样）→ 最高 1024px 联合训练（1024 : 512 = 8:2，配 aspect-ratio bucket）**；时间步按 SD3 的 logit-normal 采样并做 timestep shifting 适配序列长度；之后一段过滤过的高质量 SFT 数据 + 合成数据做联合微调，作为两个专家的共同起点。
- **Post-training（论文最特别的一段）：**
  - *生成专家*：对服务器端 teacher 做 **on-policy distillation**（学生先按自己的 20 步轨迹 rollout，在 query 步 k 上匹配 teacher 速度；**query 步固定取 {10…14}**，实测这个区间得分最高）。损失 = **L_OPD + L_FM + 0.02·L_VGG**（VGG 特征 + Gram 风格项，只在 k∈{10..14} 施加）。teacher 与学生 latent 空间兼容（都用 FLUX.2 系 VAE），所以跨架构也能直接监督 velocity。
  - *编辑专家*：**ReFL / 奖励反馈学习**，用冻结的 EditReward 打分，**ReLU 截断奖励**（阈值 b=2.5）防 reward hacking；原文明确说「奖励优化在编辑指令遵循上比服务器 teacher 的 OPD 更有效」。
  - *合并*：task-routed multi-teacher OPD —— 按任务选对应专家当 teacher，query 步覆盖 {0…19} 全程，把两个专家能力并进一个学生。
- **推理优化：** 两阶段步数蒸馏：**先在策略步数蒸馏 20 步 → 4 步**（学生按 4 步轨迹 rollout，teacher 在每个粗步内做 5 次细更新到下一个粗步，学生拟合该段平均速度），**再叠 DMD2 分布匹配精炼**（DMD + 对抗项）。实测「直接从 20 步 base 上做 DMD2」会掉所有 benchmark 分数，两阶段才保得住编辑能力。
- **端侧部署精度（分模块差异化）：** iOS 上 DiT 权重 FP16，但 **linear-attention core（特征映射、RoPE、矩阵乘）与归一化统计走 FP32**；文本编码器对 token embedding 和 MLP 投影做 **4-bit affine（group size 64）**、注意力投影留 FP16；TAEF2 用 FP16。Android 导出为 FP16 图，并对 RMS 归一化输入与线性注意力的 K/V 做**预先 rescale** 以限制中间量级（数学上等价）。

## 关键结果

**八评测同表（0.39B 主干；-mobile 为 4 步版）**

- DreamLite2：GenEval **0.75** / GenEval2 **66.3** / DPG **85.1** / Qwen-Image-Bench **46.0** / ImgEdit **4.05** / GEdit **7.40** / RedEdit **3.29** / MoI-Bench **0.72**
- DreamLite2-mobile（4 步）：**0.72 / 65.8 / 86.4 / 44.4 / 3.83 / 7.26 / 3.21 / 0.70**
- 前代 DreamLite（0.39B）：0.72 / 66.1 / 85.8 / 40.4 / 4.11 / 6.88 / 3.0 / 0.52（对照：多图编辑的 MoI 从 0.52 → 0.72）
- 同表的服务器端大模型（仅作参照，非同参数量组）：FLUX.2-klein-9B（9B）GenEval 0.82 / MoI 0.81；Qwen-Image-2.1（7B，2048px 生成）Qwen-Image-Bench 54.6 / MoI 0.86
- 端侧对手：**Looped-DiT-B16（0.26B）生成分更高**（GenEval 0.87 / DPG 86.7），但原文实测其 512px 默认生成的延迟约为 DreamLite2 1024px 生成的 **9 倍**；Mobile-O（0.5B）编辑分明显低（ImgEdit 2.34 / GEdit 2.49）

**端侧实测（4 步，1024×1024）**

- iPhone 17 Pro：T2I 端到端 **1.926 s**（text encoder 0.045 / DiT 0.953（每步 0.238）/ VAE decoder 0.277），峰值内存 **1791 MiB**；4 参考图编辑端到端 **5.333 s**，峰值 2859 MiB
- Xiaomi 15 Pro：T2I 端到端 **2.069 s**，峰值 1385.3 MiB；4 参考图编辑端到端 **44.975 s**（DiT 43.048 s）——原文承认这是 Android 侧待优化的短板

**消融（原文点出的因果）**

- OPD 只用 OPD 损失时指令遵循提升快，但**视觉质量与美观度下降**；去掉 VGG 项或 FM 项都出现「可见的结构不一致」→ 论文最终用三项加权。
- OPD 的 query 步区间：{0–10}、{5–15}、{10–15}、{0–20} 四种设置里 **{10–15} 综合最高**。
- 两阶段步数蒸馏（on-policy step distillation → DMD2）优于任一单阶段；直接从 base 做 DMD2 全面掉分并破坏编辑能力。
- 架构消融：混合注意力（2-16-2）在生成与编辑上均优于 All-Full / All-Linear；去掉上下采样翅膀延迟最差。

## 范式对比

- **对 Qwen-Image-2.1 / FLUX.2-klein-9B 等服务器端模型**：参数差 18–23 倍，编辑类指标（ImgEdit/GEdit/RedEdit）已接近，生成类（GenEval2、Qwen-Image-Bench）仍低 4–8 个点；作者的叙事是「在 0.39B 档竞争」，不是跨档比大小。
- **对 Looped-DiT（同代端侧对手）**：Looped-DiT 用「同一组层循环用」换生成质量，分数更高但延迟 ~9×。DreamLite2 的取舍相反：**为延迟牺牲一点生成分，换取多图编辑能力**（MoI 0.72 vs 0.10–0.11）。
- **对 Mobile-O / SANA 系列**：Mobile-O 走「理解+生成统一」，DreamLite2 走「生成+编辑统一」；编辑维度前者明显落后（ImgEdit 2.34 vs 4.05）。
- **对 ByteDance 自家 Seedream / Seedance 路线**：Seed 系把「多轮编辑一致性」「版权 + 肖像权保险」写成主指标（Seedream 5.5 / Seedance 2.6）；DreamLite2 反过来，把**任务覆盖 + 输出质量合成单一指标（MoI-Bench）**、并且权重是 **CC BY-NC 4.0 非商用** —— 定位是研究/端侧技术验证，不是可商用发布。

## 社区评价

- 用 HN Algolia 检索 **DreamLite2 无讨论帖**（仅有 2026-04-01 的 DreamLite 一代贴，4 分 0 评论）——端侧图像模型这类工作在这一轮里基本没有 HN 讨论热度。
- 公开侧可见的反馈主要是工程可用性：HF 模型卡提示依赖 `transformers>=5.16.1` 的 `Qwen3_5ForConditionalGeneration`，并同时放出 `DreamLite2Pipeline`（20 步 + CFG）与 `DreamLite2MobilePipeline`（4 步无 CFG）两条 diffusers 管线，属于「拿到就能跑」的开放程度（但许可禁止商用）。

## 可复用的工程经验

1. **能力靠「拼装」而不是靠一个大损失硬学。** 生成和编辑天生拉扯（一个要自由、一个要保真），DreamLite2 先各训专家（生成走蒸馏、编辑走奖励），再用按任务路由的多教师 OPD 合并；直接端到端统一训练不如这套。
2. **跨架构蒸馏的前提是 latent 对齐，不是 backbone 相同。** 学生与服务器 teacher 主干不同，但因为共用 FLUX.2 系 VAE，velocity 可以直接监督。
3. **步数蒸馏分两段：先 on-policy 到 4 步，再 DMD2 精炼。** 直接把 DMD2 套在 base 上会掉分——不要跳过中间那段。
4. **多参考图接口最省事的做法：把来源身份写进 RoPE。** 目标 token 与参考 token 拼一条序列，用 source-aware 3D-RoPE 同时编码来源与空间位置，改参考图数量不用改网络。
5. **消融要按任务量分开测。** 同一套架构在 T2I 下 All-Full 的延迟差「不明显」，但在编辑（序列变长）时就很显著——只测 T2I 会选错注意力布局。
6. **端侧精度是分模块的工程。** 数值敏感处（linear-attn core、RMS 统计、递归状态）留 FP32，其余 FP16，文本编码器低比特量化；Android 还需要对归一化输入与 K/V 做等价 rescale 才能稳住，平台差异会直接反映在峰值内存上（iOS 1791 MiB vs Android 1385 MiB 的差异原文归因于运行时与精度策略）。
7. **评测要含「任务覆盖」。** MoI-Bench 把多图编辑纳入同表，才能看出「单看 GenEval 分数还行、但任务覆盖是空的」这类问题。
