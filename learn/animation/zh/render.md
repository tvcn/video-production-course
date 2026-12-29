---
id: animation.3d.render
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.3d.render
translation_status: source
title: 渲染：采样与噪点
summary: 渲染先看采样和噪点，再看分辨率；噪点没压住，4K 也只是更大的脏。
slug: render
aliases:
- render
canonical_site: animation
canonical_path: /article/render/
status: published
diagram: /images/diagrams/zh/render.svg
diagram_alt: 渲染：采样与噪点的结构示意图。
diagram_caption: 看“先 50% 分辨率、低采样看噪点分布”和“把灯光采样和材质采样分开调”两处；把这两处放进“渲染：采样与噪点”的验收表，确认同时成立再勾选通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.rigging, animation.2d.run-cycle, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>确认时间线帧率、分辨率、色彩空间和音频采样率；渲染设置必须与交付表一致。不要一边改时间线一边渲染，出来的文件对不上。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="render-core">
  <img src="/images/diagrams/zh/render.svg" alt="渲染：采样与噪点的结构示意图。">
  <figcaption>看“先 50% 分辨率、低采样看噪点分布”和“把灯光采样和材质采样分开调”两处；把这两处放进“渲染：采样与噪点”的验收表，确认同时成立再勾选通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-render-deep-check">
  <img src="/images/diagrams/zh/animation-render-check-zh.svg" width="1280" height="720" alt="渲染：采样与噪点 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>渲染先看采样和噪点，再看分辨率；噪点没压住，4K 也只是更大的脏。</strong></p>

## 渲染前先锁时间线，再锁设置

<p>渲染后抽三个点回放：开头、中间动作、结尾字幕；检查黑帧、静帧、断音和字幕溢出。文件大小和时长也要对。</p>

## 渲染：先锁采样，再谈降噪

<p>渲染噪声不是靠降噪“抹”掉的。采样不够，降噪会把细节一起抹平；采样够，降噪只是最后 10%。先把采样和光线反弹调到稳定，再用降噪收尾。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>参数</th><th>先调</th><th>症状</th></tr></thead><tbody>
<tr><td>采样</td><td>从 64 起，逐级加倍</td><td>暗部噪点、边缘闪烁</td></tr>
<tr><td>反弹</td><td>3–4 次，按场景复杂度</td><td>暗部死黑或过亮</td></tr>
<tr><td>降噪</td><td>最后开，保留细节</td><td>皮肤像塑料、纹理消失</td></tr>
<tr><td>输出</td><td>EXR 多通道</td><td>后期无法单独调光</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>先渲一张 50% 分辨率测试，确认构图、材质和灯；不要直接等 4K。</li><li>把采样翻倍，噪点应明显下降；如果没变，问题在灯光或材质，不在采样。</li><li>降噪前后各存一版，比较毛孔、布料纹理和头发；降噪吃细节就降强度。</li><li>输出 EXR 带 Beauty、Light、Reflection、Depth；交付 MP4 之外，保留可调版本。</li></ol>
<p>渲染农场排队时，先提交低采样预览占位，确认镜头再接高采样；不要用最终参数试错。</p>

## 适用范围与边界

<p>渲染不是交付。渲染通过只说明文件生成成功，不说明内容正确；QC 仍要单独做。</p>
<ul><li>别用总采样硬压噪点；找不到来源，时间全烧在渲染上</li></ul>

## 操作步骤

<ol><li>先 50% 分辨率、低采样看噪点分布。</li><li>把灯光采样和材质采样分开调。</li><li>不要只加总采样，先找出噪点来自哪一项。</li></ol>

## 常见错误

<p>「50% 低采样下能看出噪点集中在灯光还是材质」这一项最容易被忽略，也是最常见的错误。若检查失败，先回到对应步骤找出原因，不要靠后期遮掩。</p>

## 完整例子

<p>教学假设：5 秒三维镜头。先用 50% 分辨率和低采样渲染看噪点分布；分别调灯光采样和材质采样；若噪点集中在暗部，先查间接光反弹而非盲目加总采样，稳定后再降噪收尾。</p>

## 可复用产出

<a href="../../assets/templates/render-record.zh.md" download>下载渲染：采样与噪点工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 50% 低采样下能看出噪点集中在灯光还是材质。 | 通过/不通过，记日期 |
| 检查 2 | 灯光采样和材质采样分开调整过。 | 通过/不通过，记日期 |
| 检查 3 | 最终噪点来自具体一项，不是靠无脑拉高总采样。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「渲染前先锁时间线，再锁设置」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「渲染：先锁采样，再谈降噪」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
