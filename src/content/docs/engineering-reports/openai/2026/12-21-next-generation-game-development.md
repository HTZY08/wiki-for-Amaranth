---
title: "GPT-Ada 游戏开发 — 让模型先给工作室造窄工具：4 小时一个可碎裂资产，然后复制到 600 个物体"
date: 2026-12-21
source: "https://openai.com/index/next-generation-game-development"
---

# The next generation of game development

**发布日期：** 2026-12-21（与 Voyager / GPT-Ada 公告同日；12-23 OpenAI 又在 X 上推了同一批 demo）
**来源：** https://openai.com/index/next-generation-game-development
**工程范式：** 把模型放进**既有的引擎管线**（Unreal Engine 5.9 / Unity / Blender），先让它给美术和设计写**窄工具**（Character Studio、3D 地图编辑器），再用这些工具批量生产资产。产能指标不是「生成得多好看」，是「一次能试多少个原型」。

## 设计哲学

**核心约束：** `The time and cost of building a game often determine which ideas get explored and which features get developed.` 时间成本决定**哪一批想法能存在**。

**做了什么选择：**

- **把「试验次数」当产能**：第一周当 game jam 过，用 ChatGPT Images 2.6 出概念图；`With GPT-Ada in Codex, we could play early versions of both in a single afternoon`（两个候选想法一个下午都能玩到）。
- **走既有管线而不是另建资产格式**：CRITTERZ 在 Unreal 里重建电影里的岛，Bite Size Town 在 Unreal Engine 5.9 从零建。官方还给了 Unity CLI / Unreal / Blender 的可复现示例。
- **人保留控制权**：表情用 Codex 搭的 **Character Studio** 逐项调（眉毛、眼睑、嘴各自独立），模型造工具、美术按表情做变体。
- **质量用一个旋钮表达**：官方展示 3D 角色 / 动画 / 特效三类任务在**同 prompt 下随 GPT-Ada 的 reasoning effort 提升而变好**，并把 prompt 一起放出来让读者自己跑。

**放弃/边界：**

- 两个游戏都标注 **research preview**，`Performance may vary, and the game may not run on all devices`；CRITTERZ 构建约 1.8 GB。
- 入口仍是邀请制：想用就去 OpenAI Voyager 登记兴趣（Voyager 是 12-21 同时发布的项目，GPT-Ada 是其中第一个模型）。

## 关键架构决策

**1) 先造工具，再造资产**

- **Character Studio**（Codex 生成）：把「Skye 的表情」拆成眉毛/眼睑/嘴三个可独立调节的控件，方便美术在同一表情上试不同版本。
- **任务编辑器**（Codex 生成）：在 3D 地图上放角色、写对白、连出从一关到下一关的路径；模型把这些指令翻成可玩 mission——`an hour after giving it the map and accompanying details, we were playing through the quest`。

**2) 破坏类资产的建模深度：模型要推内部结构**

做木制物体碎裂时，`Each fragment needs to have the right shape, texture, and material properties, including on surfaces that are invisible until the object breaks apart`。木鸭被拆成 **16 个大块 + 37 个小碎片**，逐块生成 mesh 与贴图，把木纹跨几十个独立建模片对齐（一片结束处下一片接着），并考虑同一碎片两面反光不同。最后组装成 **Geometry Collection**（小碎片并进大块）交给 Unreal 的 **Chaos Physics**，并生成轻量碰撞形状、给鸭子做了咬合动画。

**3) 自查回路**

原文明确写了模型会 `inspected its work to correct inconsistencies`——生成后有一步自我检查并修正不一致，不是一次成型的管线。

**4) 世界侧与角色侧同一套流程**

岛屿：地形起伏、树根、蕨类、网格与贴图、草随角色经过弯曲的 shader、湖面反射；滑翔翼物理要考虑不同速度下的风与重力。角色：从片子的 clip 和 2D 概念图里**读出动作时序与手势细节**，再生成在片子里没出现过的情境（比如从池塘爬出来抖干身体）的动画。

**5) 中间表示**

原文引 Unity 的说法：`By representing 3D scenes as intermediate code, they make it easy to iterate on quality and consistency`——3D 场景当**中间代码**处理，是这套流程能反复迭代的前提。

## 关键结果

以下数字全部为 OpenAI 自述（原文口径），未附独立验证：

- **两周**内做出两个可玩原型（小团队 + 合作方）。
- 单个高细节资产：常规律 `might ordinarily take an artist a full week`，用 GPT-Ada 在 Codex 里 **4 小时**完成几何、贴图、nested geometry collection（Chaos Physics）与动画设定。
- 同一细节水平随后扩到 **约 600 个**不同物体，每个有自己的碎裂模式。
- 给完地图与细节后 **1 小时**可玩到一个任务。
- CRITTERZ 研究预览 **约 1.8 GB**；Bite Size Town 基于 **Unreal Engine 5.9**；概念图用 **ChatGPT Images 2.6**；动画示例给了 **12 小时 Persistent run** 产出的 GLB。
- 第三方核查：可见的独立评述（orca-router、explainx 等）指出这些数字均为**厂商自报、无独立审计**，能公开下载验证的只有 CRITTERZ 这个 research preview。

## 范式对比

- **vs Anthropic Claude 3D Builds（同日）**：Anthropic 把终点定在「可制造的零件」（零件表、装配步骤、STL/3MF/STEP、强度估计）；OpenAI 把终点定在「可进引擎的资产」（网格、材质、碰撞体、物理集合）。一个面向创客/消费端，一个面向工作室的 DCC 管线。
- **vs DeepMind（Genie 4 一系）**：DeepMind 在造可交互的世界模型；OpenAI 不造世界模型，而是在真实引擎里把世界「填满」。
- **vs ByteDance Seed3D 3.0**：Seed3D 把几何细节做成 effort 档位；这里同样把 **reasoning effort** 当质量旋钮，但落点在「一个资产 / 一段动画 / 一个特效」的粒度，并公开 prompt 让外部复现。
- **vs OpenAI 自家的 12-21 Voyager 公告**：那篇讲**访问方式**（邀请制、不进公开榜），这篇讲**生产流程**（工具 → 资产 → 关卡），两篇同一天，是一套组合叙事。

## 社区评价

- 原文里放了 **Epic Games COO Daniel Vogel** 与 **Unity SVP/CAIO Felix Thé** 的引语（`there are no more crazy ideas. There are only ideas we haven't tried yet`），性质上是**合作方/供应商表态**，不是独立评价。
- 本次未检索到可引用的 HN / Reddit 独立技术讨论；第三方的技术性文章集中在「哪些数字可验证」上——结论是可下载的只有 CRITTERZ 预览，其余为自报。

## 可复用的工程经验

1. **让模型写窄工具，别让它直接交成品**。Character Studio（眉毛/眼睑/嘴三个滑杆）和 3D 地图任务编辑器，本质是把「美术要在哪一层控制」编码进工具——人留在循环里，产线还提速。
2. **资产要产「可编辑的中间物」**：几何 + 材质 + 物理数据，而不是封死的网格或一张图。下游能改，才算产能。
3. **破坏类资产必须显式建模不可见表面**（内部结构、断面材质、木纹连续性、两面反光差异），否则物体一碎就露馅。
4. **先跑通一个 1 小时能玩的切片**，再谈 600 个物体的广度。广度是复制的产物，不是第一步。
5. **把质量旋钮标准化成 reasoning effort 并公开对照 prompt**，等于把「花多少算力」的选择权交给使用者。
6. **研究预览要标设备与性能不确定性**，并给出可下载构建（1.8 GB）作为唯一可外部验证的东西。
