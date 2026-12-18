---
id: tools.calculator.bitrate-calculator
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.bitrate-calculator
translation_status: source
title: 码率体积计算器：先定平均码率，再排容量
summary: 10 分钟、十进制 4GB 反推平均视频码率约 53.3Mbps，不含音频与封装开销；再按平均、峰值、VBR 和副本容量分别核对，不把码率公式当成卡速测试。
slug: bitrate-calculator
aliases:
- bitrate-calculator
canonical_site: tools
canonical_path: /article/bitrate-calculator/
status: published
diagram: /images/diagrams/zh/bitrate-calculator.svg
diagram_alt: "先算平均，再查峰值与副本：53.3 Mbps 只回答十分钟内装四 GB 所需的纯视频平均码率；平均进入规划，峰值进入编码与传输，副本进入存储；三条出口不能互替。"
diagram_caption: "53.3 Mbps 只回答平均码率：平均值进容量规划，峰值进编码与传输，副本数进存储；三条出口不能互相替代。图中为 TVCN 原创教学示意，不是实拍或产品实测。"
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S107, S127, S128, S140]
related: [tools.guide.buy-storage, tools.calculator.storage-calculator, tools.delivery.delivery-specs]
source_kind: sourced
test_context: "2026-11-28 做公式、默认值与双语文案复核：10 分钟、十进制 4GB 复算为 53.333…Mbps。未录制或上传真实样片；5%–10%、双副本和 20GB 可用容量均为教学设定，不是平台规则、市场报价或实测。"
known_failures: "已知失败：计算器只按十进制 GB 和总秒数求平均码率，不识别音频、封装、代理、GiB、VBR 峰值、编码器缓冲、卡速、网络吞吐或平台动态限制；目标大小若包含全部轨道，直接得到的 53.3Mbps 会高估纯视频平均码率。"
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="bitrate-calculator-core">
  <img src="/images/diagrams/zh/bitrate-calculator.svg" width="1280" height="720" alt="先算平均，再查峰值与副本：53.3 Mbps 只回答十分钟内装四 GB 所需的纯视频平均码率；平均进入规划，峰值进入编码与传输，副本进入存储；三条出口不能互替。">
  <figcaption>53.3 Mbps 只回答平均码率：平均值进容量规划，峰值进编码与传输，副本数进存储；三条出口不能互相替代。图中为 TVCN 原创教学示意，不是实拍或产品实测。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-bitrate-calculator-deep-check">
  <img src="/images/diagrams/zh/tools-bitrate-calculator-check-zh.svg" width="1280" height="720" alt="码率体积计算器：先定平均码率，再排容量 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：锁定要计算的交付版本；在记录表写明 4GB 是“纯视频。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务是把“多长、多大”换算成可核对的平均码率，而不是寻找一个万能录制参数。默认教学例为 **10 分钟、十进制 4GB**：4×8000÷(10×60)=**53.333…Mbps，界面显示约 53.3Mbps**。这是纯视频数据量对应的平均值，**明确不含音频和封装开销**。

如果 4GB 是包含音频与封装的总文件上限，先确定它们的独立预算，或采用明确写出的规划余量；本页用 10% 作教学演示，得到 3.6GB 视频预算和约 48Mbps 视频平均值。平均码率决定长期数据量，VBR 峰值另用于编码器和链路检查，存储容量另按镜头、开销和副本数累计。三者不能用同一个数字互相代替。

<!-- CALCULATOR -->

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 最终时长 10 分钟 | 锁定剪辑的入点、出点与交付版本 | 用拍摄总时长代替成片时长 |
| 目标大小 4GB | 项目容量计划或明确的交付文件上限 | 未说明是否包含音频、字幕和封装 |
| 十进制 GB | 目标规格或容量表的单位定义 | 把 GiB 或 MB 直接填进 GB 字段 |
| 平均视频码率 | 编码设置、同模式样片或实际文件统计 | 用 VBR 峰值代替整段平均码率 |
| VBR 峰值与缓冲 | 编码器配置和一次实际编码日志 | 认为峰值乘时长就是文件大小 |
| 音频、封装、代理预算 | 轨道清单、封装规格或实测文件差值 | 一边单列开销，一边又对同一部分重复扣余量 |
| 镜头与副本数量 | 镜头表、数据管理计划、目的地清单 | 只按 A 机或一块硬盘估算 |
| 上传与播放限制 | 当前接收方的书面规格及链路测试 | 把平均码率当成网络瞬时吞吐 |

