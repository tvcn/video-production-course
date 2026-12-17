---
id: animation.3d.modeling
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.3d.modeling
translation_status: source
title: 建模：面数与轮廓
summary: 建模先看轮廓，再看面数；轮廓不对，细分再多也不像。
slug: modeling
aliases:
- modeling
canonical_site: animation
canonical_path: /article/modeling/
status: published
diagram: /images/diagrams/zh/modeling.svg
diagram_alt: 建模：面数与轮廓的结构示意图。
diagram_caption: 看“先看剪影：把模型全黑渲染”和“轮廓能认出角色再细分”两处，核对本页“建模先看轮廓，再看面数”是否在同一次回放里成立；只说有变化不算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.render, animation.3d.rigging, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S63
---
<!-- DEEP_DIVE_START -->
<p>先看剪影：把模型填成纯黑，还能认出角色吗？再看厚度：边缘有没有倒角、关节有没有体积。剪影不对，细节再多也认不出。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="modeling-core">
  <img src="/images/diagrams/zh/modeling.svg" alt="建模：面数与轮廓的结构示意图。">
  <figcaption>看“先看剪影：把模型全黑渲染”和“轮廓能认出角色再细分”两处，核对本页“建模先看轮廓，再看面数”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-modeling-deep-check">
  <img src="/images/diagrams/zh/animation-modeling-check-zh.svg" width="1280" height="720" alt="建模：面数与轮廓 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先看剪影；轮廓能认出角色再细分。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：从大块面开始，逐步加边

结论：建模先看轮廓，再看面数；轮廓不对，细分再多也不像。

<p><strong>建模先保“剪影”和“厚度”</strong></p>
<p>从大块面开始，逐步加边；不要一上来做毛孔。每加一次细节，退回剪影检查。</p>

<p><strong>建模：先剪影，再拓扑，最后 UV</strong></p>
<p>模型的第一验收标准不是“面数”，是剪影。把模型放进纯黑背景，如果轮廓不能说明它是什么，拓扑再干净也没用。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>阶段</th><th>检查</th><th>返工代价</th></tr></thead><tbody>
<tr><td>剪影</td><td>正面/侧面/背面各看一次</td><td>低，改大型</td></tr>
<tr><td>拓扑</td><td>关节环线、弯曲测试</td><td>中，重布线</td></tr>
<tr><td>UV</td><td>接缝位置、纹理密度</td><td>高，重展 UV</td></tr>
<tr><td>细节</td><td>倒角、磨损、凹凸</td><td>最高，烘培后才发现</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>先做 blockout，确认比例和镜头关系，再进拓扑；不要在错误比例上雕细节。</li><li>关节处至少 3 圈环线，肘、膝、肩单独测试弯曲，不靠平滑修改器硬撑。</li><li>UV 接缝藏在不显眼的位置，纹理密度用棋盘格统一；一个模型多个 UV 集要命名。</li><li>倒角放在最后，但不要晚于烘培；烘培后再加倒角，法线会对不上。</li></ol>
<p>如果模型只出现 2 秒且不特写，不要做全流程高模；用中模 + 法线贴图，把时间给镜头。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先看剪影：把模型全黑渲染，轮廓能认出角色再细分；面数按镜头距离分配 | 面数不是精度。该圆的地方圆、该硬的地方硬；面数堆在看不见的地方，只会拖慢渲染 |
| 现场条件 | 现场做法：先看剪影：把模型全黑渲染 | 别用细分救轮廓；剪影不对，面数再多也不像 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>面数不是精度。该圆的地方圆、该硬的地方硬；面数堆在看不见的地方，只会拖慢渲染。</p>

## 怎么做

<p>先看剪影：把模型全黑渲染，轮廓能认出角色再细分；面数按镜头距离分配。</p>

<ol><li>先看剪影：把模型全黑渲染。</li><li>轮廓能认出角色再细分。</li><li>面数按镜头距离分配，近景多、远景少。</li></ol>

## 完整例子

条件：建模先看轮廓

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先看剪影：把模型全黑渲染 | 全黑剪影能认出角色，不靠颜色和纹理。 |
| 2 | 轮廓能认出角色再细分 | 轮廓确认后才细分，没有先堆面数。 |
| 3 | 面数按镜头距离分配，近景多、远景少 | 近景面数高于远景，预算按镜头距离分配。 |

复算：24 fps 场景下先搭 3 圈主要结构，转 1 圈检查轮廓；比例不对先改结构再细分，10 分钟内定形再进入材质。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 面数不是精度。该圆的地方圆、该硬的地方硬 | 先看剪影：把模型全黑渲染。 | 轮廓能认出角色再细分。 | 全黑剪影能认出角色，不靠颜色和纹理。 |
| 别用细分救轮廓；剪影不对，面数再多也不像。 | 面数按镜头距离分配，近景多、远景少。 | 只做到“全黑剪影能认出角色 | 轮廓确认后才细分，没有先堆面数。 |
| 建模先看轮廓 | 从大块面开始，逐步加边 | 别用细分救轮廓；剪影不对，面数再多也不像。 | 近景面数高于远景，预算按镜头距离分配。 |

## 失败与修复

<p>别用细分救轮廓；剪影不对，面数再多也不像。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“全黑剪影能认出角色，不靠颜色和纹理”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“轮廓确认后才细分，没有先堆面数”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用细分救轮廓；剪影不对，面数再多也不像。</li></ul>

## 可复用产出

<a href="../../assets/templates/modeling-record.zh.md" download>下载建模：面数与轮廓工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“面数不是精度。该圆的地方圆、该硬的地方硬”，优先动作是“先看剪影：把模型全黑渲染。”，验证时看“全黑剪影能认出角色，不靠颜色和纹理。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“先看剪影：把模型全黑渲染。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 全黑剪影能认出角色，不靠颜色和纹理。</li><li><strong>2.</strong> 轮廓确认后才细分，没有先堆面数。</li><li><strong>3.</strong> 近景面数高于远景，预算按镜头距离分配。</li></ul>

<ul><li>全黑剪影能认出角色，不靠颜色和纹理。</li><li>轮廓确认后才细分，没有先堆面数。</li><li>近景面数高于远景，预算按镜头距离分配。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：一个角色模型。动作：从大块面起，每加一层边就退回剪影视图检查一次。通过信号：只看剪影能认出角色和厚度。失败现象：一上来做毛孔，细分再多轮廓也不像。下一步：删掉细节层，回大块面重做剪影。</p>

<figure class="article-photo" data-media-id="photo-animation-body-motion-capture" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-body-motion-capture-400.webp 640w, /assets/media/derived/photo-animation-body-motion-capture-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-body-motion-capture-800.webp" alt="建模：面数与轮廓 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="857" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：建模：面数与轮廓。 <span class="media-credit">摄影：Raíssa Ruschel · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [读稿会：只记三个问题](https://story.tvcn.org/article/table-read/)，下游读 [抠像：先抠边缘，再调色](https://post.tvcn.org/article/keying/)，横向读 [Blockout：先定比例和机位](https://animation.tvcn.org/article/blockout/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「建模先保“剪影”和“厚度”」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「建模：先剪影，再拓扑，最后 UV」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

