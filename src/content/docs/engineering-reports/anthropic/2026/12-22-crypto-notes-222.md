---
title: "crypto-notes：222 篇 Claude 署名的密码学笔记 — 一次无公告、无 PR、无人类作者的仓库投放，可信度被交给「可跑的自查脚本 + Lean 目录」而不是审稿"
date: 2026-12-22
source: "https://github.com/anthropics/crypto-notes"
---

# anthropics/crypto-notes

**发布日期：** 2026-12-22 18:15 UTC（单一 `Initial release` commit；仓库创建于 2026-12-03）
**来源：** https://github.com/anthropics/crypto-notes
**工程范式：** 不写 blog、不进 newsroom、不收 PR 和 issue——**把 AI 产出的研究直接当制品扔进公开仓库**：每条笔记自带 `SOUNDNESS.md`、`lean/` 证明目录、`check.sh`、变异测试记录。**可信度模型从「同行评审」换成「拿回去自己跑」**。

## 设计哲学

**核心约束：** 这些结果**没有人类作者可以背责**。提交记录里作者是 Claude（GitHub 账号 `claude`，commit 2026-12-22T18:15:08Z，提交信息只有 `Initial release`），README 只写：`This repo contains rough notes and working ideas related to cryptography research. Unless otherwise specified, these notes are presented "as is", without warranty of any kind.`

面对「没人背书」这个约束，Anthropic 的处理是**把可验证性做成制品的一部分**，而不是靠声明或公关：
- **每个子课题一个目录**，编号 000001–000222（`notes/` 下共 223 项 = 1 个 readme + 222 篇）。
- **不接受外部贡献**：README 明写 `Pull requests and issues will not be accepted`。**放弃社区纠错机制**，换取「这批东西是某个时点的快照，不会被改」。
- **双许可**：MIT 或 CC0 1.0 任选（仓库同时放 `LICENSE-MIT` 与 `LICENSE-CC0`），第三方材料保留各自许可。
- **不动用公告渠道**：没有配套 blog、研究页也未列出（第三方核查如此，见下）。

**放弃的东西：**
- **放弃署名与责任链**：没有人类作者、没有 PI、没有审稿意见。
- **放弃交互**：不收 issue，等于放弃「哪里写错了」的外部回执——所有纠正只能由读者在自己那边做。
- **放弃精修**：原文自我定位就是 `rough notes and working ideas` / `unpolished working ideas`，指望的是 `advance discussion of cryptography`。

## 关键架构决策

**仓库形态（可自查的部分，最值得抄的设计）：**

- **每篇笔记是一个自足工程目录**，不只是一段 markdown。以 `000011-bitcoin-upgrade` 为例，目录里有：
  - 17 个正文章节（`01-output.md` … `17-faest-pitfalls.md`），配套 `README.md`、`REQUIREMENTS.md`、**`SOUNDNESS.md`**、`references.md`、`appendices/`、`figures/`；
  - **`lean/` 目录**（形式化证明）
  - **`mutants.toml` + `mutants-survivors.txt`**（变异测试：造 mutant 看测试/证明能不能杀死）
  - **`check.sh`**（自查入口）、`scripts/`、`results/`、`.gitignore`
  → **判据不是「作者说了什么」，而是「`check.sh` 在我机器上跑不跑得过」。**
- **选题分布（看目录名即知）**：000001 threshold ML-DSA、000002 fast P521/P384、000003 fast ML-KEM/ML-DSA、000004 fast FrodoKEM、000005 PQ VOPRF、000006 FAEST、000007 verified ML-DSA、000008 threshold MPC-in-the-head、000009 hash-based PPSS、000010 single framework，直到 000220 quantum entropy new inequality、000221 quantum oracle polynomial speedup、000222 security games against VCVIO。
  → 前半段是**后量子密码的阈值化与工程加速**，后半段滑向**量子复杂性/组合数学**。
- **两篇被市场放大的条目**：000011（比特币后量子升级设计评审，17 章）与 Zcash 的 Tachyon 后量子部分测试（第三方报道口径；本仓库按编号组织，无单独公告）。
- **仓库语言构成**（GitHub 统计）里同时有 Lean、C、Rust、Python、Assembly 等——**说明笔记的附属物是真代码与真证明，不只是论断**。

**未披露：** 生成这些笔记所用的模型版本与运行方式；有多少篇含 Lean 证明、多少篇只有文字论证；是否存在内部评审；单篇的完成度分级。

## 关键结果

