---
id: animation.case.case-2d-explainer-60s
site: animation
type: case
lang: zh
route_role: core
translation_key: animation.case.case-2d-explainer-60s
translation_status: source
title: "案例拆解：60 秒 2D 科普动画的 8 图层拆解"
summary: "用 60 秒、4 段和最多 8 个图层完成 2D 科普动画：每 15 秒讲清 1 个动作，字幕与图形分层交付。"
slug: case-2d-explainer-60s
aliases: [case-2d-explainer-60s]
canonical_site: animation
canonical_path: /article/case-2d-explainer-60s/
status: published
difficulty: beginner
stage: animation
format: case-study
diagram: /images/diagrams/zh/cr-case-2d-explainer-60s-zh.svg
diagram_alt: "案例拆解：60 秒 2D 科普动画的 8 图层拆解 四步检查示意图"
diagram_caption: "看 4 个 15 秒段落和 8 层结构：每段只讲清一个动作，字幕单独成层。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["kids-storybook", "animation-comic", "explainer-tutorial"]
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DEEP_DIVE_START -->
<p>任务：2 人小组要在 4 天内做完一条 60 秒 2D 科普动画，按 4 段各 15 秒推进，全片图层不超过 8 个，并交付可改字的分层工程。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="case-2d-explainer-60s-core">
  <img src="/images/diagrams/zh/cr-case-2d-explainer-60s-zh.svg" width="1280" height="720" alt="案例拆解：60 秒 2D 科普动画的 8 图层拆解 四步检查示意图">
  <figcaption>看 4 个 15 秒段落和 8 层结构：每段只讲清一个动作，字幕单独成层。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：60 秒拆成 4 段各 15 秒，每段只解释 1 个动作；图层固定为背景、角色、道具、箭头、字幕、标题、数字、遮罩共 8 层，字幕独立可改。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 成片 60 秒、4 段、8 图层内 | 分镜表与图层面板 | 需要复杂三维空间的科普片 |
| 角色 2 个、字幕独立成层 | 分层工程检查 | 必须逐句口型同步的访谈动画 |

## 怎么做
1. 把 60 秒分成 4 段各 15 秒，每段写 1 个动作和 1 个数字，全片只保留 4 个关键词。
2. 在工程中建 8 个命名图层，角色做 2 个循环动作，每个动作不超过 24 帧。
3. 每段字幕控制在 45 字以内，放在画面下方安全区，导出前关闭字幕层再导 1 份无字版。
4. 按 24fps、1080p 导出母版，逐段检查图层数、字幕和安全区后交付分层工程。
<a href="../../assets/templates/case-2d-explainer-60s-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：60 秒、4 段、24fps、最多 8 图层。复算：4 段 × 15 秒 = 60 秒，4 段 × 24fps × 15 = 1440 帧；每段字幕 45 字，全片最多 180 字；导出母版与无字版共 2 个视频和 1 个工程。复测：逐段统计图层面板均为 8 层。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 60 秒 2D 科普动画某段出现 2 个新词 | 删掉一个词，把第二个词移到下一段 | 每段只保留 1 个动作和 1 个数字 |
| 字幕超过 45 字 | 删形容词，保留动作和数字 | 手机宽度下字幕不超过 2 行 |
| 角色循环动作跳帧 | 首尾帧未对齐 | 首尾帧位置差不超过 2 像素 |
| 无字版仍显示标题数字 | 只隐藏字幕层未关数字层 | 无字版只保留角色与道具 |

## 失败与修复
- 症状：箭头指向错误道具；原因：时间线关键帧错位 3 帧；修复：把箭头入点后移 3 帧并复核。
- 症状：字幕挡住角色手部；原因：放在画面下方安全区之外；修复：上移 40 像素后检查手机画面。
- 症状：导出体积超过 80 MB；原因：码率设为 16 Mbps；修复：按 8 Mbps 重新导出并检查文字清晰度。

<figure data-media-id="animation-case-2d-explainer-60s-deep-check">
  <img src="/images/diagrams/zh/animation-case-2d-explainer-60s-check-zh.svg" width="1280" height="720" alt="案例拆解：60 秒 2D 科普动画的 8 图层拆解 开工前三步现场核对示意图">
</figure>

## 验收
- [ ] 全片 60 秒、4 段各 15 秒、共 1440 帧
- [ ] 图层固定 8 个且字幕独立成层
- [ ] 每段只讲 1 个动作、1 个数字
- [ ] 每段字幕不超过 45 字且不挡主体
- [ ] 母版、无字版和分层工程 3 件齐全
- [ ] 角色循环首尾帧误差不超过 2 像素

## 同站延伸
<a href="../case-loop-game-asset/">案例拆解：8 帧循环游戏道具的 24fps 交付</a> · <a href="../path-2d-short/">7 天 2D 短片学习路径</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
