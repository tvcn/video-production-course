---
id: animation.timing.animation-timing
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.timing.animation-timing
translation_status: source
title: "动画的时间感：两张原画之间，决定重量"
summary: "先写清重量、受力和接触，再用关键姿势的帧号与间距做 A/B 测试；附 48 帧加速下落构造例子、决策表和可下载时间记录表。"
slug: animation-timing
aliases: [animation-timing]
canonical_site: animation
canonical_path: /article/animation-timing/
status: published
difficulty: beginner
stage: animation
format: animation
tools: [animation, edit]
authors: ["TVCN 动画组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/animation-timing.svg
diagram_alt: "同样的下落距离分成匀速与加速两种时间表：加速版的中间姿势在起点附近更密、在落地前更疏。先比较间距，再用接触帧和停顿决定动作是否成立。"
diagram_caption: "看同一时刻两种间距的位置差，就能判断哪一版表达了加速。若静音仍读不出重量，先改关键姿势与接触帧，不要直接叠运动模糊或音效。图中为 TVCN 原创时间示意，不是物理仿真。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.2d.animation-walk, animation.principles.anticipation, formats.documentary.documentary-template]
depth: deep
deep_minutes: 9
sources:
- S12
- S62
test_context: "复核方式：对照 Blender 官方手册核对关键帧、插值与曲线术语，用构造帧表核算间距和总帧数；未声明完成物理仿真、客户镜头或真实观众测试。"
known_failures: "常见失败：把等距当作节奏、用改帧率掩盖时间错误、接触帧没有停顿、循环首尾速度冲突、在错误关键姿势上继续加中间画。"
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="animation-timing-core">
  <img src="/images/diagrams/zh/animation-timing.svg" width="1280" height="720" alt="同样的下落距离分成匀速与加速两种时间表：加速版的中间姿势在起点附近更密、在落地前更疏。先比较间距，再用接触帧和停顿决定动作是否成立。">
  <figcaption>看同一时刻两种间距的位置差，就能判断哪一版表达了加速。若静音读不出重量，先改关键姿势与接触帧，不要直接叠运动模糊或音效。图中为 TVCN 原创时间示意，不是物理仿真。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="animation-walk-core">
  <img src="/images/diagrams/zh/animation-walk.svg" width="1280" height="720" alt="动画时间轨与走路循环接触帧的对照示意图。">
  <figcaption>对照<a href="https://animation.tvcn.org/article/animation-walk/">走路循环</a>的接触帧：看“加速版是否在落地前留出稀疏采样”，再比本页两张原画之间的位置差；接触帧不落在预期格子就是时间感失败。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 任务与结论

任务是把“重、轻、被推动、自己移动”翻译成可检查的帧号、姿势间距和接触停顿。结论是：先写重量与受力假设，再放关键姿势；中间帧的间距决定局部速度，软件曲线只是已有姿势之间的补充。动作是否有重量，最终仍要由静音播放和接触帧证明。

不要先选一个默认缓动。先问谁施力、向哪里施力、碰到什么、力停以后是否还有回弹。答案不同，关键姿势与停顿位置就不同。每次 A/B 只改一个时间变量，并保留相同的画面与声音条件。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 动作意图 | 分镜、台词或镜头 brief | 只说“自然一点”，没有可比较的目标 |
| 重量与材料假设 | 角色设定、道具说明、参考实物 | 用软件默认曲线代替物体判断 |
| 受力与方向 | 动作设计、接触点和速度箭头 | 同时改变施力、姿势和镜头 |
| 帧率与总时长 | 镜头表、动画预设和下游规范 | 中途改帧率却不重排帧号 |
| 接触与回弹 | 地面、桌面或道具的接触说明 | 没有接触姿势就讨论运动模糊 |
| 审查方式 | 静音播放、逐帧模式和目标设备 | 只看单张中间帧判断速度 |

适合角色、道具和图形动画的时间设计。执行者需要能设置帧率、显示帧号、逐帧播放并复制版本做 A/B。本文不提供真实重力、材质或空气阻力的计算模型，也不替代动作指导与物理仿真。

## 怎么做

### 先决定它有多重

1. 用一句可证伪的话写出假设，例如“金属片被手指快速推出，碰到桌沿后只弹一次”。
2. 标出施力点、运动方向、接触点和停止位置。先画姿势，不先画速度特效。
3. 选三张能表达假设的审查图：启动前、受力中和接触后。请观看者分别说重量、方向和结果。

如果观看者只能回答“很顺”，说明动作还没有建立因果。回到施力和接触，不先增加中间画。

### 用 12 格试，再用 24 格做

1. 粗剪可以用独立低帧率时间表，但必须记录它与交付帧率的换算关系。保持动作的秒数和节拍不变，再按目标帧率重排帧号。
2. 在目标帧率下播放关键姿势，确认启动、过程和接触三个节拍；低帧率测试通过不等于高帧率自动正确。
3. 节奏批准后再补中间画。补画时锁定关键帧号和总帧数，避免曲线修改把已批准的时间拖长。

帧率改变的是时间采样密度，不是动作本身的重量。若从 12 fps 改成 24 fps，应重新分配帧位并核对首末帧，而不是只改项目设置。

### 间距决定速度

1. 在相邻关键姿势之间计算帧数和位移。局部平均速度可写成位移除以帧间隔；先看数值，再看曲线。
2. 把一张 breakdown 放在速度变化最大的位置。靠近起点密，通常读作慢起；靠近终点疏，通常读作快落。
3. 做 A/B 时只移动这一张 breakdown，其他姿势和帧号保持不变。比较同一帧号的位置，不比较两个不同步的版本。

等距不一定错误：匀速机械运动可以有目的地使用等距。错误在于不问动作目的，把所有对象都做成等距或都加同一种缓动。

### 循环看首尾，不看中间

1. 循环先看最后一帧进入第一帧的速度方向和姿态。首尾图像可以不同，运动状态必须连续。
2. 再检查中段是否有重复停顿、重心漂移或接触点滑动。先修接缝，再修中段。
3. 改变循环长度后重算所有关键帧号；不要把旧循环直接拉伸到新长度。

### 停顿也是动作

1. 在接触、判断和反向之前标出停顿帧。停顿要有可读的姿势，不是软件自动保持一张模糊图。
2. 逐帧增加或减少一帧，观察上一张姿势是否读得清、下一张是否突然弹出。
3. 若必须靠音效才明白接触，先修接触姿势和停顿，再决定是否需要声音强化。

## 完整例子

构造演练说明：以下金属片、位移和帧号用于演示时间表，不是物理仿真、客户镜头或观众测试结果。

条件：一个金属片在无风桌面被手指推出，向左加速 288 个画面单位后接触桌沿并停止；24 fps，2 秒，48 帧；先只画七个关键姿势，不加入回弹和运动模糊。位置以起始中心为 0，桌沿接触中心为 288。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1. 算总帧数 | 2 秒 × 24 fps | 48 帧，帧号 1–48，共 47 个帧间隔 |
| 2. 放关键姿势 | f1=0，f9=2，f17=18，f25=66，f33=162，f41=258，f48=288 | 前段位移小，后段位移大，接触帧明确 |
| 3. 比较匀速 | 若 47 个间隔匀速分配 288，f25 的理论位置约为 147 | 同一时刻，加速版在 66，匀速版在约 147 |
| 4. 加 breakdown | f5=0，f13=6，f21=30，f29=96，f37=196，f45=280 | 中段间距逐渐拉开，末段间距开始缩小 |
| 5. 检查接触 | 比较 f47 与 f48 的位移和姿势 | f48 停在 288，没有继续越过桌沿 |
| 6. 做静音 A/B | A 版七张关键姿势；B 版只把 f29 从 96 改为 114 | B 版中段加速度变平，可定位到单一变量 |
| 7. 补中间画 | 批准 A 版后锁定关键帧，补其余帧并保持 48 帧 | 得到可导出的 2 秒测试序列 |

最终决定：选择 A 版进入补画，因为它在保持总距离和总帧数不变时，前段慢起、后段快落、接触停止更清楚。若实际镜头要求匀减速、弹跳或风阻，应改变关键姿势与受力假设，再重排整张时间表。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 动作看起来匀速滑动 | 把关键姿势向起点或终点集中 | 增加一张能表达受力方向的姿势 | 比较同一帧号的位置差 |
| 起步太快，像是被弹射 | 增加启动前停顿或前移预备姿势 | 减少第一段中间帧间距 | 静音看施力前是否读得清 |
| 接触没有重量 | 增加接触姿势并检查停止帧 | 调整回弹次数与方向 | 逐帧看接触前后速度 |
| 所有物体都像果冻 | 删除统一缓动，按受力分别设计 | 机械对象改用线性时间表 | A/B 比较材质假设 |
| 循环接缝突然加速 | 修末帧速度与首帧重心 | 缩短或延长循环单位 | 连续播放接缝并逐帧比较 |
| 12 fps 测试正常，24 fps 失衡 | 按目标帧率重排帧位 | 保持低帧率风格并明确交付意图 | 核对秒数、总帧数与接触时刻 |
| 加音效后才觉得对 | 先修姿势间距和停顿 | 声音只强化已成立的接触 | 静音与有声版本同条件比较 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 物体像贴纸在桌面上滑 | 关键姿势没有施力、压缩或接触变化 | 补启动与接触姿势，再重新分配间距 |
| 每个动作都用同一种缓动 | 材质和受力假设没有进入时间设计 | 删除统一曲线，为每类动作写不同假设 |
| 下落中间段越来越慢 | breakdown 放在终点附近，姿势变化方向与受力相反 | 按加速方向重排关键姿势和 breakdown |
| 落地后继续滑行 | 接触帧没有锁定停止位置，后续帧仍在位移 | 固定接触中心，删去或重画接触后的位移 |
| 循环首尾帧姿势相似却跳 | 首末帧速度方向或重心变化不连续 | 对齐进入与离开循环的速度状态 |
| 提高帧率后动作变慢 | 只改项目帧率，没有重排关键帧号 | 保持秒数不变，重算帧位并核对总帧数 |
| 放慢四倍看很正常，正常速度很假 | 关键姿势在低速审查下暴露了过多中间信息 | 回到正常速度选关键节拍，再补必要中间画 |

## 验收清单

- [ ] 重量、材料、施力方向和接触结果已写成可证伪假设。
- [ ] 帧率、总时长、总帧数和首末帧位置已经核算。
- [ ] 每段关键姿势的帧间隔与位移都有记录。
- [ ] breakdown 改变的是可观察的速度，不只是填充距离。
- [ ] A/B 两个版本只改变一个时间变量。
- [ ] 接触帧有明确位置，停止后没有意外滑行。
- [ ] 循环接缝的速度方向与重心变化连续。
- [ ] 静音播放已经能读出重量、方向和结果。
- [ ] 下游解释、播放时长和关键接触时刻已经核对。

### 3 条验收

最少保留三项判断：启动、过程、接触是否各有不同时间；静音是否读得出受力；改变帧率后秒数是否仍正确。任何一项失败，先回到对应关键姿势。

## 可复用产出

[下载 动画时间与间距记录表（Markdown）](../../assets/templates/animation-timing-record.zh.md)。模板包含重量假设、关键姿势帧号、位移与间隔、breakdown、接触停顿、循环接缝和 A/B 记录；每个动作测试复制一份。

## 边界

- 帧间隔与位移只能描述画面中的局部平均速度，不能直接推出真实质量、摩擦力或空气阻力。
- 48 帧来自 2 秒 × 24 fps。288 个画面单位和全部姿势是构造值，不是实测轨迹或重力模型。
- 七张关键姿势和六个 breakdown 是演示配置，不是所有动作的数量标准。
- 12 fps 与 24 fps 是采样方式，不自动对应“草图”和“精修”；交付规格与动作目的优先。
- 停顿长度、回弹次数和曲线形状必须按镜头、材质和观看条件决定，不能跨项目照搬。
- 最终以目标帧率、目标播放器和静音审查验收；运动模糊、音效和剪辑不能替代错误的时间设计。

## 继续往下：给已经在拍的人

把时间表与脚步接触一起使用时，读 [走路循环：脚落地那一下](https://animation.tvcn.org/article/animation-walk/)；需要让观众预知方向时，读 [预备动作：让观众先知道](https://animation.tvcn.org/article/anticipation/)；需要把时间服务于人物变化时，读 [纪录模板：一个人、一件事、一个变化](https://formats.tvcn.org/article/documentary-template/)。

要理解时间分配如何变成可见重量，先读 [动画史：从赛璐珞到 3D](https://context.tvcn.org/article/animation-history/)。

## 参考与延伸阅读

Blender 文档用于核对关键帧、插值和曲线术语；Britannica 用于核对动画技术与历史的背景。它们不提供本文物体的真实重量，也不证明构造时间表已经通过观众测试。逐段用途见下方来源与方法说明。

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-still-shot-cystic-artery" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-still-shot-cystic-artery-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-still-shot-cystic-artery-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-still-shot-cystic-artery-800.webp" alt="动画的时间感：两张原画之间，决定重量 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：动画的时间感：两张原画之间，决定重量。 <span class="media-credit">摄影：https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-20" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-20-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-20-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-20-800.webp" alt="动画的时间感：两张原画之间，决定重量 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：动画的时间感：两张原画之间，决定重量。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S12] [Britannica：动画](https://www.britannica.com/art/animation)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于核对动画作为逐帧制作技术的背景和概念；不支撑本文的重量判断、停顿帧数或任何物理参数。 · [存档快照](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)
- [S62] [Blender 官方手册](https://docs.blender.org/manual/en/latest/)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于核对关键帧、插值、曲线和时间线术语；不把软件默认曲线当作材质模型，也不证明本文构造动作的审美结果。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)

方法说明：本文的时间表与验收顺序是 TVCN 的可复用构造演练，未统计客户项目、观众人数或测试次数。所有位移用于展示帧间隔与局部速度的关系，实际动作必须按镜头条件重算。

<!-- SOURCES_END -->

