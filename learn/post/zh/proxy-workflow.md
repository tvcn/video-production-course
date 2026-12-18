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
  <figcaption>对照<a href="https://post.tvcn.org/article/deep-dialogue-edit/">对白剪辑：让停顿说话</a>：看“对白剪辑的四拍 结构图：看各步之间的顺序与判断点 信息：这一句给了什么 反应：听的人怎么变 呼吸：停顿放在哪 重叠：谁抢谁的话”，再回本页核“代理不是降低成片质量，是让剪辑先跑起来”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：代理分辨率按时间线需求选，不要一律最小

结论：代理不是降低成片质量，是让剪辑先跑起来；原始素材永远留在旁边。

<p><strong>代理是剪辑副本，不是交付文件</strong></p>
<p>代理分辨率按时间线需求选，不要一律最小；多机位项目先测一台机器同时播放几条，再决定码率。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：代理用 ProRes Proxy 或四分之一分辨率，放独立 SSD… | 代理和原素材必须能一一对应。改名、丢时间码或混放不同帧率，会让回批变成手工找文件。交付前检查母版链接的是原素材，不是代理 |
| 现场条件 | 现场做法：用 ProRes Proxy 或四分之一分辨率生成代理，放在独立 SSD | 别把代理当母版；回套前交付，画质会露馅 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>代理和原素材必须能一一对应。改名、丢时间码或混放不同帧率，会让回批变成手工找文件。交付前检查母版链接的是原素材，不是代理。</p>

## 怎么做

<p>3 条机位的 4K 原素材剪不动，代理是让剪辑先跑起来，不是降低成片质量。先在 1 台机器上测 3 条流，再生成四分之一分辨率代理；交付前抽 3 个镜头回套原始，母版 0 处指向代理。</p>

<ol><li>先在 1 台机器上测 3 条 4K 流播放。</li><li>生成四分之一分辨率代理，保留原文件名、时间码和卷名。</li><li>代理放独立 SSD，原始设只读。</li><li>时间线只用代理剪 3 条机位，记下 3 个入点。</li><li>交付前回套原始，随机抽 3 个镜头核对分辨率与细节。</li><li>输出母版前再查 1 次媒体链接。</li></ol>

## 完整例子

条件：3 条机位 4K 原素材、四分之一分辨率代理放独立 SSD、1 台机器同时播放 3 条、回套后抽 3 个镜头核对的复合演练，不是客户案例。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先在 1 台机器上测 3 条 4K 流播放 | 3 条里至少 2 条掉帧，确认需要代理 |
| 2 | 生成四分之一分辨率代理，保留原文件名、时间码和卷名 | 3 条机位各有 1 套代理，0 个文件名被改 |
| 3 | 代理放独立 SSD，原始设只读 | 2 类文件分 2 块盘存放，原始 0 处被写入 |
| 4 | 时间线只用代理剪 3 条机位，记下 3 个入点 | 3 条同时播放 0 掉帧，3 个入点可查 |
| 5 | 交付前回套原始，随机抽 3 个镜头核对分辨率与细节 | 3 个镜头都回到 4K，0 个仍是代理 |
| 6 | 输出母版前再查 1 次媒体链接 | 母版 0 处指向代理，1 份清单记录回套结果 |

失败对照：第 5 步若只回套 1 个镜头就导出，另外 2 个镜头会在成片里糊掉；随机抽 3 个镜头全部回到 4K，才输出母版。

最终决定：3 套代理一一对应、3 条同播 0 掉帧、3 个抽检镜头回到 4K、母版 0 处指向代理，4 条都过才算交付；代理丢失时先回套，不用代理顶交付。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 3、1、3、3、1、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 代理和原素材必须能一一对应 | 用 ProRes Proxy 或四分之一分辨率生成代理 | 把原始素材设为只读，剪辑只碰代理。 | 代理和原始分盘存放，原始文件夹是只读的。 |
| 别把代理当母版；回套前交付，画质会露馅。 | 交付前回套原始，逐条确认没有误用代理。 | 只做到“代理和原始分盘存放 | 时间线只引用代理，文件名和路径能一一对应。 |
| 代理不是降低成片质量 | 代理分辨率按时间线需求选，不要一律最小 | 别把代理当母版；回套前交付，画质会露馅。 | 回套原始后随机抽三个镜头，分辨率和细节回到原档。 |

## 失败与修复

<ul><li><strong>代理当母版：</strong>回套前就交付，3 个镜头里有 1 个糊掉；交付前检查母版 0 处指向代理。</li><li><strong>改名或丢时间码：</strong>回套变成手工找文件，3 条机位对不上；生成代理时保留原文件名、时间码和卷名。</li><li><strong>只回套 1 个镜头：</strong>另外 2 个镜头仍是四分之一分辨率；随机抽 3 个全部回到 4K 后再输出。</li></ul>

## 可复用产出

<a href="../../assets/templates/proxy-workflow-record.zh.md" download>下载代理流程：先能剪，再谈画质工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 代理和原始分盘存放，原始文件夹是只读的。</li><li><strong>2.</strong> 时间线只引用代理，文件名和路径能一一对应。</li><li><strong>3.</strong> 回套原始后随机抽三个镜头，分辨率和细节回到原档。</li></ul>

<ul><li>代理和原始分盘存放，原始文件夹是只读的。</li><li>时间线只引用代理，文件名和路径能一一对应。</li><li>回套原始后随机抽三个镜头，分辨率和细节回到原档。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“用 ProRes Proxy 或四分之一分辨率生成代理，放在独立 SSD”；记下一个时间码和一处差异，再决定是否保留。</p>

<!-- DEEP_DIVE_START -->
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
上游读 [来源核查：这条视频最初是谁发的](https://context.tvcn.org/article/source-check/)，下游读 [代理生成：剪辑不卡](https://tools.tvcn.org/article/proxy-create/)，横向读 [对白剪辑：让停顿说话](https://post.tvcn.org/article/deep-dialogue-edit/)。

## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「代理是剪辑副本，不是交付文件」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->


