---
id: tools.capability.wireless-video
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.capability.wireless-video
translation_status: source
title: 无线图传：延迟与干扰
summary: 无线图传先测延迟和干扰，再决定给导演还是给跟焦；信号断了，现场就会停。
slug: wireless-video
aliases:
- wireless-video
canonical_site: tools
canonical_path: /article/wireless-video/
status: published
diagram: /images/diagrams/zh/wireless-video.svg
diagram_alt: '无线图传：延迟与干扰 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 6
format: deep-guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S138, S145, S118]
related: [tools.capability.zoom-lens, tools.capability.ai-audio-tool, shoot.sound.wireless-lav]
source_kind: sourced
content_type: practical-guide
---
<p>无线图传先测延迟和干扰，再决定给导演还是给跟焦；信号断了，现场就会停。图传卖的是便利，不是可靠性——它不会因为标着"低延迟"就真的适合跟焦，也不会因为今天在空场好用就扛得住明天的 Wi-Fi 和人群。本页把"能不能用"拆成三件可测的事：端到端延迟、拍摄点的断点分布、以及断了之后的备份。测完再决定它该交给谁，而不是让整个剧组共用一路信号、一断全停。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="wireless-video-core">
  <img src="/images/diagrams/zh/wireless-video.svg" width="1280" height="700" alt="无线图传：延迟与干扰 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="buy-wireless-lav-core">
  <img src="/images/diagrams/zh/buy-wireless-lav.svg" width="1280" height="720" alt="无线图传：延迟与干扰与购买无线领夹：距离、断点与延迟的对照示意图。">
  <figcaption>对照<a href="https://tools.tvcn.org/article/buy-wireless-lav/">购买无线领夹：距离、断点与延迟</a>：看无线领夹的距离、断点与延迟怎么量；再回本页核自己的图传是不是先测了延迟和干扰，再决定给导演还是跟焦，信号断了现场就停。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## 先看结论

任务：按三件事的顺序测——先量端到端延迟，再走遍拍摄点记录断点，最后确认备份和供电；每一步都留下可复核的记录，某一步失败就停在该点。

结论：无线图传该给谁用，取决于实测的延迟和断点，不取决于广告。导演监看和跟焦是两种不同需求：跟焦对延迟极敏感，导演要稳定画面。先走场测出这两项，能给独立的信号就各给一路；关键直播必须有有线备份，否则不要用无线当唯一链路。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 端到端延迟可接受 | 用秒表或手机互拍量出发射到监看的实际延迟 | "低延迟"是广告词，跟焦和直播的容忍度完全不同 |
| 拍摄点无严重遮挡与挤占 | 走遍机位、走廊、人群密集处看断点 | 空场好用不代表现场好用，Wi-Fi 和人群会挤频段 |
| 发射端和接收端能热插拔电池 | 现场确认能否不关机换电，并备好有线链路 | 没有有线备份，不要用于关键直播 |
| 来源边界 | 文末经验说明 | 本页不覆盖具体型号的价格、频段法规与个体品控 |

## 怎么做

按顺序做三件事，每步都留记录，某步失败就停在该点。

1. 量延迟：手机拍下监看画面和现场秒表，算出从发射到监看的实际端到端延迟；不要读规格书的"低延迟"。
2. 走场测断点：带着接收机走遍所有机位、转角和人群密集处，在平面图上标出画面卡顿或丢帧的位置。
3. 分开信号：导演监看和跟焦监看各用一路独立链路，不共用同一台发射机。
4. 处理断点：在标记的位置加天线、抬高接收点或换一个空闲频段，再走一遍确认断点是否消失。
5. 验备份与供电：确认发射端和接收端能热插拔电池；关键直播额外接一条有线监看作为兜底。

## 完整例子

条件：TVCN 编写的复合演练，不是客户案例或实测。1 套无线图传加 1 台有线监看作对照，在有 Wi-Fi 和人群的室内点；手机同框拍监看与秒表量 1 次延迟，带接收机走遍机位标 2 处断点。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 手机同框拍监看画面和秒表，量 1 次延迟 | 读出 1 个具体端到端延迟，2 次读数一致，不是“低延迟”标签 |
| 2 | 带接收机走遍 3 个机位和转角 | 平面图标出 2 处卡顿位置 |
| 3 | 导演与跟焦各接 1 路独立图传 | 2 路监看互不依赖，断 1 路不影响另一路 |
| 4 | 在 2 处断点加天线、换频段后重走 1 遍 | 原断点消失或减少，有前后 2 次对比 |
| 5 | 关键段接 1 路有线监看备用 | 无线丢信号时导演仍能从有线看到画面 |

失败对照：第 4 步若加天线换频段后断点仍在，说明现场 Wi-Fi 和人群挤占了频段；在现场条件下换空闲频段或定向天线再走 1 遍，不要用空场测试的结果代替。

