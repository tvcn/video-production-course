---
id: animation.stop-motion.stop-motion
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.stop-motion.stop-motion
translation_status: source
title: "定格动画：一张一张拍"
summary: "先算曝光帧数与每帧位移，再锁相机、灯和场景，先拍稳定性测试片；附 48 次曝光构造例子、故障决策表和可下载拍摄记录表。"
slug: stop-motion
aliases: [stop-motion]
canonical_site: animation
canonical_path: /article/stop-motion/
status: published
difficulty: beginner
stage: animate
format: short-film
tools: []
authors: ["TVCN 动画组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/stop-motion.svg
diagram_alt: "定格拍摄先锁定相机、灯光、曝光与场景，再把总帧数拆成可测量的逐帧位移；测试片出现闪烁或支架漂移时回到对应锁定项，稳定后才进入正式拍摄。"
diagram_caption: "看左侧四个锁定项是否共用同一份设置记录，再看右侧每段位移能否用尺子复现。测试片失败时只改一个变量并重拍；不要用后期稳定代替现场排查。图中为 TVCN 原创流程示意，不是实拍。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
related: [animation.stop-motion.stop-motion-motion-blur, animation.stop-motion.stop-motion-set, formats.brand.brand-film]
depth: deep
deep_minutes: 10
sources:
- S50
- S62
- S12
test_context: "复核方式：对照公开影像与 Blender 文档核对曝光、序列和逐帧术语，用构造帧表核算曝光数和位移；未声明完成真实布景、相机、灯光或客户镜头测试。"
known_failures: "常见失败：相机或灯具被碰动、自动设置改变画面、灯闪被误判、每帧位移不可复现、手或支撑入画、接触姿势与声音不同步。"
verified: 2026-11-22
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="stop-motion-core">
  <img src="/images/diagrams/zh/stop-motion.svg" width="1280" height="720" alt="定格拍摄先锁定相机、灯光、曝光与场景，再把总帧数拆成可测量的逐帧位移；测试片出现闪烁或支架漂移时回到对应锁定项，稳定后才进入正式拍摄。">
  <figcaption>看左侧四个锁定项是否共用同一份设置记录，再看右侧每段位移能否用尺子复现。测试片失败时只改一个变量并重拍；不要用后期稳定代替现场排查。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="stop-motion-set-core">
  <img src="/images/diagrams/zh/stop-motion-set.svg" width="1280" height="720" alt="定格动画曝光位移与布景透视线的对照示意图。">
  <figcaption>对照<a href="https://animation.tvcn.org/article/stop-motion-set/">定格布景</a>的透视线：看“相机、灯光、曝光锁定后，标尺是否还在原位”，再回本页数曝光张数与位移；布景漂移会让逐帧移动前功尽弃。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 任务与结论

任务是拍出一段画面稳定、位移可复现、接触清楚的定格序列，并留下每次曝光与修改记录。结论是：先算总曝光数，再锁相机、灯光、曝光和场景，最后用测试片证明这些条件在连续拍摄中保持不变。每帧移动几毫米没有通用答案；应按镜头尺度、帧率和动作测试确定。

现场顺序是“锁条件、测稳定、量位移、拍测试、拍正式段、回放复核”。灯闪或支架漂移时，回到对应锁定项，只改一个变量并重拍。不要先拍完整段，再期待后期插件把不稳定全部修好。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 镜头动作与总时长 | 分镜、镜头表和动作说明 | 拍到一半才估算总帧数 |
| 交付帧率 | 项目预设、下游剪辑与发布规范 | 把 12 fps 当作所有定格的默认值 |
| 相机与镜头 | 机身、镜头、对焦距离和画幅设置 | 只记机身型号，不记焦距与对焦 |
| 灯光与供电 | 灯具型号、调光位置、供电方式和频闪测试 | 只写“LED 灯”，没有可复现设置 |
| 场景与模型 | 地面标记、关节范围、支撑方式和材质说明 | 假设模型每次都能回到同一姿势 |
| 存储与回放 | 存储容量、文件名规则、序列播放软件 | 拍完才发现丢帧或解释错误 |

适合固定机位、可控灯光和小型模型或道具的定格拍摄。执行者需要三脚架或稳定支架、可触发的拍摄方式、连续照明、测量工具和能逐帧回放的软件。本文不涵盖运动摄影机、大型机械臂或特殊安全吊装。

## 怎么做

### 固定相机

1. 固定三脚架位置，标记脚架朝向、镜头焦距、对焦距离和构图。镜头上任何自动变焦或对焦变化都应关闭或验证为锁定。
2. 记录曝光、白平衡、画幅、录制格式和快门触发方式。若使用相机菜单，拍一张设置照片随镜头保存。
3. 用无动作测试片比较画面边缘和参考标记。若画面漂移，先查支架、镜头环和触发震动，再继续摆动作。

“手动”是锁定条件的一种方式，不是画面稳定的证明。最终要看连续曝光中构图、亮度和颜色是否保持一致。

### 先算帧数

1. 用“时长 × 帧率”计算曝光数量。例如 2 秒、24 fps 需要 48 次曝光。
2. 区分曝光数与移动次数：48 次曝光包含起始姿势和结束姿势，相邻姿势之间只有 47 次移动。
3. 把总位移拆到每个帧间隔，标出加速、匀速和停止段。位移应在模型所在平面用尺子或轨道刻度测量。

先算帧数能避免动作在关键接触前用完胶片、存储或制作时间。每帧位移则把“小一点”变成下一位操作者可以复现的数字。

### 拍两遍

1. 第一遍只拍短测试：一个完整动作或至少包含启动、过程和接触的片段。测试帧率可以与正式段不同，但必须记录。
2. 回放时先看稳定性，再看位移。任何灯闪、构图漂移或支撑入画都先修复，不进入正式拍摄。
3. 第二遍按同一记录拍正式段。每隔一段保存设置照片并核对最新曝光号，防止碰动后继续拍摄。

测试不是“拍一遍看看”，而是用同一套记录验证稳定性和动作。若测试改变了灯位、帧率或镜头，正式段必须使用更新后的记录。

### 光和运动

1. 所有灯具标记位置、角度、亮度和供电；给支架加配重，避免拍摄人员触碰后移位。
2. 在目标机位和拍摄设置下拍一段无动作灯光测试。手机录像可以发现部分条纹，但手机自动曝光也可能制造假象；应结合目标相机与灯具设置判断。
3. 移动模型前让手和支撑离开画面，一次只改一个主要关节或道具位置。改完按计划曝光，再记录实际位移。

持续光不等于无频闪，手动曝光也不保证所有光源稳定。测试必须针对实际灯具、调光位置、相机和快门组合。

### 回放与复核

1. 按交付帧率连续播放序列，先看灯闪、抖动和构图漂移，再看动作是否跳动或粘连。
2. 逐帧检查接触、手部、支撑和模型形变。声音与脚步接触应在同一帧或明确的设计偏移上对齐。
3. 核对曝光总数、首末帧、文件名连续性和备份。缺帧时补拍受影响小段，不把相邻姿势重复充数。

## 完整例子

构造演练说明：以下模型、位移、设备和验收条件用于演示流程，不是真实布光、拍摄效率或客户项目实测。所有“通过”都应按实际操作填写。

条件：一个木质方块沿水平轨道向右移动并停在终点；24 fps，2 秒，48 次曝光，1920 × 1080；固定机位、连续光、相机手动设置；总位移 120 mm。尺子与轨道平行，标记位于方块运动平面。

| 步骤 | 计算或操作 | 结果或判定标准 |
|---|---|---|
| 1. 算曝光 | 2 秒 × 24 fps | 48 次曝光，编号 1–48 |
| 2. 算移动 | 48 次曝光包含首尾姿势 | 47 次相邻姿势移动 |
| 3. 分加速段 | f1→f9：8 次 × 1 mm | f9 累计 8 mm |
| 4. 分中段 | f9→f17：8 × 2；f17→f25：8 × 3；f25→f33：8 × 4 | f17=24，f25=48，f33=80 mm |
| 5. 分减速段 | f33→f41：8 × 3；f41→f48：7 次，依次为 3、3、2、2、2、2、2 mm | f41=104，f48=120 mm |
| 6. 核对总量 | 8+16+24+32+24+16 | 总位移 120 mm，移动次数 47 |
| 7. 拍稳定测试 | 固定模型与灯，拍至少包含启动、过程和停止的短序列 | 若画面有漂移或条纹，回到锁定项修复后重拍 |
| 8. 拍正式段 | 按帧表移动一次、曝光一次，并记录实际位置 | 文件名 1–48 连续，模型和支撑不入画 |
| 9. 回放验收 | 按 24 fps 播放并逐帧看 f47→f48 | 时长 2 秒，停止帧没有继续越界 |

最终决定：只有稳定测试、47 次位移记录、48 次曝光和回放复核都通过，才把该段交给剪辑或声音。若轨道长度、镜头尺度或动作目的改变，重新画位移表；不要照搬每帧毫米数。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 整段画面忽明忽暗 | 隔离灯具与调光，逐盏开关测试 | 更换无频闪光源或调整快门组合 | 拍无动作测试片并逐帧比较亮度 |
| 模型没动，背景却漂移 | 固定三脚架并检查镜头环 | 使用更重支撑并重新标记构图 | 叠加固定参考线 |
| 动作一跳一跳 | 减少单帧位移或增加曝光数 | 改用低帧率风格并明确记录 | 逐帧比较模型位置 |
| 动作粘连、看不出方向 | 增加单帧位移或减少不必要停顿 | 重画关键接触姿势 | 静音连续播放完整动作 |
| 手或支撑进入画面 | 离开画面后再触发曝光 | 使用长工具或可移除支撑 | 逐帧检查入画边界 |
| 脚步接触声音不对 | 对齐接触帧并记录声音偏移 | 由声音设计明确非同步风格 | 对照带帧号画面与声音轨 |
| 序列缺帧或被重复解释 | 核对文件名、数量和下游帧率 | 补拍受影响小段 | 检查首末帧与总曝光数 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 模型静止时画面仍轻微呼吸 | 自动曝光、自动白平衡或镜头环发生变化 | 锁定并记录设置，重拍无动作测试片确认 |
| 画面上出现移动亮带 | 光源、调光与快门组合产生频闪 | 逐盏隔离光源，保留问题灯设置做对照，再更换或调整 |
| 每拍一张构图都偏一点 | 三脚架、快门触发或镜头支撑被碰动 | 加固支架，改远程触发，重新标记并重拍受影响段 |
| 动作节奏前快后慢 | 位移表没有按加速或减速分配 | 重算每段帧间隔与位移，只改位移重拍 |
| 模型回弹回错误姿势 | 材质记忆或关节没有定位记录 | 使用可保持姿势的材料，给关节和道具加位置标记 |
| 手指在每张边缘一闪 | 触发曝光时手尚未离开 | 先撤离手和支撑，再用远程方式拍摄 |
| 成片比计划短 | 丢帧、重复帧或下游帧率解释错误 | 核对连续编号与总曝光数，补拍缺失区间并重新解释 |

## 验收清单

- [ ] 总曝光数由时长与交付帧率计算，首末姿势已明确。
- [ ] 相机、镜头、对焦、曝光、白平衡和触发方式均记录并锁定。
- [ ] 每盏灯的位置、亮度、供电和测试结果均有记录。
- [ ] 每帧位移用实际尺子或轨道刻度复现，总位移已核算。
- [ ] 稳定测试覆盖启动、过程和停止，失败项已修复并重拍。
- [ ] 手、支撑和临时标记没有进入正式画面。
- [ ] 接触姿势与声音同步或设计偏移已经确认。
- [ ] 序列编号连续，总曝光数、首末帧和下游帧率一致。
- [ ] 拍摄记录、设置照片、失败修复与备份清单完整。

## 可复用产出

[下载 定格动画拍摄与曝光记录表（Markdown）](../../assets/templates/stop-motion-record.zh.md)。模板包含设备锁定、灯光测试、总帧数与位移核算、曝光日志、连续性检查、失败修复和交付清单；每个镜头或测试段复制一份。

## 边界

- 48 次曝光来自 2 秒 × 24 fps，47 次移动来自相邻姿势数量。它们是算术关系，不代表所有定格项目都要使用 24 fps。
- 120 mm 和全部分段位移是构造值，不是布景尺度、拍摄速度或模型性能数据。
- 每帧 1–4 mm 只适用于本例轨道尺度。实际位移应由镜头、模型、动作和测试共同决定。
- 手机灯光测试是诊断线索，不是无频闪认证；最终以目标相机、实际快门和灯具组合验证。
- 后期稳定、补帧或运动模糊不能证明现场条件正确，也不应掩盖缺帧、手入画或错误接触。
- 最终以目标序列、播放器、下游帧率和声音规范验收；预览正常不等于完整镜头可交付。

## 继续往下：给已经在拍的人

需要两遍曝光制作运动模糊时，读 [定格运动模糊：拍两遍](https://animation.tvcn.org/article/stop-motion-motion-blur/)；需要布景尺度与透视线时，读 [定格布景：尺度与透视线](https://animation.tvcn.org/article/stop-motion-set/)；需要让制作选择服务于一句话时，读 [品牌片：先让人相信一句话](https://formats.tvcn.org/article/brand-film/)。

要知道定格为什么要先锁住画面里的物理条件，先读 [动画史：从赛璐珞到 3D](https://context.tvcn.org/article/animation-history/)。

## 参考与延伸阅读

Kodak 资料用于理解胶片曝光与扫描背景，Blender 手册用于核对图像序列回放和帧率概念，Britannica 用于核对定格技术背景。它们不提供本例灯具、相机或轨道的实测参数。逐段用途见下方来源与方法说明。

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-1979-revolution-motion-capture-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-1979-revolution-motion-capture-1-400.webp 640w, /assets/media/derived/photo-animation-1979-revolution-motion-capture-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-1979-revolution-motion-capture-1-800.webp" alt="定格动画：一张一张拍 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="718" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：定格动画：一张一张拍。 <span class="media-credit">摄影：iNK Stories · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-1979-revolution-motion-capture-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-1979-revolution-motion-capture-4-400.webp 640w, /assets/media/derived/photo-animation-1979-revolution-motion-capture-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-1979-revolution-motion-capture-4-800.webp" alt="定格动画：一张一张拍 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="718" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：定格动画：一张一张拍。 <span class="media-credit">摄影：iNK Stories · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S50] [Kodak：动态影像](https://www.kodak.com/en/motion/home)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于核对胶片曝光、规格与扫描的背景概念；不把胶片资料当作数码相机、LED 调光或快门设置说明，也不验证本例灯光稳定性。 · [存档快照](https://web.archive.org/web/20261213030512/https://www.kodak.com/en/motion/home/)
- [S62] [Blender 官方手册](https://docs.blender.org/manual/en/latest/)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于核对图像序列、时间线、帧率和逐帧回放相关概念；不规定现场布光、模型位移或拍摄效率。 · [存档快照](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S12] [Britannica：动画](https://www.britannica.com/art/animation)。来源入口沿用本站 2026-11-26 访问记录，2026-11-28 更新用途映射。用于核对定格动画作为逐帧制作技术的背景；不支撑本文设备选择、毫米级位移或验收阈值。 · [存档快照](https://web.archive.org/web/20261118021235/https://www.britannica.com/art/animation)

方法说明：本文的锁定顺序、位移核算和记录字段是 TVCN 的可复用构造演练，未统计拍摄天数、镜头数或客户项目。测试结果必须由实际操作填写，不能把文中的判定标准当作已经完成的实测。

<!-- SOURCES_END -->

