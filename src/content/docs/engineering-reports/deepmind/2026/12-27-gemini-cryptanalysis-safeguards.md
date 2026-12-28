---
title: "Gemini 密码分析护栏 — 按「目标」而非「话题」下闸：三条禁止目标 + 一张白名单，政策与模型同一周落地"
date: 2026-12-27
source: "https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini"
---

# Dedicated cryptanalysis safeguards for Gemini

**发布日期：** 2026-12-27
**来源：** https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini
**工程范式：** 在**能力域**上开的闸门，不是通用安全训练——把「密码学」这个主题拆成**三条被禁止的目标**（破方案 / 削弱假设 / 缩小复杂度差距）加一张**保留白名单**（PQC 移植、安全评审、教科书写法、数学证明），政策条文先在 Prohibited Use Policy 里改，同周再在最新模型（当前 Carbon、Neon）上灰度滚。

## 设计哲学

**核心约束（原文命题）：** 密码分析从「数学上很慢」变成「被 AI 加速」，风险是**对广泛使用加密的实际降级**，而不是学术研究本身。原文把触发事件写得很具体：**12 月 2 日** NSA、CISA 与国家网络安全总监办公室（ONCD）联合发布告警，要求加速迁往抗量子加密；DeepMind 与另外七家 AI 实验室/互联网公司联署支持这次迁移。同时约束的另一半是**不能打断守方**——安全研究、PQC 移植、教学都必须还能用。

**做了什么选择：**
- **先改政策再改模型**：`we will be updating our Generative AI Prohibited Use Policy to make it even more explicit that using our models to reduce the security of widely used cryptography is prohibited`。护栏被表述为**这条政策更新的执行面**，不是一个孤立的安全功能。
- **禁的是三条「目标」，不是「话题」**：
  1. 破坏广泛使用的密码方案（`break widely used cryptographic schemes`）；
  2. 削弱密码学所依赖的**困难性假设**（`weaken hardness assumptions underlying cryptography`）；
  3. 缩小**复杂度类之间的差距**，且**以影响密码学的方式**（`reduce the gap between computational complexity classes in ways that impact cryptography`）。
  ——第 2、3 条是关键：它们把**基础理论工作**也纳入了按「是否影响密码学」判定的范围，而不是只拦「帮我破这个协议」。
- **白名单写在前面**：守方可继续用 Gemini 做 PQC 代码移植、用密码库加固软件、安全评审、为更强安全重写系统、防御性安全运营；学术上保留密码学与密码分析算法的**教材式学习**，以及生成与检查数学证明（原文举自家 **AlphaProof Code 形式化验证 Signal 协议**为例）；更广的数学与科学问答照旧。
- **接受误拒**：`we acknowledge that AI-based guardrails for dual-use operations such as cryptanalysis can occasionally result in unnecessary refusals`，只说持续改进，**没有给假阳率**。
- **配套而非孤立**：守方渠道继续走 **Fairwind Program**。

**放弃了什么：** 全模型覆盖（原文限定 `our latest Gemini models (presently Carbon and Neon)`，**没有点名 Titanium，也没说 Gemini 4 家族全系**）；不给量化指标（只承诺「影响有限数量的非常具体的请求」）；不给实现细节。

## 关键架构决策

- **闸门位置**：能力层/请求层，不是 12-21 那篇的**运行时动作监督**。同一个公司同一个月里做了两条不同类型的防线：一条管「agent 的动作」，一条管「模型的知识输出」。
- **判据的构造方式**：三条目标都带**结果条件**（影响密码学），所以判定需要理解意图，而不是匹配关键词——这也解释了为什么会有误拒。
- **政策—护栏—项目的三层**：政策（Prohibited Use Policy）+ 模型内护栏（Carbon、Neon 灰度）+ 守方项目（Fairwind）。对外口径也按这三层组织。
- **未披露**：护栏的实现机制（分类器 / 系统提示 / 训练时改写，三者之一或组合）、评估集与指标、假阳率与假阴率、覆盖模型清单的完整版本、是否向 API 与消费端同步生效。

## 关键结果

**没有给出任何量化结果。** 可核的只有时间线与范围：

