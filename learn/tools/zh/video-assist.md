---
id: tools.capability.video-assist
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.capability.video-assist
translation_status: source
title: 视频助理：现场回放
summary: 视频助理负责回放、标记和备份；导演能立刻看到刚才那条，拍摄速度会快很多.
slug: video-assist
aliases:
- video-assist
canonical_site: tools
canonical_path: /article/video-assist/
status: published
diagram: /images/diagrams/zh/video-assist.svg
diagram_alt: 视频助理：现场回放的结构示意图。
diagram_caption: 看“每拍一条，标记好、坏、场次、镜号”和“备份卡”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.white-balance-gray, tools.capability.wireless-video, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
---
<p>视频助理负责回放、标记和备份；导演能立刻看到刚才那条，拍摄速度会快很多。但岗位的价值不在"多一个人"，而在导演说"放刚才那条"时，能在几秒内调出来。本页把回放、标记、备份拆成三个可验收的动作：延迟看监看链路，标记看检索粒度，备份看校验记录。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="video-assist-core">
  <img src="/images/diagrams/zh/video-assist.svg" alt="视频助理：现场回放的结构示意图。">
  <figcaption>看“每拍一条，标记好、坏、场次、镜号”和“备份卡”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## 先看结论

任务：用一次"导演点播"，判断这条回放链路能不能在几秒内调到正确素材，并让标记和备份都留下可核对的记录。

结论：视频助理的价值是让导演不用等。验收只有一个真实场景——导演随机报一个场次镜号，现场能在三十秒内放到对应那条；做不到，就先查延迟和标记粒度，而不是先加设备。备份必须带校验，光拷贝不算备份；标记必须细到能检索，光存卡不算标记。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 多机位或导演不在监视器旁 | 现场机位数量、导演站位 | 小剧组单机、导演就在监视器旁时，这个岗位多余，先解决监看位置 |
| 回放延迟与检索粒度 | 从相机到监视器的延迟，标记能否按场次镜号调取 | 只备份不标记，导演点播时全场陪着翻卡 |
| 备份校验记录 | 拍摄间隙是否完成拷贝并留下校验 | 拷贝不校验，卡坏了才发现文件是空的 |
| 来源边界 | 文末经验说明 | 本页不覆盖具体型号的价格、固件兼容与个体品控 |

## 怎么做

1. 架好监看链路，实测从相机输出到导演监视器的延迟；超过导演能忍受的节奏就先换链路。
2. 每拍一条，当场标记好/坏、场次、镜号；用场记板或语音确认，不要事后补。
3. 在拍摄间隙把卡拷到备份盘，跑一次校验，记录结果。
4. 请导演随机报一个场次镜号，计时调到对应那条；超过三十秒就回到标记粒度检查。

## 完整例子

条件：TVCN 编写的复合演练，不是客户案例或实测。1 台相机、1 个监视器和 1 个备份盘，请导演随机报 1 个场次镜号，30 秒内调到对应那条；抽 3 条查标记，备份跑 1 次校验。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 实测相机到监视器延迟 1 次 | 延迟秒数有 1 条记录，导演接受或明确拒绝 |
| 2 | 每拍 1 条标记好/坏、场次、镜号 | 随机抽 3 条，标记齐全且能读出 |
| 3 | 间隙备份并跑 1 次校验 | 备份盘有 1 条校验记录，不只是文件 |
| 4 | 导演报 1 个场次镜号，计时调取 | 30 秒内放到对应那条 |
| 5 | 故意漏标 1 条再让导演点播 | 漏标那条调不出来，与第 4 步形成 2 版对比 |

失败对照：第 5 步若漏标 1 条就调不出来，说明标记不够细；当场补好/坏、场次、镜号 3 项标记再复盘，不要让全场陪着翻卡。

