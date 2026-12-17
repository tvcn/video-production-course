---
id: post.assets.backup-recovery
site: post
type: article
lang: zh
route_role: core
translation_key: post.assets.backup-recovery
translation_status: source
title: 备份恢复：演一次恢复
summary: 备份不是复制完就算，随机抽一个文件恢复一次，才算验证。
slug: backup-recovery
aliases:
- backup-recovery
canonical_site: post
canonical_path: /article/backup-recovery/
status: published
diagram: /images/diagrams/zh/backup-recovery.svg
diagram_alt: 备份恢复：演一次恢复的结构示意图。
diagram_caption: 看“按 3-2-1：三份、两种介质、一份异地”和“随机抽一个文件恢复到另一台机器”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.vfx.cg-integration, post.vfx.cleanup, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S61
---
<!-- DEEP_DIVE_START -->
<p>别只复制不恢复；坏盘不会提前通知你。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="backup-recovery-core">
  <img src="/images/diagrams/zh/backup-recovery.svg" alt="备份恢复：演一次恢复的结构示意图。">
  <figcaption>看“按 3-2-1：三份、两种介质、一份异地”和“随机抽一个文件恢复到另一台机器”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-backup-recovery-deep-check">
  <img src="/images/diagrams/zh/post-backup-recovery-check-zh.svg" width="1280" height="720" alt="备份恢复：演一次恢复 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：按 3-2-1；随机抽一个文件恢复到另一台机器。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：三份：卡/机内、现场 SSD、备份盘

结论：备份不是复制完就算，随机抽一个文件恢复一次，才算验证。

<p><strong>3-2-1 落到桌面</strong></p>
<p>三份：卡/机内、现场 SSD、备份盘；两种介质：SSD/HDD 或 LTO；一份异地：云或另一栋楼。不要把 RAID 当备份，它只防盘坏，不防误删、勒索和火灾。</p><ol><li>拷卡后先做校验和，再格式化卡；没有两份可读副本，不要清卡。</li><li>现场 SSD 与备份盘分开供电、分开带走；不要放在同一个包里。</li><li>每天收工前看一次备份日志；失败要当场重跑，不要等回工作室。</li></ol>

<p><strong>恢复演练</strong></p>
<ol><li>随机抽一个文件，不要挑刚拷完的那个；从备份盘恢复到另一台机器。</li><li>打开或回套，确认能播放、能进 NLE；不要只看文件大小。</li><li>记录恢复耗时、路径、校验和；下次演练换一个人做。</li></ol><p>恢复演练每季度一次；项目交付前至少做一次。</p>

<p><strong>假备份</strong></p>
<ol><li>RAID 当备份：阵列重建时再坏一块，数据全没；RAID 不是版本历史。</li><li>同步盘当备份：删了本地，云也删；同步不是备份。</li><li>只备份到同一栋楼：火灾/水灾一起没；异地必须真的异地。</li><li>只复制不校验：坏文件静默通过，直到打开才发现。</li></ol>

<p><strong>恢复记录</strong></p>
<p>每次演练记：日期、随机文件、来源盘、校验和、恢复到哪台机器、打开结果、耗时、操作人。没有打开结果的演练，不算通过。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：3-2-1：三份、两种介质、一份异地；随机抽一个文件恢复到另一台机器，打开确认 | 本页只解决「备份恢复：演一次恢复」这一个问题；不替代 CG 合成：光、影、雾一起对、清理：去掉穿帮，不擦掉信息、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 |
| 现场条件 | 现场做法：按 3-2-1：三份、两种介质、一份异地 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「备份恢复：演一次恢复」这一个问题；不替代 CG 合成：光、影、雾一起对、清理：去掉穿帮，不擦掉信息、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

<p>3-2-1：三份、两种介质、一份异地；随机抽一个文件恢复到另一台机器，打开确认。</p>

<p>把这件事拆成现场能检查的动作。</p><ol><li>按 3-2-1：三份、两种介质、一份异地。</li><li>随机抽一个文件恢复到另一台机器。</li><li>打开确认能播放或能回套，记录恢复耗时。</li></ol>

