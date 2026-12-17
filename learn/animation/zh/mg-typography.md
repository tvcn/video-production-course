---
id: animation.motion-graphics.mg-typography
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.motion-graphics.mg-typography
translation_status: source
title: 字效：先读清再动
summary: 字效先保证静止时读得清，再决定怎么动；边动边读，阅读速度会掉一半。
slug: mg-typography
aliases:
- mg-typography
canonical_site: animation
canonical_path: /article/mg-typography/
status: published
diagram: /images/diagrams/zh/mg-typography.svg
diagram_alt: 字效：先读清再动的结构示意图。
diagram_caption: 看“先做静止版，手机宽度下读清”和“再做 6 帧入场，只动位置和透明度”两处，核对本页“字效先保证静止时读得清，再决定怎么动”是否在同一次回放里成立；只说有变化不算通过。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [animation.3d.modeling, animation.3d.render, formats.documentary.documentary-template]
sources:
- S59
- S62
test_context: 复核环境：Windows 11；Blender 4.x / After Effects 2025 公开流程；不声称所有版本一致。
known_failures: 已知失败：插件/版本差异导致绑定或渲染失败；字体授权与素材版权需单独核对。
verified: 2026-11-22
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>文字动画最容易犯的错，是每个字飞入、旋转、变形，观众读不完。先保一行字停留足够时间，再做入场；入场不超过 0.3 秒，停留至少 1.5 秒。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="mg-typography-core">
  <img src="/images/diagrams/zh/mg-typography.svg" alt="字效：先读清再动的结构示意图。">
  <figcaption>看“先做静止版，手机宽度下读清”和“再做 6 帧入场，只动位置和透明度”两处，核对本页“字效先保证静止时读得清，再决定怎么动”是否在同一次回放里成立；只说有变化不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-mg-typography-deep-check">
  <img src="/images/diagrams/zh/animation-mg-typography-check-zh.svg" width="1280" height="720" alt="字效：先读清再动 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先做静止版；再做 6 帧入场。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：一行只用一个动作：淡入、上移或遮罩，不要同时加三种。

结论：字效先保证静止时读得清，再决定怎么动；边动边读，阅读速度会掉一半。

<p><strong>字体动画先保“可读”，再保“好看”</strong></p>
<p>一行只用一个动作：淡入、上移或遮罩，不要同时加三种。</p>

<p><strong>MG 字体：先定网格，再做动画</strong></p>
<p>字体动画看起来乱，通常不是动画问题，是排版没有网格。先定基线、字距和安全区，再让字动；没有网格，动得越多越乱。</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>先定</th><th>数值</th><th>作用</th></tr></thead><tbody>
<tr><td>基线网格</td><td>按画面高度 8–12 等分</td><td>多行字对齐</td></tr>
<tr><td>字距</td><td>中文 0，英文 -2% 至 +2%</td><td>避免过松或挤</td></tr>
<tr><td>安全区</td><td>竖屏上下各留 12%</td><td>平台 UI 不挡字</td></tr>
<tr><td>字重</td><td>最多 2 种</td><td>层级清楚</td></tr>
</tbody></table></div>
<h3>项目级检查</h3>
<ol><li>字体授权先查商用范围；标题字和正文字分开授权，不要默认“下载就能用”。</li><li>动画只做 2–3 种运动：位移、遮罩、字重变化；不要每个字都飞。</li><li>中英混排时，英文用中文基线的 80%–90% 字号，视觉才齐。</li><li>输出前在手机尺寸看一遍，最小字号不小于 24px（按 1080 宽）。</li></ol>
<p>如果客户要求“所有字都动”，先给一条 5 秒样片；动效过多时，信息会被动画吃掉。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先做静止版，手机宽度下读清；再做 6 帧入场，只动位置和透明度，别同时旋转、缩放、发光 | 字体不是装饰画。可读性优先：对比、字号、行距；风格化字体用在标题，不要用在长句 |
| 现场条件 | 现场做法：先做静止版，手机宽度下读清 | 别用白闪和推拉当万能转场；字没读清，动效再花也白费 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>字体不是装饰画。可读性优先：对比、字号、行距；风格化字体用在标题，不要用在长句。</p>

