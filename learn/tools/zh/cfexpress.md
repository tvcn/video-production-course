---
id: tools.capability.cfexpress
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.capability.cfexpress
translation_status: source
title: CFexpress 卡：速度与发热
summary: CFexpress 卡先看持续写入和发热，不看峰值；拍长条时，热降速比容量更致命。
slug: cfexpress
aliases:
- cfexpress
canonical_site: tools
canonical_path: /article/cfexpress/
status: published
diagram: /images/diagrams/zh/cfexpress.svg
diagram_alt: 'CFexpress 卡：速度与发热 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S134, S127, S131]
related: [tools.capability.cine-camera, tools.capability.cloud-render, shoot.camera.composition]
source_kind: sourced
content_type: practical-guide
---
<p>只拍低码率照片或短视频时，不必为最高规格付钱。卡的速度超过机身写入上限，多出的钱不会变成画质。本页把「峰值速度」和「持续写入」当成两件独立的事：先看机身写入上限，再测持续写入会不会掉，最后算一天素材量的容量。三项各自成立，这张卡才算能用——混在一起看广告数字，最容易在长镜头中途停下来。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="cfexpress-core">
  <img src="/images/diagrams/zh/cfexpress.svg" width="1280" height="700" alt="CFexpress 卡：速度与发热 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="camera-choice-core">
  <img src="/images/diagrams/zh/camera-choice.svg" width="1280" height="720" alt="CFexpress 卡：速度与发热与相机怎么选：先看约束，不看品牌的对照示意图。">
  <figcaption>对照<a href="https://tools.tvcn.org/article/camera-choice/">相机怎么选：先看约束，不看品牌</a>：看“交付、时长、机动性、镜头、供电存储和预算六项约束先被确认，再依次通过交付、拍摄日和系统成本三道门槛，最后才比较候选机”，再回本页核“CFexpress 卡先看持续写入和发热，不看峰值”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## 先看结论

任务：用一次最高码率连录、一次到 SSD 的持续写入测量，分别判断这张卡会不会中途掉速、机身能不能吃下它的速度，再决定要不要为更高规格付钱。

结论：先对齐机身写入上限，再测持续写入和发热，最后按双备份算容量。厂商标的峰值只在几秒内成立，长镜头靠的是持续写入；卡速超过机身写入上限时，多付的钱不会变成画质。三项里任何一项不达标，就换卡或降码率，不要用「广告写能录多久」覆盖它。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 机身支持 CFexpress 且目标码率明确 | 机身官方规格与所选录制格式/码率 | 卡再快也受限于机身写入上限；先查机身再选卡 |
| 最长单条时长与连续录制密度 | 这一场最长镜头多久、连录条数 | 短片、低码率照片看不出热降速，长条才会暴露 |
| 读卡器与拷贝链路的散热 | 读卡器是否带散热、连续拷多张卡 | 卡没掉速但读卡器掉盘，问题在读卡器不在卡 |
| 来源边界 | 文末经验说明 | 本页不覆盖具体型号的价格、固件兼容与个体品控 |

## 怎么做

三步分开测，每步留下记录，不要同时改卡和码率。

**第一步：对齐机身写入上限**

1. 查机身官方规格，确认目标格式的实际码率，以及支持哪一代 CFexpress（A/B/C 型别混用）。
2. 若卡的持续写入明显高于机身写入上限，多出的速度用不上——按上限选卡，不按峰值数字选。

**第二步：测持续写入与发热**

3. 用目标格式的最高码率连录 10 分钟，中途记录是否停录，并摸卡温。
4. 拷贝到 SSD，看持续写入曲线有没有随卡温升高而明显掉速。
5. 中途停录或掉速：先换一张卡复测，仍掉速再降码率——一次只改一个变量。

**第三步：按双备份算容量**

6. 按一天实际拍摄量和双卡备份算需要几张卡，不按广告的「可录时长」算。
7. 记下这张卡在这一机身上的可用边界（最高码率 × 可连录时长），作为下一场的选型依据。

## 完整例子

条件：TVCN 编写的复合演练，不是客户案例或实测。用 1 台支持 CFexpress 的机身、2 张不同标称速度的卡，在最高码率下连录 10 分钟并拷入 1 块 SSD；按 2 份备份算卡数。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 查 1 个机身写入上限与 1 个目标码率，确认 1 个卡型 | 写入上限有 1 个明确数字，卡型对得上 |
| 2 | 最高码率连录 10 分钟，记停录与卡温 2 项 | 10 分钟内 0 次停录，卡温有 1 条记录 |
| 3 | 拷入 1 块 SSD，看 1 条持续写入曲线 | 曲线随卡温升高出现 0 处明显掉速 |
| 4 | 换 1 张卡在同 1 码率下重录 10 分钟 | 掉速跟卡走还是跟机身走，有 1 个结论 |
| 5 | 按 1 天 8 小时素材量与 2 份备份算卡数 | 得出 1 个卡数，不是广告里的可录时长 |
| 6 | 记下 1 组可用边界（码率×连录时长），请 1 人复测 10 分钟 | 对方 0 个疑问复现同一边界 |

