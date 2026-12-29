---
id: animation.2d.animation-walk
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.2d.animation-walk
translation_status: source
title: 走路循环：脚落地那一下
summary: "用接触、下沉、经过、上升四组关键姿势建立重心，再锁支撑脚、补中间画并检查循环接缝；附 32 帧构造例子、决策表与可下载记录表。"
slug: animation-walk
aliases: [animation-walk, 走路循环, walk cycle]
canonical_site: animation
canonical_path: /article/animation-walk/
status: published
difficulty: beginner
stage: post
format: animation
tools: []
authors: ["TVCN 动画组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/animation-walk.svg
diagram_alt: "走路循环由接触、下沉、经过、上升四组姿势组成半步，左右各重复一次；支撑脚在接触后保持世界坐标不动，重心先下降再上升，末帧到首帧还要单独检查速度与接缝。"
diagram_caption: "先看支撑脚标记是否始终钉在同一世界坐标，再看重心轨迹是否有低点与高点。四组关键姿势不过关时不要补中间画；接缝必须连续播放，不能只比较首尾静帧。图中为 TVCN 原创动作示意，不是动作捕捉数据。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.principles.anticipation, animation.stop-motion.armature, formats.documentary.documentary-template]
depth: deep
deep_minutes: 8
sources:
- S63
- S62
- S59
test_context: "复核方式：对照 Toon Boom、Blender 与 After Effects 公开文档核对时间线、关键帧、图层和图像序列术语，并用 32 帧构造帧表检查流程可执行性；未声明完成真实演员步态、动作捕捉或客户镜头实测。"
known_failures: "常见失败：支撑脚世界坐标漂移、四组姿势没有重心起伏、手脚同拍、循环末帧速度与首帧不连续、脚掌滚动生硬、图层注册变化造成轮廓闪烁。"
verified: 2026-11-22
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="animation-walk-core">
  <img src="/images/diagrams/zh/animation-walk.svg" width="1280" height="720" alt="走路循环由接触、下沉、经过、上升四组姿势组成半步，左右各重复一次；支撑脚在接触后保持世界坐标不动，重心先下降再上升，末帧到首帧还要单独检查速度与接缝。">
  <figcaption>先看支撑脚标记是否始终钉在同一世界坐标，再看重心轨迹是否有低点与高点。四组关键姿势不过关时不要补中间画；接缝必须连续播放，不能只比较首尾静帧。图中为 TVCN 原创动作示意，不是动作捕捉数据。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="animation-timing-core">
  <img src="/images/diagrams/zh/animation-timing.svg" width="1280" height="720" alt="走路循环接触帧与两条时间轨的对照示意图。">
  <figcaption>对照<a href="https://learn.tvcn.org/article/animation-timing/">动画时间感</a>的两条时间轨：看“接触帧前后采样是否变密”，再回到本页脚掌落地那一帧；匀速铺满整步会让重量消失。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 任务与结论

任务是做出一个支撑关系清楚、重心有起伏、循环接缝不跳的走路单元，并留下可复查的姿势、帧号、脚底坐标和分层记录。结论是：先画接触、下沉、经过、上升四组关键姿势，确定每一步的支撑与重心；再锁支撑脚的世界坐标，补中间画，最后处理手臂、头部和衣物的延迟。

不要从等距中间画开始。四组关键姿势读不出重量，补得越多只会让滑步更均匀。循环也不是把首尾静帧强行画成一样，而是让最后一帧的速度方向、重心高度、脚底接触和图层延迟能够合理进入第一帧。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 走路目的与性格 | 分镜、角色表演说明、台词和动作参考 | 只写“走起来”，没有方向和情绪 |
| 交付帧率与总帧数 | 镜头表、动画预设和下游剪辑规范 | 用预览帧率决定循环长度 |
| 原地循环或空间前进 | 镜头说明、背景移动方案和摄影机是否跟随 | 角色原地踏步，背景却静止，看起来像漂移 |
| 角色比例与脚长 | 角色设定、统一模型或姿势模板 | 每帧临时改脚长和骨盆高度 |
| 地面与摄影机 | 场景地面、摄影机角度和移动路径 | 跟随摄影机与固定摄影机混用同一坐标判断 |
| 分层与延迟 | 腿、骨盆、胸腔、手臂、头和衣物层清单 | 所有层在同一帧启动 |
| 循环边界 | 完整步态单位、首帧姿态和末帧速度要求 | 要求首末帧图像完全相同 |
| 审查条件 | 目标播放器、实际尺寸、帧号显示和静音环境 | 只在工作站放大看单张关键帧 |

适合有基本角色设定和逐帧播放能力的二维或绑定角色动画。执行者需要显示帧号、叠加参考线、复制图层并导出循环。本文不解决抓取、奔跑、复杂地形或真实步态医学分析；这些任务需要不同的接触模型和参考。

## 怎么做

### 1. 定循环单位与空间参考

1. 写清这是一次完整左右步态、一段空间前进，还是带特殊情绪的变体。
2. 固定地面参考。若角色前进而摄影机不跟随，就记录脚底世界坐标；若摄影机跟随，就单独记录摄影机位移。
3. 根据交付帧率安排四组姿势的帧号，先做时间预算，不先画精美中间画。
4. 明确首帧是哪种脚接触，以及播放到末帧后下一步由哪只脚承接。

空间参考先于姿势。没有统一坐标，就无法判断脚是真的钉住，还是整个人和地面一起在移动。

### 2. 画四组关键姿势

1. 接触：前脚脚跟先落地，后脚脚尖仍接触地面，记录两只脚的位置。
2. 下沉：重心到最低点，支撑腿开始承重，骨盆和胸腔一起下降。
3. 经过：支撑腿在身体下方接近直立，另一条腿向前摆动，记录重心投影。
4. 上升：身体到最高点，准备把重量交给下一步；不要把它画成完全悬空。
5. 左右各重复一次，形成完整循环，再用骨盆高度曲线检查两次起伏是否一致。

### 走路四个姿势：接触、下沉、经过、上升

四组姿势构成半步，不是全部动画。每张都要同时说清三件事：哪只脚承重、重心投影在哪里、下一步往哪只脚转移。先只播放这八张，静音看步态；读不出重量就改姿势，不进入补画。

### 3. 锁支撑脚，再让身体过去

1. 在脚跟着地帧标记接触点，保存该脚在接触区间内的世界坐标。
2. 让骨盆和胸腔越过支撑脚，不带着脚一起平移。逐帧叠加接触点参考线检查漂移。
3. 单独做脚跟接触、脚掌过渡、脚尖离地三个状态，避免整只脚平拍地面。
4. 支撑脚切换时，检查新脚是否先落地再接走重量；两只脚同时离开地面会变成跳跃。

锁脚不是锁整条腿。骨盆可以上下和侧移，脚踝与膝可以吸收重量，但已承重的脚底不能无故漂移。

### 4. 补中间画与次级延迟

1. 保持八张关键姿势不动，按重心曲线和步幅补中间画，优先处理支撑切换和最低点。
2. 手臂与同侧腿反向，先比腿晚 1–2 帧作为调试起点；头部可比胸腔再晚 1 帧。
3. 衣服、头发和挂饰在转折与停止帧单独检查，记录偏移帧数，不写“稍微晚一点”。
4. 每次只改一种问题：脚滑先改接触，机械感先改延迟，接缝先改末帧速度。

这样排序是为了先建立可被观看者读出的支撑关系，再增加细节。细节提前完成，会在修改时间或脚位时全部返工。

### 5. 检查循环接缝与下游解释

1. 单独连续播放末帧到首帧至少三次，比较速度方向、骨盆高度、脚底接触和图层延迟。
2. 用帧号核对总帧数、循环时长和实际交付帧率，避免下游把序列解释成另一速度。
3. 分别静音看动作、开声音看节奏；需要脚步音时，接触帧必须与重音位置一致。
4. 保存修复前后两个版本，并记录改变了哪一帧、哪个变量和复测范围。

## 完整例子

演练说明：以下姿势、坐标和帧号用于演示方法，不是真实演员步态、动作捕捉数据或客户镜头。

设定：侧视角色走路，24 fps，32 帧完成一次左右步态，1920 × 1080；摄影机固定，地面使用世界坐标；一个完整循环角色前进 160 个单位，脚长为 80 个单位。左接触在 f1，左下 f5、经过 f9、上升 f13；右接触在 f17，右下 f21、经过 f25、上升 f29；f33 在播放时返回与 f1 相同的相对姿态，但不作为导出帧重复。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1. 算时长 | 32 帧 ÷ 24 fps | 每循环约 1.333 秒 |
| 2. 排八张关键姿势 | f1、5、9、13、17、21、25、29 | 四组姿势左右各一次，顺序连续 |
| 3. 标支撑脚世界坐标 | 左脚 x=80，f1–f16 保持；右脚 x=160，f17–f32 保持 | 支撑期脚底标记不漂移 |
| 4. 画重心轨迹 | f5 与 f21 为 y=572；f13 与 f29 为 y=556 | 每步有 16 个单位的下降与上升 |
| 5. 补中间画 | 保持八张关键姿势，补支撑切换与最低点附近帧 | 32 帧没有缺帧、重复帧和脚底突跳 |
| 6. 加次级延迟 | 手臂晚 2 帧，头相对胸腔晚 1 帧 | 手脚不同拍，延迟有明确帧数 |
| 7. 查接缝与解释 | 连续播放 f32→f1 三次，核对 32 帧按 24 fps 播放 | 接缝速度与骨盆高度连续，循环约 1.333 秒 |

最终决定：八张关键姿势没有先通过支撑与重心检查前，不补衣物和头发。若角色设定改为大步或跑步，步幅、接触区间、四组姿势时间和总帧数都要重排；仅改播放速度不能修复脚滑。

## 怎么选

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 四张关键姿势就像滑步 | 重画接触与下沉，标重心投影 | 缩短步幅并增加支撑停留 | 叠加脚底世界坐标逐帧看 |
| 中间画很顺但没有重量 | 加深下沉或调整经过姿势 | 在最低点附近增加一张 breakdown | A/B 只比较骨盆高度曲线 |
| 脚跟着地但整脚拍下去 | 拆开脚跟、脚掌、脚尖三个状态 | 减少接触帧速度并增加脚踝转动 | 逐帧检查脚底与地面夹角 |
| 手脚同时摆动 | 手臂晚 1–2 帧并反向摆动 | 减少手臂关键帧，只保留转折与回摆 | 比较同侧腿和手臂到达帧 |
| 像原地踏步，却又向后漂 | 固定世界坐标，明确摄影机是否跟随 | 让背景按一个循环单元位移 | 对照角色、地面和摄影机三条轨迹 |
| 循环每次接缝都顿一下 | 修末帧速度与首帧骨盆高度 | 延长或缩短完整步态单位 | 连续播放接缝至少三次 |
| 预览正常，成片速度变了 | 核对序列帧率和下游解释 | 重导带帧号短循环 | 比较总帧数与播放时长 |
| 衣服让轮廓闪烁 | 统一图层注册，只改必要路径 | 减少次级层关键帧并重新对位 | 遮住身体只看衣物层播放 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 每张都好看，连播却像冰上滑步 | 支撑脚没有固定世界坐标，身体和脚一起平移 | 从接触帧锁脚底标记，让骨盆越过脚，再补中间画 |
| 腿的动作正确，人物仍像漂浮 | 四组姿势没有交代重心下降与支撑腿承重 | 重画下沉和经过，标出重心投影后再补画 |
| 动作匀速，没有落地重量 | 最低点没有停顿，中间画等距填满时间 | 在最低点附近加 breakdown 或调整间距，不只增加张数 |
| 同手同脚，看起来像机械木偶 | 手臂与腿同帧、同相位到达 | 手臂反向摆动并晚 1–2 帧，头部再增加延迟 |
| 循环接缝每次跳一下 | 末帧速度仍指向循环外，或首帧骨盆高度不匹配 | 修末帧速度和首帧重心，再连续播放接缝 |
| 脚底位置没滑，脚掌却突然翻面 | 脚跟、脚掌、脚尖没有连续滚动状态 | 重画脚踝过渡，检查接触点从后跟移到前掌 |
| 加衣服后轮廓不断闪烁 | 图层注册、比例或基准每帧变化 | 回到关键姿势统一注册，只在必要层修改形状 |
| 32 帧循环播放不足约 1.333 秒 | 下游把 24 fps 序列解释成其他帧率 | 保持总帧数，按 24 fps 重新解释并核对首末帧时间 |

## 验收清单

- [ ] 循环单位、走路目的、原地或空间前进方式已经写清。
- [ ] 接触、下沉、经过、上升四组姿势左右各一次，共八张关键姿势。
- [ ] 每张关键姿势都能指出支撑脚、重心投影和下一步承重脚。
- [ ] 支撑脚在接触区间内保持同一世界坐标，没有无原因漂移。
- [ ] 骨盆每步都有明确低点与高点，重心投影没有长期落在支撑脚外。
- [ ] 脚跟、脚掌、脚尖的接触与离地状态连续。
- [ ] 手臂反向且晚于腿，头部和衣物延迟有明确帧数。
- [ ] 末帧到首帧连续播放三次没有速度、高度或接触跳变。
- [ ] 总帧数、交付帧率和循环时长在下游核对。
- [ ] 下载记录表已填写姿势、帧号、脚底坐标、失败修复和验收结果。

## 可复用产出

[下载 走路循环姿势、脚底与接缝记录表（Markdown）](../../assets/templates/animation-walk-record.zh.md)。模板包含循环条件、八张关键姿势、支撑脚世界坐标、重心轨迹、中间画、分层延迟、接缝检查、失败修复和验收；每个循环或变体复制一份。

## 边界

- 四组姿势是便于检查和交接的构造起点，不是所有角色都必须只画八张；复杂脚部滚动、服装或特殊步态可以增加关键姿势。
- 32 帧来自本演练的帧预算，不是所有走路的通用长度。交付帧率、角色比例、步幅和镜头目的都会改变循环。
- 160 单位步幅、80 单位脚长和 16 单位重心起伏只用于说明坐标关系，不是人体测量、物理仿真或动作捕捉结果。
- 手臂晚 1–2 帧、头部晚 1 帧是调试起点，不是固定审美规则；最终由角色重量、材料和镜头尺度决定。
- 本文不分析真实步态医学或运动损伤，也不替代导演对表演和角色性格的批准。
- 官方文档只核对软件术语，不证明本文构造循环的审美结果。最终以目标帧率、播放器、画面尺寸和交付规范验收。

## 继续往下：给已经在拍的人

把循环记录与动作预备和角色骨架一起交接。需要让观众预判方向时读 [预备动作：让观众先知道](https://learn.tvcn.org/article/anticipation/)；需要先验证人偶或绑定能否站立与承重时读 [人偶骨架：能站住才能演](https://learn.tvcn.org/article/armature/)；需要让走路服务于人物、事件和变化时读 [纪录模板：一个人、一件事、一个变化](https://learn.tvcn.org/article/documentary-template/)。

<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-animation-3d-medical-animation-of-lumbosacral-plaxus" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-3d-medical-animation-of-lumbosacral-plaxus-400.webp 640w, /assets/media/derived/photo-animation-3d-medical-animation-of-lumbosacral-plaxus-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-3d-medical-animation-of-lumbosacral-plaxus-800.webp" alt="走路循环：脚落地那一下 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：走路循环：脚落地那一下。 <span class="media-credit">摄影：https://www.scientificanimations.com · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-21" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-21-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-21-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-21-800.webp" alt="走路循环：脚落地那一下 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：走路循环：脚落地那一下。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S63] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company)。访问日期：2026-11-26（2026-11-28 复核用途映射）。用于核对二维时间线、关键帧、绘制和图层术语；不规定走路必须使用多少张画，也不证明本文循环的表演结果。
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/)。访问日期：2026-11-26（2026-11-28 复核用途映射）。用于交叉核对关键帧、插值、绑定和图像序列概念；不把软件操作当作步态审美或人体测量标准。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html)。访问日期：2026-11-26（2026-11-28 复核用途映射）。用于核对图层时序、图像序列和下游输出检查；不支撑本文的延迟帧数或脚底坐标，也不替代目标播放器测试。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
