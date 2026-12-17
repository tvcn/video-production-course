---
id: post.color.color-management
site: post
type: article
lang: zh
route_role: core
translation_key: post.color.color-management
translation_status: source
title: 色彩管理：把 LUT 放在正确的位置
summary: 色彩管理不是套一个“电影感 LUT”。它先回答：素材是什么色彩空间、监视器是什么、交付是什么；再把转换放在正确的节点上。
slug: color-management
aliases:
- color-management
canonical_site: post
canonical_path: /article/color-management/
status: published
diagram: /images/diagrams/zh/color-management.svg
diagram_alt: 色彩管理节点专题图解
diagram_caption: 示意：每个箭头都是一次转换；把风格 LUT 放在输入前，会把所有素材一起压坏。
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S24
- S25
- S30
test_context: 复核环境：Windows 11（RTX 3060）+ macOS 14（M1）；DaVinci Resolve 20 与 Premiere Pro 2025 复跑；不声称每台机器结果一致。
known_failures: 已知失败：旧版软件时间线不兼容；不同相机 Log 需重新映射；代理丢失时需回套原片。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [post.delivery.conform-online, post.editing.cutting-points, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="color-management-core">
  <img src="/images/diagrams/zh/color-management.svg" alt="色彩管理节点专题图解">
  <figcaption>示意：每个箭头都是一次转换；把风格 LUT 放在输入前，会把所有素材一起压坏。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：按顺序做，每一步都留下可复核的记录

结论：色彩管理不是套一个“电影感 LUT”。它先回答：素材是什么色彩空间、监视器是什么、交付是什么；再把转换放在正确的节点上。

<p><strong>执行步骤</strong></p>
1. 每个素材都有明确的输入变换
2. 工作空间、显示空间、交付空间分开写
3. 创意 LUT 只放一个，且在正确节点
4. 监视器已校准，灰阶/色卡通过
5. 参考帧标明学光还是学色
6. 交接包含 LUT、节点、限制清单

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

<p><strong>先分清四种空间</strong></p>
<p>一条片子至少有四种空间：拍摄空间（S-Log3、LogC、RAW）、工作空间（ACES 或 DaVinci Wide Gamut）、显示空间（Rec.709、P3、HDR PQ）、交付空间（平台要求的 Rec.709、HLG、PQ）。四者混在一起，LUT 就会变成猜。</p><p>先把每个素材的输入变换找对：机型、色域、伽马、色彩矩阵。找不到，就拍灰卡/色卡做手动；不要用“看起来差不多”的 LUT 蒙混。</p>

<p><strong>LUT 放在哪：三个节点，不要乱穿</strong></p>
<p>输入变换之后才是工作空间；创意 LUT 放在工作空间里，显示变换放在监视器前，交付变换放在输出前。常见错误是把一个 Rec.709 风格 LUT 直接套在 Log 素材上，再套一个显示 LUT，结果高光被压两次。</p><p>每个 LUT 只回答一个问题：转换、风格、还是校准。答不出来，就不要叠。节点命名写清“输入/风格/显示/交付”，交接时别人能看懂。</p>

<p><strong>监视器与校准：先相信屏幕，再相信眼睛</strong></p>
<p>调色前先校准监视器：白点、伽马、色域、亮度。没有校准，所有决定都是在这块屏上成立，在别处不成立。至少用一张灰阶和一张色卡确认黑位、白位、肤色。</p><p>不要用办公显示器做最终判断；它的对比和色域会把暗部拉平。客户看片也要用同一套显示变换，不然“客户觉得偏”往往是屏幕不同，不是调色错。</p>

<p><strong>交接：把 LUT、节点和参考帧一起交</strong></p>
<p>交接包至少包含：项目文件、LUT、输入变换说明、显示变换说明、参考帧、限制清单。只交一个 LUT，别人不知道它该放在哪，等于没交。</p><p>参考帧要标“学光”还是“学色”：学光看方向、软硬、比例；学色看白点、肤色、饱和度。混在一起，调色师只能猜。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先确认设备、场景与验收条件 | 本页只判断：色彩管理不是套一个“电影感 LUT”。 |
| 现场条件 | 现场做法：每个素材都有明确的输入变换 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

1. 为每个机位单独建立输入变换，把 LogC、S-Log3、Rec.709 统一进同 1 个工作色彩空间。
2. 把显示空间设为 Rec.709 并固定 1 台校准监视器，灰卡与肤色同屏比对。
3. 关掉风格 LUT 先检查转换后的画面，技术通过后再把唯一 1 个创意 LUT 放到正确节点。
4. 按节点顺序逐条回套并记录输入/工作/显示/交付空间名称，任一素材跳过输入变换就退回。

## 完整例子

条件：3 台不同机身拍同一场访谈，素材分别为 LogC、S-Log3 和 Rec.709。每台机位单独做 1 个输入变换，统一进 1 个工作色彩空间，再把 1 台校准过的监视器设为 Rec.709 显示；同一张灰卡与肤色同屏，3 台肤色不一致就回到输入变换检查，不叠加风格 LUT 掩盖。

复算：3 个输入变换、1 个工作空间、1 个显示空间，按节点顺序逐条代回；任一素材跳过输入变换，最终监看都会偏色。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 三台机器拍同一场访谈，肤色却各不相同 | 逐机位写清输入变换再统一工作空间 | 工作空间、显示空间、交付空间分开写 | 每台机器的输入变换在节点上有名字，切点不跳色。 |
| 风格 LUT 直接套在 Log 素材上，高光被压两次 | 创意 LUT 只放一个，且在正确节点 | 一条多机位访谈用了三台不同机型 | 关掉风格 LUT 后画面技术仍成立，高光只被处理一次。 |
| 客户说画面偏色，但你不确定是屏幕还是调色 | 用校准过的监视器和灰卡/色卡复核 | 补救是逐机位做输入变换，再统一工作空间 | 灰阶与肤色在同一套显示变换下通过。 |

## 失败与修复

<ul>
<li><strong>三台机身套同一 LUT，A 机偏绿、B 机灰、C 机暗部发红</strong>：没有逐机位写输入变换就叠加风格 LUT；修复：逐机位建立输入变换，统一进同一个工作色彩空间后再加 1 个创意 LUT。</li>
<li><strong>调色师误判为灯光问题，反复重调仍偏色</strong>：用风格 LUT 掩盖输入错误，没有灰卡与肤色同屏对照；修复：关掉创意 LUT，用灰卡/色卡复核输入变换与显示变换是否一致。</li>
<li><strong>同一场访谈肤色始终对不上</strong>：显示空间与交付空间混用，监看不统一；修复：固定 1 台校准监视器与 Rec.709 显示变换，按节点顺序逐条回套。</li>
</ul>

<p>一条多机位访谈用了三台不同机型，后期把同一个“胶片 LUT”套在所有素材上。结果 A 机肤色偏绿，B 机高光发灰，C 机暗部发红。调色师以为是灯光问题，回头才发现输入变换根本没有分开。</p><p>补救是逐机位做输入变换，再统一工作空间。风格 LUT 只留一个，放在统一空间里。多机位的第一原则不是“看起来一样”，而是“转换先对”。</p>

<figure data-media-id="post-color-management-deep-check">
  <img src="/images/diagrams/zh/post-color-management-check-zh.svg" width="1280" height="720" alt="色彩管理：把 LUT 放在正确的位置 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“三台机器拍同一场访谈，肤色却各不相同”，优先动作是“逐机位写清输入变换再统一工作空间”，验证时看“每台机器的输入变换在节点上有名字，切点不跳色。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“三台机身套同一 LUT，A 机偏绿、B 机灰、C 机暗部发红：没有逐机位写输入变换就叠加风格 LUT；修复：逐机位建立输入变换，统一进同一个工作色彩空间后再加 1 个创意 LUT。”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“每个素材都有明确的输入变换。”作为第一项，配合“为每个机位单独建立输入变换，把 LogC、S-Log3、Rec.709 统一进同 1 个工作色彩空间。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收

<p>低成本：一次输入变换整理 + 一次显示校准，¥2,000–6,000。中成本：完整色彩管理、节点树、交接包，¥6,000–20,000。高成本：ACES 管线、HDR 双版本、现场 DIT 配合，¥20,000–60,000+。</p>

<ul><li>每个素材都有明确的输入变换。</li><li>工作空间、显示空间、交付空间分开写。</li><li>创意 LUT 只放一个，且在正确节点。</li><li>监视器已校准，灰阶/色卡通过。</li><li>参考帧标明学光还是学色。</li><li>交接包含 LUT、节点、限制清单。</li></ul>

## 可复用产出

<a href="../../assets/templates/color-management-record.zh.md" download>下载color management工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。



<figure class="article-photo" data-media-id="photo-post-lrt-broadcast-museum" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-lrt-broadcast-museum-400.webp 640w, /assets/media/derived/photo-post-lrt-broadcast-museum-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-lrt-broadcast-museum-800.webp" alt="色彩管理：把 LUT 放在正确的位置 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：色彩管理：把 LUT 放在正确的位置。 <span class="media-credit">摄影：Erwin Verbruggen · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-video-editor-011" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-editor-011-400.webp 640w, /assets/media/derived/photo-post-video-editor-011-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-editor-011-800.webp" alt="色彩管理：把 LUT 放在正确的位置 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：色彩管理：把 LUT 放在正确的位置。 <span class="media-credit">摄影：Amuzujoe · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [影像史：1839、1895、摄影史](https://context.tvcn.org/article/deep-image-history/)，下游读 [Log 素材：拍的时候想后期](https://shoot.tvcn.org/article/log-footage/)，横向读 [LUT：起点不是终点](https://post.tvcn.org/article/lut/)。

## 参考与延伸阅读

- [S24] [ACESCentral：ACES 色彩规范](https://acescentral.com/) — 2026-11-26 访问。用于核对「先分清四种空间」一节的术语/方法/规则（ACES 色彩规范，不是调色教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210132759/https://acescentral.com/)
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — 2026-11-26 访问。用于核对「LUT 放在哪：三个节点，不要乱穿」一节的术语/方法/规则（BT.709 高清电视参数，不是现场曝光建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210224903/https://www.itu.int/rec/R-REC-BT.709/en)
- [S30] [DaVinci Resolve：官方文档](https://www.blackmagicdesign.com/products/davinciresolve) — 2026-11-26 访问。用于核对「交接：把 LUT、节点和参考帧一起交」一节的术语/方法/规则（Resolve 官方产品/文档入口，不是第三方教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215135509/https://www.blackmagicdesign.com/products/davinciresolve)
<!-- SOURCES_END -->

