---
id: post.color.secondary-correction
site: post
type: article
lang: zh
route_role: core
translation_key: post.color.secondary-correction
translation_status: source
title: 二级校正：只改一块颜色
summary: 二级校正只改一个区域：脸、天空、衣服；改得越多，越容易假。
slug: secondary-correction
aliases:
- secondary-correction
canonical_site: post
canonical_path: /article/secondary-correction/
status: published
diagram: /images/diagrams/zh/secondary-correction.svg
diagram_alt: 二级校正：只改一块颜色的结构示意图。
diagram_caption: 看“只选一个区域：脸或天空”和“限定器羽化 10 到 20 像素，改动控制在 5% 以内，关掉看是否自然”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.sound.sound, post.editing.sound-bridge, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S24
---
<!-- DEEP_DIVE_START -->
<p>二级校正用蒙版、HSL 或限定器，只动一个范围：天空、肤色、衣服或背景。先做一级统一，再做二级；一级没统一，二级会把偏色锁死。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="secondary-correction-core">
  <img src="/images/diagrams/zh/secondary-correction.svg" alt="二级校正：只改一块颜色的结构示意图。">
  <figcaption>看“只选一个区域：脸或天空”和“限定器羽化 10 到 20 像素，改动控制在 5% 以内，关掉看是否自然”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-secondary-correction-deep-check">
  <img src="/images/diagrams/zh/post-secondary-correction-check-zh.svg" width="1280" height="720" alt="二级校正：只改一块颜色 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：只选一个区域；限定器羽化 10 到 20 像素。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：每个节点只做一个目的，命名清楚

结论：二级校正只改一个区域：脸、天空、衣服；改得越多，越容易假。

<p><strong>二级只改“选中的区域”</strong></p>
<p>每个节点只做一个目的，命名清楚；节点太多时，关掉全部再逐个开，找出真正起作用的那一个。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：只选一个区域：脸或天空；限定器羽化 10 到 20 像素，改动控制在 5% 以内，关掉看是否自然 | 二级不是“局部滤镜”。选区边缘要柔，运动镜头要跟踪；边缘硬、跟踪飘，观众第一眼就看到假 |
| 现场条件 | 现场做法：只选一个区域：脸或天空 | 别一次改五个区域；每个边缘都会留下痕迹 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>二级不是“局部滤镜”。选区边缘要柔，运动镜头要跟踪；边缘硬、跟踪飘，观众第一眼就看到假。</p>

## 怎么做

<p>只选一个区域：脸或天空；限定器羽化 10 到 20 像素，改动控制在 5% 以内，关掉看是否自然。</p>

<ol><li>只选一个区域：脸或天空。</li><li>限定器羽化 10 到 20 像素，改动控制在 5% 以内。</li><li>关掉节点看一遍，边缘不能有光晕或色块。</li></ol>

## 完整例子

条件：二级校正只改一个区域：脸、天空、衣服；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 只选一个区域：脸或天空 | 只动了一个区域，其他颜色没有被牵连。 |
| 2 | 限定器羽化 10 到 20 像素，改动控制在 5% 以内 | 边缘羽化自然，没有光晕、锯齿或色块。 |
| 3 | 关掉节点看一遍，边缘不能有光晕或色块 | 关掉节点时，观众看不出哪一块被单独修过。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、10、20、5、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 二级不是“局部滤镜”。选区边缘要柔，运动镜头要跟踪 | 只选一个区域：脸或天空。 | 限定器羽化 10 到 20 像素，改动控制在 5% 以内 | 只动了一个区域，其他颜色没有被牵连。 |
| 别一次改五个区域；每个边缘都会留下痕迹。 | 关掉节点看一遍，边缘不能有光晕或色块。 | 只做到“只动了一个区域 | 边缘羽化自然，没有光晕、锯齿或色块。 |
| 二级校正只改一个区域：脸、天空、衣服； | 每个节点只做一个目的，命名清楚 | 别一次改五个区域；每个边缘都会留下痕迹。 | 关掉节点时，观众看不出哪一块被单独修过。 |

## 失败与修复

<p>别一次改五个区域；每个边缘都会留下痕迹。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“只动了一个区域，其他颜色没有被牵连”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“边缘羽化自然，没有光晕、锯齿或色块”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别一次改五个区域；每个边缘都会留下痕迹。</li></ul>

## 可复用产出

<a href="../../assets/templates/secondary-correction-record.zh.md" download>下载二级校正：只改一块颜色工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“二级不是“局部滤镜”。选区边缘要柔，运动镜头要跟踪”，优先动作是“只选一个区域：脸或天空。”，验证时看“只动了一个区域，其他颜色没有被牵连。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“只选一个区域：脸或天空。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 只动了一个区域，其他颜色没有被牵连。</li><li><strong>2.</strong> 边缘羽化自然，没有光晕、锯齿或色块。</li><li><strong>3.</strong> 关掉节点时，观众看不出哪一块被单独修过。</li></ul>

<ul><li>只动了一个区域，其他颜色没有被牵连。</li><li>边缘羽化自然，没有光晕、锯齿或色块。</li><li>关掉节点时，观众看不出哪一块被单独修过。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“只选一个区域：脸或天空”；记下一个时间码和一处差异，再决定是否保留。</p>



<figure class="article-photo" data-media-id="photo-post-chronicles-from-the-siege-film-crew-at-algiers-film" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-chronicles-from-the-siege-film-crew-at-algiers-film-400.webp 640w, /assets/media/derived/photo-post-chronicles-from-the-siege-film-crew-at-algiers-film-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-chronicles-from-the-siege-film-crew-at-algiers-film-800.webp" alt="二级校正：只改一块颜色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二级校正：只改一块颜色。 <span class="media-credit">摄影：Dzkouslavia · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-film-editing-equipment-momi" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-film-editing-equipment-momi-400.webp 640w, /assets/media/derived/photo-post-film-editing-equipment-momi-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-film-editing-equipment-momi-800.webp" alt="二级校正：只改一块颜色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="852" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二级校正：只改一块颜色。 <span class="media-credit">摄影：Marcin Wichary from San Francisco, U.S.A. · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [特艺彩色：颜色变成卖点](https://context.tvcn.org/article/technicolor/)，下游读 [3D 灯光与材质：一次只改一个变量](https://animation.tvcn.org/article/deep-3d-light-material/)，横向读 [一级校正：曝光与白平衡](https://post.tvcn.org/article/primary-correction/)。

## 参考与延伸阅读

- [S24] [ACESCentral：ACES 色彩规范](https://acescentral.com/) — 2026-11-26 访问。用于核对「二级只改“选中的区域”」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