## 怎么做

<p>先做静止版，手机宽度下读清；再做 6 帧入场，只动位置和透明度，别同时旋转、缩放、发光。</p>

<ol><li>先做静止版，手机宽度下读清。</li><li>再做 6 帧入场，只动位置和透明度。</li><li>不要同时旋转、缩放、发光，先保信息。</li></ol>

## 完整例子

条件：Windows 11；Blender 4.x / After Effects 2025 公开流程；不声称所有版本一致。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先做静止版，手机宽度下读清 | 静止版在手机宽度下能读清，最长一行不出画。 |
| 2 | 再做 6 帧入场，只动位置和透明度 | 入场只动了位置和透明度，没有同时旋转缩放。 |
| 3 | 不要同时旋转、缩放、发光，先保信息 | 静音看一遍，能说出信息出现的顺序。 |

复算：先做静止版在手机宽度读清，再补 6 帧入场只动位置与透明度；24 fps 下静音看 1 遍，信息顺序能说出且最长一行不出画。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 字体不是装饰画。可读性优先：对比、字号、行距 | 先做静止版，手机宽度下读清。 | 再做 6 帧入场，只动位置和透明度。 | 静止版在手机宽度下能读清，最长一行不出画。 |
| 别用白闪和推拉当万能转场；字没读清，动效再花也白费。 | 不要同时旋转、缩放、发光，先保信息。 | 只做到“静止版在手机宽度下能读清 | 入场只动了位置和透明度，没有同时旋转缩放。 |
| 字效先保证静止时读得清 | 一行只用一个动作：淡入、上移或遮罩，不要同时加三种。 | 别用白闪和推拉当万能转场；字没读清，动效再花也白费。 | 静音看一遍，能说出信息出现的顺序。 |

## 失败与修复

<p>别用白闪和推拉当万能转场；字没读清，动效再花也白费。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“静止版在手机宽度下能读清，最长一行不出画”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“入场只动了位置和透明度，没有同时旋转缩放”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用白闪和推拉当万能转场；字没读清，动效再花也白费。</li></ul>

## 可复用产出

<a href="../../assets/templates/mg-typography-record.zh.md" download>下载字效：先读清再动工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“字体不是装饰画。可读性优先：对比、字号、行距”，优先动作是“先做静止版，手机宽度下读清。”，验证时看“静止版在手机宽度下能读清，最长一行不出画。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“先做静止版，手机宽度下读清。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 静止版在手机宽度下能读清，最长一行不出画。</li><li><strong>2.</strong> 入场只动了位置和透明度，没有同时旋转缩放。</li><li><strong>3.</strong> 静音看一遍，能说出信息出现的顺序。</li></ul>

<ul><li>静止版在手机宽度下能读清，最长一行不出画。</li><li>入场只动了位置和透明度，没有同时旋转缩放。</li><li>静音看一遍，能说出信息出现的顺序。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>条件：一行 8 个字。动作：只用一个动作，淡入、上移或遮罩三选一。通过信号：静止帧能一眼读清整行。失败现象：三种动作一起加，边动边读速度掉一半。下一步：删到只剩一个动作，回放 2 秒确认可读。</p>

<figure class="article-photo" data-media-id="photo-animation-ticaf-infomation-desk-20210207a" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-ticaf-infomation-desk-20210207a-400.webp 640w, /assets/media/derived/photo-animation-ticaf-infomation-desk-20210207a-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-ticaf-infomation-desk-20210207a-800.webp" alt="字效：先读清再动 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：字效：先读清再动。 <span class="media-credit">摄影：Solomon203 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [媒介素养：一条视频的五个问题](https://context.tvcn.org/article/media-literacy/)，下游读 [片头字：先读清，再谈酷](https://post.tvcn.org/article/title-design/)，横向读 [动效节奏：音乐点与帧](https://animation.tvcn.org/article/mg-rhythm/)。

## 参考与延伸阅读

- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「MG 字体：先定网格，再做动画」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「字体动画先保“可读”，再保“好看”」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
<!-- SOURCES_END -->

