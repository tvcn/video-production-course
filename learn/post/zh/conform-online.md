---
id: post.delivery.conform-online
site: post
type: article
lang: zh
route_role: core
translation_key: post.delivery.conform-online
translation_status: source
title: Conform / Online：套底、回批与母版
summary: Conform 不是把剪辑时间线换个软件打开。它要确认每一刀都回到原始素材、每一段都有足够 handles、每一个版本都能回到同一条母版。
slug: conform-online
aliases:
- conform-online
canonical_site: post
canonical_path: /article/conform-online/
status: published
diagram: /images/diagrams/zh/conform-online.svg
diagram_alt: Conform 与 Online 套底专题图解
diagram_caption: 示意：回批不是“打开成功”，是每一刀都能对回原素材并保留 handles。
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S28
- S29
- S13
test_context: 复核环境：Windows 11（RTX 3060）+ macOS 14（M1）；DaVinci Resolve 20 与 Premiere Pro 2025 复跑；不声称每台机器结果一致。
known_failures: 已知失败：旧版软件时间线不兼容；不同相机 Log 需重新映射；代理丢失时需回套原片。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.editing.cutting-points, post.deep.deep-asset-management, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="conform-online-core">
  <img src="/images/diagrams/zh/conform-online.svg" alt="Conform 与 Online 套底专题图解">
  <figcaption>示意：回批不是“打开成功”，是每一刀都能对回原素材并保留 handles。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：按顺序做，每一步都留下可复核的记录

结论：Conform 不是把剪辑时间线换个软件打开。它要确认每一刀都回到原始素材、每一段都有足够 handles、每一个版本都能回到同一条母版。

<p><strong>执行步骤</strong></p>
1. EDL/XML 的时码、帧率、reel 能对上
2. 每个剪辑点至少 12 帧 handles
3. 逐镜检查源文件、入出点、速度、变换
4. VFX 版本与母版分开
5. 母版唯一，平台版可追溯
6. 交付前完整看一遍母版

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

<p><strong>回批：EDL/XML 只是地址，不是素材</strong></p>
<p>从剪辑导出 EDL/XML/AAF 时，先确认 reel name、时间码、帧率、片段名四项能对上。文件名可以改，时间码不能丢。每个剪辑点至少留 12–24 帧 handles，给转场、稳定、降噪和调色留余地。</p><p>回批后逐镜检查：源文件、入点、出点、速度、变换、音频同步。不要用“总长度对了”判断，长度对不代表每一刀对。</p>

<p><strong>调色与 VFX 的顺序</strong></p>
<p>先做 VFX 再做最终调色，除非 VFX 需要调色后的背景做参考。把 VFX 放在调色前，合成师拿到的是中性素材；放在调色后，合成师要追着已经定稿的颜色做，很容易反复。</p><p>需要 VFX 的镜头单独建版本，不要在原时间线上直接改。每个版本写清“有/无 VFX、有/无字幕、有/无片头”，母版只有一个，版本可以很多。</p>

<p><strong>母版与版本：命名比软件重要</strong></p>
<p>母版只留一个：最高质量、无字幕、无片头、无平台压缩。平台版从母版派生，不反向修改母版。文件名写项目、日期、版本、状态，禁止 final/final2。</p><p>交付前打开母版完整看一遍，确认无黑帧、无离线素材、无错字幕、无音画不同步。工程归档时把 LUT、字体、音乐授权、输出预设一起收进去。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先确认设备、场景与验收条件 | 本页只判断：Conform 不是把剪辑时间线换个软件打开。 |
| 现场条件 | 现场做法：EDL/XML 的时码、帧率、reel 能对上 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

1. 导出前把变速、嵌套与转场拍平，或按剪辑软件流程烘焙并保留 handles。
2. 先做 30 秒试回批，核对 EDL/XML 的时码、帧率与 reel 三个字段，抽 2 条变速镜头逐帧检查。
3. 确认无误再回批整片；母版导出后抽 3 个变速点与 2 个转场对比动作是否一致。
4. 对不上的镜头退回剪辑重取，不靠调色软件手工修补时间线。

## 完整例子

代入本页对象复现一次：EDL/XML 的时码、帧率、reel 能对上

复算：EDL/XML 的 3 个字段（时码、帧率、reel）逐项对上，抽 2 条素材回套；0 处错位才通过，对不上的 1 条退回重取。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| XML 打开后时长对了，但每个变速镜头取错帧 | 导出前把变速和嵌套拍平 | 每个剪辑点至少 12 帧 handles | 逐镜检查源文件、入出点、速度、变换后帧号一致。 |
| 调色回了两天，客户发现动作不对 | 用 EDL/XML 核对时码、帧率、reel | 一次广告剪辑用了 120% 变速和大量嵌套 | 时码、帧率、reel 三项在两端一致。 |
| 时间线能在另一个软件打开，不代表能还原 | 每镜留够 handles 并逐镜回放 | 问题不是软件，是导出前没有把变速和嵌套拍平 | 每个剪辑点至少有 12 帧 handles 可供回批。 |

