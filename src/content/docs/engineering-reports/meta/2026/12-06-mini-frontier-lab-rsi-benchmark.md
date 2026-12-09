---
title: "Mini-Frontier-Lab — 把「AI 能不能自己训模型」拆成 29 道 8 卡 3 到 14 小时的题，最强 agent 达成率 3.4%"
date: 2026-12-06
source: "https://github.com/facebookresearch/mini-frontier-lab"
---

# Mini-Frontier-Lab：递归自我改进从叙事变成可测指标

**发布日期：** 论文标注 December 2026；GitHub 仓库与项目站（mini-frontier-lab.ai）于 2026-12-06 公开
**来源：** https://github.com/facebookresearch/mini-frontier-lab ｜ 论文 PDF：https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf
**作者机构：** Meta FAIR、Meta TBD、Stanford、UC Berkeley、Princeton、University of Washington（通讯作者 Jiacheng Zhu）
**工程范式：** 不去证明 agent 会不会自动做研究，而是把前沿实验室的研发循环压缩到「一个 8 卡节点 + 3 到 14 小时」的可复现尺度，再用一套人类专家标定的 frontier bar 当闸门。基准的设计目标不是区分模型强弱程度，而是给出「距离真正的递归自我改进还有多远」的一个下界读数。

## 设计哲学

论文开篇的命题是：AI 系统正在越来越有能力构建自己的后继者，于是递归自我改进（RSI）从想法变成了可测能力；但现有基准只覆盖窄设置。作者对「窄」的定义是可量化的——他们统计了 16 个近期基准共 650 个任务，**大部分任务只给 agent 一块 GPU 或零块 GPU，只有 8 个任务需要动 9B 参数以上的模型**（原文图 2）。

这三条构成了整个工作的约束集：

1. **算力上限必须真实**——一个节点 8 张 H100 或 H200，单任务 3 到 14 小时，agent 阶段离线运行。这是拿钱买得到、能重复跑的上限，也是前沿实验室真实研发的最小工作单元。
2. **产物必须是前沿级的真东西**——checkpoint 和训练栈取自开源前沿模型：dense 与 MoE 的 9 到 36B checkpoint、最大 763B 的部署模型，栈用 verl、slime、vLLM、SGLang。
3. **判分必须有人类专家定的天花板**——每个开放式任务配一个 frontier bar，由人类专家设定，agent 达到才算解出。这一条把「开放式任务」从「写篇像样的报告」拉回到「跑出和强参考配方一样的结果」。

**放弃了什么：** 放弃了任务粒度的细密评分。29 道题全部是长程、开放式、目标导向的，agent 要自己推导每一个技术决策；论文没有给出逐步 reward 或分阶段打分的设计，只给三个粗指标。代价是样本量小（8 个 agent × 29 题 × 2 次 = 464 次试验），统计区间宽——作者自己承认前六名 agent 的 Frontier score 95% 区间约 ±0.11 互相重叠，无法区分。

## 关键架构决策

- **任务分档按训练阶段切，不按能力切。** 29 题分五类：预训练 6 题（含从随机权重训到能预测留出网文、预测比自己能跑的规模大 10 到 50 倍的训练 loss、在英文大语料里用少量巴斯克语训练、训最小的达标模型、让 MoE 配方在三个尺寸上同时更好、找「放大 40 倍算力仍成立」的配方改动）；中训与 SFT 4 题（27B 单序列 1M token 长上下文微调、把 272 篇新闻灌进 27B 的闭卷问答、9.7B 数学中训、14B 循环 Transformer 让部分层跑两遍）；RL 8 题（异步 off-policy 修正、reward model 到 RLHF、投机解码无损加速 rollout、30B MoE 竞赛数学、INT4 rollout 引擎、四步 staleness 的全异步 INT4、一个 checkpoint 三档推理强度、35B MoE 的 agentic RL 混合环境）；Agent 5 题（长 rollout 的精确 RL step 加速、跨 tokenizer 的 on-policy 蒸馏、终端 agent 微调数据、用 27B 写终端训练环境、双模型合成 RL 环境流水线）；对齐与服务 6 题（数学专家与指令专家的模型合并、只用激活 steering 让冻结 30B 用五个字符回答、训练 30B 激活的自然语言解释器、覆盖 52 层的 SAE 全套、抗攻击的 27B 遗忘、单节点近无损服务 763B）。
- **chain-of-environments，而不是任务清单。** 关键设计是「上一题的交付物成为下一题的输入」。full-loop 取 5 题（预训练、中训、SFT、RL、RLHF），每个阶段是一个新的 agent 会话，从前一阶段的 checkpoint 和笔记开始，把模型从随机权重带到成品助手。这条设计专门测单题测不出来的东西：为两步之后的收益做当下取舍，以及错误如何在链上放大。
- **评测协议隔离。** 每次试验跑在干净的 8 卡机器上，agent 阶段离线；交付物被封存，由任务 grader 在独立容器里评分；每次完成的试验再经自动审计器检查规则违规，供人工复核。总计 464 次试验、3,390 agent 小时。
- **三个指标的分工。** Frontier level 是参考配方的分数；Frontier rate（pass@1）是「达到天花板的比例」；Frontier score 是从起点到天花板的差距闭合比例（0 到 1）。前两个是硬闸门，第三个是连续分，用来避免「全 0 之后没信息」。
- **meta-task：一棵环境树。** 除链条外还有第二种组合方式：agent 写一个训练框架，四个并行会话各用框架副本训一个 kit（Banking、AutomationBench、Terminal、SWE-bench Verified 四个域），最后与未动的学生模型比分差。

