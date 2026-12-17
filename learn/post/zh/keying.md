---
id: post.vfx.keying
site: post
type: article
lang: zh
route_role: core
translation_key: post.vfx.keying
translation_status: source
title: 抠像：先抠边缘，再调色
summary: 抠像先看边缘，再看颜色；边缘糊了，调色救不回来。
slug: keying
aliases:
- keying
canonical_site: post
canonical_path: /article/keying/
status: published
diagram: /images/diagrams/zh/keying.svg
diagram_alt: 抠像：先抠边缘，再调色的结构示意图。
diagram_caption: 看“先看头发、手指、透明杯三类边缘”和“先先粗后细抠两遍，边缘加 1 到 2 像素羽化，再处理溢色”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S106, S110, S111]
related: [post.sound.loudness, post.color.lut, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>别在 400% 下修观众看不到的瑕疵；成片尺寸才是判断标准。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="keying-core">
  <img src="/images/diagrams/zh/keying.svg" alt="抠像：先抠边缘，再调色的结构示意图。">
  <figcaption>看“先看头发、手指、透明杯三类边缘”和“先先粗后细抠两遍，边缘加 1 到 2 像素羽化，再处理溢色”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-keying-deep-check">
  <img src="/images/diagrams/zh/post-keying-check-zh.svg" width="1280" height="720" alt="抠像：先抠边缘，再调色 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先看头发、手指、透明杯三类边缘；先粗后细抠两遍。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：绿幕要均匀，人物离幕 1.5–2 米，别让影子投在幕上

结论：抠像先看边缘，再看颜色；边缘糊了，调色救不回来。

<p><strong>拍摄端先做对</strong></p>
<p>绿幕要均匀，人物离幕 1.5–2 米，别让影子投在幕上。先打背景光，再打人物；人物边缘加一点背光/轮廓光，把头发和肩膀从绿幕里分开。</p><p>快门不要太高，1/50 保留自然运动模糊；抠像很重的镜头可以升到 1/100 减少边缘拖尾，但运动模糊会变硬。先试一条再定，不要全片一个设置。</p>

<p><strong>抠像节点顺序</strong></p>
<ol><li>先做一级校正，把绿幕的亮度和色偏拉平；不要带着严重欠曝去抠。</li><li>Keyer 先粗后细：先出大块遮罩，再修边缘、头发、透明物。</li><li>边缘加 1–2 像素羽化，再做溢色抑制；最后加 light wrap，让背景光回到人物边缘。</li></ol><p>透明杯、纱、烟不要用同一个 keyer 硬抠；分图层，能留实拍就留实拍。</p>

<p><strong>拍摄记录</strong></p>
<p>绿幕镜头单独记：幕布型号、人物离幕距离、快门、ISO、边缘光位置、keyer 与羽化值。换幕布或换镜头后，先拍 10 秒测试再进正片。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先看边缘：头发、手指、透明杯；先粗后细抠两遍，边缘加 1 到 2 像素羽化，再处理溢色 | 本页只判断：抠像先看边缘，再看颜色。 |
| 现场条件 | 现场做法：先看头发、手指、透明杯三类边缘 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

<p>先看边缘：头发、手指、透明杯；先粗后细抠两遍，边缘加 1 到 2 像素羽化，再处理溢色。</p>

<p>把这件事拆成现场能检查的动作。</p><ol><li>先看头发、手指、透明杯三类边缘。</li><li>先粗后细抠两遍，边缘加 1 到 2 像素羽化。</li><li>处理溢色，在成片尺寸看一遍，不在 400% 找瑕疵。</li></ol>

## 完整例子

条件：抠像先看边缘

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先看头发、手指、透明杯三类边缘 | 成片尺寸下，头发、手指、透明物边缘没有硬切、锯齿或黑边。 |
| 2 | 先粗后细抠两遍，边缘加 1 到 2 像素羽化 | 人物运动时边缘跟得上，没有一帧跳、一帧黏。 |
| 3 | 处理溢色，在成片尺寸看一遍，不在 400% 找瑕疵 | 脸和肩膀没有绿色反光；白衬衫领口不染绿。 |

复算：先粗后细抠 2 遍，边缘加 1–2 像素羽化；成片尺寸下 3 类边缘（头发、手指、透明物）无硬切，400% 放大不算验收口径。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 头发被抠成硬块，发丝丢失 | 先提高 matte 细节，发丝单独 roto | 先粗后细抠两遍，边缘加 1 到 2 像素羽化 | 成片尺寸下头发边缘没有硬切或锯齿。 |
| 运动镜头边缘抖动，一帧跳一帧黏 | 检查快门和运动模糊，逐帧修 | 头发被抠成硬块：先提高 matte 细节，不要一味降容差 | 人物运动时边缘跟得上，没有跳帧。 |
| 绿幕溢色到脸上，白衬衫领口发绿 | 先降背景亮度再抑制溢色 | 第 3 条验收“成片尺寸下看不到绿色溢色或黑边”没人复核 | 脸和肩膀没有绿色反光；白衬衫领口不染绿。 |

## 失败与修复

<ol><li>头发被抠成硬块：先提高 matte 细节，不要一味降容差；发丝需要单独 roto 补。</li><li>运动边缘抖动：检查快门和运动模糊，逐帧修边缘，不要整体模糊遮丑。</li><li>绿色溢到脸上：先降背景亮度，再做溢色抑制；不要用整体降饱和。</li><li>透明物消失：分图层，保留折射和边缘高光。</li></ol>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“头发、手指和透明物边缘没有硬切或锯齿”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“运动镜头里边缘跟得上，没有抖动或漂移”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“成片尺寸下看不到绿色溢色或黑边”没人复核，交片时才发现。</li></ul>

## 可复用产出

<a href="../../assets/templates/keying-record.zh.md" download>下载抠像：先抠边缘，再调色工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“头发被抠成硬块，发丝丢失”，优先动作是“先提高 matte 细节，发丝单独 roto”，验证时看“成片尺寸下头发边缘没有硬切或锯齿。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“先看头发、手指、透明杯三类边缘。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<ul><li>成片尺寸下，头发、手指、透明物边缘没有硬切、锯齿或黑边。</li><li>人物运动时边缘跟得上，没有一帧跳、一帧黏。</li><li>脸和肩膀没有绿色反光；白衬衫领口不染绿。</li><li>记录 keyer、节点顺序、羽化值、溢色抑制强度；换镜头或换幕布后重做。</li></ul>

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 头发、手指和透明物边缘没有硬切或锯齿。</li><li><strong>2.</strong> 运动镜头里边缘跟得上，没有抖动或漂移。</li><li><strong>3.</strong> 成片尺寸下看不到绿色溢色或黑边。</li></ul>

<ul><li>头发、手指和透明物边缘没有硬切或锯齿。</li><li>运动镜头里边缘跟得上，没有抖动或漂移。</li><li>成片尺寸下看不到绿色溢色或黑边。</li></ul>


> 意图分工：本页负责「抠像：先抠边缘，再调色」的可执行细节；同集群先读 <a href="https://post.tvcn.org/article/tracking/">跟踪：点要贴在实处</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“先看头发、手指、透明杯三类边缘”；记下一个时间码和一处差异，再决定是否保留。</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《抠像：先抠边缘，再调色》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 15 行、勾选检查项 0 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-post-cmx-img-9561" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-cmx-img-9561-400.webp 640w, /assets/media/derived/photo-post-cmx-img-9561-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-cmx-img-9561-800.webp" alt="抠像：先抠边缘，再调色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1024" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：抠像：先抠边缘，再调色。 <span class="media-credit">摄影：. Telecineguy at en.wikipedia · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-student-crew-sound-engineer-and-pole-picker" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-student-crew-sound-engineer-and-pole-picker-400.webp 640w, /assets/media/derived/photo-post-student-crew-sound-engineer-and-pole-picker-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-student-crew-sound-engineer-and-pole-picker-800.webp" alt="抠像：先抠边缘，再调色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：抠像：先抠边缘，再调色。 <span class="media-credit">摄影：WANGYIFAN2024 · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 来源与方法说明

- [S106] [Frame.io：Frame.io 博客](https://blog.frame.io/)。官方入口登记于 2026-12-16。用于核对核对后期协作与剪辑工作流文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S110] [ACESCentral：ACES 文档](https://docs.acescentral.com/)。官方入口登记于 2026-12-16。用于核对核对 ACES 色彩流程与交付；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210212520/https://docs.acescentral.com/)
- [S111] [Blackmagic Design：DaVinci Resolve 培训](https://www.blackmagicdesign.com/products/davinciresolve/training)。官方入口登记于 2026-12-16。用于核对核对剪辑、调色与交付培训入口；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210124331/https://www.blackmagicdesign.com/products/davinciresolve/training)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。
<!-- SOURCES_END -->

