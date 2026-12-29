---
id: shoot.virtual-production.led-volume
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.virtual-production.led-volume
translation_status: source
title: LED 虚拟拍摄：先对跟踪，再对光
summary: LED 虚拟拍摄先对跟踪，再对光；跟踪漂了，再漂亮的背景也贴不住。
slug: led-volume
aliases:
- led-volume
canonical_site: shoot
canonical_path: /article/led-volume/
status: published
diagram: /images/diagrams/zh/led-volume.svg
diagram_alt: LED 虚拟拍摄：先对跟踪，再对光的结构示意图。
diagram_caption: 看“先拍一个横摇和一个推近，检查背景跟踪和延迟”和“让现场布光方向与背景光源一致，再谈亮度”两处，判断高光、肤色和声音有没有被同时保住。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 拍摄组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [shoot.camera.lens-distance, shoot.lighting.lighting-style, post.color.color]
source_kind: sourced
sources:
- S31
- S52
- S52
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>别先做漂亮背景；跟踪一漂，全部白做。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="led-volume-core">
  <img src="/images/diagrams/zh/led-volume.svg" alt="LED 虚拟拍摄：先对跟踪，再对光的结构示意图。">
  <figcaption>看“先拍一个横摇和一个推近，检查背景跟踪和延迟”和“让现场布光方向与背景光源一致，再谈亮度”两处，判断高光、肤色和声音有没有被同时保住。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-led-volume-deep-check">
  <img src="/images/diagrams/zh/shoot-led-volume-check-zh.svg" width="1280" height="720" alt="LED 虚拟拍摄：先对跟踪，再对光 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>LED 虚拟拍摄先对跟踪，再对光；跟踪漂了，再漂亮的背景也贴不住。</strong></p>

## 开机与跟踪

<p>先确认 LED 墙的刷新率和摄影机快门匹配，再谈画面。24p/25p 下常见 1/50 或 1/60；如果出现扫描线，先调快门或墙的刷新，不要先调色。</p><ol><li>用跟踪标定板做一次横摇、一次推近、一次绕人半圈；看背景边缘有没有延迟。</li><li>把跟踪延迟、genlock、镜头畸变标定写进开机清单；换镜头要重标。</li><li>先拍一条没有人、只有墙和地面的测试片，确认透视和地平线。</li></ol>

## 墙光与色温

<p>墙是背景，不是主光。人物主光仍要从前侧来；墙的亮度比主光低 1–2 档，避免人脸被墙的绿/蓝反光染色。</p><p>把墙的色温和现场灯统一到 5600K 或 3200K 的同一侧；不要一边暖一边冷。演员离墙至少 1.5 米，减少溢色和摩尔纹。</p>

## 开机记录

<p>开机先记：墙刷新率、快门、genlock 状态、跟踪软件版本、镜头畸变标定日期、演员离墙距离。任何一项变了，跟踪和颜色都要重测，不要沿用上一场的参数。</p>

## 适用范围与边界

<p>本页的适用范围是「LED 虚拟拍摄：先对跟踪，再对光」。像焦距：先决定观众站多远、灯光风格：柔、硬、自然、调色：先统一，再风格这类问题各有专门页面，请先查那一页；本页不替它们下结论，也不在这里展开参数。</p>

## 操作步骤

<ol><li>先拍一个横摇和一个推近，检查背景跟踪和延迟。</li><li>让现场布光方向与背景光源一致，再谈亮度。</li><li>最后调色，确认背景没有扫描线、漂移或色偏。</li></ol>

## 完整例子

<p>教学假设：LED 虚拟拍摄 10 秒。先拍横摇和推近检查背景跟踪与延迟；让现场主光方向跟背景光源一致；最后看背景有无扫描线、漂移或色偏；若人物脸上被墙染绿，就降墙亮度 1 档并加前侧补光。</p>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 横摇和推近各 10 秒，背景边缘没有滞后、漂移或跳帧。 | 通过/不通过，记日期 |
| 检查 2 | 人物走到墙前 1.5 米，脸上没有明显绿/蓝溢色。 | 通过/不通过，记日期 |
| 检查 3 | 成片尺寸下看不到扫描线、摩尔纹；100% 放大才看到的瑕疵不作为失败。 | 通过/不通过，记日期 |
| 检查 4 | 记录刷新率、快门、镜头、跟踪软件版本、标定日期。 | 通过/不通过，记日期 |
| 检查 5 | 横摇和推近时背景没有滞后或漂移。 | 通过/不通过，记日期 |
| 检查 6 | 人物身上的光向和背景里的光源一致。 | 通过/不通过，记日期 |
| 检查 7 | 成片尺寸下看不到扫描线、摩尔纹或明显色偏。 | 通过/不通过，记日期 |

## 可复用产出

<a href="../../assets/templates/led-volume-record.zh.md" download>下载led volume工作记录模板（Markdown）</a>

<figure class="article-photo" data-media-id="photo-shoot-s-ance-de-projection-cin-ucad-01" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-s-ance-de-projection-cin-ucad-01-400.webp 640w, /assets/media/derived/photo-shoot-s-ance-de-projection-cin-ucad-01-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-s-ance-de-projection-cin-ucad-01-800.webp" alt="LED 虚拟拍摄：先对跟踪，再对光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="576" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：LED 虚拟拍摄：先对跟踪，再对光。 <span class="media-credit">摄影：4MAPS · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-2-400.webp 640w, /assets/media/derived/photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-2-800.webp" alt="LED 虚拟拍摄：先对跟踪，再对光 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="721" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：LED 虚拟拍摄：先对跟踪，再对光。 <span class="media-credit">摄影：Bernd Schwabe in Hannover · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [Epic Games：虚拟制片官方说明](https://www.unrealengine.com/en-US/virtual-production) — 2026-12-27 核对。用于支撑《LED 虚拟拍摄：先对跟踪，再对光》中LED 虚拟拍摄流程与实时引擎边界相关表述；具体条款与参数以官方现行页面为准。
- [S31] [ARRI：电影系统](https://www.arri.com/en/cine-systems) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（ARRI 摄影机、镜头与灯光资料，不是通用拍摄教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI：ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（ALEXA 35 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)

<!-- SOURCES_END -->
