---
id: tools.tutorial.export-h264
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.export-h264
translation_status: source
title: H.264 导出：码率与兼容
summary: H.264 导出先定平台和码率，再选两遍编码；码率太低，运动画面先烂。
slug: export-h264
aliases:
- export-h264
canonical_site: tools
canonical_path: /article/export-h264/
status: published
diagram: /images/diagrams/zh/export-h264.svg
diagram_alt: H.264 导出：码率与兼容的结构示意图。
diagram_caption: 看“1080p 用 10 到 16 Mbps，4K 用 35 到 45 Mbps”和“两遍编码”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.tutorial.export-prores, tools.tutorial.exposure-check, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
sources:
- S65
- S29
- S29
content_type: practical-guide
formats: []
stages: ["generation", "finish"]
---
<p>别用 5 Mbps 传 4K；一有运动，画面就糊成块。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="export-h264-core">
  <img src="/images/diagrams/zh/export-h264.svg" alt="H.264 导出：码率与兼容的结构示意图。">
  <figcaption>看“1080p 用 10 到 16 Mbps，4K 用 35 到 45 Mbps”和“两遍编码”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>H.264 导出先定平台和码率，再选两遍编码；码率太低，运动画面先烂。</strong></p>

## 三种原因

<p>针对“H.264 导出：码率与兼容”，先按三个方向排查；“H.264 导出：码率与兼容”的复测方法是单变量：改一处、录 30 秒、对比，确认变化跟着哪一步走。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>码率不够</td><td>运动和大面积细节出现块，平台二次压缩更糟</td><td>用 2 秒高运动片段试 12/20/35Mbps</td></tr><tr><td>参数不兼容</td><td>色彩、帧率、像素长宽比和平台要求不一致</td><td>用 MediaInfo 对照交付规格</td></tr><tr><td>音频不合规</td><td>采样率/声道/码率不对，平台回放无声或爆音</td><td>导出后单独检查音频轨</td></tr></tbody></table></div>

## 修法

<p>H.264 的目标不是“最小文件”，是“在目标平台回放正确”。先定交付规格，再选码率和 profile。</p><ol><li>网络交付用 H.264 High Profile，4:2:0 8-bit，AAC 48kHz。</li><li>1080p 用 12–20Mbps，4K 用 35–60Mbps；高运动素材往上取。</li><li>两遍编码或 VBV 限制，避免峰值把码率撑爆。</li><li>导出后检查首帧、末帧、音频同步和平台回放。</li></ol>

## 操作步骤

<ol><li>1080p 用 10 到 16 Mbps，4K 用 35 到 45 Mbps。</li><li>两遍编码。</li><li>音频 AAC 192 kbps。</li><li>用 MediaInfo 看编码、profile、level、码率、色彩标签和音频参数。</li><li>在目标平台上传 30 秒测试片，看回放是否清晰、颜色是否偏。</li><li>对比源文件和导出文件的同一帧，确认没有意外裁切或拉伸。</li></ol>

## 常见错误

<p>「分辨率对应码率在建议区间内」若只当成可做可不做的步骤，问题常会留到交付才暴露。发现检查失败就停下返工，不要继续往后做。</p>

## 完整例子

代入本页对象复现一次：1080p 用 10 到 16 Mbps

复算：1080p 用 10–16 Mbps 编码，先导 20 秒样片、再导 30 秒确认；60 秒成片码率落在区间且回放无花屏，才批量导出。

## 可复用产出

<a href="../../assets/templates/export-h264-record.zh.md" download>下载H.264 导出：码率与兼容工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 分辨率对应码率在建议区间内。 | 通过/不通过，记日期 |
| 检查 2 | 编码方式为两遍，不是单遍赶时间。 | 通过/不通过，记日期 |
| 检查 3 | 音频 AAC 192 kbps，声画同步。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S65] [ITU-T H.264](https://www.itu.int/rec/T-REC-H.264/en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（H.264 编码标准，不是平台上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261119000642/https://www.itu.int/rec/T-REC-H.264/en)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
