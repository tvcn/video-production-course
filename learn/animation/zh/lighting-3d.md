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
diagram_caption: 看“先关 HDRI，只用主光看形体”和“再加补光和轮廓光”两处，核对本页“三维灯光先用主光、补光、轮廓光定结构，再用 HDRI 补环境”是否在同一次回放里成立；只说有变化不算通过。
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
---
<!-- DEEP_DIVE_START -->
<p>三维灯光不是把场景照亮。先定一个主光方向，让影子说明空间；再用环境光和补光控制反差。材质再真，光位错了也会像贴图。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="lighting-3d-core">
  <img src="/images/diagrams/zh/lighting-3d.svg" alt="三维灯光：三点与 HDRI的结构示意图。">
  <figcaption>看“先关 HDRI，只用主光看形体”和“再加补光和轮廓光”两处，核对本页“三维灯光先用主光、补光、轮廓光定结构，再用 HDRI 补环境”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-lighting-3d-deep-check">
  <img src="/images/diagrams/zh/animation-lighting-3d-check-zh.svg" width="1280" height="720" alt="三维灯光：三点与 HDRI 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先关 HDRI；再加补光和轮廓光。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：每加一盏灯，问它替代了现实里的什么光源

结论：三维灯光先用主光、补光、轮廓光定结构，再用 HDRI 补环境；顺序反了，空间会平。

<p><strong>3D 灯光先定“主光方向”，再谈材质</strong></p>
<p>每加一盏灯，问它替代了现实里的什么光源；答不出，就删。灯光层要能单独关闭，方便对比。</p>

<p><strong>三维灯光：先定主光，再谈氛围</strong></p>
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

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先关 HDRI，只用主光看形体；再加补光、轮廓光；最后开 HDRI 到 20% 到 30% 补环境 | HDRI 不是万能。室内、夜景和强方向光需要手动补灯；只靠环境贴图，画面会平、影子会散 |
| 现场条件 | 现场做法：先关 HDRI，只用主光看形体 | 别一上来就开 HDRI；环境光一盖，形体就看不清了 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>HDRI 不是万能。室内、夜景和强方向光需要手动补灯；只靠环境贴图，画面会平、影子会散。</p>

## 怎么做

<p>先关 HDRI，只用主光看形体；再加补光、轮廓光；最后开 HDRI 到 20% 到 30% 补环境。</p>

<ol><li>先关 HDRI，只用主光看形体。</li><li>再加补光和轮廓光。</li><li>最后开 HDRI 到 20% 到 30% 补环境。</li></ol>

## 完整例子

条件：三维灯光先用主光、补光、轮廓光定结构

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先关 HDRI，只用主光看形体 | 关 HDRI 时，主光已经能把形体打出来。 |
| 2 | 再加补光和轮廓光 | 补光和轮廓光各司其职，没有把主光打平。 |
| 3 | 最后开 HDRI 到 20% 到 30% 补环境 | HDRI 只占 20% 到 30%，没有抢走主光。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3、20、30、20 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| HDRI 不是万能。室内、夜景和强方向光需要手动补灯 | 先关 HDRI，只用主光看形体。 | 再加补光和轮廓光。 | 关 HDRI 时，主光已经能把形体打出来。 |
| 别一上来就开 HDRI；环境光一盖，形体就看不清了。 | 最后开 HDRI 到 20% 到 30% 补环境。 | 只做到“关 HDRI 时 | 补光和轮廓光各司其职，没有把主光打平。 |
| 三维灯光先用主光、补光、轮廓光定结构 | 每加一盏灯，问它替代了现实里的什么光源 | 别一上来就开 HDRI；环境光一盖，形体就看不清了。 | HDRI 只占 20% 到 30%，没有抢走主光。 |

## 失败与修复

<p>别一上来就开 HDRI；环境光一盖，形体就看不清了。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“关 HDRI 时，主光已经能把形体打出来”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“补光和轮廓光各司其职，没有把主光打平”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别一上来就开 HDRI；环境光一盖，形体就看不清了。</li></ul>

## 可复用产出

<a href="../../assets/templates/lighting-3d-record.zh.md" download>下载三维灯光：三点与 HDRI工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“HDRI 不是万能。室内、夜景和强方向光需要手动补灯”，优先动作是“先关 HDRI，只用主光看形体。”，验证时看“关 HDRI 时，主光已经能把形体打出来。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“先关 HDRI，只用主光看形体。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 关 HDRI 时，主光已经能把形体打出来。</li><li><strong>2.</strong> 补光和轮廓光各司其职，没有把主光打平。</li><li><strong>3.</strong> HDRI 只占 20% 到 30%，没有抢走主光。</li></ul>

<ul><li>关 HDRI 时，主光已经能把形体打出来。</li><li>补光和轮廓光各司其职，没有把主光打平。</li><li>HDRI 只占 20% 到 30%，没有抢走主光。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：一个球和一间空场景。动作：依次加主光、补光、轮廓光，每加一盏问它替代现实里的什么光源。通过信号：三步后球体有明确主光方向和轮廓。失败现象：顺序反了，先铺 HDRI 再补灯，空间会平。下一步：关掉环境光，先定主光方向再加补光。</p>



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-16" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-16-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-16-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-16-800.webp" alt="三维灯光：三点与 HDRI 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：三维灯光：三点与 HDRI。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-9" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-9-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-9-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-9-800.webp" alt="三维灯光：三点与 HDRI 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：三维灯光：三点与 HDRI。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [产品案例：一句卖点与六个镜头](https://tvcn.org/article/case-brand-product-composite/)，下游读 [灯光风格：柔、硬、自然](https://shoot.tvcn.org/article/lighting-style/)，横向读 [建模：面数与轮廓](https://animation.tvcn.org/article/modeling/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「3D 灯光先定“主光方向”，再谈材质」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「三维灯光：先定主光，再谈氛围」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

