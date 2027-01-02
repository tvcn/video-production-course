---
id: tools.guide.audio-noise-fix
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.guide.audio-noise-fix
translation_status: source
title: 底噪排查：从房间开始
summary: 底噪排查从房间开始：关空调、关灯、换插座、换线；最后才怪麦克风。
slug: audio-noise-fix
aliases:
- audio-noise-fix
canonical_site: tools
canonical_path: /article/audio-noise-fix/
status: published
diagram: /images/diagrams/zh/audio-noise-fix.svg
diagram_alt: 底噪排查：从房间开始的结构示意图。
diagram_caption: 看“关空调、冰箱和灯，录三十秒静音”和“换插座、换线，把增益放在录音机”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.audio.audio-position, tools.tutorial.backup-3-2-1, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
formats: []
stages: ["sound", "generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>噪声分三类：持续底噪（空调、风扇）、间歇噪声（关门、车）、人声瑕疵（齿音、喷麦）。持续底噪可以降噪；间歇噪声要剪掉或重录；齿音用 EQ 和 de-ess，不要全局降噪。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="audio-noise-fix-core">
  <img src="/images/diagrams/zh/audio-noise-fix.svg" alt="底噪排查：从房间开始的结构示意图。">
  <figcaption>看“关空调、冰箱和灯，录三十秒静音”和“换插座、换线，把增益放在录音机”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-audio-noise-fix-deep-check">
  <img src="/images/diagrams/zh/tools-audio-noise-fix-check-zh.svg" width="1280" height="720" alt="底噪排查：从房间开始 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>底噪排查从房间开始：关空调、关灯、换插座、换线；最后才怪麦克风。</strong></p>

## 先分类噪声，再选工具

<p>降噪前留一条原始轨；处理后再听对白是否变闷、变金属。宁可保留一点底噪，也不要把人声修成机器人。</p>

## 适用范围与边界

<p>降噪不能救听不清的对白。语音本身含糊，先重录或配音；降噪只会让含糊更明显。</p>
<ul><li>别一上来买新麦；噪声可能来自电源或房间</li></ul>

## 操作步骤

<ol><li>关空调、冰箱和灯，录三十秒静音。</li><li>换插座、换线，把增益放在录音机。</li><li>让人物靠近麦，另录环境声做底。</li></ol>

## 常见错误

<p>常见错误是拖到成片前才检查「关空调、冰箱和灯，录过三十秒静音。」；按上面的验收项逐步自检，不通过就先返工。</p>

## 完整例子

<p>教学假设：30 秒卧室采访。先关空调、冰箱和灯录 30 秒静音；换插座、换线并把增益放在录音机；再让人物靠近麦录同一句。回放静音段仍有嗡嗡声，就继续查房间电器和供电，不先怪麦克风。</p>

## 可复用产出

<a href="../../assets/templates/audio-noise-fix-record.zh.md" download>下载底噪排查：从房间开始工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 关空调、冰箱和灯，录过三十秒静音。 | 通过/不通过，记日期 |
| 检查 2 | 换过插座和线，增益放在录音机。 | 通过/不通过，记日期 |
| 检查 3 | 人物靠近麦，另有一条环境声。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。工具规格、价格、地区可用性和软件版本会随时间变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