失败对照：第 2 步若连录 10 分钟中途停录，换 1 张持续写入达标的卡，在同 1 码率下重录 10 分钟复验，不要按广告时长选卡。

最终决定：保留连录 10 分钟不停、拷卡 0 处掉速、容量够 2 份备份的最低成本卡；更高规格只在确实能录更长时才买。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、10、1、2、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 高码率连录中途停，卡明显发烫 | 换持续写入达标、散热更好的卡 | 降低录制码率或帧率 | 同码率重录 10 分钟不中断 |
| 卡没停录，但拷到 SSD 时掉速或掉盘 | 换带散热的读卡器，分张拷 | 让卡冷却后再拷 | 连续拷多张卡不再掉盘 |
| 卡标称速度远高于机身写入上限 | 按机身上限选更便宜的卡 | 把预算放到容量或第二张卡 | 同码率下两卡录出的文件无差异 |
| 只拍低码率照片或短视频 | 不买最高规格卡 | 优先容量与可靠性 | 一天素材量加双备份算出的卡数够用 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 长镜头录到一半自动停 | 标称是峰值速度，持续写入撑不住该码率 | 换持续写入达标的卡，或降码率后复测 10 分钟 |
| 连录前几分钟正常、后面开始掉帧 | 卡温升高触发热降速 | 换散热好的卡、降低码率，或分段录 |
| 卡没掉速但读卡器拷一半掉盘 | 读卡器散热不足，不是卡的问题 | 换带散热的读卡器、分张拷，避免连续满载 |
| 买了最快卡画质却没变好 | 卡速超过机身写入上限，多余速度用不上 | 按机身上限选卡，省下的钱加容量或第二张卡 |

## 为什么峰值不是长镜头的指标

厂商标的峰值速度通常只在极短时间、空卡、低温下成立，而长镜头考验的是持续写入：码率能否在整条里稳定维持。两者测法不同——峰值看瞬间最大值，持续写入看几分钟后的曲线是否掉。把峰值当选型依据，短片看不出问题，一到长条就中途停录。所以这张卡能不能用，要看它在你的机身上、你的码率下连录 10 分钟的结果，而不是包装上的最大数字。

## 什么时候不必买最高规格

低码率照片、短视频、或机身本身写入上限不高的场景，最高规格卡的多余速度用不上。这时候更该把钱放在容量和可靠性上：按一天素材量加双备份算够几张卡，选持续写入达标、评价稳定的型号即可。判断标准只有一个——这一场因为卡速不够丢掉的镜头，比升级卡多花的钱更贵吗？如果不是，就不升级。

## 验收

- [ ] 目标格式最高码率连录 10 分钟不中断，卡温有记录
- [ ] 拷入 SSD 的持续写入曲线没有明显掉速
- [ ] 确认卡速与机身写入上限匹配，没有为用不上的速度付钱
- [ ] 按一天素材量与双备份算出卡数，而非广告时长
- [ ] 换卡/降码率等修复动作都有前后对比

## 可复用产出

<a href="../../assets/templates/cfexpress-record.zh.md" download>下载CFexpress 卡：速度与发热工作记录模板（Markdown）</a>

模板含条件表、三步测试的记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 边界

- 本页来自匿名复合的器材试用与现场回放，不是实验室测试，也不对应单一型号。
- 不含具体型号的价格、保修、卡型/固件兼容与个体品控；这些看官方规格、租赁实测和退货条款。
- 峰值、持续写入、发热是三类独立问题，本页分别测试，不把其中一项的结论套用到另一项。
- 机身、码率与团队习惯会改变临界值；最终以目标项目上的回放和交付标准验收。



<figure class="article-photo" data-media-id="photo-tools-will-thomas-photographer-on-location-in-western-nort" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-will-thomas-photographer-on-location-in-western-nort-400.webp 640w, /assets/media/derived/photo-tools-will-thomas-photographer-on-location-in-western-nort-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-will-thomas-photographer-on-location-in-western-nort-800.webp" alt="CFexpress 卡：速度与发热 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：CFexpress 卡：速度与发热。 <span class="media-credit">摄影：WillThomas · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S134] [Fujifilm：Fujifilm X 支持](https://fujifilm-x.com/en-us/support/)。官方入口登记于 2026-12-16。用于核对核对相机说明书与固件下载；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20260609234630/http://www.fujifilm-x.com/en-us/support/)
- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S131] [B&H：B&H Explora](https://www.bhphotovideo.com/explora)。官方入口登记于 2026-12-16。用于核对核对摄影器材选购与技术入门文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261206062655/https://www.bhphotovideo.com/explora/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

