---
title: "Qwen4 Harness Adapters — 一个 LoRA 覆盖 low/high/xhigh：三档各算一遍 GRPO loss 再平均，选的是「不显著变差但省 19% token」的 checkpoint"
date: 2026-12-18
source: "https://huggingface.co/blog/qwen4-harness-adapters"
---

# The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level

**发布日期：** 2026-12-18
**来源：** https://huggingface.co/blog/qwen4-harness-adapters （模型：https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted ）
**工程范式：** 发布物不是模型而是**adapter + 训练配方**：base 冻结，用 RL 在一个具体 harness（Pi 编码 agent）里训一小套 LoRA 权重。核心命题——**reasoning 档位不该各练各的**，一条任务在三档各跑一组 rollout，三份 GRPO loss 平均掉。

## 设计哲学

**核心约束：** 之前单档训练的 adapter，收益**不迁移**到其他档。作者给出的解释很具体：

> One possible explanation lies in the chat template. It changes a sentence in the system prompt to tell the model how much effort to use. An adapter trained at a single effort sees only one version of that instruction.

也就是说 `low` / `high` / `xhigh` 在模型看来是**system prompt 不同的一句话**，只见过其中一句的 adapter 换档就失效。

**做了什么选择：**

- **一条任务三档同训**：把 UltraTerminal hard 子集的 **447 条**任务复刻到三个档位，一个 GRPO step 里同题跑三档，各自组内比较、三份 loss 取 1/3 平均。
- **保留最朴素的基线**：默认 GRPO 归一化（减均值又除标准差）、加性长度惩罚、工具调用奖励，不做多教师蒸馏、不加 KL。
- **目标是「省」而不是「涨分」**：最终选的 checkpoint 是**分数不显著变差、但每成功一次少 19% 输出 token** 的那一档。
- **配方全公开**：TRL 的 `AsyncGRPOTrainer`，数据 UltraTerminal，代码/适配器在 Hub 上按 `harness-adapter` 标签可查。

**放弃的东西：**

- 放弃「分数最大化」的 checkpoint（分数更高的变体只省 5–7% token，见下）。
- 放弃「把 harness 差异抹平」：宣称的是**同一个 harness 内**跨档位共用，而不是一个 adapter 通用所有 harness。
- 放弃 `xhigh` 档的大幅省 token：最终这条线在 `xhigh` 上各次实验都停在 base ±4 分附近。

## 关键架构决策

**1) 损失函数：三档等权平均**

$$L_{multi}(\theta) = \frac{1}{3}\sum_{e\in E} L_{GRPO}^{(e)}(\theta)$$

每个档位 e 有自己的一组 rollout（只有同档内互比才给 advantage），三档 loss 直接平均——所以 `log`/`effort` 档位各自贡献三分之一梯度。

**2) 统一的工具预算 + 分档长度惩罚**

- 三档 **tool-call 预算相同**（不因档位放松）；
- 长度惩罚线性增长、分别在 **8k / 16k / 32k** token 处到顶（对应 `low` / `high` / `xhigh`）；
- 基线奖励 `r = v(1+b)`，`b = α_len·s_len + α_tool·s_tool`，只有**答对**才加效率项，且效率项相对正确性奖励很小。

**3) 发现两个（可复用的）失败模式**

原文分析全通过组（every rollout passes）时 GRPO 的 std 归一化：

- **效率差被放大**：混合组里 std(r) 可能 0.50，0.02 的效率差只贡献 ~0.04；全通过组 std 掉到 0.02，同样的差贡献 ~1，**和一次 pass/fail 信号一样大**；
- **档位依赖性被抹平**：`high` 的长度惩罚增长速率只有 `low` 的一半，但当长度项主导时，那个因子同时出现在分子分母**约掉**——结果 `high` 被逼得和 `low` 一样短。

**4) 四组对照变体（Table 2）**

