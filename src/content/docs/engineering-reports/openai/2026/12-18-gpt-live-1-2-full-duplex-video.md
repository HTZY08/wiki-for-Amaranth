---
title: "GPT-Live-1.2 — 全双工从「听+说」扩到「听+说+看」：三路流并行，何时插话/何时转交给前沿模型由模型自己决定"
date: 2026-12-18
source: "https://openai.com/index/introducing-gpt-live-1-2/"
---

# GPT-Live-1.2：全双工音频 → 全双工视频

**发布日期：** 2026-12-18
**来源：** https://openai.com/index/introducing-gpt-live-1-2/
**工程范式：** 沿用 GPT-Live-1 的**全双工音频架构**，把它扩到**实时视频**：模型持续接收语音 + 摄像头/屏幕帧，同时**自行判断什么时候该说、什么时候该把复杂推理转交给前沿模型**。这是把「语音模型」做成**实时 multimodal 会话层（router）**的路线——它不负责最难的推理，负责**决定何时调用能推理的那一层**。新增一个 `speech_eagerness` 参数，把「多快插话」变成可调旋钮。

## 设计哲学

**核心约束：回合制语音的体验上限被「等你说完」卡住；而全双工一旦开了视频，「什么时候该开口」就成了产品问题，不是模型问题。**

原文的机制描述：`the model continuously processes speech and video frames from your camera or shared phone screen. At the same time, it determines when to speak or when to delegate more complex reasoning tasks to our frontier models.`

**关键取舍：**
- **把重推理外包**：Live-1.2 自己做实时感知与调度，难题交给前沿模型（`delegate more complex reasoning tasks to our frontier models`）。**这是一个两段式 agent，而不是一个全能模型。**
- **把控制权留给用户**：摄像头只在用户打开实时视频时才工作（`the camera is only active when you turn on live video`）。
- **默认替换而非并列**：上线即成为 Plus/Pro/Business/Enterprise 的默认语音模型，同时**退役了 Advanced Voice**（`no longer powered by Advanced Voice, which we retired earlier this month`）。

## 关键架构决策

- **架构与训练细节：原文未披露**（无参数量、无训练数据、无架构图）。只给了一条机制：全双工音频架构（GPT-Live-1 引入）→ 扩到视频。
- **调度分层**：感知/发言/转交在前，复杂推理交给 frontier models。
- **新参数 `speech_eagerness`**：调高 = 更快一来一回；调低 = 给用户更多停顿思考时间。
- **音色与语言**：ChatGPT 侧 **41 个独特音色、11 种语言**（本次新增 15 个）；API 侧 **40 个音色**（新增 10 个，覆盖土耳其语、普通话、西班牙语、韩语、埃及阿拉伯语、印度英语）。
- **分发**：ChatGPT（Plus/Pro/Business/Enterprise 默认语音模型，含 iOS/Android 实时视频与屏幕共享）、**Free/Go 用 GPT-Live-1.2 Quip**；同时驱动 **Codex 里的语音**与 **dot 通话**；API 可用。
- **系统卡**：单列《GPT-Live 1.2 system card》，本页只给概述。
- **安全增量**：新增**视频输入安全训练**；新增基于**实拍 + 合成素材**的视频评测；音频安全评测扩展到日常对话、敏感话题与青少年交互场景。结论口径：音频安全评测多数优于 GPT-Live-1.1；视频安全评测优于已退役的 Advanced Voice Mode；Quip 与 GPT-Live-1.1 Quip 大致持平。

## 关键结果

