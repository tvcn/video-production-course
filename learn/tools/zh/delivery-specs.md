---
id: tools.delivery.delivery-specs
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.delivery.delivery-specs
translation_status: source
title: "交付规格：把平台要求变成可验收的文件"
summary: "先按每个去处确认规格，再锁定一条母版、派生所需版本。导出后核对实际文件、完整播放和接收回执；缺一项必要规格就暂停交付。"
slug: delivery-specs
aliases: [delivery, 交付, 导出, 输出规格]
canonical_site: tools
canonical_path: /article/delivery-specs/
status: published
difficulty: beginner
stage: deliver
format: workflow
tools: [edit, output]
authors: ["TVCN 工具组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/delivery-specs.svg
diagram_alt: "去处要求进入规格表，规格表控制母版和派生版本，实际文件经过播放与回执验收；必要字段缺失时停止导出。"
diagram_caption: "先看每个去处是否有确认来源，再看母版与派生版本是否共用同一规格表，最后看实际文件和接收回执；任一必要字段缺失就回到规格确认，不用记忆补空。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [tools.calculator.dof-calculator, tools.tutorial.dual-system-sync, shoot.camera.composition]
depth: deep
deep_minutes: 7
sources:
- S29
- S28
test_context: "本文是交付流程与教学算例，没有真实客户文件、平台上传结果或设备实测；例子中的码率、容量和文件名均为演示设定。"
known_failures: "平台要求会变化；编码器、素材、色彩流程、播放设备和接收方环境都可能改变结果。规格表不能替代实际文件检查。"
content_type: practical-guide
---
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="delivery-specs-core">
  <img src="/images/diagrams/zh/delivery-specs.svg" width="1280" height="720" alt="去处要求进入规格表，规格表控制母版和派生版本，实际文件经过播放与回执验收；必要字段缺失时停止导出。">
  <figcaption>先看每个去处是否有确认来源，再看母版与派生版本是否共用同一规格表，最后看实际文件和接收回执；任一必要字段缺失就回到规格确认，不用记忆补空。图中为 TVCN 原创示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-master-delivery-core">
  <img src="/images/diagrams/zh/deep-master-delivery.svg" width="1280" height="720" alt="交付规格与母版、QC、平台链条的对照示意图。">
  <figcaption>对照<a href="https://post.tvcn.org/article/deep-master-delivery/">母版交付</a>的母版—QC—平台链：看去处、规格、派生文件与回执是否逐项对应，再回本页核规格表缺项时是否停止发送；文件能传不代表规格已验收。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 任务与结论

任务不是把时间线导出成文件，而是让指定接收方在指定设备上得到符合约定的版本。先为平台、客户、活动或归档分别确认规格，再锁定一条不再改动的母版；平台版、竖版和字幕文件都从母版派生。必要规格缺失时暂停导出，文件生成后必须核对实际参数、完整播放并取得接收回执。

“导出成功”只说明编码进程结束，不说明分辨率、帧率、声音、字幕、色彩或文件配对正确。最终验收对象是接收方打开的实际文件，不是预览窗口。

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 每个交付去处与主文件 | 项目 brief、平台上传页、活动技术清单、客户书面确认 | 用一份文件同时满足所有去处 |
| 画幅、分辨率、帧率 | 拍摄规格、平台当前要求、后期工程设置 | 把 1080p 放大成 4K，或把 25 与 29.97 混在同一成片 |
| 编码、封装、码率或质量档 | 平台说明、接收方播放设备、编码器预设 | 只看文件扩展名，或直接选最低码率 |
| 色彩与 HDR 流程 | 调色工程、监看链路、交付规范 | 给未做 HDR 转换的 SDR 文件贴 HDR 标签 |
| 采样率、声道、响度与峰值 | 混音工程、平台目标、活动技术负责人 | 把“有声音”当作声音合格 |
| 字幕形式、语言与安全区 | 字幕表、平台说明、客户确认 | 同时交硬字幕和外挂字幕，或让 UI 遮住文字 |
| 文件名、目录与回执人 | 双方约定的交付清单 | 用“最终版2”命名，或文件发出后不确认接收 |

适合剪辑、后期、制片和内容团队。前置知识是能区分画幅、分辨率、帧率、码率、色彩空间和声道布局。本文给的是建立规格与验收记录的方法，不替代影院 DCP、广播或特定平台的现行技术规范。

## 怎么做

1. 按去处建行：写下平台、客户、活动、归档各自需要什么，指定每个去处的负责人和确认日期。客户说“随便”时，写下你的默认值并要求书面确认。
2. 填必要字段：每个去处至少写画幅、像素分辨率、帧率、编码、封装、码率或质量档、色彩、音频、字幕、片长和文件名规则。未知项标为待确认，不填猜测值。
3. 锁定母版：从已完成调色和混音的工程导出一条高质量母版，记录工程版本、色彩流程和音频布局。母版通过前不批量派生版本。
4. 派生去处版本：每个去处使用独立预设和输出目录，保留母版不变。竖版重排、字幕语言、封面和平台裁剪都各自成版本。
5. 核对实际文件：用文件信息工具或后期软件重新打开导出文件，逐项对照规格表；再检查开头、结尾、转场和字幕密集段。
6. 完整播放并抽听：在目标观看设备上从头到尾播放，重点检查黑帧、冻帧、爆音、削顶、口型同步和字幕越界。预览正常不能替代文件播放。
7. 配对交付包：清单写明主文件、字幕、封面和说明，文件名共用项目、版本、日期与规格前缀。只放本次需要的内容，旧版移到单独目录。
8. 取得回执：让指定接收方确认文件能打开、声音和字幕存在、主文件正确。记录未解决项和负责人；没有回执就保留交付未完成状态。

先确认去处，再定义母版，最后生成派生版本，能避免一个规格变化触发全部重导。每次规格变化都新建记录，不覆盖已经发出的版本。

## 完整例子

条件：以下为教学设定。一条 90 秒产品短片已完成 Rec.709 SDR 调色和立体声混音，需交客户审片版与网站版；两者均为 1920×1080、25 fps，客户审片版另附一份外挂中文字幕。示例 H.264 平均视频码率假设为 20 Mbps，不代表任何平台的推荐值，也没有进行真实上传。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 为两个去处各建一行，记录必需字段、负责人和确认状态 | 客户审片版与网站版分开；待确认项不进入导出 |
| 2 | 以 90 秒和假设平均 20 Mbps 估算视频负载 | 20 Mbps ÷ 8 × 90 = 225 MB；这是理想化均值，不是实测文件大小 |
| 3 | 给传输和中间文件留 20% 规划余量 | 225 MB × 1.2 = 270 MB；另需给母版、字幕和接收副本留空间 |
| 4 | 锁定 1080p25 母版，记录 Rec.709 SDR、48 kHz 双声道和工程版本 | 母版命名 harbor_master_v03_20261128_1080p25.mov；具体编码由项目规范决定 |
| 5 | 从母版派生 H.264 MP4 网站版和带外挂字幕的审片包 | 主文件、字幕和说明共用 harbor_v03_20261128_1080p25 前缀 |
| 6 | 重新打开两个实际文件，核对参数，并完整播放 90 秒 | 记录画面、声音、字幕和文件名的实际结果；未执行检查就标待验收 |
| 7 | 网站版经上传页处理后再播放，客户版取得打开与字幕回执 | 两处回执齐全后关闭交付；任一失败回到对应版本修复 |

最终决定是保留一条母版，并按两个去处分别交付。若网站把帧率改为 29.97，应重新确认转换方式并检查运动与口型，不能只改文件名；若客户要求硬字幕，则另出烧录版本并重新检查安全区；若需要 HDR，必须重开调色、监看和接收链路，而不是修改色彩标签。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 90、709、1920、1080、25、264 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 平台没有给完整规格 | 记录当前上传页与确认日期，请负责人补必要字段 | 用双方书面确认的保守默认值 | 检查规格表来源和确认状态 |
| 客户要“高清” | 给出具体分辨率、帧率、编码和色彩选项 | 先交带水印的低分辨率审片版 | 客户回复确认具体选项 |
| 需要横版和竖版 | 从同一母版分别重排与派生 | 先交横版，竖版另约时间 | 竖版在手机上完整播放并检查字幕 |
| 目标设备较老 | 优先兼容编码、声道和封装 | 同时附一份兼容版本 | 在目标设备实际打开并播放 |
| 字幕语言增加 | 新增字幕文件和清单行，必要时新版本号 | 先交已确认语言，其余另约 | 检查编码、时间轴、标点和主文件配对 |
| 文件生成后规格不符 | 停止发送，修正预设后重导 | 从母版重新派生，不覆盖已发版 | 重新读取实际文件参数并复播改动段 |
| 接收方打不开或没有声音 | 保留原文件，核对封装、编码和声道 | 另导兼容版并附差异说明 | 取得新文件打开与声音回执 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 平台播放正常，下载文件却被裁切 | 只核对了预览，没有核对导出画幅或平台二次处理 | 读取下载文件参数，按目标画幅重新派生并检查平台版本 |
| 片头动作周期性抖动 | 时间线、导出或平台版本帧率不一致 | 统一工程与输出帧率；必须转换时逐段检查运动和口型 |
| 文件很大但运动画面仍糊 | 平均码率不足，或平台进行了二次压缩 | 按内容和接收规范重设码率或质量档，用实际文件比较暗部与运动 |
| 监看正常，接收方颜色发灰 | 色彩空间、范围或播放链路解释不一致 | 核对工程标签、导出标签、接收端解释和参考显示器 |
| 对白忽大忽小或峰值失真 | 混音未按目标响度验收，或导出增益被改变 | 回到混音工程修正动态与增益，重新导出并测实际文件 |
| 字幕在手机界面下被挡住 | 使用桌面预览确定安全区，未检查目标 UI | 按目标界面重新排版，出硬字幕版并在手机上复验 |
| 文件名像最终版，但无人知道主文件 | 版本号和交付清单没有统一 | 用项目、递增版本、日期、规格命名，并在说明中指定主文件 |
| 上传完成却反复返工 | 没有核对平台处理后的版本，也没有收集回执 | 播放平台实际版本，记录问题时间码、设备与接收人，再修复 |

## 验收

- [ ] 每个去处都有规格来源、负责人和确认日期，必要字段没有猜测值。
- [ ] 母版唯一且已锁定，所有去处版本都从母版派生。
- [ ] 实际文件的画幅、分辨率、帧率、编码、封装、色彩、音频和字幕逐项通过。
- [ ] 片长、文件名、目录和交付清单彼此一致。
- [ ] 已在目标观看设备上完整播放，黑帧、冻帧、同步、削顶和字幕越界均已检查。
- [ ] 平台处理后的版本也已播放，不只检查本机导出文件。
- [ ] 交付说明写明主文件、附件、已知限制和修改方式。
- [ ] 指定接收方已确认能打开、有声音、字幕正确并找到主文件。
- [ ] 旧版与工程文件没有混入本次交付目录。

## 可复用产出

下载并复制 [交付规格与回执记录模板](../../assets/templates/delivery-specs-record.zh.md)。每个去处一行，每个导出版本一份文件记录；修复后新增复测结果，不覆盖旧记录。

| 去处 | 主文件 | 必要规格 | 实际文件核对 | 完整播放 | 回执 |
|---|---|---|---|---|---|
| 教学示例：客户审片 | harbor_v03_20261128_1080p25_review.mp4 | 1080p25、Rec.709 SDR、双声道、外挂字幕 | 待实际执行 | 待实际执行 | 待接收方确认 |
|  |  |  |  |  |  |

## 边界

- 本文没有真实客户文件、平台上传结果、播放设备测试或客户回执。算例只演示记录和计算，不是实测报告。
- 20 Mbps 和 20% 余量是教学假设；真实码率受画面、编码器、模式和平台处理影响，容量应由实际文件确认。
- Rec.709 SDR、48 kHz 和双声道是示例条件，不是所有项目的通用要求；影院、广播、HDR 和活动系统需另按技术规范验收。
- 文件名、字幕安全区和响度目标随接收方与地区变化。最终以当前交付规范、实际文件和目标观看链路为准。
- 本页不承诺平台过审，也不代替版权、隐私、音乐、字体或演员授权核查。

## 继续往下：给已经在拍的人

下一次拍摄前，把本项目的目标去处和必要规格写进拍摄brief。若后期才知道需要竖版、HDR 或特定声道，构图、监看、录音和灯光都可能返工；先确认交付条件，比杀青后补救便宜。

> 意图分工：本页负责“多去处交付规格、实际文件验收和回执”；需要排查具体压缩问题时，再进入相应的编码与故障修复文章。

<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-tools-sports-broadcasting-camp-aug-2018-482a7109-293874256" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7109-293874256-400.webp 640w, /assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7109-293874256-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7109-293874256-800.webp" alt="交付规格：把平台要求变成可验收的文件 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：交付规格：把平台要求变成可验收的文件。 <span class="media-credit">摄影：Moody College of Communication from Austin, USA · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-canon-zoom-lens-ef-70-200-f2-8l-is-ii-usm-01" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-canon-zoom-lens-ef-70-200-f2-8l-is-ii-usm-01-400.webp 640w, /assets/media/derived/photo-tools-canon-zoom-lens-ef-70-200-f2-8l-is-ii-usm-01-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-canon-zoom-lens-ef-70-200-f2-8l-is-ii-usm-01-800.webp" alt="交付规格：把平台要求变成可验收的文件 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：交付规格：把平台要求变成可验收的文件。 <span class="media-credit">摄影：CEphoto, Uwe Aranas · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [流媒体：分发如何改写交付](https://context.tvcn.org/article/streaming/)，下游读 [母版交付：Master、QC、平台](https://post.tvcn.org/article/deep-master-delivery/)，横向读 [发布前 12 项检查：别在最后一小时翻车](https://tools.tvcn.org/article/publish-checklist/)。

## 参考与延伸阅读 / 经验说明

- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 既有来源记录为 2026-11-26 访问，本次改写未重新访问。用于核对上传编码、容器和音视频字段；不是所有平台的统一标准，具体限制以当前页面和项目规范为准。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S28] [Netflix：合作伙伴帮助](https://partnerhelp.netflixstudios.com/) — 既有来源记录为 2026-11-26 访问，本次改写未重新访问。用于核对专业交付中的分项规范和资产说明；不把其合作方要求当作普通网站或客户交付规则。 · 无公开快照（2026-12-16 查询）

经验说明：本页把规格确认、母版、派生、实际文件检查和回执写成可复用流程。没有声称完成真实平台上传、设备测试或客户验收；示例字段必须由使用者按当前项目替换。

<!-- SOURCES_END -->

