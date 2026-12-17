---
id: animation.article.animation-keyframe-spacing
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.article.animation-keyframe-spacing
translation_status: source
title: "关键帧间距：3 种间距让同一个动作快慢不同"
summary: "二维动画动作快慢不靠加帧数，而靠关键帧间距：等距匀速、中间密两头疏做慢入慢出、中间疏两头密做加速，画 3 版同一动作对照就懂。"
slug: animation-keyframe-spacing
aliases: [animation-keyframe-spacing]
canonical_site: animation
canonical_path: /article/animation-keyframe-spacing/
status: published
difficulty: intermediate
stage: animate
format: animation
diagram: /images/diagrams/zh/cr-animation-keyframe-spacing-zh.svg
diagram_alt: "关键帧间距：3 种间距让同一个动作快慢不同 四步检查示意图"
diagram_caption: "看 3 种间距：等距匀速、中间密慢入慢出、中间疏加速，同一动作 8 张画 3 版。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“关键帧间距：3 种间距让同一个动作快慢不同”，关键帧间距 3 种：等距=匀速、中间密=慢入慢出、中间疏=加速；同一动作 3 版各画 8 张对照。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="animation-keyframe-spacing-core">
  <img src="/images/diagrams/zh/cr-animation-keyframe-spacing-zh.svg" width="1280" height="720" alt="关键帧间距：3 种间距让同一个动作快慢不同 四步检查示意图">
  <figcaption>看 3 种间距：等距匀速、中间密慢入慢出、中间疏加速，同一动作 8 张画 3 版。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-animation-keyframe-spacing-deep-check">
  <img src="/images/diagrams/zh/animation-animation-keyframe-spacing-check-zh.svg" width="1280" height="720" alt="关键帧间距：3 种间距让同一个动作快慢不同 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：定首尾；排等距版。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：关键帧间距 3 种：等距=匀速、中间密=慢入慢出、中间疏=加速；同一动作 3 版各画 8 张对照。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 关键帧间距：3 种间距让同一个动作快慢不同相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 定首尾：画好动作的起始帧与结束帧，标出总帧数，例如 8 张画面完成 1 次挥手。
2. 排等距版：在首尾之间按等间距放中间帧，得到匀速版本，作为对照基线。
3. 改慢入慢出：把中间帧向动作中段靠拢，首尾各留 2 张稀疏帧，让启动和收尾变慢。
4. 改加速版：把中间帧拉开成两头密中间疏，播放 3 版并排对比，记录速度感差异。
<a href="../../assets/templates/animation-keyframe-spacing-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：同一动作 8 张画面、首尾 2 张固定、中间 6 张。复算：等距版间距 1 张 1 份；慢入慢出版在首尾各留 2 张稀疏、中间 4 张靠近中段；加速版反过来中间 1 张大跨度加两端密集；3 版共 24 张画面。复测：请 1 位观众只看 3 版并排播放，能指出哪版加速、哪版慢入慢出就算通过。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 关键帧间距：3 种间距让同一个动作快慢不同第1步：定首尾出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“定首尾”重做并留下 1 条可复算结果 |
| 关键帧间距：3 种间距让同一个动作快慢不同第2步：排等距版出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“排等距版”重做并留下 1 条可复算结果 |
| 关键帧间距：3 种间距让同一个动作快慢不同第3步：改慢入慢出出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“改慢入慢出”重做并留下 1 条可复算结果 |
| 关键帧间距：3 种间距让同一个动作快慢不同第4步：改加速版出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“改加速版”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：定首尾没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：排等距版没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：改慢入慢出没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“关键帧间距：3 种间距让同一个动作快慢不同第1步：定首尾出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“定首尾”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：定首尾：画好动作的起始帧与结束帧，标出总帧数，例如 8 张画面完成 1 次挥手。”作为第一项，配合“定首尾：画好动作的起始帧与结束帧，标出总帧数，例如 8 张画面完成 1 次挥手。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：定首尾：画好动作的起始帧与结束帧，标出总帧数，例如 8 张画面完成 1 次挥手。
- [ ] 第2步完成：排等距版：在首尾之间按等间距放中间帧，得到匀速版本，作为对照基线。
- [ ] 第3步完成：改慢入慢出：把中间帧向动作中段靠拢，首尾各留 2 张稀疏帧，让启动和收尾变慢。
- [ ] 第4步完成：改加速版：把中间帧拉开成两头密中间疏，播放 3 版并排对比，记录速度感差异。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../animation-anticipation-3f/">预备动作：3 帧反方向让动作更有力</a> · <a href="../animation-walk-cycle-12/">走路循环 12 帧：4 个关键姿势怎么排</a>
<p>延伸阅读：<a href="https://animation.tvcn.org/article/2d-animation/">2D 动画基础</a> · <a href="https://animation.tvcn.org/article/animation-principles/">动画十二原则</a></p>
<figure class="article-photo" data-media-id="photo-animation-aktor-motion-capture" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-aktor-motion-capture-400.webp 640w, /assets/media/derived/photo-animation-aktor-motion-capture-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-aktor-motion-capture-800.webp" alt="关键帧间距：3 种间距让同一个动作快慢不同 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：关键帧间距：3 种间距让同一个动作快慢不同。 <span class="media-credit">摄影：Gabriela Cybulska · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
