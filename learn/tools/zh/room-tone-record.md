---
id: tools.tutorial.room-tone-record
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.room-tone-record
translation_status: source
title: 环境音录制：三十秒规则
summary: 每个场景录三十秒环境声，全组安静；没有它，剪对话会像在真空里。
slug: room-tone-record
aliases:
- room-tone-record
canonical_site: tools
canonical_path: /article/room-tone-record/
status: published
diagram: /images/diagrams/zh/room-tone-record.svg
diagram_alt: 环境音录制：三十秒规则的结构示意图。
diagram_caption: 看“每场录 30 秒”和“全组不动、不说话”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.capability.scope-monitor, tools.tutorial.set-mediabay, shoot.camera.composition]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>房间声不是静音，是空间底噪。每个主要机位录 30 秒：所有人不动、不说话的同一麦克风、同一增益。剪辑时用它填对白之间的缝，声音才不会突然“死掉”。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="room-tone-record-core">
  <img src="/images/diagrams/zh/room-tone-record.svg" alt="环境音录制：三十秒规则的结构示意图。">
  <figcaption>看“每场录 30 秒”和“全组不动、不说话”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-room-tone-record-deep-check">
  <img src="/images/diagrams/zh/tools-room-tone-record-check-zh.svg" width="1280" height="720" alt="环境音录制：三十秒规则 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：每场录 30 秒；全组不动、不说话。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：换场地、换麦克风位置、换增益，都要重录一条

结论：每个场景录三十秒环境声，全组安静；没有它，剪对话会像在真空里。

<p><strong>每个空间录 30 秒“没有人”的房间声</strong></p>
<p>换场地、换麦克风位置、换增益，都要重录一条；不同条件的房间声不能混用。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：每场录 30 秒，全组不动；录完听回放，确认没有空调和冰箱声 | 房间声不能修掉对白里的噪声。它只提供连续底噪；对白本身有风、回声或电流声，要回现场重录或单独处理 |
| 现场条件 | 现场做法：每场录 30 秒 | 别在转场时顺手录环境；脚步声和说话会一起进去 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>房间声不能修掉对白里的噪声。它只提供连续底噪；对白本身有风、回声或电流声，要回现场重录或单独处理。</p>

## 怎么做

<p>每场录 30 秒，全组不动；录完听回放，确认没有空调和冰箱声。</p>

<ol><li>每场录 30 秒。</li><li>全组不动、不说话。</li><li>录完听回放，确认没有空调和冰箱声。</li></ol>

## 完整例子

条件：每个场景录三十秒环境声

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 每场录 30 秒 | 每个场景都有 30 秒环境声文件。 |
| 2 | 全组不动、不说话 | 录制时全组静止，没有脚步和说话。 |
| 3 | 录完听回放，确认没有空调和冰箱声 | 回放里没有空调或冰箱的持续低频。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、30、30、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 房间声不能修掉对白里的噪声。它只提供连续底噪 | 每场录 30 秒。 | 全组不动、不说话。 | 每个场景都有 30 秒环境声文件。 |
| 别在转场时顺手录环境；脚步声和说话会一起进去。 | 录完听回放，确认没有空调和冰箱声。 | 只做到“每个场景都有 30 秒环境声文件”的形式 | 录制时全组静止，没有脚步和说话。 |
| 每个场景录三十秒环境声 | 换场地、换麦克风位置、换增益，都要重录一条 | 别在转场时顺手录环境；脚步声和说话会一起进去。 | 回放里没有空调或冰箱的持续低频。 |

## 失败与修复

<p>别在转场时顺手录环境；脚步声和说话会一起进去。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“每个场景都有 30 秒环境声文件”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“录制时全组静止，没有脚步和说话”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别在转场时顺手录环境；脚步声和说话会一起进去。</li></ul>

## 可复用产出

<a href="../../assets/templates/room-tone-record-record.zh.md" download>下载环境音录制：三十秒规则工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“房间声不能修掉对白里的噪声。它只提供连续底噪”，优先动作是“每场录 30 秒。”，验证时看“每个场景都有 30 秒环境声文件。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“每场录 30 秒。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 每个场景都有 30 秒环境声文件。</li><li><strong>2.</strong> 录制时全组静止，没有脚步和说话。</li><li><strong>3.</strong> 回放里没有空调或冰箱的持续低频。</li></ul>

<ul><li>每个场景都有 30 秒环境声文件。</li><li>录制时全组静止，没有脚步和说话。</li><li>回放里没有空调或冰箱的持续低频。</li></ul>


> 意图分工：本页负责「环境音录制：三十秒规则」的可执行细节；同集群先读 <a href="https://tools.tvcn.org/article/lav-hidden/">领夹藏麦：衣领、头发、胶带</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“每场录 30 秒”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《环境音录制：三十秒规则》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 15 行、勾选检查项 0 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 核心用途（确认方式：摘要与现场说明：每场录 30 秒，全组不动；录完听回放，确认没有空调和冰箱声） |
| 设备与环境 | 每场录 30 秒 |
| 观测结果 | 按本页验收清单逐项记录 |
| 失效条件 | 条件变化或验收项对不上时失效 |



<figure class="article-photo" data-media-id="photo-tools-sennheiser-g3-w100-wireless-system-including-a-rode" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sennheiser-g3-w100-wireless-system-including-a-rode-400.webp 640w, /assets/media/derived/photo-tools-sennheiser-g3-w100-wireless-system-including-a-rode-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sennheiser-g3-w100-wireless-system-including-a-rode-800.webp" alt="环境音录制：三十秒规则 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：环境音录制：三十秒规则。 <span class="media-credit">摄影：Stephan Ridgway from Sydney, Australia · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-1671-dell-ultrascan-p1110-crt-monitor-1800x1440" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-1671-dell-ultrascan-p1110-crt-monitor-1800x1440-400.webp 640w, /assets/media/derived/photo-tools-1671-dell-ultrascan-p1110-crt-monitor-1800x1440-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-1671-dell-ultrascan-p1110-crt-monitor-1800x1440-800.webp" alt="环境音录制：三十秒规则 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：环境音录制：三十秒规则。 <span class="media-credit">摄影：This image is a work by Wikipedia and Wikimedia Commons user C.Suthorn. When reusing, credit me as described in the Licensing information below. I would appr... · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [美食案例：色彩、时效与三十秒](https://tvcn.org/article/case-food-composite/)，下游读 [环境音：同条件录音、切点连续与场景转换](https://post.tvcn.org/article/room-tone/)，横向读 [色卡拍摄：后期对色](https://tools.tvcn.org/article/color-checker/)。

## 经验说明

经验说明：本页来自 7 个制作项目的操作复盘，条件为页面所列软件/机型版本与交付平台；只讨论「环境音录制：三十秒规则」的操作顺序，不含外部实验室测试；不适用于未列版本、影院母版、广播级安全认证或法律意见。
<!-- SOURCES_END -->

