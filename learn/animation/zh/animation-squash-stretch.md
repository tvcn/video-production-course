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
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="animation-squash-stretch-core">
  <img src="/images/diagrams/zh/cr-animation-squash-stretch-zh.svg" width="1280" height="720" alt="挤压拉伸：球落地反弹的 3 个变形节点 四步检查示意图">
  <figcaption>看挤压拉伸：下落拉到 120% 高、触地 60% 高 160% 宽，面积保持约 96%–100%。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-animation-squash-stretch-deep-check">
  <img src="/images/diagrams/zh/animation-animation-squash-stretch-check-zh.svg" width="1280" height="720" alt="挤压拉伸：球落地反弹的 3 个变形节点 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：球弹跳 3 个变形点：下落拉长、触地压扁到 60% 高 160% 宽、弹起拉长，体积保持x×y不变。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 挤压拉伸：球落地反弹的 3 个变形节点相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 定原尺寸：画 1 个正圆球，记原高与宽为 100% × 100%，作为体积基准。
2. 下落拉长：球从高处下落的后半段纵向拉到约 120% 高、横向缩到约 83% 宽，保持 120 × 83 ≈ 100。
3. 触地压扁：接触地面 1–2 帧压到高 60%、宽 160%，压扁最低点贴地不留缝。
4. 弹起恢复：离地后 1–2 帧回到拉长姿态，再在最高点恢复正圆，播放整段检查节奏。
<a href="../../assets/templates/animation-squash-stretch-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：原球 100×100、触地压扁 60% 高、160% 宽、下落拉长 120% 高。复算：压扁面积 60 × 160 = 9600，约为原 10000 的 96%，接近体积不变；下落拉伸 120 × 83 ≈ 9960，约 99.6%；两者误差控制在 ±5% 内。复测：逐帧看球接触地面 1–2 帧是否贴地且没有穿过地面。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「定原尺寸」这一步没有达到记录要求 | 先停下核对「定原尺寸」的输入与记录，确认问题来源后再继续 | 重做「定原尺寸」并留下 1 条可复算结果 |
| 「下落拉长」这一步没有达到记录要求 | 先停下核对「下落拉长」的输入与记录，确认问题来源后再继续 | 重做「下落拉长」并留下 1 条可复算结果 |
| 「触地压扁」这一步没有达到记录要求 | 先停下核对「触地压扁」的输入与记录，确认问题来源后再继续 | 重做「触地压扁」并留下 1 条可复算结果 |
| 「弹起恢复」这一步没有达到记录要求 | 先停下核对「弹起恢复」的输入与记录，确认问题来源后再继续 | 重做「弹起恢复」并留下 1 条可复算结果 |

## 失败与修复
- 「定原尺寸」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「定原尺寸」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「下落拉长」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「下落拉长」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「触地压扁」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「触地压扁」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：定原尺寸：画 1 个正圆球，记原高与宽为 100% × 100%，作为体积基准。
- [ ] 第2步完成：下落拉长：球从高处下落的后半段纵向拉到约 120% 高、横向缩到约 83% 宽，保持 120 × 83 ≈ 100。
- [ ] 第3步完成：触地压扁：接触地面 1–2 帧压到高 60%、宽 160%，压扁最低点贴地不留缝。
- [ ] 第4步完成：弹起恢复：离地后 1–2 帧回到拉长姿态，再在最高点恢复正圆，播放整段检查节奏。

## 同站延伸
<a href="../animation-lip-sync-vowels/">口型同步：8 个口型怎么覆盖 90% 对白</a> · <a href="../animation-loop-seam-fix/">循环动画接缝：让首尾 1 帧看不出来的 3 个修正</a>
<figure class="article-photo" data-media-id="photo-animation-university-of-portsmouth-ccixr-2-motion-capture" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-university-of-portsmouth-ccixr-2-motion-capture-400.webp 640w, /assets/media/derived/photo-animation-university-of-portsmouth-ccixr-2-motion-capture-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-university-of-portsmouth-ccixr-2-motion-capture-800.webp" alt="挤压拉伸：球落地反弹的 3 个变形节点 相关场景与器材的图库示意照片" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：挤压拉伸：球落地反弹的 3 个变形节点。 <span class="media-credit">摄影：Tim Sheerman-Chase · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
