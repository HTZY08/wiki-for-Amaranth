---
title: "Gemini Helium — 主力指标不动，把省下来的都算在「输出 token 数」上：少 40% token、少 40% 被回滚的代码"
date: 2026-12-18
source: "https://deepmind.google/blog/introducing-gemini-helium"
---

# Gemini Helium：中档思考水平的「单位美元智能」

**发布日期：** 2026-12-18（作者 Koray Kavukcuoglu, SVP, Google DeepMind and Chief AI Architect, Google）
**来源：** https://deepmind.google/blog/introducing-gemini-helium
**工程范式：** 这是 Gemini 4 家族的「高频/高频次路由档」：**在默认思考档位下打平 Gemini Hydrogen 的最高智能分，但输出 token 少 40% 以上**。它不在能力上限上争，而是把**「同样答案要花多少 token、多少轮、多少被打回的编辑」**变成主指标——写得比 Hydrogen 短、动手比 Hydrogen 少、改得比 Hydrogen 准。价格 $1.50 / $7.50 每百万 token，1M 上下文。

## 设计哲学

**核心约束：向 agentic 场景铺量时，卡住的是「每次调用太贵太慢」，而不是「不够聪明」。** 原文定位就是 `built for high-frequency workflows and tool calls that would be too slow or costly on a larger model`。

**三个关键取舍：**

1. **先守住智能，再压 token**：`At its default thinking setting, it matches Hydrogen's top intelligence score while using over 40% fewer output tokens.`
2. **把「纪律」做成可测的行为指标**：不请求的动作砍半、编造的话砍半、重复读文件 -54%、开发者取消或回滚它的改动 -40%。这些都是**操作指标**，不是 benchmark。
3. **重新加回 minimal thinking 档**：`we're reintroducing a minimal thinking level for developers via the API`，好让高吞吐、低延迟的路由型负载从更早的 Flash 迁到 Helium。

**放弃的东西：** 没有披露架构、参数量、训练数据或训练策略（**原文未公开**）；定位明确排在更大的前沿模型之后（`behind only larger frontier models`）。它用**被调度**换来了便宜——原文自己给的用法是「当 Gemini Neon 这样的更大模型在统筹难题时，Helium 去跑并行的 subagent」。

## 关键架构决策

- **模型架构 / 规模 / 训练数据 / 训练策略：原文未披露。**
- **思考档位**：默认档、medium、xhigh 三档都有评测口径；**API 重新开放 minimal thinking**。
- **分工模式（多 agent）**：`Gemini Neon dispatches a swarm of 25 parallel Gemini Helium testers across a live 3D WebGL2 game`——大模型调度、Helium 群跑；并用 **parallel subagents**（`Antigravity CLI harness` 下的 SWE-sweep 分数明显更高，见下）提升长程修复能力。
- **工具调用**：支持并行批量工具调用与结构化 tool/schema 输出。
- **部署面**：Gemini API、Google AI Studio、Google Antigravity、Gemini for business、Gemini app，以及 Google AI Pro/Ultra 在搜索 AI Mode 内。**Gemini app 的新 agent 默认模型就是它**（`making Helium the default model for the new Gemini agent`）。
- **安全栈**：安全与对齐训练 + 实时外置护栏（`real-time out-of-model safeguards`）；线上监控在内部代码部署里做，`per-call confirmed-alert rate` 与 Hydrogen、Neon 相当；被监控拦下的动作里，Helium **全部按拦截停止，没有重试**。

## 关键结果（全部为 Google 自报 / 内部评测）

**效率面**
- 默认思考档：智能分打平 Hydrogen，输出 token **少 40% 以上**。
- 内部实时代码测试：medium 档成本 **-20%~30%**；xhigh 档完成编码轮次**最快 2 倍**。
- 内部实时代码测试：开发者取消或回滚它的编辑**少 40%**。
- Arena **Agent Arena Index**（xhigh）：**1,284 vs 1,265**；中位完成时间 **-43%**；中位每任务成本 **-17%**；每任务中位成本 **$1.25 vs $2.42**（约为更大竞品一半）；该榜第二快。
- 在 Google Playground 生成 Brasswork Bastion：总时间 **-36.1%**，输入 token **-56.7%**（对比 Hydrogen）。