适合早期成片体积估算、编码目标比较和存储预算。它不测定持续写入、编码能力或网络速度；可变码率、额外轨道、特殊封装、多机位和平台转码需要实际文件或更完整的模型。

## 怎么做

1. 锁定要计算的交付版本，记录最终秒数；本页默认 600 秒，不把素材总时长混进来。
2. 在记录表写明 4GB 是“纯视频预算”还是“含全部内容的总上限”，并确认使用十进制 GB。
3. 运行计算器，输入 10 和 4，记录 53.3Mbps；同时保留未取整值 53.333…，避免多步累计误差。
4. 若 4GB 包含全部内容，先列出音频、封装、字幕或代理的独立预算；不能确定时，采用写明假设的规划余量，并只采用一种扣减路径。
5. 分别记录平均、峰值和控制方式。CBR 围绕目标平均；VBR 可以高于或低于目标，复杂镜头要用实际文件复核平均值。
6. 将导出目标、峰值上限、缓冲参数和音频轨道写入编码预设，再编码一段含暗场、运动、粒子和字幕的样片。
7. 读取实际文件大小、总码率和视频平均码率，与目标比较；容量不足时优先调整镜头结构、平均目标或分配更多媒体。
8. 按每块媒体的实际可用容量、副本数、音频与封装开销、规划余量和拷贝窗口排班，最后才批准格式化或上传。

先确认预算口径，再区分平均与峰值，是因为单位或轨道边界不清会让结果“看起来正确”。最后用实际文件和目的地容量复核，才能把估算变成可执行计划。

## 完整例子

条件：以下均为教学设定。交付版 600 秒，目标总文件上限 4GB（十进制），音频与封装按总量的 10% 做规划余量；保存两份副本，每份目标媒体可用容量 20GB。没有真实编码、上传或写入测试。

### 完整代入与核对表

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 时长换算：10×60 | 600 秒 |
| 2 | 目标位数：4GB×8000Mb/GB | 32,000Mb |
| 3 | 计算器直接反推：32,000÷600 | 53.333…Mbps，显示约 53.3Mbps；纯视频平均值，不含音频与封装 |
| 4 | 反算核对：53.333…×600÷8000 | 4.000GB；计算器默认值与公式一致 |
| 5 | 教学规划余量：4×10% | 0.4GB；视频预算 3.6GB，不是实测开销 |
| 6 | 总上限路径的视频平均码率：3.6×8000÷600 | 48Mbps；仅用于本教学总文件预算 |
| 7 | 双副本容量：4×1.10×2 | 8.8GB；两份各规划 4.4GB，含同一笔 10% 余量 |
| 8 | 与目的地比较：8.8 对 20GB 可用容量 | 11.2GB 未规划；仍需核对文件系统、其他文件和写入窗口 |

最终决定：如果 4GB 是纯视频预算，以约 53.3Mbps 平均值作为编码起点；如果 4GB 是总文件上限，本教学例以约 48Mbps 视频平均值加 0.4GB 内容与封装余量作为起点。VBR 峰值若另设为 90Mbps，只说明编码瞬时上限的教学设定，不能把 90Mbps 乘 600 秒当体积；实际峰值和平均值必须从编码日志与文件核对。若真实总文件超过 4GB，应降低视频平均目标、压缩音频或重新协商上限，而不是继续增加存储副本数来掩盖交付超限。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 4GB 指纯视频预算 | 直接采用约 53.3Mbps 平均值 | 按同模式样片微调 | 视频码率×时长÷8000 接近 4GB |
| 4GB 是总文件上限 | 先减音频与封装预算 | 采用写明的单一规划余量 | 视频、音频和封装合计不超 4GB |
| VBR 样片比目标大 | 降低平均目标或收紧峰值 | 缩短高复杂度段落 | 实际总码率与峰值日志均记录 |
| 平均合格但峰值超限 | 调整编码器峰值与缓冲 | 换兼容编码器或分段编码 | 日志无超限，样片解码正常 |
| 上传中断或平台拒收 | 核对总文件、格式和当前规格 | 降低平均码率后重编码 | 接收端完整下载并校验 |
| 单盘容量不足 | 减少本批文件或增加独立媒体 | 分批完成副本 | 每份目的地都有完整校验记录 |
| 网络能传但播放卡顿 | 检查实际吞吐与峰值码率 | 提供更低平均码率版本 | 目标网络下连续播放完整样片 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 默认结果写成 533Mbps | 把 Mb 与 MB 的 8 倍换算漏掉 | 回到 GB×8000÷秒数，核对单位 |
| 53.3Mbps 被说成含全部内容 | 忽略音频、封装和字幕边界 | 在记录表分开列预算，并重算视频平均值 |
| VBR 文件大小等于峰值乘时长 | 把瞬时峰值当全程平均 | 用文件总位数÷总时长求平均值，日志另看峰值 |
| 预留后仍超 4GB | 实际开销高于教学 10% 或平均码率偏移 | 读取真实轨道大小，降低视频目标后重编码 |
| 双副本算成 8.8GB 却放不下 | 忽略媒体已有文件和格式化可用量 | 以每块盘实际可用字节重排，不只看标称值 |
| 容量够却录制停止 | 持续写入、卡型、温度或分段限制 | 用目标设备长录测试，不能用容量公式证明卡速 |
| 上传成功但画面异常 | 编码预设、色彩标签或封装不匹配 | 核对交付规格、解码样片和接收端回放 |

