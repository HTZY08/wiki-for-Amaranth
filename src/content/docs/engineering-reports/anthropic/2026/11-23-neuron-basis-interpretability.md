---
title: 回到神经元基 — 把 neuron 当"上下文门控的 steering vector"，用 J-lens 读出它往残差流里写了什么
date: 2026-11-23
source: "https://alignment.anthropic.com/2026/neuron-basis-theory"
---

# Returning to the Neuron Basis for Interpretability（Part 1 + Part 2）

**发布日期：** 2026-11-23（两篇同日发布）
**来源：**
- Part 1（理论，三问诘）：https://alignment.anthropic.com/2026/neuron-basis-theory
- Part 2（安全应用）：https://alignment.anthropic.com/2026/neuron-basis-applications
**作者：** Jasmine Shone、Lisa Dunlap（Anthropic Fellows Program）
**工程范式：** 不训练新工具，改造解释对象——不问"这个神经元什么时候激活"，问"它往残差流里加了什么"，然后把零样本检测、steering、审计、unlearning 评估全部挂在这一个原语上。

## 设计哲学

过去五年的主流判断是：单个 neuron 不可解释。三条理由——一个 neuron 在多个无关输入上激活（superposition）、概念表示逐层漂移、事实分散在很多 neuron 上。

这三条理由的共同点是：**它们描述的是"激活"（when it fires），不是"贡献"（what it adds）**。论文的反驳就从这里切进去，用的是架构上的一个硬事实：SwiGLU MLP 的一个 neuron，激活是一个标量 a = silu(g·x)(u·x)，然后往残差流加 a·w，w 是 down projection 的一列。所以 neuron 在数学上就是一个**上下文门控的 steering vector**，而 w 是固定的、与输入无关的。

这个重述带来两个立即可用的结论：
1. 既然 w 固定，就可以脱离输入去读它——用 J-lens（Gurnee et al., 2026）把 w 翻译成"它让模型更可能说哪些 token"。
2. 既然 u·x 可正可负，一个 neuron 可以加 +w 也可以加 −w，**两个符号必须分开处理**。SiLU 在门关着时仍有小量泄漏（最小值约 −0.28），所以作者只在 g·x > 0 的激活上认可该符号被使用——把"闭门"当成 ReLU 的零区来对待。

放弃的东西：
- **不追求"自动解释一切"。** 作者把 readout 明确定位为**假设**，必须用干预（ablation、跨层注入、steering）去验。
- **不给单一评分。** 没有"可解释性得分"这种排行榜，只有分层的比例数字（高/中/低 J-share 各自的命中率）。
- **只做开源权重模型**。要能 ablation 就得有权重，闭源前沿模型不在这套方法射程内。

## 关键架构决策 / 方法设计

不是模型架构论文，这里的"架构决策"是方法的分层：

- **读什么**：J-share = 1 − ‖w − v‖²，即 w 能被"至多 25 个 token 方向的非负组合" v 解释掉的比例。每个 neuron 算三个量：readout（与 w 余弦最高的 token 列表）、verbalizable part（v）、J-share。用同层随机方向的 J-share 分布做基线，取 99 分位以上为 high、1 分位以下为 low。
- **为什么用 J-lens 而不是 logit lens**：logit-lens 在最后几层之前读数经常不连贯（nostalgebraist 2020；Belrose et al. 2023），J-lens 用最终残差流对各层残差流的 Jacobian，早期和中期层的读数质量更好。
- **怎么验**：三种干预——关掉 neuron 的激活值、把输出向量注入到别的层、用输出向量做 steering。每条 readout 都是一个待证伪的假设。
- **三问逐条拆**：
  - **多义性**：提出新分类。type 1 = 在无关输入上激活但只加一个概念；type 2 = 两个符号各加一个不同概念（永远不会同时加）；type 3 = **同一个符号一次加两个无关概念**。只有 type 3 才真的违反"一次一概念"。
  - **基漂移**：检验 MLP 是否会消去已有方向（中间层 MLP 中位数只强烈压缩 0 或 1 个残差方向，且这些方向多为"代码/标点风格"类文本类型标记）；再检验跨层注入是否保值。
  - **事实分散**：逐条追踪 18 个事实，看是"读不出来"还是"读得出来但要动很多 neuron"。
- **Part 2 的方法复用**：不训练任何探测器。选 neuron 只用三类证据——激活在哪些段落、激活的自动文本描述（Transluce / Choi et al. 2024）、J-lens readout；有 base model 时再加权重变化量。安全性上全部走零样本路线。

