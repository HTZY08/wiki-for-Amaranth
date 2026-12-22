---
title: "OpenAI Voyager / GPT-Ada — 前沿能力改成「邀请制接入」：先找合作伙伴，不进公开榜也不进公开 API 全量"
date: 2026-12-21
source: "https://openai.com/index/voyager"
---

# OpenAI Voyager 与 GPT-Ada

**发布日期：** 2026-12-21
**来源：** https://openai.com/index/voyager ・ 配套：https://openai.com/index/next-generation-game-development ・ 安全报告：https://deploymentsafety.openai.com/gpt-ada
**工程范式：** **发布方式本身就是架构**。能力按「问题—伙伴—用例」逐案授权（`We will grant access to partners on specific use cases based on the problems they want to solve`），另有「OpenAI 研究员代跑、模型不出实验室」的模式。**先招募问题，再决定放哪个模型。**

## 设计哲学

**核心约束：** 这一代能力里有一批是**直接加速造下一代 AI 的**。原文自己写道：

> Improvements in chip design and kernel optimization could significantly accelerate the development of future AI systems, while advances in robotics and physical engineering will require increasingly high standards of safety and reliability.

**做了什么选择：**
- **不公开发布、不排队**：Voyager 是**邀请制项目**（`starting OpenAI Voyager with a small group of these companies and research organizations`）。
- **两种合作形态**：`In some cases, partners will use our models directly. In others, our researchers will run experiments on their behalf using models still in development` —— 一种是把模型给出去，一种是**只给结果**。
- **按用例授权**：`We will grant access to partners on specific use cases`；原文把「迭代部署」作为原则（`Voyager builds on the principle of iterative deployment`）。
- **能力保留到「伙伴之外」的回流路径**：`We also plan to bring many of these capabilities to our broadly available models`。
- **工具不做壁垒，做分发**：GPT-Ada 可在 Codex、OpenAI API、伙伴平台使用（原文 Availability 节）。

**放弃的东西：** 一次性全量 API 发布、公开的可比榜单（绝大部分数字来自内部评测或伙伴 benchmark，且多未合入统一评测套件）；以及对「会加速 AI 研发」类能力的放任。

## 关键架构决策

**1) 安全门槛（按 Preparedness Framework 分级）**
- 原文：`Like GPT-6.3 Astra, GPT-Ada meets the Critical threshold for cybersecurity and the High thresholds for biological and chemical capabilities and AI self-improvement`。
- 做法是**不单独造一个安全等级，而是沿用 GPT-6.3 Astra 的级别，并在「部署方式」上降风险**（邀请制 + 用例审查）。这一层级的高风险能力，靠产品形态而不是靠拒答层来管。

**2) 把「能自写整个系统」当评测对象**
- 内部 Codex 工程师用 GPT-Ada **两天**做出一个 JavaScript 引擎（内部项目名 `jillclimb`），要求 `only safe Rust without the standard library or external dependencies`，工程师出的是设计、测试和约束。
- 过程指标：**2,130 词 / 88 条消息**把引擎推到 **>98% 一致性通过率**；全套产出共 **4,157 词 / 178 条消息**；agent 写了 **375,000+ 行非空代码与测试**（约每词输入 90 行）。
- 资源：**约 70 个 GPT-Ada agent 同时协作，累计 3,000 agent-hours**，平均同时用 **~270 CPUs、>1TiB RAM**，累计 **>12,000 vCPU-hours**；99,162 个测试中最终几乎全过。
- **原文自我定位**：`the model's architectural judgment let us provide a set of constraints and a goal, so agents could do the work.`

**3) 把优化对象从自家模型扩到别家模型**
- kernel 优化用 **Moonshot AI 的 Kimi K3.1-Pro** 当被测基线，在 **NVIDIA GB300 NVL72（72 GPU/柜）** 与 **AMD Instinct MI355X（8 GPU/台）** 上跑 **AgentX 1.0**，与公开最优实现比。
- 结果自报：GPT-Ada 写的 AMD 侧代码**按美元算**优于公开最优的 GB300 NVL72 实现；NVIDIA 侧在 **>300 tok/s/user** 时按美元算优于公开的 Vera Rubin NVL72 实现。
- 账单换算（**SemiAnalysis 验证**）：同样的流量，**1 亿美元硬件账单可降到 2,800 万**（取决于目标生成速度）。
- 另：agent 团队把 GPT-6.3 Astra 在 Codex 里的吞吐提升 **>30%**（延迟相当）。

**4) 芯片设计：从「写个 32 位核」升到「按规格做乱序 64 位核」**
- 任务：给**书面规格**，从零设计 64 位 RISC-V（RV64GC）核，**超过乱序参考核**且芯片面积不超标；微架构由模型自己定，模型写 RTL。EDA 工具检查，Spike 参照仿真比对。
- 结果：最大推理力度下 **90% 的设计满足全部三条标准**（在全部 held-out 负载上超过参考核）；通过设计的**估算吞吐平均为参考核的 5.0×**（GPT-6.3 Astra 2.1×，GPT-6.2 Astra 1.6×）。
- **GDPx**（SemiAnalysis 的芯片设计评测）：GPT-Ada **37.1（persistent 模式）**，**Claude Fable 5.2 为 15.6**（后者用 Max reasoning，非同一档位）。

