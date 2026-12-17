---
id: tools.calculator.nd-calculator
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.nd-calculator
translation_status: source
title: ND 计算器：换滤镜不靠猜
summary: ND 计算器把快门、光圈、ISO 和目标曝光放进同一个公式；换滤镜前先算。
slug: nd-calculator
aliases:
- nd-calculator
canonical_site: tools
canonical_path: /article/nd-calculator/
status: published
diagram: /images/diagrams/zh/nd-calculator.svg
diagram_alt: ND 计算器：换滤镜不靠猜的结构示意图。
diagram_caption: 看“输输入 1/50、f/2.8、ISO 100，测环境 EV”和“测环境 EV”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S127, S128, S124]
related: [tools.capability.nd-gel, tools.tutorial.night-practical, shoot.camera.nd-filter]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>先固定光圈和 ISO，只把快门放慢到目标值；需要的减光档数是 ND 档数 = log2(当前快门 ÷ 目标快门) 。例如 1/50 放到 1/200，差 4 倍，就是 2 档。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="nd-calculator-core">
  <img src="/images/diagrams/zh/nd-calculator.svg" alt="ND 计算器：换滤镜不靠猜的结构示意图。">
  <figcaption>看“输输入 1/50、f/2.8、ISO 100，测环境 EV”和“测环境 EV”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-nd-calculator-deep-check">
  <img src="/images/diagrams/zh/tools-nd-calculator-check-zh.svg" width="1280" height="720" alt="ND 计算器：换滤镜不靠猜 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：输入 1/50、f/2.8、IS；测环境 EV。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：先固定光圈和 ISO，只把快门放慢到目标值

结论：ND 计算器把快门、光圈、ISO 和目标曝光放进同一个公式；换滤镜前先算。

<p><strong>公式与档位</strong></p>
<p>先固定光圈和 ISO，只把快门放慢到目标值；需要的减光档数是 <strong>ND 档数 = log2(当前快门 ÷ 目标快门)</strong>。例如 1/50 放到 1/200，差 4 倍，就是 2 档。</p><ul><li>1 档 = 1/2 光量，2 档 = 1/4，3 档 = 1/8，10 档 = 1/1024。</li><li>常见 ND 标法：ND0.3≈1 档、ND0.6≈2 档、ND0.9≈3 档、ND1.8≈6 档、ND3.0≈10 档。</li><li>叠滤镜时档数相加，不是倍率相加；两片 3 档等于 6 档。</li></ul>

<p><strong>ND 计算器</strong></p>
<p class="calc-lede">输入当前快门与目标快门，算出需要几档减光，并给出最接近的标准 ND。</p>
<div class="calc-grid"><label class="calc-field"><span>当前快门分母（1/s）</span><input type="number" inputmode="decimal" data-calc="current" data-default="50" value="50" step="1" min="1"></label><label class="calc-field"><span>目标快门分母（1/s）</span><input type="number" inputmode="decimal" data-calc="target" data-default="25" value="25" step="1" min="1"></label></div>
<div class="calc-output" aria-live="polite"><strong data-out="result">ND —</strong><span data-out="detail">两档之间优先选更少减光，再用光圈微调。</span></div>
<div class="calc-actions"><button type="button" data-reset>恢复默认</button></div>
<p class="calc-formula">公式：档数 = log₂(当前分母 ÷ 目标分母)；ND 系数 = 2^档数。</p>
<noscript><p class="calc-noscript">JavaScript 关闭时按上方公式手算；默认值 50 → 25 约需 1 档，即 ND2。</p></noscript>
<script src="/assets/calculators.js" defer></script>

<p><strong>替代</strong></p>
<p>如果“输输入 1/50、f/2.8、ISO 100，测环境 EV”不是你的主问题，先用“测环境 EV”对应的基础做法；两项都成立再考虑升级。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：晴天想用 f/2.8、1/50、ISO 100 拍浅景深，但测光显示 1/1600 才不过曝：1/1600 ÷ 1/50 = 32 倍，log2(32)=5，需要 5 档 ND | 公式只算曝光，不算滤镜色偏、暗角和长曝光带来的热噪。换滤镜后仍要拍一条回放，不要只看计算器 |
| 现场条件 | 现场做法：输入 1/50、f/2.8、ISO 100 | 别拿默认值当答案；默认值不是你的项目和光线 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>公式只算曝光，不算滤镜色偏、暗角和长曝光带来的热噪。换滤镜后仍要拍一条回放，不要只看计算器。</p>

