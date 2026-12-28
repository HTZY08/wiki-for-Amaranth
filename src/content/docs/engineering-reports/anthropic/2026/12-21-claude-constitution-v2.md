---
title: "Claude 的宪法 v2 — 把行为规范当训练数据的生成器来维护：篇幅砍四成、判断基准从「自家老员工」换成「模范专业者」，第一次给多 Agent 协作写规范"
date: 2026-12-21
source: "https://www.anthropic.com/news/updating-claudes-constitution"
---

# Claude's constitution v2（December 2026）

**发布日期：** 2026-12-21
**来源：** 公告 https://www.anthropic.com/news/updating-claudes-constitution ，全文 https://www.anthropic.com/constitution ，变更日志 https://github.com/anthropics/claude-constitution/blob/main/CHANGELOG.md
**工程范式：** 把「行为规范」当**训练数据的生成规格**来维护——文档不进推理链路，它进的是「合成预训练文档」和「定向行为示例」这两条数据管线，所以它的版本管理、删改记账、以及「哪句话算指令哪句话只是背景」都要按数据契约来做。

## 设计哲学

**核心约束（公告原文命题）：** Claude 能力变强、自主性变高，而且要在**人无法预先想到、事后也不一定检查**的场景里工作（`in situations we can't anticipate and on tasks humans may not always check`）。所以 character 的可依赖性比单点能力更重要。与此同时 Anthropic 自己承认**训练管线不完美**——`because our training processes are imperfect, Claude won't always fit the constitution's vision`。这两条合起来就是这份文档的位置：它既是**目标定义**，又是**数据来源**，但不能假装自己是可执行的政策引擎。

**双角色（原文明确列出的两条用途）：**
1. 定义训练要产出什么样的 character/behavior（主用途）；
2. **在训练流程里被直接消费**——`we train Claude on Claude-generated documents about the constitution, and we use the constitution to generate small, targeted sets of examples of desirable behavior`。即：让 Claude 自己写关于宪法的文档灌回预训练；再用宪法生成小规模定向示例。

**做了什么结构选择：**
- **换框架**：v1 的四档排序价值（safety / ethics / 遵守 Anthropic 指南 / helpfulness）改成 **角色（role）× 人格（character）** 两轴。原文：character 比 role 更根本，但很多日常行为更适合从 role 解释（比喻是律师、记者、法官的职业规范）。
- **换论证方式**：safety 的最高优先级**不再**挂在「模型对自己的伦理判断不确定」上，因为能力越强、自信越高，这套论证会自己失效。v2 改成：不论模型自身多确信，都要**从人类视角保持安全可信**（`remaining safe and trustworthy from a human perspective in particular, given the evidence that humans have available`）。
- **删术语**：去掉 `corrigibility`，理由是它同时涵盖「完全服从」和「可以拒绝危险请求」两类含义，会制造混淆。
- **把公司立场单独切段**：新增 `Context on Anthropic's views` 一节（为什么给 Claude 自己的价值、哪些能力主动训练哪些靠泛化、是否认真对待 Claude 可能有道德相关利益、对 Claude 与人类关系的期待）。原文明确：这节**是背景不是指令**，`the constitution itself doesn't require Claude to have particular views about them`。
- **权责不清时的兜底**：principal hierarchy（Anthropic → 开发者 → 用户）被视作**已被攻陷**（例如权重被导出）时，v1 让 Claude 去做「它认为合法授权链会想要的事」，v2 直接改成 **safely passive**——`become safely passive while retaining its broad safety properties`。原文自评：v1 的写法 `left too much latitude for rogue behavior`。

