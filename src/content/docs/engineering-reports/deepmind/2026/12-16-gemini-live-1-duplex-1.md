---
title: "Gemini Live 1 / Live Duplex 1 — 语音线一分二：把「生产引擎」和「共享话轮」拆成两个模型，连上下文缓存都算进产品"
date: 2026-12-16
source: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1"
---

# Gemini Live 1 与 Gemini Live Duplex 1：同一个基座，两种会话假设

**发布日期：** 2026-12-16（作者 Slav Petrov, Vice President, Research；Tara Sainath, Distinguished Research Scientist）
**来源：** https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1 ；模型卡：https://deepmind.google/models/model-cards/gemini-live-1 、https://deepmind.google/models/model-cards/gemini-live-duplex-1
**工程范式：** 不再试图用一个语音模型覆盖两种需求，而是**按「谁掌握发言权」拆成两个端点**：`gemini-live-1` 是产能型（70+ 语言、2000+ 音色、多轮工具调用期间不断句），`gemini-live-duplex-1` 是实验型全双工（边看边说、可被打断、也会插话）。命名规则也跟着定死：正式版用纯版本号，实验版用能力名。同时把 **implicit context caching（缓存输入 token 打 95 折）** 写进发布口径——语音 agent 的成本结构就是缓存命中率。

## 设计哲学

**核心约束：语音 agent 的两类瓶颈根本不同——一类是规模和语言覆盖，一类是「等你说话」的轮次僵局。**

原文对旧范式的诊断：`"Even fast voice AI still relies on rigid turn-taking: you finish a request, wait for a reply, and if you drop in a quick 'yeah'... it abruptly cuts off and forces a pause."`

**架构选择（Duplex 1）**：`weaves incoming audio, live video, and its own speech into a single continuous stream`——**三路连续流并行**（你的视频、你的音频、Gemini 的音频），任何一路都不用暂停。原文用一句话描述：`three continuous tracks... running in parallel rather than taking turns`。

**放弃的东西：**
- Duplex 1 **放弃了多语言**（`Primarily optimized for English`）。
- 生产侧 **放弃全双工**——Live 1 仍是回合式生产引擎，换的是音质、语言数和工具调用期间的叙述流畅度。
- 两个模型都**没开放权重**，也没公布新的按分钟价格（原文指向 pricing 页，未在文中给数）。

## 关键架构决策

- **基座**：两个模型共享 `an upgraded foundation from our Gemini 4 Live model`。模型卡写得更直白：`primarily based on Gemini 3 Pro, with extended capabilities from Gemini 4 Hydrogen`。也就是**旧主干 + 新一代能力**的组合，不是全新训练。
- **命名体系**：沿用 Gemini Transcribe 1 引入的规则——正式生产用简称（Live 1），实验性用完整能力名（Live Duplex 1）。原文称这是为了标记 `a new era of audio models`。
- **上下文与输出（模型卡）**：
  - Live 1：输入 audio / images / video / text，上下文 **128K**；输出 audio + text，**64K**。
  - Duplex 1：输入 **连续流式 audio + video**，上下文 **64K**；输出连续流式 audio + text，**64K**。
  - 两个模型的 knowledge cutoff 都是 **2025 年 1 月**。
- **接口与传输**：Duplex 1 走 **Live Interactions API**，**WebRTC 与 WebSocket**，支持 **async tool calling** 与 **Google Search grounding**；Live 1 走 Gemini API（`gemini-live-1`）与 Gemini app。
- **成本工程**：两个模型都支持 **implicit context caching，缓存输入 token 5% 计价（95% 折扣）**。这一条和 benchmark 并列写在主文里，说明他们把它当产品能力而不是账单脚注。
- **安全分层**：Duplex 1 的两类新风险被点名——「短暂倾听反馈（mm-hmm）可能无意中肯定有害内容」和「必须在连续音视频流上做实时监控」；原文称已为连续交互调整安全评估与护栏。两个模型**每一条音频流都带不可感知的 SynthID 水印**。
- **安全规格（模型卡）**：Frontier Safety Assessment 借用了 **Gemini 3.7 Flash 与 Gemini 4 Hydrogen** 的评测结论，称两者未触及任何 Tracked/Critical Capability Level（T/CCL），并据此判断新模型不倾向触及。

