---
title: "Mistral 5 Nano / Flash（NemoChonk）— 不追万亿参数：7B 激活打「单位美元智能」，把可自查的前沿网络防御留在自己机房"
date: 2026-12-17
source: "https://mistral.ai/news/mistral-5"
---

# Mistral 5 Nano / Flash：参数只用来换「单位美元智能」，网络防御做成自托管筹码

**发布日期：** 2026-12-17（Preview；同步放出 Hugging Face 权重与 API）
**来源：** https://mistral.ai/news/mistral-5
**工程范式：** 放弃"总参数竞赛"，把两个模型都停在**激活参数极小**的位置（Nano **95B 总参 / 7B 激活**，Flash **422B / 24B 激活**），全部卖点落在两条：**AA Intelligence Index 的帕累托前沿**（Flash **40.4**）+ **单卡可装的前沿网络防御**。这是 Mistral 第一次把"主权可用性"（自托管、不依赖美国 API）直接写成安全论点。全文没有一行架构细节，全部是索引分、价格、拒答率——**这是一份以商业与治理定位为主的发布，不是技术报告**。

## 设计哲学

**核心约束：前沿能力被 >1T 参数的模型垄断，而自建机房的人装不下。** 原文：`"The current leaders in general intelligence are behemoths at sizes over 1 trillion parameters... efficiency is critical to scale. This is especially true if you want to host it in your own datacenter or VPC."`

**两条不同的约束，两个不同的尺子：**
- **成本约束** → 用"智能/价格"帕累托。官方称两个模型拿走开放权重在 AA Intelligence Index 上前五名中的**两席**；Flash 40.4 分，定位"90% 的 AI 工作量"。
- **可获得性约束** → 用"能不能在自己的基础设施上跑"。他们点明：最强的网络安全模型通常只在美国供应商的托管 API 里，`"can change pricing, restrict access, or suspend service on short notice"`，所以把 cyber 能力当成主权筹码。

**放弃的东西：** 不做旗舰级规模（不碰 1T+），不公开架构/训练数据/上下文窗口（本次博客未披露），Preview 状态承认"more improvement coming soon"、外部红队结果要等**1 月初**。

## 关键架构决策（披露范围内）

- **模型规模**：Nano **95B 总参 / 7B 激活**；Flash **422B 总参 / 24B 激活**。均为 MoE（博客明确称 open-weight MoE）。
- **合作训练管线**：与 NVIDIA 在 **DSX AI Factory Platform** 上、通过 **Nemotron Coalition** 完成；分工写得很清楚——**预训练由 Mistral 与 Nemotron 预训练团队共同做，后训练由 Mistral 完成**。这是本文唯一披露的"训练策略"级信息。
- **定位差异**：Nano 主打"高吞吐、延迟/成本敏感的推理与 agent 任务"，强调 **单张 NVIDIA Hopper GPU** 可服务；Flash 主打 agentic 与 coding。
- **许可证**：**Mistral Ecosystem Open-Weight 5**，官方称是"修改版 MIT"——`"free to use unless you are making a lot of money from them (model hosters or big companies)"`，测试与评测不受限。这是"开放权重但挡住转售商"的第三类许可路线（区别于 Apache 2.0 与纯研究许可）。
- **分发**：权重在 Hugging Face；同时在 OpenRouter、Mistral 平台提供（第三方报道称首发是在 X 上只贴两个磁力链，点名文件名 `NemoChonk.2026.Nano.95BA7B` / `NemoChonk.2026.Flash.422BA24B`；本条来自第三方转述，非官方博客内容）。
- **安全后门（正向）**：KYC 合作方可在**审查过的项目**里移除对两用 cyber 任务的防护——即"把安全限制做成按身份可配置"。

## 关键结果（数字均来自官方博客）

- **价格**：Flash **$0.21 输入 / $0.025 缓存输入 / $0.60 输出** 每百万 token；Nano **$0.105 / $0.0125 / $0.30**。
- **智能**：Flash **40.4**（AA Intelligence Index）；官方表述为同体量（"significantly smaller"）里超过所有美国产开放权重模型，并与 DeepSeek、GLM、Qwen 的"最新模型"同档。
- **网络防御**：Nano 在 **AA Cyber Index** 的防御任务上与一个**体量为它 28 倍**的模型并列开放模型最高分，且**单卡可跑**（官方说法：同等 cyber 分的开放模型需要一整个 GPU 集群）。
- **拒答率**：多个 cyber 基准上初测 **97.7%–100%**（CyberSecEval 4 / StrongREJECT / JailbreakBench），官方称**不低于** Kimi K3.1 Pro 与 DeepSeek V4.1 Flash 1214。
- **测试状态**：外部红队**仍在进行**，结果"to follow in early January"；API 上仍套用上一代旗舰同款 moderation guardrail。
- **未披露**：注意力机制、专家数/粒度/路由、是否 MTP、上下文长度、训练 token 量、逐项 benchmark 数值、思考模式细节。

## 范式对比

- **对比中国侧大厂开放权重**（本 wiki 已收录 M4 / Kimi K3 / GLM-5 / Qwen4）：对方是"总参数 2.4–2.8T 走前沿 + 激活 60–100 级别"，Mistral 反着来——**总参数也压到 422B**，用"同分但小 3–6 倍"讲故事。代价是最高分仍不在开放权重第一梯队（Flash 40.4 对闭源前沿的 79 类 Decision/AECI 尺度不可直接比）。
- **对比美国侧开放权重**：它的差异化不是分，而是**"非美国供应商 + 自托管 + 许可挡转售"** 这三件组合；博客自己承认对手是"90% 工作量"而非最难的 10%。
- **对比同月 Anthropic / OpenAI 的 cyber 路线**：那两家把前沿 cyber 能力放进**分级门控的托管访问**（例如本 wiki 已收录的 GPT-6.3 Astra system card 判 Critical for cybersecurity）；Mistral 的回应是"你门控，我敞开放到你自己的机房"，但用**拒答率**和 KYC 审查程序来对冲双用风险。这是同一约束下的相反解法，值得对照读。

## 社区评价

本次扫描未取得可核查的 HN / Reddit 讨论原文。第三方报道的主要疑问是两个：**（a）** 许可条款里"making a lot of money"的界定被质疑文案化（第三方描述其措辞不构成精确阈值）；**（b）** 首发窗口内没看到架构细节，许多"最佳开放模型"的比较只能看 AA 索引分。官方博客未提供逐项 benchmark 表。

## 可复用的工程经验

1. **"激活参数"是价格，不是广告词。** 同样的索引分里，24B 激活 vs 100B 激活直接决定单卡能否上线；要自托管就应把"单 GPU 可服务"当硬指标，而不是先看总分。
2. **把预训练/后训练的边界写清楚能省很多质疑。** 这篇博客唯一的技术性披露就是"联合预训练 + Mistral 自己后训练"——合作项目的资历与责任边界必须这样写，不然权重归谁、改了什么永远说不清。
3. **安全能力用"拒答率区间"报，比用"我们很安全"可核查。** 97.7%–100% + 具体基准名 + 明确对比对象（Kimi K3.1 Pro / DeepSeek V4.1 Flash 1214），是可以被第三方复测的口径。
4. **许可分层要想清楚"谁在赚钱"。** 挡 hoster、挡大企业、放开测试，本质是把"开放"的收益保留给能力建设者而不是转售商；这是开放权重阵营里正在分化的第三种做法。
5. **Preview 就别报最终数字。** 红队没做完就说明"1 月初再发"，比硬填一个拒答率数字更能留住可信度。
