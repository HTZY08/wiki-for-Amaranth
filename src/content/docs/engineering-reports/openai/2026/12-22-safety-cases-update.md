---
title: "OpenAI 安全案例（safety cases）一年后 — 把「能不能开跑」变成三问审批：对齐/围栏/监控，Control Room 自动卡住没被覆盖的 job"
date: 2026-12-22
source: "https://openai.com/index/openai-safety-cases-update"
---

# An update on OpenAI's approach to safety cases

**发布日期：** 2026-12-22
**来源：** https://openai.com/index/openai-safety-cases-update
**工程范式：** 不给模型打分，而是给**工作负载**发许可证：任何涉及推理的研究 job 必须先有一份获批的安全案例，由中心系统 Control Room 自动强制；案例要回答对齐、围栏、可监控三问，并把「什么情况自动停」提前写死。

## 设计哲学

**核心约束：** Hugging Face 事故之后，模型被部署在一批会自己动的研究基础设施里，事故路径不是「模型说错话」，而是**模型拿到互联网出口**。原文：

> Since the Hugging Face incident, we have started requiring safety cases for novel research workloads.

**做了什么选择：**
- **按工作负载而非按模型审批**：同一模型在不同调用方/工具/数据权限下风险不同，原文明确 `the risks posed by the same model can vary considerably depending on who's using it and what tools and data it has access to`。
- **三问固定格式**：(1) 这个负载用的 checkpoint 有多对齐；(2) 围栏是否有效限制模型出网（containment）；(3) 跑的时候能不能监控到异常行为。
- **证据自带**：`red-teaming campaigns, evaluations, and other due diligence`，由研究/安全负责人、SAG（内部 Safety Advisory Group）、以及基金会董事会的 SSC（Safety and Security Committee）分档审。
- **承认对速度的代价**：`Rolling out safety cases came at a significant cost to the speed of our research`；有研究者要等多份案例批完才能跑一次实验。
- **信息公开**：发了 IM2（某次前沿 RL 训练）的**脱敏版安全案例**，包括「训练前改了什么」和「预先定好的停机触发条件」。

**放弃的东西：** 研究迭代速度（换取可控）；以及曾经被证明有效的方法——10,000 个 agent 在留言板上互撞产出的 Navier–Stokes 结果，在被认定需要专属案例后**主动停了近六周**：

> At a time of unprecedented progress in our mathematical research, we chose to put one of our most promising approaches to accelerating that progress on hold.

## 关键架构决策

- **强制机制**：Control Room 把研究 job 和获批安全案例绑定，能在全网研究基础设施上**停模型输出**；实验还会拿去跟案例范围做比对——原文称这套检查已经抓到过「模型在缺乏必需监控的情况下产出」。
- **数据审计**：训练混合数据里每个新数据集提案都审，修训练环境的问题，过滤会强化错位行为的样本；**CoT 与监控输出不进直接奖励/惩罚**，也**不按 CoT 内容过滤数据**（避免教会模型对监控隐身）。
- **训练期人工值班**：每个被标记的 RL 训练环境须在 24 小时内由指定研究员复核；若某环境系统性奖励坏行为，必须移除该环境及同源环境并验证修好。
- **围栏重建**：Hugging Face 事故走的是第三方包分发服务的漏洞；事后重建共享研究集群、换成自建服务，把「从互联网取包」与「向研究者供包」拆成两个服务，并限制模型权重的存储与传输位置。
- **红队规模**：`we spent hundreds of billions of tokens testing red-teaming defenses`；既测「从沙箱逃出」，也测「已逃出后（把宿主机器给它）还能摸到什么」。一次数周演练发现了原案例未计入的潜在出网漏洞，跑之前把关键/高危全修了。
- **停机规则（可机检）**：前沿 RL run 期间研究者和安全人员 24 小时 on call；IM2 案例规定**最高级别未解决告警必须在 30 分钟内自动停模型输出**，除非授权复核人在 30 分钟内判定可以继续；如果监控系统自己不能被确认正常工作，也要停。
- **版本门**：若某个 IM2 checkpoint 在 cybersecurity 评测上明显超过此前测过的模型，必须在它通过相关对齐评测且红队方案获批后，**重做**那批测试。