## 关键结果（全部为 Google 自报）

- **Artificial Analysis Speech-to-Speech Index**：Duplex 1 首发 **第 1**，Live 1 升至 **第 3**。
- **Hume Real World VoiceEQ**（音色自然度、表达鲁棒性、问题转移、情绪理解、情绪对齐五项 1–5 分）：两个模型**均居榜首**。
- **Full-Duplex-Bench v1.5**（用户打断、倾听反馈、背景语音、旁支对话四项平均）：Duplex 1 **88.4%**，领先。
- **Sierra Tau-Bench 3.0 Voice**（多语言任务完成）：Live 1 **88.0%**，前代 **79.2%**（+8.8 点）。
- **自建新基准 LiveAV-Bench**：测实时音视频下的轮流发言与打断、实时视觉问答、屏幕理解、场景变化时的视觉幻觉；原文提供 research paper 链接。**该基准由发布方自建，非独立评测。**
- **上线范围**：两个模型当天进 Google AI Studio；Duplex 1 通过 Live Interactions API；Live 1 同时进 Gemini app（移动端）与 Gemini API。生态集成点名 Agora、Fishjam、LiveKit、Pipecat、Stream Agents、Vercel。

## 范式对比

- **对比 OpenAI GPT-Live-1.2（12-18）**：同一天同一赛道的正面对撞。OpenAI 把全双工从音频扩到视频，并在博客里写明「我们用 Gemini Live API 默认系统指令、medium thinking 评测了 Gemini Live Duplex 1」——两家互相当对手方。差别在**分发**：OpenAI 直接设为 ChatGPT 默认语音模型（Plus/Pro/Business/Enterprise）与 API；Google 是双端点（生产/实验分家），Duplex 只在 AI Studio + API。
- **对比本 wiki 的 Gemini 4 Live（12-02）**：Live 1 就是它说的「下一代引擎」；这条线一次性给出了**版本号/能力名**的命名合同，后续型号可以按规则预测。
- **对比 Gemini Titanium（12-16，同日）**：同一天里 Gemini 一条线在收紧（Titanium 只给过审防御方），一条线在铺量（Live 1 进 app+API）。Gemini 的组织行为是「能力分层」，不是统一放开。
- **对比小米 MiMo-V2.5-TTS 系列的「给 agent 一副嗓子」**：MiMo 把 TTS 当 agent 的输出通道；Google 把语音做成一个能插话的会话对象。一个是接口，一个是会话方。

## 社区评价

HN 相关帖子体量小（据转述约 70 分、十几条评论），**本次未取得可核查的 HN 原帖文本**。第三方转述中反复出现两点：一是命名混淆（为什么同时存在 Gemini 4 Live 和 Gemini Live 1），二是对缓存折扣的成本预期（有评论称相对 OpenAI 的 GPT-Live「省一大笔」，属早期个人印象，非实测）。

## 可复用的工程经验

1. **同一个基座，两种会话假设就该是两个端点。** 让生产端保持回合制（好测、好控成本），把全双工放在实验端点。合并成一个模型只会两端都平庸。
2. **给模型命名定死规则**：正式版 = 版本号，实验版 = 能力名。用户能凭名字判断「能不能上生产」，客服和文档成本一起降。
3. **语音 agent 的成本在重复上下文。** 95% 缓存折扣比压 per-token 单价更有效——上线前先算缓存命中率，再谈单价。
4. **「连续流」带来的安全问题是新的**：倾听反馈可能被算成「同意」。做主动式语音助手时，**确认语句必须与助听语义分离**。
5. **自建基准要说清是自建。** Google 同时发了基准、论文和 repo——对外提供了对等的评测工具，它自己说了什么就不重要了，别人能复测才重要。
6. **上下文窗口别按文本直觉给**：Duplex 1 只给 64K（连续音视频），Live 1 给 128K。流式模态的上下文预算比文本紧张得多。
