---
title: "Gemini Decision 2 — 把「生成」从「判断」里拆干净：一次前向出概率，输出 token 归零，延迟压到 120–170 ms"
date: 2026-12-15
source: "https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model"
---

# Gemini Decision 2：判断型模型从「能力演示」转成「可替换的判官层」

**发布日期：** 2026-12-15（作者 Felix Yu, Principal Scientist；Sarah McCarthy, Product Manager）
**来源：** https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model
**工程范式：** 沿用 Decision 1（11 月 11 日）的协议——**不生成 token，一个前向对一组固定问题返回校准概率**——这一版只做四件事：把 Decision Index 从 66 推到 **79**（官方口径"提升 13 分"）、把端到端延迟压到 **120–170 ms**、把输入扩到 **256K** 且支持 text/image/audio/video/PDF 原生多模态、把"共享输入**每请求只计费一次**、输出 token 0 元"钉死。判断层开始被当成基础设施换装，而不是一个待选模型。

## 设计哲学

**核心约束：生成式调用做"判断"是三重浪费。** 逐 token 解码产出自由文本，再让下游去解析成布尔/标签/置信度——每次判断都付输出 token 费、付 thinking token 费、付几十倍的延迟。

**做法：** `"a decision model takes your input ... along with fixed questions and directly returns probability scores for each option in one step"`。一次请求可挂**上百个**是/否、多选、量规题，共用同一份输入；输入按请求计一次费，**输出 token 0 元**，也无可变 thinking 计费。官方直接把它定位成"替代自建 classifier 和更慢的生成式检查"。

**放弃的东西：** 不做推理链、不出自然文本。要解释就退回生成模型；Decision 只管"打几分"。这套东西的价值上限由**误判成本**决定——所以官方通篇在强调校准概率与延迟，而不是"更聪明"。

## 关键架构决策

- **底座/参数规模**：未披露。官方只提"原生多模态"与 256K 上下文规格；本 wiki 前作（11-11）记录 Decision 1 同样未披露底座。第三方报道称 Decision 2 基于 Gemini 3 系列并在真实 agent 工作流数据上追加训练——**属第三方说法，官方博客未明确此点**。
- **输入协议**：`client.decisions.create(model="gemini-decision-2", input=[...], questions={...})`；题目类型三种——`noul`（是/否，返回概率）、`choice`（选项集，返回胜者+候选概率）、`score`（有序量规，返回分数与 confidence）。
- **多模态一次吃下**：文本、图像、音频、视频、PDF 同一请求；视频可指定 `resolution: low`。官方演示里"直接对客服录音分类路由，**不需要先跑 ASR**"。
- **批处理语义**：一份输入 + N 个并行问题。演示：**10 个并行是/否**问题扫视频，**2,330 次判断 / 9.7 秒**；**100 份 PDF 协议 <1 秒**判定 97 签 3 未签；4 个多模态场景（是/否 + 4 选项 + 量规）并行触发下游工具调用。
- **计费结构**：$0.10 / 1M 输入 token，输出 0；共享输入**每请求收一次**，与题量无关。AI Studio 有免费原型档。
- **生态接入**：OpenRouter、LangChain、Vercel、LiteLLM、Pydantic AI、Pipecat、LiveKit、OpenCode + 官方 SDK。

## 关键结果

- **Artificial Analysis Decision Index：79**，并列第一；官方表述为"比 Decision 1 提升 13 分"（对照本 wiki 11-11 存档 66 分口径一致）。
- **延迟**：端到端 API **120–170 ms**（官方）。
- **使用量**：Decisions API 上线一个月内，Google 内部 + 外部开发者累计打分 **超过 300 亿次**。
- **官方称的提升面**：多步推理、256K 长上下文评测、量规打分、多语言、原生多模态五块增幅最大。
- **逐项分数**：官方表格以图片呈现，博客正文未给数字。第三方（MLQ）根据该表转述：LongBench v2 **64.0%**、MMLU-Pro **82.8%**、Global-MMLU-Lite（非英语）**89.4%**、MMMU-Pro **70.9%**、Video-MME（无字幕）**84.0%**、RewardBench 2 **84.0%**、When2Call **91.8%**，另有 AA-Omniscience-Decision；同上转述称 Liquid d1.3-ultra 在 RewardBench 2（85.5%）与 When2Call（92.9%）略高。**这些数字本次未能直接核对原始表，按第三方转述记录，勿当官方原文引用。**
- **落地案例（官方）**：YouTube 推荐系统用 Decisions API 做内容质量信号；Google Shopping 检索团队把"超过 10 条质量偏好"的长指令压成一句 `"Is this offer good for buyers?"`。

## 范式对比

- **对比本 wiki Decision 1（11-11）**：协议没变，换的是三项工程指标（分数 66→79、延迟压到 120–170 ms、多模态与长上下文补全）。这说明 Google 把 decision 当**独立产线**在迭代，而不是生成模型的副产品。
- **对比通用推理模型路线**（同月 Gemini Titanium、GPT-6.3 Astra 等）：那些在加"更长的思考"，这一条在**砍掉思考**。两条线路的取舍点很清楚：可判定的重复判断用判别式；开放生成用推理式。真正的工程问题是**路由**——什么时候让 agent 用 Decision 打一发、什么时候升级到推理模型，官方把它列为第 4 个实用改进点（agentic routing / tool selection）。
- **对比自建分类器**：多模态 + 256K + 一次多题的代价是 $0.10/M 输入；自建 encoder 分类器的优势是零边际成本与可控，劣势是多模态与量规题型要重训。官方叙事就是"把 classifier 换成 API"。
- **对比 MiniMax / OpenAI 的中价位模型**：这条赛道的竞争单位不是能力指数而是 **ms / 每千次判断成本**，与"智能"榜单不可比。

## 社区评价

本次扫描未取到可核查的 HN / Reddit 技术讨论。第三方评论集中在两点：（a）**"$0 输出 + 输出无 thinking bill"** 是定价上的结构性差异，容易压掉一批自建判官；（b）Decision Index 与主流智能榜单不可换算，容易误读成"79 分很弱"。官方博客没有提供与生成模型的对照实验（如"同一批判断，Decision 2 vs 用大模型写 JSON"的成本/准确率对比），这是最缺的一块数据。

## 可复用的工程经验

1. **把"判断"从"生成"里拆出来，是成本结构改动，不只是模型改动。** 输出 token 费消失、thinking 计费消失、延迟掉到百毫秒级——这三条同时成立，才能替换现有 classifier 管线。
2. **共享输入只计费一次，是让"多题并行"变成默认姿势的前提。** 一份 256K 文档挂 100 个量规题，成本与挂 1 题相同；设计评测时应该按"每题边际成本≈0"来想。
3. **用 confidence 做拒绝/升级阈值。** 第三方描述其输出是"选择 + 置信度 + 简短理由（部分产品）"；官方示例把 `confidence` 单列，正确用法是低置信度自动落到更贵的推理模型，而不是硬信。
4. **分类前别先做 ASR。** 直接对音频/视频提问（官方客服路由例），省掉一个前置管线和一层错误传播；同理 PDF 判定不需要先 OCR 再问。
5. **迁移成本低到可以当"判官层"整体换装**：换模型只需改 `model` 字段 + 按迁移指南，这种接口稳定性本身就是可复用设计（同样的 `questions` 契约可以换 judge 模型做交叉验证）。
