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
content_type: practical-guide
formats: []
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-color-management-aces-core">
  <img src="/images/diagrams/zh/cr-post-color-management-aces-zh.svg" width="1280" height="720" alt="多机位色彩管理：3 台不同相机进 1 条时间线怎么统一 四步检查示意图">
  <figcaption>看多机位色彩：3 台相机分别解释输入、统一时间线、色卡对齐并逐切点查肤色。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-post-color-management-aces-deep-check">
  <img src="/images/diagrams/zh/post-post-color-management-aces-check-zh.svg" width="1280" height="720" alt="多机位色彩管理：3 台不同相机进 1 条时间线怎么统一 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：多机位色彩统一 4 步：正确识别输入色彩空间、统一到 1 个时间线色彩空间、用色卡对齐白平衡曝光、逐镜微调肤色。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 多机位色彩管理：3 台不同相机进 1 条时间线怎么统一相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 识别输入：逐台记录相机色彩模式（Log 曲线、色域、伽马）与帧率，导入时按对应输入变换解释，不默认全当 Rec.709。
2. 建统一时间线：选择 1 个工作色彩空间如 DaVinci Wide Gamut 或 ACES，把 3 台素材各自转换进来，渲染测试 1 条。
3. 对色卡：在 3 台机器前各拍 5 秒色卡，用矢量示波器对齐白平衡与饱和度，曝光以 18% 灰卡对齐。
4. 逐镜接肤色：主机位定肤色基准，副机位用偏移或曲线匹配，检查切换处肤色跳变不超过可辨阈值。
<a href="../../assets/templates/post-color-management-aces-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：3 台相机、色卡 1 块、每台色卡 5 秒。复算：3 台 × 5 秒 = 15 秒色卡素材；后续每个切换点检查 1 次肤色，60 秒成片按 12 个切点计共检查 12 次；白平衡以中性灰矢量示波器落在中心为基准。复测：切点前后 2 帧肤色色相差控制在 5 度以内。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「识别输入」这一步没有达到记录要求 | 先停下核对「识别输入」的输入与记录，确认问题来源后再继续 | 重做「识别输入」并留下 1 条可复算结果 |
| 「建统一时间线」这一步没有达到记录要求 | 先停下核对「建统一时间线」的输入与记录，确认问题来源后再继续 | 重做「建统一时间线」并留下 1 条可复算结果 |
| 「对色卡」这一步没有达到记录要求 | 先停下核对「对色卡」的输入与记录，确认问题来源后再继续 | 重做「对色卡」并留下 1 条可复算结果 |
| 「逐镜接肤色」这一步没有达到记录要求 | 先停下核对「逐镜接肤色」的输入与记录，确认问题来源后再继续 | 重做「逐镜接肤色」并留下 1 条可复算结果 |

## 失败与修复
- 「识别输入」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「识别输入」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「建统一时间线」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「建统一时间线」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「对色卡」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「对色卡」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：识别输入：逐台记录相机色彩模式（Log 曲线、色域、伽马）与帧率，导入时按对应输入变换解释，不默认全当 Rec.709。
- [ ] 第2步完成：建统一时间线：选择 1 个工作色彩空间如 DaVinci Wide Gamut 或 ACES，把 3 台素材各自转换进来，渲染测试 1 条。
- [ ] 第3步完成：对色卡：在 3 台机器前各拍 5 秒色卡，用矢量示波器对齐白平衡与饱和度，曝光以 18% 灰卡对齐。
- [ ] 第4步完成：逐镜接肤色：主机位定肤色基准，副机位用偏移或曲线匹配，检查切换处肤色跳变不超过可辨阈值。

## 同站延伸
<a href="../post-roughcut-notes-batch/">粗剪反馈整理：把 50 条意见合并成 10 个决策</a> · <a href="../post-export-bitrate-ladder/">导出码率阶梯：同 1 条片 3 个版本怎么不糊</a>
<figure class="article-photo" data-media-id="photo-post-pof-osan-ab-grading-usace-p15141coll5-10495" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-400.webp 640w, /assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-pof-osan-ab-grading-usace-p15141coll5-10495-800.webp" alt="多机位色彩管理：3 台不同相机进 1 条时间线怎么统一 相关场景与器材的图库示意照片" width="1280" height="874" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：多机位色彩管理：3 台不同相机进 1 条时间线怎么统一。 <span class="media-credit">摄影：Wikimedia Commons contributor · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。剪辑、调色与声音参数会随软件版本、播放设备和监听环境变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
