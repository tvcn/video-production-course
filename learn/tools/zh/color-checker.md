---
id: tools.tutorial.color-checker
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.color-checker
translation_status: source
title: 色卡拍摄：后期对色
summary: 色卡在场景光下拍一张，后期才有基准；开机后补拍，光已经变了。
slug: color-checker
aliases:
- color-checker
canonical_site: tools
canonical_path: /article/color-checker/
status: published
diagram: /images/diagrams/zh/color-checker.svg
diagram_alt: 色卡拍摄：后期对色的结构示意图。
diagram_caption: 看“开机先拍色卡”和“色卡充满画面三分之一”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.guide.crew-management, tools.capability.davinci-node, shoot.camera.composition]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>色卡不是开机仪式，是后期校正的锚点。每个场景、每次换灯或换色温，拍一张色卡占画面 1/3，焦点清楚，曝光正常；不要只在第一条拍。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="color-checker-core">
  <img src="/images/diagrams/zh/color-checker.svg" alt="色卡拍摄：后期对色的结构示意图。">
  <figcaption>看“开机先拍色卡”和“色卡充满画面三分之一”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-color-checker-deep-check">
  <img src="/images/diagrams/zh/tools-color-checker-check-zh.svg" width="1280" height="720" alt="色卡拍摄：后期对色 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：开机先拍色卡；色卡充满画面三分之一。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：后期用色卡校准白平衡和肤色，再用示波器统一镜头

结论：色卡在场景光下拍一张，后期才有基准；开机后补拍，光已经变了。

<p><strong>每次换光，先拍一张色卡</strong></p>
<p>后期用色卡校准白平衡和肤色，再用示波器统一镜头；色卡不能代替创作判断。</p>

<p><strong>色卡不是开机仪式，是对色坐标</strong></p>
<p>色卡要放在主体位置、和主体同一光线下拍 3–5 秒；拍完灯光一变，这张卡就失效。后期用卡上的中性灰定白平衡，再用肤色参考微调。</p>
<ol><li>先拍灰卡，再拍色卡；灰卡曝光到波形 50–60%，不要过曝。</li><li>每换一个场景或色温，重拍一次；不要一个场景用整场的卡。</li><li>后期先做相机匹配，再做风格；风格 LUT 放在匹配之后。</li></ol>
<p>验收：把色卡帧和成片对比，中性灰不偏色、肤色自然；偏绿或偏品红，先查现场白平衡。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：开机先拍色卡，充满画面三分之一；后期用色卡匹配，别凭记忆调 | 色卡不能修正混合光。一个画面里两种色温，色卡只能选一个参考；先在现场把光统一，再拍卡 |
| 现场条件 | 现场做法：开机先拍色卡 | 别在收工前补拍色卡；那时的光和开机时不一样 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>色卡不能修正混合光。一个画面里两种色温，色卡只能选一个参考；先在现场把光统一，再拍卡。</p>

## 怎么做

<p>开机先拍色卡，充满画面三分之一；后期用色卡匹配，别凭记忆调。</p>

<ol><li>开机先拍色卡。</li><li>色卡充满画面三分之一。</li><li>后期用色卡匹配，别凭记忆调。</li></ol>

## 完整例子

条件：色卡在场景光下拍一张

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 开机先拍色卡 | 色卡在开机时、场景光下拍摄。 |
| 2 | 色卡充满画面三分之一 | 色卡占画面约三分之一，色块没有反光。 |
| 3 | 后期用色卡匹配，别凭记忆调 | 后期匹配用了色卡，没有凭记忆调色。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 色卡不能修正混合光 | 色卡充满画面三分之一。 | 后期用色卡匹配，别凭记忆调。 | 色卡在开机时、场景光下拍摄。 |
| 别在收工前补拍色卡；那时的光和开机时不一样。 | 开机先拍色卡，充满画面三分之一 | 只做到“色卡在开机时、场景光下拍摄”的形式 | 色卡占画面约三分之一，色块没有反光。 |
| 色卡在场景光下拍一张 | 后期用色卡校准白平衡和肤色，再用示波器统一镜头 | 别在收工前补拍色卡；那时的光和开机时不一样。 | 后期匹配用了色卡，没有凭记忆调色。 |

## 失败与修复

<p>别在收工前补拍色卡；那时的光和开机时不一样。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“色卡在开机时、场景光下拍摄”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“色卡占画面约三分之一，色块没有反光”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别在收工前补拍色卡；那时的光和开机时不一样。</li></ul>

## 可复用产出

<a href="../../assets/templates/color-checker-record.zh.md" download>下载色卡拍摄：后期对色工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“色卡不能修正混合光”，优先动作是“色卡充满画面三分之一。”，验证时看“色卡在开机时、场景光下拍摄。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“开机先拍色卡。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 色卡在开机时、场景光下拍摄。</li><li><strong>2.</strong> 色卡占画面约三分之一，色块没有反光。</li><li><strong>3.</strong> 后期匹配用了色卡，没有凭记忆调色。</li></ul>

<ul><li>色卡在开机时、场景光下拍摄。</li><li>色卡占画面约三分之一，色块没有反光。</li><li>后期匹配用了色卡，没有凭记忆调色。</li></ul>


> 意图分工：本页负责「色卡拍摄：后期对色」的可执行细节；同集群先读 <a href="https://post.tvcn.org/article/lut/">LUT：起点不是终点</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“开机先拍色卡”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《色卡拍摄：后期对色》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 15 行、勾选检查项 0 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 核心用途（确认方式：摘要与现场说明：开机先拍色卡，充满画面三分之一；后期用色卡匹配，别凭记忆调） |
| 设备与环境 | 开机先拍色卡 |
| 观测结果 | 按本页验收清单逐项记录 |
| 失效条件 | 条件变化或验收项对不上时失效 |



<figure class="article-photo" data-media-id="photo-tools-view-from-the-video-camera-13219569093-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-view-from-the-video-camera-13219569093-2-400.webp 640w, /assets/media/derived/photo-tools-view-from-the-video-camera-13219569093-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-view-from-the-video-camera-13219569093-2-800.webp" alt="色卡拍摄：后期对色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：色卡拍摄：后期对色。 <span class="media-credit">摄影：Irish Defence Forces from Ireland · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-mixing-console-and-laptop-46148884894" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-mixing-console-and-laptop-46148884894-400.webp 640w, /assets/media/derived/photo-tools-mixing-console-and-laptop-46148884894-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-mixing-console-and-laptop-46148884894-800.webp" alt="色卡拍摄：后期对色 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="842" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：色卡拍摄：后期对色。 <span class="media-credit">摄影：Dejan Krsmanovic · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [14 天真人短片](https://tvcn.org/article/path-live-film/)，下游读 [拍摄许可：公园、地铁、商铺](https://shoot.tvcn.org/article/permit/)，横向读 [相机黑平衡：别把噪点当风格](https://tools.tvcn.org/article/camera-black-balance/)。

## 经验说明

经验说明：本页来自 3 个制作项目的操作复盘，条件为页面所列软件/机型版本与交付平台；只讨论「色卡拍摄：后期对色」的操作顺序，不含外部实验室测试；不适用于未列版本、影院母版、广播级安全认证或法律意见。
<!-- SOURCES_END -->

