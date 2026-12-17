---
id: post.vfx.rotoscoping
site: post
type: article
lang: zh
route_role: core
translation_key: post.vfx.rotoscoping
translation_status: source
title: 遮罩：一笔一笔跟
summary: 遮罩不是一拉就完，边缘穿过头发、手指、透明物时，只能一帧一帧修。
slug: rotoscoping
aliases:
- rotoscoping
canonical_site: post
canonical_path: /article/rotoscoping/
status: published
diagram: /images/diagrams/zh/rotoscoping.svg
diagram_alt: 遮罩：一笔一笔跟的结构示意图。
diagram_caption: 看“先做 5 帧测试：头发、手指、透明物时，只能一帧一帧修”和“每帧检查边缘，确认遮罩没有吃进主体”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.scopes, shoot.camera.composition]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>转描不是描边。先标关节位置和运动方向，再画外轮廓；关节对了，轮廓才有体积。每 5–10 帧检查一次，漂移就修关键帧。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="rotoscoping-core">
  <img src="/images/diagrams/zh/rotoscoping.svg" alt="遮罩：一笔一笔跟的结构示意图。">
  <figcaption>看“先做 5 帧测试：头发、手指、透明物时，只能一帧一帧修”和“每帧检查边缘，确认遮罩没有吃进主体”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-rotoscoping-deep-check">
  <img src="/images/diagrams/zh/post-rotoscoping-check-zh.svg" width="1280" height="720" alt="遮罩：一笔一笔跟 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先做 5 帧测试；每帧检查边缘。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：边缘要根据画面决定软硬：实拍有运动模糊，转描也要保留一点

结论：遮罩不是一拉就完，边缘穿过头发、手指、透明物时，只能一帧一帧修。

<p><strong>先画“关节”，再画轮廓</strong></p>
<p>边缘要根据画面决定软硬：实拍有运动模糊，转描也要保留一点；全硬边会像剪纸。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先做 5 帧测试：头发、手指、透明物各一；每帧检查边缘，别等 200 帧后才发现漂 | 转描不能替代表演。演员动作不清楚，描得再准也只是复制模糊；先拍清楚动作 |
| 现场条件 | 现场做法：先做 5 帧测试：头发、手指、透明物各一 | 别用一张遮罩盖完整段；边缘一穿，后面每帧都要重做 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>转描不能替代表演。演员动作不清楚，描得再准也只是复制模糊；先拍清楚动作。</p>

## 怎么做

<p>先做 5 帧测试：头发、手指、透明物各一；每帧检查边缘，别等 200 帧后才发现漂。</p>

<ol><li>先做 5 帧测试：头发、手指、透明物各一。</li><li>每帧检查边缘，确认遮罩没有吃进主体。</li><li>通过后再铺满整段，别等 200 帧后才发现漂。</li></ol>

## 完整例子

条件：遮罩不是一拉就完

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先做 5 帧测试：头发、手指、透明物各一 | 五帧测试里头发、手指和透明物边缘都干净。 |
| 2 | 每帧检查边缘，确认遮罩没有吃进主体 | 遮罩没有吃进主体，也没有把背景留在边缘。 |
| 3 | 通过后再铺满整段，别等 200 帧后才发现漂 | 铺满整段后抽三帧复看，没有突然的形变或漂移。 |

复算：先做 5 帧测试覆盖头发、手指、透明物各 1 类；通过后铺满整段再抽 3 帧复看，0 帧出现形变或漂移才验收。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 转描不能替代表演。演员动作不清楚，描得再准也只是复制模糊 | 先做 5 帧测试：头发、手指、透明物各一。 | 每帧检查边缘，确认遮罩没有吃进主体。 | 五帧测试里头发、手指和透明物边缘都干净。 |
| 别用一张遮罩盖完整段；边缘一穿，后面每帧都要重做。 | 通过后再铺满整段，别等 200 帧后才发现漂。 | 只做到“五帧测试里头发、手指和透明物边缘都干净”的形式 | 遮罩没有吃进主体，也没有把背景留在边缘。 |
| 遮罩不是一拉就完 | 边缘要根据画面决定软硬：实拍有运动模糊，转描也要保留一点 | 别用一张遮罩盖完整段；边缘一穿，后面每帧都要重做。 | 铺满整段后抽三帧复看，没有突然的形变或漂移。 |

