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
---
<!-- DEEP_DIVE_START -->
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
  <figcaption>开工前对照这三步现场核对：贴三个跟踪点；点被挡就切手动关键帧。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：优先选有纹理、对比高、形状不重复的位置：墙角、标签、螺丝、地面纹理

结论：跟踪点要贴在真实、有纹理、不被遮挡的位置；贴在纯色墙上一定漂。

<p><strong>点怎么选</strong></p>
<p>优先选有纹理、对比高、形状不重复的位置：墙角、标签、螺丝、地面纹理。不要贴在纯色墙、反光面、快速运动的手或会被头发遮住的耳朵上。</p><p>平面跟踪至少三个点，3D 跟踪至少六个点并分布在不同深度。点不是越多越好，能被遮挡后恢复的点才有用。</p>

<p><strong>解算顺序</strong></p>
<ol><li>先定原点和比例，再解算；不要一边解算一边改镜头畸变。</li><li>先解平移/旋转/缩放，再解透视；误差大就退回手动关键帧。</li><li>解算完看 reprojection：把测试网格贴回画面，边缘不能滑。</li></ol><p>有运动模糊的镜头，先做运动模糊补偿或手动 key；不要硬让跟踪器猜。</p>

<p><strong>解算记录</strong></p>
<p>记镜头、焦距、跟踪软件版本、解算误差、手动 key 帧数、遮挡段落。误差变大时先回看这些字段，不要直接重解整段。</p>

<p><strong>误差变大先查什么</strong></p>
<p>先查镜头畸变标定和焦距是否变了，再查点是否被遮挡；不要一上来重解整段。重解前保存原解算，失败可回退。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用；点被挡就切手动关键帧 | 本页只解决「跟踪：点要贴在实处」这一个问题；不替代 转场：不是遮住时间，是交代时间、版本管理：别用“final 真的 final”、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 |
| 现场条件 | 现场做法：贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「跟踪：点要贴在实处」这一个问题；不替代 转场：不是遮住时间，是交代时间、版本管理：别用“final 真的 final”、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

<p>贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用；点被挡就切手动关键帧。</p>

<p>把这件事拆成现场能检查的动作。</p><ol><li>贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用。</li><li>点被挡就切手动关键帧。</li><li>回放整段，检查有没有漂移或滑步。</li></ol>

## 完整例子

条件：跟踪点要贴在真实、有纹理、不被遮挡的位置；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用 | reprojection 误差在成片尺寸下不超过 1–2 像素 |
| 2 | 点被挡就切手动关键帧 | 整段回放，跟踪面没有缩放漂移、滑步或突然跳点。 |
| 3 | 回放整段，检查有没有漂移或滑步 | 遮挡段有手动关键帧，过渡没有硬切。 |

复算：贴 3 个跟踪点，一个有纹理的角、一个高对比标记、一个备用，整段回放误差不超过 2 像素，遮挡段补 3 个手动关键帧。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决「跟踪：点要贴在实处」这一个问题 | 贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用。 | 点被挡就切手动关键帧。 | reprojection 误差在成片尺寸下不超过 1–2 像素 |
| 本页只解决「跟踪：点要贴在实处」这一个问题 | 回放整段，检查有没有漂移或滑步。 | 纯色墙：没有纹理，跟踪器只能漂 | 整段回放，跟踪面没有缩放漂移、滑步或突然跳点。 |
| 跟踪点要贴在真实、有纹理、不被遮挡的位置； | 优先选有纹理、对比高、形状不重复的位置：墙角、标签、螺丝、地面纹理 | 第 3 条验收“回放整段 | 遮挡段有手动关键帧，过渡没有硬切。 |

## 失败与修复

<ol><li>纯色墙：没有纹理，跟踪器只能漂；加临时标记或手工 key。</li><li>反光/透明面：点在移动，解算会缩放；换到旁边的真实纹理。</li><li>卷帘快门：快速横摇时画面变形；先做去畸变或换镜头。</li><li>遮挡：点被挡后没有恢复；提前布备用点，遮挡段切手动。</li></ol>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“三个点中至少两个在整段里可见、有纹理”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“遮挡发生时已经切到手动关键帧，没有硬跳”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“回放整段，跟踪面没有滑移或缩放漂移”没人复核，交片时才发现。</li></ul>

## 可复用产出

<a href="../../assets/templates/tracking-record.zh.md" download>下载跟踪：点要贴在实处工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“本页只解决「跟踪：点要贴在实处」这一个问题”，优先动作是“贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用。”，验证时看“reprojection 误差在成片尺寸下不超过 1–2 像素”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<ul><li>reprojection 误差在成片尺寸下不超过 1–2 像素；放大到 200% 仍不滑。</li><li>整段回放，跟踪面没有缩放漂移、滑步或突然跳点。</li><li>遮挡段有手动关键帧，过渡没有硬切。</li><li>记录跟踪软件、版本、镜头、焦距、解算误差和手动 key 帧数。</li></ul>

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 三个点中至少两个在整段里可见、有纹理。</li><li><strong>2.</strong> 遮挡发生时已经切到手动关键帧，没有硬跳。</li><li><strong>3.</strong> 回放整段，跟踪面没有滑移或缩放漂移。</li></ul>

<ul><li>三个点中至少两个在整段里可见、有纹理。</li><li>遮挡发生时已经切到手动关键帧，没有硬跳。</li><li>回放整段，跟踪面没有滑移或缩放漂移。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“贴三个跟踪点：一个有纹理的角、一个高对比标记、一个备用”；记下一个时间码和一处差异，再决定是否保留。</p>



<figure class="article-photo" data-media-id="photo-post-meeting-of-the-mind-script-open" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-meeting-of-the-mind-script-open-400.webp 640w, /assets/media/derived/photo-post-meeting-of-the-mind-script-open-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-meeting-of-the-mind-script-open-800.webp" alt="跟踪：点要贴在实处 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：跟踪：点要贴在实处。 <span class="media-credit">摄影：Sgerbic · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-the-production-of-a-post-house-met-dp879409" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879409-400.webp 640w, /assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879409-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-the-production-of-a-post-house-met-dp879409-800.webp" alt="跟踪：点要贴在实处 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="991" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：跟踪：点要贴在实处。 <span class="media-credit">摄影：Thomas Rowlandson · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [镜头表：镜号、景别、动作、时长](https://story.tvcn.org/article/shot-sheet/)，下游读 [LED 虚拟拍摄：先对跟踪，再对光](https://shoot.tvcn.org/article/led-volume/)，横向读 [CG 合成：光、影、雾一起对](https://post.tvcn.org/article/cg-integration/)。

## 参考与延伸阅读

- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