- **12-02**：NSA + CISA + ONCD 告警，要求加速迁往抗量子加密（原文引用）。
- **同月**：DeepMind 自称与**另外七家** AI 实验室与互联网公司联署支持这次迁移（原文 `We joined seven other AI labs and internet companies`）。
- **12-27**：护栏在 **Gemini Carbon 与 Gemini Neon** 上开始灰度；政策更新同步宣布。
- 官方定性：`we expect the guardrails to affect a limited number of very specific requests`——**这是定性判断，不是数字**。

## 范式对比

- **对比 Anthropic 12-21 宪法 v2**：Anthropic 用**全域人格规范 + 少量硬约束**（写进训练目标），DeepMind 用**域级禁止目标**（按学科/任务切）。一个希望模型「总体上成为什么样的存在」，一个希望模型「在这件事上不开这个口」。
- **对比 DeepMind 自己 12-21 的神经符号安全监督 Agent**：那篇把决策放代码里、只对 1.43% 的调用升级给 LLM，管的是**动作**；这篇管的是**能力输出**。同周发布，正好是「运行时防线」与「能力层防线」的分工。
- **对比 DeepMind 12-16 Gemini Titanium / 12-18 AI research safeguards**：同一套「按域、按受众门控」的思路——Titanium 用 Fairwind Beacon 分级放行攻防能力，12-18 那条按研究领域阻断。**12 月这一个月，DeepMind 的三次动作都是「不改变模型总能力，只改变谁在哪个域里能用」。**
- **对比 OpenAI 12-05 与 Anthropic 联合声明的密码学处置**：那一路是「发现弱点 → 不发表 → 走漏洞流程 → 催 PQC 迁移」的信息处置；DeepMind 这里多做了一步——**在被发现之前先把生成能力关小**。同一个风险，一个管信息披露，一个管能力出口。
- **对比 Anthropic 12-18 的措施**：Anthropic 的选择是让模型**拒绝预训练研究类请求，并降级到旧模型**；DeepMind 的选择是**按目标定义禁止项**，并在同一模型内保留合法用途。前者用流量路由做兜底，后者用判据定义做兜底。

## 社区评价

- **一次公开的小样本自测**：X 用户 @BobikAii 用 16 条 prompt 做早期测试，被 TestingCatalog 等转述——**对无害 prompt 未见误拒，4 条进攻性密码分析 prompt 里只有 1 条被硬拦**。样本极小（16 条），不能当覆盖率，但这是目前唯一能看到的独立探测。
- **媒体关注点**：双用途边界会不会误伤守方；DeepMind 自己承认可能误拒，同时**没有公布假阳率**，这让守方无法估算成本。
- **未见 HN 主帖**（这条发布在技术社区没有明显热度）。
- 第三方对「护栏覆盖了哪些模型」逐条核对：博客只说「最新模型，目前 Carbon 与 Neon」，未指名 Titanium，也未声称覆盖全部 Gemini。

## 可复用的工程经验

1. **把领域禁止写成「目标」而不是「关键词」**。三条目标（破方案 / 削弱假设 / 缩小复杂度差距且影响密码学）可解释、可向用户复述；写成「别谈密码学」则既拦不住也说不清。
2. **上闸门前先把白名单写出来**。双用途领域唯一能减少误拒的做法，是明确「这些用途仍然可以用」：PQC 移植、安全库加固、安全评审、教科书写法、数学证明。**没写白名单的领域级拦截，一定会被守方骂。**
3. **政策与模型同一周落地**。只改政策不改模型等于没变；只改模型不改政策，用户看不到边界在哪。
4. **覆盖面要写清**（`presently Carbon and Neon`）。这句话既决定别人能不能验证，也暴露了它此刻的边界——**模糊表述会被第三方当成「全覆盖」。**
5. **承认误拒但必须给量**：只说 `can occasionally result in unnecessary refusals` 而不给家内评估集与误拒估计，是最容易补的一个缺口——**守方需要成本数字才敢依赖**。
6. **外部告警节奏决定上线节奏**。12-02 告警 → 12-27 上线，这类域级闸门多半是被外部事件推着走的；写合规/风险章节时把这条时间线记下来，比引用结论有用。
7. **同月多条防线要分开记账**：动作监督（12-21）、能力域闸门（12-27）、受众分级（12-16）是三种不同的工程手段，也是三种不同的可测性——前两条一个有 1.43% 送审率与攻击成功率数字，一个什么数字都没有。**混在一起讲会把证据强度一起抹平。**
