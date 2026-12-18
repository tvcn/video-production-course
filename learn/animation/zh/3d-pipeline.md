---
id: animation.3d.3d-pipeline
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.3d.3d-pipeline
translation_status: source
title: "3D 动画管线：从 blockout 到渲染"
summary: "用五道交接门控制一个 3D 镜头：先锁版本与输出，再按 blockout、layout、资产与绑定、animation、灯光与渲染逐段验收；附 96 帧构造例子、决策表与可下载记录表。"
slug: 3d-pipeline
aliases: [3d-pipeline, 3D 动画, 三维管线]
canonical_site: animation
canonical_path: /article/3d-pipeline/
status: published
difficulty: advanced
stage: animation
format: 3d
tools: [lookdev, t2v, vfx]
authors: ["TVCN 动画组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/3d-pipeline.svg
diagram_alt: "3D 镜头按 blockout、layout、资产与绑定、animation、灯光与渲染五道门推进；每道门都有交接物，失败后回到对应门只改一个变量并复测，最后才进入交付。"
diagram_caption: "先看每道门是否留下可检查的交接物，再看失败箭头是否回到最早出错的门。构图或时间没过关时，不要靠提高渲染采样掩盖；全部门通过后才冻结交付。图中为 TVCN 原创流程示意，不是软件截图。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.pipeline.animatic-pipeline, animation.case.animation-case, formats.documentary.documentary-template]
depth: deep
deep_minutes: 9
sources:
- S62
- S59
test_context: "复核方式：对照 Blender 与 After Effects 公开文档核对场景、依赖、渲染和输出术语，并用构造帧表检查流程可执行性；未声明完成真实客户镜头、渲染性能或跨版本兼容性实测。"
known_failures: "常见失败：依赖路径失效、机位在后期被偷偷修改、绑定极限姿势损坏、动画缓存版本错配、灯光预览与最终渲染设置不一致、合成端帧解释错误。"
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="3d-pipeline-core">
  <img src="/images/diagrams/zh/3d-pipeline.svg" width="1280" height="720" alt="3D 镜头按 blockout、layout、资产与绑定、animation、灯光与渲染五道门推进；每道门都有交接物，失败后回到对应门只改一个变量并复测，最后才进入交付。">
  <figcaption>先看每道门是否留下可检查的交接物，再看失败箭头是否回到最早出错的门。构图或时间没过关时，不要靠提高渲染采样掩盖；全部门通过后才冻结交付。图中为 TVCN 原创流程示意，不是软件截图。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-animation-qc-core">
  <img src="/images/diagrams/zh/deep-animation-qc.svg" width="1280" height="720" alt="3D 动画管线与动画 QC 四道关口的对照示意图。">
  <figcaption>对照<a href="https://animation.tvcn.org/article/deep-animation-qc/">动画 QC</a>的四道关口：看“每道门失败后是否只改一个变量”，再核本页 blockout、layout、资产、动画、渲染五道门的交接物；跳过交接物会让返工扩大。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 任务与结论

任务是把一个 3D 镜头从时间与构图草案推进到可复现的最终输出，并让下一位制作者知道当前版本、依赖和未解决问题。结论是：先锁软件、镜头规格和输出条件，再按 blockout、layout、资产与绑定、animation、灯光与渲染五道门推进。每道门只接受明确的交接物，不接受“看起来差不多”。

判断顺序是先时间与构图，再资产与动作，最后灯光与图像。任何一门失败，都回到最早出错的门，只改一个变量并复测受影响范围。最终交付不是一段孤立视频，而是镜头文件或缓存、依赖清单、渲染记录、失败修复记录和验收结果的组合。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 镜头目的与批准版本 | 分镜、animatic、镜头表和导演批准记录 | 用最新文件代替已批准版本 |
| 帧率、帧范围与画幅 | 镜头表、剪辑时间线和交付规范 | 拿预览窗口尺寸或预览帧率替代交付规格 |
| 软件、插件与渲染器 | 软件关于页、项目依赖清单和管线规范 | 只写“新版 Blender”，接收者无法复现 |
| 摄影机与镜头 | layout 中的摄影机、焦距、传感器匹配和运动路径 | 先做动画，最后再裁切或换机位 |
| 资产单位与绑定接口 | 资产台账、命名规则、控制器映射和测试动作 | 模型能显示，就认为比例和绑定已通过 |
| 色彩与输出链路 | 项目色彩管理、显示变换、通道和合成端规范 | 灯光预览与最终输出使用不同解释 |
| 依赖与审片设备 | 贴图、链接库、缓存、字体清单；目标播放器和监视器 | 原作者机器能打开，就认为交付完整 |

适合有明确镜头号、下游合成或剪辑环节的三维角色、道具和场景制作。执行者需要能打开场景、播放时间线、渲染测试帧、读取依赖路径并保存新版本。个人单帧练习可以简化记录，但不能省略时间和构图验收；实时引擎、虚拟制作或程序化资产还需要各自的管线规范。

## 怎么做

### 1. 先锁条件，建立可回退基线

1. 复制镜头到一个新版本目录，原文件设为只读。名称包含项目、镜头号和版本，不使用无法排序的“最终版”。
2. 记录主软件、补丁、渲染器、操作系统、帧率、帧范围、分辨率、色彩管理和输出预设。
3. 导出或抄下依赖清单，至少包含模型、贴图、链接库、缓存、插件、脚本和字体。
4. 在目标输出设置下渲染首帧，确认文件、路径、色彩和尺寸都能被下游读取。

先锁条件是为了区分“场景本来如此”和“环境发生变化”。Blender 官方手册说明链接资源和相对路径会影响文件能否找到；移动主文件时必须检查依赖。[S62]

### 2. Blockout 只判断时间、比例和镜头可见性

1. 用方块、圆柱和简单材质摆出角色、道具与摄影机，不进入材质和灯光细节。
2. 按计划帧号标出起点、动作转折、接触和终点，播放无声版本。
3. 让观看者复述角色做了什么、镜头先看到什么、最后停在哪里。
4. 同时检查摄影机视野内是否有穿帮，以及比例是否符合后续资产。

blockout 的交接物是带帧号的灰模预览和镜头时间表。复述不清或时间不对，就留在这一门；更精细的模型不会自动修正节奏。

### 3. Layout 锁构图、焦距与运动路径

1. 将摄影机传感器或焦距匹配设成项目约定值，用交付画幅检查构图，不用随意缩放的预览窗。
2. 标出摄影机起点、终点、停止点和关键动作发生的帧，保存layout参考帧。
3. 检查角色站位、道具位置和视线是否满足下一阶段表演空间。
4. 获批后锁定摄影机版本；后续改机位必须记录原因、影响帧和批准人。

layout 的交接物是摄影机版本、首中末参考帧和变更记录。动画开始后再靠裁切修构图，会同时改变动作可见性和后续灯光范围。

### 4. 资产与绑定先做极限测试

1. 核对模型比例、朝向、原点、单位、命名和批准版本，再绑定或替换控制器。
2. 用项目要求的测试动作检查弯曲、扭转、拉伸、重量转移和脚底接触。
3. 至少检查起始、中点、结束和受力最大的姿势，记录关节塌陷、穿插和约束失效。
4. 把控制器映射、已知限制和测试片段交给动画师，保存独立绑定版本。

模型通过不等于绑定通过，绑定通过也不等于所有动画姿势通过。交接时应明确哪些问题属于资产层，哪些必须由动画姿势规避。

### 5. Animation 在可响应的代理几何上完成

1. 按 layout 的帧范围制作动作，先看重心、接触、节奏和视线，再补次级运动。
2. 用低模或代理几何播放全时间线，保存带帧号的关键姿势和问题帧。
3. 检查脚底滑动、关节极限、穿模、动作停顿和首末帧状态。
4. 动作批准后导出约定缓存，记录源场景、缓存版本、帧范围和帧率。

动画交接物是批准的场景或缓存、关键帧表和已知问题，不只是一个渲染视频。缓存与场景帧范围不一致时，应先修版本映射，再检查动作本身。

### 6. 灯光与渲染分两轮验收

1. 灯光先在灰模或统一材质下确认主光方向、主体与背景层次和曝光结构。
2. 渲低分辨率、低采样测试帧，至少覆盖首帧、动作中点和末帧。
3. 通过后再进入材质细节、最终采样、降噪、通道和合成测试；任何设置变化都写入记录。
4. 用最终预设输出一个短片段，核对帧数、时长、alpha、色彩空间、声画关系和可播放性。

After Effects 官方指南可用于核对输出模块、渲染队列和导出术语，但不决定灯光美学或动作质量。[S59] 最终画面必须在目标色彩链路和审片设备上复核。

## 五段管线，每段都有交接物

### 三维管线：从 block 到 comp

“五段”指 blockout、layout、资产与绑定、animation、灯光与渲染。条件锁定在五段之前，comp 与输出验收在五段之后。每段交接都要能回答四件事：哪个镜头、哪个版本、由谁检查、下一步依赖什么。

| 阶段 | 必须留下 | 进入下一门的条件 | 回退位置 |
|---|---|---|---|
| Blockout | 灰模预览、镜头时间表、观看反馈 | 时间、比例、可见性可复述 | 分镜或 animatic |
| Layout | 摄影机版本、首中末参考帧、路径说明 | 构图与动作空间获批 | Blockout |
| 资产与绑定 | 资产映射、绑定版本、极限测试 | 比例、接口和已知限制明确 | 资产或绑定层 |
| Animation | 批准场景或缓存、关键帧表 | 全时间线动作检查通过 | 对应关键姿势或绑定问题 |
| 灯光与渲染 | 灯光版本、测试帧、输出设置 | 测试帧与短片段通过目标链路 | 灯光、采样或输出条件 |

先列交接物，再安排制作顺序，可以避免“每个人都在动，但没有人知道镜头卡在哪一门”。

## 完整例子

演练说明：以下镜头、版本、帧号和设置用于演示方法，不是客户案例，也不是渲染速度或软件性能实测。

条件：镜头 SH014，角色把桌上卡片推到右侧并停住；4 秒，24 fps，总帧数 96，1920 × 1080；侧视固定机位；演练环境写为 Blender 4.2 LTS、Cycles CPU，输出给 After Effects 的 EXR 序列。卡片接触桌沿安排在 f48，结束停在 f96。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1. 锁范围 | 4 秒 × 24 fps | 96 帧，帧号 1–96 |
| 2. 做 blockout | 用方块角色和卡片，在 f1、f24、f48、f72、f96 放关键时间点 | 无声播放能读出“推卡片并停住” |
| 3. 锁 layout | 固定摄影机，记录 f1、f48、f96 参考帧和桌沿位置 | 手部接触始终在画内，机位版本为 cam_v003 |
| 4. 做绑定测试 | 检查 f1、f48、f96 和最大前伸姿势 | 记录肩部极限；未通过前不补动画细节 |
| 5. 做 animation | 在代理几何上调整重心和接触，导出 anim_v004 缓存 | 96 帧动作与 blockout 时间一致，缓存范围可核对 |
| 6. 做灯光测试 | 灰模确认主光，再以 640 × 360、16 samples 渲 f1、f48、f96 | 三张测试帧可定位；采样数字只是演练设置 |
| 7. 做输出检查 | 用约定最终预设输出 f49–f72 短片段并交给合成端 | 检查 24 帧片段、尺寸、通道和首末帧解释 |

最终决定：只有绑定、动作、灯光测试帧和短片段全部通过，才把 SH014 的 v004 标记为可交付。若 f48 接触提前或桌沿位置改变，先回 layout 和 animation；若只是最终采样提高导致噪点变化，回渲染设置，不改动画。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 14、4、24、96、1920、1080 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| blockout 节奏对，但成品拖慢 | 核对动画缓存与时间线帧率 | 重新缓存并保持帧范围 | 烧录帧号比较首末帧时间 |
| layout 已锁，摄影机却被移动 | 恢复批准摄影机版本 | 提交变更并重做受影响灯光 | 对照首中末参考帧 |
| 高模播放卡顿，无法判断动作 | 切到批准代理几何 | 降低视口显示负担，保留输出模型 | 比较代理与高模比例和绑定 |
| 只有极端姿势穿插 | 回绑定层检查权重或约束 | 由动画层修改姿势并记录限制 | 复测原帧和前后动作段 |
| 测试帧正常，整段闪烁 | 检查缓存、采样和帧解释变化 | 用最终设置重渲问题小段 | 连续播放并定位闪烁帧 |
| 接收者缺贴图 | 恢复批准资源并重映射路径 | 打包可随项目交付的小资源 | 断开原路径后关闭再重开 |
| 合成颜色与灯光预览不同 | 统一色彩空间和显示变换 | 输出约定代理格式做隔离测试 | 同一帧在两端同条件比较 |
| 修改后只测原失败帧 | 扩大复测到受影响阶段和下游 | 至少复测相邻动作与输出短段 | 记录修复版本和复测范围 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 接收者打开后贴图全变粉 | 资源仍在个人盘，或移动主文件破坏相对路径 | 复制批准资源、重映射路径、刷新依赖清单，再断开原路径重开 |
| 同一镜头换机器后动作或渲染不同 | 软件补丁、插件、脚本或渲染器版本不同 | 锁定版本；升级前保存基线，升级后重跑绑定、动作和输出检查 |
| 第 60 帧手穿进桌面，其他帧正常 | 接触姿势超过绑定稳定范围，或代理与高模比例不同 | 回到绑定或动画所属层修正，保存新版本并复测前后动作段 |
| 脚底接触帧持续滑动 | 角色、地面与摄影机没有统一空间参考 | 固定地面和摄影机，只改脚部约束或接触关键帧，再做滑步对照 |
| 低采样预览正常，最终成片噪点闪烁 | 最终采样、降噪、缓存或帧解释改变 | 用最终设置重渲问题小段，核对缓存版本和帧率后再扩大范围 |
| 文件时长正确，画面却整体偏移 | 合成端把 24 fps 解释成 25 fps，或层起点未对齐 | 修正素材解释和层起点，用首末帧烧印核对，不只比较时长 |
| 作者说修好了，交付包仍打不开 | 修复只在内存或自动保存中，交付清单没有更新 | 明确保存新版本、刷新文件清单，并从干净目录重开 |
| 提高采样后构图仍然错误 | 把构图问题误判为渲染质量问题 | 停止提采样，回到 layout 恢复批准机位并重做测试帧 |

## 验收清单

- [ ] 镜头号、批准版本、帧率、帧范围、分辨率和输出格式均有记录。
- [ ] 软件、补丁、渲染器、插件和依赖版本可复述。
- [ ] blockout 已通过无声复述，时间和比例没有未批准变化。
- [ ] layout 摄影机、焦距匹配和运动路径已锁定，并保留首中末参考帧。
- [ ] 资产比例、绑定接口、极限姿势和已知限制已经检查。
- [ ] 动画场景或缓存的帧范围、帧率和版本一致，全时间线没有阻断问题。
- [ ] 灯光测试帧和最终输出短片段都在目标色彩链路中复核。
- [ ] 接收者能从交付目录重开，不依赖原作者个人路径。
- [ ] 每条失败都有原因、修复版本、复测范围和结果。
- [ ] 未解决项已明确标注，没有混入“通过”；交付版本已经冻结。

## 可复用产出

[下载 3D 动画管线与镜头交接记录表（Markdown）](../../assets/templates/3d-pipeline-record.zh.md)。模板包含条件锁定、五段交接物、资产与绑定测试、动画缓存、灯光渲染设置、失败修复、复测和最终交付；每个镜头复制一份，修改后另存版本。

## 边界

- 五道门是可复用的交接框架，不要求所有团队使用同一软件或文件格式；实时引擎、虚拟制作和程序化资产需增加专门检查。
- 96 帧来自 4 秒 × 24 fps。镜头、版本和采样设置是构造演练，不构成性能基准、客户案例或兼容性承诺。
- 16 samples、640 × 360 等数值只用于说明测试顺序，不是通用质量阈值；最终采样、降噪和通道由交付规范决定。
- 绑定极限测试不能证明全时间线没有穿插；动画通过也不能替代导演对表演、构图和节奏的批准。
- 官方文档核对术语和操作概念，不证明本文构造镜头的实际运行结果。最终以锁定版本、目标设备、色彩链路和交付规范验收。

## 继续往下：给已经在拍的人

进入制作后，把镜头记录与 animatic 和复盘一起交接。需要先解决配音、定时和改镜头时读 [Animatic：配音、定时、改镜头](https://animation.tvcn.org/article/animatic-pipeline/)；需要从分镜追到成片时读 [短片复盘：从分镜到成片](https://animation.tvcn.org/article/animation-case/)；需要约束人物、事件和变化时读 [纪录模板：一个人、一件事、一个变化](https://formats.tvcn.org/article/documentary-template/)。

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-animation-filming-machine-desk-top-2023-09-14" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-animation-filming-machine-desk-top-2023-09-14-400.webp 640w, /assets/media/derived/photo-animation-animation-filming-machine-desk-top-2023-09-14-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-animation-filming-machine-desk-top-2023-09-14-800.webp" alt="3D 动画管线：从 blockout 到渲染 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：3D 动画管线：从 blockout 到渲染。 <span class="media-credit">摄影：Asanagi · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-12" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-12-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-12-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-12-800.webp" alt="3D 动画管线：从 blockout 到渲染 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：3D 动画管线：从 blockout 到渲染。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
要知道管线为什么按这几道门拆，先读 [动画史：从赛璐珞到 3D](https://context.tvcn.org/article/animation-history/)。

## 参考与延伸阅读

- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于核对场景文件、链接资源、相对路径、代理显示和渲染相关术语；不把手册当作五道门的行业标准，也不支撑本文构造镜头的性能或审美结果。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于核对输出模块、渲染队列、图像序列和合成端输出检查；不支撑绑定、动作或灯光的艺术判断，也不替代目标链路测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

方法说明：五道门、交接物和记录字段是 TVCN 的可复用构造演练，未统计客户项目或渲染次数。帧数由算术得出，设置与文件名仅作示例；实际项目必须重新记录版本、依赖、问题和复测结果。

<!-- SOURCES_END -->

