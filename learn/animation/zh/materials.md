---
id: animation.3d.materials
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.3d.materials
translation_status: source
title: 材质：粗糙度与高光
summary: 材质先调粗糙度和高光，再贴纹理；这两项决定它是塑料、木头还是金属。
slug: materials
aliases:
- materials
canonical_site: animation
canonical_path: /article/materials/
status: published
diagram: /images/diagrams/zh/materials.svg
diagram_alt: 材质：粗糙度与高光的结构示意图。
diagram_caption: 看“同一盏灯下试三块球：粗糙度从 0.2 到 0”和“看高光大小和边缘软硬”两处；复测“材质：粗糙度与高光”时逐项对照这两处，别用“看起来差不多”代替结果。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.motion-graphics.mg-infographic, animation.motion-graphics.mg-rhythm, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>不要从“金属/木头”开始，从表面行为开始：反光是否清晰、粗糙度多高、边缘是否透光、有没有凹痕。同一个“金属”可以是镜面、拉丝、锈蚀，差别在行为，不在名字。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="materials-core">
  <img src="/images/diagrams/zh/materials.svg" alt="材质：粗糙度与高光的结构示意图。">
  <figcaption>看“同一盏灯下试三块球：粗糙度从 0.2 到 0”和“看高光大小和边缘软硬”两处；复测“材质：粗糙度与高光”时逐项对照这两处，别用“看起来差不多”代替结果。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-materials-deep-check">
  <img src="/images/diagrams/zh/animation-materials-check-zh.svg" width="1280" height="720" alt="材质：粗糙度与高光 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>材质先调粗糙度和高光，再贴纹理；这两项决定它是塑料、木头还是金属。</strong></p>

## 材质先问“表面在干什么”

<p>用一张灰球和一张方格图测试：看反射、粗糙度和法线；先调这三项，再贴颜色。</p>

## 材质：先定尺度，再调粗糙度

<p>材质看起来假，通常不是贴图不够大，而是纹理尺度错了。一块木头的纹理在 1 米和 10 厘米下不是同一张图；没有尺度参考，粗糙度也会调错。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>材质</th><th>先定</th><th>常见错误</th></tr></thead><tbody>
<tr><td>木材</td><td>纹理方向、板宽</td><td>一张图铺满整面墙</td></tr>
<tr><td>金属</td><td>拉丝方向、粗糙度</td><td>全部镜面，像塑料</td></tr>
<tr><td>布料</td><td>经纬密度、褶皱尺度</td><td>纹理比褶皱还大</td></tr>
<tr><td>皮肤</td><td>毛孔尺度、油光区</td><td>全脸同一粗糙度</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>放一个已知尺寸的参考物（硬币、A4 纸）在场景里，先校准纹理重复次数。</li><li>粗糙度用 0–1 的灰阶图，不用单一数值；油光、干燥、磨损分开画。</li><li>法线强度先 0.3 起步，逐级加；拉满会让边缘发黑。</li><li>在最终灯光下看材质，不在默认 HDRI 下看；光变了，材质观感全变。</li></ol>
<p>交付前做一张“材质球接触表”：同一材质在强光、逆光、暗部各看一次，确保不是只在一种光下成立。</p>

## 适用范围与边界

<p>材质不能救模型。模型没有厚度、接缝和倒角，再好的贴图也像纸片；先修形状。</p>
<ul><li>别用纹理掩盖材质；粗糙度不对，贴图再细也像纸</li></ul>

## 操作步骤

<ol><li>同一盏灯下试三块球：粗糙度从 0.2 到 0.8。</li><li>看高光大小和边缘软硬。</li><li>先定材质，再贴纹理。</li></ol>

## 完整例子

<p>材质先定常见错误 木材纹理方向、板宽一张图铺满整面墙 金属拉丝方向、粗糙度全部镜面，像塑料 布料经纬密度、褶皱尺度纹理比褶皱还大 皮肤毛孔尺度、油光区全脸同一粗糙度 项目级检查 放一个已知尺寸的参考物（硬币、A4 纸）在场景里，先校准纹理重复次数。粗糙度用 0–1 的灰阶图，不用单一数值；油光、干燥、磨损分开画。法线强度先 0.3 起步，逐级加；拉满会让边缘发黑。在最终灯光下看材质，不在默认 HDRI 下看；光变了，材质观感全变。</p>

## 可复用产出

<a href="../../assets/templates/materials-record.zh.md" download>下载材质：粗糙度与高光工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 三块球在同一盏灯下高光大小明显不同。 | 通过/不通过，记日期 |
| 检查 2 | 粗糙度 0.2 和 0.8 的差别能说清，不是只换颜色。 | 通过/不通过，记日期 |
| 检查 3 | 材质确认后才贴纹理，纹理没有掩盖高光问题。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「材质先问“表面在干什么”」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「材质：先定尺度，再调粗糙度」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