**5) 自建 benchmark 之外的「能力切片」**
- **ForecastBench 回测**：824 题、来自知识截止后的 9 轮；相对「预测市场与预测社区共识」的 **Brier 分数误差降低 14.5%**（回测时限定只能搜到截止前已存档的网页）。
- **Diode PCB Gym**：最难题上**得分历史最高，超过对标前沿模型 2 倍以上**（原文自报）。
- **Mazda 合作**：候选模型设计使 CX-5 的仿真风阻降低 **9.3%**。
- **机器人**：内部 50 项任务（开密码锁、传送带分拣等），**在真实与仿真两侧均超过此前 OpenAI 模型**；钢琴任务《糖梅仙子》一段 20 分钟内从 **59 音错 12 音 → 全对**。
- **游戏**：两套（CRITTERZ 改编 + 原创 Bite Size Town）两周内完成，前者抽 600+ 独立建模物体做可破坏；单个鸭子/头盔资产 4 小时。**原文注明是 research preview。**

**未披露：** GPT-Ada 的参数/数据/训练细节、token 价格与限额、独立第三方复现、邀请名单与企业数。

## 范式对比

- **对比 Anthropic 同日三连发**：同一天，Anthropic 在**限制自己员工用新模型做能力研究**（14 天等待期，0.3% vs 12%），OpenAI 在**把新模型交给外部伙伴做芯片/kernel**。两家对同一风险的处置相反，但都把「前沿能力＝受配额管理的东西」。
- **对比 GPT-6.3 Astra 系统卡**：同属 Critical（cyber）；差别在**分发形态**——Astra 走公开，Ada 走邀请制。**同一安全等级的东西，可以用不同的发布通道发。**
- **对比 OpenAI 自家的「慢速发布」（如 12-18 Etched kernel 优化）**：那篇强调**把某家公司芯片上的 kernel 优化做成可外包的工作流**；这次是**模型自己会做，且对象包括竞品模型（Kimi K3.1-Pro）**——同一个题材从「工具链」走到「自主能力」。
- **对比 Anthropic「按请求拦截 + 自动 fallback」**：Anthropic 在**运行时**管理能力暴露；OpenAI 在**准入时**管理。**一个管请求，一个管合同。**
- **对比自家 GPT-6.2 Cyber**：Cyber 走的是窄领域专精 + 明确红线（Daybreak Red/Blue）；Ada 走的是**通用能力 + 用例审查**。
- **对比 Mistral Voxtral 3.1（同日，权重不开放）**：两家同一天都选择**不公开权重**，但路径不同：Mistral 把模型卖成 API/托管，OpenAI 把模型卖成**伙伴关系**。

## 社区评价

发布当日（12-21）社媒热度集中在两点：**「邀请制前沿」**和**「竞争榜单之外的比较」**（例如 GDPx 的 37.1 vs 15.6、Kimi 的 kernel 优化）。第三方对数字的质疑主要是**口径**：GDPx 里 Claude 用的是 Max reasoning 而 OpenAI 用 persistent 模式；芯片设计评测用的是估算吞吐（模拟指令/周期 × 估计最高主频）而非流片实测。**未取得可核查的 HN / Reddit 原帖**；可核查的一手材料是这个发布页与部署安全报告。

## 可复用的工程经验

1. **发布通道也是一种安全措施**：当能力可以加速自身研发时，「谁能拿到、用于什么用例」比「要不要加拒答」更有效。**把 access 做成产品功能。**
2. **「研究员代跑」是第三种形态**：既不是 API，也不是私有部署——**模型不出门，结果出门**。适合能力过强但合作价值明确的场景。
3. **自建评测要报「资源账」**：3,000 agent-hours / ~270 CPUs / 12,000 vCPU-hours / 每词 90 行代码——**这些数字比「两天做完了」更能说明方法是否可复制**。
4. **在同一套 harness 里测竞品模型**：把优化对象换成 Kimi K3.1-Pro，等于给「工具是否通用」做了一个很好的检验。**只测自家模型的优化器会高估泛化。**
5. **报数字要带对照档位**：persistent vs Max reasoning 被写在同一张图上，读者必须自己判等。**跨厂商对比时先写清档位与口径，再给分。**
6. **预算换算（$100M → $28M，SemiAnalysis 验证）是这类工程最好的说服形式**：把性能折算成钱，比给个加速比更有决策价值。
7. **需要「不安全」的能力，用「不会流出去」的通道**：robotics 段原文直说 `This work will demand considerably higher standards of safety and reliability`——**在推出前，先承认这个缺口，并把它写进发布条件。**
