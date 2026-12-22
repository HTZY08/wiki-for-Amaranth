---
title: "Voxtral 3.1 — 语音模型的小版本迭代：不改价格也不放权重，用「接得上现有管线」的四个 SKU 卖托管"
date: 2026-12-21
source: "https://docs.mistral.ai/resources/release-notes"
---

# Voxtral 3.1 语音模型家族（Public Preview）

**发布日期：** 2026-12-21（release notes 标记；模型生命周期页列出四个 3.1 版本日期为 2026-12-16）
**来源：** https://docs.mistral.ai/resources/release-notes ・ 模型生命周期：https://legal.mistral.ai/ai-governance/models/voxtral-3
**工程范式：** 语音不单独做「一个大模型」，而是**按延迟/成本/语言数切成四个 SKU**（批量转写两档 + 实时流式一档 + TTS 一档），**3.1 只打点、不涨价、也不公开权重**。和 Mistral 同期其他发布一样，卖的是「能在 EU/US 托管或私部署的完整管线」。

## 设计哲学

**核心约束：** 语音场景里，**准确率、延迟、语言覆盖、部署地域四条要求互相冲突**，一个模型压不住。原文选择是**不改架构、不涨价格、加版本号**：

- **分档而不合并**：Small（精度）／Mini（成本）/Realtime（延迟）/TTS（生成）四条线各自迭代。
- **价格不动**：`Pricing unchanged: $0.0035 to $0.008 per minute transcription, $13 per million TTS characters`（第三方 AlphaSignal 12-21 转述，与 10 月的 Voxtral 3 档位一致）。
- **不开放权重**：3.1 版本**未提供可下载权重**（第三方转述：`the 3.1 release notes do not announce downloadable weights`），与 10 月 Voxtral 3 家族同属托管/协商自部署形态。
- **地域是产品的一部分**：EU 与 US 双区域托管 + 私部署需与销售团队单独谈。

**放弃的东西：** 权重开放（Mistral 早期以开源著称的路线在这里让位给托管）/ 单一超大语音模型带来的表述简洁性。

## 关键架构决策

**1) 四个 SKU 的分工（原文/官方 release notes 与第三方汇总）**

| 模型 | 用途 | 关键参数 | 价格 |
|---|---|---|---|
| Voxtral Small Transcribe 3.1 | 高精度批量转写 | **54 语言**；支持 diarization（说话人分离） | **$0.004/分钟** |
| Voxtral Mini Transcribe 3.1 | 快批量转写 | **4B 参数** | **$0.0035/分钟** |
| Voxtral Mini Transcribe Realtime 3.1 | 流式识别 | **46 语言与方言**；**end-of-turn detection** | **$0.008/分钟** |
| Voxtral Mini TTS 3.1 | 语音合成 | **39 语言**、**43 个预置音色**、支持声音克隆 | **$13 / 百万字符** |

**2) 延迟在「回合结束」处做文章**：Realtime 3.1 采用**语义式 end-of-turn 检测**，第三方转述称在回合结束判定后 **200 ms** 给出最终转写。这条设计延续 12-01《Voxtral Transcribe 3: Under the hood》里的路线——**用语义 VAD 取代静音判停**，说明 3.1 是沿已有语义检测器的小版本。

**3) 承载骨干没变**：Voxtral 3 的 Small 版挂在 **Mistral Small 4**、Mini 版挂 **Ministral 3B**（10-20 与 12-01 两份材料）。最新一轮 release notes 未重述骨干变更，**是否换骨干原文未披露**。

**4) 上下文偏置（context biasing）保留**：给术语/自由文本、含干扰项也可提升召回（Voxtral 3 的 Earnings-22 keyphrase recall 语境输入下 94.6% vs 无 81.4%，厂商自报）。3.1 版本未单独给出新的 recall 表。

**5) 明确的「不完美」**：3.1 仍标 **Public Preview**——`features, APIs, and pricing may shift before GA`（第三方引述模型页）。

**未披露：** 模型参数量（除 Mini 的 4B）、自托管 GPU/VRAM 需求、训练数据、每语言 WER 分项。

## 关键结果

