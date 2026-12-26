---
title: "Animating worlds — GPT-Ada 的动画预览：不做视频模型，用代码驱动专业 3D 工具，产出「每个元素都能单独改」的资产"
date: 2026-12-23
source: "https://openai.com/index/animating-worlds"
---

# Animating worlds

**发布日期：** 2026-12-23
**来源：** https://openai.com/index/animating-worlds
**工程范式：** 把「产出动画」的中间表示选成**代码 + 可编辑网格**（cloth 的 stiffness、镜头的 focal、IKAT 图案的 swatch 都是参数/函数），模型只做 coding + 工具调用，渲染交给下游；代价是放弃端到端一键出片的便利，换来在 production 里任何一层都能回头改。

## 设计哲学

**核心约束：** 艺术家要的是**在制作过程中反复改**，而不是一次成片。原文把这句放在发布页第一段：

> One of the things that excites us most about building more intelligent models is the possibility of helping more people make something beautiful. Advances in coding and tool use have made it possible for these models to build and animate entire worlds, while giving artists precise control over everything from the lighting of a scene to the timing of a character's smile.

**做了什么选择：**
- **不训练视频生成器，走工具链**：入口是 GPT‑Ada（OpenAI Voyager 计划里最早的一批模型之一），能力描述是 `a model that can write code and use professional 3D tools to create the characters, environments, and camera movements that make up an animated film`。
- **可编辑性写进产物结构**：`Because artists can edit each of these elements independently, they can revisit their creative decisions throughout production, experiment with different directions, and preserve the details of a scene they want to keep.`
- **页面上直接给 provenance**：每个元素旁边显示生成它的代码位置，例如披巾的布料用 `scarf/costume.py:27` 的 `draw()`（`map` → `normals` → `s.mesh(p, TRI, mat, end=q, normal=n, normal_end=m, uv=UV)`），镜头用 `shot.py:208` 的 `eye(t)`，染色图案用 `scarf/costume.py:9` 的 `ikat.swatch()`。示例指令是自然语言：`Carry a red scarf from a market stall to a mountain goat's horns.`
- **同一世界多用途**：`In game development, for example, we've used GPT‑Ada to turn the world of an animated film into a playable game` —— 中间表示选对了，下游产物就便宜。
- **声音跟随物理，而不是后配**：`The same ability to reason about what's happening in a scene extends to sound, helping match sound effects to the action on screen, down to the timing and physics of each movement.` 页面给了带 Audio timeline 的片段（The Manta Express），支持「先用提示试，再手工微调」。
- **材质是物理参数而不是像素**：同一个画面里出现对筑巢材料在四种模拟纤维上的可视化，`each with its own stiffness and air resistance`。

**放弃的东西：** 端到端的「一句话出片」。代价是流程变长（提示 → 代码 → 3D 工具 → 渲染），换来的是**帧间一致性来自几何而不是来自采样运气**，以及可回滚、可局部重生成。发布页自述的缺口也很直接：动画师从研究早期就参与，作用就是指出模型在哪里有用、在哪里不行。

## 关键架构决策

- **生成对象**：角色、环境、镜头运动三层分离（`the characters, environments, and camera movements`），各自可独立编辑。
- **生成方式**：代码模拟几何与运动（`Our models can use code to simulate these interactions`）；发布页展示的代码是 Python 风格（`numpy` 的 `np.array` 出现于 `refuge/rain.py` 的落点计算）。
- **镜头**：`eye(t)` 按时间返回机位，带 `focal = _zoom(t) / 36.` 这类显式参数；即镜头是一条曲线，不是一个样片。
- **布料/披挂**：`def draw(s, times):` 里以 `map(cloth, times)` 产出一对位置，再取 `normals`，`mesh(..., end=q, normal_end=m, uv=UV)` —— 时间参数化，能拿到每一时刻的网格。
- **材质**：`ikat.swatch()` 给颜色与纹样；页面另展示「四种纤维 + 各自 stiffness / air resistance」的材质扫描。
- **声音**：按动作的时间与物理对位，给出 audio timeline 供人工微调。
- **检视**：gallery 支持在 **render 与 mesh 之间对比**（`compare the render and mesh`）——即在中间表示上做可验证性检查，不用等成片。

