---
id: tools.deep.deep-live-stream-chain
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.deep.deep-live-stream-chain
translation_status: source
title: 直播链：无线、监看、时码
summary: 直播不是把相机接上电脑；无线、监看、时码和备份任何一环断了，现场就停。
slug: deep-live-stream-chain
aliases:
- deep-live-stream-chain
canonical_site: tools
canonical_path: /article/deep-live-stream-chain/
status: published
diagram: /images/diagrams/zh/deep-live-stream-chain.svg
diagram_alt: '直播链：无线、监看、时码 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「无线图传：延迟与干扰」向右看：先用「走遍拍摄点，延迟和断点有记录」定输入，再用「导演监看和跟焦监看是两路独立信号」做动作，最后用「断点位置有应对，比如加天线或换频段」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [tools.deep.deep-location-sound-chain, tools.deep.deep-one-light-kit, shoot.camera.axis-line]
sources:
- S23
- S29
source_kind: sourced
---
<p>直播不是把相机接上电脑；无线、监看、时码和备份任何一环断了，现场就停。 本页把「无线图传：延迟与干扰」「视频助理：现场回放」「时间码：多机同步」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="deep-live-stream-chain-core">
  <img src="/images/diagrams/zh/deep-live-stream-chain.svg" width="1280" height="720" alt="直播链：无线、监看、时码 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「无线图传：延迟与干扰」向右看：先用「走遍拍摄点，延迟和断点有记录」定输入，再用「导演监看和跟焦监看是两路独立信号」做动作，最后用「断点位置有应对，比如加天线或换频段」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-lighting-safety-core">
  <img src="/images/diagrams/zh/deep-lighting-safety.svg" width="1280" height="720" alt="直播链：无线、监看、时码与灯光安全：电、热、坠与承重的对照示意图。">
  <figcaption>对照<a href="https://tools.tvcn.org/article/deep-lighting-safety/">灯光安全：电、热、坠与承重</a>：看“灯光安全四算 结构图：看各步之间的顺序与判断点 电：总功率与分路 热：灯罩/线缆温度 坠：灯架配重与沙袋 承重：横臂/挂点/人”，再回本页核“直播不是把相机接上电脑”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论


任务：把图传、监看和时码接成一条现场能用的直播链，交出一份别人能照着搭起来的记录。

结论：输入以「走遍拍摄点，延迟和断点有记录」锁定；动作以「导演监看和跟焦监看是两路独立信号」检查；交接以「断点位置有应对，比如加天线或换频段」判定。三项中任何一项不成立，就回到对应单页修那个点，不要拿整条链掩盖它。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 「无线图传：延迟与干扰」的输入 | 对应单页、素材清单与现场记录 | 别让导演和跟焦共用一路图传；一断，两个人都停 |
| 「视频助理：现场回放」的中间结果 | 对应单页、样片或工程文件 | 别只备份不标记；导演要回放时，全场陪你翻卡 |
| 「时间码：多机同步」的交接判据 | 对应单页与第三次复核 | 别只对一次时间码就拍一整天；漂移会在下午出现 |
| 记录与回放 | 同一份记录表、同一组条件 | 只记结论不记条件，下一个人无法复做 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改两处，结果无法归因 |

本页适合已经掌握三个单页、需要在限定时间内把它们接成可交付结果的创作者。它不替代系统训练，也不把某一种工具流程当成唯一答案。

## 怎么做


1. 走遍拍摄点，每点试一段时间，把延迟秒数和断点位置写进记录。
2. 把导演监看和跟焦监看拆成两路独立信号；断一路时另一路仍能看。
3. 在记录下的断点位置逐处加天线或换频段，每处只改一个变量，再走一遍拍摄点。
4. 拍摄间隙给每条素材标好坏、场次、镜号，备份与标记同步做。
5. 中午和下午各复核一次各机时间码；下午各机素材时间码仍对得上才收工。
6. 把图传、监看、时码与备份设置存档，让下一个人按记录搭出同样链路。

## 完整例子


条件：TVCN 编写的演练，不是客户案例或实测。对象是同一场拍摄的多个机位与拍摄点；导演点 1 条素材要在 30 秒内放到，时间码在中午和下午各复核 1 次。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 走遍拍摄点，每点记录延迟秒数与断点位置 | 每个点都有一行记录；断点写的是位置，不是「有时候会断」 |
| 2 | 导演监看与跟焦监看各走1 路信号，断其中1 路 | 另1 路仍能看；2 路共用接收端就算不通过 |
| 3 | 在断点位置加天线或换频段，每处只改一个变量，再走一遍 | 原先的断点不再出现，能说是哪一项改动起作用 |
| 4 | 拍摄间隙给素材标好坏、场次、镜号，同时备份 | 导演点 1 条，能在 30 秒内调到并回放 |
| 5 | 中午和下午各复核 1 次各机时间码 | 下午各机素材的时间码仍对得上 |
| 6 | 存档图传、监看、时码与备份设置，请下一个人复现 | 对方按记录独立搭出同样链路并调到同一条素材 |

