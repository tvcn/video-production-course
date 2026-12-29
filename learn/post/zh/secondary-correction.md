---
id: post.color.secondary-correction
site: post
type: article
lang: zh
route_role: core
translation_key: post.color.secondary-correction
translation_status: source
title: 二级校正：只改一块颜色
summary: 二级校正只改一个区域：脸、天空、衣服；改得越多，越容易假。
slug: secondary-correction
aliases:
- secondary-correction
canonical_site: post
canonical_path: /article/secondary-correction/
status: published
diagram: /images/diagrams/zh/secondary-correction.svg
diagram_alt: 二级校正：只改一块颜色的结构示意图。
diagram_caption: 看“只选一个区域：脸或天空”和“限定器羽化 10 到 20 像素，改动控制在 5% 以内，关掉看是否自然”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.sound.sound, post.editing.sound-bridge, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S24
content_type: practical-guide
formats: []
stages: ["editing"]
---
<p>二级校正用蒙版、HSL 或限定器，只动一个范围：天空、肤色、衣服或背景。先做一级统一，再做二级；一级没统一，二级会把偏色锁死。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="secondary-correction-core">
  <img src="/images/diagrams/zh/secondary-correction.svg" alt="二级校正：只改一块颜色的结构示意图。">
  <figcaption>看“只选一个区域：脸或天空”和“限定器羽化 10 到 20 像素，改动控制在 5% 以内，关掉看是否自然”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-secondary-correction-deep-check">
  <img src="/images/diagrams/zh/post-secondary-correction-check-zh.svg" width="1280" height="720" alt="二级校正：只改一块颜色 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>二级校正只改一个区域：脸、天空、衣服；改得越多，越容易假。</strong></p>

## 二级只改“选中的区域”

<p>每个节点只做一个目的，命名清楚；节点太多时，关掉全部再逐个开，找出真正起作用的那一个。</p>

## 适用范围与边界

<p>二级不是“局部滤镜”。选区边缘要柔，运动镜头要跟踪；边缘硬、跟踪飘，观众第一眼就看到假。</p>
<ul><li>别一次改五个区域；每个边缘都会留下痕迹</li></ul>

## 操作步骤

<ol><li>只选一个区域：脸或天空。</li><li>限定器羽化 10 到 20 像素，改动控制在 5% 以内。</li><li>关掉节点看一遍，边缘不能有光晕或色块。</li></ol>

## 常见错误

<p>若「只动了一个区域，其他颜色没有被牵连」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：6 秒人像镜头。只选脸部一个区域，限定器羽化 15 像素，提亮 4%；关掉节点回看边缘，若出现光晕，就降到 3% 或加跟踪，不同时再改天空和衣服。</p>

## 可复用产出

<a href="../../assets/templates/secondary-correction-record.zh.md" download>下载二级校正：只改一块颜色工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 只动了一个区域，其他颜色没有被牵连。 | 通过/不通过，记日期 |
| 检查 2 | 边缘羽化自然，没有光晕、锯齿或色块。 | 通过/不通过，记日期 |
| 检查 3 | 关掉节点时，观众看不出哪一块被单独修过。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S24] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「二级只改“选中的区域”」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
