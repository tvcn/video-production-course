---
id: shoot.camera.interval-shooting
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.camera.interval-shooting
translation_status: source
title: 延时摄影：定间隔，锁曝光
summary: 延时摄影先在开机前算“间隔 × 时长 ÷ 帧率 = 成片秒数”，再锁曝光与白平衡；相邻帧亮度跳变，成片就废了。
slug: interval-shooting
aliases:
- interval-shooting
- time-lapse
canonical_site: shoot
canonical_path: /article/interval-shooting/
status: published
diagram: /images/diagrams/zh/interval-shooting.svg
diagram_alt: 延时摄影：定间隔，锁曝光的三步结构示意图。
diagram_caption: 看“间隔 2 秒、拍 2 小时、25fps 成片约 144 秒”和“锁定曝光与白平衡为手动，避免逐帧亮度跳变”两处，判断成片时长和相邻帧亮度能不能同时成立。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 拍摄组
last_verified: '2026-11-30'
review_due: '2027-05-30'
depth: deep
deep_minutes: 9
sources: [S127, S132, S151]
related: [shoot.camera.frame-rate, shoot.camera.exposure, post.delivery.mastering]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>延时摄影不是把视频放快，而是隔一段时间拍一张，再按正常速度连放。先算成片秒数，再锁曝光；光线会变时，自动曝光逐帧跳变会把成片毁掉。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="interval-shooting-core">
  <img src="/images/diagrams/zh/interval-shooting.svg" alt="延时摄影：定间隔，锁曝光的三步结构示意图。">
  <figcaption>看“间隔 2 秒、拍 2 小时、25fps 成片约 144 秒”和“锁定曝光与白平衡为手动，避免逐帧亮度跳变”两处，判断成片时长和相邻帧亮度能不能同时成立。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-interval-shooting-deep-check">
  <img src="/images/diagrams/zh/shoot-interval-shooting-check-zh.svg" width="1280" height="720" alt="延时摄影：定间隔，锁曝光 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：定播放帧率（成片项目帧率）；定间隔。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：开机前先算成片秒数：间隔 2 秒、拍 2 小时、25fps 成片约 144 秒。

结论：延时摄影先在开机前算“间隔 × 时长 ÷ 帧率 = 成片秒数”，再锁曝光与白平衡；相邻帧亮度跳变，成片就废了。

<p><strong>先算时长，再锁曝光</strong></p>
<p>延时摄影的决策顺序是：先由间隔、拍摄时长和播放帧率算出成片秒数，确认电池与存储够用；再把曝光和白平衡锁成手动，避免跨帧跳变。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 本页算例：间隔 2 秒、拍 2 小时、25fps 得 3600 帧、约 144 秒 | 不是所有题材都适合：快速变化的主体用普通升格，延时适合缓慢、连续的变化 |
| 现场条件 | 固定机位，Light 会随日出/云影变化 | 自动曝光逐帧微调亮度，成片会呼吸式闪烁；自动白平衡会让颜色跳 |
| 来源边界 | 本页经验说明与可复算算例 | 经验数值只作示范，不替代现场实测与相机说明书 |

<p>光线会变时，宁可接受局部过曝或欠曝，也不要让自动模式逐帧改参数。</p>

## 怎么做

<p>间隔 2 秒拍 2 小时，是 7200 ÷ 2 = 3600 帧；25fps 播放，3600 ÷ 25 = 144 秒。这两个算式要写在场记里：第一个定拍多久，第二个定成片多长。先确认电池和存储能撑满 2 小时，再开机。</p>

<ol><li>定播放帧率（成片项目帧率），如 25fps。</li><li>定间隔，如 2 秒；用总时长 2 小时 = 7200 秒算帧数 7200 ÷ 2 = 3600 帧。</li><li>用帧数 ÷ 帧率算成片秒数：3600 ÷ 25 = 144 秒。</li><li>按 144 秒成片反推电池与存储余量，留 1 倍冗余。</li><li>曝光与白平衡拨到手动（M 档、固定 K 值），先试拍 3 张。</li><li>全程固定机位，按间隔拍摄；中途不碰相机参数。</li><li>回看成片前 10 帧与后 10 帧，确认亮度与色温没有跳变。</li></ol>

## 完整例子

条件：25fps 成片、间隔 2 秒、拍摄 2 小时（7200 秒）、固定机位拍云影的移动，不是客户案例。示例数字只作示范，不是实测数据。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 把成片项目设为 25fps | 1 个帧率，时间线与成片一致 |
| 2 | 设间隔 2 秒，算 7200 ÷ 2 = 3600 帧 | 1 个算式成立，间隔 2 秒写在场记 |
| 3 | 算 3600 ÷ 25 = 144 秒成片 | 1 个成片秒数，0 处靠拍完再猜长度 |
| 4 | 按 2 小时反推电池与存储，留 1 倍冗余 | 电池与存储各 1 条余量记录，0 处中途换电 |
| 5 | 曝光 M 档、白平衡固定，试拍 3 张 | 3 张亮度一致，色温 0 跳变 |
| 6 | 全程固定机位按间隔拍摄 | 2 小时 0 次参数改动，机位 0 位移 |
| 7 | 回看前 10 帧与后 10 帧 | 20 帧亮度色温一致，发现 1 处闪烁即重拍该段 |