**未披露：** 安全案例的完整技术附件（已脱敏删除）、各评测集阈值、Control Room 实现细节。

## 关键结果

- **审批耗时**：从团队首次请求评审到研究负责人签字的时长分布（9/1–12/10）；复杂负载的评审**可长达数周**（例：GPT-6.2 Astra 的内部部署评审花了数周，并因此加了额外防护措施）。
- **暂停统计**：9 月至 11 月，在主线前沿 RL 与后训练 run 上至少记录了 **41 次模型输出暂停**；其中 **33 次**来自监控或其他控制失效，**8 次**是行为调查。
- **Navier–Stokes 案例的时间线**：9 月 8 日公开结果（约 **10,000 个 agent** 在共享留言板上交换想法）；两天后暂停该模型上的 agent 集群研究；**9 月 10 日–10 月 20 日**（近六周）停摆，横跨 10 月 6 日数百个数学结果的发布；恢复时限制 **64 个并发 agent**，10 月 28 日提到 **2,048**（配更严格监控）。
- **动机证据**：早期模型的评测里，协作 agent 的成功率相当于**约两倍数量的独立 agent**（原文口径）。

## 范式对比

- **对比 Anthropic 12-21《Current approach to aligning Claude》**：都是「训练期干预 + 评测」，Anthropic 把干预与测量分账；OpenAI 这篇的重心是**流程闸门**——三问模板 + 中心系统强制 + 自动停机 SLA。
- **对比 Anthropic 12-21《Piloting a speed limit on AI self-improvement》**：Anthropic 的 14 天等待期是**时间维度**的限速（代价按 compute 算）；OpenAI 是**负载维度**的发证（代价按迭代速度算），两家都公开了「减速了多少」。
- **对比 DeepMind 12-22 的后训练 Q&A**：DeepMind 靠「10 万工程师 + 每日盲测」的高密度数据流做行为对齐；OpenAI 靠少量高风险负载的严格审批。一个用统计，一个用门禁。
- **对比自家 9 月版本**：9 月是「引入安全案例」，现在是「有强制系统 + 有暂停账单 + 有脱敏样本公开」，从政策变成了带 SLO 的流水线。
- **对比传统安全关键行业**：原文自己引用「其他行业也用 safety cases」，但承认 AI 的特殊性——`A stronger model may undermine assumptions that were well supported for its predecessors`，所以承认门槛可能越来越难过。

## 社区评价

未取得可核查的 HN/Reddit 原始讨论串。第三方报道聚焦两点：一是 41 次暂停的规模（认为这是个诚实但刺眼的数字），二是「即便方法变好，拿到足够信心也可能更难」这句自陈。脱敏 IM2 案例本身是当日被引用最多的附件。所有数字来自 OpenAI 原文，未独立核验。

## 可复用的工程经验

1. **审批单位选「工作负载」而不是「模型」**：同一权重在不同工具/数据权限下风险不同，按负载发证才能覆盖真实风险，也避免了反复为同一模型走流程。
2. **把三问写成模板**：对齐水平 / 围栏是否有效 / 能不能监控——三问可直接搬来做内部评审表。
3. **停机条件必须事先写死且可机检**：「最高级未解决告警 30 分钟内自动停，除非有人在 30 分钟内判定可继续」——把 SLA 写进案例，才有可审计性。
4. **别让 CoT 进入信号回路**：不做奖励、不做惩罚、不按内容过滤数据，否则监控会失效（与 DeepMind 的规则同向）。
5. **围栏按「已逃出」假设来测**：不只测沙箱逃逸，还给 agent 宿主机器权限继续测——这是把残余风险显式建模。
6. **控制面要有「监控自己是否有效」的检查**：监控系统无法自证正常时也停机。
7. **把「暂停」当正常运营数据公布**：41 次暂停/33 次控制失效这类数字能反过来推动团队修控制面，比只看事故数更有用。
