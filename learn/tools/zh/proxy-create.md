---
id: tools.tutorial.proxy-create
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.proxy-create
translation_status: source
title: 代理生成：剪辑不卡
summary: 代理按时间线和交付分辨率生成，别用完整分辨率硬剪；代理不对，字幕和构图会错。
slug: proxy-create
aliases:
- proxy-create
canonical_site: tools
canonical_path: /article/proxy-create/
status: published
diagram: /images/diagrams/zh/proxy-create.svg
diagram_alt: 代理生成：剪辑不卡的结构示意图。
diagram_caption: 看“按按四分之一分辨率生成 ProRes Proxy，放独立 SSD”和“放独立 SSD”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.delivery.publish-checklist, tools.capability.reflector, shoot.camera.composition]
source_kind: sourced
sources:
- S34
- S60
- S60
---
<!-- DEEP_DIVE_START -->
<p>生成代理时不要改文件名，也不要换目录结构。剪辑软件靠原名和时间码回批；改名会让回批变成手工找文件。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="proxy-create-core">
  <img src="/images/diagrams/zh/proxy-create.svg" alt="代理生成：剪辑不卡的结构示意图。">
  <figcaption>看“按按四分之一分辨率生成 ProRes Proxy，放独立 SSD”和“放独立 SSD”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-proxy-create-deep-check">
  <img src="/images/diagrams/zh/tools-proxy-create-check-zh.svg" width="1280" height="720" alt="代理生成：剪辑不卡 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：按四分之一分辨率生成 ProRe；放独立 SSD。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：代理分辨率按时间线需要选：多机位 4K 可以降到 1080p 或 720p，但帧率和色彩空间要跟原素材一致

结论：代理按时间线和交付分辨率生成，别用完整分辨率硬剪；代理不对，字幕和构图会错。

<p><strong>代理要保留原名、时间码和卷名</strong></p>
<p>代理分辨率按时间线需要选：多机位 4K 可以降到 1080p 或 720p，但帧率和色彩空间要跟原素材一致。</p>

<p><strong>代理规格：能剪、能回套、不丢原片</strong></p>
<p>代理不是“压小就行”。要在同一时间码、同一帧率、同一文件名下回套原片；否则剪辑一换回原片就错位。</p>
<ol><li>常用：1080p ProRes Proxy 或 H.264 高码率，帧率与源一致，音频保留。</li><li>文件名加 <code>_proxy</code>，不要改卷名和 reel；回套用原始媒体路径。</li><li>原片单独存放，代理单独项目；不要在代理上做最终调色。</li></ol>
<p>验收：随机抽一个剪切点，回套原片后帧位不偏移；音频同步不掉。偏移就检查帧率和时间码。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：按四分之一分辨率生成 ProRes Proxy，放独立 SSD… | 代理不是交付。输出母版前确认时间线链接的是原素材；链接代理直接导出，画质会掉一档 |
| 现场条件 | 现场做法：按四分之一分辨率生成 ProRes Proxy | 别用代理做最终导出；一换回原片，字幕位置全偏 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>代理不是交付。输出母版前确认时间线链接的是原素材；链接代理直接导出，画质会掉一档。</p>

## 怎么做

<p>按四分之一分辨率生成 ProRes Proxy，放独立 SSD；回套时检查时间码和构图。</p>

<ol><li>按四分之一分辨率生成 ProRes Proxy。</li><li>放独立 SSD。</li><li>回套时检查时间码和构图。</li></ol>

## 完整例子

