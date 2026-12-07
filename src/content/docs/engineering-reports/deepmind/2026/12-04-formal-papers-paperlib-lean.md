---
title: DeepMind Formal Papers / PaperLib — 用一种可被内核检查的方式承认自己会错：42 个年代分片仓库 + megatheorem 私有公理机制
date: 2026-12-04
source: "https://github.com/google-deepmind/formal-papers"
---

# Formal Papers & PaperLib：AI 自主形式化论文的开放仓库

**发布日期：** 2026-12-04（GitHub 仓库创建时间 2026-12-04T17:14:54Z；12 月 6 日在 X 上被大规模转发）
**来源：** 主仓库 https://github.com/google-deepmind/formal-papers ｜分片仓库 formal-papers-2026 / -2025 / … / -pre1500（主仓 README 列全 42 个分片）
**工程范式：** 不把「AI 证明了论文」当卖点，而是把**错误的可追踪性**做成基础设施。用 Lean 4 内核做唯一裁判，用 `formalization.yaml` 记录每篇的形式化方式与公理依赖，用一个显式的 `megatheorem` 标记把「没证明但必须假设的引理」挂成私有公理——于是「哪里可能错」在机器里是可枚举的，而不是靠作者自述。

## 设计哲学

约束是形式化的物理成本：形式化一篇论文，往往需要先补出一整套 Mathlib 里还没有的背景理论。这一步纯人工要几个月，是形式化无法规模化的真正瓶颈。

**核心选择**：不逐篇从零补理论，而是先建一个**共享的、宽而欠策展（broader and less curated）的库** PaperLib，建在 Mathlib、TauCeti、cslib、cslib-frontier 之上；随着上游库补齐，再把 PaperLib 里的对应部分删掉。这是典型的「临时脚手架 + 长期向上游迁移」策略。

**第二个选择，也是这个项目最值得研究的地方**：当一篇论文调用了一个知名定理、而证明它需要大量缺失理论时，PaperLib 不假装证明它，而是把它声明为 **megatheorem**——一个带私有 Lean 公理的标记声明（`@[megatheorem]`，其传递依赖 PaperLib 的下游声明标 `@[megatheorem_corollary]`）。因为这条公理对 Lean 内核可见，`lake exe axioms` 和 `#print axioms` 可以逐篇追踪精确的公理依赖，并自动写进 `formalization.yaml`。日后某个 megatheorem 被真正证明，它的公理被解除，下游定理自动掉掉这条依赖。

**放弃的东西**：

1. **放弃「证明通过 = 论文正确」这个错觉**。README 专门开了一节 Expect Mistakes：证明由 Lean 4 内核检查、无 `sorry`，但**定义与定理陈述仍可能误述、过度简化、特化或偏离原本的非形式数学**。内核只检查「从这个陈述到这个结论」的推导，不检查「这个陈述是不是作者想说的那句话」。
2. **放弃「笔记里的差异 = 原论文有错」这个读法**。README 明写：每篇的 formalization notes 记录的是 AI 把非形式陈述翻成 Lean 4 时遇到的差异，常源于省略的通用约定、隐含的领域假设、或 AI 自己的翻译错误，**不应被读作对源论文的错误主张**。
3. **放弃「覆盖最新版本」**。若一篇工作存在多个版本，可能形式化的不是最新版。
4. **放弃「审计」叙事**。仓库没有「审计人类论文」这个步骤，只有形式化 + 自审。

## 关键架构决策

**仓库拓扑**

- 主仓 `formal-papers`：单一 Lake package，只装**共享库 PaperLib**，不含具体论文。
- 下游 `formal-papers-*`：按出版年代分片，共 **42 个**——2000 至 2026 每年一个仓；1900 年代到 1990 年代每十年一个；1500 到 1800 年代每世纪一个；再加 `pre1500`。
- 每个下游仓**没有根 `lakefile.toml`**：每篇论文是一个独立的、自成一体的 Lake package，pin 住主仓 PaperLib 的某个 revision。工程含义很明确——任一篇论文的构建失败不会污染其他篇，代价是依赖版本需要逐个 pin。

**目录约定**

- 单年仓：`{arxiv,journals,books,other}/<id>/`（例：`arxiv/2407.14091/`）
- 多年仓（1990s 及更早）：`<year>/{arxiv,journals,books,other}/<id>/`（例：`1954/journals/hoffman-taussky-normal-matrices-1954/`、`bce300/books/euclid-elements-ix-20/`）
- 每篇目录含：自己的 `lakefile.toml`、`formalization.yaml`、`Papers/<mod_id>/` 下的 Lean 文件。

**可验证性工具链**