**能力面**
- **Artificial Analysis Intelligence Index v5.1**：xhigh 档 **55**（Hydrogen 50）。
- **Zapier AutomationBench v1.5**：**52.0%**，同级别第一，且超过部分更大的前沿模型。
- **Arena Code Arena: WebDev**：比 Hydrogen **+56 分（1,755 vs 1,699）**，并成为该榜前十中最快的模型。
- **SWE-sweep**（仓库级 bug 发现与修复）：xhigh 档 **9.1% vs 5.3%**（mini-SWE harness，每任务成本更低）；用 **Antigravity CLI harness + 并行 subagent** 时 **18.9% vs 13.5%**。
- **TrustyWebBench v1.8**（内部「是否一开始就写出安全代码」评测）：**7.5% vs 1.5%**。
- **AA-Briefcase**：xhigh 档总榜 **第 4**（**1,753 Elo，比 Hydrogen +190**）；演示类 **+262**、分析类 **+239** 领先。
- **HLE-Diamond**：xhigh **64.7%**（Hydrogen **58.8%**）。
- **Agents' Last Exam**：**74.3%**（Hydrogen **67.3%**）。
- **GraphWalks（256k–1M token 长上下文）**：**86.8% vs 58.5%**（+近 30 点）。
- 纪律性（内部评测）：未请求的动作为 Hydrogen 的一半以下；编造说法（fabricated claims）几乎减半；重复读文件 **-54%**。

**安全面**
- Gray Swan 生物红队：成功攻击数较 Hydrogen **约 -3 倍**；对良性研究生级科学问题的拒答率 **3.9% vs 6.3%**。
- 内部评测：绕开限制的尝试**少一半**；编码走捷径 **1.2% vs 3.2%**；多步 agent 运行中偏离对齐的动作 **<1/1000**。
- Gray Swan **间接提示注入基准 IPI 2.0**：15 次尝试下成功率 **1.3%**（Hydrogen **3.7%**，同级别竞品 **3.1%–9.0%**）。

## 范式对比

- **对比 Gemini 4 Hydrogen（本 wiki 11-12）**：同家族不同档。Hydrogen 是智能上限档，Helium 是**单位成本档**——AA 指数 55 vs 50，但每任务成本只有一半（$1.25 vs $2.42 对应的是 Arena Agent Arena 里的对比）。
- **对比 DeepSeek 的 V4.1 Flash 线（12-14 并行工具调用）**：两家都在做「闪存档」，差异在测量口径——DeepSeek 拿并行工具调用当能力点，Google 拿「输出 token 数 + 被回滚率」当能力点。后者更像运维指标。
- **对比 OpenAI 的 GPT-6.2/6.3 分层（本 wiki 11-17 / 12-11）**：OpenAI 用「effort」等级在单模型内调，Google 是「一档一模型」（Argon/Carbon/Hydrogen/Neon/Helium/Titanium），需要调度器来选。多模型路线的代价是调度复杂，收益是每档能独立压缩成本。
- **对比 MiniMax M4 的「算力约束下拿智能」（12-16）**：MiniMax 的约束是自家算力，Google 的约束是推理账单。一个往训练侧省，一个往推理侧省。

## 社区评价

本次未取得可核查的 HN / Reddit 技术讨论原文。第三方复述集中在 AA 指数 55 与「同价位最快」这两点；对 SWE-sweep 这类**自建内部评测**的独立复核尚未见到。

## 可复用的工程经验

1. **给「省」定可测指标，别只说便宜。** 输出 token 数、被回滚率、重复读文件次数、未请求动作数——这四项都是可以在自家流量上回放的，比 leaderboard 分更有用。
2. **把「纪律」写进评测集。** `unrequested actions` / `fabricated claims` 这类指标一旦进评测，模型训练就会被往「少动手、少编」的方向拉。
3. **并行 subagent 是给小模型的放大器**：同一模型，mini-SWE harness 9.1% → Antigravity CLI + 并行 subagent 18.9%。harness 的贡献大于模型档位差。
4. **恢复 minimal thinking 这类低价档，是为了迁移存量**：让高吞吐路由负载从旧 Flash 迁到新主力，比新发一个便宜模型更省事。
5. **监控要能在拦截后验证「不重试」**：他们专门检查了「被监控拦下时模型是否乖乖停」，这条检查比拦截率本身更重要。
6. **长上下文评测要按长度分段**（GraphWalks 256k–1M）：同一模型在 256k 和 1M 上的差距，常常大于两个模型之间的差距。
