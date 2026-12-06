---
title: OpenAI 数学仓库与四维光滑 Poincaré 反例 — 把"产出论文"降级为"产出原始数据"，验证交给 Comparator
date: 2026-12-04
source: "https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf"
---

# Exotic four-spheres detected by Khovanov homology：OpenAI 数学仓库的第四批交付

**发布日期：** 2026-12-04（论文日期与目录名；同族另有五篇同日稿件）
**来源：** 论文 https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf ｜ 仓库 https://github.com/openai/math ｜ 总目录 https://github.com/openai/math/blob/main/CONTENTS.md ｜ Lean 范围说明 https://github.com/openai/math/blob/main/lean/docs/381.md
**工程范式：** 不追求"发一篇能署名的论文"，而是把模型在开放问题上的输出批量落盘成一个**带形式化验收入口的数据集**——736 篇稿件、376 个 family、约 42% 主线结果已形式化，每条的算力成本约 3 小时。四维光滑 Poincaré 反例是这批数据里最新、最响的一条，但它的方法论价值小于仓库结构本身。

## 设计哲学

仓库 README 的自我定位是这批工作里最反直觉的一句：这些手稿"最好被理解为一种原始研究数据（raw research data），而不是打磨过的学术论文"，并且"关于credit、优先权与同期工作，完全交由数学界裁定"。作者栏干脆写 "OPENAI"，没有个人。

这条定位解决三个现实问题：

1. **量太大，人审不过来。** 736 篇稿件如果按论文标准逐篇把关，需要一支不小的评审队伍。改成"数据"叙事，就可以用统一的、机械的准入门槛（形式化）替代逐篇人工评审。
2. **质量不均。** README 直接承认："部分未形式化的结果可能有问题，我们会尽快修。" 这句话如果出现在论文里是灾难，出现在数据集说明里是正常。
3. **署名不可解。** 结果由未公开的内部模型产生、经过多轮工具与人工筛选，作者身份无法按学术惯例分配。作者写机构，是最不坏的选择。

**产生流程是固定的一条流水线，而不是逐题定制：** 绝大多数结果用同一个过程、同一个未发布的内部模型获得，平均每条消耗约 3 小时 ChatGPT Pro 的思考算力（该模型），整轮评测共投喂约 4,000 个问题，按 result family 与 significance 门槛筛出上面这个目录。明确的例外只有两处：Riemann zeta 函数无零点区域、CM 阿贝尔簇上的 Hodge 猜想；另有一篇（zeta 的 Re(s) > 11/12 无零点区域）经过人工编辑以提升可读性。

放弃的东西：

- **放弃了"论文级叙述"**。多数稿件没有动机铺陈与文献定位，读起来像证明的直出。
- **放弃了"全量形式化"这个目标**。目前只做到 42%（主线结果口径），其余靠社区与时间补。
- **放弃了抢先定名与占位**。README 把 precedence 让给数学界，等于主动放弃"第一个发现"的学术红利。

## 关键架构决策

**目录结构服务于检索，不服务于阅读。** 三个入口：`overview` 给每个 family 一段描述，`manuscript map` 定位单篇，`preprints/` 存 PDF 与源码、附各自的引用与构建说明。family 是"主结果 + 伴随论证 + 推论 + 备选证明"的打包单位——这个设计承认了模型输出的真实形态：它往往一次给出同一结论的多条路径，而不是一条干净的主线。

**Lean 库与 Comparator 是准入门槛，不是附件。** `lean/` 是一个大库，README 建议"只编译小部分"，并给出一个真实的工程坑：`vm.max_map_count` 太低会让整库编译失败，需要重编 Lean 时加 `-DMMAP=OFF`，或设 `GLIBC_TUNABLES=glibc.malloc.mmap_max=0:glibc.malloc.arena_max=1`。检查入口是 Comparator，与 Anthropic 的形式化仓库同一套思路（声明与证明分离，独立内核重放）。

**这次的六篇是一组，不是一篇。** family 381 下面同一天挂了六个稿件：主论文《Exotic four-spheres detected by Khovanov homology》，加《Gluing, sweep operators and skein width in dimension four》《A smoothly knotted two-sphere with infinite cyclic knot group》《Polynomial monopole degrees and infinitely many exotic four-spheres》《The exact Yamabe invariant of an exotic four-sphere》《The connected-sum monoid of smooth homotopy four-spheres》。这种"主结果 + 技术底座 + 后果"同时铺开的写法，是模型批量产出后的自然结果：它一次把整条论证链挖完了。

**形式化不是抄写，是重证。** `lean/docs/381.md` 写得很直接：形式化的证明"与随附论文中的论证不同"。论文走 Khovanov 侧（skein lasagna 模、环面填充、annular 范畴），Lean 证明改用环面填充 + 非阿贝尔单极子计数，直接排除到标准球的微分同胚，不计算 Yamabe 不变量。这件事的意义超出本篇：**当形式化可以走另一条路，它就同时充当了独立复核。**

## 关键结果

**主定理（论文 Theorem 1.1，摘要口径）：**

