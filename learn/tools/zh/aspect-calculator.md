---
id: tools.calculator.aspect-calculator
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.aspect-calculator
translation_status: source
title: 画幅比计算器：最大裁切不等于安全构图
summary: 把 3840×2160 转成 9:16，最大裁切保留 1215×2160、约 31.64% 像素；先确认交付像素，再单独核对主体、动作和字幕安全区。
slug: aspect-calculator
aliases:
- aspect-calculator
canonical_site: tools
canonical_path: /article/aspect-calculator/
status: published
diagram: /images/diagrams/zh/aspect-calculator.svg
diagram_alt: 3840×2160 的 16:9 原片按 9:16 最大裁切得到 1215×2160，左右各裁约 1312.5 像素；随后还要按目标交付重新检查主体与字幕安全区
diagram_caption: 看左侧原片、中间 1215×2160 最大保留框和右侧交付检查：几何裁切只回答像素是否够，不回答主体是否安全；据此先定裁切位置，再用目标画幅预览核对动作与字幕。图中为 TVCN 原创示意，不是平台安全区规范。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S135, S128]
related: [shoot.camera.composition, formats.drama.vertical-drama, tools.delivery.delivery-specs]
source_kind: sourced
test_context: "文案与几何复算：未导入真实素材、未做平台预览或清晰度实测；3840×2160、9:16、1080×1920 交付假设及主体位置均为教学设定。"
known_failures: "已知失败：最大内接裁切不考虑主体位置、动作余量、字幕、平台二次裁切、像素比、变形或输出缩放；整数取整也会让保留比例产生小数差异。"
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="aspect-calculator-core">
  <img src="/images/diagrams/zh/aspect-calculator.svg" width="1280" height="720" alt="3840×2160 的 16:9 原片按 9:16 最大裁切得到 1215×2160，左右各裁约 1312.5 像素；随后还要按目标交付重新检查主体与字幕安全区">
  <figcaption>看左侧原片、中间 1215×2160 最大保留框和右侧交付检查：几何裁切只回答像素是否够，不回答主体是否安全；据此先定裁切位置，再用目标画幅预览核对动作与字幕。图中为 TVCN 原创示意，不是平台安全区规范。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-aspect-calculator-deep-check">
  <img src="/images/diagrams/zh/tools-aspect-calculator-check-zh.svg" width="1280" height="720" alt="画幅比计算器：最大裁切不等于安全构图 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：从源文件属性确认有效宽高；从交付清单写明目标比例与目标像素。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务是把宽高比换成明确的保留像素，再决定这个版本能不能交付。默认教学原片为 **3840×2160（16:9）**，目标为 **9:16**；因为原片偏宽，最大裁切保留 **1215×2160**，只保留约 **31.64%** 的像素，左右各裁约 1312.5 像素。

1215×2160 是几何最大值，不是安全构图。主体可能正好站在被裁掉的一侧，动作可能超出画面，字幕也可能被平台界面遮挡。先检查交付像素是否够，再单独确定裁切位置、主体与动作余量、字幕安全区，并在目标画幅预览里验收。

<!-- CALCULATOR -->

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 原片 3840×2160 | 源文件属性、相机录制规格或时间线信息 | 把代理分辨率当母版尺寸 |
| 目标比例 9:16 | 交付清单或项目 brief | 用“竖屏”代替明确的宽高比 |
| 目标像素与帧率 | 接收方现行书面规格 | 认为比例相同就代表所有交付参数相同 |
| 像素比与显示比例 | 源文件解释、剪辑/编码设置 | 忽略非方形像素或错误解释 |
| 主体与动作范围 | 完整素材回放、排练标记和分镜 | 只看海报帧或第一帧就锁定裁切 |
| 字幕与界面遮挡 | 目标平台预览、字幕安全区规范 | 把画面边缘以内都当作可放字幕 |
| 源片裁切、稳定与变形状态 | 镜头信息、机内模式和剪辑效果栈 | 对已裁切或已变形的画面再次盲算 |

适合从横版母版比较方图、4:5、9:16 等内接裁切，以及提前发现像素不足。它不决定创意裁切位置，不模拟镜头畸变、光学变形、防抖损失、平台二次裁切或字幕可读性；这些必须在目标画面中单独核对。