失败对照：第 5 步若下午发现一台机时间码偏了，回到「各机素材时间码在下午仍对得上」。只给这台机加一台时码发生器持续跟时，再复核一次；不要重新对一次时码就继续拍到收工，因为漂移会在下午再次出现。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、30、1、1、2、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 导演和跟焦共用一路图传，一断两个人都停 | 导演监看与跟焦信号分路，各自独立 | 先退回「无线图传：延迟与干扰」单页 | 走遍拍摄点，延迟和断点都有记录 |
| 素材只备份不标记，导演要回放时全场翻卡 | 现场就给好镜打标记，备份与标记同步做 | 缩短到 10 分钟，只验证标记这一步 | 导演能按标记直接调到要回放的镜头 |
| 只对了一次时间码就拍一整天，下午漂移 | 中午和下午各复核一次时码 | 关键机位加一台时码发生器持续跟时 | 各机素材时间码在下午仍对得上 |
| 交接后对方接不出同样的直播链 | 补齐图传、监看、时码与备份记录 | 约定同条件复核时间，当场核对一次 | 对方按记录独立搭出同样的链路 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 图传一断，导演和跟焦同时停摆 | 一路图传承载两个用途，没有分路 | 导演监看与跟焦信号分开，各走各的路 |
| 导演要回放，全场陪着一张张翻卡 | 只做了备份，没在现场给好镜打标记 | 回放前先按标记定位，标记与备份同步做 |
| 上午对得上的时码，下午各机对不齐 | 只时码对一次，没考虑全天漂移 | 中午复核一次时码，关键机位持续跟时 |
| 下一个人接不出同样的直播链 | 图传、监看、时码与备份没记录 | 存档失败配置并补写链路日志，让对方独立复现 |

## 验收清单

- [ ] 走遍拍摄点，延迟和断点有记录
- [ ] 导演监看和跟焦监看是两路独立信号
- [ ] 断点位置有应对，比如加天线或换频段
- [ ] 每条素材有好坏、场次、镜号标记
- [ ] 卡在拍摄间隙完成备份，有校验记录
- [ ] 导演点一条，能在 30 秒内放到
- [ ] 每项判据与演练结果都已勾选记录；图传、监看、时码与备份设置各有存档，失败原因可追溯。

## 可复用产出


<a href="../../assets/templates/deep-live-stream-chain-record.zh.md" download>下载直播链：无线、监看、时码记录模板（Markdown）</a> 模板包含本页专属字段：每个拍摄点的延迟秒数与断点位置、两路独立监看的确认、断点处加天线或换频段的记录、素材标记与 30 秒回放计时、中午与下午两次时码复核。每场复制一份，只记录可观察事实，不用「自然」「不对」这类无法复核的结论。

## 边界

- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；所有结果都是判据，不是测量数据。
- 来源只支撑术语与通用规则，不验证本页的条件组合、时间数值与验收门槛。
- 设备版本、地区规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。



<figure class="article-photo" data-media-id="photo-tools-pioneer-digital-audio-tape-deck-d-07" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-pioneer-digital-audio-tape-deck-d-07-400.webp 640w, /assets/media/derived/photo-tools-pioneer-digital-audio-tape-deck-d-07-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-pioneer-digital-audio-tape-deck-d-07-800.webp" alt="直播链：无线、监看、时码 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：直播链：无线、监看、时码。 <span class="media-credit">摄影：軍事用懐中電灯 · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-nintendo-switch-red" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-nintendo-switch-red-400.webp 640w, /assets/media/derived/photo-tools-nintendo-switch-red-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-nintendo-switch-red-800.webp" alt="直播链：无线、监看、时码 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="962" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：直播链：无线、监看、时码。 <span class="media-credit">摄影：KK IN HK · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [直播推流](https://tvcn.org/article/tool-card-live-kit/)，下游读 [HDR：先有 HDR 的素材和监看](https://post.tvcn.org/article/hdr/)，横向读 [现场声音链：从麦克风到备份](https://tools.tvcn.org/article/deep-location-sound-chain/)。

## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「问题」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「判断」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->
