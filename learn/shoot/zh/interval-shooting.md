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
content_type: practical-guide
formats: []
stages: ["generation"]
---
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
</figure>

## 先看结论

<p><strong>延时摄影先在开机前算“间隔 × 时长 ÷ 帧率 = 成片秒数”，再锁曝光与白平衡；相邻帧亮度跳变，成片就废了。</strong></p>
<p>开机前先算成片秒数：间隔 2 秒、拍 2 小时、25fps 成片约 144 秒。</p>

## 先算时长，再锁曝光

<p>延时摄影的决策顺序是：先由间隔、拍摄时长和播放帧率算出成片秒数，确认电池与存储够用；再把曝光和白平衡锁成手动，避免跨帧跳变。</p>

## 适用范围与边界

<p>光线会变时，宁可接受局部过曝或欠曝，也不要让自动模式逐帧改参数。</p>
<ul><li>不是所有题材都适合：快速变化的主体用普通升格，延时适合缓慢、连续的变化</li><li>自动曝光逐帧微调亮度，成片会呼吸式闪烁；自动白平衡会让颜色跳</li><li>经验数值只作示范，不替代现场实测与相机说明书</li></ul>

## 操作步骤

<ol><li>定播放帧率（成片项目帧率），如 25fps。</li><li>定间隔，如 2 秒；用总时长 2 小时 = 7200 秒算帧数 7200 ÷ 2 = 3600 帧。</li><li>用帧数 ÷ 帧率算成片秒数：3600 ÷ 25 = 144 秒。</li><li>按 144 秒成片反推电池与存储余量，留 1 倍冗余。</li><li>曝光与白平衡拨到手动（M 档、固定 K 值），先试拍 3 张。</li><li>全程固定机位，按间隔拍摄；中途不碰相机参数。</li><li>回看成片前 10 帧与后 10 帧，确认亮度与色温没有跳变。</li></ol>

## 现场核对表

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 步骤 1 | 定播放帧率（成片项目帧率），如 25fps。 | 通过/不通过，记日期 |
| 步骤 2 | 定间隔，如 2 秒；用总时长 2 小时 = 7200 秒算帧数 7200 ÷ 2 = 3600 帧。 | 通过/不通过，记日期 |
| 步骤 3 | 用帧数 ÷ 帧率算成片秒数：3600 ÷ 25 = 144 秒。 | 通过/不通过，记日期 |
| 步骤 4 | 按 144 秒成片反推电池与存储余量，留 1 倍冗余。 | 通过/不通过，记日期 |
| 步骤 5 | 曝光与白平衡拨到手动（M 档、固定 K 值），先试拍 3 张。 | 通过/不通过，记日期 |
| 步骤 6 | 全程固定机位，按间隔拍摄；中途不碰相机参数。 | 通过/不通过，记日期 |
| 步骤 7 | 回看成片前 10 帧与后 10 帧，确认亮度与色温没有跳变。 | 通过/不通过，记日期 |

## 常见错误

<p>若「定播放帧率（成片项目帧率），如 25fps」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：预算延时 2 小时、间隔 2 秒、25fps。先算 7200 除以 2 得 3600 帧，再除以 25 得 144 秒；按 144 秒反推电池和存储留一倍余量；用 M 档锁曝光和白平衡，先拍 30 帧样片确认无闪烁。</p>

## 失败与修复

<ul><li><strong>自动曝光闪烁：</strong>相机逐帧改亮度，成片呼吸式跳动；改 M 档锁曝光、固定白平衡，重拍 1 条 30 帧样片确认。</li><li><strong>时长算错：</strong>把 2 小时当成 2 小时成片，电池与卡不够中途停拍；用 7200 ÷ 2 ÷ 25 = 144 秒先算清再开机。</li><li><strong>机位被碰：</strong>中途调参数碰动相机，画面跳一下；固定机位锁定云台，参数开机前一次设完。</li></ul>

## 可复用产出

<a href="../../assets/templates/interval-shooting-record.zh.md" download>下载延时摄影工作记录模板（Markdown）</a>

模板含条件表、间隔/时长/帧率算式、曝光锁定记录与验收栏；验收“延时摄影：定间隔，锁曝光”只认可观察事实：参数表与风格标签都不能代替现场结论。

<figure class="article-photo" data-media-id="photo-shoot-video-assistant-referee-en-el-estadio-azteca-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-400.webp 640w, /assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-video-assistant-referee-en-el-estadio-azteca-1-800.webp" alt="延时摄影：定间隔，锁曝光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：延时摄影：定间隔，锁曝光。 <span class="media-credit">摄影：ProtoplasmaKid · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-vancouver-film-school-production-site-2011-02-24" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-400.webp 640w, /assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-vancouver-film-school-production-site-2011-02-24-800.webp" alt="延时摄影：定间隔，锁曝光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：延时摄影：定间隔，锁曝光。 <span class="media-credit">摄影：vancouverfilmschool · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S127] [LEE Filters：彩色效果滤镜](https://www.leefilters.com/lighting/colour-effect-1.html)。参考资料核对日期：2026-12-16。用于核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S132] [Adorama：Adorama Learning Center](https://www.adorama.com/alc/)。参考资料核对日期：2026-12-16。用于核对摄影摄像教学与器材文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261214235949/https://www.adorama.com/alc/)
- [S151] [BBC Academy：BBC Academy](https://www.bbc.co.uk/academy/en)。参考资料核对日期：2026-12-16。用于核对广播电视制作与编辑培训资源；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261124025122/https://www.bbc.co.uk/academy/en)

<!-- SOURCES_END -->