失败对照：第 5 步若用自动曝光，日出时相机逐帧收光圈，成片出现呼吸式明暗跳动；改为 M 档锁定曝光、固定白平衡，重拍 1 条 30 帧样片确认无跳变再开全程。

最终决定：间隔 2 秒、7200 秒共 3600 帧、25fps 成片 144 秒、曝光白平衡全程手动、前后 20 帧无跳变，五条都过才算参数定对；自动曝光 0 处使用。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 已知间隔和拍摄时长，要算成片长度 | 帧数 = 时长 ÷ 间隔；成片秒数 = 帧数 ÷ 帧率 | 先定成片秒数，反推该拍多久 | 本页算例 7200 ÷ 2 ÷ 25 = 144 秒可被独立复算 |
| 光线会变化（日出、云影） | 曝光与白平衡锁手动，接受局部过曝欠曝 | 用后期去闪，但现场仍留手动记录 | 相邻帧亮度色温一致，0 处自动模式跳变 |
| 固定机位、供电有限 | 用总时长反推电池与存储，留 1 倍冗余 | 缩短拍摄时长或加大间隔 | 记录里同时出现间隔、总时长、余量三项 |

## 失败与修复

<ul><li><strong>自动曝光闪烁：</strong>相机逐帧改亮度，成片呼吸式跳动；改 M 档锁曝光、固定白平衡，重拍 1 条 30 帧样片确认。</li><li><strong>时长算错：</strong>把 2 小时当成 2 小时成片，电池与卡不够中途停拍；用 7200 ÷ 2 ÷ 25 = 144 秒先算清再开机。</li><li><strong>机位被碰：</strong>中途调参数碰动相机，画面跳一下；固定机位锁定云台，参数开机前一次设完。</li></ul>

## 可复用产出

<a href="../../assets/templates/interval-shooting-record.zh.md" download>下载延时摄影工作记录模板（Markdown）</a>

模板含条件表、间隔/时长/帧率算式、曝光锁定记录与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“已知间隔和拍摄时长，要算成片长度”，优先动作是“帧数 = 时长 ÷ 间隔；成片秒数 = 帧数 ÷ 帧率”，验证时看“本页算例 7200 ÷ 2 ÷ 25 = 144 秒可被独立复算”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“定播放帧率（成片项目帧率），如 25fps。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 场记里同时有间隔、拍摄时长和成片秒数，且算式可复算（本页为 7200 ÷ 2 ÷ 25 = 144 秒）。</li><li><strong>2.</strong> 曝光与白平衡为手动，前后 20 帧亮度与色温无跳变。</li><li><strong>3.</strong> 电池与存储余量按总时长预留，全程无中途换电或写满停拍。</li><li>能用「延时摄影：定间隔，锁曝光」的判断处理一个新案例，并写下依据。</li><li>在「延时摄影：定间隔，锁曝光」的练习里留下输入、观察与结果记录，别人能照着复核。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>固定机位拍一段 30 帧的样片，间隔 2 秒；一版自动曝光、一版手动锁定，逐帧比较亮度，选能直接成片的一版。</p>

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《延时摄影：定间隔，锁曝光》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 19 行、勾选检查项 0 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。





<figure class="article-photo" data-media-id="photo-shoot-video-assistant-referee-en-el-estadio-azteca-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-400.webp 640w, /assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-800.webp" alt="延时摄影：定间隔，锁曝光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：延时摄影：定间隔，锁曝光。 <span class="media-credit">摄影：ProtoplasmaKid · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-vancouver-film-school-production-site-2011-02-24" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-400.webp 640w, /assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-800.webp" alt="延时摄影：定间隔，锁曝光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：延时摄影：定间隔，锁曝光。 <span class="media-credit">摄影：vancouverfilmschool · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 来源与方法说明

- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S132] [Adorama：Adorama Learning Center](https://www.adorama.com/alc/)。官方入口登记于 2026-12-16。用于核对核对摄影摄像教学与器材文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261214235949/https://www.adorama.com/alc/)
- [S151] [BBC Academy：BBC Academy](https://www.bbc.co.uk/academy/en)。官方入口登记于 2026-12-16。用于核对核对广播电视制作与编辑培训资源；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261124025122/https://www.bbc.co.uk/academy/en)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。
<!-- SOURCES_END -->
