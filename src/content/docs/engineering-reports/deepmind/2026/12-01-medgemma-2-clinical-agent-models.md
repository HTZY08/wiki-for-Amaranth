---
title: MedGemma 2 — 不改基座架构，只换后训练数据分布：把「会答题的医疗 VLM」改造成「会查病历、会算评分、会引用出处」的临床 agent 基座
date: 2026-12-01
source: "https://huggingface.co/google/medgemma-2-26B-A4B-it"
---

# MedGemma 2：在 Gemma 4 上做后训练，把医疗模型从「问答」推到「工具调用」

**发布日期：** 2026-12-03（Hugging Face 模型卡 release notes 记载两个 checkpoint 的 Initial release 均为 12 月 3 日；Google 的对外公告早于此日期，多数报道记为 12 月 1 日）
**来源：** 模型卡 https://huggingface.co/google/medgemma-2-26B-A4B-it ｜ 姊妹卡 https://huggingface.co/google/medgemma-2-4b-it ｜ 对应论文 Sellergren et al., *An open vision-language model for diverse medical applications*, Nature Medicine (2026)
**工程范式：** 零架构改动 + 全量后训练重置。Gemma 4 的权重、注意力排布、位置编码一行不动，只把后训练数据换成医疗文本、FHIR 病历、2D/3D 影像与（4B 版）医疗音频——用数据分布换取领域能力，用「原生工具调用」换取临床工作流的可接入性。

## 设计哲学

约束有三条，且互相拉扯：

1. **不能重训架构**。模型卡原文写得很直接：MedGemma 2 建在 Gemma 4 上，「no modifications to the Gemma 4 base architecture」，4B 版沿用 Gemma 4 E4B 的 dense 设计，26B 版沿用 Gemma 4 26B MoE（A4B）设计。任何架构创新都要等下一代 Gemma，本代只能吃后训练。
2. **必须在两种极端硬件上同时可跑**：一端是医院机房单卡，一端是手机离线。所以不是训一个大模型再蒸馏，而是同一套后训练方法同时应用在 dense-E4B 与 MoE-A4B 两个尺寸上。
3. **临床场景要的不是「答得对」，是「答得出处、调得动系统」**。模型卡把这次升级的动机写成把 MedGemma 从「passive multimodal question answering」推到「reasoning-capable models built for real-world clinical workflows」。

**核心选择**：放弃用 MedSigLIP 系视觉编码器，改用 Gemma 4 原生视觉编码器，且**不对视觉编码器做额外医疗预训练**。模型卡原文：MedGemma 1 与 1.5 使用 MedSigLIP 衍生的视觉编码器，MedGemma 2 使用 Gemma 4 原生视觉编码器，「without additional medical pre-training of the vision encoder」。这是一次明确的反向取舍——放弃医学专用视觉前端，换取与基座完全一致的部署栈（LiteRT-LM、llama.cpp、Ollama、MLX、Unsloth、vLLM 系运行时零适配）。

**放弃的东西**：不做实时听诊（E4B 的医疗语音只处理开发者提供的录音文件，不含实时收音）；不做绝对分数对标闭源前沿模型（模型卡只给自家基准，没有与闭源模型的头对头）；不承诺临床决策（Intended use 明写不用于直接指导临床诊断、患者管理或治疗建议）。

## 关键架构决策

**基座规格（模型卡 Table「MedGemma 2 specifications」原文数字）**

- **4B（E4B，dense）**：总参数 ~8B（含 per-layer embeddings），有效参数 4.5B，42 层，滑动窗口 512 token，词表 262K，视觉编码器 ~150M，额外带音频编码器 ~300M。输入模态：文本 + 视觉（图像、体数据、视频）+ 音频；输出仅文本。
- **26B MoE（A4B）**：总参数 25.2B，每 token 激活 3.8B，30 层，滑动窗口 1,024 token，词表 262K，MoE 结构为 **128 专家 / 每 token 激活 8 个 + 1 个共享专家**，视觉编码器 ~550M，无音频编码器。
- **注意力与位置编码**：局部:全局注意力比 5:1；全局层用 p-RoPE（p=0.25），局部层用普通 RoPE；RoPE 基频全局层 1M、局部层 10k。模型卡把这些标为「†」，即继承自 Gemma 4 的设计而非本代新增。

**上下文长度**：模型卡这里的表述不一致，值得记录——概览段落写 4B 支持 128K、26B 支持 256K，但规格表里写的是「validated at 128K tokens for both sizes」。以规格表为准：**两个尺寸都只在 128K 上做过验证**，256K 是概览里的能力描述而非验证结果。

**训练策略**：纯后训练（post-training），无预训练阶段。起点是 Gemma 4，数据涵盖去标识化与授权的医疗文本、医疗问答对、基于 FHIR 的 EHR 数据、2D 与 3D 放射影像、病理切片、眼科、皮肤科、医疗文档，以及（仅 4B）医疗音频。模型卡未披露数据量、训练算力、上下文扩展的具体策略、以及是否使用 RL——这些字段保持「未披露」。

**推理部署**：模型卡与外部评测给出的显存口径——26B MoE 在 16-bit 下约需 58 GB，建议单卡 80 GB 以上；E4B 在 16-bit 下约 18 GB，4/8-bit 混合精度可压到约 4–5 GB。上述显存数字来自媒体对官方说明的转述，模型卡本身只给参数量与分层结构。

