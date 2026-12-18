---
id: post.sound.sound-post
site: post
type: article
lang: zh
route_role: core
translation_key: post.sound.sound-post
translation_status: source
title: "声音后期：终混、母版与接收链路测量"
summary: "从锁定预混开始，核对路由与声道，按书面 brief 完成母版、响度和真峰值测量，再检查编码文件与接收播放链路。"
slug: sound-post
aliases: [sound-post, 声音后期, 终混, 母版, 响度, 真峰值, 声道, 接收链路]
canonical_site: post
canonical_path: /article/sound-post/
status: published
difficulty: intermediate
stage: post
format: workflow
tools: [audio, edit]
authors: ["TVCN 后期组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/sound-post.svg
diagram_alt: "终混交付链路：锁定预混，核对路由和声道，制作母版，测量响度与真峰值，派生编码文件，再检查接收端解码播放。"
diagram_caption: "先看预混是否锁定、路由与声道是否符合 brief，再看母版测量和编码文件；接收端无声或失真时沿文件、解码、设备和播放路径逐段排查。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
sources: [S27, S35]
depth: deep
deep_minutes: 9
related: [post.sound.sound, post.sound.loudness, post.delivery.mastering]
test_context: "复核方式为交付 brief 字段核对、BS.1770 术语检查、虚构数值演算和接收链路故障分段；未声称客户文件实测、特定软件复跑、平台转码通过或广播认证。"
known_failures: "需主动检查：预混未锁定即终混、总线增益重复计入、响度达标却真峰值超限、立体声缺相或左右反转、母版与编码文件混淆、平台转码后削顶、接收端解码或播放路由错误、用试听参数代替书面目标。"
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="sound-post-core">
  <img src="/images/diagrams/zh/sound-post.svg" width="1280" height="720" alt="终混交付链路：锁定预混，核对路由和声道，制作母版，测量响度与真峰值，派生编码文件，再检查接收端解码播放。">
  <figcaption>先看预混是否锁定、路由与声道是否符合 brief，再看母版测量和编码文件；接收端无声或失真时沿文件、解码、设备和播放路径逐段排查。图中为 TVCN 原创流程图，不是实测界面。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-sound-post-deep-check">
  <img src="/images/diagrams/zh/post-sound-post-check-zh.svg" width="1280" height="720" alt="声音后期：终混、母版与接收链路测量 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：建立交付卡；锁定输入。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

声音后期从已锁定的预混开始，不重新决定对白、环境、音乐的分层顺序。先确认交付 brief、路由、声道和参考播放路径，再做总线处理与母版；整片积分响度和真峰值必须按目标规范测量，不能凭片段峰值或手机试听判断。母版通过后，另测实际交付编码文件，并沿“文件—解码—设备—播放路径”检查接收结果。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 预混与参考画面已锁定 | 预混文件名、版本、校验值或受控路径 | 一边终混一边改剪辑和分层 |
| 接收方有书面音频 brief | 交付规格、合同附件或负责人确认 | 把网络常见目标当成当前项目标准 |
| 采样率、位深与封装明确 | 目标母版和分发文件的规格字段 | 只写“WAV”或“高质量”，不写具体参数 |
| 声道与布局明确 | brief 中的 2.0/5.1 等布局、顺序和标签 | 只数声道数量，不核对映射与相位 |
| 路由可逐段追踪 | 轨道、总线、主输出与导出通道表 | 总线增益重复相加，或某层被静音 |
| 测量范围与方法明确 | 规范规定的整片、响度类型、真峰值与容差 | 测了最响几秒或只看采样峰值 |
| 有可重复的参考监听 | 监听设备、音量位置、接口和房间说明 | 边修边换音量，失去比较基准 |
| 能取得实际交付文件 | 母版、编码文件及平台处理后的可下载版本 | 只测工程播放，不测交付链路 |

适合已有锁定预混的短片、访谈、广告和平台分发。前置条件是完成对白可懂度、环境连续与音乐平衡，并关闭会影响版本的自动化变化；若这些问题仍在返工，应回到声音篇与对白混音篇。

## 怎么做

1. 建立交付卡。逐项记录接收方、用途、母版与分发格式、声道布局、响度目标、真峰值上限、容差、片长和确认日期；未知项标为待确认，不套用其他项目数字。
2. 锁定输入。保存预混、画面版本和分轨快照，记录工程采样率、起始时间码、总帧数和运行时长；终混只从这一版派生。
3. 核对路由与声道。从源轨逐段跟到主输出，检查静音、发送、总线自动化和通道映射；用左右识别、单声道折叠和相位表确认布局，不只看轨道数量。
4. 建立参考监听。记录接口、音箱/耳机、房间、播放位置和工程输出校准；先复听预混的最轻、最响和转场位置，确认终混不会改变叙事层级。
5. 做最小总线处理。用整片动态和频谱判断是否需要总线压缩、限制或均衡；每次处理保存绕过版，只改变一个变量，防止用压限器同时掩盖混音问题和峰值问题。
6. 导出母版并测量。按 brief 导出无损母版，使用符合目标规范的方法测整片积分响度与最大真峰值；若静态增益能达标，先算增益，再检查真峰值是否仍合规。
7. 派生并复测分发文件。从合格母版生成目标编码文件，重新检查实际文件的响度、真峰值、采样率、声道、片长和封装；平台处理版能取得时另测，不假定与母版相同。
8. 走接收链路。把实际文件交给接收端，检查下载完整性、解码、设备识别、播放路由和输出；分别确认文件本身、播放器、设备与链路，记录回执。

先规格、后路由、再母版，是因为声道错误或重复增益会污染所有测量；先测母版、后测编码文件，是因为编码和平台处理可能改变峰值与可听结果。响度合格只完成一项验收，不等于对白清楚或接收端正常。

## 完整例子：90 秒立体声母版的教学演算

条件：虚构 90 秒成片，24 fps，48 kHz；接收方 brief 明确要求无损母版为 48 kHz/24-bit PCM、立体声 L/R，整片积分响度目标 −18 LUFS、允许偏差 ±0.5 LU，最大真峰值不超过 −2 dBTP；分发文件为 AAC 320 kb/s、48 kHz、2.0 声道。以上全部是教学假设的项目 brief，不是任何平台或广播标准。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 90 秒 × 24 fps = 2160 帧；将 brief 的母版、分发、响度、峰值和声道字段抄入交付卡 | 形成可核对目标，而不是引用“常用值” |
| 2 | 预混母版实测 −20.2 LUFS、最大真峰值 −4.0 dBTP；记录测量文件与范围 | 这是虚构输入，用来演示计算，不是软件实测 |
| 3 | 静态增益差：−18 − (−20.2) = +2.2 dB；预测真峰值 −4.0 + 2.2 = −1.8 dBTP | 响度可到目标，但预测峰值超限 0.2 dB |
| 4 | 不直接接受超限：先查局部峰值和总线处理；若能无损降低该峰值，再重测整片 | 不把 0.2 dB 峰值问题扩大成整片硬压 |
| 5 | 假设修复后仍测 −20.0 LUFS、−2.0 dBTP；响度低于目标 2.0 dB，需重新平衡动态 | 说明单次限制不能同时证明两项合格 |
| 6 | 调整后导出母版 V03，测得 −18.1 LUFS、−2.1 dBTP；逐项对照 brief | −18.1 在 −18 ±0.5 内，−2.1 不超过 −2，通过教学目标 |
| 7 | 从 V03 生成 AAC 320 kb/s、48 kHz、2.0；复测得 −18.1 LUFS、−1.7 dBTP | 母版合格不能代替编码文件；分发峰值按实际 brief 处理 |
| 8 | 若 brief 同时规定编码文件不超过 −2 dBTP，则从母版降低 0.3 dB 后重新编码并复测 | 得到 −18.4 LUFS、预测 −2.0 dBTP 的候选，必须实际复测后验收 |

本例最终保留无损母版 V03，分发文件另行调整并实测，不用母版读数代替编码结果。若接收方把目标改为广播规范、5.1 布局或更严峰值，就必须改交付卡、路由与测量流程，不能沿用 −18 LUFS 和立体声假设。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 90、90、24、48、48、24 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 加增益后响度达标、真峰值超限 | 回查局部峰值与动态，不盲目硬压 | 按 brief 降低整体增益并确认响度仍合格 | 同时重测整片响度与最大真峰值 |
| 响度低但峰值已到上限 | 调整过头动态或局部峰值 | 与接收方确认更合适的目标版本 | 比较处理前后对白、音乐和瞬态 |
| 立体声单声道折叠后字变少 | 查极性、延迟与相关元音抵消 | 调整相位相关轨或重做路由 | 相关表、单声道试听与逐句核对 |
| 左耳与右耳内容疑似反转 | 用识别信号和实际听音核对映射 | 按 brief 重排导出通道 | 声道识别、相位与左右内容记录 |
| 母版正常、编码文件削顶 | 从母版重新派生并检查编码设置 | 给编码版留 brief 要求的余量 | 测实际编码文件，不沿用母版报告 |
| 平台处理后声音改变 | 取得处理版并定位差异 | 联系接收方或调整分发母版 | 比较同一时间码的响度、峰值与可听结果 |
| 接收端无声但文件正常 | 查播放器、设备识别与输出路由 | 用另一条已知正常链路对照 | 文件解码、设备菜单、系统输出逐段确认 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 整片越推越响，对白却更累 | 用总增益和硬压限替代层级修复 | 回到锁定预混，减少总线处理并重做平衡 |
| 响度达标但真峰值超标 | 只测响度，未同时检查重建峰值 | 按 brief 修局部峰值或留余量，再测实际文件 |
| 低音在单声道里消失 | 左右相关信号反相或延时不一致 | 查极性、延时和路由，做单声道折叠复听 |
| 某声道没有对白 | 源轨、发送或导出映射遗漏 | 从源轨追到输出，用识别信号核对每个通道 |
| 工程正常，下载文件声音不对 | 导出预设、编码或下载版本错误 | 核对文件哈希/版本、媒体信息与实际下载文件 |
| 平台版比母版刺耳 | 编码或平台处理改变峰值与频谱 | 取得实际处理版，按同一时间码比较并重做分发版 |
| 接收端没声音但耳机里正常 | 设备未识别文件或播放路由指向别处 | 检查解码、设备菜单、系统输出与外接设备链路 |

## 验收清单

- [ ] 书面交付 brief 已记录用途、格式、采样率、位深、声道、响度、真峰值、容差和确认日期。
- [ ] 预混、画面、工程和参考监听已锁定，终混每轮只改一个变量并保留绕过版。
- [ ] 路由从源轨到主输出可追溯，声道映射、左右识别、单声道折叠与相位检查通过。
- [ ] 无损母版的实际文件参数与 brief 一致，没有把工程播放参数当成文件参数。
- [ ] 母版整片积分响度和最大真峰值均按目标方法测量，结果在容差内。
- [ ] 分发编码文件从合格母版派生，并重新核对响度、真峰值、采样率、声道、片长和封装。
- [ ] 能取得的平台处理版已复测；接收端文件、解码、设备与播放路由均有记录。
- [ ] 交付清单、测量报告、未解决限制和接收回执归档，试听参数未写成通用标准。

## 可复用产出

下载终混母版与接收链路记录模板。把书面 brief、路由核对、母版测量、编码复测和接收故障分段放在同一份记录，每个导出版本新增一行，不覆盖旧结果。

<a href="../../assets/templates/sound-post-record.zh.md" download>下载终混母版与接收链路记录模板（Markdown）</a>

> 意图分工：本页从锁定预混负责终混、声道、母版与接收链路测量；同集群先读 <a href="https://post.tvcn.org/article/loudness/">响度：平台目标与真峰值</a> 建立总判断，再回到本页。剪辑到预混的对白/环境/音乐分层由 sound 负责，本页不重复。

<!-- INTENT_SCOPE -->
<section><h2>意图边界</h2><p>本页只解决「声音后期：终混、母版与接收链路测量」；不重新设计对白/环境/音乐分层，不替代声音采集、创意声音设计或对白预混。</p></section>

## 边界

- 本文从锁定预混负责终混、母版与交付测量，不重复声音篇的对白/环境/音乐分层，也不替代对白混音、环境声采集和创意声音设计。
- −18 LUFS、±0.5 LU、−2 dBTP、48 kHz/24-bit、AAC 320 kb/s 和立体声全部是虚构 brief 的教学假设，不是通用标准；当前项目必须使用接收方书面数字。
- 响度和真峰值合格不证明台词可懂度、声道空间感、所有设备播放或法律/平台认证通过；这些需各自验收。
- 本例只做文档与数值演算，没有客户文件、软件、编码器、平台处理或播放设备实测；最终以实际交付文件与接收链路回执为准。



<figure class="article-photo" data-media-id="photo-post-video-shooter-at-work" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-shooter-at-work-400.webp 640w, /assets/media/derived/photo-post-video-shooter-at-work-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-shooter-at-work-800.webp" alt="声音后期：终混、母版与接收链路测量 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声音后期：终混、母版与接收链路测量。 <span class="media-credit">摄影：KelvinJM · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-photo-two-female-technicians-at-editing-tables-w" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-photo-two-female-technicians-at-editing-tables-w-400.webp 640w, /assets/media/derived/photo-post-photo-two-female-technicians-at-editing-tables-w-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-photo-two-female-technicians-at-editing-tables-w-800.webp" alt="声音后期：终混、母版与接收链路测量 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="943" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：声音后期：终混、母版与接收链路测量。 <span class="media-credit">摄影：Unknown authorUnknown author · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [分镜表：把一句话拆成 8 个能拍的镜头](https://story.tvcn.org/article/storyboard/)，下游读 [声音吊杆：双系统、无线、杆操](https://shoot.tvcn.org/article/deep-sound-rig/)，横向读 [声音：先对白，再音乐](https://post.tvcn.org/article/sound/)。

## 参考与延伸阅读

- [S27] [ITU-R BS.1770：响度与真峰值测量](https://www.itu.int/rec/R-REC-BS.1770/en) — 项目登记日期 2026-11-27。用于核对积分响度、节目响度与真峰值的测量术语；不用于给本例或接收方指定目标数字，也不证明任何文件已经通过测试。 · [存档快照](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 项目登记日期 2026-11-26。用于核对时间线路由、自动化、混音与导出的操作入口；不用于确认特定版本的声道行为、编码器结果、响度合规或接收设备表现。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)

<!-- SOURCES_END -->

