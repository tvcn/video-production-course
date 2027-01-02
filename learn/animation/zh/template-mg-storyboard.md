---
id: animation.template.template-mg-storyboard
site: animation
type: template
lang: zh
route_role: core
translation_key: animation.template.template-mg-storyboard
translation_status: source
title: "MG 动态分镜表：3 场景 4 图层模板"
summary: "给 30 秒 MG 短片用的动态分镜表：3 个场景各 10 秒，逐场填写 4 个图层的入场时间与关键帧。"
slug: template-mg-storyboard
aliases: [template-mg-storyboard]
canonical_site: animation
canonical_path: /article/template-mg-storyboard/
status: published
difficulty: beginner
stage: animate
format: checklist
diagram: /images/diagrams/zh/cr-template-mg-storyboard-zh.svg
diagram_alt: "MG 动态分镜表：3 场景 4 图层模板 四步检查示意图"
diagram_caption: "看 3 个 10 秒场景和 4 图层格的 12 格填写：每格写进入场秒数与运动曲线。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic", "motion-graphics-loop"]
stages: ["storyboard", "generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DEEP_DIVE_START -->
<p>任务：制作 MG 短片前，用 1 张动态分镜表把 30 秒拆成 3 个 10 秒场景，并写清 4 个图层在每个场景的进入秒数与运动方式。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="template-mg-storyboard-core">
  <img src="/images/diagrams/zh/cr-template-mg-storyboard-zh.svg" width="1280" height="720" alt="MG 动态分镜表：3 场景 4 图层模板 四步检查示意图">
  <figcaption>看 3 个 10 秒场景和 4 图层格的 12 格填写：每格写进入场秒数与运动曲线。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：3 场景 × 10 秒 = 30 秒，每场景 25fps 下 250 帧；4 个图层背景、产品、文字、数字逐场记录，任一格没写入场秒数就不开工。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 30 秒、3 场景、4 图层 | 分镜表 3 行×4 层 | 超过 2 分钟的长片 MG |
| 25fps、每场 250 帧 | 帧数与秒数对照 | 需要 3D 摄影机的实拍合成 |

## 怎么做
1. 在表头填片名、30 秒、3 场景与 25fps，给每个场景留 1 组 4 图层格。
2. 逐场写清背景、产品、文字、数字的入场秒数和 1 个动作曲线。
3. 在时间线上按表摆放图层，检查每场结束前 1 秒所有文字和数字都能读清。
4. 把每场导出 1 张静帧附在表后，复查后交给动画师，静态与表格一致才通过。
<a href="../../assets/templates/template-mg-storyboard-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：30 秒、3 场景、4 图层、25fps。复算：3 × 10 秒 = 30 秒；每场 10 秒 × 25fps = 250 帧；3 场 × 4 层 = 12 格，每格填 1 个入场秒数和 1 条曲线。复测：逐场对比静帧与表格，12 格全部有值。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| MG 动态分镜表某场景数字格为空 | 数字还没定文案 | 补 1 个具体数字和入场秒数再继续 |
| 文字出场太早挡住产品 | 文字第 1 秒入场 | 文字改到第 3 秒入场并复查静帧 |
| 3 个场景运动方式完全相同 | 每层都用同一个缓动 | 至少 1 场景改用不同运动方向 |
| 场景结束前字还没读完 | 文字只停 1 秒 | 提前 1 秒入场并保留 2 秒停留 |

## 失败与修复

下面逐条列出「MG 动态分镜表」在现场最容易出现的失败与误读；把“MG 动态分镜表：3 场景 4 图层模板”落到动作时，逐条说明改法与复查点，不靠术语堆砌。
- 症状：表格秒数与时间线不符；原因：秒数按 30fps 估算；修复：统一按 25fps 重算并改表。
- 症状：产品层与文字层遮挡；原因：图层顺序摆反；修复：把产品层移到文字层上方。
- 症状：静帧和表里动作不一致；原因：表格改后没同步工程；修复：按表格重摆关键帧并重导静帧。

<figure data-media-id="animation-template-mg-storyboard-deep-check">
  <img src="/images/diagrams/zh/animation-template-mg-storyboard-check-zh.svg" width="1280" height="720" alt="MG 动态分镜表：3 场景 4 图层模板 开工前三步现场核对示意图">
</figure>

## 验收
- [ ] 表头含 30 秒、3 场景、25fps
- [ ] 3 场景各 4 图层共 12 格全部填满
- [ ] 每格有 1 个入场秒数和 1 条运动曲线
- [ ] 每场景 250 帧、全片 750 帧
- [ ] 表后附 3 张静帧且与表格一致
- [ ] 场景结束前 1 秒所有文字数字可读

## 同站延伸
<a href="../history-cel-to-digital/">从赛璐珞到数码上色：动画制作流程的 3 次迁移</a> · <a href="../history-stop-motion-evolution/">定格动画技术演进：从逐帧摆拍到数字合成</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
