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
diagram_caption: 看“背景、角色、前景、光效分四层”和“每层单独调色，别把影子画在角色层”两处；复测“二维合成：背景、前景、光”时逐项对照这两处，别用“看起来差不多”代替结果。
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

content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>二维合成最容易露馅的是线宽和颜色不一致。先统一线稿粗细、抗锯齿和色阶，再谈光影；每个图层单独调，不要全局加滤镜。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="2d-compositing-core">
  <img src="/images/diagrams/zh/2d-compositing.svg" alt="二维合成：背景、前景、光的结构示意图。">
  <figcaption>看“背景、角色、前景、光效分四层”和“每层单独调色，别把影子画在角色层”两处；复测“二维合成：背景、前景、光”时逐项对照这两处，别用“看起来差不多”代替结果。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-2d-compositing-deep-check">
  <img src="/images/diagrams/zh/animation-2d-compositing-check-zh.svg" width="1280" height="720" alt="二维合成：背景、前景、光 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>二维合成把背景、人物、光效分层；全压在一张图里，改一个动作就要重画全部。</strong></p>

## 合成先对齐“线”和“色”

<p>用一张对比图检查：前景和背景的黑色是否一样黑、白色是否一样白；不一样，观众会觉得贴上去。</p>

## 二维合成：先修边，再调色，最后加光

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

## 适用范围与边界

<p>合成不是加特效。特效再多，线和对不齐仍然假；先把基础层对齐。</p>
<ul><li>别把所有东西画在一层；改一笔就要重画全图</li></ul>

## 操作步骤

<ol><li>背景、角色、前景、光效分四层。</li><li>每层单独调色，别把影子画在角色层。</li><li>合成时先对位置，再对光和影。</li></ol>

## 完整例子

<p>教学假设：8 秒角色走进房间。背景、角色、前景、光效分四层，影子放独立层，每层单独调色；合成先对位置再对光和影；交付前请同事看 10 秒并指出哪里发浮，若指出接缝就回对应层修。</p>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 背景、角色、前景、光效四层分开，文件结构清楚。 | 通过/不通过，记日期 |
| 检查 2 | 影子在独立层，没有画死在角色身上。 | 通过/不通过，记日期 |
| 检查 3 | 改角色动作时只动角色层，背景和光效不用重画。 | 通过/不通过，记日期 |

## 可复用产出

<a href="../../assets/templates/2d-compositing-record.zh.md" download>下载2d compositing工作记录模板（Markdown）</a>

<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-corona-virus-fa" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-fa-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-corona-virus-fa-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-corona-virus-fa-800.webp" alt="二维合成：背景、前景、光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维合成：背景、前景、光。 <span class="media-credit">摄影：File:3D medical animation corona virus.jpg: https://www.scientificanimations.com derivative work: 4nn1l2 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-11" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-11-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-11-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-11-800.webp" alt="二维合成：背景、前景、光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：二维合成：背景、前景、光。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S63] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「二维合成：先修边，再调色，最后加光」一节的术语/方法/规则（Toon Boom 官方文档，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「合成先对齐“线”和“色”」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
