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
diagram_caption: 看“先 50% 分辨率、低采样看噪点分布”和“把灯光采样和材质采样分开调”两处，核对本页“渲染先看采样和噪点，再看分辨率”是否在同一次回放里成立；只说有变化不算通过。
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
---
<!-- DEEP_DIVE_START -->
<p>确认时间线帧率、分辨率、色彩空间和音频采样率；渲染设置必须与交付表一致。不要一边改时间线一边渲染，出来的文件对不上。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="render-core">
  <img src="/images/diagrams/zh/render.svg" alt="渲染：采样与噪点的结构示意图。">
  <figcaption>看“先 50% 分辨率、低采样看噪点分布”和“把灯光采样和材质采样分开调”两处，核对本页“渲染先看采样和噪点，再看分辨率”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-render-deep-check">
  <img src="/images/diagrams/zh/animation-render-check-zh.svg" width="1280" height="720" alt="渲染：采样与噪点 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先 50% 分辨率、低采样看噪点；把灯光采样和材质采样分开调。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：渲染后抽三个点回放：开头、中间动作、结尾字幕

结论：渲染先看采样和噪点，再看分辨率；噪点没压住，4K 也只是更大的脏。

<p><strong>渲染前先锁时间线，再锁设置</strong></p>
<p>渲染后抽三个点回放：开头、中间动作、结尾字幕；检查黑帧、静帧、断音和字幕溢出。文件大小和时长也要对。</p>

<p><strong>渲染：先锁采样，再谈降噪</strong></p>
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

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先 50% 分辨率、低采样看噪点分布；把灯光采样和材质采样分开调，别只加总采样 | 渲染不是交付。渲染通过只说明文件生成成功，不说明内容正确；QC 仍要单独做 |
| 现场条件 | 现场做法：先 50% 分辨率、低采样看噪点分布 | 别用总采样硬压噪点；找不到来源，时间全烧在渲染上 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>渲染不是交付。渲染通过只说明文件生成成功，不说明内容正确；QC 仍要单独做。</p>

## 怎么做

<p>先 50% 分辨率、低采样看噪点分布；把灯光采样和材质采样分开调，别只加总采样。</p>

<ol><li>先 50% 分辨率、低采样看噪点分布。</li><li>把灯光采样和材质采样分开调。</li><li>不要只加总采样，先找出噪点来自哪一项。</li></ol>

## 完整例子

条件：渲染先看采样和噪点

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先 50% 分辨率、低采样看噪点分布 | 50% 低采样下能看出噪点集中在灯光还是材质。 |
| 2 | 把灯光采样和材质采样分开调 | 灯光采样和材质采样分开调整过。 |
| 3 | 不要只加总采样，先找出噪点来自哪一项 | 最终噪点来自具体一项，不是靠无脑拉高总采样。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、50、50、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 渲染不是交付。渲染通过只说明文件生成成功，不说明内容正确 | 先 50% 分辨率、低采样看噪点分布。 | 把灯光采样和材质采样分开调。 | 50% 低采样下能看出噪点集中在灯光还是材质。 |
| 别用总采样硬压噪点；找不到来源，时间全烧在渲染上。 | 不要只加总采样，先找出噪点来自哪一项。 | 只做到“50% 低采样下能看出噪点集中在灯光还是材质”的形式，换一个机位或场景就重现不了 | 灯光采样和材质采样分开调整过。 |
| 渲染先看采样和噪点 | 渲染后抽三个点回放：开头、中间动作、结尾字幕 | 别用总采样硬压噪点；找不到来源，时间全烧在渲染上。 | 最终噪点来自具体一项，不是靠无脑拉高总采样。 |

## 失败与修复

<p>别用总采样硬压噪点；找不到来源，时间全烧在渲染上。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“50% 低采样下能看出噪点集中在灯光还是材质”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“灯光采样和材质采样分开调整过”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用总采样硬压噪点；找不到来源，时间全烧在渲染上。</li></ul>

## 可复用产出

<a href="../../assets/templates/render-record.zh.md" download>下载渲染：采样与噪点工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“渲染不是交付。渲染通过只说明文件生成成功，不说明内容正确”，优先动作是“先 50% 分辨率、低采样看噪点分布。”，验证时看“50% 低采样下能看出噪点集中在灯光还是材质。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“先 50% 分辨率、低采样看噪点分布。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 50% 低采样下能看出噪点集中在灯光还是材质。</li><li><strong>2.</strong> 灯光采样和材质采样分开调整过。</li><li><strong>3.</strong> 最终噪点来自具体一项，不是靠无脑拉高总采样。</li></ul>

<ul><li>50% 低采样下能看出噪点集中在灯光还是材质。</li><li>灯光采样和材质采样分开调整过。</li><li>最终噪点来自具体一项，不是靠无脑拉高总采样。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：一条已锁定的时间线。动作：先锁采样压噪点，再定分辨率，渲染后抽开头、中间动作、结尾字幕三点回放。通过信号：三点回放噪点一致、字幕清晰。失败现象：噪点没压住，4K 只是更大的脏画面。下一步：回到采样设置，先降噪再重渲染。</p>

<figure class="article-photo" data-media-id="photo-animation-kyoto-animation-studio-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-kyoto-animation-studio-1-400.webp 640w, /assets/media/derived/photo-animation-kyoto-animation-studio-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-kyoto-animation-studio-1-800.webp" alt="渲染：采样与噪点 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：渲染：采样与噪点。 <span class="media-credit">摄影：Mike Hattsu · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [给演员调整：只给动词，不给形容词](https://story.tvcn.org/article/actor-adjustment/)，下游读 [低照度拍摄：噪点、快门与实用光](https://shoot.tvcn.org/article/deep-low-light/)，横向读 [Blockout：先定比例和机位](https://animation.tvcn.org/article/blockout/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「渲染前先锁时间线，再锁设置」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「渲染：先锁采样，再谈降噪」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
<!-- SOURCES_END -->

