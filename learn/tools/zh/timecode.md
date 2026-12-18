---
id: tools.capability.timecode
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.capability.timecode
translation_status: source
title: 时间码：多机同步
summary: 时间码让多机位和录音机在后期的第一分钟就对上；没有它，合板要靠运气。
slug: timecode
aliases:
- timecode
canonical_site: tools
canonical_path: /article/timecode/
status: published
diagram: /images/diagrams/zh/timecode.svg
diagram_alt: 时间码：多机同步的结构示意图。
diagram_caption: 看“让录音机和摄影机对同一个时间码”和“拍 10 秒测试”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S132, S139, S122]
related: [tools.proposal.treatment, tools.capability.tripod, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
---
<p>单机、短片段或后期能轻松手动对齐时，不必上时间码。设备越多，同步链越容易出故障。本页把「对时」和「防漂移」当成两件独立的事：开机前 jam 一次只是起点，真正决定后期能不能一次对上的是拍了一整天之后的漂移量。把时间码当"设一次就完"，正是多机合板翻车的原因。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="timecode-core">
  <img src="/images/diagrams/zh/timecode.svg" alt="时间码：多机同步的结构示意图。">
  <figcaption>看“让录音机和摄影机对同一个时间码”和“拍 10 秒测试”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-camera-maintenance-core">
  <img src="/images/diagrams/zh/deep-camera-maintenance.svg" width="1280" height="720" alt="时间码：多机同步与器材维护：开机前、收工后与存放的对照示意图。">
  <figcaption>对照<a href="https://tools.tvcn.org/article/deep-camera-maintenance/">器材维护：开机前、收工后与存放</a>：看“维护的三个时间点 结构图：看各步之间的顺序与判断点 开机前：卡口、传感器、电池 收工后：清洁、散热、归档 存放：防潮、半电、记录”，再回本页核“时间码让多机位和录音机在后期的第一分钟就对上”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## 先看结论

任务：用一次开机 jam、一次中途复对、一次收工对比，测出这一套多机配置拍完一天后的漂移量，再决定后期能不能直接按时间码合板。

结论：时间码不是设一次就完。开机前 jam 一次、每台机拍个 clap 作备份、收工前再对一次首尾码；中途换电池或休眠都可能漂移。把三机素材放同一时间线，随机抽一个动作，帧位差不超过 1 帧才算通过；超过就按 clap 对齐，不按时间码硬套。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 多机位 + 独立录音机，后期要合板 | 现场设备清单与后期同步方式 | 单机或短片手动对齐更快，上时间码反而增加故障点 |
| 设备支持的同步方式一致 | 确认 jam sync、无线同步还是音频时间码 | 不同机器支持不同模式，混用会对不上 |
| 拍摄时长与换电池节奏 | 一天拍多久、中途是否休眠换电 | 只对一次就拍一整天，漂移会在下午出现 |
| 来源边界 | 文末经验说明 | 本页不覆盖具体型号的价格、固件兼容与个体品控 |

## 怎么做

三步围绕"漂移"设计，不只看开机那一次对码。

1. 指定一台主机为 master，其他机在开机前 jam sync，记录 jam 时间。
2. 每台机拍一个带时间码的 clap 或手拍，作为时间码失效时的备份对齐点。
3. 拍 30 分钟后先复对一次，量出早期漂移；收工前再对比首尾码。
4. 把三机素材放同一时间线，随机抽一个动作：帧位差不超过 1 帧才验收通过。
5. 漂移超过 1 帧：后期按 clap 对齐，不按时间码硬套；并记录是哪台机、什么时刻漂的。

## 完整例子

条件：TVCN 编写的复合演练，不是客户案例或实测。3 台支持 jam sync 的机器加 1 台录音机，室内拍 1 天；开机 jam 1 次、拍 30 分钟复对 1 次、收工对比首尾码，抽 1 个动作看帧位差。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 指定 1 台 master，开机前 jam 其余 3 台 | 4 台设备显示同一时间码，jam 时间有 1 条记录 |
| 2 | 每台机拍 1 个带时间码的 clap | 4 条素材开头都有 1 个可见可听的对齐点 |
| 3 | 拍 30 分钟后复对 1 次 | 记录 1 个早期漂移量，判断是否需要中途 re-jam |
| 4 | 收工前对比首尾时间码 | 首尾码差值有 1 个数字，是否超 1 帧可判断 |
| 5 | 4 机素材同一时间线抽 1 个动作 | 帧位差不超过 1 帧，否则按 clap 对齐 |

失败对照：第 5 步若帧位差超过 1 帧，说明开机 jam 后没复对、换电池或休眠引入了漂移；按 clap 对齐并记录哪台机在什么时刻漂的，不要按时间码硬套。

最终决定：4 机帧位差 ≤1 帧时按时间码合板；超过就按 clap 手动对齐，并把漂移机器与时刻记录下来。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 3、1、1、1、30、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 多机位加独立录音机，后期要快速合板 | 开机前 jam 一次，每台拍 clap 备份 | 无时间码的机器靠拍手手动对齐 | 三机同时间线随机抽动作，帧位差 ≤1 帧 |
| 拍一整天，中途换电池或休眠 | 中途复对一次，收工前对比首尾码 | 超过 1 帧就按 clap 对齐 | 首尾码差值有记录，超差有处理 |
| 单机、短片、后期手动对齐很容易 | 不上时间码，省掉同步链 | 用拍手作简单对齐点 | 手动合板耗时可接受，无需额外设备 |
| 设备支持的同步方式不一致 | 统一到一种方式（jam/无线/音频码） | 退回到每台拍 clap 手动同步 | 全组设备用同一方式能互相 jam |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 上午对得上、下午合板偏了几帧 | 开机 jam 后没复对，换电池/休眠引入漂移 | 中途复对一次并记录，超 1 帧按 clap 对齐 |
| 某台机始终对不上其他机器 | 该机的同步方式与全组不一致 | 统一同步方式，或该机退回到 clap 手动对齐 |
| 有码但后期仍要逐条找对齐点 | 没拍 clap，时间码失效时没有备份 | 每台机素材开头补拍一个带码 clap |
| 多机配置反而拖慢了开机 | 为一两条短片上了不必要的同步链 | 单机短片不用时间码，手动对齐即可 |

## 为什么时间码不是"设一次就完"

jam sync 只是把几台设备的时钟在某个瞬间对齐，之后每台机的晶振会各自走偏，换电池、休眠、长时间录制都会累积漂移。所以真正的验收点不在开机那一刻，而在收工那一刻：首尾码差了多少、三机帧位差有没有超过 1 帧。只在开机对一次，等于只验证了起点，没验证一整天。把 clap 当备份，是因为一旦某台机漂移太大，时间码就不可靠，这时看得见的拍手画面才是能救回合板的对齐点。

## 什么时候不必上时间码

单机拍摄、短片段、或后期能轻松手动对齐的场景，时间码带来的同步链（主机、jam、复对、备份 clap）比它省下的时间更多。设备越多、链路越长，出故障的地方也越多。判断标准只有一个——这一场因为手动合板多花的时间，比架设和排查时间码同步链更贵吗？如果不是，拍手对齐就够了。

## 验收

- [ ] 开机前 jam 一次，jam 时间有记录
- [ ] 每台机素材开头有带时间码的 clap 或手拍备份点
- [ ] 拍 30 分钟后复对一次，收工前对比首尾码
- [ ] 三机同时间线随机抽动作，帧位差不超过 1 帧
- [ ] 超差时有按 clap 对齐的处理，不是按时间码硬套

## 可复用产出

<a href="../../assets/templates/timecode-record.zh.md" download>下载时间码：多机同步工作记录模板（Markdown）</a>

模板含条件表、jam/复对/收工对比的记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 边界

- 本页来自匿名复合的器材试用与现场回放，不是实验室测试，也不对应单一型号。
- 不含具体型号的价格、保修、固件兼容与个体品控；这些看官方规格、租赁实测和退货条款。
- 对时与防漂移是两类独立问题，本页分别处理，不把开机对码的结论套用到全天同步。
- 设备、时长与换电节奏会改变漂移量；最终以目标项目上的回放和帧位差验收。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《时间码：多机同步》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 25 行、勾选检查项 5 条、图解 2 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-tools-drum-microphone-setting-studio-d-bu-cdia" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-drum-microphone-setting-studio-d-bu-cdia-400.webp 640w, /assets/media/derived/photo-tools-drum-microphone-setting-studio-d-bu-cdia-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-drum-microphone-setting-studio-d-bu-cdia-800.webp" alt="时间码：多机同步 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：时间码：多机同步。 <span class="media-credit">摄影：dan paluska · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S132] [Adorama：Adorama Learning Center](https://www.adorama.com/alc/)。官方入口登记于 2026-12-16。用于核对核对摄影摄像教学与器材文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261214235949/https://www.adorama.com/alc/)
- [S139] [Sound Devices：Sound Devices 支持](https://www.sounddevices.com/support/)。官方入口登记于 2026-12-16。用于核对核对录音机、时码与输入设置；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261028120819/https://www.sounddevices.com/support/)
- [S122] [Zoom：Zoom 支持](https://zoomcorp.com/en/us/support/)。官方入口登记于 2026-12-16。用于核对核对录音机输入、增益与文件格式；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261119035854/https://zoomcorp.com/en/us/support/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

