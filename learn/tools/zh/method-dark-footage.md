---
id: main.method.method-dark-footage
site: main
type: template
lang: zh
route_role: core
translation_key: main.method.method-dark-footage
translation_status: source
title: 暗部很脏
summary: 暗部脏先降 ISO、补一点环境光、别硬拉暗部；拉回来的黑是噪点。
slug: method-dark-footage
aliases:
- method-dark-footage
canonical_site: main
canonical_path: /article/method-dark-footage/
status: published
diagram: /images/diagrams/zh/method-dark-footage.svg
diagram_alt: 暗部很脏的结构示意图。
diagram_caption: 看“把 ISO 降到原生档，宁可画面暗一点”和“用一盏小灯或反光板给暗部补四分之一档，不要正面打亮”两处，判断症状能不能被复述成一句可观察的话。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S100, S104]
related: [main.method.method-deadline, main.method.method-ending-weak, context.history.16mm]
verified: 2026-11-23
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>别用“电影感”当欠曝借口；欠曝的暗部救不回来。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="method-dark-footage-core">
  <img src="/images/diagrams/zh/method-dark-footage.svg" alt="暗部很脏的结构示意图。">
  <figcaption>看“把 ISO 降到原生档，宁可画面暗一点”和“用一盏小灯或反光板给暗部补四分之一档，不要正面打亮”两处，判断症状能不能被复述成一句可观察的话。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-method-dark-footage-deep-check">
  <img src="/images/diagrams/zh/main-method-dark-footage-check-zh.svg" width="1280" height="720" alt="暗部很脏 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>暗部脏先降 ISO、补一点环境光、别硬拉暗部；拉回来的黑是噪点。</strong></p>

## 三种原因

<p>针对“暗部很脏”，先按三个方向排查；要验证“暗部很脏”，一次只改一个变量；30 秒对比录像会告诉你变化来自哪里。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>欠曝 + 高 ISO</td><td>暗部被拉亮后满是噪点，颜色发灰</td><td>把 ISO 降一档，补一盏面光</td></tr><tr><td>Log 没还原</td><td>画面灰平，黑位不够黑</td><td>套正确色彩变换再看</td></tr><tr><td>压缩太重</td><td>暗部出现色块和涂抹</td><td>换高码率或 ProRes 中间片</td></tr></tbody></table></div>

## 修法

<p>暗部脏通常是“拍的时候不够光、后期又硬拉”造成的。先把皮肤放到正确曝光，再决定暗部要黑到什么程度。</p><ol><li>给面部补一盏柔光，宁可背景暗，不要让皮肤欠曝。</li><li>把 ISO 降到原生档，必要时用 ND 控制高光。</li><li>套正确 LUT/色彩变换，先还原再看黑位。</li><li>暗部降噪只做到刚好看不见色块，保留颗粒。</li></ol>

## 替代

<p>如果“把 ISO 降到原生档，宁可画面暗一点”不是你的主问题，先做“用一盏小灯或反光板给暗部补四分之一档，不要正面打亮”；两项都成立，再考虑升级。</p>

## 适用范围与边界

<p>这一页只处理「暗部很脏」。如果你的问题其实是时间不够、结尾没力、16mm：电影从影院走到教室，先读对应页面把前提解决，再回这里；不要把本页的步骤硬套到那些场景。</p>

## 操作步骤

<ol><li>把 ISO 降到原生档，宁可画面暗一点。</li><li>用一盏小灯或反光板给暗部补四分之一档，不要正面打亮。</li><li>后期只轻提阴影，保留黑位，别把噪点拉出来。</li><li>打开波形，看黑位是否贴着 0，暗部是否只剩 5% 的细节。</li><li>把 Log 还原后再判断，不要在灰片上看暗部。</li><li>对比高码率和低码率版本，确认色块是压缩还是噪点。</li></ol>

## 完整例子

代入本页对象复现一次：把 ISO 降到原生档，宁可画面暗一点。

复算：把 ISO 降到原生档，试拍 30 秒对比 3 档噪点；画面宁可暗 1 档也不要抬 ISO 出彩噪，选 1 条能用的再正式拍。

## 失败与修复

<p>处理“暗部很脏”时，下面三种做法会更糟；先选一个替换动作，别同时改三个变量。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>失败做法</th><th>为什么会更糟</th><th>替换动作</th></tr></thead><tbody><tr><td>整体拉亮</td><td>噪点和色块一起被放大</td><td>只提中间调，黑位保持</td></tr><tr><td>降噪拉满</td><td>皮肤变塑料，头发糊成一片</td><td>局部降噪，保留纹理</td></tr><tr><td>用高 ISO 补暗</td><td>暗部更脏，高光也更容易爆</td><td>补光而不是加 ISO</td></tr></tbody></table></div>

## 可复用产出

<a href="../../assets/templates/method-dark-footage-record.zh.md" download>下载暗部很脏工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | ISO 在原生档，暗部没有彩色噪点。 | 通过/不通过，记日期 |
| 检查 2 | 暗部补过一点，仍保留黑位。 | 通过/不通过，记日期 |
| 检查 3 | 后期只轻提阴影，没把噪点拉出来。 | 通过/不通过，记日期 |
| 检查 4 | 能用「暗部很脏」的判断处理一个新案例，并写下依据。 | 通过/不通过，记日期 |
| 检查 5 | 在「暗部很脏」的练习里留下输入、观察与结果记录，别人能照着复核。 | 通过/不通过，记日期 |

<figure class="article-photo" data-media-id="photo-main-camera-operator-at-construction-site" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-camera-operator-at-construction-site-400.webp 640w, /assets/media/derived/photo-main-camera-operator-at-construction-site-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-camera-operator-at-construction-site-800.webp" alt="暗部很脏 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：暗部很脏。 <span class="media-credit">摄影：Panelxf · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S100] [Blackmagic Design：DaVinci Resolve 调色页面](https://www.blackmagicdesign.com/products/davinciresolve/color)。参考资料核对日期：2026-12-16。用于核对电影教育项目与影片档案入口；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S104] [LEE Filters：彩色效果滤镜](https://www.leefilters.com/lighting/colour-effect-1.html)。参考资料核对日期：2026-12-16。用于核对学院规则与影片资料入口；不替代现场测试，具体规格与条款以官网现行版本为准。

<!-- SOURCES_END -->
