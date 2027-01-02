---
id: animation.article.article-animation-sound-sync
site: animation
type: article
lang: zh
route_role: core
translation_key: animation.article.article-animation-sound-sync
translation_status: source
title: "动画口型与音效同步：把 24fps 误差压到 1 帧"
summary: "用 24fps、3 个音轨和 1 张同步表完成动画声画对齐：先锁对白，再放动作音，最后检查 1 帧内误差。"
slug: article-animation-sound-sync
aliases: [article-animation-sound-sync]
canonical_site: animation
canonical_path: /article/article-animation-sound-sync/
status: published
difficulty: beginner
stage: animation
format: guide
diagram: /images/diagrams/zh/cr-article-animation-sound-sync-zh.svg
diagram_alt: "动画口型与音效同步：把 24fps 误差压到 1 帧 四步检查示意图"
diagram_caption: "看 24fps 下 1 帧约 41.7 毫秒：对白首帧、口型张开帧和动作接触帧要落在同一格。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "sound", "generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<p>任务：动画师要在 24fps 的 15 秒短片里对齐口型、动作音和音乐 3 条音轨，需要按帧记录对白起点，并把最终声画误差控制在 1 帧以内。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="article-animation-sound-sync-core">
  <img src="/images/diagrams/zh/cr-article-animation-sound-sync-zh.svg" width="1280" height="720" alt="动画口型与音效同步：把 24fps 误差压到 1 帧 四步检查示意图">
  <figcaption>看 24fps 下 1 帧约 41.7 毫秒：对白首帧、口型张开帧和动作接触帧要落在同一格。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：先录定对白并标出每句起点帧，再按动作接触帧放音效，音乐压低 6 dB 做底；全片 24fps 下 1 帧约 42 毫秒，误差不超过 1 帧。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 15 秒动画、24fps、3 条音轨 | 同步表与时间线标记 | 需要多语言配音同步的剧集 |
| 口型至少 2 个关键帧、1 句对白 | 逐句首帧对照 | 现场同期声与动画混合的长片 |

## 怎么做
1. 录好最终对白，按 24fps 时间线标出每句第一个发音帧和结束帧，抄进同步表。
2. 给口型开合至少 2 个关键帧，对白起点与嘴型张开帧对齐，偏差超过 1 帧就改关键帧。
3. 在握手、脚步、关门等接触帧放动作音效，关掉音乐后单独听 1 遍确认落点。
4. 把音乐轨压低 6 dB 做底，检查全片 3 条音轨的峰值和总响度，再导出带同步表的母版。
<a href="../../assets/templates/article-animation-sound-sync-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：15 秒、24fps、3 条音轨、每句对白 1 句。复算：15 秒 × 24fps = 360 帧，1 帧约 1/24 秒 ≈ 41.7 毫秒；3 条音轨分别是 1 条对白、1 条音效、1 条音乐；每句标 2 个帧点（首帧和末帧），5 句共 10 个标记。复测：关音乐监听 1 遍，检查 5 句的首帧误差均不超过 1 帧。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 动画口型与音效同步中第 2 句对白落后 2 帧 | 口型关键帧晚设了 1 个 | 把嘴型张开帧提前 1 帧并复听 |
| 动作音效提前响 | 音效放在预备帧而非接触帧 | 后移到接触帧再听 1 遍 |
| 音乐盖住对白 | 音乐电平只用耳听没用表 | 把音乐轨压低 6 dB 并看峰值表 |
| 总响度忽大忽小 | 音效峰值超过对白 3 dB | 给音效加 1 个限幅器再导出 |

## 失败与修复

下面逐条列出「动画口型与音效同步」在现场最容易出现的失败与误读；围绕“动画口型与音效同步：把 24fps 误差压到 1 帧”，每一条都写清改哪里、改完观察什么，不需要死背术语。
- 症状：对白丢字；原因：录音时喷麦；修复：换离嘴 15 厘米并重录该句。
- 症状：口型开合太机械；原因：只设 1 个开合关键帧；修复：补 1 个过渡关键帧再对齐。
- 症状：音效听起来漂；原因：帧率设置成 30fps；修复：把工程和音效都改回 24fps。

## 验收
- [ ] 15 秒、24fps、总帧数 360 帧
- [ ] 3 条音轨独立存在：对白、音效、音乐
- [ ] 每句对白首末帧都已标记并写入同步表
- [ ] 口型关键帧至少 2 个且与对白首帧误差不超过 1 帧
- [ ] 音乐比对白低 6 dB，音效不低于对白 3 dB 峰值
- [ ] 关音乐监听 1 遍并记录 5 句对白听清

## 同站延伸
<a href="../case-stop-motion-ad/">案例拆解：15 秒黏土定格广告的 24fps 交接</a> · <a href="../case-mg-product-launch/">案例拆解：30 秒 MG 产品发布短片的 4 图层节奏</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
