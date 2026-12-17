---
id: shoot.multicam.multicam-sync
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.multicam.multicam-sync
translation_status: source
title: 多机位同步：时间码与机位图
summary: 多机位先画机位图，再对时间码；剪辑要知道哪台机器站在哪。
slug: multicam-sync
aliases:
- multicam-sync
canonical_site: shoot
canonical_path: /article/multicam-sync/
status: published
diagram: /images/diagrams/zh/multicam-sync.svg
diagram_alt: 多机位同步：时间码与机位图的结构示意图。
diagram_caption: 看“画画一张俯视机位图，标清 A、B、C 各拍什么景别”和“用时间码或拍手同步，确认三路都能对齐”两处，判断高光、肤色和声音有没有被同时保住。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 拍摄组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [shoot.camera.nd-filter, shoot.lighting.night-interior, post.color.color]
source_kind: sourced
sources:
- S67
- S28
- S23
- S53
---
<!-- DEEP_DIVE_START -->
<p>有时间码就 jam sync，没有就用共同拍手或闪光。每台机位必须拍到同一事件，剪辑按音频波形对齐；不要靠画面猜。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="multicam-sync-core">
  <img src="/images/diagrams/zh/multicam-sync.svg" alt="多机位同步：时间码与机位图的结构示意图。">
  <figcaption>看“画画一张俯视机位图，标清 A、B、C 各拍什么景别”和“用时间码或拍手同步，确认三路都能对齐”两处，判断高光、肤色和声音有没有被同时保住。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-multicam-sync-deep-check">
  <img src="/images/diagrams/zh/shoot-multicam-sync-check-zh.svg" width="1280" height="720" alt="多机位同步：时间码与机位图 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：画一张俯视机位图；用时间码或拍手同步。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：统一帧率、快门、白平衡和录音采样率

结论：多机位先画机位图，再对时间码；剪辑要知道哪台机器站在哪。

<p><strong>多机位先统一“时间基准”</strong></p>
<p>统一帧率、快门、白平衡和录音采样率；不同机位色彩可以后期匹配，帧率不同则无法无损同步。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：画一张俯视机位图，标清 A、B、C 各拍什么。用时间码或拍手同步，剪辑按这张图找条 | 同步不是一次性。长时间录制会漂移，每 20–30 分钟重新对齐；重要场次用时间码发生器 |
| 现场条件 | 现场做法：画一张俯视机位图，标清 A、B、C 各拍什么景别 | 别让两台机器拍同一个景别；多机位不是重复机位 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>同步不是一次性。长时间录制会漂移，每 20–30 分钟重新对齐；重要场次用时间码发生器。</p>

## 怎么做

<p>画一张俯视机位图，标清 A、B、C 各拍什么。用时间码或拍手同步，剪辑按这张图找条。</p>

<p>两台机器拍同一个景别，不叫多机位，叫重复。</p><ol><li>画一张俯视机位图，标清 A、B、C 各拍什么景别。</li><li>用时间码或拍手同步，确认三路都能对齐。</li><li>检查每个机位都提供不同信息，没有重复景别。</li></ol>

## 完整例子

条件：多机位先画机位图

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 画一张俯视机位图，标清 A、B、C 各拍什么景别 | 机位图能看出 A、B、C 各自拍什么，没有两台重复。 |
| 2 | 用时间码或拍手同步，确认三路都能对齐 | 三路素材在时间线上逐帧对齐，没有偏移。 |
| 3 | 检查每个机位都提供不同信息，没有重复景别 | 剪辑时每个机位都能提供不同信息，切起来有理由。 |

复算：A、B、C 3 路机位各拍 1 种景别，用 1 次拍手把 3 路素材在 0 帧偏移处对齐；每路都提供不同信息才通过。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 同步不是一次性。长时间录制会漂移 | 画一张俯视机位图，标清 A、B、C 各拍什么景别。 | 用时间码或拍手同步，确认三路都能对齐。 | 机位图能看出 A、B、C 各自拍什么，没有两台重复。 |
| 别让两台机器拍同一个景别；多机位不是重复机位。 | 检查每个机位都提供不同信息，没有重复景别。 | 只做到“机位图能看出 A、B、C 各自拍什么 | 三路素材在时间线上逐帧对齐，没有偏移。 |
| 多机位先画机位图 | 统一帧率、快门、白平衡和录音采样率 | 别让两台机器拍同一个景别；多机位不是重复机位。 | 剪辑时每个机位都能提供不同信息，切起来有理由。 |

## 失败与修复

<p>别让两台机器拍同一个景别；多机位不是重复机位。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“机位图能看出 A、B、C 各自拍什么，没有两台重复”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“三路素材在时间线上逐帧对齐，没有偏移”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别让两台机器拍同一个景别；多机位不是重复机位。</li></ul>

## 可复用产出

<a href="../../assets/templates/multicam-sync-record.zh.md" download>下载多机位同步：时间码与机位图工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“同步不是一次性。长时间录制会漂移”，优先动作是“画一张俯视机位图，标清 A、B、C 各拍什么景别。”，验证时看“机位图能看出 A、B、C 各自拍什么，没有两台重复。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“画一张俯视机位图，标清 A、B、C 各拍什么景别。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 机位图能看出 A、B、C 各自拍什么，没有两台重复。</li><li><strong>2.</strong> 三路素材在时间线上逐帧对齐，没有偏移。</li><li><strong>3.</strong> 剪辑时每个机位都能提供不同信息，切起来有理由。</li></ul>

<ul><li>机位图能看出 A、B、C 各自拍什么，没有两台重复。</li><li>三路素材在时间线上逐帧对齐，没有偏移。</li><li>剪辑时每个机位都能提供不同信息，切起来有理由。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用同一扇窗拍三条 10 秒，只改“画画一张俯视机位图，标清 A、B、C 各拍什么景别”；比较高光、肤色和背景，选一条能直接剪的。</p>



<figure class="article-photo" data-media-id="photo-shoot-clapperboard-o2-film-september-2008" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-clapperboard-o2-film-september-2008-400.webp 640w, /assets/media/derived/photo-shoot-clapperboard-o2-film-september-2008-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-clapperboard-o2-film-september-2008-800.webp" alt="多机位同步：时间码与机位图 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="877" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：多机位同步：时间码与机位图。 <span class="media-credit">摄影：Mattbr · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-film-crew-of-atonement-at-tiff-2026" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-film-crew-of-atonement-at-tiff-2026-400.webp 640w, /assets/media/derived/photo-shoot-film-crew-of-atonement-at-tiff-2026-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-film-crew-of-atonement-at-tiff-2026-800.webp" alt="多机位同步：时间码与机位图 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：多机位同步：时间码与机位图。 <span class="media-credit">摄影：K6ka · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [第一次当导演：先保表演，再保机位](https://story.tvcn.org/article/directing-debut/)，下游读 [Blockout：先定比例和机位](https://animation.tvcn.org/article/blockout/)，横向读 [多机位与直播：先把时间码、返送和录制锁死](https://shoot.tvcn.org/article/multicam-live/)。

## 参考与延伸阅读

- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「多机位先统一“时间基准”」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [Netflix：合作伙伴帮助](https://partnerhelp.netflixstudios.com/) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
<!-- SOURCES_END -->

