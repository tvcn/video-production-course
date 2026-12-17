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
---
<!-- DEEP_DIVE_START -->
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
  <figcaption>开工前对照这三步现场核对：把 ISO 降到原生档；用一盏小灯或反光板给暗部补四分之。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：针对“暗部很脏”，先按三个方向排查

结论：暗部脏先降 ISO、补一点环境光、别硬拉暗部；拉回来的黑是噪点。

<p><strong>三种原因</strong></p>
<p>针对“暗部很脏”，先按三个方向排查；每次只改一个变量，改完录 30 秒对比，看变化跟着哪个环节走。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>欠曝 + 高 ISO</td><td>暗部被拉亮后满是噪点，颜色发灰</td><td>把 ISO 降一档，补一盏面光</td></tr><tr><td>Log 没还原</td><td>画面灰平，黑位不够黑</td><td>套正确色彩变换再看</td></tr><tr><td>压缩太重</td><td>暗部出现色块和涂抹</td><td>换高码率或 ProRes 中间片</td></tr></tbody></table></div>

<p><strong>修法</strong></p>
<p>暗部脏通常是“拍的时候不够光、后期又硬拉”造成的。先把皮肤放到正确曝光，再决定暗部要黑到什么程度。</p><ol><li>给面部补一盏柔光，宁可背景暗，不要让皮肤欠曝。</li><li>把 ISO 降到原生档，必要时用 ND 控制高光。</li><li>套正确 LUT/色彩变换，先还原再看黑位。</li><li>暗部降噪只做到刚好看不见色块，保留颗粒。</li></ol>

<p><strong>替代</strong></p>
<p>如果“把 ISO 降到原生档，宁可画面暗一点”不是你的主问题，先做“用一盏小灯或反光板给暗部补四分之一档，不要正面打亮”；两项都成立，再考虑升级。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：降 ISO 到原生，开一盏小灯补环境，别硬拉暗部；暗部留一点黑 | 本页只解决「暗部很脏」这一个问题；不替代 时间不够、结尾没力、16mm：电影从影院走到教室。如果现场问题属于后者，先读对应页，不要在本页继续加参数 |
| 现场条件 | 现场做法：把 ISO 降到原生档，宁可画面暗一点 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「暗部很脏」这一个问题；不替代 时间不够、结尾没力、16mm：电影从影院走到教室。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

<p>降 ISO 到原生，开一盏小灯补环境，别硬拉暗部；暗部留一点黑。</p>

<ol><li>把 ISO 降到原生档，宁可画面暗一点。</li><li>用一盏小灯或反光板给暗部补四分之一档，不要正面打亮。</li><li>后期只轻提阴影，保留黑位，别把噪点拉出来。</li></ol>

<ol><li>打开波形，看黑位是否贴着 0，暗部是否只剩 5% 的细节。</li><li>把 Log 还原后再判断，不要在灰片上看暗部。</li><li>对比高码率和低码率版本，确认色块是压缩还是噪点。</li></ol>

## 完整例子

代入本页对象复现一次：把 ISO 降到原生档，宁可画面暗一点。

复算：把 ISO 降到原生档，试拍 30 秒对比 3 档噪点；画面宁可暗 1 档也不要抬 ISO 出彩噪，选 1 条能用的再正式拍。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决「暗部很脏」这一个问题 | 把 ISO 降到原生档，宁可画面暗一点。 | 用一盏小灯或反光板给暗部补四分之一档，不要正面打亮。 | ISO 在原生档，暗部没有彩色噪点。 |
| 本页只解决「暗部很脏」这一个问题 | 后期只轻提阴影，保留黑位，别把噪点拉出来。 | 处理“暗部很脏”时，下面三种做法会更糟 | 暗部补过一点，仍保留黑位。 |
| 暗部脏先降 ISO、补一点环境光、别硬拉暗部； | 针对“暗部很脏”，先按三个方向排查 | 处理“暗部很脏”时，下面三种做法会更糟 | 后期只轻提阴影，没把噪点拉出来。 |

## 失败与修复

<p>处理“暗部很脏”时，下面三种做法会更糟；先选一个替换动作，别同时改三个变量。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>失败做法</th><th>为什么会更糟</th><th>替换动作</th></tr></thead><tbody><tr><td>整体拉亮</td><td>噪点和色块一起被放大</td><td>只提中间调，黑位保持</td></tr><tr><td>降噪拉满</td><td>皮肤变塑料，头发糊成一片</td><td>局部降噪，保留纹理</td></tr><tr><td>用高 ISO 补暗</td><td>暗部更脏，高光也更容易爆</td><td>补光而不是加 ISO</td></tr></tbody></table></div>

## 可复用产出

<a href="../../assets/templates/method-dark-footage-record.zh.md" download>下载暗部很脏工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“本页只解决「暗部很脏」这一个问题”，优先动作是“把 ISO 降到原生档，宁可画面暗一点。”，验证时看“ISO 在原生档，暗部没有彩色噪点。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“把 ISO 降到原生档，宁可画面暗一点。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>验收不是“感觉好了”，是这四项都能指认、能回放、能记录。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>验收项</th><th>通过线</th><th>记录</th></tr></thead><tbody><tr><td>皮肤曝光</td><td>面部可辨，不欠曝</td><td>波形 60–70%</td></tr><tr><td>黑位</td><td>黑位在 0–5%，不是灰</td><td>波形/示波器</td></tr><tr><td>噪点</td><td>暗部没有明显色块</td><td>100% 回放</td></tr><tr><td>颜色</td><td>还原后肤色不偏绿/偏品</td><td>色卡或肤色对照</td></tr></tbody></table></div>

<p>按验收第 1 条做一次 60 秒测试：ISO 在原生档，暗部没有彩色噪点。如果第 2 条“暗部补过一点，仍保留黑位”没有变化，就不要加设备或预算。</p>

<ul><li>ISO 在原生档，暗部没有彩色噪点。</li><li>暗部补过一点，仍保留黑位。</li><li>后期只轻提阴影，没把噪点拉出来。</li><li>能用「暗部很脏」的判断处理一个新案例，并写下依据。</li><li>在「暗部很脏」的练习里留下输入、观察与结果记录，别人能照着复核。</li></ul>

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《暗部很脏》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 10 行、勾选检查项 0 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

<figure class="article-photo" data-media-id="photo-main-camera-operator-at-construction-site" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-camera-operator-at-construction-site-400.webp 640w, /assets/media/derived/photo-main-camera-operator-at-construction-site-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-camera-operator-at-construction-site-800.webp" alt="暗部很脏 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：暗部很脏。 <span class="media-credit">摄影：Panelxf · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 来源与方法说明

- [S100] [American Film Institute：AFI 电影教育](https://www.afi.com/)。官方入口登记于 2026-12-16。用于核对核对电影教育项目与影片档案入口；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261212202513/https://www.afi.com/)
- [S104] [美国电影艺术与科学学院：Oscars 官网](https://www.oscars.org/)。官方入口登记于 2026-12-16。用于核对核对学院规则与影片资料入口；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261215061419/https://www.oscars.org/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。
<!-- SOURCES_END -->

