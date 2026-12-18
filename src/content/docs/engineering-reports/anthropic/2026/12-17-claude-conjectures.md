---
title: "Claude Conjectures — 把「没人验证」做成预算问题：230 万条 lead 筛到 270 条猜想，再用 1 亿美元买实验"
date: 2026-12-17
source: "https://www.anthropic.com/conjectures"
---

# Claude Conjectures：生物学的瓶颈从「想不出」变成「测不过来」

**发布日期：** 2026-12-17（Anthropic 公告 + 同日技术论文 *Scaling agentic discovery reveals anomalous biological phenomena*，作者 Peter H. Yoon / Jonah Kallenbach / Tianyi Peng / Raul S. Molina 等，通讯作者 Eric Kauderer-Abrams / Matthew G. Durrant / Nicholas T. Perry）
**来源：** https://www.anthropic.com/conjectures ；论文 PDF：https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf ；目录站 https://conjectures.claude.com
**工程范式：** 在**没有即时验证器**的领域（生物学），把"发现"拆成一条可以量化的漏斗：agent 群出 lead → agent 互评 → 人类科学家介入 → 目录公开 → **用 1.2 万美元/条起的现金 + 10 万美元 Claude credits 把验证外包给全世界**。核心判断写在论文最后：`"curiosity and capacity to experimentally validate interesting mechanisms will remain the limiting resources in science"`——他们不假装解决验证，而是给验证定价。

## 设计哲学

**核心约束：公开组学数据的体量已经超过能读懂它的人类专家数量。** 论文第一句就是这个：`"their growth has outpaced the expert judgment needed to interpret them"`。传统生信管线能跑全量数据，但只能找**事先定义好的特征**，且输出量大到没人看得完。

**与数学/代码的关键差别（论文自己点破）：** 数学和软件有即时、可判定的反馈（他们引了 Cursor、Anthropic 自家多 agent 团队的工作），但 `"In biology, most questions can only be answered by experiment, which can be slow and costly... agents would need to exercise such judgment themselves"`。所以这套东西**不是**"让 agent 自己验证"，而是"让 agent 自己当评审"——因为没有 ground truth，就用「证据强度 + 潜在影响」五点评分当代理指标。

**放弃的东西：** 不追求闭环自证。论文明确承认多数猜想未验证、部分可能早已被人类知道；他们选择把未验证品**公开发布**并承认其不确定性（"conjectures" 一词就是为此选的：证据强但未实验确认）。

## 关键架构决策（生成—评审—验证三段流水线）

**1）三条campaign，数据加工程度各不相同（对照组设计）**

| Campaign | 输入 | 产出 lead |
|---|---|---|
| Genome gazing（最大） | 约 **6,000 亿碱基**、约 **53 万** 个基因组/contig，切成 ≤**64 kb** 窗口 | 贡献约 230 万 lead 的绝大部分 |
| FLSHclust 复用 | 已发表数据库，约 **13 万** 个蛋白簇（DNA repeat array 相关） | 约 **7,600** 条 |
| VIA-align 结构比对 | agent 自建的结构比对程序，跑 **227 万** 个结构的 **2.6 万亿**对两两比对 | 约 **73,000** 条 |

**2）"genome gazing"：不给工具，直读原始序列。** 论文写得很直白：`"asked Claude to use its ability to interpret raw DNA without tools"`——模型只看序列就能大致判断编码蛋白的结构、有时是功能。有工具的 agent 再接着跟进候选。这是把"模型的先验"当成第一级筛子，而不是先跑 BLAST 再说。

**3）VIA-align（自建工具，已开源）。** 现有工具的三难：TM-align 只看整链、会丢掉埋在长链里的结构域；DALI 能分域但跑不动百万级两两；Foldseek 能跑量但远端同源召回不如 DALI。VIA-align 三步：小神经网络描述残基 → 分片打分（按结构域自身大小-judged）→ 用其它结构做"路标"迭代精修（A 对 B、B 对 C 推出 A 对齐 C）。论文称：只给两条链时，找到的共享结构域数量与 DaliLite 相当（248 对从未见过的难例上领先 **2.3 分**，95% 区间 −4.4 至 10.4），**计算时间少数百倍**。

**4）评审机制：agent 互评 + 人类只做终审。** 一个 agent 找到线索后，其它 agent 批判、查文献评新颖性、**复现分析**、再由另一组 agent 打"如果为真有多重要"。过筛的才贴到人类看得见的 forum。漏斗：约 **230 万** 独立 lead → **33.1 万** 标记 promising → **约 6 万** 进 forum → 人类参与 **约 2,000** → 最终 **270** 条 conjecture 进论文。

**5）反记忆测试（rederivation）。** 给模型某条猜想的底层数据，**隐藏物种名、不给文献**，让 AI judge 打分能复述多少论断：Model 7 在 **99.7%** 的尝试里说出了核心论断（Model 4 97%，Mythos 5.2 91%），**89%** 的猜想能复述 ≥90% 的论断（对比 79%、53%）。把数据抽掉后，Model 7 只在 **1 条** 猜想上说中核心论断——作者用这个来排除"背答案"。

**6）无监督 scaling 实验：1–100 个 agent、24 小时、三套数据。** 30 agent 时 Model 7 lead 最多；每十亿输出 token 的高分 lead 随模型能力**近似指数上升**，六个模型跨度约 **50 倍**；100 个 agent 跑 24 小时的产出，单个 agent 估计要 **两个月**。大团队还能找回小团队的大部分高分 lead。

