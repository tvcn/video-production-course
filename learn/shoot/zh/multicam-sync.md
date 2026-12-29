---
id: shoot.multicam.multicam-sync
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.multicam.multicam-sync
translation_status: source
title: 多机位同步：时间码与机位图
summary: 多机位先画机位图，再对时间码；剪辑要知道哪台机器站在哪。
slug: multicam-sync
aliases:
- multicam-sync
canonical_site: shoot
canonical_path: /article/multicam-sync/
status: published
diagram: /images/diagrams/zh/multicam-sync.svg
diagram_alt: 多机位同步：时间码与机位图的结构示意图。
diagram_caption: 看“画画一张俯视机位图，标清 A、B、C 各拍什么景别”和“用时间码或拍手同步，确认三路都能对齐”两处，判断高光、肤色和声音有没有被同时保住。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 拍摄组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [shoot.camera.nd-filter, shoot.lighting.night-interior, post.color.color]
source_kind: sourced
sources:
- S67
- S28
- S23
- S53
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>有时间码就 jam sync，没有就用共同拍手或闪光。每台机位必须拍到同一事件，剪辑按音频波形对齐；不要靠画面猜。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="multicam-sync-core">
  <img src="/images/diagrams/zh/multicam-sync.svg" alt="多机位同步：时间码与机位图的结构示意图。">
  <figcaption>看“画画一张俯视机位图，标清 A、B、C 各拍什么景别”和“用时间码或拍手同步，确认三路都能对齐”两处，判断高光、肤色和声音有没有被同时保住。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-multicam-sync-deep-check">
  <img src="/images/diagrams/zh/shoot-multicam-sync-check-zh.svg" width="1280" height="720" alt="多机位同步：时间码与机位图 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>多机位先画机位图，再对时间码；剪辑要知道哪台机器站在哪。</strong></p>

## 多机位先统一“时间基准”

<p>统一帧率、快门、白平衡和录音采样率；不同机位色彩可以后期匹配，帧率不同则无法无损同步。</p>

## 适用范围与边界

<p>同步不是一次性。长时间录制会漂移，每 20–30 分钟重新对齐；重要场次用时间码发生器。</p>
<ul><li>别让两台机器拍同一个景别；多机位不是重复机位</li></ul>

## 操作步骤

<ol><li>画一张俯视机位图，标清 A、B、C 各拍什么景别。</li><li>用时间码或拍手同步，确认三路都能对齐。</li><li>检查每个机位都提供不同信息，没有重复景别。</li></ol>

## 常见错误

<p>把「机位图能看出 A、B、C 各自拍什么，没有两台重复。」留到最后一刻检查，往往已经晚了。发现不通过就返工，别把问题带进成片；越晚发现，失败的成本越高。</p>

## 完整例子

<p>教学假设：3 机位采访。先画俯视机位图标注 A、B、C 各拍什么；用时间码或拍手同步确认三路对齐；长录每 20 到 30 分钟核对一次漂移；检查每个机位给不同信息，没有重复景别。</p>

## 可复用产出

<a href="../../assets/templates/multicam-sync-record.zh.md" download>下载多机位同步：时间码与机位图工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 机位图能看出 A、B、C 各自拍什么，没有两台重复。 | 通过/不通过，记日期 |
| 检查 2 | 三路素材在时间线上逐帧对齐，没有偏移。 | 通过/不通过，记日期 |
| 检查 3 | 剪辑时每个机位都能提供不同信息，切起来有理由。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「多机位先统一“时间基准”」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->
