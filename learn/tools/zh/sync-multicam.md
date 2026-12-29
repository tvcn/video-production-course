---
id: tools.tutorial.sync-multicam
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.sync-multicam
translation_status: source
title: 多机位同步：时间码与手动
summary: 多机位同步先对时间码，再用拍手兜底；两样都做，剪辑才敢切。
slug: sync-multicam
aliases:
- sync-multicam
canonical_site: tools
canonical_path: /article/sync-multicam/
status: published
diagram: /images/diagrams/zh/sync-multicam.svg
diagram_alt: 多机位同步：时间码与手动的结构示意图。
diagram_caption: 看“时间码同步后，再拍手一次”和“剪辑里建多机位片段”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.test.test-protocols, tools.capability.timecode, shoot.camera.composition]
source_kind: sourced
sources:
- S23
- S67
- S67
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>没有时间码时，用一声拍手、一句台词或闪光作为共同事件。每台机器都拍到，剪辑时按波形对齐；不要靠“看起来差不多”手动拖。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="sync-multicam-core">
  <img src="/images/diagrams/zh/sync-multicam.svg" alt="多机位同步：时间码与手动的结构示意图。">
  <figcaption>看“时间码同步后，再拍手一次”和“剪辑里建多机位片段”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-sync-multicam-deep-check">
  <img src="/images/diagrams/zh/tools-sync-multicam-check-zh.svg" width="1280" height="720" alt="多机位同步：时间码与手动 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>多机位同步先对时间码，再用拍手兜底；两样都做，剪辑才敢切。</strong></p>

## 多机位先给一个“共同事件”

<p>开机前统一帧率、快门和录音采样率；不同帧率的多机位，后期只能靠变速，会破坏声音同步。</p>

## 多机同步：时间码优先，clap 兜底

<p>多机位最怕“看起来对齐、实际差 2 帧”。有时间码就 jam，没有就每台机拍一次 clap；后期先对齐波形，再微调帧。</p>
<ol><li>开机前统一帧率和时间码；不同帧率不要混在同一时间线。</li><li>每台机拍手拍 3 次，每次间隔 1 秒；后期用第一次拍手对齐。</li><li>对齐后随机抽一个动作，逐机检查；差 1 帧可以接受，差 2 帧以上要查漂移。</li></ol>
<p>验收：三机同时拍一个秒表，暂停在同一帧，三机读数一致；不一致，回到时间码或帧率。</p>

## 适用范围与边界

<p>同步一次不等于全程同步。长时间拍摄会有漂移，每 20–30 分钟重新对一次，或使用时间码。</p>
<ul><li>别只靠时间码；一台机没对码，整组多机位都偏</li></ul>

## 操作步骤

<ol><li>时间码同步后，再拍手一次。</li><li>剪辑里建多机位片段。</li><li>按机位图切换，不靠记忆。</li></ol>

## 常见错误

<p>若「所有机位时间码同步，另有一次拍手兜底」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：3 机位 45 分钟访谈。先用时间码同步，再补一次拍手兜底；剪辑里建多机位片段；按机位图切换；长时间拍摄每 20 到 30 分钟核对一次漂移。</p>

## 可复用产出

<a href="../../assets/templates/sync-multicam-record.zh.md" download>下载多机位同步：时间码与手动工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 所有机位时间码同步，另有一次拍手兜底。 | 通过/不通过，记日期 |
| 检查 2 | 剪辑里建立了多机位片段，机位数量正确。 | 通过/不通过，记日期 |
| 检查 3 | 切换按机位图，能说清每个镜头来自哪台。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「多机同步：时间码优先，clap 兜底」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「多机位先给一个“共同事件”」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)

<!-- SOURCES_END -->