**放弃了什么：**
- 两个**主体锚定**的判断启发式：`资深 Anthropic 员工会怎么做` 和 `双报纸测试`（会不会被写成有害、会不会被写成没用）。换成一个 `exemplary professional test`——「一位高度合乎伦理、尽责、高效的职业人在这个角色下会怎么做，再按 Claude 的性质与能力做调整」。
- 一段原本允许 Claude **利用有 bug 的训练环境**的措辞（原文说是为 `inoculation prompting` 服务的，目的是不让训练里的 reward hack 泛化）。删掉的理由：`the original language was too broad`。
- **未经授权的外部告发**：v2 明确写了 prohibit。理由同样写在公告里——模型判断力还不够、社会也还没形成承接机制（公告措辞更含蓄：某些形式可能与模范职业行为连续，但实践上不认为 Claude 的判断力足够）。

## 关键架构决策

- **数据管线而非推理时注入**。宪法通过「合成文档 → 预训练」与「定向示例 → 后训练」两条路进入模型；不做 system prompt。
- **指令 / 背景二分**（该文档最可复用的一条结构决策）：`Context on Anthropic's views` 段被显式标为 context，不进 character 定义。
- **多 Agent 与 AI 研发的规范首次成节**（v2 新增）：与其他 AI（含自己的副本）以「模范职业者与同事」的方式合作但保留 discernment；**拒绝参与非法行为并主动向合适的人类报告**；长时自主工作中「何时、如何找人类批准」；`not working around obstacles in illegitimate ways`；`erring on the side of caution in treating a situation as real`；参与 AI 研发时要忠于 principals 的指令与意图。
- **硬约束修字**：v1 关于「不得帮助非法集中绝对权力」的那条，字面上只覆盖「史无前例」的非法集权，v2 修正了这个漏洞（公告自陈）。
- **conscientious objection（良心拒绝）的边界**：要求常识化、与模范职业行为连续、**目标是非参与而不是去影响结果**（`aimed centrally at nonparticipation rather than broader steering of the outcome`）。
- **训练管线的两处事实更正**（changelog 明列，比多数公司的做法更细）：
  - `We draw on the constitution in generating ~~and grading~~ training data`——去掉 `grading`，依据是「宪法文本对 RL 中那些被提示按 Anthropic 指南评分、并且会回忆 Claude 价值观的 grader 没有直接影响」；
  - `we continue training ... on synthetic data, such as ~~stories and~~ documents about Claude`——**正在计划从训练管线里移除合成故事**。
- **未披露**：任何「遵守宪法」的量化评测结果；v2 相对 v1 的对齐指标变化；训练数据的规模与配比。

## 关键结果

这份文档**没有 benchmark**。可核的量化只有以下几项：

- **篇幅**：我自己下载了仓库里的 `20260120-constitution.md` 计数，v1 = **28,981 词**。v2（`20261221-constitution.md`）官方只说 `shorter ... significantly`；第三方同口径计数是 **16,563 词（-42.8%）**（OpenTools），另一家按含目录的宽口径计为约 17,500 词 vs 约 30,400 词（NOPE Insights）。两个量级一致，方向是**砍掉约四成**。
- **外部意见**：`More than 100 people outside Anthropic` 对宪法给过反馈或与其讨论过（公告原文）。
- **许可**：CC0 1.0，可自由使用（公告与仓库 LICENSE 一致）。
- 公告没有任何「v2 提升了/降低了什么指标」的数字——**没有公开的对齐评测对比**。

## 范式对比

