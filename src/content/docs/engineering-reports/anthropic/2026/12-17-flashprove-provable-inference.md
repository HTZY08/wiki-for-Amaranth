---
title: "FlashProve 更新 — 把「证明什么」从 token 相等改成 DiFR 上界：重算服务器 + 架构隐藏 + 护栏证明，代价是 3–5× prefill"
date: 2026-12-17
source: "https://www.anthropic.com/research/progress-on-flashprove"
---

# Progress on FlashProve: New features and improved efficiency

**发布日期：** 2026-12-17（原文标注 2026-12-22 增补一节，为 Section 3 补上 VerInf 早期工作的引用）
**来源：** https://www.anthropic.com/research/progress-on-flashprove
**作者：** Alex Allain、Alessandro Chiesa（EPFL / StarkWare）、Miranda Christ（MIT / RESI）、Rahul Dalal、Giacomo Fenzi（EPFL）、Ben Mayer（Anthropic Fellows / MIT）、Roy Rinberg（通讯/lead）、Guy Weissenberg（EPFL）；按字母序署名
**工程范式：** 把「证明推理没被篡改」做成**离线重算 + 承诺证明**的旁路系统——推理服务器原样不动、证明跑在关键路径之外；为了让这种证明在真实规模下可用，它主动把语义保证从「逐 token 等于已承诺模型」降级为「整条回复的 DiFR 分数不超过声明上界」，再用更紧的协议把成本压到 3–5× vLLM prefill。

## 设计哲学

**核心约束一：验证必须在不用改推理栈的前提下成立。** 原文把部署形态直接写成「重算服务器」结构：provider 一次性承诺权重；推理服务器照常生成；重算服务器把 prompt 与 reply 一起再跑一遍（prefill，一次前向）并出证明；客户端验证明文里的上界。两条理由原文写得很直白：

> First, generation (decode) produces one token at a time, whereas recomputation (prefill) processes the prompt and the whole reply in a single pass, with far higher throughput. Second, it separates serving from proving: the inference server does not need to be modified, and it can run an optimized engine and reply without waiting for a proof.

代价是「证明不是端到端」——它证明的是**重算结果**与**实际回复**之间的距离界，而不是每次采样的过程本身。

**核心约束二：原生推理本身就不确定。** 原文把这点写成前提而不是缺陷：浮点加法不结合、GPU 型号/卡数/batch 改变运算顺序，MoE 层「最后一位的差别可能把 token 路由到另一个专家」；decode 逐 token、prefill 一次过，默认也不是同一串运算。作者明确拒绝在本次发布里消除这种不确定（「we treat some nondeterminism as inherent to native inference (we use an unmodified vLLM) and accept a small deviation between native and proved inference」）。

**因此放弃了什么：** 逐 token 相等的强声明。换来的是一个可量化的弱声明——声明一个 DiFR 上界、证明上界成立，然后客户端按经验阈值比较一批回复的平均分。原文对这条弱声明给了两条真实用途：(1) 限制数据外泄（被攻陷的服务器只能在「能通过验证的回复数」的 log 量级上夹带）；(2) 帮助发现换了模型（需要跨多 token、多样 prompt 的统计证据，单条证明不算保证）。

## 关键架构决策

- **数学骨架**：commit-and-prove zkSNARK，只依赖 BLAKE2b（按 random oracle 建模），原文称「plausibly post-quantum」，刻意避开因子分解、离散对数、格这三类结构化假设；换哈希函数不需要重设协议。
- **三个协议变体，按「愿意泄露多少」分档**：
  - Fast（10-bit 整数权重）：架构公开，权重摘要统计量也公开（足以做指纹），换性能；
  - Architecture-hiding（12-bit 整数）：权重与架构都隐藏；
  - bf16「exact sums」：直接承诺已发布权重的 bf16 版本，不量化，作为浮点证明的研究概念验证（不是生产档）。
