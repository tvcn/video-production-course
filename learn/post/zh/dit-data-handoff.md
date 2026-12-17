---
id: post.assets.dit-data-handoff
site: post
type: article
lang: zh
route_role: core
translation_key: post.assets.dit-data-handoff
translation_status: source
title: DIT 与数据交接：现场到后期的第一次交接
summary: DIT 不是拷卡。它要保证每张卡有校验、每份素材有三份、每个文件名能回到场记、每个代理能对应原素材。
slug: dit-data-handoff
aliases:
- dit-data-handoff
canonical_site: post
canonical_path: /article/dit-data-handoff/
status: published
diagram: /images/diagrams/zh/dit-data-handoff.svg
diagram_alt: DIT 数据交接专题图解
diagram_caption: 示意：校验值、备份位置、代理路径和场记必须写在同一份交接报告里。
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S70
- S35
- S29
test_context: 复核环境：Windows 11（RTX 3060）+ macOS 14（M1）；DaVinci Resolve 20 与 Premiere Pro 2025 复跑；不声称每台机器结果一致。
known_failures: 已知失败：旧版软件时间线不兼容；不同相机 Log 需重新映射；代理丢失时需回套原片。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.editing.edit-pacing, post.editing.fine-cut, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="dit-data-handoff-core">
  <img src="/images/diagrams/zh/dit-data-handoff.svg" alt="DIT 数据交接专题图解">
  <figcaption>示意：校验值、备份位置、代理路径和场记必须写在同一份交接报告里。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：按顺序做，每一步都留下可复核的记录

结论：DIT 不是拷卡。它要保证每张卡有校验、每份素材有三份、每个文件名能回到场记、每个代理能对应原素材。

<p><strong>执行步骤</strong></p>
1. 每张卡拷完有校验清单
2. 至少三份备份，且不在同一物理位置
3. 原始目录保留，改名有记录
4. 代理与原素材同帧率、同时码、同文件名
5. 交接报告含卡号、片段、时长、异常
6. 卡格式化前有书面确认

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

<p><strong>拷卡与校验：校验值不是可选项</strong></p>
<p>用支持校验的软件拷卡，生成 MD5/xxHash 清单。拷完不要只看文件数量，跑一次校验；校验失败就重拷，不要“再试一次就好了”。卡上文件保持原始目录，不要边拷边改名。</p><p>素材命名在拷完后做：项目_日期_机位_卡号_片段。改名要写进报告，不要改到无法回溯。原始卡保留到杀青，不要提前 reused。</p>

<p><strong>代理与交接：让剪辑一打开就能剪</strong></p>
<p>代理要和原素材同帧率、同时间码、同文件名，否则回批会对不上。代理分辨率按剪辑机器定，1080p 或 720p 都行；码率太低会让剪辑师误判噪点。</p><p>交接包：原始素材、代理、校验清单、场记、音频、LUT、报告。报告写清每个机位的卡号、片段数、总时长、异常（坏帧、跳卡、录音断）。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：三份不是三块硬盘放在同一个包里。至少一份在不同物理位置，或当天带回办公室 | 本页只判断：DIT 不是拷卡。 |
| 现场条件 | 现场做法：每张卡拷完有校验清单 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

1. 收工前把素材拷成 3 份：一块随身 SSD、一块放酒店保险箱的硬盘、一份当天寄回或上传。
2. 确认三份位于不同地点，记录每份介质编号、文件名与校验值，未确认前不格式化相机卡。
3. 从三份各随机抽 1 个文件回放，核对文件名与时长 2 项，发现坏块立即重拷。
4. 把备份位置、校验值与交接人写进交接单，离开现场前把副本位置发给后期负责人。

## 完整例子

条件：2 天外景共 4 张 128GB 卡。DIT 每张卡拷完先算校验值，做到 3 份副本：现场 2 份分开放置、1 份当天带回办公室；代理路径与场记写进同一份交接报告。第 1 天收工前随机抽 1 个文件从备份恢复，记录耗时 30 秒且校验一致，第 2 张卡才允许格式化。

复算：4×128GB＝512GB 原始素材，3 份副本不少于 1.5TB，抽检 1 个文件 30 秒恢复；按同一公式核对交接单上的文件数与容量，对不上就不签字。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 三份备份都在同一间酒店房间 | 三份分开放置：随身、保险箱、当天寄回 | 每份备份贴标签：项目、日期、内容、校验清单文件名 | 至少三份备份，且不在同一物理位置。 |
| 房间断电，笔记本耗尽，两块硬盘被水淹 | 卡拷完立即生成校验清单 | 一次外地拍摄，DIT 做了三份备份，全部放在同一间酒店房间 | 每张卡拷完有校验清单，原始目录保留。 |
| 拷卡不等于备份完成 | 换设备读回一份确认可用 | 补救只能回现场重拍 | 随机取一份能在另一台机器上读回。 |