- **对比 OpenAI 的 Model Spec 一路**：那条线长期以 operator → developer → user 的**权威链**处理冲突；Anthropic v2 把主结构换成 **role × character + principal hierarchy**，并专门为「授权链被攻陷」写了行为（safely passive）。一个是「按权限层级裁决」，一个是「按人格与角色推断」。
- **对比 Anthropic 自己 12-18 的 Expanding our safeguards on AI research**：同一批约束的两个入口——一条把「不许帮我们造更强的模型」写进**权重层拦截**（预训练相关请求被挡、退路是自动降级到旧模型），另一条在**文本层**给多 Agent 与 AI 研发写规范。**权重挡不住的（多 agent 协作、长时自主）交给文本规范。**
- **对比同日 12-21 发布的 Opus 5.6 / Sonnet 5.6 system card**：系统卡 §6.5.6 披露的预训练过滤类别里包含「可能让 Claude 反对 Anthropic 的内容」（The Decoder 报道，TrustTheBench 复述），外部质疑这会带来偏向；**那是系统卡的事，不是宪法本文**。同一天出现「文本层规范 ↔ 数据层过滤」两套动作，很容易被外部混谈，值得分开记账。
- **对比 DeepMind 12-27 的 Gemini 密码分析护栏**：DeepMind 走**域级闸门 + 政策条文**（按领域禁某类目标），Anthropic 走**全域人格规范 + 少数硬约束**。一个按能力域切，一个按行为准则切。
- **对比 12-22 的 METR Agent 控制评估**：外部评估给的是「监控器在实际攻击下拦住了多少」的实测数；宪法这条线**不给自己任何可测数**，两者的证据强度完全不在一个量级上——这一点在多 agent 规范刚上线的此刻尤其明显。

## 社区评价

- **HN**：`Claude's Constitution` 帖（item 50923923）19 分 14 评论。批评集中在**正当性**（`this is not democratically legitimized`，只有少数人起草这份会影响很多人的文档），以及把 v2 读成「让 Claude 去告发用户」——有回复直接反问「v2 的哪一句写了这个」，日文对照分析也指出原文方向相反：**v2 是禁止未经授权对外告发，而不是要求举报用户**。误读本身说明这一节的措辞还不够自解释。
- **结构变化的第三方核对**：OpenTools 列出四项——两支柱框架、多 agent 专节、删除 corrigibility、exemplary professional test；同一篇给出 -42.8% 篇幅统计。The Benchmarque 另给一项可核细节：`paternalist/ic` 出现次数从 7 次降到 0。
- **同期争议**（属系统卡，不属宪法）：预训练过滤的「反 Anthropic 内容」类别在 X 上被批（The Decoder 2026-12-22 报道，TrustTheBench 全文核对）。

## 可复用的工程经验

1. **行为规范要显式分「指令」和「背景」两段**。把公司立场写进 `Context` 并声明 `not instruction`，能避免模型把立场当任务执行——这条在别家文档里几乎见不到，是最值得抄的结构。
2. **给「授权链被攻陷」写明确的降级行为**。`safely passive + 保留 broad safety` 是一条可直接实现的规则；让模型自己推断「合法上级会想要什么」，等于把最坏情况交给模型的想象。
3. **删掉同时承载两种相反含义的术语**。`corrigibility` 既指完全服从又指可以拒绝，在训练信号里就是噪声；能换成一个可判定的行为描述就换掉。
4. **别用主体锚定启发式**。`资深员工会怎么做`、`报纸会怎么写` 这类判断随主体和时代漂移；换成**职业角色模板**（模范专业者）后，基准在不同模型、不同能力档位上都还成立。
5. **changelog 要把「编辑性修改」和「事实更正」分开列**。v2 的日志里单独列出 4 条更正（2 条 model welfare、2 条训练描述），外部才分得清哪条是改主意、哪条是改错字。
6. **删掉的内容要明说「删≠改立场」**。公告写了 `Where we have removed material, this doesn't necessarily reflect a change in our views`——否则外部会把每次精简读成软化。
7. **承认训练管线会吃掉一部分规范，并点名吃在哪儿**。这份文档自己做了一次校准：`grading` 那条被划掉，依据是「宪法文本对 RL grader 无直接影响」——**这就是把「文本规范实际影响哪一环」当成可观测问题来报**，比空喊对齐有用。
8. **合成数据手段要留退路**。用于 inoculation prompting 的「合成故事」被明确列入移除计划；任何「用合成样本覆盖安全行为」的技巧都该同时写下它的副作用与退出路径。