- `lakefile.toml` 打开 `warn.sorry = true` 与 `warningAsError = true`——有 `sorry` 就构建失败，这比「记得检查」可靠。
- `lake exe axioms --root Papers`：跨篇审计重复声明与公理（允许已验证的 PaperLib megatheorem）。
- `lake exe axioms --module Papers.arxiv_2407_14091.MainTheorem`：单篇审计。
- `#print axioms <theorem>`：直接打印单条定理的公理集。
- `lake exe runLinter` 与 `lake exe module-system`：Lean linter 与 module 系统 opt-in 检查。
- 稀疏检出：`git clone --filter=blob:none --sparse` + `git sparse-checkout set arxiv/<id>`，不 clone 整个仓库就能建单篇。
- 许可证：主仓与所有分片仓 Apache-2.0；只发布宽松许可作品（CC BY / CC0 / MIT / Apache-2.0 / 公有领域）的形式化，不分发原文。

**模型与自动化方式**：仓库 README 只说「由 AI 系统自主生成」。12 月 6 日社区逐仓读取 `formalization.yaml` 的结果显示，字段为自动化方式 `autonomous`、模型 `Gemini 4`、评审状态 `agent-reviewed`、`sorry_count: 0`、公理仅剩 `propext`、`Classical.choice`、`Quot.sound`，而原论文作者一栏的 `author_endorsement` 为 `not-contacted`。**上述字段来自社区读取，DeepMind 官方博客未发布对应说明，本站不将其作为官方口径。**

## 关键结果

- **论文数量：没有官方数字。** 第三方计数存在两个版本（27,939 与 25,051），中文圈流传的「近 2.8 万篇」属于二手计数。官方 README 只列 42 个分片仓库，未声称覆盖「全部论文」。本文不采用任何未经官方确认的总数。
- **仓库规模（读取时点）**：874 stars / 95 forks / 13 open issues，Apache-2.0。
- **形式化质量的可验证面**：`sorry_count = 0`、公理集仅剩 Lean 三个标准公理（此为社区逐仓读取结果，非官方发布）。
- **官方承认的失败面**：定义/陈述可能误述；megatheorem 本身未被证明，其误述不会被证明检查捕获，且会沿依赖链传播；可能形式化了旧版本。

## 范式对比

- **对 AlphaProof 路线**：AlphaProof 是「让模型解竞赛/研究级题目」；PaperLib 是「让模型把人类已发表的结果翻译成可机检形式，并把不确定的地方标出来」。前者产出新定理，后者产出可审计的理论地基。
- **对 Anthropic 的形式化工作**（12-02 逻辑漏洞、11-30 格密码 Lean 形式化）：Anthropic 走「单点深挖 + 写成博客讲清楚」，DeepMind 走「批量覆盖 + 把诚实写进 README」。一个是论文式产出，一个是语料式产出。
- **对开源形式化社区（Mathlib）**：PaperLib 明确把自己定位为 Mathlib 的临时上游补充，且声明「上游补齐后会删除」。这是罕见地在设计阶段就写好退出路径的库。
- **对本仓 12-03 的 Cogentic 工作**：Cogentic 是 agent 协作攻一个具体猜想（Cohen–Lenstra 5-torsion），PaperLib 是工程化的规模化翻译。同一周内，DeepMind 同时展示了「尖」和「广」两条形式化路线。

## 社区评价

12 月 6 日在 X 上的传播出现明显读偏，值得记录：

- 有帖子称 DeepMind 用 AI「审计了 1500 到 2026 这 526 年人类发表的全部数学论文」，并称「AI 抓出人类论文错误、数学家沦为 AI 的学生」。对照 README：既没有「全部论文」的覆盖声明，也没有「审计」这一步，且明确写了笔记中的差异不得解释为原论文有错。
- 技术侧的真实关注点在 megatheorem 机制：把「未证明的假设」做成内核可见的显式公理，比藏在自然语言脚注里更可审计。这是本轮社区讨论里唯一有工程价值的部分。

## 可复用的工程经验

1. **让「假设」变成一等公民**。megatheorem + 私有公理 + 自动依赖记录，等价于给「我暂时没证但必须先当它对」的地方装了机器可读的标记。任何形式化/验证项目都该照抄这个模式。
2. **构建期硬失败优于事后审查**。`warningAsError = true` + `warn.sorry = true` 把「不许留 sorry」变成 CI 门禁，而不是靠人记得检查。
3. **按内容分片（年代）+ 每片独立 package**。42 个仓的组合让「某篇坏了」不阻塞全库，代价是依赖 pin 变多——如果你要做大规模语料库，这个取舍值得抄。
4. **在 README 里写清楚「这个成果不能被读成什么」**。这是防御性文档写作：预先否掉最容易被误读的三个结论（AI 抓错、笔记即错误、覆盖全部）。
5. **临时库要在第一天就写好退出路径**（上游补齐即删除）。否则内部脚手架会长成永久债。
6. **对外传播时不要给未经官方确认的总数**。本次事件里流传的 2.8 万篇有两个互相冲突的第三方计数，作者未背书。
