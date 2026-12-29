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
diagram_caption: 看“先看剪影：把模型全黑渲染”和“轮廓能认出角色再细分”两处；把这两处放进“建模：面数与轮廓”的验收表，确认同时成立再勾选通过。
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
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
---
<p>先看剪影：把模型填成纯黑，还能认出角色吗？再看厚度：边缘有没有倒角、关节有没有体积。剪影不对，细节再多也认不出。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="modeling-core">
  <img src="/images/diagrams/zh/modeling.svg" alt="建模：面数与轮廓的结构示意图。">
  <figcaption>看“先看剪影：把模型全黑渲染”和“轮廓能认出角色再细分”两处；把这两处放进“建模：面数与轮廓”的验收表，确认同时成立再勾选通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-modeling-deep-check">
  <img src="/images/diagrams/zh/animation-modeling-check-zh.svg" width="1280" height="720" alt="建模：面数与轮廓 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>建模先看轮廓，再看面数；轮廓不对，细分再多也不像。</strong></p>

## 建模先保“剪影”和“厚度”

<p>从大块面开始，逐步加边；不要一上来做毛孔。每加一次细节，退回剪影检查。</p>

## 建模：先剪影，再拓扑，最后 UV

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

## 适用范围与边界

<p>面数不是精度。该圆的地方圆、该硬的地方硬；面数堆在看不见的地方，只会拖慢渲染。</p>
<ul><li>别用细分救轮廓；剪影不对，面数再多也不像</li></ul>

## 操作步骤

<ol><li>先看剪影：把模型全黑渲染。</li><li>轮廓能认出角色再细分。</li><li>面数按镜头距离分配，近景多、远景少。</li></ol>

## 常见错误

<p>若「全黑剪影能认出角色，不靠颜色和纹理」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：2 秒远景角色模型。先用全黑剪影渲染看轮廓；能一眼认出弓背老人后再细分；按镜头距离删掉远景看不见的面，把面数留给近景脸部。</p>

## 可复用产出

<a href="../../assets/templates/modeling-record.zh.md" download>下载建模：面数与轮廓工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 全黑剪影能认出角色，不靠颜色和纹理。 | 通过/不通过，记日期 |
| 检查 2 | 轮廓确认后才细分，没有先堆面数。 | 通过/不通过，记日期 |
| 检查 3 | 近景面数高于远景，预算按镜头距离分配。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「建模先保“剪影”和“厚度”」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「建模：先剪影，再拓扑，最后 UV」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
