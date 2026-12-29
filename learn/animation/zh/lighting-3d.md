---
id: animation.3d.lighting-3d
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.3d.lighting-3d
translation_status: source
title: 三维灯光：三点与 HDRI
summary: 三维灯光先用主光、补光、轮廓光定结构，再用 HDRI 补环境；顺序反了，空间会平。
slug: lighting-3d
aliases:
- lighting-3d
canonical_site: animation
canonical_path: /article/lighting-3d/
status: published
diagram: /images/diagrams/zh/lighting-3d.svg
diagram_alt: 三维灯光：三点与 HDRI的结构示意图。
diagram_caption: 看“先关 HDRI，只用主光看形体”和“再加补光和轮廓光”两处；在“三维灯光：三点与 HDRI”的回放里分别核对这两处，出现偏差就按对应步骤修正后重测。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.2d.loop-cycle, animation.3d.materials, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>三维灯光不是把场景照亮。先定一个主光方向，让影子说明空间；再用环境光和补光控制反差。材质再真，光位错了也会像贴图。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="lighting-3d-core">
  <img src="/images/diagrams/zh/lighting-3d.svg" alt="三维灯光：三点与 HDRI的结构示意图。">
  <figcaption>看“先关 HDRI，只用主光看形体”和“再加补光和轮廓光”两处；在“三维灯光：三点与 HDRI”的回放里分别核对这两处，出现偏差就按对应步骤修正后重测。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-lighting-3d-deep-check">
  <img src="/images/diagrams/zh/animation-lighting-3d-check-zh.svg" width="1280" height="720" alt="三维灯光：三点与 HDRI 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>三维灯光先用主光、补光、轮廓光定结构，再用 HDRI 补环境；顺序反了，空间会平。</strong></p>

## 3D 灯光先定“主光方向”，再谈材质

<p>每加一盏灯，问它替代了现实里的什么光源；答不出，就删。灯光层要能单独关闭，方便对比。</p>

## 三维灯光：先定主光，再谈氛围

<p>三维灯光最常见的错误是“先加 atmosphere，再补主光”。体积雾、辉光和景深会把方向感吃掉。顺序应该是：主光 → 补光 → 轮廓 → 环境 → 氛围。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>层</th><th>作用</th><th>检查</th></tr></thead><tbody>
<tr><td>主光</td><td>决定时间与方向</td><td>阴影是否朝同一方向</td></tr>
<tr><td>补光</td><td>控制反差</td><td>暗部是否有细节但不发灰</td></tr>
<tr><td>轮廓</td><td>分离主体与背景</td><td>边缘是否过曝</td></tr>
<tr><td>环境</td><td>提供反射与天光</td><td>HDRI 是否与场景匹配</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>先关掉所有氛围层，只留主光看剪影；剪影不成立，氛围救不了。</li><li>用同一套灯光 rig 覆盖所有镜头，单镜头特殊灯要记录原因。</li><li>反射和折射单独渲一层，后期可调；全部烘进 beauty 会锁死。</li><li>输出前看10% 灰和肤色，不看“亮不亮”；曝光以中间调为准。</li></ol>
<p>如果渲染时间不够，先减氛围层，不要减主光采样；主光噪声会毁掉整个镜头。</p>

## 适用范围与边界

<p>HDRI 不是万能。室内、夜景和强方向光需要手动补灯；只靠环境贴图，画面会平、影子会散。</p>
<ul><li>别一上来就开 HDRI；环境光一盖，形体就看不清了</li></ul>

## 操作步骤

<ol><li>先关 HDRI，只用主光看形体。</li><li>再加补光和轮廓光。</li><li>最后开 HDRI 到 20% 到 30% 补环境。</li></ol>

## 常见错误

<p>「关 HDRI 时，主光已经能把形体打出来」若只当成可做可不做的步骤，问题常会留到交付才暴露。发现检查失败就停下返工，不要继续往后做。</p>

## 完整例子

<p>教学假设：15 秒三维角色镜头。先关 HDRI，只用主光看形体；再加轮廓光和 1:2 补光；最后把 HDRI 开到 25% 补环境；回放若角色像贴纸，就把 HDRI 降回 10% 再查主光方向。</p>

## 可复用产出

<a href="../../assets/templates/lighting-3d-record.zh.md" download>下载三维灯光：三点与 HDRI工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 关 HDRI 时，主光已经能把形体打出来。 | 通过/不通过，记日期 |
| 检查 2 | 补光和轮廓光各司其职，没有把主光打平。 | 通过/不通过，记日期 |
| 检查 3 | HDRI 只占 20% 到 30%，没有抢走主光。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「3D 灯光先定“主光方向”，再谈材质」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「三维灯光：先定主光，再谈氛围」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