## 怎么做

1. 从源文件属性确认有效宽高，排除代理、显示缩放和边框；本例记录 3840×2160。
2. 从交付清单写明目标比例与目标像素；本例只把 9:16 当作几何目标，1080×1920 是另行声明的教学交付假设。
3. 比较源比例 3840÷2160 与目标比例 9÷16；源片更宽，所以保持高度、裁宽度。
4. 保持 2160 高，计算 2160×9÷16 = 1215 宽；按 widget 的整数取整记录 1215×2160。
5. 复算总裁切与保留像素比例，确认它不是“只剩一半高”或“横屏两边随便裁一点”。
6. 打开完整动作，确定裁切窗口的左右位置；主体、手、道具和关键视线都要在最大动作范围内保住。
7. 按目标像素检查是否需要缩小输出；本例 1215×2160 到 1080×1920 是等比缩小，但仍须检查实际编码质量。
8. 叠加目标交付的字幕与界面遮挡预览，检查字幕换行、安全区和平台二次裁切，最后导出样片签记。

先算几何，再看内容，是因为像素够并不代表构图成立；先看内容再算交付，也是同理。两步分开记录，修改裁切位置时不需要重算比例，修改比例时则必须重新核对整段动作。

## 完整例子

条件：以下全部是教学假设。源片 3840×2160、16:9、方形像素，无额外机内裁切；目标比例 9:16，另以 1080×1920 作为教学交付尺寸。没有导入真实素材或测试平台界面。

### 完整代入表

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 源比例 = 3840 ÷ 2160 | ≈ 1.7778，即 16:9 |
| 2 | 目标比例 = 9 ÷ 16 | 0.5625，即 9:16 |
| 3 | 源比例 > 目标比例，保持高度并裁宽 | 保留高度 2160px |
| 4 | 保留宽度 = 2160 × 9 ÷ 16 | 1215px，取整后 1215×2160 |
| 5 | 左右总裁切 = 3840 − 1215 | 2625px；居中时每侧约 1312.5px |
| 6 | 保留像素 = 1215 × 2160 | 2,624,400px |
| 7 | 保留比例 = 2,624,400 ÷ (3840 × 2160) | ≈ 31.64%；裁掉约 68.36% |
| 8 | 与 1080×1920 比较 | 等比缩小约 88.89%；不等于通过安全构图验收 |

最终决定：该几何裁切在像素数量上可缩至 1080×1920，但先不锁定居中裁切。逐镜头检查完整动作后再定左右位置；若关键主体无法保留，应改为原生竖屏重拍、重新安排拍摄或设计专门竖版，而不是放大被裁区域。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 保留像素达到交付尺寸 | 继续检查完整动作与字幕 | 导出目标画幅样片复核 | 目标分辨率与实际文件一致 |
| 主体在最大裁切之外 | 移动裁切窗口，必要时重新构图 | 原生竖屏补拍或单独设计版本 | 动作起止与关键道具都在画面内 |
| 左右都能放主体但动作会出框 | 缩小主体占比或延长镜头 | 改用更宽交付比例 | 最大动作范围通过预览 |
| 需要把 1215×2160 放大到 2160×3840 | 优先降低交付尺寸或重拍 | 明确接受放大并检查成片 | 目标尺寸实看细节，不只计算器通过 |
| 平台可能二次裁切 | 按当前预览重新画安全区 | 提交保守安全区版本 | 各界面状态下主体与字幕完整 |
| 源片已有防抖或机内裁切 | 按效果后的有效像素重算 | 关闭效果导出无裁切母版 | 有效宽高与效果栈一致 |
| 字幕横排换成竖屏后过长 | 重新断行并调整位置 | 缩短译文或单独制作字幕版 | 目标画幅下可读且不遮主体 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 计算结果被当成安全区 | 最大内接裁切只描述几何边界 | 另外记录主体、动作、字幕和界面遮挡范围 |
| 横屏裁竖屏后人物只剩半边 | 居中裁切没有按内容定位 | 逐镜头移动裁切窗口或重新拍摄 |
| 保留像素显示约 32% | 原片面积远大于 9:16 内接框 | 复核 1215×2160 与 2,624,400px，不误当计算错误 |
| 左右裁切每边写成 1312px | 忽略 0.5px 取整差异 | 记录理论值 1312.5px 与实现中的像素对齐规则 |
| 比例正确但画面被拉伸 | 输出尺寸不是同一比例，或像素比解释错误 | 等比缩放并检查源/序列/输出像素比 |
| 预览没裁，平台发布后却裁了 | 未使用目标地区与版本的界面预览 | 按当前预览重画安全区并导出验证 |
| 放大后细节仍不合格 | 1215×2160 不足以覆盖更高输出尺寸 | 改用原始高分辨率版本、原生竖拍或降低尺寸 |

