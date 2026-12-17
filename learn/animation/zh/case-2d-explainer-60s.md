---
id: animation.case.case-2d-explainer-60s
site: animation
type: case
lang: zh
route_role: core
translation_key: animation.case.case-2d-explainer-60s
translation_status: source
title: "案例拆解：60 秒 2D 科普动画的 8 图层拆解"
summary: "用 60 秒、4 段和最多 8 个图层完成 2D 科普动画：每 15 秒讲清 1 个动作，字幕与图形分层交付。"
slug: case-2d-explainer-60s
aliases: [case-2d-explainer-60s]
canonical_site: animation
canonical_path: /article/case-2d-explainer-60s/
status: published
difficulty: beginner
stage: animation
format: case-study
diagram: /images/diagrams/zh/cr-case-2d-explainer-60s-zh.svg
diagram_alt: "案例拆解：60 秒 2D 科普动画的 8 图层拆解 四步检查示意图"
diagram_caption: "看 4 个 15 秒段落和 8 层结构：每段只讲清一个动作，字幕单独成层。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>任务：2 人小组要在 4 天内做完一条 60 秒 2D 科普动画，按 4 段各 15 秒推进，全片图层不超过 8 个，并交付可改字的分层工程。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="case-2d-explainer-60s-core">
  <img src="/images/diagrams/zh/cr-case-2d-explainer-60s-zh.svg" width="1280" height="720" alt="案例拆解：60 秒 2D 科普动画的 8 图层拆解 四步检查示意图">
  <figcaption>看 4 个 15 秒段落和 8 层结构：每段只讲清一个动作，字幕单独成层。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：60 秒拆成 4 段各 15 秒，每段只解释 1 个动作；图层固定为背景、角色、道具、箭头、字幕、标题、数字、遮罩共 8 层，字幕独立可改。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 成片 60 秒、4 段、8 图层内 | 分镜表与图层面板 | 需要复杂三维空间的科普片 |
| 角色 2 个、字幕独立成层 | 分层工程检查 | 必须逐句口型同步的访谈动画 |

## 怎么做
1. 把 60 秒分成 4 段各 15 秒，每段写 1 个动作和 1 个数字，全片只保留 4 个关键词。
2. 在工程中建 8 个命名图层，角色做 2 个循环动作，每个动作不超过 24 帧。
3. 每段字幕控制在 45 字以内，放在画面下方安全区，导出前关闭字幕层再导 1 份无字版。
4. 按 24fps、1080p 导出母版，逐段检查图层数、字幕和安全区后交付分层工程。
<a href="../../assets/templates/case-2d-explainer-60s-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：60 秒、4 段、24fps、最多 8 图层。复算：4 段 × 15 秒 = 60 秒，4 段 × 24fps × 15 = 1440 帧；每段字幕 45 字，全片最多 180 字；导出母版与无字版共 2 个视频和 1 个工程。复测：逐段统计图层面板均为 8 层。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 60 秒 2D 科普动画某段出现 2 个新词 | 删掉一个词，把第二个词移到下一段 | 每段只保留 1 个动作和 1 个数字 |
| 字幕超过 45 字 | 删形容词，保留动作和数字 | 手机宽度下字幕不超过 2 行 |
| 角色循环动作跳帧 | 首尾帧未对齐 | 首尾帧位置差不超过 2 像素 |
| 无字版仍显示标题数字 | 只隐藏字幕层未关数字层 | 无字版只保留角色与道具 |

## 失败与修复
- 症状：箭头指向错误道具；原因：时间线关键帧错位 3 帧；修复：把箭头入点后移 3 帧并复核。
- 症状：字幕挡住角色手部；原因：放在画面下方安全区之外；修复：上移 40 像素后检查手机画面。
- 症状：导出体积超过 80 MB；原因：码率设为 16 Mbps；修复：按 8 Mbps 重新导出并检查文字清晰度。

<figure data-media-id="animation-case-2d-explainer-60s-deep-check">
  <img src="/images/diagrams/zh/animation-case-2d-explainer-60s-check-zh.svg" width="1280" height="720" alt="案例拆解：60 秒 2D 科普动画的 8 图层拆解 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“60 秒 2D 科普动画某段出现 2 个新词”，优先动作是“删掉一个词，把第二个词移到下一段”，验证时看“每段只保留 1 个动作和 1 个数字”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“全片 60 秒、4 段各 15 秒、共 1440 帧”作为第一项，配合“把 60 秒分成 4 段各 15 秒，每段写 1 个动作和 1 个数字，全片只保留 4 个关键词。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 全片 60 秒、4 段各 15 秒、共 1440 帧
- [ ] 图层固定 8 个且字幕独立成层
- [ ] 每段只讲 1 个动作、1 个数字
- [ ] 每段字幕不超过 45 字且不挡主体
- [ ] 母版、无字版和分层工程 3 件齐全
- [ ] 角色循环首尾帧误差不超过 2 像素

## 同站延伸
<a href="../case-loop-game-asset/">案例拆解：8 帧循环游戏道具的 24fps 交付</a> · <a href="../path-2d-short/">7 天 2D 短片学习路径</a>
<p>延伸阅读：<a href="https://animation.tvcn.org/article/2d-animation/">2D 动画基础</a> · <a href="https://animation.tvcn.org/article/animation-principles/">动画十二原则</a></p>
## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 成片 60 秒、4 段、8 图层内（确认方式：分镜表与图层面板） |
| 设备与环境 | 把 60 秒分成 4 段各 15 秒 |
| 观测结果 | 全片 60 秒、4 段各 15 秒、共 1440 帧 |
| 失效条件 | 症状：箭头指向错误道具；原因：时间线关键帧错位 3 帧；修复：把箭头入点后移 3 帧并复核。 |



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-5" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-5-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-5-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-5-800.webp" alt="案例拆解：60 秒 2D 科普动画的 8 图层拆解 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：案例拆解：60 秒 2D 科普动画的 8 图层拆解。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-damon-shelton-capturing-the-last-of-us-motion-ca" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-damon-shelton-capturing-the-last-of-us-motion-ca-400.webp 640w, /assets/media/derived/photo-animation-damon-shelton-capturing-the-last-of-us-motion-ca-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-damon-shelton-capturing-the-last-of-us-motion-ca-800.webp" alt="案例拆解：60 秒 2D 科普动画的 8 图层拆解 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：案例拆解：60 秒 2D 科普动画的 8 图层拆解。 <span class="media-credit">摄影：Official GDC · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
