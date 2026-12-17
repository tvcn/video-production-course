---
id: animation.path.path-3d-shot
site: animation
type: path
lang: zh
route_role: core
translation_key: animation.path.path-3d-shot
translation_status: source
title: "5 天 3D 单镜头学习路径"
summary: "用 5 天、1 台电脑和现成模型完成 5 秒 3D 单镜头：第 1 天白模、第 2 天材质、第 3 天灯光、第 4 天渲染、第 5 天合成交付。"
slug: path-3d-shot
aliases: [path-3d-shot]
canonical_site: animation
canonical_path: /article/path-3d-shot/
status: published
difficulty: intermediate
stage: animation
format: learning-path
diagram: /images/diagrams/zh/cr-path-3d-shot-zh.svg
diagram_alt: "5 天 3D 单镜头学习路径 四步检查示意图"
diagram_caption: "看 5 天 5 阶段：白模、材质、灯光、渲染、交付，每个阶段都有可检查文件。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>任务：有基础建模概念的个人要在 5 天内走完一个 5 秒 3D 单镜头，按白模、材质、灯光、渲染、交付 5 个阶段各交 1 件文件。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="path-3d-shot-core">
  <img src="/images/diagrams/zh/cr-path-3d-shot-zh.svg" width="1280" height="720" alt="5 天 3D 单镜头学习路径 四步检查示意图">
  <figcaption>看 5 天 5 阶段：白模、材质、灯光、渲染、交付，每个阶段都有可检查文件。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：5 天每天只推进一步，单镜头 5 秒按 24fps 共 120 帧；先确认白模比例和相机，再进入材质与灯光，渲染至少保留 2 个采样档对比。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 个人、5 天、5 秒、1 镜头 | 日历每天 1 个阶段 | 需要角色绑定和动画的复杂镜头 |
| 现成模型、24fps、120 帧 | 资产清单与帧数检查 | 依赖未授权模型库的商业交付 |

## 怎么做
1. 第 1 天用白模摆好 3 个主要物体和 1 台相机，锁定 5 秒内镜头起止位置。
2. 第 2 天只给 3 种材质，记录每种材质的颜色、粗糙度和来源授权。
3. 第 3 天布 2 盏灯加 1 个环境光，拍 1 张静帧确认主体亮度和背景分离。
4. 第 4 天比较 64 与 128 采样静帧，选定档位渲染 120 帧；第 5 天合成并导出母版。
<a href="../../assets/templates/path-3d-shot-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：5 秒、24fps、1 镜头、3 材质、2 盏灯。复算：5 秒 × 24fps = 120 帧；64 与 128 采样各测 1 帧，选 128 采样后全部 120 帧；交付母版 1 条、工程 1 份、静帧 2 张共 4 件。复测：检查第 1 帧与第 120 帧相机位置一致。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 5 天 3D 单镜头路径第 2 天材质就超时 | 把材质从 6 种减到 3 种并复用 | 资产列表只剩 3 种材质 |
| 白模阶段看不出主体 | 相机离物体太远 | 主体占画面高度 60% 以上 |
| 第 4 天渲染超过 8 小时 | 采样保持 128 但分辨率降到 1080p | 120 帧渲染在 8 小时内完成 |
| 合成后画面发灰 | 环境光过强冲淡对比 | 背景与主体亮度差大于 2 档 |

## 失败与修复
- 症状：白模比例头重脚轻；原因：物体缩放未按真实单位；修复：按米制重新缩放并核对相机高度。
- 症状：材质反光像塑料；原因：粗糙度统一设为 0.1；修复：按材质分别设 0.35–0.6 粗糙度。
- 症状：渲染帧有噪点；原因：采样保持 64；修复：改用 128 采样并重渲该帧。

<figure data-media-id="animation-path-3d-shot-deep-check">
  <img src="/images/diagrams/zh/animation-path-3d-shot-check-zh.svg" width="1280" height="720" alt="5 天 3D 单镜头学习路径 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“5 天 3D 单镜头路径第 2 天材质就超时”，优先动作是“把材质从 6 种减到 3 种并复用”，验证时看“资产列表只剩 3 种材质”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“5 天每天 1 个阶段，5 份阶段文件齐全”作为第一项，配合“第 1 天用白模摆好 3 个主要物体和 1 台相机，锁定 5 秒内镜头起止位置。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 5 天每天 1 个阶段，5 份阶段文件齐全
- [ ] 成片 5 秒、24fps、120 帧
- [ ] 材质不超过 3 种且授权来源已记录
- [ ] 灯光为 2 盏加 1 个环境光且有静帧确认
- [ ] 64 与 128 采样对比静帧各 1 张
- [ ] 母版、工程双份备份且文件名带版本号

## 同站延伸
<a href="../template-animatic-sheet/">动画样片表：6 镜节奏检查模板</a> · <a href="../template-rig-checklist/">绑定交付检查表：3 条骨骼链测试模板</a>
<p>延伸阅读：<a href="https://animation.tvcn.org/article/2d-animation/">2D 动画基础</a> · <a href="https://animation.tvcn.org/article/animation-principles/">动画十二原则</a></p>
## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 个人、5 天、5 秒、1 镜头（确认方式：日历每天 1 个阶段） |
| 设备与环境 | 第 1 天用白模摆好 3 个主要物体和 1 台相机 |
| 观测结果 | 5 天每天 1 个阶段，5 份阶段文件齐全 |
| 失效条件 | 症状：白模比例头重脚轻；原因：物体缩放未按真实单位；修复：按米制重新缩放并核对相机高度。 |



<figure class="article-photo" data-media-id="photo-animation-brandon-kutcha-creating-origami-animation-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-brandon-kutcha-creating-origami-animation-2-400.webp 640w, /assets/media/derived/photo-animation-brandon-kutcha-creating-origami-animation-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-brandon-kutcha-creating-origami-animation-2-800.webp" alt="5 天 3D 单镜头学习路径 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：5 天 3D 单镜头学习路径。 <span class="media-credit">摄影：Intel Free Press · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
