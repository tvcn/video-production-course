---
id: animation.motion-graphics.mg-rhythm
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.motion-graphics.mg-rhythm
translation_status: source
title: 动效节奏：音乐点与帧
summary: 动效节奏先把音乐点对到帧，再决定缓入缓出；点没对上，再顺也乱。
slug: mg-rhythm
aliases:
- mg-rhythm
canonical_site: animation
canonical_path: /article/mg-rhythm/
status: published
diagram: /images/diagrams/zh/mg-rhythm.svg
diagram_alt: 动效节奏：音乐点与帧的结构示意图。
diagram_caption: 看“把音乐波形放到时间线，标出 8 个重拍”和“每个重拍对应一个关键帧”两处；检查“动效节奏：音乐点与帧”时以这两处为必查项，结论写清通过还是回到对应步骤。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.motion-graphics.mg-transition, animation.motion-graphics.mg-typography, formats.brand.brand-film]
source_kind: sourced
sources:
- S59
- S62
- S62
content_type: practical-guide
formats: ["animation-comic", "motion-graphics-loop", "game-tech-trailer"]
stages: ["storyboard", "generation"]
---
<p>动态图形不是所有元素同时动。先分组：主信息、辅助线、背景；每组有各自的入场和停顿。观众先读主信息，再读辅助，最后看背景。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="mg-rhythm-core">
  <img src="/images/diagrams/zh/mg-rhythm.svg" alt="动效节奏：音乐点与帧的结构示意图。">
  <figcaption>看“把音乐波形放到时间线，标出 8 个重拍”和“每个重拍对应一个关键帧”两处；检查“动效节奏：音乐点与帧”时以这两处为必查项，结论写清通过还是回到对应步骤。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-mg-rhythm-deep-check">
  <img src="/images/diagrams/zh/animation-mg-rhythm-check-zh.svg" width="1280" height="720" alt="动效节奏：音乐点与帧 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>动效节奏先把音乐点对到帧，再决定缓入缓出；点没对上，再顺也乱。</strong></p>

## 节奏靠“分组”，不靠每帧动

<p>用 2 秒、4 秒、6 秒三个节拍测试；所有元素都在同一拍入场，会像爆炸。</p>

<p><strong>动效节奏：先画音乐点，再决定谁动</strong></p>
<p>MG 不是“每个鼓点都动”。先把音乐拆成 4–8 个小节，标出重音和停顿，再决定哪一个元素动；所有元素一起动，观众什么都看不清。</p>
<ol><li>重音上只动一个主体；弱拍用位移或透明度，不用缩放。</li><li>每个动作至少留 4–6 帧静止，让眼睛休息；连续动超过 2 秒会疲劳。</li><li>转场用形状或位置匹配，不要用炫技插件；插件会抢信息。</li></ol>
<p>验收：关掉声音看一遍，节奏还在；打开声音，动作不抢歌词。两者都成立才算对上。</p>

## 适用范围与边界

<p>节奏不是越快越好。信息密度高时，停一拍比加十个动画有用；观众需要时间读字。</p>
<ul><li>别先做动画再贴音乐；点对不上，缓动再顺也乱</li></ul>

## 操作步骤

<ol><li>把音乐波形放到时间线，标出 8 个重拍。</li><li>每个重拍对应一个关键帧。</li><li>再调缓动，不要先做动画再找音乐。</li></ol>

## 常见错误

<p>把「时间线上标出 8 个重拍，每个都有对应关键帧。」留到最后一刻检查，往往已经晚了。发现不通过就返工，别把问题带进成片；越晚发现，失败的成本越高。</p>

## 完整例子

<p>教学假设：10 秒产品动效配 120BPM 音乐。把波形放到时间线标出 8 个重拍，每个重拍对应一个关键帧，再调缓动；回放若所有元素同一拍入场像爆炸，就把次要元素错后半拍或一拍。</p>

## 可复用产出

<a href="../../assets/templates/mg-rhythm-record.zh.md" download>下载动效节奏：音乐点与帧工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 时间线上标出 8 个重拍，每个都有对应关键帧。 | 通过/不通过，记日期 |
| 检查 2 | 动画变化与重拍同步，不是音乐在后面追。 | 通过/不通过，记日期 |
| 检查 3 | 静音看一遍，节奏仍然成立，不靠音乐硬撑。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「节奏靠“分组”，不靠每帧动」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「动效节奏：先画音乐点，再决定谁动」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)

<!-- SOURCES_END -->
