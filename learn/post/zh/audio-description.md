---
id: post.accessibility.audio-description
site: post
type: article
lang: zh
route_role: core
translation_key: post.accessibility.audio-description
translation_status: source
title: 口述影像：把画面说给人听
summary: 口述影像只讲看不见但必须知道的信息：谁在动、往哪走、手里是什么。
slug: audio-description
aliases:
- audio-description
canonical_site: post
canonical_path: /article/audio-description/
status: published
diagram: /images/diagrams/zh/audio-description.svg
diagram_alt: 口述影像：把画面说给人听的结构示意图。
diagram_caption: 看“每 20 到 30 秒留一个空，不要盖对白”和“只讲谁在动、往哪走、手里是什么”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.assets.backup-recovery, post.vfx.cg-integration, shoot.camera.composition]
source_kind: sourced
sources:
- S68
- S06
- S29
content_type: practical-guide
formats: []
stages: ["sound"]
---
<p>音频描述不是把画面全念一遍。只写三类：谁在做什么、空间关系、屏幕上出现的文字。人物已经说出的内容，不要重复。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="audio-description-core">
  <img src="/images/diagrams/zh/audio-description.svg" alt="口述影像：把画面说给人听的结构示意图。">
  <figcaption>看“每 20 到 30 秒留一个空，不要盖对白”和“只讲谁在动、往哪走、手里是什么”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-audio-description-deep-check">
  <img src="/images/diagrams/zh/post-audio-description-check-zh.svg" width="1280" height="720" alt="口述影像：把画面说给人听 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>口述影像只讲看不见但必须知道的信息：谁在动、往哪走、手里是什么。</strong></p>

## 描述“看不见但必须知道”的信息

<p>描述要留在对白空隙里，不盖台词；先测时间，写太长就删形容词，保留动作和方向。</p>

## 口述影像：先说“谁在哪”，再说“发生了什么”

<p>口述影像不是逐镜头解说，而是在对白空隙里补足看不到的信息。顺序是：谁、在哪、做什么；不要先描述镜头运动。</p>
<ol><li>每段只补一个信息点，优先补人物关系、空间位置和关键动作。</li><li>避开对白和重要音效；语速比正常慢 10%，留 1 秒余量。</li><li>不评价、不剧透；不要写“他显得很悲伤”，写“他低头，手停在门把上”。</li></ol>
<p>验收：关掉画面只听口述，能复述故事；打开画面，口述不抢对白。两者都成立才算合格。</p>

## 适用范围与边界

<p>描述不是评论。不要写“她很悲伤”，写“她低头，把照片翻过去”；让听众自己判断情绪。</p>
<ul><li>别描述“他很悲伤”；让动作和声音自己说</li></ul>

## 操作步骤

<ol><li>每 20 到 30 秒留一个空，不要盖对白。</li><li>只讲谁在动、往哪走、手里是什么。</li><li>不描述情绪，让表演和声音自己说。</li></ol>

## 常见错误

<p>若「描述只落在对白空隙，没有盖住关键台词」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：90 秒无对白短片。每 25 秒留出 2 秒口述空档，只讲“男子从左走到窗边，手里拿着蓝色杯子”，不讲“他很忧伤”；请一位闭眼听众试听，若跟不上动作，就删短句子并提前半秒开口。</p>

## 可复用产出

<a href="../../assets/templates/audio-description-record.zh.md" download>下载口述影像：把画面说给人听工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 描述只落在对白空隙，没有盖住关键台词。 | 通过/不通过，记日期 |
| 检查 2 | 每段说清了谁在动、往哪走、手里是什么。 | 通过/不通过，记日期 |
| 检查 3 | 没有解释情绪，听众能靠动作和声音自己判断。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [Ofcom：电视与点播无障碍服务指南（字幕与音频描述）](https://www.ofcom.org.uk/siteassets/resources/documents/tv-radio-and-on-demand/broadcast-codes/other-codes/ofcoms-guidelines-on-providing-tv-and-on-demand-access-services.pdf) — 2026-12-27 核对。用于支撑《口述影像：把画面说给人听》中字幕准确性、可读性与音频描述的质量要求相关表述；具体条款与参数以官方现行页面为准。
- [S68] [W3C：WebVTT](https://www.w3.org/TR/webvtt1/) — 2026-11-26 访问。用于核对「描述“看不见但必须知道”的信息」一节的术语/方法/规则（WebVTT 字幕格式，不是平台审核规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215185547/https://www.w3.org/TR/webvtt1/)
- [S06] [W3C：字幕与说明指南](https://www.w3.org/WAI/media/av/captions/) — 2026-11-26 访问。用于核对「口述影像：先说“谁在哪”，再说“发生了什么”」一节的术语/方法/规则（W3C 字幕/说明指南，不是平台审核规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215230225/https://www.w3.org/WAI/media/av/captions/)

<!-- SOURCES_END -->
