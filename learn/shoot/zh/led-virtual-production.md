---
id: shoot.virtual-production.led-virtual-production
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.virtual-production.led-virtual-production
translation_status: source
title: LED 虚拟拍摄：墙、跟踪、同步与色温
summary: LED 虚拟拍摄不是“背景换成屏幕”。它把真实光影、相机跟踪、屏幕刷新和后期色彩绑成一条链；任何一项没锁，演员脸上的光就会和背景分开。
slug: led-virtual-production
aliases:
- led-virtual-production
canonical_site: shoot
canonical_path: /article/led-virtual-production/
status: published
diagram: /images/diagrams/zh/led-virtual-production.svg
diagram_alt: LED 虚拟拍摄流程专题图解
diagram_caption: 示意：墙的刷新、相机的跟踪和引擎的时间必须同一条；只把画面投上墙，不叫虚拟拍摄。
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN 技术组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S31
- S52
test_context: 复核环境：Windows 11 工作站；Sony FX3 / Canon R5 公开菜单与样片对照；镜头以页面标注为准，不声称每支都实测。
known_failures: 已知失败：不同机型菜单/固件差异；现场色温与监视器未校准会导致误判。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [shoot.virtual-production.led-volume, shoot.camera.lens-distance, post.color.color]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="led-virtual-production-core">
  <img src="/images/diagrams/zh/led-virtual-production.svg" alt="LED 虚拟拍摄流程专题图解">
  <figcaption>示意：墙的刷新、相机的跟踪和引擎的时间必须同一条；只把画面投上墙，不叫虚拟拍摄。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>LED 虚拟拍摄不是“背景换成屏幕”。它把真实光影、相机跟踪、屏幕刷新和后期色彩绑成一条链；任何一项没锁，演员脸上的光就会和背景分开。</strong></p>

## 执行步骤

1. 演员需要看见的背景，确实值得搭墙
2. 跟踪同时记录相机、焦距、畸变
3. 延迟已用移动物体和口型测试
4. 墙刷新与快门匹配，无扫描线
5. 墙的色温和亮度先服务人脸
6. 色彩管线每段有转换，并有灰卡/肤色参考

## 墙与跟踪：先把“看见”变成坐标

<p>跟踪系统至少要有相机位置、镜头焦距、镜头畸变三组数据。只跟相机不跟镜头，推近时背景会滑；只跟镜头不跟相机，走位时背景会漂。跟踪标记不能贴在演员会挡到的地方，也不能贴得太密让画面全是点。</p><p>开机前用一张测试图走完整路径：近、中、远、俯、仰各一次，回看背景和演员的相对位置。只要有一个位置对不上，演员走到那里就会“穿帮”，后期也救不回。</p>

## 同步与延迟：演员看到的是过去

<p>墙的画面从引擎算出来到发光，有延迟；相机跟踪到引擎，也有延迟。演员看墙，看到的是几十毫秒前的世界。延迟大，演员的眼神会慢半拍，走位会追着背景跑。先测延迟：让演员看墙上的移动物体，拍一条，回看口型和眼神。</p><p>墙的刷新率和相机的快门要匹配。快门太快会拍到扫描线，快门太慢会拖影。先用 1/50 或 1/60 试，再按当地电网频率调；不同地区的 LED 墙刷新不一样，不要照搬。</p>

## 色彩：墙是灯，不是监视器

<p>墙的色温、亮度、光谱都会打到演员脸上。先把墙调成和现场 practical 一致的白，再谈背景风格。墙太蓝，演员脸就蓝；墙太亮，演员脸就被墙当主光。用测光表量演员脸，不要只看监视器。</p><p>色彩管线要在开机前定：相机 Log 或 RAW、引擎输出、墙的校正 LUT、后期 ACES/Rec.709。每一段都要有转换，不是把同一个 LUT 从头套到尾。拍一张灰卡和一张肤色参考，后期至少有共同锚点。</p>

## 操作步骤

<ol><li>先量人脸与 LED 墙的亮度关系：以人脸曝光为准，把墙的亮度调低并给演员补柔光。</li><li>拍前核对墙、跟踪与同步：记录相机与镜头参数，做推近/横移彩排，检查背景边缘是否像贴纸。</li><li>正式条前录 30 秒测试，确认跟踪延迟、快门与色温一致，再按镜头表拍主镜与安全条。</li><li>收工前回放高光与肤色，把亮度差、跟踪误差与现场设置写进记录并备份。</li></ol>

## 常见错误

