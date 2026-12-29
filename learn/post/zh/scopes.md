---
id: post.color.scopes
site: post
type: article
lang: zh
route_role: core
translation_key: post.color.scopes
translation_status: source
title: 示波器：黑位、白位、肤色
summary: 示波器先看三件事：黑位有没有死、白位有没有爆、肤色线偏没偏。
slug: scopes
aliases:
- scopes
canonical_site: post
canonical_path: /article/scopes/
status: published
diagram: /images/diagrams/zh/scopes.svg
diagram_alt: 示波器：黑位、白位、肤色的结构示意图。
diagram_caption: 看“黑位不低于 0，白位不高于 100”和“肤色线落在矢量示波器的肤色区”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.accessibility.sdh, post.color.secondary-correction, shoot.camera.composition]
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
<p>波形图看整体亮度和高光贴顶；矢量示波器看饱和度和色相；RGB parade 看三个通道是否对齐。三者一起用，才能判断“亮”和“偏色”是两件事。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="scopes-core">
  <img src="/images/diagrams/zh/scopes.svg" alt="示波器：黑位、白位、肤色的结构示意图。">
  <figcaption>看“黑位不低于 0，白位不高于 100”和“肤色线落在矢量示波器的肤色区”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-scopes-deep-check">
  <img src="/images/diagrams/zh/post-scopes-check-zh.svg" width="1280" height="720" alt="示波器：黑位、白位、肤色 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>示波器先看三件事：黑位有没有死、白位有没有爆、肤色线偏没偏。</strong></p>

<p><strong>波形看亮度，矢量看颜色， parade 看分离</strong></p>
<p>先看 parade 的黑白平衡，再看矢量肤色线，最后回波形确认高光；不要只看一个示波器就下结论。</p>

## 适用范围与边界

<p>示波器不是创作裁判。风格化低对比、夜景和逆光都可能“不好看”；先定意图，再读示波器。</p>
<ul><li>别用肉眼代替示波器；监看没校准，眼睛也会骗你</li></ul>

## 操作步骤

<ol><li>黑位不低于 0，白位不高于 100。</li><li>肤色线落在矢量示波器的肤色区。</li><li>偏红就降饱和或调白平衡，不要凭眼睛猜。</li></ol>

## 常见错误

<p>「黑位没有压到 0 以下，白位没有顶到 100 以上」若只当成可做可不做的步骤，问题常会留到交付才暴露。发现检查失败就停下返工，不要继续往后做。</p>

## 完整例子

<p>教学假设：5 秒产品镜头。先看 parade 的黑位不低于 0、白位不高于 100；再看矢量示波器的肤色线是否落区；若偏红，就降饱和或调白平衡，不凭眼睛猜；最后回波形确认高光没有爆。</p>

## 可复用产出

<a href="../../assets/templates/scopes-record.zh.md" download>下载示波器：黑位、白位、肤色工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 黑位没有压到 0 以下，白位没有顶到 100 以上。 | 通过/不通过，记日期 |
| 检查 2 | 肤色线落在肤色区，没有明显偏红或偏绿。 | 通过/不通过，记日期 |
| 检查 3 | 调整前后各截一张示波器图，差别能对应到具体参数。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S24] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「波形看亮度，矢量看颜色， parade 看分离」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)

<!-- SOURCES_END -->
