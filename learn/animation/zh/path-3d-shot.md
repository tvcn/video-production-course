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
content_type: practical-guide
formats: ["animation-comic"]
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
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
设定：5 秒、24fps、1 镜头、3 材质、2 盏灯。复算：5 秒 × 24fps = 120 帧；64 与 128 采样各测 1 帧，选 128 采样后全部 120 帧；交付母版 1 条、工程 1 份、静帧 2 张共 4 件。复测：检查第 1 帧与第 120 帧相机位置一致。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 5 天 3D 单镜头路径第 2 天材质就超时 | 把材质从 6 种减到 3 种并复用 | 资产列表只剩 3 种材质 |
| 白模阶段看不出主体 | 相机离物体太远 | 主体占画面高度 60% 以上 |
| 第 4 天渲染超过 8 小时 | 采样保持 128 但分辨率降到 1080p | 120 帧渲染在 8 小时内完成 |
| 合成后画面发灰 | 环境光过强冲淡对比 | 背景与主体亮度差大于 2 档 |

## 失败与修复

下面逐条列出「5 天 3D 单镜头学习路径」在现场最容易出现的失败与误读；“5 天 3D 单镜头学习路径”这张表只回答两件事：怎么改，改完从哪看出来；术语不必背。
- 症状：白模比例头重脚轻；原因：物体缩放未按真实单位；修复：按米制重新缩放并核对相机高度。
- 症状：材质反光像塑料；原因：粗糙度统一设为 0.1；修复：按材质分别设 0.35–0.6 粗糙度。
- 症状：渲染帧有噪点；原因：采样保持 64；修复：改用 128 采样并重渲该帧。

<figure data-media-id="animation-path-3d-shot-deep-check">
  <img src="/images/diagrams/zh/animation-path-3d-shot-check-zh.svg" width="1280" height="720" alt="5 天 3D 单镜头学习路径 开工前三步现场核对示意图">
</figure>

## 验收
- [ ] 5 天每天 1 个阶段，5 份阶段文件齐全
- [ ] 成片 5 秒、24fps、120 帧
- [ ] 材质不超过 3 种且授权来源已记录
- [ ] 灯光为 2 盏加 1 个环境光且有静帧确认
- [ ] 64 与 128 采样对比静帧各 1 张
- [ ] 母版、工程双份备份且文件名带版本号

## 同站延伸
<a href="../template-animatic-sheet/">动画样片表：6 镜节奏检查模板</a> · <a href="../template-rig-checklist/">绑定交付检查表：3 条骨骼链测试模板</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