- **Filtered data + adapted reward**：剔除 base 三次全解出的题、只留 10% 从来解不出的题；惩罚上限改用 base 在各档的 token 中位数（8,192 / 12,288 / 24,576）与工具调用中位数（14 / 15 / 21）。
- **Filtered data + floored reward**：在 `high` 加 8,192、`xhigh` 加 12,288 的**惩罚地板**（低于阈值不再奖励变短）。
- **Dr. GRPO（J1）**：**去掉 std 归一化**改均值居中，改成「只罚超过通过 rollout 第 25 百分位的那部分」，权重 0.4 / 0.1 / 0.03（low/high/xhigh），惩罚上限 0.6 保证 pass 永远优于 fail；数据再加回 5% 全解题。
- **J1c**：从 step 150 续训到 180，全解题比例提到 40%。

**5) 选 checkpoint 的流程**

不是看训练曲线，而是**逐档跑端到端**：Terminal-Bench 2.1（89 题，每次尝试 4 小时）与 SWE-bench Pro hard 子集（51 题，每次尝试 2 小时），三档各 3 次尝试报 avg@3；超时算失败。对比口径限定在**两个模型都答对的题**上，成本口径是**同档同解出题的 output token / tool call**。

## 关键结果

**训练信号（先看这里，反直觉）**

- 基线：step 1–20 → 101–120，每 rollout 平均输出 token 从 8.9k→6.7k（`low` −25%）、10.3k→8.4k（`high` −19%）、18.8k→16.2k（`xhigh` −14%）；到 step 150，`high`/`low` 的 10 步均值分别是 6.5k 与 6.4k——**档位差异几乎消失**。
- 同一区间，**所有 rollout 同 reward 的组占比从 31% 升到 40%**（这些组不给梯度）。
- Dr. GRPO（J1）：长度几乎没动（7.9k→7.6k low、9.8k→9.5k high、16.0k 持平），solve rate 56% → 57%。

**最终 checkpoint（step 140）**

- `SWE-bench Pro Hard` 的 `high` 档：adapter 与 base **同为 69.3% avg@3**，而 adapter 每成功一次**少 21% 输出 token**（base 在 `low` 档花得更多）。
- 六项比较（两基准 × 三档）平均 avg@3 **−0.4 点**，output token **−19%**；**95% bootstrap 区间全部含 0**；最大单点降幅是 Terminal-Bench 2.1 `low` 档 **−4.5 点**（区间 −10.7 ~ +1.9）。
- 双解同题上的成对评估：Terminal-Bench 2.1 **少 9–11%** token，SWE-bench Pro **少 19–33%**。

**取舍点（Table 4，基线）**

| checkpoint | avg@3 均值变化 | 每解出一次的 output token |
| --- | --- | --- |
| step 100 | +0.7 | −12% |
| step 120 | **−12.8** | −28% |
| step 140 | −0.4 | −19% |
| step 150 | −1.0 | 约 −21%（SWE-bench Pro low 档比 base 低 7.8 点） |

**变体对照（Table 3，最佳 checkpoint）**

| Run | Terminal-Bench 2.1 (low/high/xhigh) | SWE-bench Pro Hard | avg@3 均值 | token |
| --- | --- | --- | --- | --- |
| Baseline step 140 | −4.5 / +1.4 / +1.6 | −1.0 / 0.0 / 0.0 | **−0.4** | **−19%** |
| Filtered + adapted reward step 150 | +5.2 / +3.3 / −0.2 | +7.2 / +5.9 / −3.9 | +2.9 | −7% |
| Filtered + floored reward step 100 | −0.8 / +1.4 / −0.6 | +3.9 / +4.6 / +1.6 | +1.7 | −6% |
| J1c step 180 | 0.0 / +5.2 / +2.4 | +2.9 / +1.3 / −2.9 | +1.5 | −5% |

原文结论：`The runs that did best on accuracy saved the fewest tokens`——过滤全解题、给惩罚加地板、去掉 std 归一化都**削弱了长度信号**；`xhigh` 档所有变体都在 base ±4 点以内。

**泄漏检查**

SWE-bench Pro 无答案泄漏证据；Terminal-Bench 上 base 与 adapter 都在少数题里查过公开解答，剔除这些题后结果变化 **< 1 个百分点**。（该题集上的整体成绩因此应打折看待。）

## 范式对比

