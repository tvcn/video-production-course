---
id: animation.2d.2d-compositing
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.2d.2d-compositing
translation_status: source
title: 二维合成：背景、前景、光
summary: 二维合成把背景、人物、光效分层；全压在一张图里，改一个动作就要重画全部。
slug: 2d-compositing
aliases:
- 2d-compositing
canonical_site: animation
canonical_path: /article/2d-compositing/
status: published
diagram: /images/diagrams/zh/2d-compositing.svg
diagram_alt: 二维合成：背景、前景、光的结构示意图。
diagram_caption: 看“背景、角色、前景、光效分四层”和“每层单独调色，别把影子画在角色层”两处，核对本页“二维合成把背景、人物、光效分层”是否在同一次回放里成立；只说有变化不算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.3d-pipeline, animation.pipeline.animatic-pipeline, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S63
- S62
- S59

---
<!-- DEEP_DIVE_START -->
<p>二维合成最容易露馅的是线宽和颜色不一致。先统一线稿粗细、抗锯齿和色阶，再谈光影；每个图层单独调，不要全局加滤镜。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="2d-compositing-core">
  <img src="/images/diagrams/zh/2d-compositing.svg" alt="二维合成：背景、前景、光的结构示意图。">
  <figcaption>看“背景、角色、前景、光效分四层”和“每层单独调色，别把影子画在角色层”两处，核对本页“二维合成把背景、人物、光效分层”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-2d-compositing-deep-check">
  <img src="/images/diagrams/zh/animation-2d-compositing-check-zh.svg" width="1280" height="720" alt="二维合成：背景、前景、光 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：背景、角色、前景、光效分四层；每层单独调色。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：用一张对比图检查：前景和背景的黑色是否一样黑

结论：二维合成把背景、人物、光效分层；全压在一张图里，改一个动作就要重画全部。

<p><strong>合成先对齐“线”和“色”</strong></p>
<p>用一张对比图检查：前景和背景的黑色是否一样黑、白色是否一样白；不一样，观众会觉得贴上去。</p>

<p><strong>二维合成：先修边，再调色，最后加光</strong></p>
<p>合成的问题通常不是“效果不够”，而是顺序错了。先调色再修边，会把边缘的颜色差一起放大；先加光再修边，光会盖住接缝。正确顺序是：清理素材 → 修边 → 色彩统一 → 光效 → 输出。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>步骤</th><th>检查</th><th>失败信号</th></tr></thead><tbody>
<tr><td>修边</td><td>1:1 像素看边缘</td><td>白边、黑边、锯齿</td></tr>
<tr><td>色彩</td><td>同一场景的皮肤/天空</td><td>前景比背景偏暖或偏绿</td></tr>
<tr><td>光效</td><td>光源方向一致</td><td>光晕穿过遮挡物</td></tr>
<tr><td>输出</td><td>不同尺寸各看一遍</td><td>小尺寸边缘消失，大尺寸接缝明显</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>把每个元素单独开关，做一张“元素清单”；缺一个影子或接触阴影，画面就浮。</li><li>修边用最小参数，多次轻修，不要一次拉满；拉满会把细节吃掉。</li><li>色彩统一先看中性灰，再看肤色；只靠眼睛在彩色背景上判断会偏。</li><li>光效层放在最上，但要用遮罩挡住前景物体；否则光会穿墙。</li></ol>
<p>交付前让另一个人看 10 秒，只问“哪里浮”。自己盯久了会看不见接缝。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：背景、角色、前景、光效分四层；每层单独调色，别把影子画在角色层 | 合成不是加特效。特效再多，线和对不齐仍然假；先把基础层对齐 |
| 现场条件 | 现场做法：背景、角色、前景、光效分四层 | 别把所有东西画在一层；改一笔就要重画全图 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>合成不是加特效。特效再多，线和对不齐仍然假；先把基础层对齐。</p>

## 怎么做

