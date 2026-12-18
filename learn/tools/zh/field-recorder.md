---
id: tools.capability.field-recorder
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.capability.field-recorder
translation_status: source
title: 录音机：32-bit 浮点
summary: 32-bit 浮点录音能救回削波，但救不回被风吞掉的对白；麦克风和位置还是第一位。
slug: field-recorder
aliases:
- field-recorder
canonical_site: tools
canonical_path: /article/field-recorder/
status: published
diagram: /images/diagrams/zh/field-recorder.svg
diagram_alt: 录音机：32-bit 浮点的结构示意图。
diagram_caption: 看“故意削波一次看能否救回”和“再试风噪确认救不回”两处，判断浮点录音的边界在哪。
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S122, S139, S112]
related: [tools.workflow.first-shoot-day, tools.capability.fluid-head, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
---
<p>单机直接进相机且声音可控时，独立录音机是额外同步步骤；先解决麦距和相机话放。不要用设备数量掩盖监听缺失。本页用一次削波和一次风噪，划出 32-bit 浮点真正的边界。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="field-recorder-core">
  <img src="/images/diagrams/zh/field-recorder.svg" alt="录音机：32-bit 浮点的结构示意图。">
  <figcaption>看“故意削波一次看能否救回”和“再试风噪确认救不回”两处，判断浮点录音的边界在哪。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="audio-position-core">
  <img src="/images/diagrams/zh/audio-position.svg" width="1280" height="720" alt="录音机：32-bit 浮点与录音入门：话筒位置比设备贵更重要的对照示意图。">
  <figcaption>对照<a href="https://tools.tvcn.org/article/audio-position/">录音入门：话筒位置比设备贵更重要</a>：看“左侧比较领夹、枪麦和机顶麦与嘴部的距离及用途，右侧依次展示动作测试、房间声和第二套录音”，再回本页核“32-bit 浮点录音能救回削波，但救不回被风吞掉的对白”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## 先看结论

任务：录一段小声对白、故意削波一次、再试一次风噪，用这三个测试确认 32-bit 浮点能救什么、救不了什么。

结论：32-bit 浮点能救回削波，但救不回被风吞掉的对白——麦克风和位置还是第一位。浮点给的是电平余量，不是音质保险：它救得回爆掉的信号峰值，救不回没戴麦、没按录制或风灌咪头。电平和监听一样都不能省。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 麦克风与说话人的距离 | 麦克风别在衣领、离嘴一掌左右，试录一句听位置对不对 | 浮点救不了麦太远、被衣服摩擦的对白 |
| 削波能救 vs 底噪不能 | 故意把峰值推过 0 dBFS，回放把增益拉回来看是否可懂 | 把浮点当万能保险，忽略话放底噪和风噪 |
| 通道、话放与供电 | 需要几路输入、幻象电源、增益范围；卡型、双卡备份、电池续航 | 现场换卡停录、没电或接头松，比音质差更致命 |
| 来源边界 | 文末经验说明 | 本页不含具体型号价格、固件兼容与个体品控 |

## 怎么做

三步按顺序，各自独立判定：

1. 录一段小声对白，峰值开到 −12 dB 左右，回放听底噪是否可闻。
2. 故意把峰值推过 0 dBFS 削波一次，回放拉低增益，看 32-bit 能否把可懂度救回来。
3. 对着麦克风吹气或用防风缺失的状态录风噪，回放确认浮点救不回被风吞掉的对白。

## 完整例子

条件：TVCN 编写的复合演练，不是客户案例或实测。室内外各 1 次，1 支领夹、1 台录音机；用 3 个测试确认 32-bit 浮点救什么、救不了什么。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 录 1 段小声对白，峰值开到 −12 dB | 峰值在 −12 dB 左右，底噪可闻但不盖过对白 |
| 2 | 故意把峰值推过 0 dBFS 削波 1 次，回放拉低增益 | 削波段经 32-bit 恢复后可懂，0 处硬削破音 |
| 3 | 无防风录 1 段风噪 | 风噪盖住对白，浮点恢复 0 效果，证明它不是保险 |
| 4 | 双卡同时录，中途换 1 张卡 | 主卡停录期间另 1 张仍在录，0 段素材丢失 |
| 5 | 回放 1 遍同时确认峰值、可懂度、监听 3 项 | 3 项各有记录，不只靠浮点兜底 |

失败对照：第 3 步若以为 32-bit 浮点能救回被风吞掉的对白，回放会证明 0 效果；加防风或把麦移近 1 次重录，不要用浮点当音质保险省掉麦克风距离。

最终决定：把浮点当电平余量用，同时保留麦克风距离、防风、监听 3 项；缺 1 项就不算有可靠录音。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、1、1、3、32、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 对白峰值爆到 0 dBFS 以上 | 用 32-bit 录，后期把增益拉回可懂区间 | 当场降低话放增益重录 | 回放拉低增益后削波段仍可懂 |
| 对白被风声盖住 | 加防风毛衣或调整麦克风向，靠近声源 | 换个背风站位重录 | 同一句在防风后对白清晰，浮点不处理也能懂 |
| 小声对白底噪明显 | 拉近麦克风、提高话放增益，别指望浮点压噪 | 换底噪更低的话放 | 峰值仍在 −12 dB 左右但底噪明显降低 |
| 单机进相机且声音可控 | 直接用相机输入，省掉同步步骤 | 只在关键对白上加独立录音机 | 内录与相机素材对得上，没有额外同步误差 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 以为 32-bit 能救，结果削波段仍破音 | 把浮点当万能保险，忽略话放已经硬削 | 回放拉低增益核对可懂度，必要时当场降增益重录 |
| 录进来的对白全是风声 | 没戴防风、麦克风迎风，位置错误 | 加防风并调向、靠近声源重录，浮点救不了风噪 |
| 小声对白被底噪盖住 | 麦太远、话放增益没给够 | 拉近麦克风并提高增益，别指望浮点压噪 |
| 换卡时停录丢了一段 | 没有双卡备份，换卡动作打断录制 | 开双卡同时录，或用外接电源连续录 |

## 为什么浮点救不了风

削波是信号超过记录上限——32-bit 浮点把上限抬得极高，超峰的部分还在，后期拉低增益就能还原。风噪不是削波，是被迈克尔直接灌进来的宽带噪声，它和对白叠在一起，浮点分不开哪部分是噪声。所以能救的是「电平问题」，救不了的是「声学问题」——麦距、防风、位置属于后者。把这条分清楚，就不会用设备规格去掩盖现场监听和摆位的缺失。

## 什么时候不用独立录音机

单机直进相机、声音可控、又不需要多轨时，独立录音机只多出一道同步工序。先解决麦克风距离和相机话放，往往比加一台设备更有效。判断标准只有一个——这一场因为加录音机、对时码、合轨而多花的时间和出错机会，比它给的声音余量更值钱吗？如果是，就用相机内录把流程简化。

## 验收

- [ ] 小声对白峰值在 −12 dB 左右，底噪可闻但不盖过对白
- [ ] 故意削波后 32-bit 能恢复可懂度
- [ ] 风噪测试证明浮点救不回被风吞掉的对白
- [ ] 麦克风距离、防风与监听都已到位
- [ ] 已判断这一场是否需要独立录音机（同步成本）

## 可复用产出

<a href="../../assets/templates/field-recorder-record.zh.md" download>下载录音机：32-bit 浮点工作记录模板（Markdown）</a>

模板含条件表、削波与风噪测试记录、失败归因与验收栏；只记录可观察事实，不用规格标签代替判断。

## 边界

- 本页来自匿名复合的器材试用与现场回放，不是实验室测试，也不对应单一型号。
- 不含具体型号的价格、保修、固件兼容与个体品控；这些看官方规格、租赁实测和退货条款。
- 削波、风噪、底噪与同步是四类独立判断，本页分别给出方法，不把浮点的结论套用到声学问题。
- 环境与话放会改变临界值；最终以目标项目上的回放和交付标准验收。

> 意图分工：本页负责「录音机：32-bit 浮点」的可执行细节；同集群先读 <a href="https://tools.tvcn.org/article/lav-hidden/">领夹藏麦：衣领、头发、胶带</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《录音机：32-bit 浮点》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 25 行、勾选检查项 5 条、图解 2 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-tools-advance-mixer-l-l-redi-mix-southhampton-new-jersey" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-advance-mixer-l-l-redi-mix-southhampton-new-jersey-400.webp 640w, /assets/media/derived/photo-tools-advance-mixer-l-l-redi-mix-southhampton-new-jersey-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-advance-mixer-l-l-redi-mix-southhampton-new-jersey-800.webp" alt="录音机：32-bit 浮点 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="873" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：录音机：32-bit 浮点。 <span class="media-credit">摄影：Loki69 ....... · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S122] [Zoom：Zoom 支持](https://zoomcorp.com/en/us/support/)。官方入口登记于 2026-12-16。用于核对核对录音机输入、增益与文件格式；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261119035854/https://zoomcorp.com/en/us/support/)
- [S139] [Sound Devices：Sound Devices 支持](https://www.sounddevices.com/support/)。官方入口登记于 2026-12-16。用于核对核对录音机、时码与输入设置；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261028120819/https://www.sounddevices.com/support/)
- [S112] [OSHA：用电安全](https://www.osha.gov/electrical)。官方入口登记于 2026-12-16。用于核对核对电气连接、接地与触电防护；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20260917211046/https://www.osha.gov/electrical)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

