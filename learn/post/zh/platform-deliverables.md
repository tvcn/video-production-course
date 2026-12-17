---
id: post.delivery.platform-deliverables
site: post
type: article
lang: zh
route_role: core
translation_key: post.delivery.platform-deliverables
translation_status: source
title: 平台多版本交付：一版母版，多版安全区
summary: 一版通投是最贵的省事。母版只有一个，平台版按画幅、时长、字幕、响度和封面分别派生；每个版本都能回到母版。
slug: platform-deliverables
aliases:
- platform-deliverables
canonical_site: post
canonical_path: /article/platform-deliverables/
status: published
diagram: /images/diagrams/zh/platform-deliverables.svg
diagram_alt: 多平台交付矩阵专题图解
diagram_caption: 示意：每个平台单独一行；母版不直接上传，平台版从母版派生并记录版本。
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
related: [post.color.primary-correction, post.assets.project-structure, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="platform-deliverables-core">
  <img src="/images/diagrams/zh/platform-deliverables.svg" alt="多平台交付矩阵专题图解">
  <figcaption>示意：每个平台单独一行；母版不直接上传，平台版从母版派生并记录版本。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：按顺序做，每一步都留下可复核的记录

结论：一版通投是最贵的省事。母版只有一个，平台版按画幅、时长、字幕、响度和封面分别派生；每个版本都能回到母版。

<p><strong>执行步骤</strong></p>
1. 母版唯一，平台版可追溯
2. 每个平台有画幅、时长、字幕、响度规格
3. 竖版重新构图，不是中心裁
4. 三种字幕都试播
5. 每个平台完整 QC 一遍
6. 文件名含平台和版本

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

<p><strong>先定母版，再定平台</strong></p>
<p>母版只有一个：最高分辨率、最高码率、无字幕、无片头、无平台压缩。平台版从母版派生，不直接改母版。母版文件名写项目、日期、版本、状态，禁止 final/final2。</p><p>平台清单先写：主平台一个、分发平台两个、官网/私域一个。每个平台写画幅、时长、码率、字幕、封面、响度。没有清单，就会在上传当天才发现画幅不对。</p>

<p><strong>画幅与安全区：不是裁一刀</strong></p>
<p>16:9 转 9:16 不是把两边裁掉。人物眼睛、手、产品、字幕都要重新排。每个平台单独看一遍安全区，尤其竖版顶部和底部的平台按钮。横版的关键动作如果只在画面边缘，竖版就会丢。</p><p>拍的时候就要留两套构图：横版全景、竖版中景。后期再裁，只能救一部分；现场没有留，后期只能放大，画质和构图一起损失。</p>

<p><strong>字幕：硬字幕、软字幕、开放字幕</strong></p>
<p>硬字幕烧进画面，平台无法关；软字幕单独文件，平台可能不显示；开放字幕是给无障碍和静音观看的版本。三种都要试播，不要只检查文件存在。</p><p>字幕安全区、字号、行数、CPS 按平台定。竖版字幕不要压到人物嘴部；横版字幕不要超出 90% 安全区。中英双语不要同时挤两行小字，宁可分版本。</p>

<p><strong>响度与 QC：平台会再压一次</strong></p>
<p>母版按平台响度交付，不要指望平台替你修。对白为主通常 -16 LUFS，音乐/广告按平台要求；短剧和信息流可以略高，但不要高到平台自动压。上传后自己完整看一遍，检查黑帧、静帧、断音、字幕错位。</p><p>QC 表每个平台一行：文件、画幅、时长、响度、字幕、封面、标题、链接。打勾不是形式，是出问题能查到哪一版。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先确认设备、场景与验收条件 | 本页只解决「平台多版本交付：一版母版，多版安全区」这一个问题；不替代 一级校正：曝光与白平衡、项目结构：文件夹比软件重要、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 |
| 现场条件 | 现场做法：母版唯一，平台版可追溯 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「平台多版本交付：一版母版，多版安全区」这一个问题；不替代 一级校正：曝光与白平衡、项目结构：文件夹比软件重要、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

1. 保持母版唯一，给每个平台单列画幅、时长、字幕、响度与安全区规格表。
2. 拍摄时留竖版中景与横版构图，平台竖版按重新构图处理，不把横版中心裁切。
3. 字幕放在 90% 安全区内，逐版检查手机尺寸下不压主体、不被平台按钮遮挡。
4. 每个平台版标版本号并回指母版，上传前试播前 3 秒能否看出卖什么。

## 完整例子

代入本页对象复现一次：母版唯一，平台版可追溯


复算：1 个母版派生 2 个平台版，3 种字幕都试播，横版字幕留在 90% 安全区内，上传后前 3 秒要能看出卖什么。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 横版母版中心裁成竖版，产品只剩一半 | 拍摄时留竖版中景，后期重新构图 | 每个平台有画幅、时长、字幕、响度规格 | 竖版重新构图，不是中心裁，主体完整。 |
| 上传后前 3 秒看不出卖什么，完播率掉一半 | 每个平台写一版画幅、时长、字幕、响度规格 | 一条产品广告先剪 16:9，产品在画面右下 | 每个平台版本可追溯到唯一母版。 |
| 一版通投看似省事，实际最贵 | 母版唯一，平台版逐版核对 | 补救是重新构图，不是加一个“产品特写”贴片 | 各版本画幅、时长、字幕、响度都达标。 |

## 失败与修复

<ul>
<li><strong>横版母版中心裁竖版，产品只剩一半</strong>：拍摄时没留竖版中景，后期只能硬裁；修复：拍摄时预留竖版中景，后期按平台重新构图而不是中心裁切。</li>
<li><strong>字幕压在产品上，前 3 秒看不出卖什么</strong>：没有按平台逐版核对安全区与时长；修复：每个平台单列画幅、时长、字幕与响度规格，并留 90% 字幕安全区。</li>
<li><strong>一版通投看似省事，实际要返工</strong>：母版与平台版没有版本对应关系；修复：母版唯一、平台版逐版标版本号并回指母版，上传前逐项核对。</li>
</ul>

<p>一条产品广告先剪 16:9，产品在画面右下。转 9:16 时直接中心裁，产品只剩一半，字幕又压在手上。平台上传后前 3 秒看不出卖什么，完播率掉了一半。</p><p>补救是重新构图，不是加一个“产品特写”贴片。拍摄时留竖版中景，后期才有东西可裁；没有留，重拍比修补便宜。</p>

<figure data-media-id="post-platform-deliverables-deep-check">
  <img src="/images/diagrams/zh/post-platform-deliverables-check-zh.svg" width="1280" height="720" alt="平台多版本交付：一版母版，多版安全区 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“横版母版中心裁成竖版，产品只剩一半”，优先动作是“拍摄时留竖版中景，后期重新构图”，验证时看“竖版重新构图，不是中心裁，主体完整。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“横版母版中心裁竖版，产品只剩一半：拍摄时没留竖版中景，后期只能硬裁；修复：拍摄时预留竖版中景，后期按平台重新构图而不是中心裁切。”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“母版唯一，平台版可追溯。”作为第一项，配合“保持母版唯一，给每个平台单列画幅、时长、字幕、响度与安全区规格表。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收

<p>低成本：母版 + 2 个平台版，¥1,000–3,000。中成本：4 个平台、字幕、封面、QC，¥3,000–10,000。高成本：8+ 平台、双语、多版本、HDR/SDR，¥10,000–30,000+。</p>

<ul><li>母版唯一，平台版可追溯。</li><li>每个平台有画幅、时长、字幕、响度规格。</li><li>竖版重新构图，不是中心裁。</li><li>三种字幕都试播。</li><li>每个平台完整 QC 一遍。</li><li>文件名含平台和版本。</li></ul>

## 可复用产出

<a href="../../assets/templates/platform-deliverables-record.zh.md" download>下载platform deliverables工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。



<figure class="article-photo" data-media-id="photo-post-elephants-dream-s7-both" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-elephants-dream-s7-both-400.webp 640w, /assets/media/derived/photo-post-elephants-dream-s7-both-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-elephants-dream-s7-both-800.webp" alt="平台多版本交付：一版母版，多版安全区 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：平台多版本交付：一版母版，多版安全区。 <span class="media-credit">摄影：Ton Roosendaal et al. · CC BY 2.5 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-production-studio-2-4039600786" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-production-studio-2-4039600786-400.webp 640w, /assets/media/derived/photo-post-production-studio-2-4039600786-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-production-studio-2-4039600786-800.webp" alt="平台多版本交付：一版母版，多版安全区 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：平台多版本交付：一版母版，多版安全区。 <span class="media-credit">摄影：Atomic Taco from Seattle, WA, USA · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [平台史：从频道到推荐流](https://context.tvcn.org/article/deep-platform-history/)，下游读 [资产交接：命名、版本、缓存](https://animation.tvcn.org/article/asset-handoff/)，横向读 [母版交付：Master、QC、平台](https://post.tvcn.org/article/deep-master-delivery/)。

## 参考与延伸阅读

- [S28] [Netflix：合作伙伴帮助](https://partnerhelp.netflixstudios.com/) — 2026-11-26 访问。用于核对「先定母版，再定平台」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「画幅与安全区：不是裁一刀」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI：数字电影系统规范](https://www.dcimovies.com/dci-specification/) — 2026-11-26 访问。用于核对「字幕：硬字幕、软字幕、开放字幕」一节的术语/方法/规则（DCI 数字电影规范，不是流媒体上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)
<!-- SOURCES_END -->