**7）四个实验验证（同一篇论文里做完）。**
- **ebg 操纵子**：50 多年未知底物。agent 从"活性位点带负电 + 邻近氨基酸转运体 + 附近有胶原代谢基因"推出底物是 **Gal-Hyl**（胶原降解产物）；纯化酶体外实验证实。
- **FRIDGE**（five-ribonucleotide-instructed dual-guide endonucleases）：RuvC 结构域与 TasR / IS110 同源，每个 repeat 含两个可变 5 碱基段，推断两条 guide 共同指定靶点（通常重叠 2 nt，共 **8 bp**）。测了 **24** 个 ortholog，**4** 个在无细胞体系里切断双链、RuvC 位点突变则失活。
- **珊瑚里的 DNA 切割酶**（限制酶样机制）。
- **动物基因组里首个"自我剪接"蛋白（intein）**。

**8）验证瓶颈的资金化。** 最多 **1 亿美元**总额；每条猜想一单：**12 万美元现金**（含最多 2 万美元间接费）+ **10 万美元 Claude credits**（走 AI for Science 项目）；要求 6 个月内公开结果（**包括 null results**）；机构须为学术/非营利且同意申请，申请人须有 Claude Enterprise / Team 权限；1 月第一周开始审。实验室自己设计实验，**结果归实验室**，Anthropic 不干预发表。

## 关键结果

- 时间线：两个多月，先 **Model 4 跑 7 周**、再 **Model 7 跑 4 周**。换成 Model 7 后高分 lead 每十亿 token 涨约 **10 倍**；**约 75%** 的入选 conjecture 是在 Model 7 这 4 周里首次出现的。
- 量级：**~230 万** lead → **~33.1 万** promising → **~6 万** 进 forum → 人类介入 **~2,000** → **270** 条成文，其中**数百条**已上公开目录；对照的"两个多月做出数万条候选发现"。
- Anthropic 科学家自述：`"they'd normally be lucky to come up with a handful of comparably strong ideas in a year"`。
- 开放资产：VIA-align 开源；**mgdb**（蛋白质与周围 DNA 的库，数十亿条）公开为 Claude connector；目录每条都附证据、重要性论证、下一步建议。
- 附带产出（非实验验证）：可能存在的**第 23 种氨基酸**（基因组+蛋白质组证据）；鲨鱼嗅觉受体里被忽略的大族（GPR139-like，单种内常有数百到数千拷贝）；蜂鸟可能缺 killer T 细胞；霉菌把巨病毒基因组拆成数百个 DNA 小环传代。

## 范式对比

- **对比本家数学/代码类工作（AlphaProof 类）**：那一类是把"人写证明"改成"人审 1% 证明"——有验证器，所以能闭环迭代。这里没有验证器，只能把**评审**做成模型能力，把**验证**做成外部预算。这是同一方法论在不同验证成本下的分岔。
- **对比传统生信管线**：管线 = 预先定义特征 → 全量扫描 → 人读输出；这里 = 开放指令（"任何新颖、反常、如果为真会改写教科书的东西"）→ 模型自选方法 + 自建工具 → 模型互评 → 人只做终审。从"召回既定特征"变成"召回未知类别"。
- **对比 OpenAI 路线**（本 wiki 已收录：GPT-6 蛋白设计、MedChemBench 等）：OpenAI 更多是"模型能力进湿实验流程"，Anthropic 这里多了一层**把外部科学家变成验证算力的制度设计**（目录 + 资助 + 公开 null result 要求）。

## 社区评价

- Dario Amodei 当日在 X 上强调 FRIDGE 是"agent 描述后，团队 **两周** 内在实验里验证"的案例，并直言"我们还不知道这是否会是有用的工具"（该帖显示 35.77 万浏览）。
- 第三方报道集中在一个争议点：这些猜想**未经独立实验室验证**，部分可能早已为人类所知；Anthropic 自己在公告里也承认（"Some won't hold up and others may already be known to scientists"）。
- 本次未取到可核查的 HN / Reddit 技术讨论原文。

## 可复用的工程经验

1. **没有验证器的领域，把"评分 rubric"当真——但要用反记忆测试来防作弊。** 隐藏来源 + 抽掉数据两次对照（99.7% vs 1 条）是这套东西里最便宜也最狠的一道质检，任何"模型自评"体系都该抄。
2. **漏斗必须逐级记数并公开。** 230 万 → 33.1 万 → 6 万 → 2,000 → 270 这条链，把"人力在哪一级卡住"说清楚了；没有这条链，任何"AI 做了科学发现"的说法都无法复核。
3. **先做工具再跑量。** 第三条 campaign 的输入是 agent 自己写的比对器——把"要不要造工具"交回模型，往往比预置工具召回更多（VIA-align 数百倍加速换来的 73,000 条 lead 是直接收益）。
4. **评审与生成分离，且评审要多轮不同角色**：批判 → 新颖性文献核查 → 复现分析 → 重要性打分，四个不同 prompt 的 agent，而不是让同一个模型"你觉得它对吗"。
5. **规模实验要等总预算。** 24 小时固定、1–100 agent 梯度、只变团队规模，才能把"team scaling"读成曲线；这点和 Anthropic 同月那份 λ（0.38–0.91）的 agent scaling 报告是同一套实验纪律。
6. **外包验证要写明 null result 义务。** 只公布成功会污染后续所有"命中率"估计；他们要求 6 个月内公开含阴性结果，是给这条流水线留下可校准的未来数据。
