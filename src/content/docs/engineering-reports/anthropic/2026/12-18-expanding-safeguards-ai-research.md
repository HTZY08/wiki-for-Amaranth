---
title: "Expanding our safeguards on AI research — 把「不许帮你造更强的模型」写进权重：高风险的预训练环节直接封，退路是自动降级到旧模型"
date: 2026-12-18
source: "https://www.anthropic.com/news/expanding-safeguards-ai-research"
---

# Expanding our safeguards on AI research：从「拒答过滤器」升级到「能力税」

**发布日期：** 2026-12-18（作者 Sam McCandlish，联合创始人 / Responsible Scaling Officer；页面 12-19 有修改记录）
**来源：** https://www.anthropic.com/news/expanding-safeguards-ai-research
**工程范式：** 三层防御——**训练期削弱能力**（`training changes`，写进模型本身）+ **请求期拦截并可见降级**（`blocks with fallback`）+ **自家流程减速**（预训练延期 ≥6 周、14 天等待期）。起点不是「模型会说坏话」，是**把 `compute multiplier`（CM，算法换算力的乘数）当成危险品来管**：`A multiplier that once took humans over a year to find might now be found by a state-of-the-art AI model in hours.`

## 设计哲学

**核心约束：芯片可以管出口，想法管不住。** 原文原话：`compute multipliers are ideas. They can be found in cheap experiments, and can spread via published papers, leaks, or shared code—or simply by researchers changing jobs. Once shared, they cannot be recalled.`

**在这条约束下做了什么选择：**
- **选「能力上限」而不是「行为约束」**：`They affect capability by limiting what Claude knows; they don't target how it acts.` —— 这是和 RLHF 拒答层完全不同的机制，**它不判断你在干什么，它只是不知道怎么做**。
- **选「面向所有人默认生效」而不是「只拦可疑者」**：`partly because we often can't tell who's behind a request`。原文直接承认会有误伤：`some legitimate research will be blocked, and sometimes some unrelated work, as well.`
- **选「可见降级」而不是「静默削弱」**：回指 6 月的一次静默削弱事件——`We did this so that we could target the safeguard more narrowly... triggering the safeguard invisibly was the wrong choice.` 现在改成：`Blocked work will fall back to an earlier Claude model automatically in our apps, and API developers can opt in.`

**放弃的东西**：**一部分诚实的研究场景**（原文：`we expect this approach to be unpopular`），以及**部分相邻的合法工作**（承认会误伤 LLM 训练相关的工作）。

## 关键架构决策

**1) 拦截清单（对象级）**
- 从**下一代 Opus** 起封：**预训练数据 / tokenizer / 模型架构 / 优化器 / scaling（所有模型规模）**。
- **不封**：绝大多数 **RL** 与 **kernel** 工作（`Most reinforcement learning (RL) and kernel work won't be blocked on our next Opus model`），但明示未来可能扩到 RL。
- **范围**：coding 与非 LLM 的机器学习工作（金融模型、推荐、反欺诈）不在目标内。
- **机制**：app 内自动降级到更老的 Claude；**API 开发者需自行 opt-in** 才有回退。

**2) 训练期修改（容量级，自 Fable 5.2 起，11 月上线）**
- 削弱的方向：`developing pretraining methods, AI architectures, and kernels`。
- **针对 kernel 用训练修改而不是拦截**，理由是保留相邻用途：`such as GPU code for video games`。
- **只对最高风险项叠加拦截**：`for the highest-risk work... we also use blocks as "defense in depth."`
- **验证口径**：Fable 5.2 在 honesty 上**不低于**「未做此修改的版本」，在幻觉、通用编码、传统 ML 上**在噪声范围内**（原文图 1、图 2 的结论原文写为 `within noise`）。
- **目标线**：`keep these models from advancing substantially beyond the capabilities of Claude Opus 5.5 in this area` —— 用 **Opus 5.5** 当能力天花板基准。

**3) 内部 vs 发布的差别（原文自答「你们是不是自留能力」）**
- 内部研究模型**不加这些限制**；理由是**可管理性**：`When our models help us find a compute multiplier, we can guard it, test the models we build with it, and slow down if we need to. When a released model helps someone else find one, we can't do any of that.`