### 别踩

不要把最大裁切框叫作安全构图；不要只看静帧决定整个镜头；不要忽略代理和机内裁切；不要用非等比拉伸补比例；不要在没有目标预览时声称字幕一定不会被遮挡。

## 验收清单

- [ ] 源片有效尺寸确认为 3840×2160，代理、显示缩放和额外裁切已排除。
- [ ] 目标 9:16 与交付像素分别记录，1080×1920 被标为教学假设。
- [ ] 源比例与目标比例比较正确，保留 1215×2160 且整数取整可复现。
- [ ] 左右总裁切 2625px、居中每侧约 1312.5px 已记录。
- [ ] 保留像素 2,624,400、约 31.64%，裁掉约 68.36%，没有误写成只丢一半。
- [ ] 裁切位置按完整动作确定，主体、手、道具和关键视线均未被切掉。
- [ ] 目标画幅下的字幕、界面遮挡与可能的二次裁切已逐项检查。
- [ ] 导出样片的实际尺寸、比例和观感通过复核，示例未被写成平台规范。

## 可复用产出

<a href="../../assets/templates/aspect-calculator-record.zh.md" download>下载画幅转换与安全构图核对记录模板（Markdown）</a>

模板包含源片有效尺寸、目标比例、保留像素、裁切位置、完整动作范围、字幕安全区和导出验收。每个镜头或版本新增一行，裁切位置改变时保留原方案以便回退。

## 边界

- 计算器只求目标比例下的最大内接整数裁切，不选择创意位置，也不证明主体、动作、字幕或平台界面安全。
- 3840×2160、9:16 与 1080×1920 均为教学设定；本页没有真实素材、平台预览或清晰度实测。
- 模型不处理像素比、变形镜头、防抖、额外裁切、二次裁切或非等比输出；这些必须按实际文件与效果栈核对。
- 最终以目标交付文件、目标画幅播放和接收方预览验收；最大像素够用只是其中一个条件。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《画幅比计算器：最大裁切不等于安全构图》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 37 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。





<figure class="article-photo" data-media-id="photo-tools-five-d-mount-cinema-camera-lenses-02" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-five-d-mount-cinema-camera-lenses-02-400.webp 640w, /assets/media/derived/photo-tools-five-d-mount-cinema-camera-lenses-02-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-five-d-mount-cinema-camera-lenses-02-800.webp" alt="画幅比计算器：最大裁切不等于安全构图 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：画幅比计算器：最大裁切不等于安全构图。 <span class="media-credit">摄影：JosephCoston · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-datavideo-hs-4000-portable-video-switcher-2025072611" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-datavideo-hs-4000-portable-video-switcher-2025072611-400.webp 640w, /assets/media/derived/photo-tools-datavideo-hs-4000-portable-video-switcher-2025072611-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-datavideo-hs-4000-portable-video-switcher-2025072611-800.webp" alt="画幅比计算器：最大裁切不等于安全构图 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：画幅比计算器：最大裁切不等于安全构图。 <span class="media-credit">摄影：TurnOnTheNight · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S135] [Panasonic：Lumix 支持](https://www.panasonic.com/global/consumer/lumix/support.html)。官方入口登记于 2026-12-16。用于核对核对机身说明书与录制规格；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）
- [S128] [LEE Filters：LEE Filters](https://www.leefilters.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜与照明色纸资料；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

