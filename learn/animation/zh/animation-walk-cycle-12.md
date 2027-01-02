---
id: animation.article.animation-walk-cycle-12
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.article.animation-walk-cycle-12
translation_status: source
title: "走路循环 12 帧：4 个关键姿势怎么排"
summary: "走路循环 12 帧按 4 个关键姿势排：接触、下沉、经过、上升各占 3 帧，左右脚镜像成 24 帧完整循环，脚步不滑靠接触帧锁地面。"
slug: animation-walk-cycle-12
aliases: [animation-walk-cycle-12]
canonical_site: animation
canonical_path: /article/animation-walk-cycle-12/
status: published
difficulty: intermediate
stage: animate
format: animation
diagram: /images/diagrams/zh/cr-animation-walk-cycle-12-zh.svg
diagram_alt: "走路循环 12 帧：4 个关键姿势怎么排 四步检查示意图"
diagram_caption: "看走路循环：接触、下沉、经过、上升各 3 帧，镜像成 24 帧 1 秒完整循环。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="animation-walk-cycle-12-core">
  <img src="/images/diagrams/zh/cr-animation-walk-cycle-12-zh.svg" width="1280" height="720" alt="走路循环 12 帧：4 个关键姿势怎么排 四步检查示意图">
  <figcaption>看走路循环：接触、下沉、经过、上升各 3 帧，镜像成 24 帧 1 秒完整循环。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-animation-walk-cycle-12-deep-check">
  <img src="/images/diagrams/zh/animation-animation-walk-cycle-12-check-zh.svg" width="1280" height="720" alt="走路循环 12 帧：4 个关键姿势怎么排 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：走路循环 4 姿势：接触 3 帧、下沉 3 帧、经过 3 帧、上升 3 帧共 12 帧，镜像后 24 帧完整循环。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 走路循环 12 帧：4 个关键姿势怎么排相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |

## 怎么做
1. 画接触帧：前后脚同时落地，前脚跟着地、后脚脚尖离地，锁定地面接触点。
2. 画下沉与经过：接触后 3 帧身体最低为下沉，再 3 帧支撑腿伸直、另一腿经过为经过姿势。
3. 画上升与镜像：再 3 帧身体最高为上升，完成半循环后水平镜像得到另半边 12 帧。
4. 循环检查：把 24 帧首尾相接播放 3 圈，检查脚是否滑、重心是否左右晃动。
<a href="../../assets/templates/animation-walk-cycle-12-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：半循环 12 帧、全循环 24 帧、每姿势 3 帧。复算：4 × 3 = 12 帧，镜像 12 × 2 = 24 帧；24fps 下 1 圈 24 ÷ 24 = 1 秒，2 步每秒；若 8 帧半循环则全循环 16 帧、每 0.67 秒 1 圈速度更快。复测：循环 3 圈共 3 秒，接触帧脚底位移不超过 1 像素。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 「画接触帧」这一步没有达到记录要求 | 先停下核对「画接触帧」的输入与记录，确认问题来源后再继续 | 重做「画接触帧」并留下 1 条可复算结果 |
| 「画下沉与经过」这一步没有达到记录要求 | 先停下核对「画下沉与经过」的输入与记录，确认问题来源后再继续 | 重做「画下沉与经过」并留下 1 条可复算结果 |
| 「画上升与镜像」这一步没有达到记录要求 | 先停下核对「画上升与镜像」的输入与记录，确认问题来源后再继续 | 重做「画上升与镜像」并留下 1 条可复算结果 |
| 「循环检查」这一步没有达到记录要求 | 先停下核对「循环检查」的输入与记录，确认问题来源后再继续 | 重做「循环检查」并留下 1 条可复算结果 |

## 失败与修复
- 「画接触帧」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「画接触帧」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「画下沉与经过」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「画下沉与经过」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。
- 「画上升与镜像」没有留下可核对的输入、结果或复测记录：通常是为了赶进度跳过该步的确认；回到「画上升与镜像」按步骤重做，把 1 个输入、1 次计算和 1 次复测补齐，再往下走。

## 验收
- [ ] 第1步完成：画接触帧：前后脚同时落地，前脚跟着地、后脚脚尖离地，锁定地面接触点。
- [ ] 第2步完成：画下沉与经过：接触后 3 帧身体最低为下沉，再 3 帧支撑腿伸直、另一腿经过为经过姿势。
- [ ] 第3步完成：画上升与镜像：再 3 帧身体最高为上升，完成半循环后水平镜像得到另半边 12 帧。
- [ ] 第4步完成：循环检查：把 24 帧首尾相接播放 3 圈，检查脚是否滑、重心是否左右晃动。

## 同站延伸
<a href="../animation-squash-stretch/">挤压拉伸：球落地反弹的 3 个变形节点</a> · <a href="../animation-lip-sync-vowels/">口型同步：8 个口型怎么覆盖 90% 对白</a>
<figure class="article-photo" data-media-id="photo-animation-michael-joseph-mcdonald-creating-stop-motion-ani" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-michael-joseph-mcdonald-creating-stop-motion-ani-400.webp 640w, /assets/media/derived/photo-animation-michael-joseph-mcdonald-creating-stop-motion-ani-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-michael-joseph-mcdonald-creating-stop-motion-ani-800.webp" alt="走路循环 12 帧：4 个关键姿势怎么排 相关场景与器材的图库示意照片" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>题图（图库照片）：走路循环 12 帧：4 个关键姿势怎么排。 <span class="media-credit">摄影：CopperHerons35 · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
