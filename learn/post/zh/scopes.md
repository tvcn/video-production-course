---
id: post.color.scopes
site: post
type: article
lang: zh
route_role: core
translation_key: post.color.scopes
translation_status: source
title: 示波器：黑位、白位、肤色
summary: 示波器先看三件事：黑位有没有死、白位有没有爆、肤色线偏没偏。
slug: scopes
aliases:
- scopes
canonical_site: post
canonical_path: /article/scopes/
status: published
diagram: /images/diagrams/zh/scopes.svg
diagram_alt: 示波器：黑位、白位、肤色的结构示意图。
diagram_caption: 看“黑位不低于 0，白位不高于 100”和“肤色线落在矢量示波器的肤色区”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.accessibility.sdh, post.color.secondary-correction, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S24
---
<!-- DEEP_DIVE_START -->
<p>波形图看整体亮度和高光贴顶；矢量示波器看饱和度和色相；RGB parade 看三个通道是否对齐。三者一起用，才能判断“亮”和“偏色”是两件事。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="scopes-core">
  <img src="/images/diagrams/zh/scopes.svg" alt="示波器：黑位、白位、肤色的结构示意图。">
  <figcaption>看“黑位不低于 0，白位不高于 100”和“肤色线落在矢量示波器的肤色区”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-scopes-deep-check">
  <img src="/images/diagrams/zh/post-scopes-check-zh.svg" width="1280" height="720" alt="示波器：黑位、白位、肤色 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：黑位不低于 0；肤色线落在矢量示波器的肤色区。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：先看 parade 的黑白平衡

结论：示波器先看三件事：黑位有没有死、白位有没有爆、肤色线偏没偏。

<p><strong>波形看亮度，矢量看颜色， parade 看分离</strong></p>
<p>先看 parade 的黑白平衡，再看矢量肤色线，最后回波形确认高光；不要只看一个示波器就下结论。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：黑位不低于 0、白位不高于 100；肤色线落在矢量示波器的肤色区，偏红就降饱和或调白平衡 | 示波器不是创作裁判。风格化低对比、夜景和逆光都可能“不好看”；先定意图，再读示波器 |
| 现场条件 | 现场做法：黑位不低于 0，白位不高于 100 | 别用肉眼代替示波器；监看没校准，眼睛也会骗你 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>示波器不是创作裁判。风格化低对比、夜景和逆光都可能“不好看”；先定意图，再读示波器。</p>

## 怎么做

<p>黑位不低于 0、白位不高于 100；肤色线落在矢量示波器的肤色区，偏红就降饱和或调白平衡。</p>

<ol><li>黑位不低于 0，白位不高于 100。</li><li>肤色线落在矢量示波器的肤色区。</li><li>偏红就降饱和或调白平衡，不要凭眼睛猜。</li></ol>

## 完整例子

条件：示波器先看三件事：黑位有没有死

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 黑位不低于 0，白位不高于 100 | 黑位没有压到 0 以下，白位没有顶到 100 以上。 |
| 2 | 肤色线落在矢量示波器的肤色区 | 肤色线落在肤色区，没有明显偏红或偏绿。 |
| 3 | 偏红就降饱和或调白平衡，不要凭眼睛猜 | 调整前后各截一张示波器图，差别能对应到具体参数。 |

复算：黑位不低于 0、白位不高于 100，肤色线落在肤色区；调整前后各截 1 张示波器图，在 2 个参数上各做 1 次改动，差别能对应到具体参数。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 示波器不是创作裁判 | 黑位不低于 0，白位不高于 100。 | 肤色线落在矢量示波器的肤色区。 | 黑位没有压到 0 以下，白位没有顶到 100 以上。 |
| 别用肉眼代替示波器；监看没校准，眼睛也会骗你。 | 偏红就降饱和或调白平衡，不要凭眼睛猜。 | 只做到“黑位没有压到 0 以下 | 肤色线落在肤色区，没有明显偏红或偏绿。 |
| 示波器先看三件事：黑位有没有死 | 先看 parade 的黑白平衡 | 别用肉眼代替示波器；监看没校准，眼睛也会骗你。 | 调整前后各截一张示波器图，差别能对应到具体参数。 |

## 失败与修复

<p>别用肉眼代替示波器；监看没校准，眼睛也会骗你。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“黑位没有压到 0 以下，白位没有顶到 100 以上”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“肤色线落在肤色区，没有明显偏红或偏绿”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用肉眼代替示波器；监看没校准，眼睛也会骗你。</li></ul>

## 可复用产出

<a href="../../assets/templates/scopes-record.zh.md" download>下载示波器：黑位、白位、肤色工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“示波器不是创作裁判”，优先动作是“黑位不低于 0，白位不高于 100。”，验证时看“黑位没有压到 0 以下，白位没有顶到 100 以上。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“黑位不低于 0，白位不高于 100。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 黑位没有压到 0 以下，白位没有顶到 100 以上。</li><li><strong>2.</strong> 肤色线落在肤色区，没有明显偏红或偏绿。</li><li><strong>3.</strong> 调整前后各截一张示波器图，差别能对应到具体参数。</li></ul>

<ul><li>黑位没有压到 0 以下，白位没有顶到 100 以上。</li><li>肤色线落在肤色区，没有明显偏红或偏绿。</li><li>调整前后各截一张示波器图，差别能对应到具体参数。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“黑位不低于 0，白位不高于 100”；记下一个时间码和一处差异，再决定是否保留。</p>



<figure class="article-photo" data-media-id="photo-post-resolution-hire-production-equipment-rental-agency-q-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-resolution-hire-production-equipment-rental-agency-q-2-400.webp 640w, /assets/media/derived/photo-post-resolution-hire-production-equipment-rental-agency-q-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-resolution-hire-production-equipment-rental-agency-q-2-800.webp" alt="示波器：黑位、白位、肤色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：示波器：黑位、白位、肤色。 <span class="media-credit">摄影：Resolution hire · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-photo-of-a-venetian-mask-in-a-studio-photo-sessi" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-photo-of-a-venetian-mask-in-a-studio-photo-sessi-400.webp 640w, /assets/media/derived/photo-post-photo-of-a-venetian-mask-in-a-studio-photo-sessi-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-photo-of-a-venetian-mask-in-a-studio-photo-sessi-800.webp" alt="示波器：黑位、白位、肤色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：示波器：黑位、白位、肤色。 <span class="media-credit">摄影：Oncewerecolours · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [纪录片伦理：拍脆弱的人](https://context.tvcn.org/article/documentary-ethics/)，下游读 [现场安全：电线、高处、道路](https://shoot.tvcn.org/article/set-safety/)，横向读 [调色：先统一，再风格](https://post.tvcn.org/article/color/)。

## 参考与延伸阅读

- [S24] [ACESCentral：ACES 色彩规范](https://acescentral.com/) — 2026-11-26 访问。用于核对「波形看亮度，矢量看颜色， parade 看分离」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