- **对比评测口径**：`GPT‑Live‑1.2 scored higher than or tied every other model we evaluated on 4 out of 5 video benchmarks`；语音侧 `scored higher than every other model on 4 out of 5 voice benchmarks`。
- **具体分数表本次未抓取到数值**（页面中两张表以图形呈现，正文未列数字）——**原文未在文本中公开具体数字**。可核实的一条来自评测注：Gemini 4 Live 只在 ProactiveVideoQA 的 WEB+EGO 子集上报告；**同一子集上 GPT-Live-1.2 为 50.6%**。
- **评测方法口径（写在脚注里，值得记）**：
  - 对比模型 Gemini Live Duplex 1 是 OpenAI **自己**通过 Gemini Live API 跑的（默认系统指令、medium thinking level）。
  - ProactiveVideoQA、Charades、RepCount-A 采用 **Thinking Machines Lab** 提出的流式评测协议。
  - AV-SpeakerBench 被改造成流式：给指令/问题/选项合成语音，视频保留原始音轨。
  - 语音侧分数取自 Artificial Analysis 与 τ-bench 的公开成绩，缺口由 OpenAI 自测补齐（非自家模型标星号）。
- **合作方实测（自报）**：
  - **Fin**：语音生成幻觉**降低一个数量级**，回答可靠性比 GPT-Live-1.1 **提升约 20%**。
  - **HubSpot**：80 个口述请求中 **79 个**被成功转交给 Breeze 在 CRM 里执行。
  - **Sable**：AI 员工「按对话节奏点击」的时机正确率 **94%**（对比 GPT-Live-1.1 明显提升）。
  - **noon**：更快、能干净处理打断与改口、阿拉伯语数字跨方言更准。
  - **Be My Eyes**（无障碍）：盲人/低视力用户实时视觉辅助。
- **已知限制（原文自述）**：可能漏掉快速动作、看错小字、或声称你做了一步其实跳过了。

## 范式对比

- **对比 Google Gemini Live Duplex 1（12-16，两天前）**：同赛道正面撞。Google 的做法是**双端点**（生产 Live 1 + 实验 Duplex 1，Duplex 仅英文、只进 AI Studio/API）；OpenAI 把全双工视频直接设成**全量默认**（含 app 的 Plus/Pro/Business/Enterprise）。Google 报 88.4%（Full-Duplex-Bench v1.5）与 AA 榜第 1；OpenAI 不报绝对值而是「5 项中 4 项领先」并给出对手模型的评测口径。
- **对比 ChatGPT 里的 Advanced Voice（本月退役）**：Live 线全面取代它——**视频安全评测的对比对象就是它**，说明被替代的是「回合式/半双工」语音。
- **对比 Skydive / computer-use 线**：Skydive 是「用声音操作电脑」，Live-1.2 是「用摄像头操作世界 + 调前沿模型」。两条线都是同一主张的另一面：**语音做入口，动作交给外层**。
- **对比 OpenAI Codex 语音能力**：Live-1.2 同时驱动 Codex 内的语音——语音入口正在从消费级产品往开发工具里扎。

## 社区评价

本次未取得可核查的 HN / Reddit 技术讨论原文。第三方报道集中三点：默认推送范围（全 tier 替换）、`speech_eagerness` 参数、以及**按分钟计价**的说法（有媒体报道 $0.05/min 音频、$0.07/min 视频，并含后台模型调用费——**该价格未在 OpenAI 官方页面正文出现，属二手信息，未经核实**）。

## 可复用的工程经验

1. **把「何时开口」做成一个显式参数**（`speech_eagerness`）。全双工系统里，等待阈值不是模型内部常量，是产品参数。
2. **两段式比一体式更容易上线**：实时层负责感知与调度，重推理外包。这样延迟和成本可以分开调。
3. **评测口径要写在正文不是附录**。他们明确写出「对手模型是我们自己跑的、用它的默认系统指令、medium thinking」——让读者知道这不是同条件对打。
4. **流式评测要引协议出处**（Thinking Machines Lab 的 streaming 协议）：同类工作互相引协议，结果才可比。
5. **给「退役旧模型」留对照**：拿将退役的 Advanced Voice 当安全评测基线，顺带完成新旧切换的论证。
6. **隐私边界要写进产品句子里**：`camera is only active when you turn on live video` —— 摄像头默认关，是设计不是配置。
