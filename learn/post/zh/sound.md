---
id: post.sound.sound
site: post
type: article
lang: zh
route_role: core
translation_key: post.sound.sound
translation_status: source
title: "声音：先对白，再音乐"
summary: "先修到每句对白不靠字幕也能听懂，再补连续环境声，最后才让音乐进入。任何一层盖住上一层，就退回上一层重做。"
slug: sound
aliases: [sound]
canonical_site: post
canonical_path: /article/sound/
status: published
difficulty: beginner
stage: edit
format: short-film
tools: []
authors: ["TVCN 后期组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/sound.svg
diagram_alt: "声音制作顺序：先修对白可懂度，再补环境声连续性，确认无音乐版成立，最后加入音乐并三遍复查。"
diagram_caption: "先看对白是否不靠字幕也能听懂，再补空间，最后加音乐；音乐掩盖辅音或环境声突然中断时，退回对应层修复。图中为 TVCN 原创流程图，不是实测界面。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [post.editing.sound-bridge, post.sound.sound-post, shoot.camera.axis-line]
sources:
- S27
- S35
test_context: "复核方式为逐层检查操作条件与验收动作；例子采用虚构 45 秒片段、24 fps 和 48 kHz 演算，未声称客户试映、观众数据或特定软件实机复跑。"
known_failures: "需主动检查：音乐掩盖辅音、降噪后人声金属化、环境声在切点归零、房间声音色不一致、无音乐版结构散、仅声音顺序混乱。"
verified: 2026-11-28
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="sound-core">
  <img src="/images/diagrams/zh/sound.svg" width="1280" height="720" alt="声音制作顺序：先修对白可懂度，再补环境声连续性，确认无音乐版成立，最后加入音乐并三遍复查。">
  <figcaption>先看对白是否不靠字幕也能听懂，再补空间，最后加音乐；音乐掩盖辅音或环境声突然中断时，退回对应层修复。图中为 TVCN 原创流程图，不是实测界面。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-sound-deep-check">
  <img src="/images/diagrams/zh/post-sound-check-zh.svg" width="1280" height="720" alt="声音：先对白，再音乐 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：锁定参考版本；对白单独听。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

声音的任务不是让每一秒都有东西响，而是让观众先听懂人，再相信空间，最后感到情绪。顺序固定为：对白修复与可懂度、环境声连续性、无音乐版结构、音乐与留白、三遍复查。音乐只能在上一层已经成立时进入；如果加上音乐后辅音变模糊，先退音乐，不要继续堆混音。

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 已有可锁定的画面版本 | 序列版本、参考片文件名与总时长 | 边改画面边调声音，导致每次判断基准不同 |
| 对白源片有完整句柄 | 查看波形、源入出点与备用 take | 拉伸半个词补长度，或把截断辅音交给降噪 |
| 每个空间有同条件环境声 | 场记、录音文件、麦克风位置与增益记录 | 用另一场房间声填洞，造成音色跳变 |
| 能关闭音乐做基线 | 总线静音与自动化解绑 | 先铺满音乐，再把所有问题都调大 |
| 目标响度与真峰值要求已知 | 交付规格、平台或接收方书面要求 | 把对白可懂度当成一个响度数字 |
| 有可重复的监听路径 | 耳机、监听音箱与目标播放设备 | 只在笔记本扬声器上确认低音和辅音 |

适合短片、访谈、对话戏和旁白片的后期初版。前置动作是统一素材、帧率、采样率和参考画面；如果现场台词根本听不清，先找备用 take、补录或 ADR，不要用字幕和音乐替代声音。

## 怎么做

1. 锁定参考版本。记录序列帧率、起始时间码、总时长、音频采样率、画面版本和本轮的参考设备。先存一版只含对白与环境声的混音。
2. 对白单独听。按句标记听不清的字、截断的尾音、喷麦、齿音、衣物摩擦和突然的音量变化；先分持续噪声、间歇噪声和人声瑕疵，再选处理方式。
3. 先换源，再处理。若有更完整的备用 take，先替换；只有单条可用时，才对局部噪声、爆音或齿音做保守处理。每次处理后立即听处理前后，确认没有出现金属声、呼吸消失或字头变软。
4. 铺连续环境声。从同一空间、同一麦克风位置和同一增益的素材取底；在对白空隙铺够长度，切点用短交叉淡化连接，避免背景突然归零。
5. 关闭音乐看结构。从片头连续播放，记下第一次失去兴趣、信息不清楚或情绪没有变化的位置。先改画面、停顿或声音动作，不用音乐掩盖结构问题。
6. 音乐按任务进入。只给转折、决定、时间变化或结尾一个明确任务；先用音乐总线静音和自动衰减建立层级，再微调平衡。音乐不是恒定背景墙。
7. 保留有目的的留白。删除无任务的音乐段，让环境声、呼吸、动作声或沉默承担压力；如果一段音乐删掉后场景才更清楚，就保留删除版。
8. 三遍复查。第一遍闭眼只听声音，判断人物、地点、动作和顺序；第二遍只看画面，检查口型、动作与声音是否同步；第三遍正常观看并操作参考音量，记录任何想调音量的时间码。

先对白、再空间、后音乐，是因为后一层会改变前一层的听感。倒过来做，音乐和降噪会共同掩盖问题，最后无法判断是台词、空间还是配乐需要返工。

## 完整例子：45 秒厨房对话的声音分层

条件：虚构厨房对话片段，45 秒，24 fps 非丢帧，48 kHz 音频，序列从 00:00:00:00 开始。共有六句对白、一条 30 秒同场环境声和一条 45 秒候选音乐。人物、台词、软件和项目均为教学设定，不是客户素材或实测记录。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 45 秒 × 24 fps = 1080 帧；关闭音乐，逐句听六句对白 | 建立无音乐基线，问题只落在 D04 的首辅音和 D06 的尾音 |
| 2 | D04 换用辅音完整的备用 take；D06 恢复源句柄并保留自然呼吸 | 不靠拉伸补词；替换后仍逐句核对口型和画面节奏 |
| 3 | 环境声 RT01 来自同一厨房设置；对白之间的八处空隙共用这条素材 | 空隙有连续底噪；相接处各试 6 帧交叉淡化，即 0.25 秒 |
| 4 | 在无音乐版标出两个真正需要能量变化的位置：第 18 秒的决定、第 41 秒的离场 | 音乐只进入这两处，其他位置保留环境声或沉默 |
| 5 | 音乐出现时先试总线衰减 6 dB，再按实际听感细调；同时保留无人声的音乐段 | 6 dB 只是本例起点，不是标准；验收看辅音是否仍清楚 |
| 6 | A/B 两版使用同一画面、同一对白和同一环境声，唯一变量为音乐总线开或关 | 若 B 版更不清楚，撤音乐或改自动衰减；不同时改降噪和画面 |

核算：6 帧 ÷ 24 fps = 0.25 秒。这里能验证的是时间线长度与连接位置，不能证明某种降噪强度或音乐音量适合所有片段。最终决定是把音乐限制在第 18 秒和第 41 秒附近，并保留两处无人声留白；如果 D04 没有完整备用 take，或目标播放规范不允许当前响度，这个决定就要回到对白修复和终混分别处理。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 45、45、24、48、00、00 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表：判断先退回哪一层

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 不靠字幕能听懂，但音乐一进就模糊 | 退音乐或重做对白时段的音乐衰减 | 把音乐移到句间或换成低频更少的段落 | A/B 只改变音乐，逐句比较字头和尾音 |
| 降噪后句子更干净，但人声像金属 | 降低处理强度并恢复部分自然底噪 | 换更完整源片或局部处理 | 处理前后同音量听呼吸、齿音和空间感 |
| 单句被噪声淹没，其他句正常 | 找备用 take 或局部修复 | 补录或 ADR | 只听该句及其前后呼吸，确认不是全局误修 |
| 镜头一切，房间突然变安静 | 用同场环境声补空隙并处理交叉淡化 | 从同条件长镜头提取稳定底噪 | 静音画面后单独听切点前后 |
| 无音乐版拖，加音乐才顺 | 回到画面信息、停顿或声音动作 | 删重复台词或延长有目的的反应 | 对比无音乐版第一次失去兴趣的时间码 |
| 每句都要调音量 | 先查句间电平突跳、爆音和压缩 | 再查监听设备与播放响度 | 记录突跳时间码，逐句而不是整段处理 |
| 某种留白令人不适 | 判断是刻意张力还是信息缺失 | 用动作声、呼吸或一句台词补因果 | 闭眼听后能否说出人物在等什么 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 歌词一响，观众就漏掉否定词 | 音乐在中高频和动态上遮住字头 | 先退音乐，再在对白时段做总线衰减或换段 |
| 降噪后人声发闷、像水下 | 全局处理把语音细节和环境一起削掉 | 恢复原轨，改局部处理并逐句听 |
| 喷麦只修掉爆音，句子却变短 | 波段修得太宽或直接切掉完整音节 | 用低切、去爆音和完整源句柄，不截词 |
| 切点像突然断气 | 共同环境声在画面切点归零 | 铺同场环境声，在稳定波形处交叉淡化 |
| 两个房间听起来是同一间 | 环境声来自不同空间或麦克风条件 | 按场景分轨，使用匹配素材或补录 |
| 音乐撤掉后故事散了 | 画面没有承担信息变化和情绪转折 | 先修剪辑与动作，再决定音乐是否真的必要 |
| 闭眼听不知道下一步发生什么 | 关键动作没有声音，顺序只靠画面 | 补真实动作声或调整声音揭示顺序，不滥用旁白 |

## 验收清单：检查

- [ ] 参考画面、序列设置、音频版本和本轮唯一变量已记录。
- [ ] 每句对白不靠字幕也能听懂，否定词、名字、数字和尾音完整。
- [ ] 处理后的声音没有明显金属感、呼吸消失或音节变软。
- [ ] 每个场景的环境声连续，切点没有突然静音或音色跳变。
- [ ] 无音乐版已经成立，音乐只承担写明的信息或情绪任务。
- [ ] 至少一处留白有叙事目的，不是忘记铺音乐。
- [ ] 闭眼听、只看画面、正常观看三遍都通过，问题时间码已记录。
- [ ] 交付响度与真峰值按目标规范另测，本页未把试剪参数当认证结果。

## 可复用产出：延伸

下载声音分层记录模板。它把对白问题、环境声来源、音乐任务、A/B 条件和返工决定放在一张表里，适合每个场景或每个混音轮次复制使用。

<a href="../../assets/templates/sound-record.zh.md" download>下载声音分层与复查记录模板（Markdown）</a>

## 边界

- 本文讨论剪辑到预混的可操作顺序，不替代终混、声场设计、ADR 表演指导和交付认证。
- 45 秒、6 帧淡化、6 dB 音乐衰减和 30 秒环境声都是本例设定，不是所有语速、空间或平台的统一标准。
- 不靠字幕听懂属于可懂度验收，不等同于通过 BS.1770 响度或真峰值测试；最终数字必须来自目标交付规范。
- 示例没有声称客户试映、理解率提升、设备对比或软件实机复跑；它只展示如何记录分层决策。
- Avid 资料用于确认常见时间线音频操作入口，不构成对具体降噪算法或音乐平衡的独立评测。



<figure class="article-photo" data-media-id="photo-post-blue-yeti-nano-microphone-5" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-blue-yeti-nano-microphone-5-400.webp 640w, /assets/media/derived/photo-post-blue-yeti-nano-microphone-5-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-blue-yeti-nano-microphone-5-800.webp" alt="声音：先对白，再音乐 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="718" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声音：先对白，再音乐。 <span class="media-credit">摄影：Kent Madsen · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-the-sound-engineers" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-the-sound-engineers-400.webp 640w, /assets/media/derived/photo-post-the-sound-engineers-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-the-sound-engineers-800.webp" alt="声音：先对白，再音乐 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="857" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声音：先对白，再音乐。 <span class="media-credit">摄影：bekassine... · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [版权链：版权、合同、音乐](https://context.tvcn.org/article/deep-copyright-chain/)，下游读 [动效节奏：音乐点与帧](https://animation.tvcn.org/article/mg-rhythm/)，横向读 [对白混音：先清晰，再控制动态与掩蔽](https://post.tvcn.org/article/mix-dialogue/)。

## 参考与延伸阅读

- [S27] [ITU-R BS.1770：响度与真峰值测量](https://www.itu.int/rec/R-REC-BS.1770/en) — 2026-11-28 访问。用于区分节目响度、真峰值与对白可懂度；不用于证明音乐平衡、降噪强度或本例的创意决定。 · [存档快照](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-28 访问。用于核对时间线、音频片段、自动化和混音操作入口；不同版本的功能名称与联动行为需单独复核。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)

<!-- SOURCES_END -->