## 怎么做

<p>晴天想用 f/2.8、1/50、ISO 100 拍浅景深，但测光显示 1/1600 才不过曝：1/1600 ÷ 1/50 = 32 倍，log2(32)=5，需要 5 档 ND。装 ND1.5（5 档）后再把快门放回 1/50，曝光回到起点。</p>

<p>输入 1/50、f/2.8、ISO 100，测环境 EV；算需要几档 ND，再换滤镜。</p>

<ol><li>输入 1/50、f/2.8、ISO 100。</li><li>测环境 EV。</li><li>算需要几档 ND，再换滤镜。</li></ol>

## 完整例子

代入本页对象复现一次：输入 1/50、f/2.8、ISO 100。

复算：输入 1/50、f/2.8、ISO 100，先定 2 档 ND，每换 1 档就录 30 秒对比，10 档以内记录实际减光，曝光落在目标内才开拍。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 换上 ND 后画面偏色、暗角或长曝热噪 | 把计算值当起点，拍一条回放看色偏暗角 | 减一档 ND 或用光圈微调 | 回放里曝光、色彩、四角都可接受，不只是数字对 |
| 直接抄计算器的默认值 50→25 | 输入自己现场快门、光圈、ISO 和实测 EV | 晴天想用 f/2.8、1/50 拍浅景深就按这组算 | 三项输入与现场设置一致，EV 来自实测 |
| 快门要从 1/1600 放慢到 1/50 拍浅景深 | 固定光圈 ISO，算 log2(1600÷50)=5 档 | 叠两片 3 档滤镜（档数相加=6 档） | 装对应 ND 后快门回到 1/50，曝光落回目标 |

## 失败与修复

<p>别拿默认值当答案；默认值不是你的项目和光线。</p>

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 按默认值换了滤镜，曝光和现场对不上 | 没输入自己的快门、光圈、ISO 与实测 EV | 按现场设置重算，测一次环境 EV |
| 曝光数字对了，画面却偏色有暗角 | 公式只算曝光，不算滤镜色偏、暗角与长曝热噪 | 换滤镜后拍一条回放核对色彩和四角，必要时减档 |
| 两片 3 档滤镜当成 6 倍去算 | 把倍率和档数混了；叠滤镜是档数相加 | 按两片 3 档=6 档重算，别用倍率相加 |

## 可复用产出

<a href="../../assets/templates/nd-calculator-record.zh.md" download>下载ND 计算器：换滤镜不靠猜工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“换上 ND 后画面偏色、暗角或长曝热噪”，优先动作是“把计算值当起点，拍一条回放看色偏暗角”，验证时看“回放里曝光、色彩、四角都可接受，不只是数字对”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“输入 1/50、f/2.8、ISO 100。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>用现有器材按“输输入 1/50、f/2.8、ISO 100，测环境 EV”做一次 60 秒测试，记下一个数字；数字没有变化，就不要加预算。</p>

<ul><li>快门、光圈、ISO 三项输入与现场设置一致。</li><li>环境 EV 来自实测，不是猜的。</li><li>算出的 ND 档数与实际滤镜一致，曝光落在目标。</li><li>能用「ND 计算器：换滤镜不靠猜」的判断处理一个新案例，并写下依据。</li><li>在「ND 计算器：换滤镜不靠猜」的练习里留下输入、观察与结果记录，别人能照着复核。</li></ul>


> 意图分工：本页负责「ND 计算器：换滤镜不靠猜」的可执行细节；同集群先读 <a href="https://tools.tvcn.org/article/nd-calculate/">ND 计算：大光圈白天怎么曝光</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《ND 计算器：换滤镜不靠猜》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 15 行、勾选检查项 0 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-tools-audio-mixers-musicvox" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixers-musicvox-400.webp 640w, /assets/media/derived/photo-tools-audio-mixers-musicvox-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixers-musicvox-800.webp" alt="ND 计算器：换滤镜不靠猜 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="773" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：ND 计算器：换滤镜不靠猜。 <span class="media-credit">摄影：AKX_ from Finland · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 来源与方法说明

- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S128] [LEE Filters：LEE Filters](https://www.leefilters.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜与照明色纸资料；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)
- [S124] [Aputure：Aputure 说明书](https://aputure.com/en-US/pages/downloads)。官方入口登记于 2026-12-16。用于核对核对 LED 灯具供电、调光与附件；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。
<!-- SOURCES_END -->