## 失败与修复

<ul>
<li><strong>三份备份放在同一间房，断电泡水后同时失效</strong>：备份只有数量，没有地理隔离；修复：改为一份随身、一份酒店保险箱、一份当天寄回或上传。</li>
<li><strong>第二天开机才发现笔记本电池耗尽、硬盘进包进水</strong>：设备同处一室且没有防水与供电冗余；修复：备份介质分开放置，离开现场前抽 1 个文件回放核验。</li>
<li><strong>现场素材只剩单份，只能回现场重拍</strong>：收工前没有核对三份备份的校验值与位置；修复：交接单写明 3 个位置与校验值，未确认三份完成前不格式化卡。</li>
</ul>

<p>一次外地拍摄，DIT 做了三份备份，全部放在同一间酒店房间：两块移动硬盘、一台笔记本。第二天房间断电，笔记本电池耗尽，两块硬盘在同一个包里被水淹。三份备份同时失效。</p><p>补救只能回现场重拍。真正的三份备份要有地理隔离：一份随身、一份酒店保险箱、一份当天寄回/上传。备份不是数量，是位置。</p>

<figure data-media-id="post-dit-data-handoff-deep-check">
  <img src="/images/diagrams/zh/post-dit-data-handoff-check-zh.svg" width="1280" height="720" alt="DIT 与数据交接：现场到后期的第一次交接 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“三份备份都在同一间酒店房间”，优先动作是“三份分开放置：随身、保险箱、当天寄回”，验证时看“至少三份备份，且不在同一物理位置。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“三份备份放在同一间房，断电泡水后同时失效：备份只有数量，没有地理隔离；修复：改为一份随身、一份酒店保险箱、一份当天寄回或上传。”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“每张卡拷完有校验清单。”作为第一项，配合“收工前把素材拷成 3 份：一块随身 SSD、一块放酒店保险箱的硬盘、一份当天寄回或上传。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收

<p>DIT 的第一件事不是插卡，是确认责任：谁拷、谁校验、谁运输、谁接收。只写“素材已备份”不够，要写清备份在哪、什么时候、谁确认。现场没有 DIT，就让摄影助理兼，但责任要写进通告单。</p><p>每张卡在格式化前必须至少有两份完整副本，且不在同一台电脑/同一块硬盘。只拷一份就格式化，是现场最不可原谅的错误。</p>

<p>低成本：摄影助理兼 DIT，两块 SSD + 校验软件，¥1,000–3,000/天。中成本：专职 DIT、三份备份、代理、报告，¥3,000–8,000/天。高成本：多机位、现场调色/合成、LTO 归档，¥8,000–20,000/天。</p>

<ul><li>每张卡拷完有校验清单。</li><li>至少三份备份，且不在同一物理位置。</li><li>原始目录保留，改名有记录。</li><li>代理与原素材同帧率、同时码、同文件名。</li><li>交接报告含卡号、片段、时长、异常。</li><li>卡格式化前有书面确认。</li></ul>

## 可复用产出

<a href="../../assets/templates/dit-data-handoff-record.zh.md" download>下载dit data handoff工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。



<figure class="article-photo" data-media-id="photo-post-video-editor-workshop-c-base-berlin" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-editor-workshop-c-base-berlin-400.webp 640w, /assets/media/derived/photo-post-video-editor-workshop-c-base-berlin-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-editor-workshop-c-base-berlin-800.webp" alt="DIT 与数据交接：现场到后期的第一次交接 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：DIT 与数据交接：现场到后期的第一次交接。 <span class="media-credit">摄影：Sebastian Wallroth · CC BY 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-alexandra-elbakyan-on-video-editing-course-in-20" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-alexandra-elbakyan-on-video-editing-course-in-20-400.webp 640w, /assets/media/derived/photo-post-alexandra-elbakyan-on-video-editing-course-in-20-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-alexandra-elbakyan-on-video-editing-course-in-20-800.webp" alt="DIT 与数据交接：现场到后期的第一次交接 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="962" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：DIT 与数据交接：现场到后期的第一次交接。 <span class="media-credit">摄影：Yana · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [第一次当导演：先保表演，再保机位](https://story.tvcn.org/article/directing-debut/)，下游读 [第一次开机，先把这 6 件事写下来](https://tools.tvcn.org/article/first-shoot-day/)，横向读 [备份恢复：演一次恢复](https://post.tvcn.org/article/backup-recovery/)。

## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「三份备份：两份在现场，一份离开现场」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「代理与交接：让剪辑一打开就能剪」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「先判断：谁对素材负责」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

