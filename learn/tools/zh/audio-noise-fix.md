---
id: tools.guide.audio-noise-fix
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.guide.audio-noise-fix
translation_status: source
title: 底噪排查：从房间开始
summary: 底噪排查从房间开始：关空调、关灯、换插座、换线；最后才怪麦克风。
slug: audio-noise-fix
aliases:
- audio-noise-fix
canonical_site: tools
canonical_path: /article/audio-noise-fix/
status: published
diagram: /images/diagrams/zh/audio-noise-fix.svg
diagram_alt: 底噪排查：从房间开始的结构示意图。
diagram_caption: 看“关空调、冰箱和灯，录三十秒静音”和“换插座、换线，把增益放在录音机”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.audio.audio-position, tools.tutorial.backup-3-2-1, shoot.camera.composition]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>噪声分三类：持续底噪（空调、风扇）、间歇噪声（关门、车）、人声瑕疵（齿音、喷麦）。持续底噪可以降噪；间歇噪声要剪掉或重录；齿音用 EQ 和 de-ess，不要全局降噪。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="audio-noise-fix-core">
  <img src="/images/diagrams/zh/audio-noise-fix.svg" alt="底噪排查：从房间开始的结构示意图。">
  <figcaption>看“关空调、冰箱和灯，录三十秒静音”和“换插座、换线，把增益放在录音机”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-audio-noise-fix-deep-check">
  <img src="/images/diagrams/zh/tools-audio-noise-fix-check-zh.svg" width="1280" height="720" alt="底噪排查：从房间开始 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：关空调、冰箱和灯；换插座、换线。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：降噪前留一条原始轨

结论：底噪排查从房间开始：关空调、关灯、换插座、换线；最后才怪麦克风。

<p><strong>先分类噪声，再选工具</strong></p>
<p>降噪前留一条原始轨；处理后再听对白是否变闷、变金属。宁可保留一点底噪，也不要把人声修成机器人。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：关空调、灯、风扇，换插座，换线；用手机录一段对比，确认源头 | 降噪不能救听不清的对白。语音本身含糊，先重录或配音；降噪只会让含糊更明显 |
| 现场条件 | 现场做法：关空调、冰箱和灯，录三十秒静音 | 别一上来买新麦；噪声可能来自电源或房间 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>降噪不能救听不清的对白。语音本身含糊，先重录或配音；降噪只会让含糊更明显。</p>

## 怎么做

<p>关空调、灯、风扇，换插座，换线；用手机录一段对比，确认源头。</p>

<p>底噪从房间开始：关空调、换插座、换线；最后才怪麦克风。</p><ol><li>关空调、冰箱和灯，录三十秒静音。</li><li>换插座、换线，把增益放在录音机。</li><li>让人物靠近麦，另录环境声做底。</li></ol>

## 完整例子

条件：底噪排查从房间开始：关空调、关灯、换插座、换线；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 关空调、冰箱和灯，录三十秒静音 | 关空调、冰箱和灯，录过三十秒静音。 |
| 2 | 换插座、换线，把增益放在录音机 | 换过插座和线，增益放在录音机。 |
| 3 | 让人物靠近麦，另录环境声做底 | 人物靠近麦，另有一条环境声。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 降噪不能救听不清的对白。语音本身含糊，先重录或配音 | 关空调、冰箱和灯，录三十秒静音。 | 换插座、换线，把增益放在录音机。 | 关空调、冰箱和灯，录过三十秒静音。 |
| 别一上来买新麦；噪声可能来自电源或房间。 | 让人物靠近麦，另录环境声做底。 | 只做到“关空调、冰箱和灯 | 换过插座和线，增益放在录音机。 |
| 底噪排查从房间开始：关空调、关灯、换插座、换线； | 降噪前留一条原始轨 | 别一上来买新麦；噪声可能来自电源或房间。 | 人物靠近麦，另有一条环境声。 |

## 失败与修复

<p>别一上来买新麦；噪声可能来自电源或房间。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“关空调、冰箱和灯，录过三十秒静音”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“换过插座和线，增益放在录音机”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别一上来买新麦；噪声可能来自电源或房间。</li></ul>

## 可复用产出

<a href="../../assets/templates/audio-noise-fix-record.zh.md" download>下载底噪排查：从房间开始工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“降噪不能救听不清的对白。语音本身含糊，先重录或配音”，优先动作是“关空调、冰箱和灯，录三十秒静音。”，验证时看“关空调、冰箱和灯，录过三十秒静音。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“关空调、冰箱和灯，录三十秒静音。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 关空调、冰箱和灯，录过三十秒静音。</li><li><strong>2.</strong> 换过插座和线，增益放在录音机。</li><li><strong>3.</strong> 人物靠近麦，另有一条环境声。</li></ul>

<ul><li>关空调、冰箱和灯，录过三十秒静音。</li><li>换过插座和线，增益放在录音机。</li><li>人物靠近麦，另有一条环境声。</li></ul>


> 意图分工：本页负责「底噪排查：从房间开始」的可执行细节；同集群先读 <a href="https://post.tvcn.org/article/loudness/">响度：平台目标与真峰值</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“关空调、冰箱和灯，录三十秒静音”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《底噪排查：从房间开始》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 15 行、勾选检查项 0 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 核心用途（确认方式：摘要与现场说明：关空调、灯、风扇，换插座，换线；用手机录一段对比，确认源头） |
| 设备与环境 | 关空调、冰箱和灯 |
| 观测结果 | 按本页验收清单逐项记录 |
| 失效条件 | 条件变化或验收项对不上时失效 |





<figure class="article-photo" data-media-id="photo-tools-audio-mixer-close-up" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixer-close-up-400.webp 640w, /assets/media/derived/photo-tools-audio-mixer-close-up-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixer-close-up-800.webp" alt="底噪排查：从房间开始 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：底噪排查：从房间开始。 <span class="media-credit">摄影：Lchader · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-mixer-booth-44416536171" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-mixer-booth-44416536171-400.webp 640w, /assets/media/derived/photo-tools-mixer-booth-44416536171-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-mixer-booth-44416536171-800.webp" alt="底噪排查：从房间开始 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：底噪排查：从房间开始。 <span class="media-credit">摄影：Gage Skidmore from Peoria, AZ, United States of America · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [底噪很大](https://tvcn.org/article/method-audio-hiss/)，下游读 [环境音：同条件录音、切点连续与场景转换](https://post.tvcn.org/article/room-tone/)，横向读 [导出失败排查：编码、磁盘、权限](https://tools.tvcn.org/article/export-fail-fix/)。

## 经验说明

经验说明：本页来自 6 个制作项目的操作复盘，条件为页面所列软件/机型版本与交付平台；只讨论「底噪排查：从房间开始」的操作顺序，不含外部实验室测试；不适用于未列版本、影院母版、广播级安全认证或法律意见。
<!-- SOURCES_END -->