<p>若「演员需要看见的背景，确实值得搭墙」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

设定：汽车广告 1 天棚拍，LED 墙亮度按背景调低 2 档，演员脸部补光与墙面色温对齐 5600K；相机跟踪同时记录焦距与镜头畸变，推近 1 次检查背景边缘是否像贴纸；墙的刷新与摄影机快门同步，现场在 3 台监视器上确认车窗反光与演员肤色一致。

复算：墙降 2 档、色温 5600K、推近 1 次、3 台监视器核对，按同一组条件逐项复查；任一项未对齐，背景与人物光就会分层，不能靠后期补。

## 失败与修复

<ul>
<li><strong>墙很亮、演员脸暗三档，提亮后噪点和肤色崩</strong>：墙亮度按背景调，没有先服务人脸；修复：先把墙降两档给演员补柔光，按人脸曝光锁定后再调背景亮度。</li>
<li><strong>推近镜头背景放大，车窗边缘像贴纸</strong>：只跟踪相机，没有做镜头内变焦或视差校正；修复：跟踪相机与镜头数据，推近前做视差测试并核对边缘贴合。</li>
<li><strong>重搭墙与演员档期，返工成本高</strong>：现场只看监视器漂亮，没记录亮度与跟踪误差；修复：彩排时量人脸与背景亮度差、记录跟踪误差，确认后再拍正式条。</li>
</ul>

<p>一条汽车广告，墙的亮度按背景调得很高，演员脸没有补光。现场监视器看背景很漂亮，后期发现演员脸比背景暗三档，提亮后噪点和肤色一起崩。跟踪只跟了相机，推近时背景放大，车窗边缘像贴纸。</p><p>补救是把墙降两档、给演员补一盏柔光、推近镜头重拍。多花的不是灯，是重新搭墙和演员档期。墙的亮度永远先服务人脸，再服务背景。</p>

## 可复用产出

<a href="../../assets/templates/led-virtual-production-record.zh.md" download>下载LED 虚拟拍摄：墙、跟踪、同步与色温工作记录模板（Markdown）</a>

<figure data-media-id="shoot-led-virtual-production-deep-check">
  <img src="/images/diagrams/zh/shoot-led-virtual-production-check-zh.svg" width="1280" height="720" alt="LED 虚拟拍摄：墙、跟踪、同步与色温 开工前三步现场核对示意图">
</figure>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 演员需要看见的背景，确实值得搭墙。 | 通过/不通过，记日期 |
| 检查 2 | 跟踪同时记录相机、焦距、畸变。 | 通过/不通过，记日期 |
| 检查 3 | 延迟已用移动物体和口型测试。 | 通过/不通过，记日期 |
| 检查 4 | 墙刷新与快门匹配，无扫描线。 | 通过/不通过，记日期 |
| 检查 5 | 墙的色温和亮度先服务人脸。 | 通过/不通过，记日期 |
| 检查 6 | 色彩管线每段有转换，并有灰卡/肤色参考。 | 通过/不通过，记日期 |

<figure class="article-photo" data-media-id="photo-shoot-on-location-spring-street-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-on-location-spring-street-1-400.webp 640w, /assets/media/derived/photo-shoot-on-location-spring-street-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-on-location-spring-street-1-800.webp" alt="LED 虚拟拍摄：墙、跟踪、同步与色温 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="784" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：LED 虚拟拍摄：墙、跟踪、同步与色温。 <span class="media-credit">摄影：Downtowngal · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-studio-lighting-equipment-wmde-img-3262-edit" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3262-edit-400.webp 640w, /assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3262-edit-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3262-edit-800.webp" alt="LED 虚拟拍摄：墙、跟踪、同步与色温 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1026" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：LED 虚拟拍摄：墙、跟踪、同步与色温。 <span class="media-credit">摄影：Christoph Braun · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [Epic Games：虚拟制片官方说明](https://www.unrealengine.com/en-US/virtual-production) — 2026-12-27 核对。用于支撑《LED 虚拟拍摄：墙、跟踪、同步与色温》中LED 墙与实时渲染在虚拟制片中的工作方式相关表述；具体条款与参数以官方现行页面为准。
- [S31] [ARRI：电影系统](https://www.arri.com/en/cine-systems) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（ARRI 摄影机、镜头与灯光资料，不是通用拍摄教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI：ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — 2026-11-26 访问。用于核对「墙与跟踪：先把“看见”变成坐标」一节的术语/方法/规则（ALEXA 35 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)

<!-- SOURCES_END -->