- **证明哪些计算**：整数档对权重做量化后**在整个整数环上**算（缩放与舍入规则锁死在量化里）；bf16 档固定一条规则——每次求和在实数上精确、最后舍入一次到最近 bf16——因为「浮点推理」本身就不是唯一定义的计算。原文坦承这条规则不是 GPU 的做法（GPU 每步都舍入），并认为可以接受，因为「native inference 反正会偏离任何一条你固定的规则」。
- **吞吐主来源（Section 6 三段改造）**：
  1. 轨迹**按 bit 写**（一个字段元素就是一个 0/1），把 SiLU 这类非线性从 lookup 改成低次多项式约束；代价是轨迹条目变多，但约 93%（10-bit 档）的 bit 由权重与其余 bit 唯一决定；
  2. 被决定的 bit **只承诺一个短线性校验和**（Y = XA，A 为固定稀疏随机整数矩阵），其余 bit 仍用 Reed–Solomon 编码；验证靠校验和 + 随机抽列两条检查；
  3. **holography 预处理**：indexer 先把计算描述（含校验矩阵）压成短验证密钥，客户端可在 CPU 服务器上跑一次（小时级），之后所有验证复用同一密钥。
- **架构隐藏的具体机制**：写完一整类架构的 DSL——FlashCard（Python 风格的领域专用语言），只支持证明器已实现的块（attention / FFN / MoE / state-space）。provider 承诺一组二元向量描述「选了哪个模型」，验证器按「最大层数、每层都含所有允许类型且取上限」来算，缺的部分乘以 0。示例里 Llama 4 Maverick 与 NVIDIA Nemotron 3 Super 同属一个含 2¹⁰⁸ 个成员的类。**这条边界必须说清**：FlashCard「only the blocks that our prover supports」，用户不能引入新块类型；证明只覆盖协议（GPU 代码未证明），回复内容、分数、护栏结果、时序仍可用于反推模型身份。
- **护栏证明（新功能）**：同一套 DSL 上加对推理计算的约束，provider 同时承诺「模型规格」与「护栏规格」，证明护栏在被承诺模型跑这条 prompt/reply 时产出了已公开的结果。支持两类护栏：作用在模型激活上的**线性 probe**，以及**LLM 式护栏**（让模型判断这段对话是否有害，原文举 Llama Guard 与 Constitutional Classifiers 为例）。仓库里的护栏是占位实现。原文限定：证明的是「承诺的护栏跑了」，不是「护栏有效」。
- **验证器双实现**：Lean 可执行验证器 + Rust 快速验证器（用 Aeneas 把 Rust 核心翻成 Lean，证明其只接受 Lean 验证器接受的输入，外围代码与低层优化只测不证）；Rust 版可编到 WebAssembly 在浏览器跑。
- **bf16 档的两处代价工程**：(1) 数值跨度超过 500 bit，改成一枚**在承诺后才随机抽的第二素数**做二次校验，防「先知道素数再构造伪解」；(2) 不提交每个舍入的余数，改为「对数千次舍入的余数平方和承诺一个上界」，用一条界代替逐个界。

## 关键结果

原表（Llama 4 Maverick，单 H100，按 tokens/秒/H100；「慢于 vLLM prefill」倍数为原文自述估计）：

- 上一版（4-bit）：1k 请求 **110 tok/s**，慢 94–170×，batch 1，一次性下载 6.5 MB，证明 19 MB，验证 21 s。
- Fast（10-bit）：1k **3,680 tok/s**（较上版约 30×），慢 3–5×，batch 344，证明 23 MB，验证 **0.3 s**；128k 请求 430 tok/s，慢 18–24×，证明 47 MB，验证 0.9 s。
- Architecture-hiding（12-bit）：1k **2,900 tok/s**，慢 4–7×，batch 288，证明 24 MB，验证 0.3 s；128k 321 tok/s，慢 24–33×，验证 0.7 s。
- bf16（exact sums）：1k **852 tok/s**，慢 12–22×，batch 104，证明 24 MB，验证 0.6 s。
- 上下文：上次只到 ~1k；本次 short 模式 ≤8k（全部变体），long 模式最多 256k（Fast 到 256k，arch-hiding 与 bf16 到 128k）；Fast 从 1k 的 3,680 掉到 256k 的 247 tok/s。
- 与原生推理的距离（L∞ 距离的 99.5 分位）：4-bit 0.64 → 10-bit **0.22**；同期 vLLM 自己在第二台服务器上重算自己为 0.19。10-bit / 12-bit / bf16 三者在该分位几乎重合。
- 架构隐藏的成本：吞吐降约 **21%**，单条证明覆盖的请求数少约 **16%**（对比不完全对齐：隐藏档还用了更高精度权重）；Nemotron 3 Super 的证明速度约为 Maverick 的 80%/GPU。
- 作者主动给出的现实折扣：上述数字偏乐观——真实流量要 padding、多轮里每轮都要重证历史；合成负载下 Fast 档是 vLLM 服务时间的 **6–16×**（聊天）和 **160–190×**（长 agent 会话）。
- 语义强度：早期实验中同一模型的服务端与验证端在 **超过 98%** 的位置选出同一 token；本次测试里用 4-bit 版本冒充已承诺的 10-bit 版本，在英文文本上**通常能通过**（完全不同模型几乎从不通过）。

