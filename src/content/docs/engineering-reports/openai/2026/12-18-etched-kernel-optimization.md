---
title: "From better models to faster inference with Etched — 给一份文档和数值容差，28 小时把陌生芯片的 kernel 打到 roofline 的 97%"
date: 2026-12-18
source: "https://openai.com/index/faster-inference-with-etched"
---

# From better models to faster inference with Etched：kernel 工程变成 agent 的搜索问题

**发布日期：** 2026-12-18
**来源：** https://openai.com/index/faster-inference-with-etched
**工程范式：** 把「为新硬件写 kernel」从**工程师的经验活**改写成**带数值约束的搜索循环**——输入只有芯片架构文档 + 一个 roofline 上限 + 一个数值一致性门槛（cosine similarity / KL divergence），模型自己反复改写、测速、收敛。覆盖范围不是「会写 CUDA」，是**对训练数据里完全没出现过的指令集做泛化**（原文：`Etched's architecture and programming environment were not included in our models' training data`）。

## 设计哲学

**核心约束：硬件比模型换代更慢，但新硬件的软件栈永远是瓶颈。** 原文开头一句就把问题框死了：`Developing and optimizing kernels for new silicon has traditionally required a deep understanding of the target hardware and painstaking kernel engineering.`

**这次换掉的是什么：**
- **换掉「先看源码再改」**：LeetCode 式的代码题换成「文档 + 反馈信号」。原文描述机制时只说了 `using measured feedback to discover which changes work` —— **反馈来自实测吞吐，不是来自代码审阅**。
- **换掉「跑得够快就行」**：每一步都要过数值门槛。原文两处都写 `numerically accurate`，并给了具体门槛 `>0.999 cosine similarity`（prefill 侧）与 `KL divergence ≤ 0.015`（decode 侧）。
- **放弃的东西**：没有给出「人类参与了多少」这个变量。原文全篇不写用了哪个模型、不给人类提示的比例、不公布代码。**它要证明的是能力存在，不是流程可复现。**

## 关键架构决策

- **优化目标显式化**：roofline（原文定义 `Roofline estimates the performance ceiling for a workload given the hardware's compute and memory-bandwidth limits.`）做上界 → 97% of roofline 成为可报告的量纲。**有上界才能说"接近极限"，没有上界只能说自己比自己快。**
- **约束与目标分列**：正确性用 cosine / KL，性能用 tok/s per chip。两者不同源，避免用「跑得快」掩盖「算错了」。
- **从零写 vs 改现成的，两条都跑**：从零写（Gated MLA kernel）与在既有最优实现上继续榨（Kimi-K3 2.8T prefill、DeepSeek-V3.1 decode）分别验证。
- **kernel 类别覆盖**：Gated MLA（注意力）、KDA Decode（线性注意力解码）、prefill / decode 两个阶段——同一套方法跨 kernel 类。
- **模型侧参数、训练方法：原文未披露**（未写用了哪个模型、未写 agent 脚手架、未写搜索步数）。**唯一暴露的是「单次任务时长」这个量纲**：28 小时 / 30 小时。

## 关键结果

全部为 OpenAI 自报，无第三方复现（原文未引用任何外部评测）。

**从零写（核心结果）**
- Kimi-K3 **Gated MLA** kernel：给 Etched 的编程模型与架构文档，**28 小时**优化到 **roofline 的 97%**，cosine similarity **> 0.999**。

**在已有最优实现上继续优化**
- **Kimi-K3-2.8T prefill**：每芯片吞吐 **+14.2%**，耗时 **30 小时**，基线是「expert kernel engineers **和 AI agents** 都已经优化过」的版本（原文：`Starting from a Kimi-K3 implementation already optimized by both expert kernel engineers and AI agents`），cosine > 0.999。
- **DeepSeek-V3.1 671B decode**：并发 **C=1 +27% / C=16 +49% / C=256 +116%**，每档 KL divergence **≤ 0.015**。
- **Kimi KDA Decode kernel**（并发 8）：相对工程师基线 **+21.25%**。

**口径边界（原文自己交代或第三方指出）**
- 并发越高收益越大（27% → 116%），说明收益来自 **batch 维度的访存/kernel 调度**，不是单请求延迟的魔法。
- 第三方评注（ryanhan.ai 的 brief）指出四个未交代项：**未写用了哪个模型、未量化人类引导比例、decode 改动非 bit-exact（KL ≤ 0.015）、基线是 Etched 自己的、没有与 GPU 对照**。这四条都属于「原文没写」，按项目规则记为**未披露**。

## 范式对比

- **对比 传统 kernel 工程（CUDA/Triton 路线）**：传统路线要读懂微架构文档 + 手写 + profiler 一轮轮改；这里把同一循环交给模型，**时间单位从「团队周/月」换成「小时」**（原文：`achieving in hours and days what historically has taken teams weeks and months`）。
- **对比 DeepSeek DeepInfer（12-01）**：同一命题的两种解法。DeepSeek 走**机房内部算子 + 调度细化**的自研推理栈；OpenAI 这篇走**让模型去适配别人的芯片**。一个向内压存量，一个向外扩平台。
- **对比 Meta Muse Glimmer 1.5（12-18，同日）**：Meta 把成本打到消费者的一张卡上（30B dense + 4-bit KV），OpenAI 这篇把成本打到「新加速器的软件栈」上。**同一天，两家都在解决「推理太贵」，一个改模型尺寸，一个改 kernel 生成方式。**
- **对比 自家 GPT-6.3 Astra 的 persistent mode（12-11）**：persistent mode 把「跑几个小时」写成产品特性；这篇是同一能力在**系统工程场景**的用例——不是解题，是调优。
- **对比 Etched 自身叙事**：Etched 长期卖「transformer 专用 ASIC」，此文的隐含前提是 **ASIC 的软件栈可以靠模型自动补齐**，否则专用芯片的 adoption 成本永远卡在编译器工程师数量上。

## 社区评价

第三方反应集中在「**这说明 agent 能进硬件栈**」与「**数字全是厂商自报**」两端。可核查的转述（letsdatascience / brocker / aiweekly）都标注了：结果会意味着「把 weeks-to-months 的专家瓶颈变成 hours-to-days 的自动循环」，但**绝对吞吐、代码是否开源、其他硬件上的结果均未披露**。未取得可核查的 HN / Reddit 原帖讨论。

## 可复用的工程经验

1. **给 agent 优化任务时，必须同时给三样**：文档、数值门槛、性能上界。缺上界 → 它会无休止地微调；缺数值门槛 → 它会用错的答案换速度。
2. **用 cosine / KL 做硬门槛而不是「看起来对」**。原文在 decode 侧报 KL ≤ 0.015，而不是「输出一致」——**把数值容差写成可判定的数字**，循环才可自动收敛。
3. **在「人类+AI 都调过的代码」上再跑一遍**，是最有说服力的基线（+14.2% on 已优化版本）。做 agent 性能工时，**别只和手写初版比**。
4. **报告并发分档而不是单一数字**（C=1/16/256）。收益随并发单调放大，这条信息直接告诉使用者「该在什么负载用它」。
5. **能力声明里最值钱的一句话是「不在训练数据里」**。要证明泛化，就把「训练时没见过」写成显式条件，而不是含糊说「新硬件」。
