---
title: Voxtral Transcribe 3 技术深潜 — 用 cpWER 换掉 DER，用语义 VAD 换掉静音判停
date: 2026-12-01
source: "https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive"
---

# Voxtral Transcribe 3: Under the hood

**发布日期：** 2026-12-01
**来源：** https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive
**作者：** Mistral AI（署名 By Mistral）
**工程范式：** 不追参数规模，追"评测口径"：先把 DER 这种有噪声的计时指标换成语义等价的 cpWER，再把说话人分离、上下文偏置、轮次判停都做成解码器上的特殊 token 或轻量 head——同一套架构，用可配置的 token 打开不同功能。

## 设计哲学

Voxtral 的产品约束不在模型能力上，在**部署形态**上：一套模型要同时满足批式转写（长音频、要准）、实时转写（要低延迟）、以及 agent 场景（要会判停、要被术语偏置）。作者的选择是不为每种形态造一个模型，而是：

- **一套主架构**（双向音频编码器 + MLP adapter + 文本 LM 解码器，端到端训练），用**特殊 token** 切换模式：`diarize=True` 打开说话人 id 与时间戳，`[lang]` 做语言强制，`<cxt_bias>` 前缀喂术语/上文/段落。
- **一套实时架构**（因果编码器 + SwiGLU/RMSNorm/GQA + Ada-RMS Norm 注入延迟信号），额外挂一个**语义 VAD head** 处理判停。

**放弃的东西**：放弃"用更大文本基座换更强音频理解"的默认做法的一部分——Mini 直接初始化自 Ministral 3B，Small 初始化自 Mistral Small 4。作者给出的理由很具体：从更大的文本骨干初始化，对**特定实体**（例如药品名）和需要**世界知识**的项（地名、知名人物）有提升。也就是说，他们把"音频编码器学到多少"和"解码器认识多少世界"分开处理，靠文本骨干兜后者。

另一个明确的放弃：**放弃用 DER 作为主指标**。这是本文最"工程范式"的一点——不是模型更强了，是指标换了。

## 关键架构决策

- **音频表示**：音频编码器输出经 MLP adapter 下采样，对齐到解码器的 **12.5 Hz** 帧率。所有模态共用一条 token 序列，序列形态为
  `[BOS] [Audio]… [Audio] <cxt_bias> [context bias terms] [Repeat] <print_lang> <timestamp> <speaker> [lang] [Text]… [EOS]`，尖括号特殊 token 训练时被 mask、推理时预填，从而由 API 参数控制行为。
- **文本路径**：Mini ← Ministral 3B，Small ← Mistral Small 4；解码器从文本骨干初始化。
- **实时路径**：因果编码器（SwiGLU / RMSNorm / GQA）+ **Ada-RMS Norm** 条件化注入"目标延迟"信号；延迟在 80–1200 ms 可配，另有 2400 ms 独立档。
- **判停（EOT）**：不用单纯 VAD。做法是在解码器骨干最后一层隐状态上接一个**线性层 Semantic VAD head**，输出"用户是否在说话"的二值概率；再用状态机在 `start_threshold`（默认 0.5）激活、`end_threshold`（默认 0.33）判停，配合 `min_silence_ms`（500）/`end_timeout_ms`（3000）/`eager_end_threshold`（0.5）。理由是：纯声学 VAD 把犹豫当静音，误切用户；语义信息（话说一半的停顿不该算结束）能把误切压下去。
- **训练四阶段**：① 预训练（最长阶段，大量多样音频）→ ② 长上下文（用 **YaRN** 把上下文翻倍）→ ③ LR cooldown（在高质量样本上短程降温）→ ④ **离线 DPO**（修模型表现出的定向问题）。
- **注意力 / MoE / 推理优化 / RL 算法**：原文未披露注意力选型细节、专家数与路由、量化或投机解码方案、以及 DPO 之外的偏好优化细节——这些写"未披露"，不猜。

## 关键结果

**多语言转写（FLEURS，53 语言，每语种约 3 小时）**

- 支持语言从上一代（9 → 13 →）扩到 **53** 种，含 22 种欧盟官方语言和多个低资源亚洲/印度语种。
- 45 个共同语言宏平均（中文/日/韩/泰用 CER，其余 WER，语言强制）：**Voxtral Small 4.0%**、Voxtral Mini 4.5%、Microsoft AI Transcribe 2 4.0%、Gemini 3.5 Transcribe 4.5%、Scribe v2 4.9%、GPT Transcribe 5.6%、**Whisper large-v3 14.9%**。
- 强制与推断两档的差距只有 **0.1%**（Small 与 Mini 皆然）——作者用它证明语言检测能力足够强，可以不开 `language=` 参数。
- Small 在 **20 个语言**上取得 SOTA（含英法西等高资源语，以及加泰罗尼亚语、马拉雅拉姆语、缅甸语、高棉语等低资源语）。部分低资源项误差仍很高（如卢森堡语 17.9%、高棉语 7.7%、缅甸语 6.8%，见原文 53 语表格）。
- 预处理：基于 Whisper normalizer 改进并**开源**——保留括号内文本、塞尔维亚语拉丁转写、数字统一为 ASCII、阿拉伯语去变音符号、马拉雅拉姆语 chillus 归一。

**说话人分离（改用 cpWER）**