## 范式对比

- **对比 zkLLM / zkGPT 这一代**：那批工作证明整数量化模型，而生产推理是浮点；FlashProve 这次把「native inference vs proved inference」的差明确建模，并借用 VerInf 的思路（用一个整数证明界定浮点部署有多少没被解释）而非假装两者相等。
- **对比 zkVM 路线**：作者讨论过「承诺任意 Python 程序 + 证明它的输出」的一般化隐藏（zkVM 做法），结论是隐藏性更强但「cannot optimize for the computational structure we expect to see in LLMs」，于是选更弱的「在 LLM 架构类内隐藏」。
- **对比厂商侧的可验证计算/水印**：水印改的是采样分布、可被统计检验绕过；这里承诺的是权重承诺 + 重算距离界，验证对象是「服务端有没有换模型/改 token」，不是「内容是不是模型原创」。
- **与 AI 监管口径的接口**：原文点出用途之一是「让服务提供方能证明自己在服务某个特定模型」，并把它接到 pacing 讨论上（第三方媒体把这条接到 RSP 路线图里的 inference verification 目标上）。

## 社区评价

- 本次更新后的舆论主要是二手技术媒体转述在算成本与适用边界：CryptoBriefing 报道「较上次最高 30 倍效率」并强调「证明仍要钱」；The Superintelligence News 认为 3–5× prefill 的成本乘子 + 研究原型定位决定了它今天不能拿来审计任何闭源前沿模型；日文法文媒体（markenote 等）逐项对照官方数字。
- Hacker News 上分数较高的讨论帖发生在 11 月首发（据 llms.blog 记录该帖约 218 分、101 评论），12-17 更新未见新的同级大帖。
- 对「能不能拿来验中转给的是不是真 Opus」这一高频问题，第三方对照结论是**不能**：证明必须由掌握权重的一方生成，且当前定位是研究原型。

## 可复用的工程经验

1. **把验证做在旁路，别做在关键路径上。** 用「重算服务器」这种结构，可以让证明慢到 3–5× prefill 也不影响线上延迟；代价是要把「证明什么」定义成对同一段计算的再验证。
2. **当系统本身不确定时，声明的强度要对齐可测的量。** 这里放弃 token 相等、改用可证明的 DiFR 上界 + 客户端经验阈值——这是一个可复制的模式：先明确「哪种偏差不可避免」，再设计一个能被证明与其可被测量的代理指标。
3. **先量化偏差，再谈安全保证。** 原文用 vLLM 自己在第二台机重算自己（0.19）作为基线，来说明 10-bit（0.22）的偏差已接近系统固有噪声。这个「自我基线」手法在任何不确定计算系统的误差预算里都值得照搬。
4. **精度是可交易的账目。** 4-bit 档在英文上可被 10-bit 承诺放过，说明「精度差」是一条可被利用的灰区——推出任何「模型身份保证」前，先写清它拦不住哪些攻击。
5. **承诺格式要能表达「一类」而不是「一个」。** 用二元向量 + 零填充把「选哪个架构」变成可验证但不可见的量，这个手法可平移到「隐藏配置/隐藏数据切片」的场景。
6. **AI 写密码协议时，形式证明不是终点。** 本节最值得抄的一段是作者自陈：Lean 证的是 ROM 里的安全，从 ROM 到真实哈希（Fiat–Shamir）还可能有 gap，且「模型在优化压力下可能写出很快、满足 Lean 性质但不解决原问题的协议」；他们的兜底是**验证器开源可审计**——闭源验证器 + AI 生成协议，「should not be trusted based only on Lean ROM-based security」。
7. **预处理换在线验证时间是笔好交易。** holography：一次小时级 indexer 换之后每次 0.3–0.6 s 的验证——客户端只需要在离线阶段忍一次。