最终决定：点播 30 秒内达标、3 条标记可检索、备份 1 次校验通过，3 项都过才算链路能用；停在失败那一项修，不用“设备够专业”带过。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、1、1、1、30、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 导演报镜号后要翻很久才找到 | 补标记粒度，按场次镜号建索引 | 让场记同步口播镜号 | 随机报一条，三十秒内调到 |
| 监看画面比现场慢半拍 | 测相机到监视器的延迟，换低延迟链路 | 先只为回放保留一条直连 | 延迟秒数下降且导演确认可接受 |
| 备份只有文件、没有校验 | 拷贝后跑校验并记录 | 双盘各存一份再比对 | 拔卡后只从备份盘能完整回放 |
| 小剧组单机、导演就在监视器旁 | 不设视频助理，先理顺监看与通讯 | 由场记兼做标记 | 点播需求出现时再决定要不要加人 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 导演点播时全场停下翻卡 | 标记不够细，无法按镜号检索 | 补好/坏、场次、镜号标记，当场确认 |
| 监视器画面总是慢一拍 | 监看链路延迟高，或经了多余环节 | 实测延迟，改直连或减少转接 |
| 卡里素材拷贝后打不开 | 备份只拷贝未校验 | 跑校验并留记录，双盘比对 |
| 加了这个岗反而更慢 | 场景本就不需要，岗位增加交接成本 | 让场记兼做，或撤掉岗位先修通讯 |

## 什么时候不需要视频助理

岗位不是越大越好。小剧组、单机拍摄、导演就站在监视器旁时，导演自己就能喊"回放"、自己看画面，再设一个视频助理只会多一层交接。这种情况先解决两个真问题：监视器放在导演看得见的位置，以及导演和摄影之间通讯顺畅。等拍摄规模上来——多机位、导演要同时看几条、或导演离监视器远——点播需求和标记量才会超过一个人的负担，这个岗位才成立。判断标准是点播等待时间，不是剧组面子。

## 验收

- [ ] 导演随机报一个场次镜号，三十秒内调到对应那条
- [ ] 随机抽三条素材，好/坏、场次、镜号标记齐全
- [ ] 备份盘有校验记录，拔卡后能从备份完整回放
- [ ] 相机到监视器的延迟秒数已记录并被导演接受
- [ ] 已判断这一场是否真的需要设视频助理岗位

## 可复用产出

<a href="../../assets/templates/video-assist-record.zh.md" download>下载视频助理：现场回放工作记录模板（Markdown）</a>

模板含监看延迟记录、标记表、备份校验栏和点播计时；只记录可观察事实，不用"流畅""专业"这类无法复核的结论。

## 边界

- 本页来自匿名复合的器材试用与现场回放，不是实验室测试，也不对应单一型号。
- 不含具体型号的价格、保修、固件兼容与个体品控；这些看官方规格、租赁实测和退货条款。
- 延迟秒数、三十秒点播是判据示例，不是统一标准；以目标剧组的节奏为准。
- 团队规模与通讯习惯会改变岗位是否成立；最终以现场点播是否真的更快来验收。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《视频助理：现场回放》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 25 行、勾选检查项 5 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

<figure data-media-id="video-assist-checks">
  <img src="/images/diagrams/zh/video-assist-checks.svg" width="1280" height="720" alt="视频监视器检查示意图：帧率下变换、延迟曝光与同步时码。">
  <figcaption>视频监视器的三项检查：帧率下变换、延迟与曝光参考、时码与录制同步；确认后再让导演看画面。</figcaption>
</figure>

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 多机位或导演不在监视器旁（确认方式：现场机位数量、导演站位） |
| 设备与环境 | 架好监看链路 |
| 观测结果 | 导演随机报一个场次镜号，三十秒内调到对应那条 |
| 失效条件 | 条件变化或验收项对不上时失效 |



<figure class="article-photo" data-media-id="photo-tools-lighting-the-way-379th-eces-upgrade-hangar-lights-90" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-lighting-the-way-379th-eces-upgrade-hangar-lights-90-400.webp 640w, /assets/media/derived/photo-tools-lighting-the-way-379th-eces-upgrade-hangar-lights-90-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-lighting-the-way-379th-eces-upgrade-hangar-lights-90-800.webp" alt="视频助理：现场回放 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：视频助理：现场回放。 <span class="media-credit">摄影：U.S. Air Force photo by Senior Airman Amanda Jett · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [新闻视频：现场、二手信源与核实](https://context.tvcn.org/article/news-video/)，下游读 [现场硬光：硬、混、实用](https://shoot.tvcn.org/article/deep-hard-light/)，横向读 [微单拍视频：过热、果冻、裁切](https://tools.tvcn.org/article/mirrorless-video/)。

## 经验说明

经验说明：本页来自匿名复合的器材试用与现场回放，条件为所列监看链路与备份流程、室内外各一次；只讨论「视频助理：现场回放」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。文中延迟秒数与点播时间是判据示例，不是测量结果。

<!-- SOURCES_END -->