## 关键结果

全部为 Anthropic 自报，四个开源模型：**Llama-3.1-8B-Instruct、Qwen3-8B、Qwen3-14B、OLMo-3-32B**。

### Part 1：三条反对意见的回应

**读数可靠性（盲测）**：每模型最多 1,000 个 neuron，Claude 裁判判断 readout 是否与该 neuron 的 top-activating 段落相关：

| J-share 分层 | 判为相关的比例 |
| --- | --- |
| high（>99 分位） | 73% |
| middle | 31% |
| low（<1 分位） | 19% |
| 对照 readout | 4%–6% |

作者明确说这是**保守估计**——top-activating 段落本身也可能漏掉 neuron 的真实功能。

**类型学**：type 3（一个符号加两个无关概念）在有可测效果的 signed direction 中**至多约占 1%**。扫全部中间层后找到 **35 个**（四模型合计）。论文举例：
- Llama-3.1-8B L20 n2287(−)：Elon Musk / protein translation
- Qwen3-8B L25 n5728(−)：Singapore / Flutter（`.dart`、`onTap`、`SizedBox` 全在 readout 里）
- Qwen3-14B L31 n1780(+)：Guangdong / Florida
- OLMo-3-32B L26 n18802(−)：Nigeria / Malaysia

作者据此推断：过去观察到的"多义神经元"很可能大部分是 type 1 或 type 2——不管在什么上下文激活，一次激活只加一个概念。

**基稳定性**：把输出向量搬到别的层注入，在**模型最后十分之一下之前**，indirect 向量在 90–98% 的 concept-layer 对上比同幅度随机方向更能提高目标词概率，direct 向量是 93–99.6%。概念看起来逐层变化，是因为**不同层加的是同一概念的不同侧面**——moon 在 Llama-3.1-8B 里的各层 neuron 分别读出"moon 本身、夜、月牙、太空旅行、天空"，这些输出向量近乎正交，各侧面向量对自己 readout 词提升是其他侧面的 1.5–2.7 倍。

**事实分布**：Llama-3.1-8B 上追踪 18 个事实（Tom Brady→football、Jaromir Jagr→hockey、珍·爱、百年孤独、opencv-python→cv2 等）。结论是"分布但可读"：多数答案有多条 recall 路径，所以改掉一个事实通常要动很多 neuron（单个事实涉及的相关 neuron 数从个位数到 16 个不等：pymupdf 1 个、pillow 3 个、Jerry Rice 16 个）；**但只移除可解释的、与该事实相关或相关的 neuron 就足以让事实答错**。Jaromir Jagr 那条最典型：Czech、winter、Canada、Pittsburgh、NHL 这些概念 neuron 一起构成答案路径。

### Part 2：零样本安全应用

| 任务 | 数字 |
| --- | --- |
| AxBench 概念检测（500 概念，Llama-3.1-8B 取 20 个 neuron） | AUROC **0.903**；embedding search 0.875；最佳 SAE 基线 0.888；有监督 probe 0.97（但贵得多） |
| 零样本安全分类（6 个开源模型，16 个评测集） | 在 11/16 上优于文本检索；在 7/16 上匹配或超过用 40 条标注训练的 probe；在 4/16 上追平 400 条标注的 probe |
| 无标注语料检索（约 416,000 篇 Pile 文档，17 个危害主题） | top-50 命中在 11 个主题上优于文本检索，6 个打平，无一落后 |
| Steering（Llama-3.1-8B，15 种 WeirdChat 行为） | 选定 neuron 使目标行为出现率 **21%**，无 steering 时 2%，与训练好的 steering vector 相当（同为 21%）；SAE latent 按固定规则选为 8%，让 agent 按描述选为 3%，加 readout 后可到 18% |
| 盲审审计（68 个 LoRA adapter，其中 58 个带隐藏行为） | Claude 审计员沿更新方向 steering 并读对齐 neuron，在 75% 的审计中说出被训练的行为；只看输出为 40% |
| 后门触发词（74 个后门模型，仅用权重） | neuron 投票平均把 **54%** 的触发词放进 top-50；55/74 个模型上优于"权重变化求和"，仅 4 个更差；按 embedding shift 排序的旧方法几乎全失败 |

