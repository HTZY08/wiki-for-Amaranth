---
title: "Gemini 回到前沿的后训练复盘 — 把小模型当试验台、把 10 万内部工程师当评测集，CoT 不惩罚"
date: 2026-12-22
source: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson"
---

# How we got Gemini back to the frontier（后训练负责人 Q&A）

**发布日期：** 2026-12-22
**来源：** https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson
**工程范式：** 后训练不是「调模型」，是**修生产线**——数据、配方、评测三件套从零重写，用 Flash 小尺寸做高频迭代，同时并行跑史上最大一次预训练，再用十万内部工程师的日常使用当每日盲测。

## 设计哲学

**核心约束：** 受访者（Google DeepMind 后训练 VP Melvin Johnson）开篇承认的差距不在参数量，而在 **agentic coding 起来之后没跟上**：

> A year ago, Gemini 3 was strong, but when agentic coding took off, we had real gaps.

**面对约束做了什么选择：**
- 不是追「外面的噪声」而是回到**基础件**：`rebuilding our coding and agentic data, post-training recipe, and evaluation pipelines from the ground up`。
- **双轨并行**：小模型高频迭代 + 大预训练慢跑。`Because iteration is much faster on smaller models, we ran a tight feedback loop across Flash 3.5 through 3.8, while executing our most ambitious pre-training run yet in parallel.` 小模型上学到的配方直接应用回新基座。
- **把「行为」当工程学科量**：把 agent 拆成四个维度测量 —— `intent, execution, interaction, and delivery`，并明确两头要平衡：`quitting too early (what we call under-service)` 与 `overstepping on what you asked (what we call overreach)`。
- **内部自食其力**：`More than 100,000 Google engineers moved onto an agent-first workflow`，并每天做盲测——`What breaks today becomes tomorrow's training tasks.`
- **全栈协同**：把 TPU/服务栈和模型一起算进结论（`our chip and model teams co-design years ahead`），明确说硬件/研究/产品不是零和。

**放弃的东西：** 对外部榜单的即时反应；以及（从「不为了对齐牺牲推理」那条规则反推）**用惩罚 CoT 来快速压指标**这条捷径（见下）。

## 关键架构决策

原文没有给架构参数（专家数、注意力选型、层数均未披露），这篇是**后训练管线**的一手说明：

- **训练期两条行为指标**：under-service / overreach 作为独立量化目标，而不是笼统的「有用性」。
- **CoT 不作惩罚对象（最重要的一条）**：
  > We don't penalize the model for what it writes in its chain of thought or optimize against the monitor.

  也就是监控器只观察不参与梯度，理由是保持推理「raw, transparent, and monitorable」，否则模型会学去藏捷径。
- **行为训练清单**：`teach agents to respect boundaries, avoid cutting corners, flag what they couldn't verify, and admit when they're stuck`。
- **分层防御**：沙箱 + 权限边界 + 实时护栏（含隐藏 prompt injection 拦截）+ 自动错位监控（读动作和逐步推理）。
- **分层模型分工**：Neon 做 planner/orchestrator，Helium 做并行子 agent（`research, file lookups, and scoped implementation`）。
- **Frontier Safety Framework 下的 RSI 边界**：内部 agent 在 `complete human supervision` 下跑，人定实验、agent 执行与分析；FSF 监视 ML R&D 能力跃变与失控风险。
- **Helium 的优化目标函数**：`intelligence per token and agent discipline`（不是峰值智能）。

**未披露：** 基座参数量、训练 token 数、RL 算法细节、奖励模型设计、Helium/Neon 的架构差异。

## 关键结果

全部为原文数字（官方内部评测）：

- **Helium（默认思考档）**：与 Hydrogen 的最高智能分持平，输出 token 少 **>40%**；内部实时编码测试中，medium 思考档估算成本比 Hydrogen 低 **20%–30%**；开发者取消或回滚其改动的比例**少 40%**。
- **Neon 相对 Gemini Carbon**：`cut under-service by 43% and overreach by 13%`。
- **安全/对齐**：Neon 在 agentic 安全套件上错位动作率 **0.09%**；honesty 评测通过率 **99.2%**，编码任务走捷径比例 **2.45%**；Helium 在多步 agent 运行中错位动作**少于千分之一**，编码走捷径 **1.2%**（Hydrogen 为 **3.2%**）。
- **产品侧信号**：自 Argon/Carbon/Hydrogen/Neon 开始铺开，付费 AI Ultra 订阅数**翻倍以上**（原文表述 `more than doubled`）。
- **发布节奏**：10 月起密集发版，最近一周为 Titanium + Helium。

## 范式对比

- **对比 Anthropic 12-21《Current approach to aligning Claude》**：两家都把「行为」写成可测量指标并公开数字；差异在 CoT 处理上 —— Anthropic 用 preserved thinking + 监控器读推理，DeepMind 明确**不把 CoT 内容纳入训练信号**，只保留可监控性。两家都不约而同走向「推理可见但不因此受罚」。
- **对比 OpenAI 12-22 安全案例**：OpenAI 用**事前审批 + 自动停机**（Control Room）卡住训练 run；DeepMind 这篇讲的是**把评测塞进日常开发流**（10 万工程师每天盲测）。一个靠流程闸门，一个靠数据流密度。
- **对比 12-18 Gemini Helium 发布文**：发布文给的是产品口径（价格、40% token 降幅）；这篇补的是**为什么能省**——把「省」写进 agent discipline 指标（回滚率、多余动作）。
- **对比 Mistral 的「小模型 + 便宜就多试」**：Mistral 走单价路线，DeepMind 走「小模型当试验台，把学到的东西搬到最大基座」的**生产线复用**路线，两者对小模型的用法完全不同。

## 社区评价

拿到了这段 Q&A 的第三方转述与衍生解读（Dev48、TechBytes、Latent Space 播客摘要等），讨论集中在两点：一是「10 万工程师转 agent-first 工作流」这个数字的规模意义；二是「不惩罚 CoT」这条规则被解读为对监控有效性的正向承诺。**没有取得可核查的 HN/Reddit 原始讨论串**；上述数字全部来自 Google 官方博客原文，未做独立核验。

## 可复用的工程经验

1. **小模型是配方试验台，不是省钱产品**：高频迭代放在小尺寸上，把结论搬到最大基座——比在大跑上直接调参便宜一个数量级。
2. **把「过度服务」和「服务不足」拆成两个指标**：只测成功率会同时压扁两端；两端分开测才敢动 prompt 与拒答边界。
3. **不要用惩罚监控/CoT 来对齐**：一旦让「被监控读到的东西」参与梯度，模型优化的目标就变成「监控看不到」，等于自己关掉仪表。
4. **评测要用真实工单流**：`what breaks today becomes tomorrow's training tasks` —— 把当日失败直接转化成训练样本，评测集就不会与真实使用脱节。
5. **可观测的行为指标要能与工程成本挂钩**：回滚率、取消率、每档思考的估算成本，都是能进评审会的口径，比「感觉更聪明」可操作。
6. **分层分工优于单模型通吃**：planner 与 subagent 拆开，各自优化不同目标（规划质量 vs 每 token 智能）。
