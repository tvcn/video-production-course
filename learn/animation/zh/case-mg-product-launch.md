---
id: animation.case.case-mg-product-launch
site: animation
type: case
lang: zh
route_role: core
translation_key: animation.case.case-mg-product-launch
translation_status: source
title: "案例拆解：30 秒 MG 产品发布短片的 4 图层节奏"
summary: "用 30 秒、4 个图层和 3 个场景说明 MG 产品发布短片：把卖点、数字、产品图与行动页按帧数拆开。"
slug: case-mg-product-launch
aliases: [case-mg-product-launch]
canonical_site: animation
canonical_path: /article/case-mg-product-launch/
status: published
difficulty: beginner
stage: animation
format: case-study
diagram: /images/diagrams/zh/cr-case-mg-product-launch-zh.svg
diagram_alt: "案例拆解：30 秒 MG 产品发布短片的 4 图层节奏 四步检查示意图"
diagram_caption: "看 3 个 10 秒场景与 4 图层进场顺序：每场景只讲一个卖点，数字第 5 秒才出现。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["product-ecommerce", "animation-comic", "motion-graphics-loop"]
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<p>任务：小团队要在 5 天内交付一条 30 秒 MG 产品发布短片，画面含 4 个图层、3 个场景，需要把每层时长、出场顺序和交付检查写成表。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="case-mg-product-launch-core">
  <img src="/images/diagrams/zh/cr-case-mg-product-launch-zh.svg" width="1280" height="720" alt="案例拆解：30 秒 MG 产品发布短片的 4 图层节奏 四步检查示意图">
  <figcaption>看 3 个 10 秒场景与 4 图层进场顺序：每场景只讲一个卖点，数字第 5 秒才出现。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：30 秒分成 3 场景各 10 秒，每场景 1 个核心卖点；4 个图层按背景、产品、文字、数字依次出现，导出前逐层核对图层数不超 4。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 成片 30 秒、3 个场景 | 脚本按 10 秒分段 | 需要实拍人物试用的产品片 |
| 4 个图层、无第三方素材 | 图层命名与授权表 | 必须使用未授权品牌字体的项目 |

## 怎么做
1. 把 30 秒分成 3 场景各 10 秒，每场景只写 1 个卖点、1 个数字和 1 个产品画面。
2. 在合成工程里建 4 个图层并统一命名：bg、product、type、data，颜色与字体从品牌表抄入。
3. 给每个图层写进出点：背景 0 秒起，产品第 2 秒入，文字第 3 秒入，数字第 5 秒入。
4. 导出 1080p/25fps 母版，按 4 图层检查表和 3 场景分镜逐项对照，再交 1 份无字版。
<a href="../../assets/templates/case-mg-product-launch-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：30 秒、3 场景、4 图层、25fps。复算：每场景 10 秒 × 25fps = 250 帧，3 场景合计 750 帧；4 图层各 1 套命名，导出 1 个母版加 1 个无字版共 2 个文件。复测：逐场景抽查第 1 帧、第 125 帧与第 250 帧，图层数量均为 4。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 30 秒 MG 产品发布短片某场景同时出现 2 个卖点 | 删到 1 个卖点，把第二个数字移到下一场景 | 每场景只保留 1 个数字和 1 个动作 |
| 文字层挡住产品主体 | 把文字移到画面左侧 1/3 安全区 | 缩到手机宽度后产品仍完整 |
| 品牌色在不同场景偏色 | 从品牌表复制色值并锁定图层样式 | 三场景同一色块取样一致 |
| 导出后发现超过 4 个图层 | 合并重复背景层，删除未用空层 | 图层面板计数回到 4 |

## 失败与修复

下面逐条列出「案例拆解」在现场最容易出现的失败与误读；每项都按“案例拆解：30 秒 MG 产品发布短片的 4 图层节奏”的实际动作写清修改点与观察点，背术语不算掌握。
- 症状：数字出场太晚看不清；原因：第 5 秒才入且只停 1 秒；修复：提前到第 4 秒并停留 2 秒。
- 症状：产品边缘锯齿；原因：缩放超过 120% 且未开高质量；修复：回到 100% 尺寸并开启高质量缩放。
- 症状：无字版仍带水印；原因：隐藏层未删除只关了眼睛；修复：删除水印层再重新导出。

## 验收
- [ ] 全片 30 秒、3 场景各 10 秒、共 750 帧
- [ ] 图层固定 4 个且命名符合 bg/product/type/data
- [ ] 3 个场景各只有 1 个卖点和 1 个数字
- [ ] 字体与色值来自品牌表，无未授权素材
- [ ] 导出 1 个母版和 1 个无字版共 2 个文件
- [ ] 手机宽度下产品或数字不被裁切

## 同站延伸
<a href="../case-3d-arch-walkthrough/">案例拆解：45 秒 3D 建筑漫游的单镜头路径</a> · <a href="../case-2d-explainer-60s/">案例拆解：60 秒 2D 科普动画的 8 图层拆解</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
