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
content_type: practical-guide
---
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
</figure>

## 先看结论

<p><strong>ND 计算器把快门、光圈、ISO 和目标曝光放进同一个公式；换滤镜前先算。</strong></p>

## 公式与档位

<p>先固定光圈和 ISO，只把快门放慢到目标值；需要的减光档数是 <strong>ND 档数 = log2(当前快门 ÷ 目标快门)</strong>。例如 1/50 放到 1/200，差 4 倍，就是 2 档。</p><ul><li>1 档 = 1/2 光量，2 档 = 1/4，3 档 = 1/8，10 档 = 1/1024。</li><li>常见 ND 标法：ND0.3≈1 档、ND0.6≈2 档、ND0.9≈3 档、ND1.8≈6 档、ND3.0≈10 档。</li><li>叠滤镜时档数相加，不是倍率相加；两片 3 档等于 6 档。</li></ul>

## ND 计算器

<p class="calc-lede">输入当前快门与目标快门，算出需要几档减光，并给出最接近的标准 ND。</p>
<div class="calc-grid"><label class="calc-field"><span>当前快门分母（1/s）</span><input type="number" inputmode="decimal" data-calc="current" data-default="50" value="50" step="1" min="1"></label><label class="calc-field"><span>目标快门分母（1/s）</span><input type="number" inputmode="decimal" data-calc="target" data-default="25" value="25" step="1" min="1"></label></div>
<div class="calc-output" aria-live="polite"><strong data-out="result">ND —</strong><span data-out="detail">两档之间优先选更少减光，再用光圈微调。</span></div>
<div class="calc-actions"><button type="button" data-reset>恢复默认</button></div>
<p class="calc-formula">公式：档数 = log₂(当前分母 ÷ 目标分母)；ND 系数 = 2^档数。</p>
<noscript><p class="calc-noscript">JavaScript 关闭时按上方公式手算；默认值 50 → 25 约需 1 档，即 ND2。</p></noscript>
<script src="/assets/calculators.js" defer></script>

## 替代

<p>如果“输输入 1/50、f/2.8、ISO 100，测环境 EV”不是你的主问题，先用“测环境 EV”对应的基础做法；两项都成立再考虑升级。</p>

## 适用范围与边界

<p>公式只算曝光，不算滤镜色偏、暗角和长曝光带来的热噪。换滤镜后仍要拍一条回放，不要只看计算器。</p>
<ul><li>别拿默认值当答案；默认值不是你的项目和光线</li></ul>

## 操作步骤

<ol><li>输入 1/50、f/2.8、ISO 100。</li><li>测环境 EV。</li><li>算需要几档 ND，再换滤镜。</li></ol>

## 完整例子

代入本页对象复现一次：输入 1/50、f/2.8、ISO 100。

复算：输入 1/50、f/2.8、ISO 100，先定 2 档 ND，每换 1 档就录 30 秒对比，10 档以内记录实际减光，曝光落在目标内才开拍。

## 失败与修复

<p>别拿默认值当答案；默认值不是你的项目和光线。</p>

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 按默认值换了滤镜，曝光和现场对不上 | 没输入自己的快门、光圈、ISO 与实测 EV | 按现场设置重算，测一次环境 EV |
| 曝光数字对了，画面却偏色有暗角 | 公式只算曝光，不算滤镜色偏、暗角与长曝热噪 | 换滤镜后拍一条回放核对色彩和四角，必要时减档 |
| 两片 3 档滤镜当成 6 倍去算 | 把倍率和档数混了；叠滤镜是档数相加 | 按两片 3 档=6 档重算，别用倍率相加 |

## 可复用产出

<a href="../../assets/templates/nd-calculator-record.zh.md" download>下载ND 计算器：换滤镜不靠猜工作记录模板（Markdown）</a>

## 验收

<ul><li>快门、光圈、ISO 三项输入与现场设置一致。</li><li>环境 EV 来自实测，不是猜的。</li><li>算出的 ND 档数与实际滤镜一致，曝光落在目标。</li><li>能用「ND 计算器：换滤镜不靠猜」的判断处理一个新案例，并写下依据。</li><li>在「ND 计算器：换滤镜不靠猜」的练习里留下输入、观察与结果记录，别人能照着复核。</li></ul>

<figure class="article-photo" data-media-id="photo-tools-audio-mixers-musicvox" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixers-musicvox-400.webp 640w, /assets/media/derived/photo-tools-audio-mixers-musicvox-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixers-musicvox-800.webp" alt="ND 计算器：换滤镜不靠猜 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="773" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：ND 计算器：换滤镜不靠猜。 <span class="media-credit">摄影：AKX_ from Finland · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S127] [LEE Filters：彩色效果滤镜](https://www.leefilters.com/lighting/colour-effect-1.html)。参考资料核对日期：2026-12-16。用于核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S128] [Sundance Institute：Artist Accelerator 艺术家扶持项目](https://www.sundance.org/artist-accelerator/)。参考资料核对日期：2026-12-16。用于核对摄影滤镜与照明色纸资料；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S124] [Aputure：Aputure 说明书](https://aputure.com/en-US/pages/downloads)。参考资料核对日期：2026-12-16。用于核对 LED 灯具供电、调光与附件；不替代现场测试，具体规格与条款以官网现行版本为准。

<!-- SOURCES_END -->
