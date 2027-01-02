---
id: animation.template.template-animatic-sheet
site: animation
type: template
lang: zh
route_role: core
translation_key: animation.template.template-animatic-sheet
translation_status: source
title: "动画样片表：6 镜节奏检查模板"
summary: "用 1 张动画样片表检查 15 秒、6 镜、每镜 2.5 秒的节奏：记录镜号、秒数、画面变化和配音点。"
slug: template-animatic-sheet
aliases: [template-animatic-sheet]
canonical_site: animation
canonical_path: /article/template-animatic-sheet/
status: published
difficulty: beginner
stage: animation
format: checklist
diagram: /images/diagrams/zh/cr-template-animatic-sheet-zh.svg
diagram_alt: "动画样片表：6 镜节奏检查模板 四步检查示意图"
diagram_caption: "看 6 镜样片表的 60 帧格子：每镜只放 1 个可见变化，总长 360 帧。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DEEP_DIVE_START -->
<p>任务：做 15 秒动画前的样片时，需要用 1 张表检查 6 个镜头是否都在 2.5 秒内完成 1 个可见变化，并把配音和停顿点标出来。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="template-animatic-sheet-core">
  <img src="/images/diagrams/zh/cr-template-animatic-sheet-zh.svg" width="1280" height="720" alt="动画样片表：6 镜节奏检查模板 四步检查示意图">
  <figcaption>看 6 镜样片表的 60 帧格子：每镜只放 1 个可见变化，总长 360 帧。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：6 镜 × 2.5 秒 = 15 秒，每镜 24fps 下 60 帧；表里逐镜填起止帧、画面变化、配音句和检查结果，任一项空白就不进正式动画。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 15 秒样片、6 镜 | 逐镜检查表 6 行 | 超过 30 秒的长片分镜 |
| 24fps、每镜 60 帧 | 帧号与时间线对照 | 没有配音的纯音乐段落 |

## 怎么做
1. 在表头填片名、总时长 15 秒、6 镜和帧率 24fps，确认每镜目标 60 帧。
2. 逐镜填镜号、起止帧、1 个可见变化和 1 句配音，配音按每秒 4 字估算。
3. 在样片时间线上按填写顺序播放，标出超过 2.5 秒或没有变化的镜头。
4. 把结论填入结果列，重画问题镜头后再复查 1 次，确认 6 镜都能读清。
<a href="../../assets/templates/template-animatic-sheet-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：15 秒、6 镜、24fps。复算：6 × 2.5 秒 = 15 秒；每镜 2.5 秒 × 24fps = 60 帧，6 镜共 360 帧；每镜 1 句约 10 字配音，每秒 4 字约 2.5 秒读完。复测：样片播放 3 遍，6 镜均无空白格。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 动画样片表某镜填不出可见变化 | 把该镜动作加 1 个起止状态 | 不看字幕能说出前后差别 |
| 配音超过 2.5 秒 | 把台词删到 10 字以内 | 按每秒 4 字计算读得完 |
| 第 3 镜与第 4 镜动作相同 | 合并成一镜或给第 4 镜换机位 | 相邻镜头变化不重复 |
| 样片节奏拖沓 | 把最长镜头从 4 秒压到 2.5 秒 | 时间线总长回到 360 帧 |

## 失败与修复
- 症状：样片和表对不上；原因：表里帧号按 25fps 填；修复：全部改成 24fps 并按 60 帧复核。
- 症状：配音来不及读；原因：每镜写了 20 字；修复：删到 10 字以内并重估时长。
- 症状：镜头序号跳号；原因：删镜后没重排；修复：按时间线把 6 镜重编为 1–6。

<figure data-media-id="animation-template-animatic-sheet-deep-check">
  <img src="/images/diagrams/zh/animation-template-animatic-sheet-check-zh.svg" width="1280" height="720" alt="动画样片表：6 镜节奏检查模板 开工前三步现场核对示意图">
</figure>

## 验收
- [ ] 表头写明 15 秒、6 镜、24fps
- [ ] 6 行每行都有镜号、起止帧、可见变化、配音和结果
- [ ] 每镜 60 帧、总帧数 360 帧
- [ ] 每句配音按 4 字/秒估算不超 2.5 秒
- [ ] 相邻镜头没有重复动作
- [ ] 复查 1 次后 6 镜均有结果

## 同站延伸
<a href="../template-rig-checklist/">绑定交付检查表：3 条骨骼链测试模板</a> · <a href="../template-mg-storyboard/">MG 动态分镜表：3 场景 4 图层模板</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
