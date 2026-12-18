---
id: post.vfx.vfx-composite
site: post
type: article
lang: zh
route_role: core
translation_key: post.vfx.vfx-composite
translation_status: source
title: 合成验收卡：先同光，再修边
summary: 用一张验收卡完成两层合成：先锁曝光和色彩转换，再对主光方向、软硬与接触阴影，最后按交付帧率和实际放大比例检查边缘。
slug: vfx-composite
aliases: [vfx-composite, 合成, 抠像]
canonical_site: post
canonical_path: /article/vfx-composite/
status: published
difficulty: intermediate
stage: post
format: short-film
tools: []
authors: ["TVCN 后期组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/vfx-composite.svg
diagram_alt: "合成验收流程：先统一曝光与色彩转换，再核对主光方向、软硬、接触阴影，通过后才修边缘"
diagram_caption: "先判断两层是否同光，再判断遮罩是否可用；方向、软硬或接触关系不成立时，回到该层修复，不用羽化掩盖。TVCN 原创示意，不是实拍。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S73, S106, S110]
related: [post.delivery.archive, post.assets.archive-reuse, shoot.camera.composition]
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="vfx-composite-core">
  <img src="/images/diagrams/zh/vfx-composite.svg" width="1280" height="720" alt="合成验收流程：先统一曝光与色彩转换，再核对主光方向、软硬、接触阴影，通过后才修边缘">
  <figcaption>图中是一条单向验收链：前三项决定两层是否属于同一场景，边缘检查只在前三项通过后进入。任一项失败就退回对应层，不继续用羽化遮掩。图中为 TVCN 原创示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-vfx-composite-deep-check">
  <img src="/images/diagrams/zh/post-vfx-composite-check-zh.svg" width="1280" height="720" alt="合成验收卡：先同光，再修边 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：固定观看条件；隔离两层。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

把前景放进背景后，先别修边缘。按“曝光与色彩转换 → 主光方向 → 软硬 → 接触阴影 → 动态边缘”的顺序验收，失败项决定回到哪一层处理。前景比背景亮一档是调光问题，不是遮罩问题；脚底没有接触阴影是空间关系问题，也不是遮罩问题。

先剪一段包含转身、遮挡和高光运动的短测试，按最终交付帧率和实际放大比例观看。测试通过后再铺满整段，能避免把错误复制到所有帧。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 背景板与前景板的色彩空间、位深、范围已确认 | 素材元数据、摄影机报告、交接单 | 把 Rec.709 与 Log 素材直接叠在一起比较 |
| 合成结果有明确的观看变换 | 项目色彩管理设置、交付规范 | 在显示 LUT 开关不同的两个窗口里判断颜色 |
| 人物或产品与背景表面有明确接触点 | 分镜、无人物背景板、动作设计 | 没有支撑面却继续加一圈黑边 |
| 主光方向能从亮面与投影共同判断 | 背景中的窗、灯、地面阴影 | 只看人物一侧亮，忽略背景投影方向 |
| 有可重复播放的短测试段 | 时间线、代理或最终分辨率 | 只看暂停帧，漏掉运动中的遮罩破裂 |
| 反射表面需要保留环境信息 | 材质参考、灯光设计 | 给所有表面统一叠同一种暖色反射 |

适合短片、广告和社交视频的日常二层合成。使用者应能操作遮罩、一级调色、简单跟踪与合成节点；本文不涉及多人深度交互、流体模拟或摄影测量重建。

## 怎么做

1. 固定观看条件。关闭自动曝光、自动白平衡和会随画面变化的效果；记录色彩空间、显示变换、镜头分辨率与帧率。
2. 隔离两层。分别 Solo 前景与背景，记录各自的黑位、白点、主光方向和投影方向；目标值与仪表读数分开写。
3. 先统一曝光与色彩转换。把两层送到同一工作空间，再处理整体亮度差和色偏，不急着用边缘工具平衡肤色。
4. 对主光方向。比较人物亮面、鼻影或产品高光与背景投影；方向相反时重打光、重新合成光效或更换素材。
5. 对软硬。比较阴影过渡长度与高光边缘；硬光层放在柔光背景里，需要补出光源尺度与散射，而不是整体模糊。
6. 补接触关系。只在真实接触点附近做压暗、遮挡或投影，并让强度随接触距离变化；先看静止接触，再看动作。
7. 最后处理遮罩。关闭夸张的检查视图，检查头发、运动模糊、透明材质与遮挡关系；需要放大时按最终展示尺寸检查。
8. 做动态验收。播放短测试，再切换 100% 与日常观看尺寸；记录失败帧、原因层和修复节点，避免重复整体羽化。

### 光比边缘更救命

先让两层共享可信的黑位、白点与光比，再处理半透明边缘。整体亮度差通常来自拍摄曝光或显示链路；只收缩遮罩会同时损失头发与手指。

### 接触阴影是“坐下去”的关键

接触阴影必须有落点。人物站在地面，阴影从鞋底向外扩散；手放在桌面，阴影应被桌面承接。没有支撑面的悬空动作不能靠脚下刷黑来解释。

## 完整例子

条件：以下为演算示例，不是客户项目或实测。背景是 3840 × 2160、24 fps 的 SDR Rec.709 阴天外景；前景是同一交付格式的室内绿幕素材。项目目标是 1920 × 1080 SDR Rec.709。背景主光来自画面左上，阴影柔软；前景主光来自右上，阴影较硬，前景整体比背景亮一档。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 核对两块素材均为 Rec.709 SDR，项目帧率设为 24 fps | 排除范围与帧率不一致 |
| 2 | 用同一中性参考比较两层；将前景整体曝光目标调低一档 | 前景不再抢过背景亮部 |
| 3 | 比较亮面与投影，发现方向相反；为前景重做左上方向的主光与投影 | 两侧亮面与阴影方向一致 |
| 4 | 扩大前景光源的视觉尺度，柔化投影过渡 | 软硬关系接近阴天背景 |
| 5 | 在鞋底接触处加局部阴影，手臂离开桌面时移除对应阴影 | 接触点明确，悬空处不残留 |
| 6 | 取转身、手部遮挡和高光扫过共 3 秒，按 24 fps 播放并放大到 200% 检查 | 得到一份可定位到帧的测试记录 |
| 7 | 测试无方向、接触或边缘错误后，再处理整段并输出 1920 × 1080 | 进入整段制作与最终验收 |

最终决定是重做前景光效，而不是扩大遮罩羽化。若前景有不可替换的硬投影，或背景光向在镜头内变化，这个决定就要改为重选背景或重拍，不能靠一个全局调色节点统一。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 3840、2160、24、709、1920、1080 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 整体一亮一暗 | 统一工作空间后调整体曝光 | 重做该层一级调色 | 同一参考下黑位与白点关系一致 |
| 亮面方向相反 | 重做前景主光与投影 | 更换光向匹配的前景 | 分别指出两层的亮面和投影落点 |
| 一边硬、一边软 | 重做硬光层的阴影过渡 | 给柔光层补可信的硬光成分 | 暂停比较阴影边缘，再播放确认 |
| 主体漂浮 | 补真实接触点的局部阴影 | 重拍或更换带接触的素材 | 暂停与运动状态下支撑关系都成立 |
| 暂停帧正常、播放露边 | 检查运动模糊与跟踪 | 逐段修遮罩或改用逐帧方式 | 失败帧能被复现并记录 |
| 透明材质发灰 | 检查预乘与边缘颜色 | 重做该段的透明处理 | 单独查看透明边缘，再叠回背景 |
| 整段成本过高 | 缩短为包含关键动作的测试 | 先用代理定位问题 | 测试通过后再进入正式制作 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 边缘很干净，人物仍像贴纸 | 两层主光方向或软硬不一致 | 回到调色与光效节点，先对方向和阴影 |
| 调暗后人物发灰 | 只压亮度，没有处理色偏或黑位 | 在工作空间比较中性参考，再调黑位与色平衡 |
| 脚底有一圈黑晕 | 阴影没有落点，被均匀涂在轮廓周围 | 删除环形阴影，只保留鞋底与地面接触区 |
| 手离开桌面后仍有影子 | 接触阴影是静态贴图，不随动作变化 | 按动作分段跟踪并移除离场后的阴影 |
| 头发在播放时缺损 | 遮罩未处理运动模糊或亚像素位移 | 放大定位失败帧，补运动模糊并检查跟踪 |
| 高光扫过时出现亮边 | 抠像溢出或预乘顺序不正确 | 抑制颜色溢出，核对 alpha 与边缘颜色的处理顺序 |
| 前景颗粒比背景重 | 颗粒在合成后被重复添加 | 在最终合成层只保留一次与交付尺寸匹配的颗粒 |
| 换显示 LUT 后颜色全变 | 两层的输入变换或观看链路不同 | 统一色彩管理，再比较画面，不靠记忆配色 |

## 验收清单

- [ ] 两块素材的输入变换、工作空间与观看变换已记录并一致。
- [ ] 主光方向由亮面和投影共同确认，不是只凭肤色判断。
- [ ] 阴影软硬与光源尺度一致，没有用整体模糊代替布光判断。
- [ ] 每个接触点都有落点；动作离开后，对应接触效果被移除。
- [ ] 测试段包含转身、遮挡和高光运动，按交付帧率播放通过。
- [ ] 在实际交付尺寸与 100% 检查尺寸下，均未发现明显亮边、缺边或色边。
- [ ] 颗粒、镜头畸变与高光表现没有在合成后被重复叠加。
- [ ] 失败项能定位到具体层、节点或时间码，而不是只记录“再调调”。

## 可复用产出

下载后按每个镜头复制一份，记录目标、实际观察和修复结果：

<a href="../../assets/templates/vfx-composite-record.zh.md" download>下载合成验收记录模板（Markdown）</a>

模板包含输入链路、光照比较、接触点、测试时间码、失败层与最终签字，可直接带入制作交接。

## 边界

- 本文讨论二层合成；不替代跟踪、摄影测量、深度合成、实拍灯光设计或色彩认证。
- 例子中的分辨率、帧率、亮度差与动作段均为演算条件，不是 TVCN 实测数据，也不承诺特定软件的结果。
- 不同镜头可能使用不同光向；必须逐镜判断，不能把一个镜头的方向复制到整场。
- 最终以项目约定的交付色彩空间、观看设备和目标屏幕为准；网页预览只能用于初步排查。

> 意图分工：本页负责跟踪完成后的多层合成、光照匹配与接触点；同集群先读 [跟踪：点要贴在实处](https://post.tvcn.org/article/tracking/) 建立运动数据质量判断，再回到本页。

<!-- INTENT_SCOPE -->
<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《合成验收卡：先同光，再修边》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 36 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-post-fukushima-central-television-studio-201504" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-fukushima-central-television-studio-201504-400.webp 640w, /assets/media/derived/photo-post-fukushima-central-television-studio-201504-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-fukushima-central-television-studio-201504-800.webp" alt="合成验收卡：先同光，再修边 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：合成验收卡：先同光，再修边。 <span class="media-credit">摄影：藍原あおい · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-control-room-of-supernatural-sound" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-control-room-of-supernatural-sound-400.webp 640w, /assets/media/derived/photo-post-control-room-of-supernatural-sound-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-control-room-of-supernatural-sound-800.webp" alt="合成验收卡：先同光，再修边 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：合成验收卡：先同光，再修边。 <span class="media-credit">摄影：eyeliam from Portland, United States · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S73] [Blender Foundation：Blender 合成文档](https://docs.blender.org/manual/en/latest/compositing/index.html)。官方入口登记于 2026-12-16。用于核对核对合成节点与输出流程；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261120060322/https://docs.blender.org/manual/en/latest/compositing/index.html)
- [S106] [Frame.io：Frame.io 博客](https://blog.frame.io/)。官方入口登记于 2026-12-16。用于核对核对后期协作与剪辑工作流文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S110] [ACESCentral：ACES 文档](https://docs.acescentral.com/)。官方入口登记于 2026-12-16。用于核对核对 ACES 色彩流程与交付；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261210212520/https://docs.acescentral.com/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

