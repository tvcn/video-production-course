---
id: post.vfx.rotoscoping
site: post
type: article
lang: zh
route_role: core
translation_key: post.vfx.rotoscoping
translation_status: source
title: 遮罩：一笔一笔跟
summary: 遮罩不是一拉就完，边缘穿过头发、手指、透明物时，只能一帧一帧修。
slug: rotoscoping
aliases:
- rotoscoping
canonical_site: post
canonical_path: /article/rotoscoping/
status: published
diagram: /images/diagrams/zh/rotoscoping.svg
diagram_alt: 遮罩：一笔一笔跟的结构示意图。
diagram_caption: 看“先做 5 帧测试：头发、手指、透明物时，只能一帧一帧修”和“每帧检查边缘，确认遮罩没有吃进主体”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.scopes, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<p>转描不是描边。先标关节位置和运动方向，再画外轮廓；关节对了，轮廓才有体积。每 5–10 帧检查一次，漂移就修关键帧。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="rotoscoping-core">
  <img src="/images/diagrams/zh/rotoscoping.svg" alt="遮罩：一笔一笔跟的结构示意图。">
  <figcaption>看“先做 5 帧测试：头发、手指、透明物时，只能一帧一帧修”和“每帧检查边缘，确认遮罩没有吃进主体”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-rotoscoping-deep-check">
  <img src="/images/diagrams/zh/post-rotoscoping-check-zh.svg" width="1280" height="720" alt="遮罩：一笔一笔跟 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>遮罩不是一拉就完，边缘穿过头发、手指、透明物时，只能一帧一帧修。</strong></p>

## 先画“关节”，再画轮廓

<p>边缘要根据画面决定软硬：实拍有运动模糊，转描也要保留一点；全硬边会像剪纸。</p>

## 适用范围与边界

<p>转描不能替代表演。演员动作不清楚，描得再准也只是复制模糊；先拍清楚动作。</p>
<ul><li>别用一张遮罩盖完整段；边缘一穿，后面每帧都要重做</li></ul>

## 操作步骤

<ol><li>先做 5 帧测试：头发、手指、透明物各一。</li><li>每帧检查边缘，确认遮罩没有吃进主体。</li><li>通过后再铺满整段，别等 200 帧后才发现漂。</li></ol>

## 常见错误

<p>若「五帧测试里头发、手指和透明物边缘都干净」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：8 秒角色抬手遮罩。先做 5 帧测试：头发、手指、透明杯各一帧；逐帧检查遮罩没吃进主体；通过后再铺满全段；若第 12 帧边缘漂移，就回该帧补关键帧，不等 200 帧后返工。</p>

## 可复用产出

<a href="../../assets/templates/rotoscoping-record.zh.md" download>下载遮罩：一笔一笔跟工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 五帧测试里头发、手指和透明物边缘都干净。 | 通过/不通过，记日期 |
| 检查 2 | 遮罩没有吃进主体，也没有把背景留在边缘。 | 通过/不通过，记日期 |
| 检查 3 | 铺满整段后抽三帧复看，没有突然的形变或漂移。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
