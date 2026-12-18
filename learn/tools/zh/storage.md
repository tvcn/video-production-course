---
id: tools.workflow.storage
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.workflow.storage
translation_status: source
title: "素材管理：当天备份，命名可查"
summary: "拍摄当天建立三份保留副本，先校验并从备份恢复，再格式化素材卡；用日期、片名、场次、机位和卡号命名，附容量算法、决策表与记录模板。"
slug: storage
aliases: [storage, 素材管理, 备份]
canonical_site: tools
canonical_path: /article/storage/
status: published
difficulty: beginner
stage: workflow
format: workflow
tools: [media, output, budget]
authors: ["TVCN 工具组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/storage.svg
diagram_alt: "素材卡复制到工作盘、离线盘和异地副本后，先通过校验与恢复测试，才允许格式化素材卡"
diagram_caption: "看右侧放行条件：校验和恢复都通过才格式化素材卡；任一失败就保留原卡并重做副本。图中为 TVCN 原创流程示意，不是实拍。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [tools.calculator.storage-calculator, tools.producing.stripboard, shoot.camera.composition]
depth: deep
deep_minutes: 7
sources:
- S70
- S29
- S57

content_type: practical-guide
---
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="storage-core">
  <img src="/images/diagrams/zh/storage.svg" width="1280" height="720" alt="素材卡复制到工作盘、离线盘和异地副本后，先通过校验与恢复测试，才允许格式化素材卡">
  <figcaption>看右侧放行条件：校验和恢复都通过才格式化素材卡；任一失败就保留原卡并重做副本。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-backup-321-core">
  <img src="/images/diagrams/zh/deep-backup-321.svg" width="1280" height="720" alt="素材存储与 3-2-1 备份三份独立副本的对照示意图。">
  <figcaption>对照<a href="https://tools.tvcn.org/article/deep-backup-321/">3-2-1 备份</a>的三份独立副本：看工作盘、离线盘与异地副本是否都能恢复，再回本页核三份校验通过后才格式化素材卡；“复制完成”不是可恢复。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

素材管理的结果不是“复制完成”，而是拍摄当天有三份能独立打开的保留副本：工作盘、离线盘、异地盘或云副本。先用校验值或文件数量与总大小核对，再从备份盘恢复一个文件并播放，两个条件都通过后才格式化素材卡。

命名至少包含日期、片名、场次、机位和卡号；原始素材、代理、工程和输出分目录。找不到或打不开的素材，不能进入“已备份”状态。

### 3-2-1 备份

3-2-1 是底线：三份副本、两种介质、一份异地。素材卡在转移期间可以作为临时来源，但不能在格式化后仍被算作保留副本。RAID 和双向同步也不是独立备份，因为误删或加密可能同步到所有副本。

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 每天录制时长、机位数量、实际码率 | 拍摄通告、摄影机录制设置、测试片段 | 只按标称 4K 猜容量，忽略高帧率和机位数 |
| 三份副本的目的地与介质 | 存储计划；现场盘点工作盘、离线盘、异地目的地 | 三块盘放在同一个包，或只有 NAS 一个入口 |
| 项目命名与目录责任 | 项目 brief、制片与后期约定 | 沿用 IMG_0001、新建文件夹和最终版 |
| 校验与恢复方式 | 校验工具输出、备份盘实际播放、项目恢复记录 | 只看复制进度到 100% |
| 原卡格式化权限 | 摄影或数据管理员书面放行 | 任何人看到进度条结束就格式化 |

适合单机到中小型多机位拍摄，以及需要交接给后期的素材项目。本文不解决云端服务商合规、长期档案保存年限或剪辑软件性能问题；这些需要另行确认。

<!-- DEEP_DIVE_START -->
## 继续往下：给已经在拍的人

### 命名规则

采用日期_片名_场次_机位_卡号_条次的格式，例如 20261128_river_S02_B_C003_T02.mov。日期用拍摄日，不用拷贝日；片名使用项目约定的短码；场次、机位和卡号与场记表一致。目录可以分 footage、audio、graphics、project、proxy、export，文件名不再重复整条路径。

同一文件改名后，场记表、剪辑工程和代理都要引用新名；不要只改资源管理器里的显示名。版本号只用于真正产生新文件的导出，不用“最终版”表达状态。

### 项目归档

项目根目录放一份 manifest，记录项目名、拍摄日期、机位、码率、文件数量、总大小、校验值和三份副本位置。AI 生成素材另存模型或服务版本、提示词、种子、参考图和生成记录；没有这些信息时，只能说明文件存在，不能声称可以完整复现。

## 怎么做

### 当天备份的可执行版本

1. 收工前冻结写入：停止录制，确认最后一条素材已完整写入，记录卡号、文件数和总大小。
2. 建立三份保留副本：卡到工作盘、工作盘到离线盘、离线盘到异地盘或云。异地副本不要在拍摄现场长期保持连接。
3. 自动核对：逐文件比较校验值；工具不支持时，至少比较文件数量与总大小，并列出差异。
4. 抽样恢复：从离线盘随机恢复开头、中间、结尾各一个文件到空目录，确认能打开、时长合理、声音画面正常。
5. 写命名与目录：按统一规则整理副本，更新 manifest；原始文件不要为了好看而转码。
6. 最后放行：数据管理员在记录表签字后，才格式化素材卡。失败时保留原卡，重新复制，不从原卡直接删除“已备份”文件。

先复制、再校验、再恢复、最后格式化，是为了让原卡一直保留到备份被证明可用。先格式化再检查，会把一次复制错误变成不可恢复的素材损失。

### 容量算法

按十进制 GB 估算原始视频：

**单条文件 GB ≈ 码率 Mbps × 时长秒 ÷ 8 ÷ 1000**

多机位先逐机相加，再乘保留副本数，最后留规划余量：

**总需求 GB = Σ（各机位码率 × 各机位时长）÷ 8 ÷ 1000 × 副本数 ×（1 + 余量比例）**

音频、代理、图形、工程缓存和可变码率峰值另计。容量要分配到每个目的地，不能把三份总量误当成一块硬盘的容量。

## 完整例子

条件：假设两天拍摄，每天两机各录 480 分钟；A 机 200 Mbps，B 机 100 Mbps；三份保留副本；规划余量 20%。所有数值均为演示计算，不是某项目实测。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | A 机一天：200 × 480 × 60 ÷ 8 ÷ 1000 | 720 GB |
| 2 | B 机一天：100 × 480 × 60 ÷ 8 ÷ 1000 | 360 GB |
| 3 | 两天原始素材：(720 + 360) × 2 | 2,160 GB |
| 4 | 三份保留副本：2,160 × 3 | 6,480 GB |
| 5 | 加 20% 规划余量：6,480 × 1.20 | 7,776 GB，约 7.78 TB |
| 6 | 每个目的地预留：2,160 × 1.20 | 2,592 GB |

决定：每个目的地使用标称 4 TB 的介质作为演示配置，工作、离线、异地各一份；实际购买前仍要核对可用容量、持续写入和文件系统。若增加一台 400 Mbps 机位并录制同样时长，原始量增加 1,440 GB/天，必须重新计算，不能沿用原表。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 校验值全部一致，恢复播放通过 | 签字后格式化原卡 | 无 | 记录表有校验和恢复证据 |
| 文件数一致但有文件打不开 | 保留原卡，重新复制并换端口或线材 | 从另一份副本恢复比对 | 失败文件能完整播放，时长与场记一致 |
| 异地网络中断 | 先完成工作盘和离线盘，原卡延期格式化 | 次日补做异地副本 | 网络恢复后重新校验并记录完成时间 |
| 工作盘满，离线盘仍有空间 | 暂停写入，先迁出已完成项目 | 启用已确认的备用盘 | 两个目录的文件数与总大小一致 |
| NAS 显示同步完成 | 仍制作离线副本 | 增加版本化或只读快照 | 断开 NAS 后，离线文件仍能打开 |
| 摄影师要求立即格式化 | 由数据管理员按放行条件决定 | 先交付一块已校验的备用卡 | 原卡保留，或记录表已全部通过 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 复制完成，恢复后文件为零字节 | 写入过程中断或目标盘故障，进度条不代表内容完整 | 保留原卡，换目标盘重新复制并比较校验值 |
| 文件都在，剪辑软件却大量离线 | 改名或移动破坏了工程相对路径 | 用原始目录结构重新链接，再更新 manifest |
| 三份副本同时消失 | 副本处于同一账号、同一建筑或可被同步删除 | 增加离线或异地独立副本，关闭共享删除链 |
| 硬盘容量在拍摄中途耗尽 | 漏算机位、码率变化、代理和余量 | 按实际码率重算，迁移已完成项目后再开拍 |
| 同一镜头出现多个“最终版” | 文件名记录版本，没有记录交付状态 | 用递增版本号，交付状态写入 manifest |
| 随机文件能播，项目仍无法重建 | 只备份了素材，没有工程、插件和字体清单 | 收集工程与依赖，在空目录做一次项目恢复 |

## 验收清单

- [ ] 工作盘、离线盘、异地目的地各有一份保留副本，介质或故障域不完全相同。
- [ ] 每个目的地都核对过文件数量、总大小和校验值，差异已归零。
- [ ] 从备份盘恢复至少三个文件，开头、中间、结尾均可完整播放。
- [ ] 原卡格式化前有负责人、日期和放行记录。
- [ ] 随机抽一条素材，能在一分钟内按命名规则找到。
- [ ] 容量计算包含所有机位、三份副本和 20% 规划余量。
- [ ] 原始素材、代理、工程、输出与 AI 生成记录分别归档。

## 可复用产出

<a href="../../assets/templates/storage-record.zh.md" download>下载素材备份与恢复记录模板（Markdown）</a>

模板包含副本位置、容量计算、校验抽样、恢复测试、格式化放行和异常记录。每个拍摄日复制一份，不要把多天的失败覆盖成最后一次成功。

## 边界

- 容量公式按十进制 GB 和平均码率估算；可变码率、音频、代理、文件系统和格式化开销会改变实际占用。
- 20% 是本页的规划建议，不是设备实测安全线；持续写入、温度、电源与磁盘健康仍要单独确认。
- 校验值一致不等于内容具有艺术或法律价值；来源、授权和 AI 披露需要另外核查。
- 云端副本可能受账号、区域、版本保留和网络条件限制；不能仅凭“已上传”判定完成。
- 本文没有对任何硬盘、卡片或云服务做性能实测，示例金额与容量均为演示计算。
- 最终以目标剪辑系统能重新链接、目标播放器能完整播放、交付标准要求的文件能归档为验收依据。

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-tools-photojournalist-sony-video-camera-rnc-2008-290359621" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-photojournalist-sony-video-camera-rnc-2008-290359621-400.webp 640w, /assets/media/derived/photo-tools-photojournalist-sony-video-camera-rnc-2008-290359621-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-photojournalist-sony-video-camera-rnc-2008-290359621-800.webp" alt="素材管理：当天备份，命名可查 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：素材管理：当天备份，命名可查。 <span class="media-credit">摄影：Tony Webster · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-groundwater-monitoring-borehole-in-a-field-geogr" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-groundwater-monitoring-borehole-in-a-field-geogr-400.webp 640w, /assets/media/derived/photo-tools-groundwater-monitoring-borehole-in-a-field-geogr-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-groundwater-monitoring-borehole-in-a-field-geogr-800.webp" alt="素材管理：当天备份，命名可查 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="964" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：素材管理：当天备份，命名可查。 <span class="media-credit">摄影：TCExplorer · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [档案伦理：修复、删改与署名](https://context.tvcn.org/article/deep-archive-ethics/)，下游读 [DIT 交接五步：拷卡—校验—备份—代理—报告](https://post.tvcn.org/article/dit-data-handoff/)，横向读 [3-2-1 备份：从卡到异地](https://tools.tvcn.org/article/deep-backup-321/)。

## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 来源库访问日期 2026-11-26。用于核对“容量算法”和“校验与恢复”中封装、编解码及帧校验术语；不构成备份规范，也不证明本页任何硬盘或复制速度。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 来源库访问日期 2026-11-26。用于核对“项目归档”中输出文件的编码与播放术语；不负责命名规则、备份份数或现场放行决策。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic：URSA Mini Pro 12K 规格](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — 来源库访问日期 2026-11-26。用于说明码率与录制模式必须从具体设备规格取得；本页示例不声称来自该机实测。 · [存档快照](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)

<!-- SOURCES_END -->

