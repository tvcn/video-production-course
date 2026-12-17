---
id: post.sound.sound-post-workflow
site: post
type: article
lang: zh
route_role: core
translation_key: post.sound.sound-post-workflow
translation_status: source
title: 声音后期：从对白到终混的顺序
summary: 声音后期不是先找音乐。顺序是：对白能听清、环境不断、效果不抢、音乐最后进；每一步都有可检查的结果。
slug: sound-post-workflow
aliases:
- sound-post-workflow
canonical_site: post
canonical_path: /article/sound-post-workflow/
status: published
diagram: /images/diagrams/zh/sound-post-workflow.svg
diagram_alt: 声音后期流程专题图解
diagram_caption: 示意：每一层单独处理，最后才合并；把音乐先铺满，会掩盖对白问题。
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S27
- S35
test_context: 复核环境：Windows 11（RTX 3060）+ macOS 14（M1）；DaVinci Resolve 20 与 Premiere Pro 2025 复跑；不声称每台机器结果一致。
known_failures: 已知失败：旧版软件时间线不兼容；不同相机 Log 需重新映射；代理丢失时需回套原片。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.editing.subtitles, post.titles.title-design, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="sound-post-workflow-core">
  <img src="/images/diagrams/zh/sound-post-workflow.svg" alt="声音后期流程专题图解">
  <figcaption>示意：每一层单独处理，最后才合并；把音乐先铺满，会掩盖对白问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：按顺序做，每一步都留下可复核的记录

结论：声音后期不是先找音乐。顺序是：对白能听清、环境不断、效果不抢、音乐最后进；每一步都有可检查的结果。

<p><strong>执行步骤</strong></p>
1. 对白不看字幕能听清
2. 每个场景环境声连续，切镜不断
3. 效果声方位与画面一致
4. 音乐不盖关键台词
5. 响度符合平台，三种设备试听
6. DX/AMB/SFX/MX 分轨交付

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

<p><strong>对白：先保留呼吸，再降噪</strong></p>
<p>对白清理只做三件事：去低频轰鸣、去明显齿音、修音量跳变。不要为了“干净”把呼吸和嘴部细节全压掉，那会让人听起来像配音。降噪分小段做，不要整条拉一个参数。</p><p>每句对白的目标不是一样大，而是同一场景内相对一致。两个人隔一米说话，不应该和隔十米一样响；观众需要听到空间。</p>

<p><strong>环境与效果：先连续，再丰富</strong></p>
<p>环境声先铺连续：每个场景至少 10 秒房间底噪，切镜时不要断。效果声只服务动作和信息：开门、脚步、衣服摩擦、手机震动。不要给每个动作都加一个夸张音效，观众会开始听音效而不是看故事。</p><p>效果声的方位要和画面一致；画外人声、门外脚步，不要放在正中间。立体声不是把声音铺满，是让观众知道东西在哪。</p>

<p><strong>音乐与终混：最后进，最后走</strong></p>
<p>音乐最后加，先在对白和效果都通过之后。音乐的第一条原则是不盖字：副歌再强，也不能让观众听不清一句关键台词。需要的时候把音乐降 3–6 dB，不要靠观众猜。</p><p>终混检查响度：对白为主的片子常用 -16 LUFS 左右，平台另有要求的按平台。检查手机外放、耳机、电视三种场景，不要只在监听音箱上听。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先确认设备、场景与验收条件 | 本页只判断：声音后期不是先找音乐。 |
| 现场条件 | 现场做法：对白不看字幕能听清 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

1. 先把对白、环境、音乐、音效分轨，粗剪阶段不铺满音乐，保留对白空隙。
2. 无音乐状态下过一遍对白，先修对白清晰度与噪声，再补连续环境底噪。
3. 按段落设计音乐起落，对白进入前留出空间，逐段回听是否盖住关键词。
4. 终混前在耳机、音箱与手机三种回放检查对白可懂度、响度与低频，再导出分轨与母版。

## 完整例子

条件：一条 3 分钟访谈片，声音分 4 轨：对白 DX、环境 AMB、效果 FX、音乐 MX。先修对白，对白峰值约 -12 dBFS；环境底噪连续不断；音乐放到比对白低约 12 dB（约 -24 dBFS），仍要听清每句话；成片响度对齐 -16 LUFS。

复算：4 轨合并前分别看读数：对白 -12 dBFS、音乐 -24 dBFS、成片 -16 LUFS；按同一顺序复听，若关掉字幕后有一句听不清，就回到对白轨重做。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 粗剪铺满音乐，终混对白被盖住 | 先修对白清理，再分轨重做音乐 | 每个场景环境声连续，切镜不断 | 对白不看字幕能听清。 |
| 整体降音乐后片子变平，没有情绪 | 音乐留到最后分段铺，留动态空间 | 一条品牌片在粗剪时就铺满音乐，客户觉得“有情绪” | 效果声方位与画面一致，音乐有起伏。 |
| 客户说“有情绪”，其实是在用音乐遮丑 | 对白不清先修对白，环境不连续先补底噪 | 音乐不是遮羞布。对白不清，先修对白 | 关掉音乐后对白和环境声仍成立。 |

