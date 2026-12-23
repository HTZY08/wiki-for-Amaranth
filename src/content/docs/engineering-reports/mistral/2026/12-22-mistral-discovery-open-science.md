---
title: "Mistral Discovery — 新开一个「开放科学」研究组：不与超算比规模，改用小模型 + 论文级 benchmark 换科学界的算力入口"
date: 2026-12-22
source: "https://mistral.ai/news/mistral-discovery"
---

# Mistral Discovery: Frontier AI in the hands of scientists

**发布日期：** 2026-12-22
**来源：** https://mistral.ai/news/mistral-discovery
**工程范式：** 不追求私有前沿模型，做「可被学术界复现的科学仪器」：小参数模型 + 传统 benchmark 之外的论文级理科评测（CritPt v2 / RiemannBench / MathArena），并把这些评测结果与单位美元成本一起报。

## 设计哲学

**核心约束：** 原文开头给的是**访问权约束**而不是算力约束：

> the scientists whose work made these advances possible increasingly have no guarantee of access to the models their research helped build. Access, and what one is permitted to ask, is decided by a handful of companies gatekeeping the tools of discovery.

**做了什么选择：**
- **以 Bell Labs 为模板建团队**：`in the spirit of Bell Labs`，把领域科学家 + AI 研究者 + 工程师混编；目前**十余名科学家**（`It numbers a dozen scientists`），明年显著扩张。
- **两条使命**：(1) 与内外科学家做研究；(2) 用最难的科研问题反过来塑造下一代开放模型与工具。
- **工具优先于自动化**：`Many recent announcements focus on automating the narrow, repetitive technical tasks ... However, science moves forward when new instruments and tools expand the boundaries of what we can measure` ——明确不做「自动化科研流程」，要做**新的测量/仿真仪器**。
- **「便宜到可以冒险」是设计目标**：
  > The cheaper it becomes to be wrong, the more adventurous we can afford to be.

  模型要小到**单台笔记本**能跑，并公开方法论、数据集、thinking traces。
- **合作闭环**：CNRS、INRIA、CERN、ASML、Samsung、École Polytechnique/École Normale Supérieure。
- **公开数据集共建**：与 CNRS、INRIA 及数学家共建开放数学数据集。

**放弃的东西：** 不做「专有 oracle」的定位（`not a proprietary oracle locked behind hyperscaler budgets`）；不把重点放在自动化既有科研流程；也未承诺模型权重在发布当日可用（本页未列权重计划）。

## 关键架构决策

原文未给通用架构细节（层数/注意力/参数量的 Mistral 5 系列技术细节见 12-17 那篇分析），本篇给出的是**研究组合与评测装置**：

- **物理感知 Transformer（与 École Polytechnique 合作）**：两篇预印本 `arXiv:2612.08449`、`arXiv:2612.15105`，做的是「强量子效应材料/原子气体的动力学性质预测」的新网络结构。
- **仿真类工具**：从一篇随机流体力学论文 + 队友的 CUDA 实现出发，一名统计物理博士生用 Mistral 5 Flash（via vibe-cli）做了交互式 WebGPU 可视化器，自带 FFT，实时模拟数十万粒子。
- **产业侧模型**：与 ASML 合作的 transformer 预测压力/速度场（`arXiv:2610.14687`）；Crashtral 物理基座模型（毫米级精度预测车辆碰撞变形）；与 CERN 签署意向书，训练基于数十亿次模拟 LHC 对撞的专用物理模型。
- **评测装置（自建/自选基准）**：CritPt v2（研究级物理推理，hard subset）、RiemannBench v1.1（Mistral 5 Flash 跑在 Surge Terminus 2 harness、max reasoning；其他分数取自 Surge AI 榜单 2026-12-21）、BrokenArXiv、MathArena、IMO、Putnam。
- **评测纪律**：全部在**无网络、无工具**的沙箱里跑，由**独立的前沿模型判分**，并做了训练数据污染排除措施（`measures to exclude training-data contamination`）。

**未披露：** 团队人数之外的资源承诺（算力配额）、通用模型的技术改动、"prefix/权重发布"时间表。

## 关键结果

原文自报（全部为厂商口径）：

- **开放权重榜首**：Mistral 5 Flash 与 Nano 在 CritPt v2、RiemannBench、BrokenArXiv、MathArena 上领先开放权重模型，**在 CritPt 与 RiemannBench 上超过 Claude Fable 5.1**。
- **尺寸对比**：`Our models are 7x smaller than our open weights competitor Kimi K3.1`；Nano 可在单笔记本上做研究级数学推理。
- **IMO**：Mistral 5 Flash 与 Claude Fable 5 都是**满分 42/42**；Flash **不到 $1**，Claude **$51**；Nano 以约 **$2** 越过 29 分金牌线。
- **Putnam（2026-12-05 举行）**：Flash 与 Nano 各解出 **11/12 题**（Nano 在 C2、Flash 在 D3 有小错）。
- **日常成本**：Nano 在**学生笔记本**上为 Erdős 问题给出四个解，花费**不到 $3**。
- **组织事实**：团队已低调运行数月；与 CNRS/INRIA 共建开放数学数据集作为第一步。

## 范式对比

- **对比 12-17《Mistral 5 Nano / Flash》**：那篇是「小模型 + 品牌级 benchmark」的产品叙事；这篇补上了**为什么做小**——为了「错得起」，并把评测搬到学术用的研究级基准上。
- **对比 12-03 Crashtral**：Crashtral 是把 scaling law 搬进碰撞仿真；Discovery 是把同类思路组织成一个**常设研究机构**（Bell Labs 模式）。
- **对比 DeepMind 的科学方向**（12-17 Google.org 研究激活基金、AlphaFold 类工作）：Google 用大模型 + 领域产品化，Mistral 用**小模型 + 开放数据集 + 学术合作**，押的是「可复现性」而非「更强」。
- **对比 OpenAI Voyager（12-21）**：两者都在做「前沿能力不与公众同权」的应对方案，方向相反——OpenAI 收紧成邀请制准入，Mistral 放低到单台笔记本。
- **对比 Kimi K3.2 Flash（同日）**：同打便宜牌，Kimi 打**执行体密度**（1M 上下文 + 高并发），Mistral 打**研究级理科正确性 + 单位美元**。

## 社区评价

未取得可核查的 HN/Reddit 原始讨论串。第三方讨论主要围绕 IMO/Putnam 的**成本对比**（$1 vs $51）、以及「小模型 7× smaller 的说法需要分母说明」这一质疑。原文所称的污染排除措施没有给出细节，无法独立验证。所有数字来自 Mistral 官方页面与其图表，未经独立复现。

## 可复用的工程经验

1. **「错得起」是可量化的设计目标**：把单位美元成本压到很低，才会产生「多采样几次」的研究行为——所以要为预算敏感用户单独定义一次采样成本上限。
2. **基准要选有 headroom 的研究级评测**：CritPt/RiemannBench/Putnam 这类题在头部模型间仍有差距，能在小模型上反映真实能力，而不是饱和的公开榜。
3. **评测基础设施要写清装置**：在哪个 harness、什么 reasoning 档、谁判分、怎么排污染——这些是分数可比的前提。
4. **把「新仪器」和「自动化流程」分开**：自动化能省人工但不扩大测量边界；真正的科研增量来自新的仿真/预测模型。
5. **开源要开方法论、数据集、thinking traces，而不只是权重**：论文级复现需要过程数据。
