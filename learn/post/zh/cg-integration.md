---
id: post.vfx.cg-integration
site: post
type: article
lang: zh
route_role: core
translation_key: post.vfx.cg-integration
translation_status: source
title: CG 合成：光、影、雾一起对
summary: CG 合成先对光的方向、影子的软硬、空气的雾，再谈细节。
slug: cg-integration
aliases:
- cg-integration
canonical_site: post
canonical_path: /article/cg-integration/
status: published
diagram: /images/diagrams/zh/cg-integration.svg
diagram_alt: CG 合成：光、影、雾一起对的结构示意图。
diagram_caption: 看“先对主光方向，让 CG 和实拍受光一致”和“再对影子软硬和空气雾，确定空间深度”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.vfx.cleanup, post.color.color, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
formats: []
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<p>CG 与实拍合成，最容易露馅的是光线方向和镜头畸变。先记录实拍的光位、色温、镜头焦距和光圈，再让 CG 用同一套参数渲染；颜色可以后期，光位不行。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="cg-integration-core">
  <img src="/images/diagrams/zh/cg-integration.svg" alt="CG 合成：光、影、雾一起对的结构示意图。">
  <figcaption>看“先对主光方向，让 CG 和实拍受光一致”和“再对影子软硬和空气雾，确定空间深度”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-cg-integration-deep-check">
  <img src="/images/diagrams/zh/post-cg-integration-check-zh.svg" width="1280" height="720" alt="CG 合成：光、影、雾一起对 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>CG 合成先对光的方向、影子的软硬、空气的雾，再谈细节。</strong></p>

## 先共享“光”和“镜头”，再共享“颜色”

<p>合成前做一张灰球和色卡对比；CG 的反射、阴影和颗粒要匹配实拍。</p>

## 适用范围与边界

<p>CG 不能救没有拍好的 plate。实拍没有运动模糊、没有正确透视，后期加特效只会更假；先拍对。</p>
<ul><li>别先抠细节；光和影不对，细节越多越假</li></ul>

## 操作步骤

<ol><li>先对主光方向，让 CG 和实拍受光一致。</li><li>再对影子软硬和空气雾，确定空间深度。</li><li>最后对颗粒和镜头畸变，细节放在最后。</li></ol>

## 常见错误

<p>「CG 和实拍的主光方向一致，阴影落在同侧」若只当成可做可不做的步骤，问题常会留到交付才暴露。发现检查失败就停下返工，不要继续往后做。</p>

## 完整例子

<p>教学假设：8 秒实拍杯子加 CG 蒸汽镜头。先按实拍左侧窗光方向给 CG 打同样主光；再对齐影子软硬和空气雾，最后加颗粒与轻微镜头畸变。回放时若蒸汽像贴上去，先回头查光和雾，不急着加细节，直到杯子与蒸汽的明暗方向一致。</p>

## 可复用产出

<a href="../../assets/templates/cg-integration-record.zh.md" download>下载CG 合成：光、影、雾一起对工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | CG 和实拍的主光方向一致，阴影落在同侧。 | 通过/不通过，记日期 |
| 检查 2 | 影子软硬和空气雾匹配，前后景没有贴片感。 | 通过/不通过，记日期 |
| 检查 3 | 颗粒和畸变对上后，成片尺寸看不出 CG 边界。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