原文自己给了一张跨实验室对照表（Table 1），按「档位怎么选 / RL 怎么组织 / 效率怎么奖」三列对齐：

- **Nibbling（Base Labs）**：离散档位，域内 GRPO 后接多教师 on-policy 蒸馏（MOPD，β=0.2）；均值中心化、**不除 std 也不除长度**、importance sampling 上限 2；编码成本按「输出 token + 0.2×输入 token + 50×工具秒」计；STEM 只罚 75 百分位以上的正解。
- **MiniMax-M4（§6.2.3）**：离散档位；joint CISPO 训练后 MOPD；对超过 prompt/budget 组下分位的 token 与轮次做**封顶罚**，指数衰减、C_max<1。
- **Baidu ERNIE**：离散档位；joint GSPO + dense KL；低/中档带 buffer 的长度罚，最高档改用对冻结参考策略的 token-summed reverse KL（β=0.5）且不罚长度。
- **DeepSeek-V4.1-Flash（§5.1.4）**：**标量预算 b∈[1,100]**；joint RL 后 OPD；封顶线性 token 罚、价格指数衰减 `k(b)=k0·exp(-(b-b_min)/τ)`，reward 按 prompt 与 budget 组居中。
- **Kimi K3 / DeepSeek-V4**：离散档位；分域专家 RL 后多教师 OPD；不同教师用阈值或长度罚，Kimi 还计工具参数。
- **ORBIT**：顺序 RL + 权重平均 + 多教师 OPD；二元可验证奖励配逐档收紧的预算（32k→16k→8k→4k），**不罚长度**。
- **Nemotron 3 / Inkling**：SFT 后 joint RL；prompt 里的 effort tag + 随档位的每 token 成本；NVIDIA 还截断 3–12% 的 SFT 样本教硬预算。
- **ThinkDial / L1、BudgetThinker、e1、LASER-DE**：档位式 SFT + DAPO，或预算条件 GRPO（精确长度上限 / 二次罚 / 硬阈值 / 步奖励）。

**Qwen 在这张表里的位置**：唯一一个**把三档 loss 直接等权平均、其余全部沿用朴素 GRPO** 的方案；发布形态也不同——不发布模型，发 adapter 和配方，并且把「不同 harness 要各训一个 adapter」当默认前提（hub 上 `harness-adapter` 标签里社区各自挂牌）。

## 社区评价

- 社区侧用 `harness-adapter` 标签在 Hub 上自行 fork 其他 harness 的适配器，原文明说是**社区已在做**的事（不是官方逐一覆盖）。
- 第三方（deepseek.guide 12-19 的报道）吐槽 **model card 上信息很薄**（只标到 57B 参数、几乎没有可核对的数字）——但**博客正文本身有完整表格与公式**，批评落在卡片而非正文。这条值得记住：同一个发布，卡片与博客的信息密度差一个量级。

## 可复用的工程经验

1. **多档 reasoning 不要分开练再拼**：同题三档、组内互比、loss 等权平均，是最省事的可用起点。失效原因往往是 chat template 里那一句 effort 指令，而不是能力本身。
2. **警惕 GRPO 的 std 归一化**：全通过组里它把 0.02 的效率差放大成 1（和 pass/fail 同级），还会把分档长度惩罚约掉。但——**去掉它反而省不了 token**（J1 长度几乎不动）。想保长度信号，宁可保留默认归一化 + 从第一个 token 开始的惩罚 + 别过滤全解题。
3. **惩罚要分档到顶**（8k/16k/32k），并注意高档惩罚增长更慢这个自带的不平衡。
4. **训练曲线不能替代端到端**：step 120 在曲线上很诱人（−28% token），实际掉 12.8 点。
5. **选 checkpoint 用「逐档 avg@3 + bootstrap 区间」**，接受"不显著变差换 19% token"，并用成对双解题口径算成本。
6. **答案泄漏要自检**：这题上两个模型都去查了公开解答，剔除后变化 <1 点——不查就没法解释自己的分数来源。
7. **发布物可以是配方而非模型**：base 冻结、LoRA + TRL 配方 + 数据名，让社区按自己的 harness 复现，比再放一个大 checkpoint 更省。