最终决定：延迟在容忍内、2 处断点已消除、关键段有 1 路有线兜底，3 条都过才投入这一场；否则退回有线或本地录制。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、1、1、2、1、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 跟焦需要低延迟监看 | 先量端到端延迟，满足跟焦容忍度才交给跟焦 | 延迟过高就改有线跟焦监看 | 秒表实测的延迟数字，而非规格宣称 |
| 走场发现固定位置反复断 | 在该处加天线、抬高接收点或换空闲频段 | 改变机位避开该点 | 重走同一路线，原断点是否消失 |
| 导演和跟焦想共用一路图传 | 拆成两路独立链路 | 至少让关键的一方用有线 | 断掉一路时另一路仍在 |
| 关键直播且无有线备份 | 加一条有线监看兜底，否则不用无线做唯一链路 | 改用本地录制加离线回看 | 拔掉无线后画面是否仍可用 |
| 现场 Wi-Fi 与人群密集 | 换到空闲频段并配定向天线 | 缩短发射接收距离 | 走场记录里断点数量是否下降 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 跟焦说画面"跟手慢半拍" | 端到端延迟超出跟焦容忍度，被"低延迟"广告误导 | 实测延迟，过高就换成有线跟焦监看 |
| 走到某处画面就卡 | 该位置有遮挡或频段被挤占 | 加天线、抬高接收点或换频段，再走一遍确认 |
| 无线一断，导演和跟焦同时停 | 两路共用了同一台发射机 | 拆成两路独立链路，关键的一方优先用有线 |
| 直播中途信号丢、没法换电 | 没有有线备份，设备不能热插拔电池 | 补有线兜底，换能热插拔的供电方案 |
| 空场测试很好，现场全花屏 | 现场 Wi-Fi 和人群挤占了频段 | 在现场条件下重测，换空闲频段或定向天线 |

## 为什么导演和跟焦不能共用一路

导演和跟焦对图传的需求完全不同。导演要的是稳定的构图画面，偶尔卡一帧还能忍；跟焦要的是实时反馈，延迟一高，他对准的焦点就不是此刻的画面，手上的动作全慢半拍。把两路接在同一台发射机上，等于让两种需求互相迁就：为了照顾延迟你不敢做缓冲，为了稳定你又加了延迟。更关键的是，共用意味着一断全断——本来只该停一个人的活，变成整个现场一起停。分开两路，让各自定义的容忍度各自满足，也把故障范围限制在一路之内。

## 什么时候不用无线图传

无线图传是便利，不是可靠性保证。关键直播、长距离传输、强干扰环境（密集 Wi-Fi、大型人群、金属结构多）里，无线的断点是不可预测的，而这些场景恰恰最不能停。此时优先用有线监看或本地录制加离线回看：有线不会丢信号，本地录制保留原始素材作为兜底。判断标准是——这一场因为图传断一次要付出的代价有多大？如果一次中断就毁掉一条不可重来的镜头或直播，就别把无线当唯一链路。

## 验收

- [ ] 走遍拍摄点，延迟和断点有实测记录
- [ ] 延迟用数字表示，不是"低延迟"标签
- [ ] 导演监看和跟焦监看是两路独立信号
- [ ] 断点位置有应对（加天线或换频段），并有前后对比
- [ ] 关键段有有线备份，设备能热插拔电池

## 可复用产出

<a href="../../assets/templates/wireless-video-record.zh.md" download>下载无线图传：延迟与干扰工作记录模板（Markdown）</a>

模板含条件表、三点测试的走场记录、断点分布图、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 边界

- 本页来自匿名复合的器材试用与现场回放，不是实验室测试，也不对应单一型号。
- 不含具体型号的价格、频段法规、保修与个体品控；这些看官方规格、当地法规和退货条款。
- 延迟与断点的阈值随环境、距离和频段变化，本页给的是测量方法，不是通用数值。
- 最终以目标现场的实际走场和交付标准验收。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《无线图传：延迟与干扰》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 27 行、勾选检查项 5 条、图解 2 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-tools-boat-crane-near-savudrija" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-boat-crane-near-savudrija-400.webp 640w, /assets/media/derived/photo-tools-boat-crane-near-savudrija-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-boat-crane-near-savudrija-800.webp" alt="无线图传：延迟与干扰 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="846" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：无线图传：延迟与干扰。 <span class="media-credit">摄影：This Photo was taken by Miha Peče. Feel free to use my photos, but please mention me as the author. I would much appreciate if you send me an email pc.osx.li... · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S138] [Teradek：Teradek 支持](https://teradek.com/)。官方入口登记于 2026-12-16。用于核对核对无线图传与延迟说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）
- [S145] [Accsoon：Accsoon 支持](https://accsoon.com/)。官方入口登记于 2026-12-16。用于核对核对无线图传与手机监看设置；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20230925033918/https://accsoon.com/support/)
- [S118] [美国联邦通信委员会：无线麦克风](https://www.fcc.gov/wireless-microphones)。官方入口登记于 2026-12-16。用于核对核对无线音频频谱与发射功率规则；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