条件：代理按时间线和交付分辨率生成

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 按四分之一分辨率生成 ProRes Proxy | 代理是四分之一分辨率 ProRes Proxy |
| 2 | 放独立 SSD | 时间线和代理命名能对应回原片。 |
| 3 | 回套时检查时间码和构图 | 回套后时间码和构图与代理版一致。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 代理不是交付。输出母版前确认时间线链接的是原素材 | 按四分之一分辨率生成 ProRes Proxy。 | 放独立 SSD。 | 代理是四分之一分辨率 ProRes Proxy |
| 别用代理做最终导出；一换回原片，字幕位置全偏。 | 回套时检查时间码和构图。 | 只做到“代理是四分之一分辨率 ProRes Proxy | 时间线和代理命名能对应回原片。 |
| 代理按时间线和交付分辨率生成 | 代理分辨率按时间线需要选：多机位 4K 可以降到 1080p 或 720p，但帧率和色彩空间要跟原素材一致 | 别用代理做最终导出；一换回原片，字幕位置全偏。 | 回套后时间码和构图与代理版一致。 |

## 失败与修复

<p>别用代理做最终导出；一换回原片，字幕位置全偏。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“代理是四分之一分辨率 ProRes Proxy，放在独立 SSD”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“时间线和代理命名能对应回原片”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用代理做最终导出；一换回原片，字幕位置全偏。</li></ul>

## 可复用产出

<a href="../../assets/templates/proxy-create-record.zh.md" download>下载代理生成：剪辑不卡工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“代理不是交付。输出母版前确认时间线链接的是原素材”，优先动作是“按四分之一分辨率生成 ProRes Proxy。”，验证时看“代理是四分之一分辨率 ProRes Proxy”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“按四分之一分辨率生成 ProRes Proxy。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 代理是四分之一分辨率 ProRes Proxy，放在独立 SSD。</li><li><strong>2.</strong> 时间线和代理命名能对应回原片。</li><li><strong>3.</strong> 回套后时间码和构图与代理版一致。</li></ul>

<ul><li>代理是四分之一分辨率 ProRes Proxy，放在独立 SSD。</li><li>时间线和代理命名能对应回原片。</li><li>回套后时间码和构图与代理版一致。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“按按四分之一分辨率生成 ProRes Proxy，放独立 SSD”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>



<figure class="article-photo" data-media-id="photo-tools-2012-blackmagic-cinema-camera-back-2013-cp" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-2012-blackmagic-cinema-camera-back-2013-cp-400.webp 640w, /assets/media/derived/photo-tools-2012-blackmagic-cinema-camera-back-2013-cp-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-2012-blackmagic-cinema-camera-back-2013-cp-800.webp" alt="代理生成：剪辑不卡 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：代理生成：剪辑不卡。 <span class="media-credit">摄影：Morio · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-agfa-f28mm-ver-01-02" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-agfa-f28mm-ver-01-02-400.webp 640w, /assets/media/derived/photo-tools-agfa-f28mm-ver-01-02-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-agfa-f28mm-ver-01-02-800.webp" alt="代理生成：剪辑不卡 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1023" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：代理生成：剪辑不卡。 <span class="media-credit">摄影：Alexey V. Kurochkin · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [剪辑、调色与声音](https://tvcn.org/article/path-post/)，下游读 [代理流程：先能剪，再谈画质](https://post.tvcn.org/article/proxy-workflow/)，横向读 [多机位同步：时间码与手动](https://tools.tvcn.org/article/sync-multicam/)。

## 参考与延伸阅读

- [S34] [Adobe：Premiere Pro 官方指南](https://helpx.adobe.com/premiere-pro/user-guide.html) — 2026-11-26 访问。用于核对「代理要保留原名、时间码和卷名」一节的术语/方法/规则（Premiere Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20250821095308/https://helpx.adobe.com/premiere-pro/user-guide.html)
- [S60] [Apple：Final Cut Pro 官方指南](https://support.apple.com/guide/final-cut-pro/welcome/mac) — 2026-11-26 访问。用于核对「代理规格：能剪、能回套、不丢原片」一节的术语/方法/规则（Final Cut Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261013053118/https://support.apple.com/guide/final-cut-pro/welcome/mac)
<!-- SOURCES_END -->