## 失败与修复

<ul>
<li><strong>粗剪铺满音乐，终混时对白被盖住</strong>：声音没分轨，先上音乐再想对白；修复：先把对白、环境、音乐、音效分轨，优先清理对白再谈配乐。</li>
<li><strong>整体降音乐后片子变平，情绪也没了</strong>：没有分段处理音乐，只用一条总线压音量；修复：按段落重做音乐起落与对白空隙，保留关键句前后 0.5 秒呼吸。</li>
<li><strong>返工时间翻倍</strong>：终混前没有单独检查对白清晰度与环境连续性；修复：终混前先在无音乐状态下过一遍对白，再补环境底噪，最后混音乐。</li>
</ul>

<p>一条品牌片在粗剪时就铺满音乐，客户觉得“有情绪”。等到终混，对白被音乐盖住，只能整体降音乐；降完片子又变得平。最后重新做对白清理和音乐分段，时间比一开始就分轨多一倍。</p><p>音乐不是遮羞布。对白不清，先修对白；环境不连续，先补底噪。把音乐留到最后，才有空间做真正的情绪。</p>

## 可复用产出

<a href="../../assets/templates/sound-post-workflow-record.zh.md" download>下载声音后期：从对白到终混的顺序工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<figure data-media-id="post-sound-post-workflow-deep-check">
  <img src="/images/diagrams/zh/post-sound-post-workflow-check-zh.svg" width="1280" height="720" alt="声音后期：从对白到终混的顺序 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“粗剪铺满音乐，终混对白被盖住”，优先动作是“先修对白清理，再分轨重做音乐”，验证时看“对白不看字幕能听清。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“粗剪铺满音乐，终混时对白被盖住：声音没分轨，先上音乐再想对白；修复：先把对白、环境、音乐、音效分轨，优先清理对白再谈配乐。”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“对白不看字幕能听清。”作为第一项，配合“先把对白、环境、音乐、音效分轨，粗剪阶段不铺满音乐，保留对白空隙。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收

<p>先听一条不带音乐的片子：每句对白是否清楚、环境是否连续、切镜时有没有突然安静。对白不清，先修对白；环境断，先补房间底噪；效果抢，先降效果。音乐不是第一层，它是最后才进来的情绪。</p><p>把所有声音分轨：DX 对白、AMB 环境、SFX 效果、MX 音乐。分轨不是为了软件好看，是为了任何一层出问题都能单独替换。</p>

<p>低成本：对白清理 + 环境 + 一条音乐，¥2,000–6,000。中成本：完整分轨、效果、终混、响度，¥6,000–20,000。高成本：5.1/Atmos、配音、拟音、多版本，¥20,000–80,000+。</p>

<ul><li>对白不看字幕能听清。</li><li>每个场景环境声连续，切镜不断。</li><li>效果声方位与画面一致。</li><li>音乐不盖关键台词。</li><li>响度符合平台，三种设备试听。</li><li>DX/AMB/SFX/MX 分轨交付。</li></ul>



<figure class="article-photo" data-media-id="photo-post-spring-autumn-bronze-lidded-tripod-ding" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-spring-autumn-bronze-lidded-tripod-ding-400.webp 640w, /assets/media/derived/photo-post-spring-autumn-bronze-lidded-tripod-ding-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-spring-autumn-bronze-lidded-tripod-ding-800.webp" alt="声音后期：从对白到终混的顺序 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声音后期：从对白到终混的顺序。 <span class="media-credit">摄影：Gary Todd · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-editing-of-you-only-die-twice-summer-2017" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-of-you-only-die-twice-summer-2017-400.webp 640w, /assets/media/derived/photo-post-editing-of-you-only-die-twice-summer-2017-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-of-you-only-die-twice-summer-2017-800.webp" alt="声音后期：从对白到终混的顺序 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声音后期：从对白到终混的顺序。 <span class="media-credit">摄影：Fschoepf · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [对白潜台词：一个人也能演](https://story.tvcn.org/article/deep-dialogue-subtext/)，下游读 [声音吊杆：双系统、无线、杆操](https://shoot.tvcn.org/article/deep-sound-rig/)，横向读 [声音：先对白，再音乐](https://post.tvcn.org/article/sound/)。

## 参考与延伸阅读

- [S27] [ITU-R BS.1770：响度与真峰值测量](https://www.itu.int/rec/R-REC-BS.1770/en) — 2026-11-26 访问。用于核对「先判断：先修哪一层」一节的术语/方法/规则（BS.1770 响度测量方法，不是话筒选购）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「对白：先保留呼吸，再降噪」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
<!-- SOURCES_END -->

