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
diagram_caption: 看“首尾各画同一帧”和“中间 8 到 12 帧”两处；检查“循环动作：首尾怎么接”时以这两处为必查项，结论写清通过还是回到对应步骤。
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
content_type: practical-guide
formats: ["animation-comic", "motion-graphics-loop"]
stages: ["storyboard", "generation"]
---
<p>走路、跑步、呼吸的循环，第一帧和最后一帧必须能无缝接上。先做关键姿势，再补中间帧；接点处多留一帧重叠，循环才不跳。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="loop-cycle-core">
  <img src="/images/diagrams/zh/loop-cycle.svg" alt="循环动作：首尾怎么接的结构示意图。">
  <figcaption>看“首尾各画同一帧”和“中间 8 到 12 帧”两处；检查“循环动作：首尾怎么接”时以这两处为必查项，结论写清通过还是回到对应步骤。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-loop-cycle-deep-check">
  <img src="/images/diagrams/zh/animation-loop-cycle-check-zh.svg" width="1280" height="720" alt="循环动作：首尾怎么接 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>循环动作首尾帧必须对得上，否则每转一圈就抖一下。</strong></p>

## 循环先保“接点”，再保“变化”

<p>循环不是完全重复。每循环一次加一个小变化：手抬高一点、脚步慢一点；完全一样，观众三秒就看腻。</p>

## 适用范围与边界

<p>循环长度由动作决定，不由音乐决定。步子没走完就硬切，脚会滑；先让动作完整，再对节拍。</p>
<ul><li>别让首尾差一帧；循环一多，抖动会越来越明显</li></ul>

## 操作步骤

<ol><li>首尾各画同一帧。</li><li>中间 8 到 12 帧。</li><li>循环播放，看最后一帧到第一帧有没有跳。</li></ol>

## 常见错误

<p>「首帧和尾帧是同一姿势，位置和形状一致」这一项最容易被忽略，也是最常见的错误。若检查失败，先回到对应步骤找出原因，不要靠后期遮掩。</p>

## 完整例子

<p>教学假设：24 帧循环跑步。首尾各画同一接触帧，中间 8 到 12 帧完成动作；导出 3 圈连放，盯最后一帧到第一帧有没有跳；若有抖动，就对齐首尾脚跟位置并清掉多余 1 帧。</p>

## 可复用产出

<a href="../../assets/templates/loop-cycle-record.zh.md" download>下载循环动作：首尾怎么接工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 首帧和尾帧是同一姿势，位置和形状一致。 | 通过/不通过，记日期 |
| 检查 2 | 中间 8 到 12 帧，节奏均匀。 | 通过/不通过，记日期 |
| 检查 3 | 循环播放十圈，接缝处没有跳一下或黏一下。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S63] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「循环先保“接点”，再保“变化”」一节的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