**4) 流程减速（自报）**
- 下一次重大预训练 run **延期至少 6 周**（原因：模型权重安全与 alignment）。
- 正在测试**先用新前沿模型做能力研究前的 14 天等待期**。
- 给外部评估者**接近员工级**的系统访问权限。
- 政治层面：自称支持**覆盖所有前沿开发者（含自己）**的立法，等待期**60–90 天**，政府有权阻止训练或发布。

**未披露**：拦截的分类器实现、训练修改的具体技术手段与数据配比、误伤率量化、下一代 Opus 的发布日期（原文不给时间）。

## 关键结果

**这篇没有 benchmark。** 它给的是三样可核查的东西：**清单范围、验证式声明、时间量纲**。
- 声明类型可核查：Fable 5.2 的 honesty ≥ 对照版、幻觉/编码/传统 ML 在噪声内。
- 时间量纲：预训练延期 **≥6 周**；等待期 **14 天**（自测）／主张立法 **60–90 天**。
- 受众批评的具体落点：Hugging Face CEO Clem Delangue 公开批评此举「会把权力和能力集中到更少的人手里」（第三方报道 electe.net 的转述）——**指出这套设计的结构性问题是「只有头部实验室有能力自留无限制版本」**。

## 范式对比

- **对比 OpenAI《Staying in the loop》（12-18，同日）**：同一天、同一主题的两种答案。OpenAI 测的是**人还能不能说出 agent 干了什么**（51% 正确率 / 随机 33%）；Anthropic 直接**把某些能力从模型里扣掉**。一个在补监督，一个在减供给。
- **对比 Anthropic 自己《AI R&D Risk Update: December 2026》（12-10）**：12-10 那份是风险评级与预训练延期（11 月 → 1 月），这篇是**把延期以外的永久性动作说清楚**——延期是时间，训练修改是结构。
- **对比 出口管制逻辑**：芯片管制的抓手是物理稀缺；此文的论点是 `algorithms 更难 contain`，所以**在模型发布端动手，等于把管制点从工厂移到权重**。
- **对比 6 月的静默 safeguard**：同一家公司三个月内把「静默削弱」改成「可见降级 + 文档说明」。**机制不变，透明度是唯一改动**——这个修正本身比这次的新政策更有工程参考价值。
- **对比 各家 system card 的「拒答率」口径**：那些都在测**某个请求会不会被拒**；这篇明确说**训练期改动不按请求触发**（`aren't triggered by particular requests`），因此**拒答率这种指标对这个机制不适用**——评测口径需要重做。

## 社区评价

第三方报道集中在三点：**范围（预训练全栈）**、**对 API 用户的 opt-in 回退门槛**、**内部模型豁免**。争议最集中的是**豁免**：Hugging Face CEO 的「权力集中」批评（转述，见上）。AP / Venture Atlas / TimesLIVE 等转述普遍引用 Reuters 的「延期 ≥6 周 + 14 天等待期」——**这些数字来自这篇正文，属一手**。未取得可核查的 HN / Reddit 原帖。

## 可复用的工程经验

1. **把安全动作分成「改能力」和「看行为」两类，并分开交代**。改能力（训练期削弱）**不产生拒答**，因此**不能用拒答率评测**——先想清楚机制，再选指标。
2. **拦截要留可见的退路**。原文的 `Any blocks will be visible to the user, and when they're applied, users can continue blocked work on an earlier Claude model.` —— **降级方案是产品功能，不是漏洞**。
3. **承认误伤率并公开说**，同时给出改进承诺（`we're working on making the blocks more accurate`）。不承认误伤的过滤器，最后会被用户当 bug 报。
4. **用「能力天花板」当目标而不是「禁止清单」**：`keep models from advancing substantially beyond Claude Opus 5.5 in this area` —— **可核查的目标线，比无上限的"降低风险"更容易做回归验证**。
5. **给改动做副作用回归**（honesty / 幻觉 / 通用编码 / 传统 ML 四项对照）。**安全改动一定要有能力副作用表**，哪怕只写「在噪声内」。
6. **单点判断不了的，叠两层**：原文对最高风险项同时用训练修改 + 请求拦截（`defense in depth`）。**别把安全的全部重量压在一个机制上。**