1. 构造出同伦四维球 $X_i$（"knot-bar spheres"），其中存在一个正常框架的环面，其"正反朝向成对的平行副本"任意多重取法，在有理 $gl_2$ skein lasagna 模中给出线性无关的类。
2. 对任意定向光滑同伦四维球 $S$，$X_i \# S$ 同胚于 $S^4$ 但不微分同胚；$X_i \# S$ 的**每个柄分解都同时含一个 1-柄和一个 3-柄**。
3. 从其中挖掉一个坐标球内部，得到一个"异种紧四维球"，它无法光滑嵌入标准 $S^4$。

**边界写得很清楚：** 作者不知道 (1) 中的曲面类在任意连通和下是否仍线性无关；光滑 Schoenflies 问题仍未解决（这里的穿刺不可能出现在标准四维球中光滑三维球的两侧）。

**额外的结构性结论：** 定向光滑同伦四维球的连通和幺半群不是有限生成的；对足够大的 $u$，$(\#_u X_i) \# E$ 的各次幂两两不微分同胚（丢掉定向后仍如此），这一步依赖 $E$ 上非零的单极子计数与次数多项式的延拓。

**规模数字（仓库口径）：** 736 篇手稿 / 376 个 family；约 42% 的主线结果已形式化；约 4,000 个问题投喂；每条结果约 3 小时思考算力；10 个 family 附推理摘要；仓库创建于 2026-10-06，Apache-2.0，星数约 1.9 万。

## 范式对比

- **对比 Anthropic 的 `formal-math`（格密码四篇，11-30）**：同一时间窗、同一技术栈（Lean + Comparator），披露策略相反。Anthropic 交的是四篇互锁论文 + 完整构建 + 偏离清单 + 双内核重放，读起来像一次递交；OpenAI 交的是一个近千篇的库 + 形式化覆盖率，读起来像一次数据发布。前者可核对性强，后者覆盖面大。
- **对比 DeepMind 的 Cogentic（Cohen–Lenstra，12-03）**：DeepMind 的重点在 harness——多 agent 分工 + 对抗验证 + 持久化已验证账本，人类做 steering；Lean 形式化由 harness 完成但代码尚未公开。OpenAI 的重点在吞吐——固定流水线、统一算力预算、批量落盘。一个是"把研究过程工程化"，一个是"把研究产出工业化"。
- **对比自家 11-24 的矩阵乘法 9/4**：那一篇的范式是"把开放问题改造成评测集，用 Lean 当唯一闸门"；这次是把同一套闸门用在几何拓扑上。两次的共同点是：**验证成本被压到可以批量承受，才谈得上批量产出。**
- **对比传统数学论文**：常规是"猜想—证明—同行评审—若干年消化"。这里是"批量生成—机器验证—社区接管"。代价是没人对"为什么这个问题值得做"负责；README 对此的回应是把排序权也交出去。

## 社区评价

HN 帖（253 分，2026-12-05）的标题是"OpenAI: Smooth four-dimensional Poincaré conjecture disproved"。讨论里有几条值得记的判断：

- 微分几何从业者说，过去几个月同行"处于狂热状态"，AI 让这个领域许多大开放问题变得"荒谬地容易"，并指出四维光滑情形本来就普遍被预期不成立。
- 多人反复澄清它不是 Perelman 的那个 Poincaré 猜想：这是四维、光滑范畴的特例；拓扑与 PL 情形早已解决。
- 关于功劳：一条高票评论"Pat yourself on the back cause you'll likely not going to get any credit"，以及关于"ego 驱动的学术激励被扰动"的长串争论。也有 Bourbaki 式的玩笑——"如果 Anthropic 用那个笔名发表会很有意思"。
- 一条技术性保留：AI 在数学上先跑出来，是因为有定理证明器可以机械检查；物理没有对应的东西，所以同样的管线在物理上不成立。这条被多次引用，也是本仓库"数据而非论文"定位的隐含前提。
- 也有情绪化的反对："用 AI 证明出来的结果，感觉缺少好奇心"，以及"半千年黑暗时代三个月就结束了"这类夸张表述。

## 可复用的工程经验

1. **产出量大到人审不过来时，改换交付物类型。** 把"论文"降级为"原始数据 + 覆盖率指标"，是唯一能让量级与可信度同时站住的姿势。前提是有一个机械门槛（这里是 Lean）承担主要筛选。
2. **覆盖率要报出来，而且要报分母。** "约 42% 的主线结果已形式化" 比 "已形式化" 有用得多——它直接告诉你哪部分可以当既定事实用。
3. **把未验证部分的风险写成常态化条款。** "部分未形式化的结果可能有问题，我们会尽快修" 这句话放在 README 里是工程诚实；放在论文里是事故。位置决定了它是不是负债。
4. **形式化要允许走不同的证明路线。** `381.md` 明说 Lean 证明与论文论证不同。这不是冗余，是复核：两条独立路径同时通过，比一条路径翻译两遍强得多。
5. **批量任务的算力预算要固定。** 平均 3 小时/结果、约 4,000 个问题，是可复现的评测协议；如果每题算力弹性伸缩，"产出多"就无法归因于模型能力。
6. **family 化打包，而不是单篇化。** 模型往往一次给出多条路径与后果，硬拆成单篇会丢信息；按 family 归档，既保留冗余，也让"主结果"有明确指向。
7. **给依赖项留显式的构建坑记录。** `vm.max_map_count` 那条一句话，省掉的是每个新人的半天。