<p>背景、角色、前景、光效分四层；每层单独调色，别把影子画在角色层。</p>

<ol><li>背景、角色、前景、光效分四层。</li><li>每层单独调色，别把影子画在角色层。</li><li>合成时先对位置，再对光和影。</li></ol>

## 完整例子

条件：二维合成把背景、人物、光效分层；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 背景、角色、前景、光效分四层 | 背景、角色、前景、光效四层分开，文件结构清楚。 |
| 2 | 每层单独调色，别把影子画在角色层 | 影子在独立层，没有画死在角色身上。 |
| 3 | 合成时先对位置，再对光和影 | 改角色动作时只动角色层，背景和光效不用重画。 |

复算：背景、角色、前景、光效分 4 层，每层单独调色；改角色动作时只动 1 层，背景和光效 0 次重画，合成先对位置再对光影。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 合成不是加特效。特效再多，线和对不齐仍然假 | 背景、角色、前景、光效分四层。 | 每层单独调色，别把影子画在角色层。 | 背景、角色、前景、光效四层分开，文件结构清楚。 |
| 别把所有东西画在一层；改一笔就要重画全图。 | 合成时先对位置，再对光和影。 | 只做到“背景、角色、前景、光效四层分开 | 影子在独立层，没有画死在角色身上。 |
| 二维合成把背景、人物、光效分层； | 用一张对比图检查：前景和背景的黑色是否一样黑 | 别把所有东西画在一层；改一笔就要重画全图。 | 改角色动作时只动角色层，背景和光效不用重画。 |

## 失败与修复

<p>别把所有东西画在一层；改一笔就要重画全图。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“背景、角色、前景、光效四层分开，文件结构清楚”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“影子在独立层，没有画死在角色身上”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别把所有东西画在一层；改一笔就要重画全图。</li></ul>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“合成不是加特效。特效再多，线和对不齐仍然假”，优先动作是“背景、角色、前景、光效分四层。”，验证时看“背景、角色、前景、光效四层分开，文件结构清楚。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“背景、角色、前景、光效分四层。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 背景、角色、前景、光效四层分开，文件结构清楚。</li><li><strong>2.</strong> 影子在独立层，没有画死在角色身上。</li><li><strong>3.</strong> 改角色动作时只动角色层，背景和光效不用重画。</li></ul>

<ul><li>背景、角色、前景、光效四层分开，文件结构清楚。</li><li>影子在独立层，没有画死在角色身上。</li><li>改角色动作时只动角色层，背景和光效不用重画。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：一张人物层和一张背景层，人物带投影。动作：对齐线与色，把投影从人物层分到背景层。通过信号：前景与背景的黑色一样黑，接缝处不跳色。失败现象：影子留在角色层，改一个动作就要重画全部。下一步：分层调色，重新叠合对比黑位。</p>

## 可复用产出

<a href="../../assets/templates/2d-compositing-record.zh.md" download>下载2d compositing工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-corona-virus-fa" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-fa-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-corona-virus-fa-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-fa-800.webp" alt="二维合成：背景、前景、光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维合成：背景、前景、光。 <span class="media-credit">摄影：File:3D medical animation corona virus.jpg: https://www.scientificanimations.com derivative work: 4nn1l2 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-11" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-11-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-11-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-11-800.webp" alt="二维合成：背景、前景、光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维合成：背景、前景、光。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [开头太慢](https://tvcn.org/article/method-story-slow/)，下游读 [新闻模板：现场、背景、影响](https://formats.tvcn.org/article/news-template/)，横向读 [二维运镜：pan 与 multiplane](https://animation.tvcn.org/article/2d-camera/)。

## 参考与延伸阅读

- [S63] [Toon Boom：官方文档](https://docs.toonboom.com/) — 2026-11-26 访问。用于核对「二维合成：先修边，再调色，最后加光」一节的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「合成先对齐“线”和“色”」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

