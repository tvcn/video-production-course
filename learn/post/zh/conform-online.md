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
content_type: practical-guide
formats: []
stages: ["editing"]
---
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="conform-online-core">
  <img src="/images/diagrams/zh/conform-online.svg" alt="Conform 与 Online 套底专题图解">
  <figcaption>示意：回批不是“打开成功”，是每一刀都能对回原素材并保留 handles。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>Conform 不是把剪辑时间线换个软件打开。它要确认每一刀都回到原始素材、每一段都有足够 handles、每一个版本都能回到同一条母版。</strong></p>

## 执行步骤

1. EDL/XML 的时码、帧率、reel 能对上
2. 每个剪辑点至少 12 帧 handles
3. 逐镜检查源文件、入出点、速度、变换
4. VFX 版本与母版分开
5. 母版唯一，平台版可追溯
6. 交付前完整看一遍母版

## 回批：EDL/XML 只是地址，不是素材

<p>从剪辑导出 EDL/XML/AAF 时，先确认 reel name、时间码、帧率、片段名四项能对上。文件名可以改，时间码不能丢。每个剪辑点至少留 12–24 帧 handles，给转场、稳定、降噪和调色留余地。</p><p>回批后逐镜检查：源文件、入点、出点、速度、变换、音频同步。不要用“总长度对了”判断，长度对不代表每一刀对。</p>

## 调色与 VFX 的顺序

<p>先做 VFX 再做最终调色，除非 VFX 需要调色后的背景做参考。把 VFX 放在调色前，合成师拿到的是中性素材；放在调色后，合成师要追着已经定稿的颜色做，很容易反复。</p><p>需要 VFX 的镜头单独建版本，不要在原时间线上直接改。每个版本写清“有/无 VFX、有/无字幕、有/无片头”，母版只有一个，版本可以很多。</p>

## 母版与版本：命名比软件重要

<p>母版只留一个：最高质量、无字幕、无片头、无平台压缩。平台版从母版派生，不反向修改母版。文件名写项目、日期、版本、状态，禁止 final/final2。</p><p>交付前打开母版完整看一遍，确认无黑帧、无离线素材、无错字幕、无音画不同步。工程归档时把 LUT、字体、音乐授权、输出预设一起收进去。</p>

## 操作步骤

<ol><li>导出前把变速、嵌套与转场拍平，或按剪辑软件流程烘焙并保留 handles。</li><li>先做 30 秒试回批，核对 EDL/XML 的时码、帧率与 reel 三个字段，抽 2 条变速镜头逐帧检查。</li><li>确认无误再回批整片；母版导出后抽 3 个变速点与 2 个转场对比动作是否一致。</li><li>对不上的镜头退回剪辑重取，不靠调色软件手工修补时间线。</li></ol>

## 完整例子

代入本页对象复现一次：EDL/XML 的时码、帧率、reel 能对上

复算：EDL/XML 的 3 个字段（时码、帧率、reel）逐项对上，抽 2 条素材回套；0 处错位才通过，对不上的 1 条退回重取。

## 失败与修复

<ul>
<li><strong>120% 变速镜头回批后全部取错帧</strong>：导出前未把变速与嵌套拍平，也没留 handles；修复：套底前拍平嵌套与变速，或按剪辑软件官方流程烘焙并保留 handles。</li>
<li><strong>转场被拉长，时间线长度对但动作不对</strong>：只核对总时长，没有抽帧核对变速点与转场；修复：回批后抽 3 个变速点与 2 个转场逐帧对照，确认无误再交调色。</li>
<li><strong>调色做两天后客户发现动作不对，只能重做</strong>：Conform 前没有验证时间线可还原；修复：先做 30 秒试回批，核对时码、帧率与 reel 后再跑整片。</li>
</ul>

<p>一次广告剪辑用了 120% 变速和大量嵌套，XML 回批到调色软件后时间线长度对了，但每个变速镜头都取错帧，转场也被拉长。调色师做了两天，客户看片发现动作不对，只能回到剪辑重做。</p><p>问题不是软件，是导出前没有把变速和嵌套拍平，也没有留 handles。Conform 的第一步不是打开，是确认时间线可以被还原。</p>

## 可复用产出

<a href="../../assets/templates/conform-online-record.zh.md" download>下载Conform / Online：套底、回批与母版工作记录模板（Markdown）</a>

<figure data-media-id="post-conform-online-deep-check">
  <img src="/images/diagrams/zh/post-conform-online-check-zh.svg" width="1280" height="720" alt="Conform / Online：套底、回批与母版 开工前三步现场核对示意图">
</figure>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | EDL/XML 的时码、帧率、reel 能对上。 | 通过/不通过，记日期 |
| 检查 2 | 每个剪辑点至少 12 帧 handles。 | 通过/不通过，记日期 |
| 检查 3 | 逐镜检查源文件、入出点、速度、变换。 | 通过/不通过，记日期 |
| 检查 4 | VFX 版本与母版分开。 | 通过/不通过，记日期 |
| 检查 5 | 母版唯一，平台版可追溯。 | 通过/不通过，记日期 |
| 检查 6 | 交付前完整看一遍母版。 | 通过/不通过，记日期 |

<figure class="article-photo" data-media-id="photo-post-production-studio-4038854593" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-production-studio-4038854593-400.webp 640w, /assets/media/derived/photo-post-production-studio-4038854593-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-production-studio-4038854593-800.webp" alt="Conform / Online：套底、回批与母版 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Conform / Online：套底、回批与母版。 <span class="media-credit">摄影：Atomic Taco from Seattle, WA, USA · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de-400.webp 640w, /assets/media/derived/photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-front-side-and-rear-side-of-hi-fi-audio-amplifier-de-800.webp" alt="Conform / Online：套底、回批与母版 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="934" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：Conform / Online：套底、回批与母版。 <span class="media-credit">摄影：Pittigrilli · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S28] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「母版与版本：命名比软件重要」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI：数字电影系统规范](https://www.dcimovies.com/dci-specification/) — 2026-11-26 访问。用于核对「回批：EDL/XML 只是地址，不是素材」一节的术语/方法/规则（DCI 数字电影规范，不是流媒体上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)

<!-- SOURCES_END -->
