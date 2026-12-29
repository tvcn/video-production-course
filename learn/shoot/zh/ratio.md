---
id: shoot.lighting.ratio
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.lighting.ratio
translation_status: source
title: "灯比记录：把亮度差测清楚，再决定怎么拍"
summary: "先区分入射亮度与反射亮度，再在同一测光位置计算主光、补光比。用距离、方向和试拍验证反差；比例只描述亮度关系，不保证情绪或肤色效果。"
slug: ratio
aliases: [ratio, 光比, 灯比]
canonical_site: shoot
canonical_path: /article/ratio/
status: published
difficulty: beginner
stage: shoot
format: short-film
tools: [light-meter, camera]
authors: ["TVCN 技术组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/ratio.svg
diagram_alt: "灯比测量流程图：在人物脸部同一位置分别测主光与补光的入射照度，另用反射测光检查表面亮度，再根据平方反比调整灯距"
diagram_caption: "入射与反射读数不能混用；先锁测光点和表面，再分别测主光、补光并计算比值。TVCN 原创示意，不是设备实测。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S124, S127, S112]
related: [shoot.safety.risk-assessment, shoot.production.scene-space, post.color.color]
test_context: "2026-11-28 方法复核：按入射照度、反射亮度、距离比和曝光档差四种记录方式交叉核对。文中 lux、米与光比均为明确教学设定；未使用指定机身、灯具或测光表做实测，也不声称跨设备一致。"
known_failures: "已知失败：把入射光当成脸部反射亮度；测光点移动后直接比较；在软光或非点光源上硬套平方反比；忽略表面颜色、背景光、镜头曝光与监视器校准；把光比当成情绪保证。"
verified: 2026-11-28
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="ratio-core">
  <img src="/images/diagrams/zh/ratio.svg" width="1280" height="720" alt="灯比测量流程图：在人物脸部同一位置分别测主光与补光的入射照度，另用反射测光检查表面亮度，再根据平方反比调整灯距">
  <figcaption>入射与反射读数不能混用；先锁测光点和表面，再分别测主光、补光并计算比值。TVCN 原创示意，不是设备实测。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-ratio-deep-check">
  <img src="/images/diagrams/zh/shoot-ratio-check-zh.svg" width="1280" height="720" alt="灯比记录：把亮度差测清楚，再决定怎么拍 开工前三步现场核对示意图">
</figure>

## 先看结论

先把要控制的关系写成一句可验证的话，例如“主光侧脸颊与暗侧脸颊的反射亮度相差 2 倍，同时眼白不过曝”。没有这句话，调灯只是在追一个顺眼的瞬间。

现场顺序是：锁人物位置与曝光 → 明确测光类型 → 在同一位置分别测主光和补光 → 算线性比与档差 → 改变一个变量 → 用目标画幅回放验收。主补光 2:1 常作为起点，但窗光、逆光、服装和背景都会改变结果，不能把比例当成“温柔”“悬疑”的情绪按钮。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 能说出本镜头要保住的信息 | 剧本、分镜、导演说明 | 只写“高级感”“电影感” |
| 人物与摄影机位置已固定 | 地面标记、试拍 | 边测光边移动人物 |
| 明确使用入射还是反射测量 | 测光表模式与表头单位 | 把 lux 与 cd/m² 直接相除 |
| 主光和补光能单独开关 | 灯具控制、遮挡 | 两灯同时亮着分别测 |
| 测光点与朝向可重复 | 脸部标记、灯位图 | 主光测左脸、补光测右脸 |
| 曝光与白平衡已锁或记录 | 摄影机设置、灰卡 | 每换一次灯就改曝光 |
| 灯具可视为点光源时才用距离平方公式 | 光源尺寸、柔光附件、现场测试 | 对大面积柔光直接套 1/d² |
| 有安全支撑与足够灯距 | 场地测量、安全确认 | 为凑比例把灯放在通道或演员头上 |

适合人物近景、访谈和双人对话的反差控制。测光表读数用于建立可重复关系，最终仍以摄影机录到的画面、目标播放尺寸和交付曝光标准验收。

## 怎么做

1. 写镜头任务：必须看清的手、眼神或环境，以及必须保留的暗部。先用自然语言描述，不急着填比例。
2. 固定人物姿态、机位、焦距、帧率、录制画幅和曝光；给人物眼睛附近与脸部侧面做可重复标记。
3. 决定测光种类。测到达脸部的光用入射照度 lux；测表面返回的亮度用反射亮度表。分别记录，不混合计算。
4. 关掉补光与可关闭的环境光，把入射表放在脸部测点、感光部件朝向主灯，记录主光读数；再用同样位置朝补光测一次。
5. 若使用反射表，保持表位、受光表面和角度不变，分别读取主光点亮侧与补光点亮侧；注明测的是哪块皮肤或灰卡。
6. 计算线性比 R = 亮侧读数 ÷ 暗侧读数，档差 = log₂R。2:1 是 1 档，4:1 是 2 档，8:1 是 3 档。
7. 需要移动灯具时，理想点光源按 E ∝ 1/d²：距离乘 2，照度约变四分之一。先算目标距离，再实际移动并重测；软光不满足时以重测为准。
8. 拍一条完整动作，检查眼白、鼻孔、头发、服装和背景，不只盯脸部数值。在目标尺寸连续回放，把采用的灯位、距离、读数和变更原因写入记录。

### 入射光与反射光为什么不能混

入射照度描述光到达测光点；反射亮度描述表面把光反射回去，还受肤色、化妆品、角度与纹理影响。同一个灯位下，白卡与深色衣服不会给出相同反射亮度。记录必须带单位、测点、方向和开关灯状态，否则“主光 500、补光 250”没有意义。

### 先保信息，再谈反差

如果暗侧眼睛或手部动作读不清，先缩小比例或增加反射补光；如果亮侧眼白持续过曝，先降主光、收光或改变相对位置，而不是只让补光更亮。比例是诊断工具，不是唯一目标。

## 完整例子

设定：以下为教学演算，不是设备实测。使用两只可视为点光源的灯具，标称光输出相同；主灯距脸部测点 1.50 m，灯头正对该点。暂不考虑表面反射率、背景光与灯具实际光分布。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 教学设定每灯在 1.00 m 处产生 1000 lux | 只用于说明计算，不代表任何灯具 |
| 2 | 主光距离 1.50 m：E主 = 1000 ÷ 1.50² | 约 444.4 lux |
| 3 | 要得到 2:1，补光距离 d = 1.50 × √2 | 约 2.12 m |
| 4 | 补光读数：1000 ÷ 2.12² ≈ 222.4 lux；R ≈ 2.00 | 入射照度比约 2:1，档差 1 档 |
| 5 | 若把补光移到 3.00 m：1000 ÷ 3.00² ≈ 111.1 lux | 入射照度比约 4:1，档差 2 档 |
| 6 | 在同一脸部位置用反射表读主光侧与补光侧，并拍试拍 | 反射比可能不同于入射比，需单独记录 |
| 7 | 回放发现暗侧眼神不清，保留主光并把补光移回约 2.12 m | 采用入射 2:1 方案，以画面验收为准 |

最终采用约 2.12 m 的补光距离作为起点，不声称它一定产生某种情绪。若灯具是大型柔光源，平方反比只能给粗略方向，必须重新测量；若镜别变小、人物转头或背景变亮，也要重算并重拍。

## 怎么选

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 暗部信息丢失 | 提高补光或缩短其距离 | 减小主光强度 | 目标尺寸下眼神与动作可辨 |
| 亮部眼白过曝 | 降主光、加柔光或改变灯角 | 缩小补光并重设曝光 | 波形与回放无持续溢出 |
| 入射比正确但脸部反射比不同 | 检查表面、角度与测点 | 增加反射补光并重新测 | 两类记录分别完整 |
| 只有一盏灯 | 用白板补光或黑旗减光 | 改变人物与环境距离 | 暗侧有控制而非偶然溢出 |
| 窗光不稳定 | 记录时间并连续试拍 | 加可控灯或暂停拍摄 | 同一动作数次读数接近 |
| 背景抢走注意力 | 先调人物与背景的光比 | 换背景或改变机位 | 第一眼落在目标信息上 |
| 灯距不足 | 换灯位或加遮光控制 | 降低输出并重新设基线 | 不侵入演员与通道空间 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 两台灯输出相同却测得 4:1 | 灯距不同，照度按距离平方衰减 | 记录距离并重新计算，不把功率当读数 |
| 补光移远一倍只暗一档 | 把距离变化当成线性变化 | 用 E₂ = E₁ × (d₁/d₂)²，并实测复核 |
| 换肤色后比值解释失效 | 入射比被误当反射比 | 分开记录与表面反射率相关的反射测量并重拍 |
| 主光一关，补光读数几乎不动 | 测光表位置或环境光未隔离 | 固定测点，关闭或遮挡其他光再测 |
| 两侧都够亮但脸很平 | 补光方向把主光形成的阴影填掉 | 收窄补光或移到更接近主光轴 |
| 屏幕好看但录下来发灰 | 监看 LUT、曝光或显示器与录制不一致 | 关闭误用监看变换，回放原始素材核对 |
| 大柔光下距离公式总猜错 | 光源不是点光源，距离也未从发光面量起 | 用实际测光逐档调，不硬套公式 |

## 验收清单

- [ ] 镜头任务写明必须看见与必须保留的信息。
- [ ] 人物、测光点、机位、曝光和画幅已固定或记录。
- [ ] 入射 lux 与反射亮度分开记录，单位、位置和方向完整。
- [ ] 主光与补光分别单独测量，线性比和档差计算正确。
- [ ] 使用平方反比时确认点光源近似，并注明是教学估算还是现场读数。
- [ ] 试拍同时检查眼白、暗侧眼神、手部、服装与背景。
- [ ] 目标尺寸连续回放可读，比例变化没有破坏镜头任务。
- [ ] 最终灯位、距离、变更原因与重测条件已写入记录。

## 可复用产出

下载[灯比测量记录模板](../../assets/templates/ratio-record.zh.md)，逐镜头记录测光类型、测点、距离、读数和最终决定；不要把只有数字没有条件的表交给灯光或摄影。

## 边界

- 平方反比适用于理想点光源；大面积 LED、柔光箱、反光板与窗光需要现场测量，公式只作估算。
- 反射亮度受表面颜色、纹理、角度与化妆品影响；入射比和反射比不能互换。
- 本文全部数值是教学设定，没有指定灯具、测光表或摄影机实测。
- 最终以录制素材在目标播放尺寸下的信息可读性、曝光与导演确认验收；光比不保证情绪、质感或审美结果。

<figure class="article-photo" data-media-id="photo-shoot-dolly-1953-track" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-dolly-1953-track-400.webp 640w, /assets/media/derived/photo-shoot-dolly-1953-track-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-dolly-1953-track-800.webp" alt="灯比记录：把亮度差测清楚，再决定怎么拍 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="791" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：灯比记录：把亮度差测清楚，再决定怎么拍。 <span class="media-credit">摄影：Supportstorm · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-holo-camera-rig-nara-17475298" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-holo-camera-rig-nara-17475298-400.webp 640w, /assets/media/derived/photo-shoot-holo-camera-rig-nara-17475298-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-holo-camera-rig-nara-17475298-800.webp" alt="灯比记录：把亮度差测清楚，再决定怎么拍 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1002" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：灯比记录：把亮度差测清楚，再决定怎么拍。 <span class="media-credit">摄影：Hank Seidel · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S124] [Aputure：Aputure 说明书](https://aputure.com/en-US/pages/downloads)。参考资料核对日期：2026-12-16。用于核对 LED 灯具供电、调光与附件；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S127] [LEE Filters：彩色效果滤镜](https://www.leefilters.com/lighting/colour-effect-1.html)。参考资料核对日期：2026-12-16。用于核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S112] [OSHA：用电安全](https://www.osha.gov/electrical)。参考资料核对日期：2026-12-16。用于核对电气连接、接地与触电防护；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20260917211046/https://www.osha.gov/electrical)

<!-- SOURCES_END -->