**未披露：** GPT‑Ada 的参数量/训练方法/训练数据、单镜耗时、代码生成的成功率与人工返工率、模型对 3D 工具的接口（Blender 或其他）、release 时间表。发布页没有给任何 benchmark 数字，也没有说明哪些片段经人类逐帧修过。

## 关键结果

- 无量化 benchmark 披露。可核验的只有**样例集**：一支开场片 + 若干「animation studies」，每个 study 分别展示环境搭建、角色动画、构图/灯光/机位；示例包括 `The Manta Express`（含音频）与「把红披巾从集市摊位送到山羊角上」的布料。
- 同一批能力在 12-21 的《Next generation game development》里被用成可玩世界——两篇合起来看才是完整口径：**一个代码定义的 3D 世界，可以导出成片，也可以导出成游戏**。
- 获取方式限定：`Through OpenAI Voyager, we're giving select companies and research organizations earlier access`，并公开征集动画/电影方向的合作方。

## 范式对比

- **对比视频生成路线（Sora 系）**：视频模型直接产像素，改一个镜头要整段重抽；这条路线产几何与代码，改一层不动其他层。差别不在画质，在**重入能力**。
- **对比自家 12-21《Next generation game development》**：同模型、同范式（造窄工具 → 复制到多个物体：4 小时做一个可碎裂资产，再铺到 600 个物体），换的是 authoring surface——**电影面** vs **游戏面**。同一 3D 世界两处复用，说明中间表示是这套路线的真正产品。
- **对比 DeepMind 12-08《Nano Banana 3 分层编辑》**：把「可编辑」做成**图层**（2D），OpenAI 这里是**元素级**（角色/环境/镜头/材质，3D）。两者在同一个问题上取到同一个答案：可控性来自结构化中间表示。
- **对比 3D 生成模型（mesh 生成类）**：那条路线训一个 3D 生成器，输出网格；OpenAI 不训生成器，让通用 coding agent 驱动专业 3D 工具——跟它 12-18《Etched kernel 优化》同一逻辑：把「用专业工具」当模型能力，而不是把专门模型当能力。
- **对比传统 3D 工作流**：动画师的产出物（工程文件 + 网格）被当成**一等公民**，模型只是把产出物的增量写法变成了自然语言提示；这是它宣称「preserve the details of a scene they want to keep」的前提。

## 社区评价

HN 上几乎无讨论：12-23 17:12 UTC 的帖子 5 分、0 评论。第三方也少见独立分析。可参考的是与 12-21《Next generation game development》的对比评价——那一篇的社区关注点是「模型学会了造工具再复用」，这一篇没有新增争议点。所有数字均无，发布页本身不含任何量化指标，检索未发现独立复现。

## 可复用的工程经验

1. **把中间表示从像素换成代码**：代码可 diff、可回滚、可局部重生成——这是「production 里改得动」的充分条件，也是帧间一致性的来源。
2. **让 provenance 变成产品功能**：页面上直接标 `scarf/costume.py:27`，等于把「这个元素从哪一行来」当成交互对象；调试与返工的成本就落在定位那一行上，而不是重抽一遍。
3. **参数化物理，不参数化外观**：stiffness / air resistance / focal 这类物理量写成参数，模型的想象就落在参数空间；否则每次改外观都要重渲染重采样。
4. **一个世界支持多个下游**：动画片和游戏共用同一 3D 世界——判断中间表示选得好不好，一个可操作的标准是「能不能低成本导出第二个产品形态」。
5. **让声音挂到动作时间轴上**：音效的时间与物理对齐，而不是后期贴配乐；页面给出 Audio timeline 供人工微调，等于把「可调」留成 UI。
6. **保留「渲染 vs 网格」对比**：给人一个中间表示的检视面，比再多出几段成片更能换回信任。
7. **缺少量化时别编**：这一篇没给 benchmark，周报里只记「样例集 + 未披露项」，不拿画质形容词当结论。
