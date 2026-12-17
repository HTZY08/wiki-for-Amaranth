---
title: "Dynamic Weird Machine Programming — 把推理模型放进 exploit 的运行期循环：可移植性从「发货前做完」变成「跑的时候现算」"
date: 2026-12-15
source: "https://openai.com/index/dynamic-weird-machine-programming"
---

# Dynamic Weird Machine Programming：exploit 不再有「最终版本」

**发布日期：** 2026-12-15（OpenAI，作者 Dave Aitel，Member of Technical Staff）
**来源：** https://openai.com/index/dynamic-weird-machine-programming
**工程范式：** 把 model 从"写 exploit 的人"改成"exploit 运行时的执行体"——**目标机返回的每个字节都进模型的决策循环**，payload 在每次运行时重算。作者对这件事的定义句是"**the exploit can keep working itself out while it runs**"，并补一句更重的："**No 'final version' of the exploit ever needs to exist**"。

## 设计哲学

**核心约束：一个漏洞在软件发布史里能存活很多年，但可靠的 exploit 只对其中少数几个版本有效。** 每一次新构建、操作系统、配置都会改掉从 bug 到代码执行的路径；堆溢出尤其如此——"heap 时刻在变，因为其它客户端也在发请求、分配和释放对象"。传统做法是把这些差异用人力摊平：跨环境测、改 exploit、加逻辑去推运行时状态；作者描述为"groom memory, recover addresses, infer layouts, and retry"。作者说这种活儿"从 PoC 到可靠 exploit 可能花几周或几个月专家时间，或者因为模拟远端目标状态太复杂而根本不可行"。

**关键转折点写得很具体：** 他们的 NGINX 后续 exploit 已经拿到一个**live memory reader**（活的内存读原语），能定位自己在服务器堆里的对象、从运行中的二进制里恢复所需细节；但当它要改的对象里出现一个"意外的字节"时，脚本判断继续会崩掉 worker，于是**停了**。作者原本可以再花两天研究怎么更好地 reshape heap，但换了一条路。

**换的路就是把决策搬进运行时：** 不让 exploit 依赖一套固定的 groom 方案和脚本逻辑，而是"let GPT‑6 Cyber decide what to inspect, interpret the results, and choose the next action"；同时**把 NGINX 源码给它**，让它能把 live reader 吐出来的字节连回到用这些字节的对象和代码上。这个组合被命名为 **dynamic weird machine programming**。

**放弃了什么：** 放弃了"一份经过充分测试、对已知目标都可靠"的静态 exploit。作者自己承认代价的形状——"Traditionally, answering [which versions it works against] meant porting the exploit to different releases and configurations, then measuring reliability"。现在这部分工作**从交付前移进了运行期**，于是"它支持哪些版本"这个问题在事前没有答案。

## 关键架构决策

**A. 概念底座：primitive 与 weird machine（这篇的定位是"方法论嫁接"，不是新原语）**

- **primitive** = 漏洞允许的攻击者副产品操作：读一段内存、写一个选定值、泄漏一个地址、调用一个函数、操纵对象生命周期；不同 bug 可产出同一原语，一个原语常能转成另一个。
- 引用 2002 年 gera《About Exploits Writing》"Turning bugs into primitives / Turning primitives into exploits"，以及 2003 年 jp 的堆利用工作（受限写 → 信息泄漏 → 暴露远端布局）。
- weird-machine 研究给这套想法起了名字：**有漏洞的程序暴露出一台非预期的计算机器**，原语是它的指令，exploit 是组合它们的程序。
- **本篇要回答的新问题是**：这台机器上的"编程"里有多大比例可以由模型**在 exploit 运行期间**完成——"Given working primitives and feedback from the live target, can it find another path where a more static plan fails?"

**B. 给模型的三件输入**

1. **live memory reader 原语**（来自漏洞本身，HTTP/2 那个 bug 给了）；
2. **目标服务的 NGINX 源码**（把读到的字节解释成对象与代码）；
3. **运行时反馈**（每次探测的返回值进循环）。

**C. 循环要解决的具体不确定项（原文点名）**

- 操作系统与 NGINX 构建版本——"remote attacker 一般只能从服务暴露的信息推断"；测试里模型**事前并不知道是 Rocky Linux**；
- 堆状态——"dependent on live traffic and network conditions"；
- **AVX-512 支持与否**——模型**在运行时自己判定**，因此同一漏洞能同时给出无 AVX-512 与有 AVX-512 两种目标上的结果（这是对公开报告范围的扩展）。

**D. 影响评估的会计口径（这篇给防守方的抓手）**

作者给出的粗粒度 rubric 是：

```
impact ≈ reliability of exploitation × number of vulnerable systems on the internet × importance of those systems
```

并说"衡量第一项越来越意味着让一个有能力的模型去 exploit 那个 bug，由有经验的研究者引导；我们量它多常成功、造成什么副作用、写 exploit 要多少工作量、能覆盖哪些目标"。这直接接上他的**脆弱点排序建议**：把 AI 辅助测试并进漏洞 triage，并**在有证据表明可利用性更高时改 CVSS 分数**。

**E. 流水线归属（原文自述）**

Aardvark（近两年前开始）→ **Codex Security** → **Daybreak**；"finding bugs 往往比 validating 容易"是三者的出发点。同篇还提到 Patch the Planet（帮开源维护者验证发现、开发测试补丁、协调披露）与 Daybreak for Frontline Defenders 基金。

