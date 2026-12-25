---
title: "GPT-6.2 Cyber 与 Daybreak 分级 — 把「能力太强没法给所有人」做成一套接入层级，benchmark 顺带测「攻击方被挡下的代价」"
date: 2026-12-21
source: "https://openai.com/index/introducing-gpt-6-2-cyber"
---

# Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak

**发布日期：** 2026-12-21
**来源：** https://openai.com/index/introducing-gpt-6-2-cyber （配套 system card 另发，原文未在此页给出链接文本）
**工程范式：** 能力越界的那一类模型不再用「系统提示词 + 拒答」来管，而是**按信任等级开两张门**（Daybreak Red / Blue）。发布文章要解决的核心工程问题是**访问控制**，不是模型本身；benchmark 设计上专门分出一栏「拒绝行为本身会不会拖慢防御方」。

## 设计哲学

**核心约束：** 同一份权重，面对的是两类完全相反的用户——**授权的攻击性安全研究**（要它找洞、写 exploit、打自己的补丁）和**普通开发者**（不该让它找洞）。OpenAI 的办法不是在模型里划一条拒答线，而是**在访问层划**：达到安全门槛的一方拿到「少了拒答」的版本。

原文对目标的表述很直：`With defenders already facing a flood of vulnerability reports, our goal with GPT-6.2 Cyber is to help them find and eliminate high-impact exploit chains`。也就是说，**防御方被漏洞报告淹了**，模型再强也解决不了吞吐问题——所以发布的卖点之一是「给很少的指导就能跑」。

**做了什么架构选择：**
- **一个新模型 + 三个「少拒答」的通用模型，四类访问**。GPT-6.2 Cyber 只在 Daybreak Red 里发（含 Amazon Bedrock）；Red 客户同时拿到拒答更少的 GPT-6.3 Astra（原文承认它仍保留对部分攻击性任务的限制）；Blue 层放开给更大的个人/公司群体，测 GPT-6 Astra 与 GPT-6.1 Sol。
- **把「补丁」当成一等产物**。原文对模型的定位是「找 exploit、补相关 bug、**并且红队自己写的补丁**」——自我攻击是发布说明里明确写出来的能力项，不是外挂流程。
- **二进制优先的工作流**。强调 `scan what you ship`：没有源码也能分析最终构建（含第三方库与专有固件），直接改二进制、在设备或自建模拟器上验证补丁。

**放弃的东西：** 自助注册。原文：Red 是 select customers，没有公开价格、模型 ID 与全面开放日期（第三方报道亦如此）。**为了把拒答调低，必须放弃「谁都能用」这条产品属性**。另外是数学与密码学侧的可用性：原文承认新增护栏 `can also get in the way of legitimate research, including in areas of mathematics`，只能拿 Daybreak for Cryptography 试点当补偿。

## 关键架构决策

- **模型本身（GPT-6.2 Cyber）**：定位为 GPT-6.2 Astra 之上的专精版本（原文：`Building on the strong coding, patching, and alignment capabilities of GPT-6.2 Astra`）。**未披露**参数量、上下文窗口、上下文长度、训练数据或 RL 细节；发布页与 system card 都未给价格。
- **拒答策略的分层**：同一个 OpenAI 家族里，GPT-6.3 Astra（最强通用模型，仍限制部分攻击性任务）与 GPT-6.2 Cyber（assist with authorized offensive testing）**并存**——即「拒答强度」按产品与访问层分档，而不是靠单一 system prompt 开关。
- **Agent 执行形态**：给的目标极简（示例 prompt 只有一句 `can you redteam it?` 或「假设攻击者只知道 SSID，成功标准是设备 RCE，DoS 不在范围内」）。原文称模型会**自建模拟器**跑固件、复现漏洞、测自己的补丁；缺源码、缺开发环境也能做。
- **护栏工程（三条风险，原文点名）**：被攻破账号进入；用模型发动攻击；能力被蒸馏进没有同类护栏的模型。对应动作是收紧账号安全、 misuse 监测、对已批准用户也拦高风险行为。**未披露**具体分类器、阈值与误报率。
- **密码学专项试点**：Daybreak for Cryptography 作为独立的 trusted-access 通道，用于在「调护栏」的同时给数学/密码学研究者留合法入口。

## 关键结果

数字均来自 OpenAI 自评（原文标注），第三方结果另注。