- **规模**：**222** 篇编号笔记（000001–000222），全部标 `By Claude`；**1** 个 commit 一次性投放。
- **社区反应（截至 2026-12-25 抓取）**：**2,395** stars、**582** forks——一个没有 blog、没有发布会的仓库在 3 天内到这个量级。
- **市场反应（第三方报道，非官方口径）**：其中涉及比特币/Zcash 后量子路径的两篇被广为传播，报道称 ZEC 一度从约 $600 涨到约 $750（+25%）、BTC 两小时内涨约 5%。**这是叙事驱动而非技术验证驱动的价格反应**，仓库自身明确声明「是 raw notes，不是安全审计，不是背书」。
- **第三方对内容的两点注意**：
  - 有报道指出 Zcash 那篇自己写明「不是提案」；
  - 也有报道强调这批笔记「不是 audit，也没有 issue 或 PR 被接受过」——**读法应当按「待验证工作假设」处理**。

## 范式对比

- **对比 OpenAI 同期的处置**（12-21 GPT-6.2 Cyber + Daybreak for Cryptography）：一周里，OpenAI 给密码学能力**加护栏、单开受限试点**，Anthropic 则**把 222 篇密码学笔记直接毫无筛选地开源**。两家对「AI 碰密码学」的反应完全相反：一个收，一个放。
- **对比 Anthropic 自己的 formal-math 仓库**（11-23 VP ≠ VNP、11-30 格密码）：那条线是**带人类作者、带 Lean 内核检查、配 blog 说明**；这篇是**无 blog、无人类作者、无 issue**。同一条「AI 产出形式化结果」路线上的两种发布规格——**作者透明度换成了体量**。
- **对比 AlphaProof / Lean 社区做法**：学术形式化通常要求「问题明确、证明进 library、人类 review」；这里**不发论文、不进 library、不进 review**，直接以 repo 形式交付。
- **对比 DeepMind 的 formal-papers（12-04）**：那边是**批量把已发表论文转成 Lean**（24,636 篇，带"agent-reviewed"标记并自认"we expect there to be mistakes"）；这边是**原创性问题式的笔记**。一个是转换流水线，一个是生成流水线。
- **对比一般的「开源权重」释放**：权重的可信度靠 eval 与复现；笔记的可信度靠 **`SOUNDNESS.md` + `lean/` + `mutants`**。**这类制品需要第三种发布协议**，而不是套用模型发布的套路。

## 社区评价

- 主流科技报道的角度是「**Claude 独立署名**」这个事实本身，以及「无 blog 公告、单 commit、无人类作者」；
- 加密货币媒体（CoinDesk、The Block、Reuters 转述）把焦点放在比特币/Zcash 两篇上，并强调**「不是审计、不是背书」**；
- 中文技术日报对它的描述集中在「**附可机器验证的 Lean 证明**」这一点上；
- **可核查的批评目前很少**——因为没人读得完 222 篇；这也是这种投放方式的弱点：**体量本身把审读成本转给了读者。**

## 可复用的工程经验

1. **当产出没有人类作者时，把「可验证性」做成目录约定**：`README.md` + `SOUNDNESS.md` + `lean/` + `check.sh` + `mutants` + `results/`。这六件套让一个陌生读者**不依赖作者信任**就能给出判断。
2. **变异测试是「没有审稿人时的审稿人」**。`mutants.toml` / `mutants-survivors.txt` 的意义在于：它证明了测试与证明**真的会失败**——比「我们的证明通过检查」强得多。
3. **一次性单 commit 投放，是对「这是快照」这个语义最诚实的做法**。配合「不收 issue/PR」，读者就知道看到的东西不会漂移。
4. **不要给 AI 产出配一个不存在的审稿流程**。这批发的东西**没有**说「经内部评审」——相反写的是 `as is`、`rough notes`。**把不确定性写进 README 第一段，是信任成本最低的做法。**
5. **体量不等于验证**。222 篇 + 无公告，意味着传播靠的是**摘要叙事**（尤其那两篇加密资产相关的）。**发布方要预期「只有 1–2 篇会被真正读」**，因此关键篇目应当自带**更硬的自查入口**——这点在 000011 上做到了（有 `check.sh`、有 lean、有 results）。
6. **别把密码学笔记当安全审计引用**。仓库和第三方都反复声明不是 audit——**引用这类 AI 产出时必须带「待验证假设」标签**，否则会像这次的行情反应一样，把工作笔记当结论。
