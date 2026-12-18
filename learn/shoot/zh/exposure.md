---
id: shoot.camera.exposure
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.camera.exposure
translation_status: source
title: "曝光三角：先把高光保住"
summary: 用测光、波形和斑马纹建立一条曝光链：先锁运动，再定景深，用 ND 或补光控制反差，最后才调整 ISO/EI，并回放验证。
slug: exposure
aliases: [exposure]
canonical_site: shoot
canonical_path: /article/exposure/
status: published
difficulty: beginner
stage: shoot
format: short-film
tools: []
authors: ["TVCN 技术组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/exposure.svg
diagram_alt: "曝光决策图：锁定帧率与快门后测光，先保护重要高光，再定光圈、ND 和 ISO，最后回放验证。"
diagram_caption: 高光先爆就加 ND 或改变灯光反差；运动拖影先查快门；暗部噪声先补光或选基准感光度，不要靠拉高 ISO 同时解决三个问题。
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [shoot.exposure.false-color, shoot.camera.frame-rate, post.color.color]
sources:
- S53
test_context: "编辑复核：公开机身资料、菜单说明与曝光算术示例；未在本次改版中进行相机、镜头、灯光或监视器的逐档实测。"
known_failures: "已知失败：不同机型与固件菜单不同；未校准监视器、LUT 位置错误、灯光频闪和错误测光方式都会造成误判。"
verified: 2026-11-28
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="exposure-core">
  <img src="/images/diagrams/zh/exposure.svg" width="1280" height="720" alt="从帧率快门、测光、光圈到 ND、ISO 与回放验证的曝光决策图。">
  <figcaption>沿流程先排除运动问题，再确认重要高光有余量；光圈、ND 和 ISO 的分工不同。若回放仍爆、拖影或出现噪声，按底部症状回到对应环节。图中为 TVCN 原创示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-exposure-deep-check">
  <img src="/images/diagrams/zh/shoot-exposure-check-zh.svg" width="1280" height="720" alt="曝光三角：先把高光保住 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：写下一帧率、希望保留的运动感和灯；先拍一段有人物转身、挥手或走动的。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：在指定帧率、景深和观看链路下，得到一条运动可接受、重要高光不裁切、暗部噪声可接受，并且能与下一条匹配的素材。

结论：先锁定帧率与快门，再用入射光或反射率测光确认主体与最重要高光；需要浅景深时用 ND 抵掉多余进光，需要暗部信息时优先补光，ISO/EI 最后调整。斑马纹和波形必须结合录制曲线与监看 LUT 阅读，不能只凭屏幕亮度开机。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 帧率与运动需求 | 镜头表、导演意图、慢动作剪辑计划 | 为压曝光随意提高快门，导致运动生硬 |
| 景深与透视 | 镜头、距离、主体前后景 | 只记光圈数字，不记镜头和机位距离 |
| 录制与监看链路 | 机身菜单、监视器输入、LUT/输出变换 | 在 Rec.709 LUT 上看 log 原片，再把显示阈值当录制阈值 |
| 测光对象 | 入射测光表、点测光表、灰卡 | 把入射读数与点测光读数混在同一列 |
| 灯光频率 | 灯具规格、现场频闪测试 | 假定 1/50 在所有灯具和调光状态下都无频闪 |
| 感光度与降噪 | 机身说明书、同条件噪点样片 | 把“原生 ISO”当成所有机型、所有模式的固定数字 |

本页适合能手动设置快门、光圈和 ISO/EI 的拍摄者。若相机只有自动曝光，至少应锁定曝光补偿并拍摄测试片段；手机、运动相机和无手动 ND 的设备需要按各自菜单重新验证。

## 怎么做

### 先定快门

1. 写下一帧率、希望保留的运动感和灯光频率。180 度快门是常用起点：<strong>快门秒数 = 1 ÷ (2 × 帧率)</strong>。因此 24fps 对应约 1/48 秒，25fps 对应 1/50 秒，30fps 对应 1/60 秒，60fps 对应 1/120 秒，120fps 对应 1/240 秒。
2. 先拍一段有人物转身、挥手或走动的 10 秒测试。按真实播放速度看拖影，再按目标慢动作比例看单帧是否清楚。若灯具出现明暗带，换快门或调整灯具，不要只靠后期闪烁修复。
3. 锁定快门后再进入测光。若为了曝光而改动快门，必须重新检查运动；快门同时改变进光量和运动描述，不是纯亮度旋钮。

### 测光步骤

4. 确认曝光补偿为 0、自动曝光关闭，记录录制模式、白平衡、画面曲线、输出 LUT 和监视器亮度。入射测光时，把表放在演员位置，半球大致朝向摄影机；点测光时，从摄影机方向测重要反射面，并记录点位与距离。
5. 分别测三处：主体脸部或主要中间调、必须保留纹理的最亮表面、需要看清的最暗表面。若使用 18% 灰卡，把它放在演员平面、相同光线中，尽量充满测光区域；灰卡、人脸和裸灯不是同一种反射率，不能互换读数。
6. 先比较重要高光与主体的亮度差。若差值超过当前录制和观看链路能可靠容纳的范围，优先用黑旗遮窗、调暗实用灯或加柔和补光改变反差。ISO 不能把已经裁切的通道变成纹理。
7. 选择光圈。先满足景深，再看镜头实际可用的 T 值或 f 值；有 T 值的电影镜头按 T 值估算透光。保持快门不变，用 ND 抵掉大光圈带来的多余进光，不要先收光圈牺牲景深。
8. 最后设置 ISO/EI。先从说明书确认该录制模式的基准感光度，再用同条件暗部样片判断噪声。不要把 EI 显示值、实际增益和后期曝光推拉当成同一件事。
9. 用斑马纹和波形交叉确认，再录 10 秒带动作的素材回放。log 素材应查看对应曲线的原始波形；HLG/PQ 或 SDR 监看应使用正确的显示变换。内部波形若在 LUT 之前，就不能直接套用 LUT 之后的百分比阈值。
10. 拍一组保底和一条候选，只改变一个变量。把帧率、快门、光圈、ISO/EI、ND、灯具调光、测光点位和观看变换写进记录；换景别后重新确认焦平面与高光位置。

### 高光优先

<strong>曝光变化档数 = 光圈增加档数 + 快门增加档数 + ISO/EI 增加档数 − ND 档数</strong>

这里的正数表示更多进光。光圈从 T5.6 开到 T2.8 是 +2 档，快门从 1/50 改为 1/100 是 −1 档，ND 1.2 是 −2 档。斑马纹只说明信号达到相机设定阈值，不必然等于所有通道已经不可恢复。

### ISO 是最后一道

若快门和光圈已定，画面仍暗，先检查是否可以补光、提高灯具输出或换到更合适的基准感光度。拉高 ISO 通常先暴露暗部噪声、色偏和压缩问题；它不能替代灯光反差控制，也不能恢复已经被裁切的高光信息。相机菜单里的原生或双原生标注是选择起点，不是免测承诺。

## 场景参数表

下表是起始配方，不是任何机型的逐档实测。T 值、基准感光度和 ND 档位必须按现场镜头与机身说明替换。

| 场景 | 帧率 / 快门起点 | 光圈起点 | ISO/EI 起点 | 灯光或 ND | 回放验证 |
|---|---|---|---|---|---|
| 室内对白，正常运动 | 24fps / 180° / 1/48 | T2.8–T4 | 机身基准值 | 先调灯具，再按测光加 ND | 对话时脸部不过亮，窗和灯具保留纹理 |
| 50Hz 灯光环境 | 25fps / 180° / 1/50 | 按景深 | 机身基准值 | 逐个调光状态测频闪 | 无明暗带、无滚动横带；不够就换快门 |
| 正常速度播放的 60fps 慢动作 | 60fps / 180° / 1/120 | 按景深 | 机身基准值 | 比 24fps 配方少约 1 档进光，按测光补光或加 ND | 正常速度不过拖，逐帧转动不碎 |
| 120fps 运动细节 | 120fps / 180° / 1/240 | T2.8–T4 或按景深 | 机身基准值 | 比 24fps 配方少约 2 档进光，优先保证灯具输出 | 手部和球体边缘可读，无频闪 |
| 低光室内 | 24fps / 1/48 或经运动测试 | T1.4–T2 或镜头上限 | 说明书低噪基准 | 尽量不用 ND；先补脸部和背景 | 100% 回放暗部可接受，色彩不断层 |
| HLG/PQ 或 HDR 交付 | 按项目规格 | 按景深 | 按机身 HDR 模式说明 | 使用对应监看变换，不套 SDR 阈值 | 在目标 HDR 观看链上检查高光与中间调 |

## 完整例子

条件：25fps、180° 快门、50Hz 灯具；50mm 镜头；演员距镜头约 3 米；需要 T2.8 的浅景深；外部校准波形监视在 Rec.709 输出上；项目把该链路的重要高光上限定为 90 IRE。以上是演算示例，不是本次实测。

| 步骤 | 计算或操作 | 结果与决定 |
|---|---|---|
| 1 | 25fps 使用 1/50 秒，拍一段人物转身和手部动作 | 运动与频闪通过后才继续；未通过就换快门或灯具 |
| 2 | 假设反射率测光在 1/50、ISO 800 下建议从 T5.6 开始 | 这是假设的测光建议，不称为现场读数 |
| 3 | 剧情需要 T2.8：T5.6 到 T2.8 增加 2 档进光 | 若保持其他条件，画面比建议亮 2 档 |
| 4 | 加 ND 1.2，减少 2 档：<strong>+2 − 2 = 0</strong> | 演员脸部的曝光与 T5.6、无 ND 的起始建议等价 |
| 5 | 看外部 Rec.709 波形和 90% 斑马设置；窗高光仍超过上限 | ND 同时压暗了脸和窗，不能解决反差，给窗加黑旗或调暗灯具 |
| 6 | 再拍 10 秒，100% 回放脸、窗和暗部 | 脸部可读、窗有纹理、无频闪则锁定；若脸部过暗，优先补光而不是继续收光圈 |

最终参数为 25fps、1/50、T2.8、ISO 800、ND 1.2。改变镜头距离、灯具调光、白平衡或输出变换后要重新测光；若高光与脸部无法同时落入项目范围，应改灯光反差或接受明确的艺术取舍，不能靠继续拉 ISO 掩盖。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 2、180、5、5、3、8 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 高光裁切，脸部有纹理 | 加合适 ND 或降低灯具输出 | 轻微收光圈，但检查景深代价 | 原始波形和回放中重要纹理恢复 |
| 脸部暗，窗仍裁切 | 遮窗、调暗窗灯或加脸部补光 | 接受剪影并确认剧本意图 | 脸部与窗的亮度差缩小，不只是整幅变暗 |
| 运动拖影 | 恢复目标快门，用 ND 或灯光补亮度 | 接受更柔的运动作为风格 | 同段动作按目标速度与慢动作比例回放 |
| 灯光有明暗带 | 测试其他快门或改变调光频率 | 换灯具、整流器或电池供电 | 移动灯具和人物后各拍 10 秒确认 |
| 暗部噪声重 | 补光或换基准感光度 | 降低后期亮度要求并检查交付 | 同构图、同增益的 100% 回放对比 |
| 回放亮度跳 | 锁定自动曝光、补偿和灯具输出 | 使用手动灯具并做标记 | 连续两条同方向动作的波形中点稳定 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 斑马纹铺满白墙和白衬衫 | 阈值按反射率触发，不代表所有通道已裁切 | 看原始 RGB 波形并回放；按重要纹理设阈值 |
| log 画面很平，LUT 预览却爆 | 把监看 LUT 后的显示当成了录制信号 | 关闭或切换 LUT，按对应曲线读原始波形 |
| 加 ND 后窗仍爆、脸更暗 | 场景反差超过当前可容纳范围 | 遮窗或调暗高光源，再补脸，不继续叠 ND |
| 换快门后运动正常了，却出现频闪 | 快门与灯具调光频率发生干涉 | 按灯具规格测试快门，必要时换灯或供电 |
| 高 ISO 没救回死白 | 高光通道已经裁切，ISO 不是时间回退 | 降曝光、加 ND 或控制灯具；重新拍摄 |
| 两条镜头一条亮一条暗 | 自动曝光或 ND 被触碰，记录缺少复位步骤 | 关闭自动曝光，按记录复位并拍参考帧 |

## 验收清单

- [ ] 帧率、快门、录制模式、白平衡和监看变换已记录。
- [ ] 测光点位、入射或反射率方式、灰卡位置与距离可复核。
- [ ] 重要高光在目标观看链路中保留纹理，未只看机身屏幕。
- [ ] 人物运动与灯光频闪已在真实动作和调光状态下测试。
- [ ] 景深符合镜头设计，ND 与光圈的选择没有牺牲叙事重点。
- [ ] ISO/EI 来自该模式说明并有同条件噪声判断，不是默认“拉满”。
- [ ] 10 秒带动作素材已回放，保底与候选只改变一个变量。
- [ ] 换镜头、机位或灯光后重新测光，并更新记录。

## 可复用产出

<a href="../../assets/templates/exposure-record.zh.md" download>下载曝光测光与参数记录模板（Markdown）</a>

模板包含观看链路、三处测光、场景参数、档数计算、频闪测试和回放结论。每场拍摄复制一份，换镜头或换灯光时新增一行，不覆盖旧条件。

## 边界

- 本页没有进行本次改版要求的相机或灯光逐档实测；场景表和例子是基于公开控制方式与曝光算术的起始方案，不是样片结论。
- Sony FX6 资料只用于核对机身控制与 ND 等公开规格；不用于验证本页的假设测光数、90 IRE 项目阈值、噪声表现或所有固件菜单。
- 180 度快门是常见起点，不是唯一自然运动标准；快门角度还受灯具频率、传感器读出和导演风格影响。
- 斑马纹、假色和波形阈值依机型、曲线、LUT 与输出位置变化；Log、HLG、PQ 与 SDR 不能共用一套 IRE 判断。
- 原生或双原生 ISO 的数值与噪声特性依机型和录制模式变化；EI 与实际增益、后期推拉的关系需按说明书确认。
- 最终以项目指定的目标设备、观看环境、母版曲线和交付规格验收，不以未校准的监视器亮度验收。

> 意图分工：本页负责「曝光三角：先把高光保住」的现场曝光细节；同集群先读 [ND 计算器：换滤镜不靠猜](https://tools.tvcn.org/article/nd-calculate/) 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->





<figure class="article-photo" data-media-id="photo-shoot-barrandov-studios-prag-steinhaufenatrappe-von-hinten" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-barrandov-studios-prag-steinhaufenatrappe-von-hinten-400.webp 640w, /assets/media/derived/photo-shoot-barrandov-studios-prag-steinhaufenatrappe-von-hinten-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-barrandov-studios-prag-steinhaufenatrappe-von-hinten-800.webp" alt="曝光三角：先把高光保住 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：曝光三角：先把高光保住。 <span class="media-credit">摄影：IgorCalzone1 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-barrandov-studios-prag-kulisse-altes-h-uschen-m-rz-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-barrandov-studios-prag-kulisse-altes-h-uschen-m-rz-2-400.webp 640w, /assets/media/derived/photo-shoot-barrandov-studios-prag-kulisse-altes-h-uschen-m-rz-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-barrandov-studios-prag-kulisse-altes-h-uschen-m-rz-2-800.webp" alt="曝光三角：先把高光保住 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：曝光三角：先把高光保住。 <span class="media-credit">摄影：IgorCalzone1 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [第一次当导演：先保表演，再保机位](https://story.tvcn.org/article/directing-debut/)，下游读 [材质：粗糙度与高光](https://animation.tvcn.org/article/materials/)，横向读 [伪色：一眼看高光](https://shoot.tvcn.org/article/false-color/)。

## 参考与延伸阅读

- [S53] [Sony：FX6 产品规格](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — 2026-11-28 复核。用于核对 FX6 机身控制、内置 ND 与感光度等公开规格；具体菜单路径以随机固件说明书为准。该页不验证本页的假设测光数、项目阈值、噪声表现或曝光算术示例。 · 无公开快照（2026-12-16 查询）
- 参数边界：场景参数表是起始配方，不是品牌推荐值或 TVCN 实测值；使用前需在实际镜头、灯光、录制模式和目标观看链上重测。

<!-- SOURCES_END -->