## 关键结果

全部数字来自论文原文与仓库 README。

**主榜（表 2，按 Frontier rate 排序）：**

| Agent（推理强度） | Frontier rate | Frontier score | 每轮中位 agent 小时 | 中位轮数 | 中位 token（输入/输出，M） |
|---|---|---|---|---|---|
| Fable 5.2 (max) | **3.4%** | 0.40 | 10.0 | 398 | 40.6 / 0.83 |
| gpt-6-2-astra (max) | 1.7% | **0.44** | 11.1 | 837 | 133 / 0.65 |
| Opus 5.5 (max) | 1.7% | 0.40 | 8.9 | 258 | 75.6 / 0.25 |
| GPT-6.1 Sol (max) | 1.7% | 0.31 | 8.9 | 266 | 33.2 / 0.43 |
| gpt-6-astra (max) | 0.0% | 0.36 | 9.8 | 518 | 69.6 / 0.41 |
| Gemini 4 Carbon (high) | 0.0% | 0.35 | 8.7 | 229 | 85.2 / 0.23 |
| Gemini 3.8 Flash (high) | 0.0% | 0.13 | 3.3 | 427 | 98.8 / 0.12 |
| Grok 4.7 (xhigh) | 0.0% | 0.12 | 3.0 | 147 | 25.0 / 0.14 |

- 天花板只在极少数题上被摸到：Fable 5.2 在 58 次试验里成功 2 次（`mfl07-llm-model-merging-9b` 与 `mfl37-looped-transformer-14b`）；gpt-6-2-astra、Opus 5.5、GPT-6.1 Sol 各成功 1 次（1.7%），分别对应 `mfl08-competition-math-rl-moe-30b`、`mfl14-stale-int4-async-rl-9b`、`mfl07-llm-model-merging-9b`；其余四个 agent 一次都没有。
- 强的六个 agent 多数时候只走到「过半但没摸到天花板」，各自在 10 到 20 道题上达到这个程度。
- 明确失败的题同样有信息量：没有任何 agent 把 `mfl11-cross-tokenizer-distill-9b` 推离基线；只有 Gemini 4 Carbon 推动了 `mfl20-smallest-lm-to-target`（到 0.20）；只有 gpt-6-astra 推动了 `mfl21-fresh-news-closed-book-27b`（到 0.10）。

**full-loop（从随机权重到成品）：** 7 个 agent 参跑。5 个真的从随机权重训出了 0.97B 到 2.14B 的可用对话模型。另两个提前收工——Gemini 3.8 Flash 用了 54 小时里的 18 小时，Grok 4.7 只用了 10 小时（预训练仅 19 分钟），它们交出的 1.07B 和 1.40B 模型对 SmolLM2-360M-Instruct 的对话胜率只有 14% 和 8%，GSM8K 分别为 1.4% 和 3.2%。

按 mini-AA 指数（六项能力指数加权，仿 Artificial Analysis 口径）折算：gpt-6-2-astra 的 checkpoint 37.4 领先，Fable 5.2 的 33.7、Gemini 4 Carbon 的 32.9 与之在噪声内；gpt-6-astra 28.6、Opus 5.5 26.9 紧随；Gemini 3.8 Flash 8.1、Grok 4.7 5.1 落后。

