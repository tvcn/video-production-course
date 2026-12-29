---
id: animation.2d.2d-camera
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.2d.2d-camera
translation_status: source
title: 二维运镜：pan 与 multiplane
summary: 二维运镜不是把整张图平移；用多层不同速度，才有空间。
slug: 2d-camera
aliases:
- 2d-camera
canonical_site: animation
canonical_path: /article/2d-camera/
status: published
diagram: /images/diagrams/zh/2d-camera.svg
diagram_alt: 二维运镜：pan 与 multiplane的结构示意图。
diagram_caption: 看“把背景分远山、中景、近树三层”和“pan 时速度按 1 比 2 比 4”两处；回放时把这两处放回“二维运镜：pan 与 multiplane”的完整过程里复核，只有看到可观察变化才算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.2d.2d-compositing, animation.3d.3d-pipeline, formats.documentary.documentary-template]
sources:
- S63
- S62
- S59
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>二维动画的摄影机移动，先想多层景片怎么排：前景、中景、背景各在一层，移动时速度不同，才有空间。所有层一起平移，观众只看到一张画在滑。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="2d-camera-core">
  <img src="/images/diagrams/zh/2d-camera.svg" alt="二维运镜：pan 与 multiplane的结构示意图。">
  <figcaption>看“把背景分远山、中景、近树三层”和“pan 时速度按 1 比 2 比 4”两处；回放时把这两处放回“二维运镜：pan 与 multiplane”的完整过程里复核，只有看到可观察变化才算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-2d-camera-deep-check">
  <img src="/images/diagrams/zh/animation-2d-camera-check-zh.svg" width="1280" height="720" alt="二维运镜：pan 与 multiplane 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>二维运镜不是把整张图平移；用多层不同速度，才有空间。</strong></p>

## 2D 摄影机是“舞台”，不是 3D 场景

<p>推近时先决定是移动摄影机还是放大图层；放大图层会软，移动摄影机才能保持清晰。</p>

## 2D 摄影机不是“放大”，是分层视差

<p>二维镜头运动的核心不是把画面整体推近，而是让前景、中景、背景以不同速度移动。速度差决定空间感；没有分层，再大的运动也像一张图在缩放。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>层</th><th>速度</th><th>常见错误</th></tr></thead><tbody>
<tr><td>前景</td><td>最快，可出画</td><td>和背景一起缩放，失去遮挡</td></tr>
<tr><td>中景</td><td>中等，承载主体</td><td>运动模糊方向反了</td></tr>
<tr><td>背景</td><td>最慢，留余量</td><td>放大后边缘穿帮</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>先做一张 2 倍于成片尺寸的背景，给摄影机留移动余量；不要用成片尺寸硬推。</li><li>摄影机路径只设 2–3 个关键帧，用缓入缓出；线性关键帧会让画面像传送带。</li><li>运动模糊按帧率与速度单独调，前景和背景不要共用一套参数。</li><li>输出前逐层开关，确认没有空白边缘、接缝和重复纹理。</li></ol>
<p>验收时把成片缩到 50% 再看一遍：如果空间感还在，说明分层成立；如果只剩“整体变大”，回到层速度重做。</p>

## 适用范围与边界

<p>2D 摄影机不能替代透视。层与层的比例不对，再复杂的移动也像纸片；先画对空间。</p>
<ul><li>别把整张图一起平移；所有层同速，空间就扁了</li></ul>

## 操作步骤

<ol><li>把背景分远山、中景、近树三层。</li><li>pan 时速度按 1 比 2 比 4。</li><li>人物单独一层，保持不动或只做小幅跟随。</li></ol>

## 常见错误

<p>把「远、中、近三层速度不同，比例接近 1:2:4。」留到最后一刻检查，往往已经晚了。发现不通过就返工，别把问题带进成片；越晚发现，失败的成本越高。</p>

## 完整例子

<p>教学假设：10 秒竖屏山谷镜头。把远山、中景、近树分三层，背景放大到 2 倍画布；镜头横移时三层位移按 1:2:4，人物单独一层只做 10% 跟随；回放若像整张图平移，就回层速度重调。</p>

## 可复用产出

<a href="../../assets/templates/2d-camera-record.zh.md" download>下载二维运镜：pan 与 multiplane工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 远、中、近三层速度不同，比例接近 1:2:4。 | 通过/不通过，记日期 |
| 检查 2 | 人物层和背景层分开，没有跟着背景一起滑。 | 通过/不通过，记日期 |
| 检查 3 | pan 一遍能看出前景快、远景慢的空间感。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S63] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「2D 摄影机是“舞台”，不是 3D 场景」一节的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「2D 摄影机不是“放大”，是分层视差」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
