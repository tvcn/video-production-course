---
id: post.editing.proxy-workflow
site: post
type: article
lang: zh
route_role: core
translation_key: post.editing.proxy-workflow
translation_status: source
title: 代理流程：先能剪，再谈画质
summary: 代理不是降低成片质量，是让剪辑先跑起来；原始素材永远留在旁边。
slug: proxy-workflow
aliases:
- proxy-workflow
canonical_site: post
canonical_path: /article/proxy-workflow/
status: published
diagram: /images/diagrams/zh/proxy-workflow.svg
diagram_alt: 代理流程：先能剪，再谈画质的结构示意图。
diagram_caption: 看“用 ProRes Proxy 或四分之一分辨率生成代理，放在独立 SSD”和“把原始素材设为只读，剪辑只碰代理”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.delivery.qc, post.sound.room-tone, shoot.camera.composition]
depth: deep
deep_minutes: 5
sources:
- S70
- S35
- S29
test_context: 复核环境：Windows 11（RTX 3060）+ macOS 14（M1）；DaVinci Resolve 20 与 Premiere
  Pro 2025 复跑；不声称每台机器结果一致。
known_failures: 已知失败：旧版软件时间线不兼容；不同相机 Log 需重新映射；代理丢失时需回套原片。
verified: 2026-11-22
source_kind: sourced
content_type: practical-guide
formats: []
stages: []
---
<p>代理解决的是“机器剪不动原素材”，不是“画质可以降”。生成代理时保留原文件名、时间码和卷名，剪辑完成后回批原素材，再输出母版。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="proxy-workflow-core">
  <img src="/images/diagrams/zh/proxy-workflow.svg" alt="代理流程：先能剪，再谈画质的结构示意图。">
  <figcaption>看“用 ProRes Proxy 或四分之一分辨率生成代理，放在独立 SSD”和“把原始素材设为只读，剪辑只碰代理”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-dialogue-edit-core">
  <img src="/images/diagrams/zh/deep-dialogue-edit.svg" width="1280" height="720" alt="代理流程：先能剪，再谈画质与对白剪辑：让停顿说话的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/deep-dialogue-edit/">对白剪辑：让停顿说话</a>：看“对白剪辑的四拍 结构图：看各步之间的顺序与判断点 信息：这一句给了什么 反应：听的人怎么变 呼吸：停顿放在哪 重叠：谁抢谁的话”，再回本页核“代理不是降低成片质量，是让剪辑先跑起来”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>代理不是降低成片质量，是让剪辑先跑起来；原始素材永远留在旁边。</strong></p>

## 代理是剪辑副本，不是交付文件

<p>代理分辨率按时间线需求选，不要一律最小；多机位项目先测一台机器同时播放几条，再决定码率。</p>

## 适用范围与边界

<p>代理和原素材必须能一一对应。改名、丢时间码或混放不同帧率，会让回批变成手工找文件。交付前检查母版链接的是原素材，不是代理。</p>
<ul><li>别把代理当母版；回套前交付，画质会露馅</li></ul>

## 操作步骤

<ol><li>先在 1 台机器上测 3 条 4K 流播放。</li><li>生成四分之一分辨率代理，保留原文件名、时间码和卷名。</li><li>代理放独立 SSD，原始设只读。</li><li>时间线只用代理剪 3 条机位，记下 3 个入点。</li><li>交付前回套原始，随机抽 3 个镜头核对分辨率与细节。</li><li>输出母版前再查 1 次媒体链接。</li></ol>

## 完整例子

<p>教学假设：4K 三机位访谈。先测三条 4K 流是否卡；生成四分之一分辨率代理，保留原文件名、时间码和卷名；代理放独立 SSD，原始设只读；用代理剪三个入点再回套原素材，确认偏移为 0。</p>

## 失败与修复

