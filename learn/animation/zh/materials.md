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
diagram_caption: 看“同一盏灯下试三块球：粗糙度从 0.2 到 0”和“看高光大小和边缘软硬”两处，核对本页“材质先调粗糙度和高光，再贴纹理”是否在同一次回放里成立；只说有变化不算通过。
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
---
<!-- DEEP_DIVE_START -->
<p>不要从“金属/木头”开始，从表面行为开始：反光是否清晰、粗糙度多高、边缘是否透光、有没有凹痕。同一个“金属”可以是镜面、拉丝、锈蚀，差别在行为，不在名字。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="materials-core">
  <img src="/images/diagrams/zh/materials.svg" alt="材质：粗糙度与高光的结构示意图。">
  <figcaption>看“同一盏灯下试三块球：粗糙度从 0.2 到 0”和“看高光大小和边缘软硬”两处，核对本页“材质先调粗糙度和高光，再贴纹理”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-materials-deep-check">
  <img src="/images/diagrams/zh/animation-materials-check-zh.svg" width="1280" height="720" alt="材质：粗糙度与高光 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：同一盏灯下试三块球；看高光大小和边缘软硬。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：用一张灰球和一张方格图测试：看反射、粗糙度和法线

结论：材质先调粗糙度和高光，再贴纹理；这两项决定它是塑料、木头还是金属。

<p><strong>材质先问“表面在干什么”</strong></p>
<p>用一张灰球和一张方格图测试：看反射、粗糙度和法线；先调这三项，再贴颜色。</p>

<p><strong>材质：先定尺度，再调粗糙度</strong></p>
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

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：同一盏灯下试三块球：粗糙度从 0.2 到 0.8，看高光大小；先定材质，再贴纹理 | 材质不能救模型。模型没有厚度、接缝和倒角，再好的贴图也像纸片；先修形状 |
| 现场条件 | 现场做法：同一盏灯下试三块球：粗糙度从 0.2 到 0.8 | 别用纹理掩盖材质；粗糙度不对，贴图再细也像纸 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>材质不能救模型。模型没有厚度、接缝和倒角，再好的贴图也像纸片；先修形状。</p>

## 怎么做

<p>同一盏灯下试三块球：粗糙度从 0.2 到 0.8，看高光大小；先定材质，再贴纹理。</p>

<ol><li>同一盏灯下试三块球：粗糙度从 0.2 到 0.8。</li><li>看高光大小和边缘软硬。</li><li>先定材质，再贴纹理。</li></ol>

## 完整例子

条件：材质先调粗糙度和高光

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 同一盏灯下试三块球：粗糙度从 0.2 到 0.8 | 三块球在同一盏灯下高光大小明显不同。 |
| 2 | 看高光大小和边缘软硬 | 粗糙度 0.2 和 0.8 的差别能说清，不是只换颜色。 |
| 3 | 先定材质，再贴纹理 | 材质确认后才贴纹理，纹理没有掩盖高光问题。 |

复算：同一盏灯下试 3 块球，粗糙度从 0.2 到 0.8，看 0.2 与 0.8 两球的高光大小差别，先定材质再贴 1 张纹理。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 材质不能救模型。模型没有厚度、接缝和倒角 | 同一盏灯下试三块球：粗糙度从 0.2 到 0.8。 | 看高光大小和边缘软硬。 | 三块球在同一盏灯下高光大小明显不同。 |
| 别用纹理掩盖材质；粗糙度不对，贴图再细也像纸。 | 先定材质，再贴纹理。 | 只做到“三块球在同一盏灯下高光大小明显不同”的形式 | 粗糙度 0.2 和 0.8 的差别能说清，不是只换颜色。 |
| 材质先调粗糙度和高光 | 用一张灰球和一张方格图测试：看反射、粗糙度和法线 | 别用纹理掩盖材质；粗糙度不对，贴图再细也像纸。 | 材质确认后才贴纹理，纹理没有掩盖高光问题。 |

## 失败与修复

<p>别用纹理掩盖材质；粗糙度不对，贴图再细也像纸。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“三块球在同一盏灯下高光大小明显不同”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“粗糙度 0.2 和 0.8 的差别能说清，不是只换颜色”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用纹理掩盖材质；粗糙度不对，贴图再细也像纸。</li></ul>

## 可复用产出

<a href="../../assets/templates/materials-record.zh.md" download>下载材质：粗糙度与高光工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“材质不能救模型。模型没有厚度、接缝和倒角”，优先动作是“同一盏灯下试三块球：粗糙度从 0.2 到 0.8。”，验证时看“三块球在同一盏灯下高光大小明显不同。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“同一盏灯下试三块球：粗糙度从 0.2 到 0.8。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 三块球在同一盏灯下高光大小明显不同。</li><li><strong>2.</strong> 粗糙度 0.2 和 0.8 的差别能说清，不是只换颜色。</li><li><strong>3.</strong> 材质确认后才贴纹理，纹理没有掩盖高光问题。</li></ul>

<ul><li>三块球在同一盏灯下高光大小明显不同。</li><li>粗糙度 0.2 和 0.8 的差别能说清，不是只换颜色。</li><li>材质确认后才贴纹理，纹理没有掩盖高光问题。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：一张灰球和一张方格图。动作：把粗糙度从 0.2 调到 0.8，只看高光大小变化。通过信号：能说出 0.2 与 0.8 两球分别像塑料还是哑光。失败现象：先贴纹理再调粗糙度，纹理会盖住材质的差别。下一步：删掉纹理，回灰球定完粗糙度再贴图。</p>

<figure class="article-photo" data-media-id="photo-animation-jar-blue-and-white-porcelain-with-design-of-chin" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-jar-blue-and-white-porcelain-with-design-of-chin-400.webp 640w, /assets/media/derived/photo-animation-jar-blue-and-white-porcelain-with-design-of-chin-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-jar-blue-and-white-porcelain-with-design-of-chin-800.webp" alt="材质：粗糙度与高光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：材质：粗糙度与高光。 <span class="media-credit">摄影：掬茶 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [媒介素养：一条视频的五个问题](https://context.tvcn.org/article/media-literacy/)，下游读 [伪色：一眼看高光](https://shoot.tvcn.org/article/false-color/)，横向读 [Layout：镜头与资产交接](https://animation.tvcn.org/article/layout/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「材质先问“表面在干什么”」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「材质：先定尺度，再调粗糙度」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

