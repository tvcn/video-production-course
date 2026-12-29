---
id: animation.motion-graphics.mg-transition
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.motion-graphics.mg-transition
translation_status: source
title: 图形转场：形状接形状
summary: 图形转场让一个形状变成另一个形状，别用白闪或随便推拉。
slug: mg-transition
aliases:
- mg-transition
canonical_site: animation
canonical_path: /article/mg-transition/
status: published
diagram: /images/diagrams/zh/mg-transition.svg
diagram_alt: 图形转场：形状接形状的结构示意图。
diagram_caption: 看“选一个形状：圆变方、线变箭头”和“用 8 到 12 帧完成变形”两处；回放时把这两处放回“图形转场：形状接形状”的完整过程里复核，只有看到可观察变化才算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.motion-graphics.mg-typography, animation.3d.modeling, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S59
- S62
- S63
content_type: practical-guide
formats: ["animation-comic", "motion-graphics-loop"]
stages: ["storyboard", "generation"]
---
<p>动态图形转场不是加一个花哨划像。它要把上一段的信息带到下一段：一个圆变成图表、一条线变成时间轴、一个词拆成新词。转场结束，观众应该多知道一件事。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="mg-transition-core">
  <img src="/images/diagrams/zh/mg-transition.svg" alt="图形转场：形状接形状的结构示意图。">
  <figcaption>看“选一个形状：圆变方、线变箭头”和“用 8 到 12 帧完成变形”两处；回放时把这两处放回“图形转场：形状接形状”的完整过程里复核，只有看到可观察变化才算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-mg-transition-deep-check">
  <img src="/images/diagrams/zh/animation-mg-transition-check-zh.svg" width="1280" height="720" alt="图形转场：形状接形状 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>图形转场让一个形状变成另一个形状，别用白闪或随便推拉。</strong></p>

## 转场要“带信息”，不是遮丑

<p>先写“从什么变到什么”，再做动画；不要让软件预设决定内容。</p>

## 适用范围与边界

<p>转场不能掩盖结构问题。两段内容没有关系，再顺的转场也只是拖延；先删一段，再谈过渡。</p>
<ul><li>别用白闪和推拉当万能转场；形状接不上，观众就断片</li></ul>

## 操作步骤

<ol><li>选一个形状：圆变方、线变箭头。</li><li>用 8 到 12 帧完成变形。</li><li>不要用白闪，前后信息要能接上。</li></ol>

## 常见错误

<p>「转场前后是同一个形状在变形，不是硬切」这一项最容易被忽略，也是最常见的错误。若检查失败，先回到对应步骤找出原因，不要靠后期遮掩。</p>

## 完整例子

<p>教学假设：15 秒信息短片。从圆形数据图转到方形产品盒，用 10 帧把圆变方，不加白闪；回看前后信息是否能接上，接不上就重画中间 5 帧。</p>

## 可复用产出

<a href="../../assets/templates/mg-transition-record.zh.md" download>下载图形转场：形状接形状工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 转场前后是同一个形状在变形，不是硬切。 | 通过/不通过，记日期 |
| 检查 2 | 变形在 8 到 12 帧内完成，速度可读。 | 通过/不通过，记日期 |
| 检查 3 | 拿掉白闪后信息仍能接上，观众知道到了哪里。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「转场要“带信息”，不是遮丑」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)

<!-- SOURCES_END -->
