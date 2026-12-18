---
id: post.editing.mix-dialogue
site: post
type: article
lang: zh
route_role: core
translation_key: post.editing.mix-dialogue
translation_status: source
title: "对白混音：先清晰，再控制动态与掩蔽"
summary: "以参考台词建立可懂度和动态基线，再处理音乐、环境声掩蔽；用耳机、手机和笔记本交叉复查，不把试听参数当通用标准。"
slug: mix-dialogue
aliases: [mix-dialogue, 对白混音, 可懂度, 动态, 掩蔽, 播放设备]
canonical_site: post
canonical_path: /article/mix-dialogue/
status: published
difficulty: intermediate
stage: post
format: dialogue
tools: [audio, edit]
authors: ["TVCN 后期组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/mix-dialogue.svg
diagram_alt: "对白预混流程：锁定参考台词，修复可懂度，保留自然动态，再处理音乐与环境掩蔽，最后用三类设备交叉试听。"
diagram_caption: "先看参考台词能否不靠字幕听懂，再看音乐或环境进入后是否遮住字头；设备结果冲突时回到对白与掩蔽，不做统一响度认证。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S106, S109, S88]
related: [post.sound.sound, post.sound.loudness, post.accessibility.multilingual-subtitles]
test_context: "复核方式为逐句可懂度检查、单变量 A/B、设备交叉试听与时间码记录；算例是虚构 60 秒、24 fps、48 kHz 预混，未声称观众数据、特定软件实机复跑或平台测量通过。"
known_failures: "需主动检查：逐句拉平造成表演失真、压限过重、辅音被音乐或环境掩蔽、手机漏词、耳机刺耳、设备结果互相否定、自动化跟错字头、把预混峰值误当交付响度。"
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="mix-dialogue-core">
  <img src="/images/diagrams/zh/mix-dialogue.svg" width="1280" height="720" alt="对白预混流程：锁定参考台词，修复可懂度，保留自然动态，再处理音乐与环境掩蔽，最后用三类设备交叉试听。">
  <figcaption>先看参考台词能否不靠字幕听懂，再看音乐或环境进入后是否遮住字头；设备结果冲突时回到对白与掩蔽，不做统一响度认证。图中为 TVCN 原创流程图，不是实测界面。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-mix-dialogue-deep-check">
  <img src="/images/diagrams/zh/post-mix-dialogue-check-zh.svg" width="1280" height="720" alt="对白混音：先清晰，再控制动态与掩蔽 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：锁定基线；选参考句。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

对白预混的目标不是把所有句子拉成一样响，而是让参考句清楚、情绪变化可辨，其他句子在加入音乐和环境声后仍不丢词。先修可懂度，再保留自然动态，最后处理掩蔽；每加一层都做开关 A/B。耳机、手机和笔记本用来暴露不同问题，但任何试听音量和衰减值都只属于当前项目，不能写成平台标准。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 画面与对白版本可锁定 | 序列版本、源文件名、备用 take 清单 | 边改画面边拉音量，无法判断变化来源 |
| 有正常表演强度的参考句 | 选一句信息完整、音量与距离适中的对白 | 选最响或最轻的句子作为全片锚点 |
| 能分辨可懂度与音色问题 | 关字幕逐字听，记录漏词、发闷、刺耳 | 把所有“不好听”都交给降噪或均衡 |
| 对白、音乐、环境分轨可用 | 查看轨道路由与总线自动化 | 在混合总线上反复硬拉，损伤所有层 |
| 能听到完整词头和词尾 | 检查源句柄、剪切点和淡入淡出 | 用淡出藏掉截断辅音或呼吸 |
| 三类目标设备可重复试听 | 耳机、手机、笔记本的型号与播放路径 | 只在一台设备上确认，或边听边换音量 |
| 动态处理可绕过比较 | 保存处理前版本与自动化快照 | 只听处理后版本，忘记自然动态 |

适合访谈、对话戏、旁白和纪实短片的剪辑到预混阶段。先统一采样率、路由和参考画面；如果源台词已经缺字或严重失真，应换 take、补录或 ADR，而不是靠压缩和音乐掩盖。

## 怎么做

1. 锁定基线。记录画面、对白、音乐、环境版本和播放设备；保存无音乐、无额外效果的对白轨，确保每次能回到相同起点。
2. 选参考句。找一句距离自然、词头和尾音完整、信息明确的台词，关字幕听两遍；以它判断正常与偏轻，而不是追一个全片固定响度。
3. 修可懂度。逐句标记漏词、喷麦、衣物摩擦、持续底噪和齿音；优先换完整源片，再对局部问题保守处理，听后确认呼吸和辅音没有被削掉。
4. 建自然动态。用片段增益把明显跳变靠近参考范围，保留耳语、强调和留白；只有单句峰值确实失控时才考虑局部动态处理，并比较绕过前后。
5. 加环境声。先铺同场景、同录音条件的连续底噪，在对白时段保持稳定；环境声若遮住字头，先改来源或频段占位，不先推对白。
6. 加音乐并找掩蔽。逐段试音乐开/关，标记歌词、合成器和鼓点盖住字头的位置；先移动音乐、删减编曲或做自动化，再考虑对对白做更多处理。
7. 做设备交叉试听。用同一文件、同一播放路径，依次听耳机、手机和笔记本；每种设备先复听参考句和最费力的一句，记录问题时间码，不互相否定。
8. 保存预混并交接。保留对白、音乐、环境分轨和自动化，记录本轮教学参数、设备结论与未解决问题；终混响度、真峰值、声道和母版交给声音后期篇。

先可懂度、后动态、再掩蔽，是因为后两层会改变对白的听感。若一加音乐就推对白，动态会被越压越平；先找是哪一层遮住字头，才能用最小改动恢复清晰。

## 完整例子：60 秒双人对话预混

条件：虚构片段，60 秒，24 fps，48 kHz；六句对白、一条同场环境声和一条带歌词的候选音乐。参考句为 D02。下表中的片段增益、音乐衰减 6 dB、20/250 ms 自动化起落和手机约半音量都是教学假设，不是软件默认值或通用标准。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 60 秒 × 24 fps = 1440 帧；D02 关字幕连续听两遍 | 参考句词头、否定词和尾音完整，作为正常基线 |
| 2 | D01 比参考句轻、D04 偏响；先比较峰值与听感，再逐句加片段增益 | 只修正跳变，不把六句压成同一高度 |
| 3 | D03 有喷麦，D05 的“不”被源底噪遮住；先检查备用 take 和句柄 | D03 保守去爆音，D05 换完整源片，均保留自然呼吸 |
| 4 | 加入同场环境声后，D05 在 00:00:31:12 再次漏词 | 判定为环境掩蔽，不再继续推对白 |
| 5 | 把 31 秒附近环境声降低并检查字头；音乐暂不进入 | D05 恢复可懂，环境仍连续，没有突然静音 |
| 6 | 音乐进入后，D02 与 D06 的辅音变糊；对白时段先试音乐衰减 6 dB | 记录问题时间码，确认 6 dB 只是本轮起点 |
| 7 | 自动化从音乐字头相遇前约 20 ms 起、结束后约 250 ms 恢复；逐句微调 | 起落不突兀；实际值由 A/B 决定，不复制为默认参数 |
| 8 | 同一预混文件依次用耳机、手机约半音量、笔记本播放，记录三种结果 | 手机仍漏 D06 时继续改音乐编曲；耳机刺耳时回查齿音与动态 |

最终保留自然强弱变化，把问题音乐段后移并重做自动化；没有用总响度补偿所有设备。若 D06 没有更清楚的备用源，或所有设备都只能靠大幅提升对白才能听懂，就应补录/ADR 或重做音乐段，而不是继续压限。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 60、60、24、48、2、6 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 单句偏轻但字字清楚 | 用片段增益接近参考范围 | 检查距离与麦克风差异 | 和参考句连续播放，保留情绪强度 |
| 单句偏响且峰值失控 | 局部修峰值或换 take | 用保守动态处理并绕过比较 | 处理后词头、尾音和呼吸仍完整 |
| 音乐一进就漏否定词 | 先退音乐或重做该段自动化 | 换无歌词、少中频冲突的编曲 | 音乐开/关 A/B，逐字确认否定词 |
| 环境连续但盖住耳语 | 改环境来源或该段自动化 | 给耳语更完整源片 | 关掉画面听，环境不跳、词仍清楚 |
| 手机能听、耳机刺耳 | 回查齿音、喷麦和局部峰值 | 降低高频处理后的残留噪声 | 同一文件两设备交叉听，记录时间码 |
| 耳机清楚、手机漏词 | 先查中频掩蔽与音乐歌词 | 用真实手机外放复听并重做编曲 | 固定播放路径和近似音量，重复两次 |
| 每句都需很大提升才能听清 | 停止逐句补偿，查源片和路由 | 补录、ADR 或重做音乐与环境 | 比较无音乐基线是否已经成立 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 对白很响但歌词仍听不清 | 总增益增加同时增加掩蔽，未解决频段冲突 | 撤回总增益，改音乐、环境或对白源片 |
| 六句一样平，情绪消失 | 把动态一致误做成响度一致 | 恢复片段增益，只修失控跳变 |
| 压限后人声发闷、呼吸消失 | 处理过重或起落跟错音节 | 降低处理强度，改局部，并绕过比较 |
| 手机漏词、耳机完全正常 | 播放路径与掩蔽不同，只在耳机验收 | 固定手机路径复听，先改音乐和环境 |
| 耳机齿音刺耳 | 源齿音、均衡或去噪处理残留 | 局部听前后，不全局削掉全部高频 |
| 自动化在字头之后才下降 | 触发点晚于被掩蔽的辅音 | 把自动化移到字头前，按实际延迟逐句调整 |
| 预混数字好看但终混后失真 | 把片段峰值或试听参数当交付测量 | 保留分轨和余量，按目标规范终混另测 |

## 验收清单

- [ ] 参考句和最费力的一句已关字幕逐字听懂，否定词、名字、数字和尾音完整。
- [ ] 对白跳变已修，自然强弱与情绪变化没有被逐句拉平。
- [ ] 动态处理可绕过比较，没有明显发闷、金属感或呼吸消失。
- [ ] 环境声连续且不突然静音，加入后没有制造新的漏词。
- [ ] 音乐开/关 A/B 能指出被掩蔽的字头、歌词或乐器时间码。
- [ ] 耳机、手机和笔记本使用同一版本交叉试听，冲突有处理结论。
- [ ] 自动化的进入、退出和恢复位置与台词对应，没有整段无差别压低。
- [ ] 预混参数已标为项目设定，终混响度、真峰值、声道和母版明确交给声音后期。

## 可复用产出

下载对白预混与设备复查记录模板。把参考句、逐句问题、掩蔽位置、自动化值和三类设备结果放在同一张表，便于下一轮只改一个变量。

<a href="../../assets/templates/mix-dialogue-record.zh.md" download>下载对白预混与设备复查记录模板（Markdown）</a>

> 意图分工：本页负责预混阶段的对白清晰度、自然动态、掩蔽与设备试听；同集群先读 <a href="https://post.tvcn.org/article/loudness/">响度：平台目标与真峰值</a> 建立总判断，再回到本页。对白/环境/音乐分层顺序读 sound，终混与母版测量读 sound-post。

<!-- INTENT_SCOPE -->
<section><h2>意图边界</h2><p>本页只解决「对白混音：先清晰，再控制动态与掩蔽」；不重复声音分层、环境声采集、终混响度/真峰值或母带交付。</p></section>

## 边界

- 本文负责剪辑到预混的对白清晰度、自然动态、掩蔽与设备试听，不重复声音篇的分层总流程，也不替代终混与交付测量。
- 片段增益、6 dB 音乐衰减、20/250 ms 起落和手机约半音量均为本例教学假设；不是标准、默认值或平台要求。
- 设备交叉试听只能暴露当前播放路径的问题，不能证明所有手机、耳机、笔记本或听音环境都通过。
- 示例没有声称观众理解率、特定软件复跑或响度认证；最终按目标设备、参考画面和接收方书面规范验收。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《对白混音：先清晰，再控制动态与掩蔽》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 37 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-post-sound-studio-n-march-2004" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-sound-studio-n-march-2004-400.webp 640w, /assets/media/derived/photo-post-sound-studio-n-march-2004-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-sound-studio-n-march-2004-800.webp" alt="对白混音：先清晰，再控制动态与掩蔽 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="790" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：对白混音：先清晰，再控制动态与掩蔽。 <span class="media-credit">摄影：Stockhausen_March_2004.jpg: Kathinka Pasveer derivative work: Shoulder-synth (talk) · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-painting-the-roses-red-with-two-strip-technicolo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-painting-the-roses-red-with-two-strip-technicolo-400.webp 640w, /assets/media/derived/photo-post-painting-the-roses-red-with-two-strip-technicolo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-painting-the-roses-red-with-two-strip-technicolo-800.webp" alt="对白混音：先清晰，再控制动态与掩蔽 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="545" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：对白混音：先清晰，再控制动态与掩蔽。 <span class="media-credit">摄影：SavidgeMichael · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S106] [Frame.io：Frame.io 博客](https://blog.frame.io/)。官方入口登记于 2026-12-16。用于核对核对后期协作与剪辑工作流文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S109] [EBU：EBU R128 响度建议](https://tech.ebu.ch/publications/r128)。官方入口登记于 2026-12-16。用于核对核对节目响度与真峰值目标；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）
- [S88] [YouTube：Creator Academy](https://creatoracademy.youtube.com/)。官方入口登记于 2026-12-16。用于核对核对平台创作规范与观众留存方法；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20211208002848/https://creatoracademy.youtube.com/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

