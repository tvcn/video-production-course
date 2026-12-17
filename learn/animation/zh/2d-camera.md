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
diagram_caption: 看“把背景分远山、中景、近树三层”和“pan 时速度按 1 比 2 比 4”两处，核对本页“二维运镜不是把整张图平移”是否在同一次回放里成立；只说有变化不算通过。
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
---
<!-- DEEP_DIVE_START -->
<p>二维动画的摄影机移动，先想多层景片怎么排：前景、中景、背景各在一层，移动时速度不同，才有空间。所有层一起平移，观众只看到一张画在滑。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="2d-camera-core">
  <img src="/images/diagrams/zh/2d-camera.svg" alt="二维运镜：pan 与 multiplane的结构示意图。">
  <figcaption>看“把背景分远山、中景、近树三层”和“pan 时速度按 1 比 2 比 4”两处，核对本页“二维运镜不是把整张图平移”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-2d-camera-deep-check">
  <img src="/images/diagrams/zh/animation-2d-camera-check-zh.svg" width="1280" height="720" alt="二维运镜：pan 与 multiplane 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：把背景分远山、中景、近树三层；pan 时速度按 1 比 2 比。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：推近时先决定是移动摄影机还是放大图层

结论：二维运镜不是把整张图平移；用多层不同速度，才有空间。

<p><strong>2D 摄影机是“舞台”，不是 3D 场景</strong></p>
<p>推近时先决定是移动摄影机还是放大图层；放大图层会软，移动摄影机才能保持清晰。</p>

<p><strong>2D 摄影机不是“放大”，是分层视差</strong></p>
<p>二维镜头运动的核心不是把画面整体推近，而是让前景、中景、背景以不同速度移动。速度差决定空间感；没有分层，再大的运动也像一张图在缩放。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>层</th><th>速度</th><th>常见错误</th></tr></thead><tbody>
<tr><td>前景</td><td>最快，可出画</td><td>和背景一起缩放，失去遮挡</td></tr>
<tr><td>中景</td><td>中等，承载主体</td><td>运动模糊方向反了</td></tr>
<tr><td>背景</td><td>最慢，留余量</td><td>放大后边缘穿帮</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>先做一张 2 倍于成片尺寸的背景，给摄影机留移动余量；不要用成片尺寸硬推。</li><li>摄影机路径只设 2–3 个关键帧，用缓入缓出；线性关键帧会让画面像传送带。</li><li>运动模糊按帧率与速度单独调，前景和背景不要共用一套参数。</li><li>输出前逐层开关，确认没有空白边缘、接缝和重复纹理。</li></ol>
<p>验收时把成片缩到 50% 再看一遍：如果空间感还在，说明分层成立；如果只剩“整体变大”，回到层速度重做。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：把背景分远山、中景、近树三层，pan 时速度按 1 比 2 比 4 | 2D 摄影机不能替代透视。层与层的比例不对，再复杂的移动也像纸片；先画对空间 |
| 现场条件 | 现场做法：把背景分远山、中景、近树三层 | 别把整张图一起平移；所有层同速，空间就扁了 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>2D 摄影机不能替代透视。层与层的比例不对，再复杂的移动也像纸片；先画对空间。</p>

## 怎么做

<p>把背景分远山、中景、近树三层，pan 时速度按 1 比 2 比 4；人物单独一层，保持不动。</p>

<ol><li>把背景分远山、中景、近树三层。</li><li>pan 时速度按 1 比 2 比 4。</li><li>人物单独一层，保持不动或只做小幅跟随。</li></ol>

## 完整例子

条件：二维运镜不是把整张图平移；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 把背景分远山、中景、近树三层 | 远、中、近三层速度不同，比例接近 1:2:4。 |
| 2 | pan 时速度按 1 比 2 比 4 | 人物层和背景层分开，没有跟着背景一起滑。 |
| 3 | 人物单独一层，保持不动或只做小幅跟随 | pan 一遍能看出前景快、远景慢的空间感。 |

复算：远、中、近 3 层速度按 1:2:4，pan 1 遍能看出前景快、远景慢；人物层 0 次跟着背景滑才通过。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 2D 摄影机不能替代透视 | 把背景分远山、中景、近树三层。 | pan 时速度按 1 比 2 比 4。 | 远、中、近三层速度不同，比例接近 1:2:4。 |
| 别把整张图一起平移；所有层同速，空间就扁了。 | 人物单独一层，保持不动或只做小幅跟随。 | 只做到“远、中、近三层速度不同 | 人物层和背景层分开，没有跟着背景一起滑。 |
| 二维运镜不是把整张图平移； | 推近时先决定是移动摄影机还是放大图层 | 别把整张图一起平移；所有层同速，空间就扁了。 | pan 一遍能看出前景快、远景慢的空间感。 |

## 失败与修复

<p>别把整张图一起平移；所有层同速，空间就扁了。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“远、中、近三层速度不同，比例接近 1:2:4”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“人物层和背景层分开，没有跟着背景一起滑”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别把整张图一起平移；所有层同速，空间就扁了。</li></ul>

## 可复用产出

<a href="../../assets/templates/2d-camera-record.zh.md" download>下载二维运镜：pan 与 multiplane工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“2D 摄影机不能替代透视”，优先动作是“把背景分远山、中景、近树三层。”，验证时看“远、中、近三层速度不同，比例接近 1:2:4。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“把背景分远山、中景、近树三层。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 远、中、近三层速度不同，比例接近 1:2:4。</li><li><strong>2.</strong> 人物层和背景层分开，没有跟着背景一起滑。</li><li><strong>3.</strong> pan 一遍能看出前景快、远景慢的空间感。</li></ul>

<ul><li>远、中、近三层速度不同，比例接近 1:2:4。</li><li>人物层和背景层分开，没有跟着背景一起滑。</li><li>pan 一遍能看出前景快、远景慢的空间感。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：三层图层做 2 秒推近，前景树叶、人物、背景墙。动作：A 版移动摄影机推近，B 版直接放大图层。通过信号：A 版三层以不同速度移动，边缘始终清晰。失败现象：B 版放大后边缘发软，看不出纵深。下一步：删掉 B 版，按 A 版重做 2 秒。</p>



<figure class="article-photo" data-media-id="photo-animation-ever-glory-publishing-booth-information-desk-and-exi" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-ever-glory-publishing-booth-information-desk-and-exi-400.webp 640w, /assets/media/derived/photo-animation-ever-glory-publishing-booth-information-desk-and-exi-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-ever-glory-publishing-booth-information-desk-and-exi-800.webp" alt="二维运镜：pan 与 multiplane 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="848" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维运镜：pan 与 multiplane。 <span class="media-credit">摄影：玄史生 · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-1-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-1-800.webp" alt="二维运镜：pan 与 multiplane 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维运镜：pan 与 multiplane。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [段落分镜：一场戏怎么排镜头](https://story.tvcn.org/article/sequence-board/)，下游读 [运镜：手持、稳定器、覆盖](https://shoot.tvcn.org/article/deep-camera-move/)，横向读 [二维合成：背景、前景、光](https://animation.tvcn.org/article/2d-compositing/)。

## 参考与延伸阅读

- [S63] [Toon Boom：官方文档](https://docs.toonboom.com/) — 2026-11-26 访问。用于核对「2D 摄影机是“舞台”，不是 3D 场景」一节的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「2D 摄影机不是“放大”，是分层视差」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

