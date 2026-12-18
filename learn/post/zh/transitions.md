---
id: post.editing.transitions
site: post
type: article
lang: zh
route_role: core
translation_key: post.editing.transitions
translation_status: source
title: "转场：不是遮住时间，是交代时间"
summary: "先让硬切成立，再问转场要交代多久、去哪里、谁还在；只有答案需要额外时间或声音时才选叠化、淡入淡出或声音桥。"
slug: transitions
aliases: [transitions, 转场, 叠化, 硬切]
canonical_site: post
canonical_path: /article/transitions/
status: published
difficulty: intermediate
stage: post
format: short-film
tools: [edit]
authors: ["TVCN 后期组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/transitions.svg
diagram_alt: "转场决策树：先测试硬切，再判断时间、地点或人物关系是否清楚；不清楚时按任务选择叠化、声音桥、淡入淡出或回修画面。"
diagram_caption: "先看硬切能否交代时间、地点和人物；能就保留硬切，只有时间需要拉长时试叠化，空间需要声音连接时试声音桥，段落边界才用淡入淡出。图中为 TVCN 原创决策图，不是效果预设。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S106, S108, S111]
related: [post.editing.versioning, post.vfx.vfx-composite, shoot.camera.composition]
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="transitions-core">
  <img src="/images/diagrams/zh/transitions.svg" width="1280" height="720" alt="转场决策树：先测试硬切，再判断时间、地点或人物关系是否清楚；不清楚时按任务选择叠化、声音桥、淡入淡出或回修画面。">
  <figcaption>先看硬切能否交代时间、地点和人物；能就保留硬切，只有时间需要拉长时试叠化，空间需要声音连接时试声音桥，段落边界才用淡入淡出。图中为 TVCN 原创决策图，不是效果预设。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-transitions-deep-check">
  <img src="/images/diagrams/zh/post-transitions-check-zh.svg" width="1280" height="720" alt="转场：不是遮住时间，是交代时间 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：建立硬切版；写一句变化。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

转场的任务是让观众理解时间、地点或人物关系发生变化，不是给剪辑点加装饰。先把所有候选点做成硬切；只有硬切会明确造成误解时，才按任务选择一种处理：时间被拉长用叠化，空间需要提前听见用声音桥，整段结束或开始用淡入淡出。若画面本身缺少空间信息，先回修画面，不用效果遮住缺镜头。

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 前后镜头的内容与顺序已锁定 | 参考序列、镜头表和画面版本 | 用转场掩盖尚未决定的场面顺序 |
| 能写出变化的一句话 | 过了多久、去了哪里、谁还在或什么状态改变 | 只说“这里高级一点”，没有可验证任务 |
| 硬切基线已观看 | 正常速度、静音、仅声音三遍记录 | 默认每个切点都要加效果 |
| 源片有足够句柄 | 入点前和出点后的可用帧 | 叠化或声音桥拉长时出现黑帧、冻结或复制 |
| 帧率与时间基准明确 | 序列设置、交付规格 | 按秒数拖效果，不按实际帧数核对 |
| 声音有自然连接点 | 环境声、尾音、呼吸或下一场声音入点 | 让两场对白无意重叠或提前泄露答案 |

适合剪辑定稿前的结构判断、对话空间转换、时间省略和段落边界。若问题属于版本命名、合成光线或构图，应回到对应页面；转场不能替代这些基础修复。

## 怎么做

1. 建立硬切版。把候选转场全部改为硬切，记录前后镜头、切点时间码和源句柄；不在原效果上继续叠效果。
2. 写一句变化。用“六小时后”“从走廊到屋内”“他还在原地，但她已经决定离开”或“这一幕结束”描述任务。写不出具体变化，先保留硬切。
3. 做三遍诊断。正常看是否误解；静音看画面能否独立说明地点和人物；仅声音听是否提前泄露或突然断空间。把问题定位到画面、声音还是时间。
4. 选最少的手段。时间连续直接硬切；时间省略且前后画面有共享构图、动作或颜色时试叠化；地点变化需要预见时试声音桥；整段边界才考虑淡入淡出。
5. 从短版本开始。叠化先试 8–16 帧，声音桥先试 6–18 帧，段落淡入淡出先试 12–24 帧；这些只是试剪起点，由语速、动作和叙事决定，不是固定标准。
6. 检查句柄与重叠。记录效果总帧数、相对硬切点的提前量与延后量，确认两侧源片都有足够帧，没有黑帧、冻结、重复动作或意外对白重叠。
7. 做单变量 A/B。A 版硬切，B 版只改变一个转场；画面顺序、对白、环境声、音乐和响度保持一致，比较第一次理解变化的位置。
8. 记录决定并复验。写明保留、缩短、撤销或回修画面的理由；改切点、变速或换源后重新核对帧数、声音和交付版本。

先硬切、再写任务、最后选效果，可以把转场从习惯变成判断。最短且能交代变化的处理通常最不打断注意力。

## 完整例子：同一门口从白天到夜晚

条件：虚构 24 fps 非丢帧序列，序列从 00:00:00:00 开始。A 镜头是白天门口，B 镜头是六小时后的同一门口，机位、构图和门框位置基本一致。硬切点计划在 00:00:12:00；两侧各有至少 24 帧源句柄。人物与场景均为教学设定，不是客户项目或实测。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 硬切版：A 到 12:00，B 从 12:00 开始 | 观众能认出同一地点，但不确定是否只是换光，还是时间已经过去 |
| 2 | 写变化：“六小时后，他仍没有等到消息” | 任务同时包含时间与等待状态，不只是“做个柔和转场” |
| 3 | 试总长 24 帧叠化：从 11:12 开始，到 12:12 结束 | 12:00 是效果中点；24 帧 ÷ 24 fps = 1 秒，切点两侧各 12 帧 |
| 4 | 核算句柄：切点前 12 帧，切点后 12 帧 | 两侧各需 12 帧额外素材；若任何一侧不足，缩短效果或保留硬切 |
| 5 | 再做声音桥备选：下一场夜声提前 8 帧，即 11:16 进入 | 8 帧 ÷ 24 fps ≈ 0.33 秒；只提前环境声，不提前揭示性台词 |
| 6 | A/B 唯一变量为总长 24 帧叠化开或关，音乐与环境声版本一致 | 若叠化让观众更清楚“六小时后”，保留；若只是觉得拖，改 16 帧或硬切加时间字幕 |

最终决定是优先保留总长 24 帧叠化，因为共享门框让两张画面在重叠时仍像同一地点，时间任务也有明确依据。若 B 换成完全不同构图，叠化会变成双重影像，应改硬切并加时间线索；若下一场声音承担答案，8 帧声音桥也要撤回。所有帧数只说明本例时间线，不证明某种长度适合所有镜头。

## 决策表：判断转场是否必要

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 时间和地点连续，只是换机位 | 硬切 | 用动作或视线保持注意力 | 观众是否误以为时间或地点改变 |
| 明确跳过一段时间，前后构图相通 | 短叠化 | 硬切加时间字幕或动作省略 | 观众能否说出过了多久 |
| 下一地点需要先被听见 | J-cut 声音桥 | 用画外语或反应镜头预告 | 仅声音是否先建立新空间且不泄露答案 |
| 上一场尾音需要留在新画面 | L-cut 声音桥 | 延长反应镜头并保留环境声 | 上一句是否完整，下一句是否被抢 |
| 一幕结束或新段开始 | 段落淡入淡出 | 硬切到黑场或片名字卡 | 观众是否把它理解为结构边界而非播放事故 |
| 硬切后看不懂人物位置 | 回修视线、动作或补关系镜头 | 用已有环境声辅助定向 | 静音复述人物、地点和方向 |
| 叠化出现重影但没有时间任务 | 删除叠化，恢复硬切 | 改用匹配剪辑连接形状或动作 | 去掉效果后信息是否更清楚 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 叠化像两张幻灯片叠在一起 | 前后构图、动作或颜色没有共享关系 | 缩短或删除叠化，改用硬切加时间线索 |
| 效果做到一半出现黑帧 | 源句柄不足或媒体链接错误 | 恢复完整源区间、重新链接，再核算提前与延后帧数 |
| 声音先走后悬念提前揭晓 | 桥提前了关键台词而非环境信息 | 只提前非叙事声音，缩短桥或撤回 |
| 画面已切，上一句却与下一句撞车 | L-cut 过长且没有检查对白间隔 | 保留完整尾音，按自然停顿缩短重叠 |
| 淡入淡出被误认为视频中断 | 效果没有结构任务或播放器自动黑场 | 改成明确的段落边界，检查实际播放器 |
| 换帧率后转场长度变了 | 按秒数而不是实际帧数设置效果 | 在新时间基准重算总帧数和切点位置 |
| 每个镜头都转，节奏变得松散 | 用效果替代镜头选择和结构判断 | 撤回无任务效果，只保留硬切和必要转场 |

## 验收清单：检查

- [ ] 每个保留的转场都写明时间、地点、人物或段落中的一个任务。
- [ ] 硬切基线已观看，无任务的叠化、划像和淡入淡出已撤回。
- [ ] 效果总帧数、相对切点的提前量与延后量按实际帧率核算。
- [ ] 两侧源句柄足够，没有黑帧、冻结、重复动作或媒体离线。
- [ ] 声音桥没有截断台词、意外重叠或提前泄露关键答案。
- [ ] 静音画面能独立说明空间，正常观看不会误解时间与人物。
- [ ] A/B 只改变一个变量，音乐、对白、环境声和响度条件一致。
- [ ] 修改切点或交付版本后，转场、字幕和声音已重新复验。

## 可复用产出：延伸

下载转场决策记录模板。它先记录硬切基线和变化任务，再计算效果帧数与源句柄，最后保存 A/B 条件、失败修复和签收决定，适合逐切点复制。

<a href="../../assets/templates/transitions-record.zh.md" download>下载转场决策与帧数记录模板（Markdown）</a>

## 边界

- 本文不声称硬切、叠化或声音桥存在适用于所有影片的统一比例；数量由信息任务和注意力决定。
- 8–16 帧、6–18 帧、12–24 帧和本例的总长 24 帧、声音桥 8 帧都是试剪起点，不是平台规则或实测结论。
- 转场不能修复缺镜头、错误视线、跳轴、光线不连续或表演断裂；这些问题需要回修对应层。
- 示例没有声称真实客户审核、观众理解率、项目数量或软件实机复跑；只展示可重复的记录与核算方法。
- 最终以锁定母版在目标播放器、目标画幅和实际声音版本上的连续播放为验收依据。

> 意图分工：本页负责切换点、转场任务与声音桥；同集群先读 [细剪：把粗剪的毛边修掉](https://post.tvcn.org/article/fine-cut/) 建立镜头内部与镜头之间的节奏判断，再回到本页。

<!-- INTENT_SCOPE -->
<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《转场：不是遮住时间，是交代时间》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 34 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-post-tamvision-s-camera-operators-tuomo-kurikka-lasse-kos" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-tamvision-s-camera-operators-tuomo-kurikka-lasse-kos-400.webp 640w, /assets/media/derived/photo-post-tamvision-s-camera-operators-tuomo-kurikka-lasse-kos-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-tamvision-s-camera-operators-tuomo-kurikka-lasse-kos-800.webp" alt="转场：不是遮住时间，是交代时间 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="784" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：转场：不是遮住时间，是交代时间。 <span class="media-credit">摄影：Archives of the Finnish Broadcasting Company Yleisradio · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-editors-keys-vdesk-keyboard" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editors-keys-vdesk-keyboard-400.webp 640w, /assets/media/derived/photo-post-editors-keys-vdesk-keyboard-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editors-keys-vdesk-keyboard-800.webp" alt="转场：不是遮住时间，是交代时间 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="660" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：转场：不是遮住时间，是交代时间。 <span class="media-credit">摄影：TaurusEmerald · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S106] [Frame.io：Frame.io 博客](https://blog.frame.io/)。官方入口登记于 2026-12-16。用于核对核对后期协作与剪辑工作流文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S108] [Apple：Apple ProRes 说明](https://support.apple.com/en-us/101963)。官方入口登记于 2026-12-16。用于核对核对 ProRes 编码家族与工作流；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20260917003449/https://support.apple.com/en-us/101963)
- [S111] [Blackmagic Design：DaVinci Resolve 培训](https://www.blackmagicdesign.com/products/davinciresolve/training)。官方入口登记于 2026-12-16。用于核对核对剪辑、调色与交付培训入口；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210124331/https://www.blackmagicdesign.com/products/davinciresolve/training)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

