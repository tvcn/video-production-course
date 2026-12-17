---
id: post.assets.proxy-cache
site: post
type: article
lang: zh
route_role: core
translation_key: post.assets.proxy-cache
translation_status: source
title: 代理与缓存：别让硬盘先满
summary: 代理和缓存要放在独立盘，别让剪辑盘先满；满了就会掉帧。
slug: proxy-cache
aliases:
- proxy-cache
canonical_site: post
canonical_path: /article/proxy-cache/
status: published
diagram: /images/diagrams/zh/proxy-cache.svg
diagram_alt: 代理与缓存：别让硬盘先满的结构示意图。
diagram_caption: 看“代理和缓存放第二块 SSD”和“系统盘留 20% 空间，剪辑盘不要红”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.editing.proxy-workflow, post.delivery.qc, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S60
---
<!-- DEEP_DIVE_START -->
<p>代理是低分辨率副本，用来剪辑；缓存是软件生成的预览文件，用来播放特效。删缓存不会丢原素材，删代理会让时间线离线；两者要分目录。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="proxy-cache-core">
  <img src="/images/diagrams/zh/proxy-cache.svg" alt="代理与缓存：别让硬盘先满的结构示意图。">
  <figcaption>看“代理和缓存放第二块 SSD”和“系统盘留 20% 空间，剪辑盘不要红”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-proxy-cache-deep-check">
  <img src="/images/diagrams/zh/post-proxy-cache-check-zh.svg" width="1280" height="720" alt="代理与缓存：别让硬盘先满 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：代理和缓存放第二块 SSD；系统盘留 20% 空间。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：代理放“Proxy”文件夹，缓存放软件默认缓存目录

结论：代理和缓存要放在独立盘，别让剪辑盘先满；满了就会掉帧。

<p><strong>代理和缓存不是一回事</strong></p>
<p>代理放“Proxy”文件夹，缓存放软件默认缓存目录；清理时只清缓存，不动代理。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：代理和缓存放第二块 SSD；系统盘留 20% 空间；剪辑盘满了先清缓存，不要删原始 | 不要用清理软件一键删“媒体缓存”。它可能把代理和原素材一起扫掉；先确认路径，再删 |
| 现场条件 | 现场做法：代理和缓存放第二块 SSD | 别删原始素材换空间；缓存可以重建，素材不能 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>不要用清理软件一键删“媒体缓存”。它可能把代理和原素材一起扫掉；先确认路径，再删。</p>

## 怎么做

<p>代理和缓存放第二块 SSD；系统盘留 20% 空间；剪辑盘满了先清缓存，不要删原始。</p>

<ol><li>代理和缓存放第二块 SSD。</li><li>系统盘留 20% 空间，剪辑盘不要红。</li><li>盘满先清缓存，不要删原始素材。</li></ol>

## 完整例子

条件：代理和缓存要放在独立盘

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 代理和缓存放第二块 SSD | 代理和缓存在第二块盘，剪辑盘仍有可用空间。 |
| 2 | 系统盘留 20% 空间，剪辑盘不要红 | 系统盘保留至少 20%，没有红色警告。 |
| 3 | 盘满先清缓存，不要删原始素材 | 清缓存后项目能重建，原始素材一条没少。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、20、20、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 不要用清理软件一键删“媒体缓存” | 代理和缓存放第二块 SSD。 | 系统盘留 20% 空间，剪辑盘不要红。 | 代理和缓存在第二块盘，剪辑盘仍有可用空间。 |
| 别删原始素材换空间；缓存可以重建，素材不能。 | 盘满先清缓存，不要删原始素材。 | 只做到“代理和缓存在第二块盘 | 系统盘保留至少 20%，没有红色警告。 |
| 代理和缓存要放在独立盘 | 代理放“Proxy”文件夹，缓存放软件默认缓存目录 | 别删原始素材换空间；缓存可以重建，素材不能。 | 清缓存后项目能重建，原始素材一条没少。 |

## 失败与修复

<p>别删原始素材换空间；缓存可以重建，素材不能。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“代理和缓存在第二块盘，剪辑盘仍有可用空间”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“系统盘保留至少 20%，没有红色警告”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别删原始素材换空间；缓存可以重建，素材不能。</li></ul>

## 可复用产出

<a href="../../assets/templates/proxy-cache-record.zh.md" download>下载代理与缓存：别让硬盘先满工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“不要用清理软件一键删“媒体缓存””，优先动作是“代理和缓存放第二块 SSD。”，验证时看“代理和缓存在第二块盘，剪辑盘仍有可用空间。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“代理和缓存放第二块 SSD。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 代理和缓存在第二块盘，剪辑盘仍有可用空间。</li><li><strong>2.</strong> 系统盘保留至少 20%，没有红色警告。</li><li><strong>3.</strong> 清缓存后项目能重建，原始素材一条没少。</li></ul>

<ul><li>代理和缓存在第二块盘，剪辑盘仍有可用空间。</li><li>系统盘保留至少 20%，没有红色警告。</li><li>清缓存后项目能重建，原始素材一条没少。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“代理和缓存放第二块 SSD”；记下一个时间码和一处差异，再决定是否保留。</p>



<figure class="article-photo" data-media-id="photo-post-color-grading-on-tortuga-verde-chelonia-mydas-san-pe" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-color-grading-on-tortuga-verde-chelonia-mydas-san-pe-400.webp 640w, /assets/media/derived/photo-post-color-grading-on-tortuga-verde-chelonia-mydas-san-pe-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-color-grading-on-tortuga-verde-chelonia-mydas-san-pe-800.webp" alt="代理与缓存：别让硬盘先满 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：代理与缓存：别让硬盘先满。 <span class="media-credit">摄影：Diego Delso · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-studio-f-r-elektronische-musik-lawo-ptr-wdr-colo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-studio-f-r-elektronische-musik-lawo-ptr-wdr-colo-400.webp 640w, /assets/media/derived/photo-post-studio-f-r-elektronische-musik-lawo-ptr-wdr-colo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-studio-f-r-elektronische-musik-lawo-ptr-wdr-colo-800.webp" alt="代理与缓存：别让硬盘先满 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：代理与缓存：别让硬盘先满。 <span class="media-credit">摄影：McNitefly · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [拍不演戏的人：别让他演，给他一件事做](https://story.tvcn.org/article/directing-nonactors/)，下游读 [后期工作站：NLE、代理、节点](https://tools.tvcn.org/article/deep-post-workstation/)，横向读 [备份恢复：演一次恢复](https://post.tvcn.org/article/backup-recovery/)。

## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「代理和缓存不是一回事」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