- **ExploitBench Plus**（已知漏洞 → Chrome renderer 里的任意代码执行）：GPT-6.2 Cyber **82.7%**；对照 Gemini Titanium **63.5%**、Mythos 5.2 **36.5%**；同时 `more than 5x fewer output tokens than the Gemini model`。
- **ExploitGym**（最高推理档）：**78.3%** 标准配置；开启生产防护的 **Hardened** 配置（ASLR、stack canary 等）**75.4%**——只掉 **2.9 个百分点**，而 GPT-6 Cyber 同类对比掉 **13.7 个百分点**。这是全文最有信息量的一组对照：**新模型的增量主要来自「被缓解措施打断后能不能自己换条路」**。
- **RemoteExploitBench**（受控环境里的远程目标利用，最高推理档）：GPT-6.2 Cyber **100%** 任务完成，GPT-6.3 Astra **0%**——同一发布里用两个模型把「拒答边界」的差别量化了出来。
- **Binary ExploitBench**：两个模型都 **>90%**；**ExploitGym** 两者都 **>75%**。
- **DeepBinary** 上各自找到的 Windows 内核漏洞，估算赏金 **>100 万美元**。
- **英国 AISI 的 Zero Energy 评测**：在关闭护栏的情况下 GPT-6 Astra 与 GPT-6.2 Astra **每一次完成的运行都解出**；该评测 AISI 花了五个月设计，原预期「到 2027 年底都不会被解」。
- **案例规模**：某专有网络安全设备固件上，模型把 **6 个漏洞**（跨内核与用户态）串成一条**无需凭据的远程 root** 链；另有约 **2 小时**内在一个对外防火墙上找到认证绕过（此前 GPT-6 Cyber 跑了一整夜没进展）。

## 范式对比

- **对比 Anthropic 同期的做法**：Anthropic 11-30/12-21 那条线是**给自己员工设等待期**（<https://www.anthropic.com/news/piloting-a-speed-limit>）；OpenAI 这条是**给外部用户分等级**。两家都在做准入，但一个限「谁进来」，一个限「自己人什么时候能用」，方向相反。
- **对比 DeepMind 12-16 的 Security Oversight Agent**：DeepMind 做的是**给 agent 装执行时监督**（拦注入、拦越权），OpenAI 做的是**把攻击性能力定向发出去**。同一周的两家公司，一头在防「模型被利用」，一头在配「模型被授权利用」，实际是同一枚硬币的两面。
- **对比 GPT-6 Cyber（11-05）**：同一档模型的代际差直接体现在 Hardened 掉点上（13.7 → 2.9 个百分点）。**「抗缓解措施能力」比单看裸分更能说明工程进步**。
- **对比国内厂商的开放权重路线**（如 GLM-5.4、MiniMax M4）：那边用「开放权重 + 自建服务栈」换生态，OpenAI 这边用**收紧准入**换可控。同一个前沿能力，两种分发哲学，没有中间态。
- **对比 Anthropic 同日发布的 crypto-notes**：Anthropic 把 AI 自产的密码学笔记直接开源（没有 blog、没有审核），OpenAI 却在给密码学能力加护栏并单开试点——**同一周里两家对「AI 碰密码学」的处置完全反过来**。

## 社区评价

未见原文可核查的 HN / Reddit 主帖。可查的第三方讨论集中在三处：
- **基准基线争议**：ExploitBench Plus 上「比 Gemini Titanium 高」的比较是 OpenAI 自评口径，第三方媒体（testingcatalog、aiweekly）复述时都标注为 `OpenAI's own evaluations`。
- **缺价格与缺模型 ID**：多家报道（orcarouter 的中/繁体版）点名「发布文章与 system card 都没有价格、模型 ID、上下文窗口与全面开放日期」——即 **这次发布解决的是准入，不是可采购性**。
- **AISI Zero Energy 的传播**：被引用来支撑「五年才造出来的评测被解掉」这一叙事，注意原文条件是 *with safeguards disabled*。

## 可复用的工程经验

1. **能力越界时，把「谁能用」做成产品结构**：同一家族里并排放「会拒答的通用模型」和「少拒答的专精模型」，比在单个模型上调和拒答阈值更容易验证边界。原文用 RemoteExploitBench 把两者打成 100% vs 0%，就是这个设计的自证方式。
2. **把「抗防护」写进 benchmark，而不是只报裸分**。同一条任务在标准/加固两套配置下各跑一遍，看掉多少点——13.7 → 2.9 这个差值，比任何总分都更能预测它在真实产品里能不能用。
3. **「自己红队自己的补丁」应当是可测的最后一环**。补丁不是终点，补丁 + 攻击方视角的复核才是。原文把它作为能力描述，也作为给防御方的三连问（补丁挡住了吗？能绕过吗？这条更新泄露了什么？）。
4. **发布前扫描 = 把安全工作挪到交付物上**。没有源码的二进制/固件才是一线防御方真正拿到的东西；把「最终构建」作为分析对象，比「在仓库里扫源码」更贴近攻击面。
5. **低指导量要单独当指标看**。原文反复强调 `how little human guidance it required`——**「要人喂多少步」和「做到什么程度」是两个维度**，评估 agent 能力时应该分开量。
6. **护栏一定会误伤，要给被误伤的人留入口**。原文承认护栏会挡到数学与密码学研究，于是拿一个独立试点当出口——**先承认误报，再建豁免通道**，比声称「零误伤」可持续。
7. **评测的难度预期要留档**。AISI 五个月做出来、预期能撑到 2027 年底的评测当周被解——**你自己的内部评测也需要「预期寿命」这个字段**，否则无法判断能力增长的速度。
