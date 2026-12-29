---
id: formats.case.case-one-scene-night
site: formats
type: case
lang: zh
route_role: core
translation_key: formats.case.case-one-scene-night
translation_status: source
title: "教学复盘：同一场夜戏，实拍、AI 生成、混合三条路线怎么选"
summary: "4 个夜戏镜头用三种方式各做一遍：实拍 2 小时、本地 AI 试 18 次、混合只补背景；从光向一致、人物一致、声音、工时成本四个维度对比，给出按镜头分工的选择表。"
slug: case-one-scene-night
aliases: [case-one-scene-night]
canonical_site: formats
canonical_path: /article/case-one-scene-night/
status: published
diagram: /images/diagrams/zh/case-one-scene-night.svg
diagram_alt: 同一场夜戏三条路线对比图：实拍版、AI 版、混合版各自的做法与代价。
diagram_caption: 三条路线不是谁取代谁，而是按镜头分工：人物实拍、背景生成、连续性逐项核对。
difficulty: intermediate
stage: field-note
format: case-study
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1, CAC]
depth: deep
deep_minutes: 10
related: [main.path.path-local-ai-film, tools.template.tool-one-scene-night-lighting, tools.template.tool-ai-shot-continuity]
source_kind: sourced
content_type: case-study
formats: ["narrative-short"]
stages: ["initiation", "story", "script", "storyboard", "keyframes", "sound", "generation", "editing", "finish", "delivery"]
---
<!-- DEEP_DIVE_START -->
<p>任务：一场 4 个镜头的夜戏，分别用实拍、本地 AI 生成、混合三种方式做一遍，回答“夜戏到底该拍还是该生成”。读完你能拿到一张按镜头分工的选择表，以及夜戏布光与连续性核对方法。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="case-one-scene-night-core">
  <img src="/images/diagrams/zh/case-one-scene-night.svg" width="1280" height="720" alt="同一场夜戏三条路线对比：实拍版一盏实用灯加反光板、AI 版本地模型直出 4 镜、混合版实拍人物加 AI 背景。">
  <figcaption>三条路线不是谁取代谁，而是按镜头分工：人物实拍、背景生成、连续性逐项核对。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 夜戏不该整场交给 AI，也不该死守实拍。最稳的是混合：**人物近景与动作实拍，远景与街道背景本地生成**。实拍版光向真实但受场地与天气限制；纯 AI 版省场地，但人物脸部漂移、路灯方向每次都变；混合版把两者优点拼起来，工时约 5 小时。教学示范。

| 维度 | 实拍版 | 纯 AI 版 | 混合版（推荐） |
| --- | --- | --- | --- |
| 做法 | 一盏实用灯 + 反光板，现场拍 4 镜 | 本地模型直出 4 镜，试 18 次 | 人物实拍 3 镜 + AI 夜景远景与街道 1 镜 |
| 光向一致 | 真实自然 | 每次路灯方向不同，难统一 | 以实拍为准写提示词，可控制 |
| 人物一致 | 完全一致 | 脸部漂移明显 | 人物实拍，完全一致 |
| 工时与成本 | 2 小时，需借场地 | 3 小时，0 元 API，无需场地 | 约 5 小时，含合成与核对 |
| 声音 | 现场环境声可直接用 | 需另配环境声 | 现场环境声 + AI 镜头补同底噪 |

| 镜头 | 内容 | 选择 | 理由 |
| --- | --- | --- | --- |
| 1 | 主角站在巷口近景 | 实拍 | 正脸与表情必须真实 |
| 2 | 主角走向路灯的背影 | 实拍 | 动作与轴线需要可控 |
| 3 | 街道远景与楼群 | 本地 AI | 借不到高机位，AI 生成远景 |
| 4 | 橱窗反光空镜 | 本地 AI 或实拍二选一 | 时间够就实拍，不够用 AI 补 |

1. **先定基准。** 实拍主光用 3200K 暖光，白平衡设为 3200K，记下主光方向与照度。
2. **拍人物。** 先完成近景与背影 3 镜，留 30 秒空镜环境板给 AI 参考。
3. **写提示词。** 按“warm street lamp from frame right, teal shadows, 3200K, no faces”写，生成远景。
4. **合成核对。** 按连续性核对表逐项看光向、色温、透视、轴线与噪声，不一致就调色。
5. **声音收尾。** AI 镜头铺与实拍相同的环境底噪，对白与音乐按混音流程检查。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 纯 AI 版人物脸每镜都变 | 未锁定参考图与种子 | 只生成背影、手部或远景，人物交给实拍 |
| 路灯一会儿在左一会儿在右 | 提示词没写光向 | 提示词明确“路灯从画面右侧来”并固定种子 |
| 合成后人物像贴纸 | 人物边缘光与背景不匹配 | 拍人物时加一盏背景方向的反光，或给背景加轮廓光 |
| 夜景噪点太多 | 提感过头 | 限制感光度，补一盏小而柔的实用灯 |
| 环境声穿帮 | AI 镜头有额外声源 | 用实拍环境床统一铺底，删掉多余音效 |

- [ ] 人物镜头全部实拍，正脸与表情一致。
- [ ] AI 镜头只做远景、背影或空镜，不出现正脸。
- [ ] 光向、色温、透视、轴线、噪声五项逐镜通过。
- [ ] 环境底噪统一，对白清楚。
- [ ] 片尾标注 AI 生成镜头。

例如：同一场夜戏，纯实拍 2 小时；纯 AI 4 镜试 18 次、3 小时、0 元 API；混合路线 3 镜实拍加 1 镜 AI，含合成与核对约 5 小时。

## 边界

- 教学示范：工时、尝试次数为演示设定，不是现场实测。
- 夜戏安全第一：用电、梯子、道路拍摄按当地规定与场地许可执行，不为了镜头冒险。
- 布光参数模板见 /article/tool-one-scene-night-lighting/；连续性核对表见 /article/tool-ai-shot-continuity/。

同一场夜戏无论走实拍、AI 还是混合，后期最容易出问题的不是“够不够亮”，而是三条连续线：光向、色温和声音底噪。

| 连续线 | 实拍注意 | AI/混合注意 | 后期检查 |
| --- | --- | --- | --- |
| 光向 | 现场记下路灯、窗光、补光位置 | 提示词写明主光方向，背景与人物同侧受光 | 把镜头并排看，人物亮暗面不能跳 |
| 色温 | 固定白平衡或拍灰卡 | 不要每条生成自动换色调 | 用同一张参考镜头对齐肤色与街灯颜色 |
| 声音 | 单独录 30 秒环境声 | AI 镜头补同底噪与环境反射 | 镜头切换处底噪不能忽然变干净或变响 |

**混合版的隐藏成本：** 纯 AI 镜头省场地，但每条街景的光斑、路牌和背景行人可能不同，必须挑选同一组参考图并做连续性核对；实拍人物和 AI 背景合成时，边缘光、景深和颗粒要匹配，往往比生成本身更花时间。**取舍建议：** 夜戏近景与表演交给实拍，远景和无法搭景的街道交给 AI；如果预算只允许一种路线，优先选“实拍近景 + 现场环境声”，因为观众对人物真实感的容错率最低。**验收：** 关灯看一遍剪好的夜戏，注意是否有镜头突然变亮或变干净；如有，先处理连续性，再加音乐。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [2. Wan2.1 官方仓库（Apache 2.0）](https://github.com/Wan-Video/Wan2.1) — 官方公开页面
- [3. 国家网信办等，《人工智能生成合成内容标识办法》](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — 官方公开页面

<!-- SOURCES_END -->