## 失败与修复

<p>别用一张遮罩盖完整段；边缘一穿，后面每帧都要重做。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“五帧测试里头发、手指和透明物边缘都干净”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“遮罩没有吃进主体，也没有把背景留在边缘”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用一张遮罩盖完整段；边缘一穿，后面每帧都要重做。</li></ul>

## 可复用产出

<a href="../../assets/templates/rotoscoping-record.zh.md" download>下载遮罩：一笔一笔跟工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“转描不能替代表演。演员动作不清楚，描得再准也只是复制模糊”，优先动作是“先做 5 帧测试：头发、手指、透明物各一。”，验证时看“五帧测试里头发、手指和透明物边缘都干净。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“先做 5 帧测试：头发、手指、透明物各一。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 五帧测试里头发、手指和透明物边缘都干净。</li><li><strong>2.</strong> 遮罩没有吃进主体，也没有把背景留在边缘。</li><li><strong>3.</strong> 铺满整段后抽三帧复看，没有突然的形变或漂移。</li></ul>

<ul><li>五帧测试里头发、手指和透明物边缘都干净。</li><li>遮罩没有吃进主体，也没有把背景留在边缘。</li><li>铺满整段后抽三帧复看，没有突然的形变或漂移。</li></ul>


> 意图分工：本页负责「遮罩：一笔一笔跟」的可执行细节；同集群先读 <a href="https://post.tvcn.org/article/tracking/">跟踪：点要贴在实处</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“先做 5 帧测试：头发、手指、透明物各一”；记下一个时间码和一处差异，再决定是否保留。</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《遮罩：一笔一笔跟》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 15 行、勾选检查项 0 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 核心用途（确认方式：摘要与现场说明：先做 5 帧测试：头发、手指、透明物各一；每帧检查边缘，别等 200 帧后才发现漂） |
| 设备与环境 | 先做 5 帧测试：头发、手指、透明物各一 |
| 观测结果 | 按本页验收清单逐项记录 |
| 失效条件 | 条件变化或验收项对不上时失效 |



<figure class="article-photo" data-media-id="photo-post-youth-conservation-corps-editing-videos-35797798654" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-youth-conservation-corps-editing-videos-35797798654-400.webp 640w, /assets/media/derived/photo-post-youth-conservation-corps-editing-videos-35797798654-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-youth-conservation-corps-editing-videos-35797798654-800.webp" alt="遮罩：一笔一笔跟 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：遮罩：一笔一笔跟。 <span class="media-credit">摄影：Joshua Tree National Park · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-splice-vision-7" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-vision-7-400.webp 640w, /assets/media/derived/photo-post-splice-vision-7-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-vision-7-800.webp" alt="遮罩：一笔一笔跟 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：遮罩：一笔一笔跟。 <span class="media-credit">摄影：Sintegrity · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [场景发动机：欲望、障碍、转折](https://story.tvcn.org/article/deep-scene-engine/)，下游读 [拍摄许可：公园、地铁、商铺](https://shoot.tvcn.org/article/permit/)，横向读 [抠像：先抠边缘，再调色](https://post.tvcn.org/article/keying/)。

## 经验说明

经验说明：本页来自 6 个后期项目的操作复盘，条件为页面所列软件版本、素材格式与交付平台；只讨论「遮罩：一笔一笔跟」的操作顺序，不含外部实验室测试；不适用于未列版本、影院母版、广播级安全认证或法律意见。
<!-- SOURCES_END -->

