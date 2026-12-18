---
id: animation.2d.2d-animation
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.2d.2d-animation
translation_status: source
title: "2D 动画：关键帧、Breakdown、循环"
summary: "先用五个关键姿势讲清动作，再用 breakdown 改变加速度，最后补中间画和分层延迟；附 48 帧构造例子与可下载记录表。"
slug: 2d-animation
aliases: [2d-animation]
canonical_site: animation
canonical_path: /article/2d-animation/
status: published
difficulty: beginner
stage: animate
format: short-film
tools: []
authors: ["TVCN 动画组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/2d-animation.svg
diagram_alt: "2D 动画先由五个关键姿势确定起点、转折和终点，再加入 breakdown 控制加速与减速，随后补中间画；循环还要单独检查末帧到首帧的接缝。"
diagram_caption: "先看上方关键姿势能否静音讲清动作；能讲清才进入 breakdown 和中间画。右侧循环接缝必须单独播放验证，不能靠相邻静帧看起来相似就判定通过。图中为 TVCN 原创流程示意，不是软件截图。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.2d.2d-camera, animation.2d.2d-compositing, formats.brand.brand-film]
depth: deep
deep_minutes: 10
sources:
- S63
- S62
- S59
test_context: "复核方式：对照 Toon Boom、Blender 与 After Effects 公开文档核对术语，并用构造帧表检查流程可执行性；未声明完成软件性能、客户项目或真实镜头实测。"
known_failures: "常见失败：关键姿势读不清、breakdown 只补距离不改变速度、分层同步造成贴纸感、循环末帧速度与首帧不连续、导出帧率解释错误。"
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="2d-animation-core">
  <img src="/images/diagrams/zh/2d-animation.svg" width="1280" height="720" alt="2D 动画先由五个关键姿势确定起点、转折和终点，再加入 breakdown 控制加速与减速，随后补中间画；循环还要单独检查末帧到首帧的接缝。">
  <figcaption>先看上方关键姿势能否静音讲清动作；能讲清才进入 breakdown 和中间画。右侧循环接缝必须单独播放验证，不能靠相邻静帧看起来相似就判定通过。图中为 TVCN 原创流程示意，不是软件截图。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="animation-walk-core">
  <img src="/images/diagrams/zh/animation-walk.svg" width="1280" height="720" alt="2D 动画关键姿势与走路循环接触帧的对照示意图。">
  <figcaption>对照<a href="https://animation.tvcn.org/article/animation-walk/">走路循环</a>的接触帧：看“关键姿势能否静音讲清动作”之外，还要比末帧到首帧的接缝速度是否连续；相邻静帧相像不算通过。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 任务与结论

任务是做出一个别人能静音看懂的动作，并留下可复用的姿势、帧号和分层记录。结论是：先画五个关键姿势，确定起点、预备、转折、跟随和结束；再加入 breakdown 控制加速与减速；只有关键姿势成立，才补中间画。循环不是复制一段动画，而是让最后一帧的速度、重心和形变合理回到第一帧。

判断顺序只有两步：静音看关键姿势能否讲清动作；能讲清才进入 breakdown 和中间画。若看不懂，先改关键姿势，不要用更多张数掩盖。最终交付应包含动作测试、帧表、循环接缝检查和失败修复记录。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 动作目的 | 分镜、台词或镜头 brief：角色要拿到什么、避开什么 | 只写“动一下”，没有起点和结果 |
| 交付帧率与帧范围 | 镜头表、动画预设和下游剪辑规范 | 用预览帧率代替交付帧率 |
| 关键姿势 | 参考视频、角色设定、重心和接触点标注 | 把等距中间画当作关键姿势 |
| 分层方案 | 角色层、道具层、背景层和头发衣服层清单 | 所有元素绑在同一时间点上 |
| 循环边界 | 循环镜头说明、首帧姿态和末帧速度要求 | 要求首末帧图像完全相同 |
| 审查条件 | 目标播放器、实际交付尺寸和静音审查环境 | 只在作者工作站放大看单张 |

适合二维角色、道具和图形动作的初学者。执行者需要能逐帧播放、显示帧号、复制图层并导出图像序列。本文不解决绑定故障、三维角色动画或复杂穿帮修复；遇到这些问题应转入相应管线。

## 怎么做

### 关键帧

1. 写一句动作意图，例如“右手把卡片推过桌沿并停住”。一句话必须包含动作对象和结束状态。
2. 先画起点、预备、转折、跟随、结束五个姿势。转折姿势优先标出接触点、重心投影和视线方向。
3. 把五张只按计划帧号播放，不补中间画。请另一位观看者说出角色做了什么；说不出具体动作就回到姿势修改。

关键帧是信息的采样点，不是五张精美插画。预备姿势说明力量从哪里来，转折姿势说明什么碰到了什么，跟随姿势说明力停了以后身体还在怎样运动。

### Breakdown

1. 在相邻关键姿势之间选择速度变化最大的位置，先放一张 breakdown；不要机械地放在时间中点。
2. 只改变一个主要变量，例如重心高度、手臂角度或道具位置。播放前后两版，确认加速或减速确实改变。
3. 静音检查动作是否出现意外停顿、跳变或透视漂移；有问题就移动 breakdown 的帧号或重画姿势。

breakdown 是“决定怎样经过”的姿势，不是“填满距离”的姿势。两张关键姿势之间可以没有 breakdown，也可以有多张；数量由速度变化决定。

### 循环

1. 先定义循环单位：一个完整脚步、一次呼吸或一轮机械运动。不要把任意片段首尾相接称为循环。
2. 单独播放末帧到首帧的过渡，比较速度方向、重心高度、形变方向和图层延迟。
3. 找到跳变后，先修末帧或紧邻首帧的姿势，再补全段；不要同时改帧率、姿势和图层延迟。

循环允许姿态不同，但必须保持运动状态连续。脚底接触类循环还要固定地面参考；原地踏步不等于角色在空间中前进。

### 分层与延迟

1. 先让身体和主动道具按时序运动，再给头发、衣服和挂饰加延迟。延迟用帧数记录，不写“稍微晚一点”。
2. 在转折帧和停止帧检查次级图层是否穿过身体或道具。若穿插，先改路径或层级，不把图层隐藏了事。

这样排序是为了先解决“动作是什么”，再解决“怎样经过”，最后解决“看起来是否属于同一个角色”。反过来先修细节，通常会在节奏改变后全部返工。

## 完整例子

构造演练说明：以下姿势、像素位移和帧号用于演示方法，不是客户镜头，也不是绘画速度或软件性能实测。

条件：角色坐在桌前，用右手把卡片从桌面中间推过桌沿并停住；24 fps，48 帧，1920 × 1080；身体、右臂、卡片、头发四层；只测试动作，不做最终上色。桌面右沿在画面 x=214；卡片右边缘在 f17 接触桌沿，最终停在 x=222，越过桌沿 8 个单位。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1. 定范围 | 2 秒 × 24 fps | 48 帧，帧号 1–48 |
| 2. 画五个关键姿势 | f1 起始、f9 预备、f17 接触、f29 跟随、f48 结束 | 五张姿势能静音读出“推卡片并停住” |
| 3. 标关键位置 | 卡片右边缘 x：120、96、214、222、222 | 预备后退，f17 接触桌沿，随后越过并停住 |
| 4. 加 breakdown | f5 x=108；f13 x=154；f23 x=218；f39 x=222 | 启动和加速明显，接触后快速停住 |
| 5. 补中间画 | 保持 f1、f9、f17、f29、f48 不动，只补其余帧 | 48 帧序列没有跳帧或重复帧 |
| 6. 加分层延迟 | 头发在 f17、f19 各晚 1 帧跟随；右臂不延迟 | 主动手臂先动，头发后到，记录为明确帧数 |
| 7. 做接缝检查 | 本段不是循环，只检查 f47→f48 的停止 | 末段速度下降，卡片稳定停在 x=222，没有继续越界 |

最终决定：五张关键姿势未通过静音测试前，不进入补画和上色。若桌沿位置、角色意图或交付帧率改变，关键帧号和 breakdown 都要重排；仅仅改导出设置不能修复已经错误的动作时间。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 24、48、1920、1080、214、7 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 三张关键姿势就读不懂动作 | 重画起点、转折和终点 | 增加一张接触或反应姿势 | 观看者不看字幕复述动作 |
| 中间画很顺但没有重量 | 移动或重画 breakdown | 调整关键姿势的重心高度 | A/B 只比较速度变化 |
| 手臂到了，头发同时到 | 给头发增加 1–2 帧延迟 | 减少头发层的关键帧数量 | 逐帧比较转折前后 |
| 循环接缝跳一下 | 修末帧速度与首帧姿态 | 延长或缩短循环单位 | 连续播放接缝至少三次 |
| 脚底接触时滑动 | 固定地面并锁接触点 | 改为原地循环并移除背景位移 | 叠加地面参考线看接触帧 |
| 预览正常，成片节奏变了 | 核对序列帧率和下游解释 | 重新导出带帧号测试段 | 比较总帧数与首末帧时间 |
| 细节完成后又要改节奏 | 保留关键姿势版本，重排时间 | 用新版本做局部动作替换 | 对照旧帧表确认受影响范围 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 每张都好看，连播却像滑步 | 关键姿势没有交代重心和接触点 | 重画接触姿势，标出支撑脚和重心投影后再补画 |
| 动作匀速，没有加速感 | breakdown 被放在等距位置，只填充距离 | 把 breakdown 移向速度变化最大处，并改变姿态而非只改坐标 |
| 抬手时头发和手臂一起启动 | 次级图层没有延迟记录 | 给头发写晚 1–2 帧的明确偏移，并复测转折帧 |
| 循环每次接缝都顿一下 | 末帧速度仍朝循环外，或首帧姿态不匹配 | 修末帧速度方向与首帧重心，再连续播放接缝 |
| 原地走路却像漂移 | 地面、背景和角色没有共享空间参考 | 固定地面层，只让角色相对地面循环 |
| 增加中间画后轮廓闪烁 | 线稿重心、比例或图层基准每帧都在变 | 回到关键姿势统一基准，只在必要层补形状变化 |
| 48 帧文件播放不足 2 秒 | 下游把序列解释成另一帧率 | 保持 48 帧不变，按 24 fps 重新解释并核对首末帧 |

## 验收清单

- [ ] 动作意图能写成一句话，包含对象和结束状态。
- [ ] 五个关键姿势已通过静音复述测试。
- [ ] 每张 breakdown 都改变了可观察的速度或重心变化。
- [ ] 中间画没有跳帧、重复帧和意外的轮廓闪烁。
- [ ] 头发、衣服等次级图层有明确延迟帧数。
- [ ] 循环的末帧到首帧连续播放三次没有跳变。
- [ ] 接触类动作没有相对地面滑动。
- [ ] 导出序列的帧率、总帧数和首末帧已在下游核对。
- [ ] 下载记录表已填写姿势、帧号、失败修复和验收条件。

## 可复用产出

[下载 2D 动画动作与循环记录表（Markdown）](../../assets/templates/2d-animation-record.zh.md)。模板包含动作条件、关键姿势、breakdown、分层延迟、循环接缝、A/B 看片和修复记录；每个动作或循环复制一份，修复后另写复测结果。

## 边界

- 五个关键姿势是便于入门的构造起点，不是所有动作都必须使用五张；复杂接触或方向改变可以增加关键姿势。
- 48 帧来自 2 秒 × 24 fps 的算术。姿势坐标用于说明流程，不构成物理仿真、客户案例或绘画效率数据。
- 1–2 帧延迟是次级图层的调试起点，不是固定审美规则；最终由角色重量、材料和镜头尺度决定。
- 循环长度必须服从动作与交付规格。12 fps 或 24 fps 都不是所有二维动画的通用答案。
- 关键姿势审查不能替代导演对表演、设计和镜头目的的批准；最终以目标帧率、目标播放器和交付规范验收。
- Toon Boom、Blender 和 After Effects 的文档用于核对软件术语与操作入口，不证明本文构造动作的审美结果。

## 继续往下：给已经在拍的人

进入制作后，把动作记录与镜头条件一起交接。需要摄影机和 multiplane 时读 [2D 运镜：pan 与 multiplane](https://animation.tvcn.org/article/2d-camera/)；需要把角色、背景与光合成时读 [2D 合成：背景、前景、光](https://animation.tvcn.org/article/2d-compositing/)；需要把动作服务于一句话时读 [品牌片：先让人相信一句话](https://formats.tvcn.org/article/brand-film/)。

要判断这套动作在动画史里解决什么问题，先读 [动画史：从赛璐珞到 3D](https://context.tvcn.org/article/animation-history/)。

## 参考与延伸阅读

公开文档用于核对关键帧、绘制、图层和输出术语；它们不规定某个动作必须使用多少张画。逐段用途、访问记录和不适用结论见下方来源与方法说明。

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-polar-bear-animation-cartoon-sprite-3d-animation-fro" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-polar-bear-animation-cartoon-sprite-3d-animation-fro-400.webp 640w, /assets/media/derived/photo-animation-polar-bear-animation-cartoon-sprite-3d-animation-fro-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-polar-bear-animation-cartoon-sprite-3d-animation-fro-800.webp" alt="2D 动画：关键帧、Breakdown、循环 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：2D 动画：关键帧、Breakdown、循环。 <span class="media-credit">摄影：Kurt Kaiser · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-motion-capture" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-motion-capture-400.webp 640w, /assets/media/derived/photo-animation-motion-capture-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-motion-capture-800.webp" alt="2D 动画：关键帧、Breakdown、循环 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：2D 动画：关键帧、Breakdown、循环。 <span class="media-credit">摄影：Apple arts studios-motion capture · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S63] [Toon Boom 官方文档](https://docs.toonboom.com/)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于核对二维绘制、关键帧、时间线和图层术语；不把文档当作关键姿势数量、循环长度或表演审美标准，具体菜单以项目锁定版本为准。 · 无公开快照（2026-12-16 查询）
- [S62] [Blender 官方手册](https://docs.blender.org/manual/en/latest/)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于交叉核对关键帧、插值和图像序列相关概念；不证明本文帧表的艺术效果，也不代表所有软件采用相同工作流。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于核对数字关键帧、图层时序与下游输出检查；不支撑手绘 breakdown 的绘制规则或本文的延迟帧数。 · [存档快照](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

方法说明：本文的五姿势流程、分层延迟和记录字段是 TVCN 的可复用构造演练，未统计客户项目或拍摄次数，不声称来自某一真实镜头。帧数、坐标和验收步骤应按实际项目重新计算和审查。

<!-- SOURCES_END -->