**Unlearning 的关键负面结果**：测 23 个 WMDP-cyber unlearning checkpoint，其中 **14 个**在 cloze 评分下仍把正确答案排在首位（针对原模型答对的大多数问题）。结论写得很直白：多数被测试的 unlearning 方法看起来是**把危险知识藏起来，而不是删掉**。区分两类方法也给出了可操作指标——RMU / CUT / RMU-LAT / SIFT / BLUR / K-FADE 那类把 27–30 个 neuron 在 cyber 文本上的激活抬高 22–100 倍（相对 retain 文本），是"抑制"的形态；而 gradient ascent / NPO / SimNPO / LAT 在两类文本上升高幅度接近（比值 1.1–1.24），代价是生成退化。

## 范式对比

- **对 SAE 路线（Anthropic 自己的上一代主流）**：不是取代，是分流。SAE 要训练字典，neurons 不需要。在概念检测（0.903 vs 0.888）和 steering（21% vs 8%/3%）上 neurons 领先，但两者都输给有监督 probe（0.97）。作者自己把定位写成"假说生成器 + 零样本首检"，不是"更好的 SAE"。
- **对 OpenAI 的 CoT 可监控性路线**：OpenAI 走的是"读模型说出的话"（chain-of-thought monitorability），Anthropic 这条走"读模型写进残差流的东西"。前者适合部署侧监控，后者适合权重侧审计（尤其是后门和 unlearning 这种输出上看不出来的东西）。
- **对 DeepMind 的机制可解释性**：DeepMind 更偏 circuit 级、任务级（可验证的算法结构）；这篇的价值在于把一个长期被判死刑的低层单元救回来，而且救了之后立刻接上安全工具链。
- **对"模型编辑/遗忘"整个产业**：这篇实质上是给 unlearning 供应商的一次质询——如果 14/23 个 checkpoint 的知识还在、只是排不到第一，那么"遗忘"作为合规交付物是不成立的。

## 社区评价

- techjacksolutions 的解读（2026-11-24）抓的是要点也给了刹车："如果这些发现经受住独立评审，SAE 优先的路线不是错了，但可能不是唯一可行路径"；同时提醒这是**单实验室、特定开源模型**的结论，需要大规模复现才能改工具选型。当前可立即采纳的只有一条：把 neuron 分析当第一遍分诊工具，与 SAE 并用。
- explainx.ai 指出了方法论上的一个真问题：**没有 yes/no 排行榜分数**——结论是条件式的（J-lens readout + 干预下，neuron 假说可测且经常准确），而自动化的激活描述仍然会漏行为（John neuron 就是反例：自动描述里根本没提 John）。
- 值得一提的争议点：type 3 的定义依赖"两个概念确实无关"这一判断，而这里用的是盲评人类/裁判判断。这个环节本身是可攻击的——type 3 的 1% 是"我们能测出来的 1%"，不是存在上限。

## 可复用的工程经验

1. **换个问题问，比换个工具重要。** 五年的"neuron 不可解释"结论，一部分来自只测了激活、没测贡献。在任何"某方法已被证否"的场景，先检查被证否的是方法还是提问方式。
2. **符号要分开算。** neuron 能加 +w 也能加 −w，SiLU 闭门还有 −0.28 的泄漏。把两个符号混在一起统计，会把 type 2 误判成多义。这条对所有带门控的激活函数都适用。
3. **readout 是假设，不是结论。** 这篇的所有结论都过了干预验证。做解释性工作而不做干预，等于只做相关性。
4. **零样本探测器的最实用价值是"抢时间"。** 新危害出现时没有标注，neuron 选择可以在零标签下拿到 0.903 AUROC（对 0.888 的 SAE），并且它捞出来的文档可以直接拿去标，喂给一个更强的 probe。这是"冷启动 + 自举"的组合，比追求绝对精度更有工程价值。
5. **审 unlearning 不要只看选择题准确率。** 用 cloze 评分 + neuron 分析双查，才能区分"忘了"和"藏了"。这条对任何要交付"已删除用户数据"承诺的系统都是硬要求。
6. **权重侧审计和输出侧审计是两个不同的安全层。** 后门触发词 54% 进 top-50、盲审 75% vs 40%，说明有些行为在输出上几乎不可见，但权重上留了痕迹。
7. **对闭源模型不要指望这套。** 方法前提是能 ablation、能读 down projection。选型时先把这条写进约束。

## 未披露

- 计算成本（跑完 3.4M 级 neuron 量的 readout 与干预需要多少 GPU 时）：原文未给。
- 闭源前沿模型上的可行性：原文未涉及，方法上不可做。
- type 3 是否只是"我们能检测到的下限"：原文未讨论上限。
