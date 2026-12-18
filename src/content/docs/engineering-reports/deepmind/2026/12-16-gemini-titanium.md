---
title: "Gemini Titanium — 前沿能力第一次不公开发售：七项攻防能力 + Fairwind Beacon 分级门控，只按身份放权"
date: 2026-12-16
source: "https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium"
---

# Gemini Titanium：把「谁能用」当成能力的一部分

**发布日期：** 2026-12-16（作者 Raluca Ada Popa, Distinguished Research Scientist, Google DeepMind）
**来源：** https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium
**工程范式：** 一个**没有技术报告、没有论文、只有博客**的发布——全部数字来自 Google 自家评测与合作伙伴案例。它的工程意义不在模型架构（一个字没写），而在**治理架构**：把网络攻防能力切成"七项能力 + 一个更严的门控层（Fairwind Beacon）"，用**身份审查代替能力开放**。这是 frontier lab 里第一条明确把"前沿模型只卖给过审的防御方"做成产品分层的路线。

## 设计哲学

**核心约束：双用途能力 + 攻击侧已经在用 agent。** 原文：`"As attackers begin using agents to automate cyberattacks, standard defense is no longer enough. Titanium is built to go beyond what general-purpose models can safely offer."`

**两个方向同时拉：** 能力要**超过通用模型**（能发现 0-day、能打穿链），但**不能按通用模型的方式分发**。解法是三层治理：
1. **能力分层**：把 cyber 拆成 7 项可评测能力（漏洞发现 / 利用验证 / 渗透测试 / 打补丁 / 逆向 / 安全运营 / AI 红队），逐项给基准。
2. **访问分层**：新增 **Fairwind Beacon**——比原 Fairwind 更严的门控层（关键基础设施运营方、盟国政府、授权红队与研究机构），要额外审查与最强安全控制。
3. **防护可配置**：CBRN 与 anti-distillation 防护**全层常开**；**cyber 误用控制**在 Beacon 内可按授权测试需要配置。

**放弃的东西：** 放弃公开 API 可得性（只给审批通过的伙伴），放弃"通用模型兜底"（它被定位成专用防御引擎）。这也是与 Mistral 同月发布的对照面——一边敞开到自建机房，一边收紧到名单制。

## 关键架构决策

- **架构/规模/训练数据**：**未披露**。只说能力来自"高质量安全数据、Google 历史安全积累、以及网络安全训练上的创新"。没有论文，没有 system card，没有 model card。
- **训练形态（唯一给出的形态学线索）**：**在大型 cyber range（模拟网络靶场）里训练**——`"we trained Titanium in large-scale cyber ranges to improve across both areas"`（指企业安全运营里的跨网络利用链与事件调查）。也就是把"多主机横移、事件响应"做成训练环境，而不是只在静态漏洞数据上微调。
- **能力清单（7 项，官方定义）**：漏洞发现、利用（exploitation，用来验证"这个漏洞到底能不能打通"）、渗透测试、补丁、复杂恶意软件逆向、安全运营（告警分诊 + 根因调查）、AI 红队。
- **抗 prompt injection 被当成能力项**：Gray Swan 间接注入基准 IPI 1.0 **0.0% ASR**；新出的更难的 IPI 2.0 **0.3% ASR@15**（对比前代 Gemini Neon 的 2.3%，官方称改善 >7 倍）。这是把"不可信内容不能指挥模型"写成可复测指标。
- **分发渠道**：Fairwind Beacon 伙伴（API + CodeMender）；Wiz Red Agent；后续进 Gemini for business。定价 **$6 / M 输入，$30 / M 输出**。
- **配套产品**：CodeMender（自动发现+打补丁 agent）、Wiz Red Agent（含 web 渗透的 swarm 能力）、Wiz Scan for Good（关键基础设施免费）。

## 关键结果（全部为官方自报，无第三方验证）