- **相对竞品**：Mistral 称 Small Transcribe 3.1 在**全部 21 个测试语言**上的错误率比 **ElevenLabs Scribe v3 少 37%**；并称在 withDavidAI 的公开转写榜上**排第三**（第三方转述，未给原始表格链接）。
- **TTS**：Mini TTS 3.1 在 **Artificial Analysis Voice Arena** 上与 **ElevenLabs Eleven v4 持平**，价格约为其 **1/6**（第三方转述的厂商自报）。
- **语言覆盖**：Small 54 语言；Realtime 46 语言与方言；TTS 39 语言。
- **价格档位**：转写 $0.0035–0.008/分钟；TTS $13/百万字符。**未变**。
- **对照上一代（10-20 发布、12-01 深潜）**：Voxtral 3 的 FLEURS 45 宏平均 WER 为 Small 4.1%/4.0%（强制/推断）、Mini 4.9%/4.9% 档，与 Microsoft AI Transcribe 2（4.1%/4.0%）同档，Whisper large-v3 16.0%/14.9%。**3.1 的相对比较换了对象（对 Scribe v3），未公布新的绝对 WER 表**。
- **口径提醒**：以上为厂商自报 + 第三方转述；3.1 **未发布独立复现**。

## 范式对比

- **对比 12-01《Voxtral Transcribe 3 深潜》**：那份是该系列的**架构/评测方法学**文章（cpWER 代替 DER、语义 VAD、53 语言 FLEURS）；3.1 是**版本更新**，**没有再发一篇深潜**——**同一家族从「讲方法」切换到「打补丁」。**
- **对比 OpenAI GPT-Ada（同日）**：两家同一天都选择**不公开权重**，一个卖伙伴关系（Voyager 邀请制），一个卖托管 + 区域合规。**开放权重的路线在两家都不是默认档。**
- **对比 Anthropic 的「不涨价格但能力升级」**（Opus 5.6/Sonnet 5.6 同日，价格 $4/$20、$2/$10 未变）：同一天两家都选择**价格不动、能力换代**——对 API 客户来说这是最容易被忽略的涨价/降价信号。
- **对比 Mistral 自家 12-17 NemoChonk**：那篇是**能力型旗舰**（7B 激活打「单位美元智能」）；Voxtral 3.1 是**管道型部件**——语音不争榜，只争「接进去不用改架构」。**一家公司里两条不同节奏的线。**
- **对比 Whisper（open-weight 基线）**：3.1 的竞争宣发**不再对 Whisper 比 WER，而比 Scribe v3**。**开源基线退场，商用竞品上位**——这也是这条线「商业化程度」的信号。

## 社区评价

第三方（AlphaSignal 12-21）把重点放在**价格**（「六分之一价格」）与**权重不可下载**两点上；业内分析普遍指出该系列为 **Public Preview**，价格与 API 可能变化。**没有取得可核查的 HN / Reddit 原帖**；可核查的一手材料是 release notes 的 12-21 条目与法律页的四条 12-16 版本记录。

## 可复用的工程经验

1. **语音/多模态这类「管线部件」，版本粒度应该按延迟与成本切，不要合并**。四个 SKU 各卖各的，比一个大模型更容易嵌进不同产品。
2. **小版本只打点、不涨价、不发长篇技术文**，是成熟期的正确形态。**每次迭代都要新论文/新方法学，说明这条线还没稳定。**
3. **提前把「何时会变」写进产品标签**（Public Preview）：避免客户按 GA 的假设做容量规划。
4. **模型卡的日期和发布公告的日期要对得上**：release notes 写 12-21、法律页四条写 12-16——**做集成时以法律页/模型卡的版本日期为准，以 release notes 为准判断「什么时候别人能拿到」。**
5. **换竞品基线就是换叙事**：3.1 从「踩 Whisper」到「踩 Scribe v3」，说明该线的定位从开源替代品**转到商用替代品**。对采购方来说，**看它比谁，比看它说自己多强更有用**。
6. **地域与部署是语音产品的硬约束**（EU/US 托管、私部署需谈判）：如果客户有数据出境顾虑，**这条竞争点写在价格之前**。