## 失败与修复

<ul>
<li><strong>120% 变速镜头回批后全部取错帧</strong>：导出前未把变速与嵌套拍平，也没留 handles；修复：套底前拍平嵌套与变速，或按剪辑软件官方流程烘焙并保留 handles。</li>
<li><strong>转场被拉长，时间线长度对但动作不对</strong>：只核对总时长，没有抽帧核对变速点与转场；修复：回批后抽 3 个变速点与 2 个转场逐帧对照，确认无误再交调色。</li>
<li><strong>调色做两天后客户发现动作不对，只能重做</strong>：Conform 前没有验证时间线可还原；修复：先做 30 秒试回批，核对时码、帧率与 reel 后再跑整片。</li>
</ul>

<p>一次广告剪辑用了 120% 变速和大量嵌套，XML 回批到调色软件后时间线长度对了，但每个变速镜头都取错帧，转场也被拉长。调色师做了两天，客户看片发现动作不对，只能回到剪辑重做。</p><p>问题不是软件，是导出前没有把变速和嵌套拍平，也没有留 handles。Conform 的第一步不是打开，是确认时间线可以被还原。</p>

## 可复用产出

<a href="../../assets/templates/conform-online-record.zh.md" download>下载Conform / Online：套底、回批与母版工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<figure data-media-id="post-conform-online-deep-check">
  <img src="/images/diagrams/zh/post-conform-online-check-zh.svg" width="1280" height="720" alt="Conform / Online：套底、回批与母版 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“XML 打开后时长对了，但每个变速镜头取错帧”，优先动作是“导出前把变速和嵌套拍平”，验证时看“逐镜检查源文件、入出点、速度、变换后帧号一致。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“120% 变速镜头回批后全部取错帧：导出前未把变速与嵌套拍平，也没留 handles；修复：套底前拍平嵌套与变速，或按剪辑软件官方流程烘焙并保留 handles。”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“EDL/XML 的时码、帧率、reel 能对上。”作为第一项，配合“导出前把变速、嵌套与转场拍平，或按剪辑软件流程烘焙并保留 handles。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收

<p>只要片子要调色、要做 VFX、要输出多个平台版本，就需要一次 Online。纯剪、没有调色、直接导出的短片，可以在 NLE 里完成。判断标准不是片长，是“有没有回到原始素材”。</p><p>如果剪辑用了代理、转码、变速、嵌套，Online 必须回到原素材重做。拿着代理时间线直接调色，等于在低分辨率上做最终判断。</p>

<p>低成本：单机回批 + 基础核对，¥2,000–5,000。中成本：完整套底、调色、VFX 回批、版本输出，¥5,000–20,000。高成本：多机位、多版本、HDR、字幕/片头分离，¥20,000–60,000+。</p>

<ul><li>EDL/XML 的时码、帧率、reel 能对上。</li><li>每个剪辑点至少 12 帧 handles。</li><li>逐镜检查源文件、入出点、速度、变换。</li><li>VFX 版本与母版分开。</li><li>母版唯一，平台版可追溯。</li><li>交付前完整看一遍母版。</li></ul>





<figure class="article-photo" data-media-id="photo-post-production-studio-4038854593" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-production-studio-4038854593-400.webp 640w, /assets/media/derived/photo-post-production-studio-4038854593-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-production-studio-4038854593-800.webp" alt="Conform / Online：套底、回批与母版 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Conform / Online：套底、回批与母版。 <span class="media-credit">摄影：Atomic Taco from Seattle, WA, USA · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de-400.webp 640w, /assets/media/derived/photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de-800.webp" alt="Conform / Online：套底、回批与母版 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="934" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Conform / Online：套底、回批与母版。 <span class="media-credit">摄影：Pittigrilli · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [来源核查：这条视频最初是谁发的](https://context.tvcn.org/article/source-check/)，下游读 [多机位与直播：先把时间码、返送和录制锁死](https://shoot.tvcn.org/article/multicam-live/)，横向读 [母版交付：Master、QC、平台](https://post.tvcn.org/article/deep-master-delivery/)。

## 参考与延伸阅读

- [S28] [Netflix：合作伙伴帮助](https://partnerhelp.netflixstudios.com/) — 2026-11-26 访问。用于核对「母版与版本：命名比软件重要」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「先判断：什么时候需要 Online」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI：数字电影系统规范](https://www.dcimovies.com/dci-specification/) — 2026-11-26 访问。用于核对「回批：EDL/XML 只是地址，不是素材」一节的术语/方法/规则（DCI 数字电影规范，不是流媒体上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)
<!-- SOURCES_END -->

