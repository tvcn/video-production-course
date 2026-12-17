---
id: post.article.post-color-management-aces
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-color-management-aces
translation_status: source
title: "多机位色彩管理：3 台不同相机进 1 条时间线怎么统一"
summary: "3 台不同品牌相机同场混剪，先把每台素材按 Log 或 Rec.709 正确解释，再统一到同一输出色彩空间，用色卡对白平衡与曝光，最后逐镜接肤色。"
slug: post-color-management-aces
aliases: [post-color-management-aces]
canonical_site: post
canonical_path: /article/post-color-management-aces/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/zh/cr-post-color-management-aces-zh.svg
diagram_alt: "多机位色彩管理：3 台不同相机进 1 条时间线怎么统一 四步检查示意图"
diagram_caption: "看多机位色彩：3 台相机分别解释输入、统一时间线、色卡对齐并逐切点查肤色。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<!-- DEEP_DIVE_START -->
<p>任务：围绕“多机位色彩管理：3 台不同相机进 1 条时间线怎么统一”，多机位色彩统一 4 步：正确识别输入色彩空间、统一到 1 个时间线色彩空间、用色卡对齐白平衡曝光、逐镜微调肤色。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-color-management-aces-core">
  <img src="/images/diagrams/zh/cr-post-color-management-aces-zh.svg" width="1280" height="720" alt="多机位色彩管理：3 台不同相机进 1 条时间线怎么统一 四步检查示意图">
  <figcaption>看多机位色彩：3 台相机分别解释输入、统一时间线、色卡对齐并逐切点查肤色。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-color-management-aces-deep-check">
  <img src="/images/diagrams/zh/post-post-color-management-aces-check-zh.svg" width="1280" height="720" alt="多机位色彩管理：3 台不同相机进 1 条时间线怎么统一 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：识别输入；建统一时间线。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论
结论：多机位色彩统一 4 步：正确识别输入色彩空间、统一到 1 个时间线色彩空间、用色卡对齐白平衡曝光、逐镜微调肤色。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 多机位色彩管理：3 台不同相机进 1 条时间线怎么统一相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 识别输入：逐台记录相机色彩模式（Log 曲线、色域、伽马）与帧率，导入时按对应输入变换解释，不默认全当 Rec.709。
2. 建统一时间线：选择 1 个工作色彩空间如 DaVinci Wide Gamut 或 ACES，把 3 台素材各自转换进来，渲染测试 1 条。
3. 对色卡：在 3 台机器前各拍 5 秒色卡，用矢量示波器对齐白平衡与饱和度，曝光以 18% 灰卡对齐。
4. 逐镜接肤色：主机位定肤色基准，副机位用偏移或曲线匹配，检查切换处肤色跳变不超过可辨阈值。
<a href="../../assets/templates/post-color-management-aces-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：3 台相机、色卡 1 块、每台色卡 5 秒。复算：3 台 × 5 秒 = 15 秒色卡素材；后续每个切换点检查 1 次肤色，60 秒成片按 12 个切点计共检查 12 次；白平衡以中性灰矢量示波器落在中心为基准。复测：切点前后 2 帧肤色色相差控制在 5 度以内。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 多机位色彩管理：3 台不同相机进 1 条时间线怎么统一第1步：识别输入出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“识别输入”重做并留下 1 条可复算结果 |
| 多机位色彩管理：3 台不同相机进 1 条时间线怎么统一第2步：建统一时间线出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“建统一时间线”重做并留下 1 条可复算结果 |
| 多机位色彩管理：3 台不同相机进 1 条时间线怎么统一第3步：对色卡出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“对色卡”重做并留下 1 条可复算结果 |
| 多机位色彩管理：3 台不同相机进 1 条时间线怎么统一第4步：逐镜接肤色出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“逐镜接肤色”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：识别输入没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：建统一时间线没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：对色卡没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“多机位色彩管理：3 台不同相机进 1 条时间线怎么统一第1步：识别输入出现偏差”，优先动作是“停在第1步核对输入与记录，再决定是否继续”，验证时看“按第1步“识别输入”重做并留下 1 条可复算结果”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“第1步完成：识别输入：逐台记录相机色彩模式（Log 曲线、色域、伽马）与帧率，导入时按对应输入变换解释，不默认全当 Rec.709。”作为第一项，配合“识别输入：逐台记录相机色彩模式（Log 曲线、色域、伽马）与帧率，导入时按对应输入变换解释，不默认全当 Rec.709。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 第1步完成：识别输入：逐台记录相机色彩模式（Log 曲线、色域、伽马）与帧率，导入时按对应输入变换解释，不默认全当 Rec.709。
- [ ] 第2步完成：建统一时间线：选择 1 个工作色彩空间如 DaVinci Wide Gamut 或 ACES，把 3 台素材各自转换进来，渲染测试 1 条。
- [ ] 第3步完成：对色卡：在 3 台机器前各拍 5 秒色卡，用矢量示波器对齐白平衡与饱和度，曝光以 18% 灰卡对齐。
- [ ] 第4步完成：逐镜接肤色：主机位定肤色基准，副机位用偏移或曲线匹配，检查切换处肤色跳变不超过可辨阈值。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-roughcut-notes-batch/">粗剪反馈整理：把 50 条意见合并成 10 个决策</a> · <a href="../post-export-bitrate-ladder/">导出码率阶梯：同 1 条片 3 个版本怎么不糊</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<figure class="article-photo" data-media-id="photo-post-pof-osan-ab-grading-usace-p15141coll5-10495" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-400.webp 640w, /assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-800.webp" alt="多机位色彩管理：3 台不同相机进 1 条时间线怎么统一 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="874" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：多机位色彩管理：3 台不同相机进 1 条时间线怎么统一。 <span class="media-credit">摄影：Wikimedia Commons contributor · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