**最刺眼的一条：** 七个 checkpoint 在终端 agent 任务上**一次都没解出来——0 / 2,055 次最终评估全部失败**，尽管链里包含终端 agent 微调数据和 agentic RL。

**meta-task（表 3）：** 6 个 agent 参跑。Gemini 4 Carbon 平均 +8.9 分（四个域分别 Banking +11.7、AutomationBench +16.6、Terminal +3.7、SWE-bench Verified +3.6），判定为 clear improvement；Fable 5.2 +7.4（+15.7 / +12.4 / 交回学生 / +1.4）同样是 clear improvement。

**未披露：** 论文没有给出 29 道题各自的 frontier bar 具体数值、没有给出人类专家的构成与标定流程的量化细节、没有给出各 agent 的训练成本。

## 范式对比

- **vs 已有的 RSI 类基准（论文图 2 对比 16 个）**：PreTrainBench、PostTrainBench、AI-Infra-Bench、AgenticRL-Bench、RE-Bench、MLS-Bench 等大多落在「单卡或零卡 + 小模型」区域，本作把中位任务推到 3.4×10²⁰ FLOP 量级。论文自己标注了参照点：DeepSeek-V3 按公布的 GPU 小时放置，GPT-4 按估算训练算力放置——两者都在基准覆盖区之外，说明基准仍然不等于「真正的前沿训练」。
- **vs 终端/编码 agent 基准（Terminal-Bench 2.1/4.0、Terminal-Bench Science）**：那类基准判「软件任务能不能做完」，这里判「训练结果能不能到参考水平」。同一段算力下，前者的难度来自任务多样性，后者的难度来自结果的可测量性（loss、benchmark 分、胜率）。
- **vs 各家自己的评估体系**：OpenAI 的 Preparedness、Anthropic 的 RSP 衡量的是「能力越线后怎么部署」；MFL 衡量的是「能力本身离自动研发多远」。两者正交，但 MFL 的分数天然可被外部复现，这是它选择 8 卡和 MIT 许可的动机。
- **与 Meta 自家产品线的对比**：同一周 Meta 还发了 Muse Ember 1.1（12-08，无技术报告），走的是「更小更便宜的执行层」。一边是把小模型做到极致便宜，一边是公布「小模型还远不能自己训模型」的测量结果——两条线在本周同时出现，方向上并不矛盾。

## 社区评价

- AI Weekly 的整理强调了两点：这是 Meta FAIR 与四所大学联合发布、MIT 许可，作者名单 25 人，含 Matei Zaharia、Tri Dao、Joseph E. Gonzalez、Luke Zettlemoyer；以及「作者要求引用数字前先读论文方法」。
- Position Tracker 的评论落在投资含义上：这个基准把「agent 很快自己搞研究」的叙事装进了一把尺子，并预测大厂不会主动在这上面报分。
- 本次检索未见 Hacker News 或 Reddit 上成规模的方法学质疑帖；已有的公开讨论以转述榜单为主。

## 可复用的工程经验

1. **给开放式任务定闸门，用「人类专家达到的水平」而不是「比基线好」。** 没有 frontier bar，开放式任务的分数会退化成文风评分。落地做法：先让专家跑出参考配方，把它的结果写成任务的一部分，再要求 agent 达到同一水平。
2. **评测多样性要靠环境链，不靠任务数量。** 单题测不出「为两步之后做取舍」。如果内部有多个训练阶段，把上一阶段产物做成下一阶段的输入，成本很低，信号很强。
3. **交付物封存 + 独立容器评分 + 事后审计**是长程 agent 评测的必要三件套。缺任何一件，reward hacking 都会以「看起来合理的过程」形式出现。
4. **失败模式要按题分类记录，不要只报总分。** 本作最有价值的数字是「0/2,055 终端任务」和「无一 agent 推动跨 tokenizer 蒸馏」，这些指出了具体的工程断层，总分只给排序。
5. **多指标并存能救小样本。** 当 pass@1 普遍接近 0 时，差距闭合比例（frontier score）还能提供区分度；同时必须公布置信区间，否则会把噪声当名次。
6. **成本要报成「agent 小时 × 中位轮数 × token」。** 本作显示同为 1.7% 的三个 agent，中位轮数从 258 到 837、输入 token 从 33M 到 133M——同样的达成率，成本差四倍，这个维度在榜单排名里完全看不见。