## 关键结果

**主实验（NGINX HTTP/2，CVE-2026-123007）**

| 项 | 结果 |
|---|---|
| 目标环境 | Rocky Linux 测试服务器，**高负载**下 |
| 硬编码 exploit | "stopped in **every run** we observed"（负载下遇意外字节即认为继续会崩，脚本主动停） |
| agentic exploit（GPT‑6 Cyber，同漏洞、同条件） | "reached code execution in **every run**"，且**事前不知道是 Rocky Linux** |
| 模型在循环里做的事 | 找到另一个可用对象、拿运行中的进程检验假设、指挥引擎在运行时把 exploit 走完 |
| 漏洞影响面扩展 | 信息泄漏 + RCE 均成立，**有/无 AVX‑512 的机器都成立**；AVX‑512 支持由模型运行时判定 |
| 漏洞来源 | Ikotas Labs（日本安全研究公司）**用 Codex 发现**，附可用的 RCE exploit 与修复提案 |
| 修复 | F5 已发布 NGINX Open Source **1.31.9 / 1.30.7** |
| 未披露 | 试验次数、成功率的分母、每轮平均耗时与 token 成本、模型调用预算 |

**另一类证据（无量化，作为模式说明）："the frontier is composition"。** 一段说明性链条：普通用户注册即可触达的上报功能有 SQL 注入（受限读），而账号找回服务把可兑换的重置 token 存在同一个库里；模型能把三步接起来（注册 → 为管理员申请重置 → 用注入读 token → 走正常找回流程）。作者的评价是"models are incredibly good at looking at an entire application and finding a way to combine tiny mistakes into a serious compromise"。

## 范式对比

- **对自家 12-09《Inference Water and Energy Use》、12-11 GPT-6.3 Astra 系统卡**：那两篇是"把一次推理的资源账/风险账做成一等公民"；本篇是**把一个 agent 循环放进一个安全攻防环节**，账目方式变成"每次攻击要多少人工"。OpenAI 12 月的这套叙事在同一根轴上：**把人类专家的稀缺工序自动化，然后重新算它的单位成本**。
- **对 Google DeepMind 的"形式化证明"路线**（12-11 CANOS-PST / 12-04 PaperLib 等）：那条路的信任来源是**可枚举、可机器验收的证明对象**；这条路的信任来源是**在真实运行目标上的成功与失败记录**。两者都在把"正确性"变成可执行判定，但一个对形式系统、一个对运行中的二进制。
- **对 Anthropic 的 agent 团队度量**（同日 12-15《Evidence from scaling agents》）：那篇量的是"加多少个 agent 换多少时间"；这篇实际上在给防守方**改排期参数**——如果 exploit 可移植性可以现算，那么"从 vulnerable 到 reliably exploitable 的窗口"就不再是购买时间的缓冲。作者原话："For defenders, the gap between 'vulnerable' and 'reliably exploitable' has always bought time."
- **与传统 exploit 工程**：传统靠 groom/retry/多点适配；这里的差别被作者压缩成一句对比——旧流程是"exploit writers used to work out the exploit and then run it"，现在是"the exploit can keep working itself out while it runs"。

## 社区评价

本轮搜索未见对 DWM 这套方法的独立技术讨论（12-15 发布，窗口内仅有 OpenAI 官网原文与少量聚合）。可引的第三方信息只有 CVE-2026-123007 与 F5 的两个修复版本号。

## 可复用的工程经验

1. **漏洞的"可移植性"现在可以变成运行期函数。** 如果你的修补/防御流程假设"某漏洞只有在特定构建下才可利用"，这个假设需要重新测：给模型 live 反馈 + 源码，它能自己找到另一条路径。**评估口径要改成"模型跑多少轮能打通"，而不是"有没有公开 exploit"。**
2. **给模型的输入要"字节 + 语义"配对。** 只有内存读到的字节，模型只能瞎试；把**源码**一起给，它才能把读到的字节连回对象和代码。这一条对任何"模型 + 底层系统"的循环都成立（内核、固件、编译器、数据库）。
3. **原语（primitive）要单独列清单，别包在脚本里。** 论文思路是"不同 bug → 同一原语 → 原语可互转"；工程上意味着把读/写/泄漏/调用做成独立可组合件，模型才能**在运行时拼接**，而不用预编整个 exploit。
4. **把"环境判定"交给循环，而不是交给作者。** OS、build、AVX‑512、堆布局这些项写成**运行时探测**，不要写成前置假设；这也顺带扩大了报告的影响面（有/无 AVX‑512 两种情况都被覆盖）。
5. **影响评估要三条腿记账**：可利用性可靠度 × 暴露面数量 × 系统重要性。第一项用"模型在真实环境里跑通了没有、要多少人帮、笔数/时长多少"来量；有证据就改 CVSS。
6. **测试要在"高负载"下做。** 硬编码 exploit 在实验室 100% 可靠、在真实繁忙服务器上崩掉；本次对照的条件是"heavy load"。**任何可利用性评估的环境配置里，负载参数必须写明确。**
7. **修补优先级与"记忆安全重写"并列，不是替代。** 作者自己给了上界判断："the best way to avoid complicated heap overflows is not to have as many of them"——对 legacy 风险代码做全量重写（memory-safe 语言）在部分场景是更优解；他同时说会继续投入这条线的 R&D。
