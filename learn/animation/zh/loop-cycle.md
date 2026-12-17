---
id: animation.2d.loop-cycle
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.2d.loop-cycle
translation_status: source
title: 循环动作：首尾怎么接
summary: 循环动作首尾帧必须对得上，否则每转一圈就抖一下。
slug: loop-cycle
aliases:
- loop-cycle
canonical_site: animation
canonical_path: /article/loop-cycle/
status: published
diagram: /images/diagrams/zh/loop-cycle.svg
diagram_alt: 循环动作：首尾怎么接的结构示意图。
diagram_caption: 看“首尾各画同一帧”和“中间 8 到 12 帧”两处，核对本页“循环动作首尾帧必须对得上，否则每转一圈就抖一下”是否在同一次回放里成立；只说有变化不算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.materials, animation.motion-graphics.mg-infographic, formats.documentary.documentary-template]
sources:
- S63
- S62
- S59
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>走路、跑步、呼吸的循环，第一帧和最后一帧必须能无缝接上。先做关键姿势，再补中间帧；接点处多留一帧重叠，循环才不跳。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="loop-cycle-core">
  <img src="/images/diagrams/zh/loop-cycle.svg" alt="循环动作：首尾怎么接的结构示意图。">
  <figcaption>看“首尾各画同一帧”和“中间 8 到 12 帧”两处，核对本页“循环动作首尾帧必须对得上，否则每转一圈就抖一下”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-loop-cycle-deep-check">
  <img src="/images/diagrams/zh/animation-loop-cycle-check-zh.svg" width="1280" height="720" alt="循环动作：首尾怎么接 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：首尾各画同一帧；中间 8 到 12 帧。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：循环不是完全重复

结论：循环动作首尾帧必须对得上，否则每转一圈就抖一下。

<p><strong>循环先保“接点”，再保“变化”</strong></p>
<p>循环不是完全重复。每循环一次加一个小变化：手抬高一点、脚步慢一点；完全一样，观众三秒就看腻。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：首尾各画同一帧，中间 8 到 12 帧；循环播放，看最后一帧到第一帧有没有跳 | 循环长度由动作决定，不由音乐决定。步子没走完就硬切，脚会滑；先让动作完整，再对节拍 |
| 现场条件 | 现场做法：首尾各画同一帧 | 别让首尾差一帧；循环一多，抖动会越来越明显 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>循环长度由动作决定，不由音乐决定。步子没走完就硬切，脚会滑；先让动作完整，再对节拍。</p>

## 怎么做

<p>首尾各画同一帧，中间 8 到 12 帧；循环播放，看最后一帧到第一帧有没有跳。</p>

<ol><li>首尾各画同一帧。</li><li>中间 8 到 12 帧。</li><li>循环播放，看最后一帧到第一帧有没有跳。</li></ol>

## 完整例子

条件：循环动作首尾帧必须对得上

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 首尾各画同一帧 | 首帧和尾帧是同一姿势，位置和形状一致。 |
| 2 | 中间 8 到 12 帧 | 中间 8 到 12 帧，节奏均匀。 |
| 3 | 循环播放，看最后一帧到第一帧有没有跳 | 循环播放十圈，接缝处没有跳一下或黏一下。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、8、12、8、12 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 循环长度由动作决定，不由音乐决定 | 首尾各画同一帧。 | 中间 8 到 12 帧。 | 首帧和尾帧是同一姿势，位置和形状一致。 |
| 别让首尾差一帧；循环一多，抖动会越来越明显。 | 循环播放，看最后一帧到第一帧有没有跳。 | 只做到“首帧和尾帧是同一姿势 | 中间 8 到 12 帧，节奏均匀。 |
| 循环动作首尾帧必须对得上 | 循环不是完全重复 | 别让首尾差一帧；循环一多，抖动会越来越明显。 | 循环播放十圈，接缝处没有跳一下或黏一下。 |

## 失败与修复

<p>别让首尾差一帧；循环一多，抖动会越来越明显。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“首帧和尾帧是同一姿势，位置和形状一致”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“中间 8 到 12 帧，节奏均匀”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别让首尾差一帧；循环一多，抖动会越来越明显。</li></ul>

## 可复用产出

<a href="../../assets/templates/loop-cycle-record.zh.md" download>下载循环动作：首尾怎么接工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“循环长度由动作决定，不由音乐决定”，优先动作是“首尾各画同一帧。”，验证时看“首帧和尾帧是同一姿势，位置和形状一致。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“首尾各画同一帧。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 首帧和尾帧是同一姿势，位置和形状一致。</li><li><strong>2.</strong> 中间 8 到 12 帧，节奏均匀。</li><li><strong>3.</strong> 循环播放十圈，接缝处没有跳一下或黏一下。</li></ul>

<ul><li>首帧和尾帧是同一姿势，位置和形状一致。</li><li>中间 8 到 12 帧，节奏均匀。</li><li>循环播放十圈，接缝处没有跳一下或黏一下。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：一个 1 秒行走循环。动作：把首尾帧对齐，再在第 2 圈加一点手部变化。通过信号：连播 3 圈接缝不抖，第 2 圈有可辨识的小差异。失败现象：首尾帧对不上，每转一圈抖一下；完全重复又三秒看腻。下一步：先对齐首尾帧，再加小变化。</p>



<figure class="article-photo" data-media-id="photo-animation-kmos-tv-studio-sedalia-missouri" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-kmos-tv-studio-sedalia-missouri-400.webp 640w, /assets/media/derived/photo-animation-kmos-tv-studio-sedalia-missouri-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-kmos-tv-studio-sedalia-missouri-800.webp" alt="循环动作：首尾怎么接 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：循环动作：首尾怎么接。 <span class="media-credit">摄影：KOMUnews · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-1979-revolution-motion-capture-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-1979-revolution-motion-capture-2-400.webp 640w, /assets/media/derived/photo-animation-1979-revolution-motion-capture-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-1979-revolution-motion-capture-2-800.webp" alt="循环动作：首尾怎么接 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：循环动作：首尾怎么接。 <span class="media-credit">摄影：iNK Stories · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [第一个客户怎么接](https://tvcn.org/article/method-first-client/)，下游读 [帧率：动作与慢动作](https://shoot.tvcn.org/article/frame-rate/)，横向读 [跑步循环：脚与重心](https://animation.tvcn.org/article/run-cycle/)。

## 参考与延伸阅读

- [S63] [Toon Boom：官方文档](https://docs.toonboom.com/) — 2026-11-26 访问。用于核对「循环先保“接点”，再保“变化”」一节的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

