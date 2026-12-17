---
id: animation.article.animation-squash-stretch
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.article.animation-squash-stretch
translation_status: source
title: "挤压拉伸：球落地反弹的 3 个变形节点"
summary: "挤压拉伸不是乱压扁：球下落拉长、触地压扁、弹起再拉长，变形时保持体积不变，压扁高度约为原高 60%、宽度约 160%。"
slug: animation-squash-stretch
aliases: [animation-squash-stretch]
canonical_site: animation
canonical_path: /article/animation-squash-stretch/
status: published
difficulty: intermediate
stage: animate
format: animation
diagram: /images/diagrams/zh/cr-animation-squash-stretch-zh.svg
diagram_alt: "挤压拉伸：球落地反弹的 3 个变形节点 四步检查示意图"
diagram_caption: "看挤压拉伸：下落拉到 120% 高、触地 60% 高 160% 宽，面积保持约 96%–100%。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“挤压拉伸：球落地反弹的 3 个变形节点”，球弹跳 3 个变形点：下落拉长、触地压扁到 60% 高 160% 宽、弹起拉长，体积保持x×y不变。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="animation-squash-stretch-core">
  <img src="/images/diagrams/zh/cr-animation-squash-stretch-zh.svg" width="1280" height="720" alt="挤压拉伸：球落地反弹的 3 个变形节点 四步检查示意图">
  <figcaption>看挤压拉伸：下落拉到 120% 高、触地 60% 高 160% 宽，面积保持约 96%–100%。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-animation-squash-stretch-deep-check">
  <img src="/images/diagrams/zh/animation-animation-squash-stretch-check-zh.svg" width="1280" height="720" alt="挤压拉伸：球落地反弹的 3 个变形节点 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：定原尺寸；下落拉长。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：球弹跳 3 个变形点：下落拉长、触地压扁到 60% 高 160% 宽、弹起拉长，体积保持x×y不变。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 挤压拉伸：球落地反弹的 3 个变形节点相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 定原尺寸：画 1 个正圆球，记原高与宽为 100% × 100%，作为体积基准。
2. 下落拉长：球从高处下落的后半段纵向拉到约 120% 高、横向缩到约 83% 宽，保持 120 × 83 ≈ 100。
3. 触地压扁：接触地面 1–2 帧压到高 60%、宽 160%，压扁最低点贴地不留缝。
4. 弹起恢复：离地后 1–2 帧回到拉长姿态，再在最高点恢复正圆，播放整段检查节奏。
<a href="../../assets/templates/animation-squash-stretch-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：原球 100×100、触地压扁 60% 高、160% 宽、下落拉长 120% 高。复算：压扁面积 60 × 160 = 9600，约为原 10000 的 96%，接近体积不变；下落拉伸 120 × 83 ≈ 9960，约 99.6%；两者误差控制在 ±5% 内。复测：逐帧看球接触地面 1–2 帧是否贴地且没有穿过地面。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 挤压拉伸：球落地反弹的 3 个变形节点第1步：定原尺寸出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“定原尺寸”重做并留下 1 条可复算结果 |
| 挤压拉伸：球落地反弹的 3 个变形节点第2步：下落拉长出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“下落拉长”重做并留下 1 条可复算结果 |
| 挤压拉伸：球落地反弹的 3 个变形节点第3步：触地压扁出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“触地压扁”重做并留下 1 条可复算结果 |
| 挤压拉伸：球落地反弹的 3 个变形节点第4步：弹起恢复出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“弹起恢复”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：定原尺寸没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：下落拉长没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：触地压扁没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“挤压拉伸：球落地反弹的 3 个变形节点第1步：定原尺寸出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“定原尺寸”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：定原尺寸：画 1 个正圆球，记原高与宽为 100% × 100%，作为体积基准。”作为第一项，配合“定原尺寸：画 1 个正圆球，记原高与宽为 100% × 100%，作为体积基准。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：定原尺寸：画 1 个正圆球，记原高与宽为 100% × 100%，作为体积基准。
- [ ] 第2步完成：下落拉长：球从高处下落的后半段纵向拉到约 120% 高、横向缩到约 83% 宽，保持 120 × 83 ≈ 100。
- [ ] 第3步完成：触地压扁：接触地面 1–2 帧压到高 60%、宽 160%，压扁最低点贴地不留缝。
- [ ] 第4步完成：弹起恢复：离地后 1–2 帧回到拉长姿态，再在最高点恢复正圆，播放整段检查节奏。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../animation-lip-sync-vowels/">口型同步：8 个口型怎么覆盖 90% 对白</a> · <a href="../animation-loop-seam-fix/">循环动画接缝：让首尾 1 帧看不出来的 3 个修正</a>
<p>延伸阅读：<a href="https://animation.tvcn.org/article/2d-animation/">2D 动画基础</a> · <a href="https://animation.tvcn.org/article/animation-principles/">动画十二原则</a></p>
<figure class="article-photo" data-media-id="photo-animation-university-of-portsmouth-ccixr-2-motion-capture" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-university-of-portsmouth-ccixr-2-motion-capture-400.webp 640w, /assets/media/derived/photo-animation-university-of-portsmouth-ccixr-2-motion-capture-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-university-of-portsmouth-ccixr-2-motion-capture-800.webp" alt="挤压拉伸：球落地反弹的 3 个变形节点 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：挤压拉伸：球落地反弹的 3 个变形节点。 <span class="media-credit">摄影：Tim Sheerman-Chase · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