- 作者先拆了 DER：DER 不衡量转写质量，且对标注风格敏感——强模型给出的区间很紧，而 AMI/Switchboard 的真值标注较松，一个真值段里常有数秒静音却不切开，于是"正确预测了静音"被判成漏检（`Em`）虚高。他们做了一个**纯规则变换**做对照：同说话人相邻段间隔 < `max_gap` 就合并（取 2 秒），DER 明显变好——但模型没变强。结论很硬：**DER 只适合当时间戳的 sanity check，不适合用来爬坡**。
- 因此主指标用 **cpWER**（按说话人拼接后算 WER，对所有说话人排列取最优映射），对松标注鲁棒，且同时衡量转写质量。
- 五个基准：AMI-IHM、AMI-SDM、Switchboard、Switchboard CallHome、AISHELL-4（中文，4–8 人，远场）。结果：Switchboard 上达到 **6.6% cpWER**（原文称 record low）；电话双人场景平均最优；AISHELL-4 最优；AMI-IHM 与 AMI-SDM 之间的差距小（与 Pyannote 类似），说明声学鲁棒性好。

**上下文偏置**

- 三种上下文形式：术语提升（keyterm/keyphrase 列表）、上文（历史轮次文本）、段落（自由文本，如文档/维基页）。
- Earnings-22（10 分钟切段）：keyphrase recall 从 **81.4% → 94.6%**。作者注明真值本身有拼写不一致导致不可避免的假阴性，KPR 上限达不到 100%。
- μ-Bench（Sierra，银行 agent 场景，8 kHz 电话音频）：给上轮真值转写后，语义错误率（UER）在各语种都有改善，土耳其语、越南语、中文最明显（原文只给图，未给具体数值）。
- 演示：给 100 个医学术语做偏置，能正确拼出 beclomethasone 与 triamcinolone。

**实时与判停**

- 实时模型 = Voxtral Mini Transcribe Realtime 3，延迟可配（80–1200 ms，另有 2400 ms 档）；延迟越大越接近离线模型。
- FLEURS 35 语言宏平均：**480 ms 延迟**时优于 GPT Live 与 Scribe v2 Realtime；**2400 ms** 时超过 Microsoft AI Transcribe 2 Streaming。低延迟下语言强制（`language="en"`）收益尤其明显。
- 判停：在 LiveKit 基准上，延迟 < 1 秒区间内**误切率 SOTA**，超过 LiveKit Turn Detector v1。
- Artificial Analysis 非流式 STT：Small 第三、Mini 第五；两者在 AgentTalk 上 WER 均 **<2%**。

## 范式对比

- **对 OpenAI Whisper**：Whisper 是"一个大模型 + 一个语言 token"的通用路线，Whisper large-v3 在 FLEURS 45 上 14.9% 对 Small 的 4.0%——这代差距主要不在声学建模，而在**解码端是否有文本骨干初始化 + 是否用特殊 token 做模式切换**。
- **对 Google Gemini Live API**（见同日 DeepMind Gemini 4 Live）：Google 把实时语音做进旗舰音频模型，卖点是 0.39 s 首包与 2000+ 音色；Mistral 把实时做进一个**小模型**（Mini，$0.0035/min）并开放 80–1200 ms 延迟配置。一个是质量前沿，一个是成本/可控性前沿。
- **对 OpenAI GPT-4o Transcribe / Microsoft AI Transcribe 2**：正面对撞——45 语宏平均 4.0% 与 Microsoft 打平，Mini 4.5% 与 Gemini 3.5 Transcribe 打平，但 Mini 的价格档是 $0.003/min。
- **对 Deepgram/Scribe 这类"专用 ASR 公司"**：Mistral 的差异不在词错率，在**把偏置与判停做成 API 参数**（`context_bias`、`target_streaming_delay_ms`、`start/end_threshold`），把 ASR 变成一个可调的服务面而不是一个模型。
- **对自家 Clipstral（2026-11-30）**：同一周内两篇，路线一致——都强调"权重可自部署 + 指标口径自己定"，都不追参数规模。

## 社区评价

发布后被讨论最多的是三件事：**4.0% 对 Whisper 14.9% 的 FLEURS 差距**（被广泛引用为"开源 ASR 基线该换了"）、**$0.003/min 的定价**（对批式转写市场直接压价）、以及**用 cpWER 取代 DER 的方法论主张**——Mistral 另外单独发了一篇 `DER vs cpWER` 讨论这事，被 ASR 工程圈引用较多。判停的语义 VAD 也被拿来与 LiveKit 的 turn detector 对比。

（本篇未找到 HN/Reddit 上成规模的技术复盘帖。）

## 可复用的工程经验

1. **先审指标，再审模型**。DER 的"改进"可以通过一条合并规则拿到（同一批预测，DER 变好而模型没变强）。任何"我们在指标 X 上大幅提升"的结论，都要先做这种"纯规则能否复现"的对照。
2. **多形态部署用 token 切换，不要用多个模型**。语言强制、说话人分离、上下文偏置都是预填特殊 token，训练时 mask——一个模型 + 一套 API 参数覆盖批式/实时/agent 三种场景，运维面收敛。
3. **判停要用语义，不要用静音**。线性 head 挂在解码器隐状态上 + 双阈值状态机（0.33/0.5）+ `min_silence_ms`/`end_timeout_ms`，比纯 VAD 的误切率低；阈值暴露给调用方，比藏起来更好调。
4. **小模型靠文本骨干兜世界知识**。3B 级音频模型初始化自文本模型，对药品名、地名这类知识密集实体有明显收益——这是"用别人的语言能力补自己的模态能力"的低成本做法。
5. **上下文偏置要做成三种粒度**：术语表（最可控）、上文轮次（对话场景）、自由段落（最灵活）。只做 keyphrase 会逼用户先做预处理抽词。
6. **长上下文用 YaRN 分阶段扩，而不是一次训到位**；末段用 LR cooldown + 离线 DPO 收尾，是性价比很高的收口组合。