<ul><li><strong>代理当母版：</strong>回套前就交付，3 个镜头里有 1 个糊掉；交付前检查母版 0 处指向代理。</li><li><strong>改名或丢时间码：</strong>回套变成手工找文件，3 条机位对不上；生成代理时保留原文件名、时间码和卷名。</li><li><strong>只回套 1 个镜头：</strong>另外 2 个镜头仍是四分之一分辨率；随机抽 3 个全部回到 4K 后再输出。</li></ul>

## 可复用产出

<a href="../../assets/templates/proxy-workflow-record.zh.md" download>下载代理流程：先能剪，再谈画质工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 代理和原始分盘存放，原始文件夹是只读的。 | 通过/不通过，记日期 |
| 检查 2 | 时间线只引用代理，文件名和路径能一一对应。 | 通过/不通过，记日期 |
| 检查 3 | 回套原始后随机抽三个镜头，分辨率和细节回到原档。 | 通过/不通过，记日期 |

## 深读
<p><strong>约 5 分钟。</strong> 代理不是画质降级，是让剪辑先跑起来。原素材不动，代理只负责响应速度。</p>
### 什么时候需要代理
<p>4K 以上、多机位、老机器，剪起来卡就做代理。1080 单轨流畅就不必，别为了流程而流程。</p><p>代理分辨率按时间线定，别做比时间线还大的代理。时间线 1080，代理也 1080 足够。</p>
### 代理怎么生成
<p>保持文件名、时间码、卷号一致，放在独立 Proxy 文件夹。不要覆盖原素材，也不要改原素材的目录结构。</p><p>生成后先抽三个镜头检查，确认声音和色彩没有丢。代理可以糊，但不能没有声。</p>
### 回套和输出
<p>剪完先锁定剪辑，再回套原素材。回套后检查变速、字幕和转场，代理和原素材的时长可能差一帧。</p><p>交付一定用原素材输出，代理只留在工程里。把代理当母版，画质会在最需要的时候掉下去。</p>
### 代理的命名和目录
<p>原素材在 Camera，代理在 Proxy，工程在 Project。三个文件夹不混。</p><p>代理文件名加 _proxy，回套时一眼能认。不要改原文件名。</p>
### 多机位代理
<p>多机位先做同一分辨率和帧率的代理，否则时间线会拒绝。</p><p>代理生成后先合一次板，确认声音和机位没问题，再开始剪。</p>
### 代理流程，十项确认
<ul><li>只在高分辨率或多机位时做</li><li>代理文件名与原素材一致</li><li>代理放在独立文件夹</li><li>不覆盖原素材</li><li>保留时间码和卷号</li><li>生成后抽查三条</li><li>剪辑用代理</li><li>回套前锁定剪辑</li><li>回套后查变速字幕</li><li>交付用原素材</li></ul><p>代理是脚手架，不是房子。剪完要拆，交付不能住在里面。</p>
### 只剩五分钟时
<ul><li>只在高分辨率或多机位做</li><li>代理文件名与原素材一致</li><li>代理放独立文件夹</li><li>生成后抽查三条</li><li>锁定剪辑再回套</li><li>交付用原素材</li></ul><p>代理让剪辑先跑起来，原素材让片子最后站得住。代理坏了可以重做，原素材丢了没有第二次。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-post-video-editing-machine-of-padmashree-dr-robin-banerje" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-editing-machine-of-padmashree-dr-robin-banerje-400.webp 640w, /assets/media/derived/photo-post-video-editing-machine-of-padmashree-dr-robin-banerje-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-editing-machine-of-padmashree-dr-robin-banerje-800.webp" alt="代理流程：先能剪，再谈画质 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：代理流程：先能剪，再谈画质。 <span class="media-credit">摄影：পাপৰি বৰা · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-splice-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-4-400.webp 640w, /assets/media/derived/photo-post-splice-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-4-800.webp" alt="代理流程：先能剪，再谈画质 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：代理流程：先能剪，再谈画质。 <span class="media-credit">摄影：White74 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「代理是剪辑副本，不是交付文件」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
