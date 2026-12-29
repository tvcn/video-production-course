---
id: post.vfx.tracking
site: post
type: article
lang: zh
route_role: core
translation_key: post.vfx.tracking
translation_status: source
title: 跟踪：点要贴在实处
summary: 跟踪点要贴在真实、有纹理、不被遮挡的位置；贴在纯色墙上一定漂。
slug: tracking
aliases:
- tracking
canonical_site: post
canonical_path: /article/tracking/
status: published
diagram: /images/diagrams/zh/tracking.svg
diagram_alt: 跟踪：点要贴在实处的结构示意图。
diagram_caption: 看“贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用”和“点被挡就切手动关键帧”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.editing.transitions, post.editing.versioning, shoot.camera.composition]
source_kind: sourced
sources:
- S30
- S59
- S59
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>别把点贴在纯色墙或反光面；跟踪器没有信息可抓。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="tracking-core">
  <img src="/images/diagrams/zh/tracking.svg" alt="跟踪：点要贴在实处的结构示意图。">
  <figcaption>看“贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用”和“点被挡就切手动关键帧”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-tracking-deep-check">
  <img src="/images/diagrams/zh/post-tracking-check-zh.svg" width="1280" height="720" alt="跟踪：点要贴在实处 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>跟踪点要贴在真实、有纹理、不被遮挡的位置；贴在纯色墙上一定漂。</strong></p>

## 点怎么选

<p>优先选有纹理、对比高、形状不重复的位置：墙角、标签、螺丝、地面纹理。不要贴在纯色墙、反光面、快速运动的手或会被头发遮住的耳朵上。</p><p>平面跟踪至少三个点，3D 跟踪至少六个点并分布在不同深度。点不是越多越好，能被遮挡后恢复的点才有用。</p>

## 解算顺序

<ol><li>先定原点和比例，再解算；不要一边解算一边改镜头畸变。</li><li>先解平移/旋转/缩放，再解透视；误差大就退回手动关键帧。</li><li>解算完看 reprojection：把测试网格贴回画面，边缘不能滑。</li></ol><p>有运动模糊的镜头，先做运动模糊补偿或手动 key；不要硬让跟踪器猜。</p>

## 解算记录

<p>记镜头、焦距、跟踪软件版本、解算误差、手动 key 帧数、遮挡段落。误差变大时先回看这些字段，不要直接重解整段。</p>

## 误差变大先查什么

<p>先查镜头畸变标定和焦距是否变了，再查点是否被遮挡；不要一上来重解整段。重解前保存原解算，失败可回退。</p>

## 适用范围与边界

<p>本页的适用范围是「跟踪：点要贴在实处」。像转场：不是遮住时间，是交代时间、版本管理：别用“final 真的 final”、构图：先让观众知道看哪里这类问题各有专门页面，请先查那一页；本页不替它们下结论，也不在这里展开参数。</p>

## 操作步骤

<ol><li>贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用。</li><li>点被挡就切手动关键帧。</li><li>回放整段，检查有没有漂移或滑步。</li></ol>

## 完整例子

<p>教学假设：6 秒手持镜头加屏幕字幕。贴三个跟踪点：墙角纹理、高对比标签、备用点；点被遮挡时切手动关键帧；整段回放检查漂移或滑步，若字幕角漂移就换点或加平面约束。</p>

## 可复用产出

<a href="../../assets/templates/tracking-record.zh.md" download>下载跟踪：点要贴在实处工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | reprojection 误差在成片尺寸下不超过 1–2 像素；放大到 200% 仍不滑。 | 通过/不通过，记日期 |
| 检查 2 | 整段回放，跟踪面没有缩放漂移、滑步或突然跳点。 | 通过/不通过，记日期 |
| 检查 3 | 遮挡段有手动关键帧，过渡没有硬切。 | 通过/不通过，记日期 |
| 检查 4 | 记录跟踪软件、版本、镜头、焦距、解算误差和手动 key 帧数。 | 通过/不通过，记日期 |
| 检查 5 | 三个点中至少两个在整段里可见、有纹理。 | 通过/不通过，记日期 |
| 检查 6 | 遮挡发生时已经切到手动关键帧，没有硬跳。 | 通过/不通过，记日期 |
| 检查 7 | 回放整段，跟踪面没有滑移或缩放漂移。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
