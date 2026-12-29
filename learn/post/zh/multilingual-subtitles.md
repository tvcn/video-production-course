---
id: post.accessibility.multilingual-subtitles
site: post
type: article
lang: zh
route_role: core
translation_key: post.accessibility.multilingual-subtitles
translation_status: source
title: 多语言字幕：别一行塞两种语言
summary: 多语言字幕别一行塞两种语言；要么切换字幕轨，要么分版交付。
slug: multilingual-subtitles
aliases:
- multilingual-subtitles
canonical_site: post
canonical_path: /article/multilingual-subtitles/
status: published
diagram: /images/diagrams/zh/multilingual-subtitles.svg
diagram_alt: 多语言字幕：别一行塞两种语言的结构示意图。
diagram_caption: 看“一行只放一种语言”和“用字幕轨切换，或出两个独立版本”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.sound.music-editing, post.editing.parallel-editing, shoot.camera.composition]
source_kind: sourced
sources:
- S68
- S06
- S65
content_type: practical-guide
formats: []
stages: ["finish"]
---
<p>多语言字幕分轨交付：每条轨只放一种语言，时间码对齐，样式分开。不要把中英叠在同一行；移动端会挤成一团，也无法单独关闭。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="multilingual-subtitles-core">
  <img src="/images/diagrams/zh/multilingual-subtitles.svg" alt="多语言字幕：别一行塞两种语言的结构示意图。">
  <figcaption>看“一行只放一种语言”和“用字幕轨切换，或出两个独立版本”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-multilingual-subtitles-deep-check">
  <img src="/images/diagrams/zh/post-multilingual-subtitles-check-zh.svg" width="1280" height="720" alt="多语言字幕：别一行塞两种语言 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>多语言字幕别一行塞两种语言；要么切换字幕轨，要么分版交付。</strong></p>

## 一种语言一条轨，不要混在一条里

<p>每条轨单独做换行和字符数检查：中文每行不超过 16–18 字，英文不超过 42 字符；两种语言的行长不同，不能共用断句。</p>

## 适用范围与边界

<p>翻译不是逐字替换。地名、术语和语气要找目标语言的习惯；字幕错一个字，观众会怀疑整条片。</p>
<ul><li>别把双语压成两行小字；观众两种都读不清</li></ul>

## 操作步骤

<ol><li>一行只放一种语言。</li><li>用字幕轨切换，或出两个独立版本。</li><li>检查字号和行数，别把双语压成两行小字。</li></ol>

## 常见错误

<p>「每一行只有一种语言，没有中英叠在一起」若只当成可做可不做的步骤，问题常会留到交付才暴露。发现检查失败就停下返工，不要继续往后做。</p>

## 完整例子

<p>教学假设：中英双语短片。一行只放一种语言，用两条字幕轨切换或出两个独立版本；中文每行不超过 16 到 18 字，英文不超过 42 字符；若压成两行小字，就改单语版本交付。</p>

## 可复用产出

<a href="../../assets/templates/multilingual-subtitles-record.zh.md" download>下载多语言字幕：别一行塞两种语言工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 每一行只有一种语言，没有中英叠在一起。 | 通过/不通过，记日期 |
| 检查 2 | 字幕轨能独立切换，或两个版本各自完整。 | 通过/不通过，记日期 |
| 检查 3 | 字号和行数在手机上可读，没有为了塞双语缩小。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [Ofcom：电视与点播无障碍服务指南（字幕与音频描述）](https://www.ofcom.org.uk/siteassets/resources/documents/tv-radio-and-on-demand/broadcast-codes/other-codes/ofcoms-guidelines-on-providing-tv-and-on-demand-access-services.pdf) — 2026-12-27 核对。用于支撑《多语言字幕：别一行塞两种语言》中字幕准确性、可读性与音频描述的质量要求相关表述；具体条款与参数以官方现行页面为准。
- [S68] [W3C：WebVTT](https://www.w3.org/TR/webvtt1/) — 2026-11-26 访问。用于核对「一种语言一条轨，不要混在一条里」一节的术语/方法/规则（WebVTT 字幕格式，不是平台审核规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215185547/https://www.w3.org/TR/webvtt1/)
- [S06] [W3C：字幕与说明指南](https://www.w3.org/WAI/media/av/captions/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（W3C 字幕/说明指南，不是平台审核规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215230225/https://www.w3.org/WAI/media/av/captions/)

<!-- SOURCES_END -->
