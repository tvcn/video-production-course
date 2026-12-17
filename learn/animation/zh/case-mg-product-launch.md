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
条件：30 秒、3 场景、4 图层、25fps。复算：每场景 10 秒 × 25fps = 250 帧，3 场景合计 750 帧；4 图层各 1 套命名，导出 1 个母版加 1 个无字版共 2 个文件。复测：逐场景抽查第 1 帧、第 125 帧与第 250 帧，图层数量均为 4。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 30 秒 MG 产品发布短片某场景同时出现 2 个卖点 | 删到 1 个卖点，把第二个数字移到下一场景 | 每场景只保留 1 个数字和 1 个动作 |
| 文字层挡住产品主体 | 把文字移到画面左侧 1/3 安全区 | 缩到手机宽度后产品仍完整 |
| 品牌色在不同场景偏色 | 从品牌表复制色值并锁定图层样式 | 三场景同一色块取样一致 |
| 导出后发现超过 4 个图层 | 合并重复背景层，删除未用空层 | 图层面板计数回到 4 |

## 失败与修复
- 症状：数字出场太晚看不清；原因：第 5 秒才入且只停 1 秒；修复：提前到第 4 秒并停留 2 秒。
- 症状：产品边缘锯齿；原因：缩放超过 120% 且未开高质量；修复：回到 100% 尺寸并开启高质量缩放。
- 症状：无字版仍带水印；原因：隐藏层未删除只关了眼睛；修复：删除水印层再重新导出。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“30 秒 MG 产品发布短片某场景同时出现 2 个卖点”，优先动作是“删到 1 个卖点，把第二个数字移到下一场景”，验证时看“每场景只保留 1 个数字和 1 个动作”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“症状：数字出场太晚看不清；原因：第 5 秒才入且只停 1 秒；修复：提前到第 4 秒并停留 2 秒。”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“全片 30 秒、3 场景各 10 秒、共 750 帧”作为第一项，配合“把 30 秒分成 3 场景各 10 秒，每场景只写 1 个卖点、1 个数字和 1 个产品画面。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 全片 30 秒、3 场景各 10 秒、共 750 帧
- [ ] 图层固定 4 个且命名符合 bg/product/type/data
- [ ] 3 个场景各只有 1 个卖点和 1 个数字
- [ ] 字体与色值来自品牌表，无未授权素材
- [ ] 导出 1 个母版和 1 个无字版共 2 个文件
- [ ] 手机宽度下产品或数字不被裁切

## 同站延伸
<a href="../case-3d-arch-walkthrough/">案例拆解：45 秒 3D 建筑漫游的单镜头路径</a> · <a href="../case-2d-explainer-60s/">案例拆解：60 秒 2D 科普动画的 8 图层拆解</a>
<p>延伸阅读：<a href="https://animation.tvcn.org/article/2d-animation/">2D 动画基础</a> · <a href="https://animation.tvcn.org/article/animation-principles/">动画十二原则</a></p>
## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 成片 30 秒、3 个场景（确认方式：脚本按 10 秒分段） |
| 设备与环境 | 把 30 秒分成 3 场景各 10 秒 |
| 观测结果 | 全片 30 秒、3 场景各 10 秒、共 750 帧 |
| 失效条件 | 症状：数字出场太晚看不清；原因：第 5 秒才入且只停 1 秒；修复：提前到第 4 秒并停留 2 秒。 |



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-36" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-36-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-36-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-36-800.webp" alt="案例拆解：30 秒 MG 产品发布短片的 4 图层节奏 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：案例拆解：30 秒 MG 产品发布短片的 4 图层节奏。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-simart-studio-2023" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-simart-studio-2023-400.webp 640w, /assets/media/derived/photo-animation-simart-studio-2023-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-simart-studio-2023-800.webp" alt="案例拆解：30 秒 MG 产品发布短片的 4 图层节奏 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="558" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：案例拆解：30 秒 MG 产品发布短片的 4 图层节奏。 <span class="media-credit">摄影：Alisahib2001 · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