### 别踩

不要用分辨率代替码率；不要把 GiB 当 GB；不要用峰值估算整段大小；不要重复扣除同一笔音频或封装开销；不要用“容量够”推断“卡速合格”。

## 验收清单

- [ ] 默认输入保持 10 分钟、4GB，计算器与公式均得到约 53.3Mbps。
- [ ] 页面和记录表明确该结果不含音频、封装或其他额外轨道。
- [ ] 4GB 的十进制单位及“纯视频预算”或“总上限”口径已写明。
- [ ] 平均、峰值、CBR 或 VBR 分别记录，没有用峰值乘时长当体积。
- [ ] 教学 10% 余量只采用一次，并与真实轨道预算分开核对。
- [ ] 总上限教学路径可复算为 3.6GB 视频预算和约 48Mbps。
- [ ] 副本容量按实际目的地、开销和拷贝窗口核对，不把标称容量当可用容量。
- [ ] 实际编码文件、接收端规格和设备测试结果另附证据；所有示例数值标明为教学设定。

## 可复用产出

<a href="../../assets/templates/bitrate-calculator-record.zh.md" download>下载码率、峰值与容量核对记录模板（Markdown）</a>

模板包含预算口径、默认公式复算、平均与峰值、内容余量、镜头容量、双副本目的地及实测差异。每个编码版本新增一行，变更预设后保留上一版记录。

## 边界

- 公式采用十进制 GB：1GB=8000Mb；Mbps=GB×8000÷秒数，不自动处理 GiB、文件系统或舍入。
- 计算器只反推平均码率，不包含音频、封装、字幕、代理和元数据；10% 是教学规划假设，不是统一实测开销。
- VBR 文件大小由整段实际位数决定，峰值用于编码器、缓冲和链路检查；本页未测试任何设备或平台。
- 最终以目标编码器实际文件、接收方书面规格、独立媒体校验和完整上传回放验收。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《码率体积计算器：先定平均码率，再排容量》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 38 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-tools-petrol-lamp-typewriter-office-light-soldier-desk-int" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-petrol-lamp-typewriter-office-light-soldier-desk-int-400.webp 640w, /assets/media/derived/photo-tools-petrol-lamp-typewriter-office-light-soldier-desk-int-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-petrol-lamp-typewriter-office-light-soldier-desk-int-800.webp" alt="码率体积计算器：先定平均码率，再排容量 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="970" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：码率体积计算器：先定平均码率，再排容量。 <span class="media-credit">摄影：FOTO:Fortepan — ID 71318: Adományozó/Donor: Lissák Tivadar. · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S107] [FFmpeg：FFmpeg 文档](https://ffmpeg.org/documentation.html)。官方入口登记于 2026-12-16。用于核对核对转码、封装与命令行参数；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S128] [LEE Filters：LEE Filters](https://www.leefilters.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜与照明色纸资料；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)
- [S140] [Tentacle Sync：Tentacle Sync 支持](https://tentaclesync.com/)。官方入口登记于 2026-12-16。用于核对核对时码同步与蓝牙设置说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20260211130518/https://tentaclesync.com/support)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