**Post-training 形态**：不是 RLVR 也不是偏好优化，而是领域监督微调 + 原生工具调用格式训练（FHIR 查询、SQL 生成、Python 医学计算）。工具调用由外部执行环境承担——临床计算部分模型只负责写 Python，执行与校验交给沙箱。

## 关键结果

全部为 Google 自测（开放基准 + 内部集），下表摘模型卡原文数字，左值为 MedGemma 2，右值为 Gemma 4 同尺寸：

**文本医学知识与推理（4B 优化）**
- MedQA (4-op)：82.3 vs 74.0（Gemma 4 E4B）；MedGemma 1.5 4B 为 69.1
- MedMCQA：63.8 vs 62.6；PubMedQA：78.6 vs 73.0；MMLU Med：81.6 vs 79.0
- AfriMed-QA：68.3 vs 66.9；MedCaseReasoning：23.2 vs 20.7；MedCase (MCQA)：44.6 vs 38.7

**Agentic 工具调用**
- MedAgentBench 成功率：4B 53.3 vs 48.7；26B 86.3 vs 81.3
- AgentEHR（common）F1：4B 27.7 vs 10.2；26B 30.7 vs 23.5
- AgentEHR（rare）F1：4B 23.3 vs 7.1；26B 26.5 vs 22.5
- ClinSeek-Bench F1（不用联网搜索）：4B 44.0 vs 33.5；26B 49.1 vs 47.2
- MedCalc-Bench Verified：4B 59.1 vs 37.9；26B 72.8 vs 66.2

**Grounding（内部临床基准）**
- Grounded Clinical QA 准确率：4B 94.8（MedGemma 1.5 4B 仅 13.1）；26B 95.6 vs Gemma 4 26B 90.8

**EHR 与摘要**
- EHRQA(text)：4B 97.4 / 26B 97.7；EHRQA(FHIR)：4B 95.6（MedGemma 1.5 为 58.0）/ 26B 95.2
- EHRNoteQA：4B 93.7 / 26B 95.0
- DischargeMe 出院摘要综合分（0–10，三维 LLM 评判 + 长度相似度）：4B 7.35 / 26B 7.58

**影像**
- MIMIC-CXR Macro F1：4B 86.3（MedGemma 1.5 89.5，即**倒退**）/ 26B 89.8
- CheXpert Macro F1：4B 48.8 / 26B 51.2
- PathMCQA：4B 63.3（MedGemma 1.5 70.0，**倒退**）/ 26B 68.0
- US-DermMCQA：4B 68.5（MedGemma 1.5 73.5，**倒退**）/ 26B 77.2
- Chest ImaGenome 解剖定位 IoU：4B 53.7 vs Gemma 4 E4B 21.5；26B 54.2 vs 34.1

**这张表最值得读的一行不是涨的那些，是跌的那些**：纯影像分类在 4B 上全面低于 MedGemma 1.5——换掉 MedSigLIP 医学视觉前端的代价，明确记在这三行里。变强的是「读病历、调工具、定位解剖框、给答案找出处」，变弱的是「看图说病」。这个能力置换是有意识的：临床工作流里后者可以由专科模型承担，前者没人能替。

## 范式对比

- **对 Anthropic 的路径**：Anthropic 的医疗能力放在闭源旗舰里靠系统卡 + 验证程序（Life Sciences Verification Program）管控；Google 走开源权重 + 开发者自担部署责任。同一个「临床可用」目标，一个卖合规，一个卖可及性。
- **对 OpenAI 的路径**：OpenAI 同期把安全侧能力做成受限模型（GPT-6.2 Cyber 只给经过审查的防御方，附 $2,500 万 AWS 额度做渠道绑定）。Google 在医疗这条线选的是完全相反的杠杆——权重公开，靠 Intended use 与 Terms of Use 划界。
- **对自家 Gemma 系**：MedGemma 2 证明了一件事——当基座代际已经足够强，「领域模型」的最优解可能不是领域预训练，而是领域后训练 + 保留原生部署栈。代价写在那三行影像指标下滑里。

## 社区评价

未见 HN/Reddit 上针对本代的技术性长讨论。可观察到的社区侧反馈集中在两点：一是 GGUF 体积（约 3.6 GB 起）让 E4B 在 8 GB 内存手机上可用；二是有开发者对「26B 版上下文 128K 还是 256K」提出疑问，与模型卡内部表述不一致的现象吻合。

## 可复用的工程经验

1. **换基座视觉编码器是能力置换，不是升级**。医疗专用视觉前端（MedSigLIP）换到通用原生编码器，影像分类会退，定位与跨模态对齐会进。做这类替换前先明确你要保哪一项。
2. **同一套后训练同时打 dense 小模型和 MoE 大模型**，能让「端侧 + 机房」共用一套数据管线和评测集。这比训两个专用模型省一整条工程线。
3. **把「临床计算」交给模型写代码 + 沙箱执行**，而不是让模型心算——MedCalc-Bench Verified 从 37.9 提到 59.1（4B）靠的主要是这条，而不是知识量。
4. **模型卡特此说明「未与闭源前沿模型做头对头」时，任何跨厂商比较都不成立**。本代所有数字都是 vs Gemma 4 自家基线。
5. **正文与表格口径不一致时以表格为准，并把不一致写进文档**——这是留给下游部署者的有效信息，不是瑕疵。