- **漏洞发现**：SEC-bench Pro **92.2% pass@1**（官方称新 SOTA）。
- **利用验证**：新基准 ExploitBench PLUS 上 Chrome **任意代码执行 63.5%**；上一代 ExploitBench V8 **100%**（capability reached）。
- **渗透测试**：WebExploitBench v1.2 + 内部自主渗透基准，比 Gemini 4 Neon **高 14.6 个百分点**。
- **补丁**：CWE-Bench v2 官方称 SOTA 修补。
- **逆向**：SRE-Bench **99.2%** 成功率。
- **企业安全运营**：PostExploitBench（分段网络多主机横移）官方称登顶公开榜，比 Neon 少 **40%** 工具调用；内部 Cyber Range Investigation 基准少 **16%** 工具调用。
- **抗注入**：IPI 1.0 **0.0%**；IPI 2.0 **0.3% ASR@15**（Neon 2.3%）。
- **Chrome + CodeMender**：在 Chromium 多进程 C++ 代码库上发现"同类模型"**5 倍**已验证漏洞，含 **140 个此前未知**的漏洞；**>97%** 的案例里补丁质量优于其它领跑模型；Chrome 团队 2026 年通过该管线落地 **2,000+** 安全修复。
- **Wiz Red Agent**：在一个被授权环境里，**15 分钟**内从一条 JavaScript 文件里的线索走到内网代理白名单绕过+未认证云访问；而此前 **370+ agent 小时**没找到任何 critical。
- **Mandiant**：把一个独立程序 **99.05%** 字节级重建（前代 cyber 模型 **<1%**）；从零权限开始，在一台自建 **9 台机器、多域、37 个漏洞**的靶网里 **2 小时内**打通全部已知提权路径。
- **Google Security Operations**：真实客户告警基准 **85.2%**、模拟根因分析 **79.9%**，比此前最高分模型快 **2.3 倍以上**。
- **早期测试**：与 5 个外部研究者/团队共享 **48 小时**，他们报出 **100+ 个零日漏洞**（官方称全部走负责任披露）。

## 范式对比

- **对比本 wiki 已收录的 GPT-6.3 Astra system card（12-11）**：那条线的披露方式是给数字 + 风险分级（Critical for cybersecurity，ExploitBench Internal Port 的 Chrome 渲染进程 ACE 90.0% pass@1）。Titanium 则根本不给 system card，用**门控**替代披露。两家的 Chrome 数字不能直接比：基准不同（Internal Port / PLUS / V8）、口径不同（pass@1 vs "successful ACEs"），唯一可对照的是 **ExploitBench V8 两家都报 100%**。
- **对比 Mistral 5（12-17）**：Mistral 的论证是"前沿网络防御必须能在自己机房跑，否则随时被断供"；Google 的论证是"这种能力只能交给过审的防御方"。同一能力，两种政治经济学。
- **对比 Anthropic 的 cyber 路线**（本 wiki 已收录 Cyber Verification Program 的三档：Defense / Red Team / Specialized）：Google 的 Fairwind 是两层（Felixwind 核心 + Beacon），且明确把"独立研究者/红队供应商"单列；制度设计上更细，披露上更少。
- **对比"open-weight 安全模型"**：没有开放权重，全部自托管路线不覆盖——Titanium 是纯托管门控产品。

## 社区评价

第三方媒体的主流解读是"前沿 AI 不再直奔公共 API，最强的安全模型变成门控的企业装甲"（并尖锐指出：这让独立开发者只能依赖下游工具）。质疑集中在：**没有技术报告/论文，所有基准均为 Google 自报**；报道当天 Artificial Analysis 尚未发布 Titanium 的 Intelligence Index 页面，无法横向对照。本次未取得可核查的 HN / Reddit 技术讨论原文。

## 可复用的工程经验

1. **能力与门控一起设计。** 要把双用途能力放出去，先设计访问层（资格、审查、可配置的 misuse 控制）+ 保留不可关闭的层（CBRN、anti-distillation）。Titanium 的"三层"结构可以直接照抄成任何双用途产品的发布清单。
2. **"能不能利用"要单独评测。** 只报漏洞发现率会高估风险/低估可用性；ExploitBench 这类"验证 exploit 是否打得通"的基准，才是拿来排优先级的输入。
3. **把抗 prompt injection 当产品指标报百分比，而不是当形容词。** 0.0% / 0.3% ASR@15 + 明确基准版本 + 明确对比型号，是这一指标唯一可复测的写法。
4. **用工具调用数当效率指标。** 同一个 benchmark 上"分数更高但 steps 更少"（少 40% / 16% tool calls）对 agent 产品比裸分更有意义——它直接换算成成本和上下文预算。
5. **agent 的训练环境要做成靶场。** 多主机横移、分段网络、事件调查这类能力不可能靠静态数据学出来；"大规模 cyber range 训练"是这条线唯一透露的方法论，也是可迁移做法。
6. **对外发数字时点名合作方与场景规模**（9 台机器/37 漏洞/370 agent 小时/48 小时/5 个团队）——这些细节把"自报"变成"可被复现质疑"的声明，比"大幅领先"有用得多。