## 完整例子

条件：备份不是复制完就算

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 按 3-2-1：三份、两种介质、一份异地 | 三份副本、两种介质、一份异地都能指认；每份都有校验和。 |
| 2 | 随机抽一个文件恢复到另一台机器 | 随机文件在另一台机器恢复成功，能播放或回套。 |
| 3 | 打开确认能播放或能回套，记录恢复耗时 | 恢复耗时、步骤、校验和有人记录；下次换人也能照做。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、3、2、1、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决「备份恢复：演一次恢复」这一个问题 | 按 3-2-1：三份、两种介质、一份异地。 | 随机抽一个文件恢复到另一台机器。 | 三份副本、两种介质、一份异地都能指认；每份都有校验和。 |
| 本页只解决「备份恢复：演一次恢复」这一个问题 | 打开确认能播放或能回套，记录恢复耗时。 | 只做到“三份备份、两种介质、一份异地都能指认”的形式 | 随机文件在另一台机器恢复成功，能播放或回套。 |
| 备份不是复制完就算 | 三份：卡/机内、现场 SSD、备份盘 | 第 3 条验收“恢复耗时和步骤有记录 | 恢复耗时、步骤、校验和有人记录；下次换人也能照做。 |

## 失败与修复

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“三份备份、两种介质、一份异地都能指认”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“随机文件在另一台机器恢复成功，能打开”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“恢复耗时和步骤有记录，下一次能照做”没人复核，交片时才发现。</li></ul>

## 可复用产出

<a href="../../assets/templates/backup-recovery-record.zh.md" download>下载备份恢复：演一次恢复工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“本页只解决「备份恢复：演一次恢复」这一个问题”，优先动作是“按 3-2-1：三份、两种介质、一份异地。”，验证时看“三份副本、两种介质、一份异地都能指认；每份都有校验和。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“按 3-2-1：三份、两种介质、一份异地。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<ul><li>三份副本、两种介质、一份异地都能指认；每份都有校验和。</li><li>随机文件在另一台机器恢复成功，能播放或回套。</li><li>恢复耗时、步骤、校验和有人记录；下次换人也能照做。</li><li>卡格式化前确认两份可读副本；备份日志无失败项。</li></ul>

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 三份备份、两种介质、一份异地都能指认。</li><li><strong>2.</strong> 随机文件在另一台机器恢复成功，能打开。</li><li><strong>3.</strong> 恢复耗时和步骤有记录，下一次能照做。</li></ul>

<ul><li>三份备份、两种介质、一份异地都能指认。</li><li>随机文件在另一台机器恢复成功，能打开。</li><li>恢复耗时和步骤有记录，下一次能照做。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“按 3-2-1：三份、两种介质、一份异地”；记下一个时间码和一处差异，再决定是否保留。</p>





<figure class="article-photo" data-media-id="photo-post-seihav-arriving-storeb-03-color-grade" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-seihav-arriving-storeb-03-color-grade-400.webp 640w, /assets/media/derived/photo-post-seihav-arriving-storeb-03-color-grade-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-seihav-arriving-storeb-03-color-grade-800.webp" alt="备份恢复：演一次恢复 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：备份恢复：演一次恢复。 <span class="media-credit">摄影：Marius Vassnes · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-oldanimationbuilding" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-oldanimationbuilding-400.webp 640w, /assets/media/derived/photo-post-oldanimationbuilding-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-oldanimationbuilding-800.webp" alt="备份恢复：演一次恢复 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：备份恢复：演一次恢复。 <span class="media-credit">摄影：Coolcaesar · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [第一次当导演：先保表演，再保机位](https://story.tvcn.org/article/directing-debut/)，下游读 [直播编码：码率、推流、备份](https://shoot.tvcn.org/article/live-encoding/)，横向读 [代理与缓存：别让硬盘先满](https://post.tvcn.org/article/proxy-cache/)。

## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「假备份」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

