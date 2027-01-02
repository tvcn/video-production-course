---
id: animation.template.template-rig-checklist
site: animation
type: template
lang: zh
route_role: core
translation_key: animation.template.template-rig-checklist
translation_status: source
title: "绑定交付检查表：3 条骨骼链测试模板"
summary: "给 2D/3D 角色绑定交付用的 1 页表：用 3 条骨骼链、5 个测试姿势和 1 次重启复查确认绑定可用。"
slug: template-rig-checklist
aliases: [template-rig-checklist]
canonical_site: animation
canonical_path: /article/template-rig-checklist/
status: published
difficulty: intermediate
stage: animation
format: checklist
diagram: /images/diagrams/zh/cr-template-rig-checklist-zh.svg
diagram_alt: "绑定交付检查表：3 条骨骼链测试模板 四步检查示意图"
diagram_caption: "看 3 条骨骼链与 5 个测试姿势的对应：每个姿势查动作和穿模两格，缺一格不退单。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<!-- DEEP_DIVE_START -->
<p>任务：绑定师要把角色交给动画师前，用 1 张表记录 3 条骨骼链、5 个测试姿势和 1 次重新打开工程后的复查结果，避免交接后才暴露控制器失效。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="template-rig-checklist-core">
  <img src="/images/diagrams/zh/cr-template-rig-checklist-zh.svg" width="1280" height="720" alt="绑定交付检查表：3 条骨骼链测试模板 四步检查示意图">
  <figcaption>看 3 条骨骼链与 5 个测试姿势的对应：每个姿势查动作和穿模两格，缺一格不退单。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-template-rig-checklist-deep-check">
  <img src="/images/diagrams/zh/animation-template-rig-checklist-check-zh.svg" width="1280" height="720" alt="绑定交付检查表：3 条骨骼链测试模板 开工前三步现场核对示意图">
</figure>

## 先看结论
结论：3 条骨骼链各做 1 组测试，5 个姿势覆盖抬手、下蹲、转头、手指弯曲和道具抓取；全部通过后才在检查表签字移交。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 1 个角色、3 条骨骼链 | 绑定工程与控制器命名表 | 布料与毛发动力学模拟 |
| 5 个测试姿势、1 次重启复查 | 检查表逐项打勾 | 多人实时协作的面部捕捉绑定 |

## 怎么做
1. 在表里写清角色名、版本号和 3 条骨骼链名称，标出每条的根控制器。
2. 依次摆出 5 个测试姿势，每姿势记录 1 个检查部位和是否穿模。
3. 保存工程并重新打开，再驱动 3 条链各 1 次，确认控制器权重没有丢失。
4. 把失败项写成问题清单退回修正，修完复测并签字，附 1 张 5 姿势拼图。
<a href="../../assets/templates/template-rig-checklist-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
设定：1 个角色、3 条骨骼链、5 个姿势。复算：3 条链 × 1 次重启后驱动 = 3 次复查；5 个姿势 × 2 项记录（动作和穿模）= 10 个检查格；交付 1 页表加 1 张拼图共 2 件。复测：重新打开工程后 3 条链根控制器均能选中。

## 怎么选
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 绑定交付检查表中某条骨骼链权重丢失 | 控制器移动时网格不动 | 重新刷权重并重启工程复测 |
| 抬手姿势腋下穿模 | 权重区没有平滑过渡 | 调整 2 圈权重过渡后再摆姿势 |
| 手指弯曲方向反了 | 旋转轴约束方向写反 | 反转约束轴并测试 3 根手指 |
| 道具抓取时手脱离道具 | 控制器父子关系未绑定 | 把道具控制器挂到手骨并复查 |

## 失败与修复
- 症状：重新打开后控制器失效；原因：脚本未随工程打包；修复：把脚本嵌入工程并重新保存。
- 症状：下蹲时膝盖外翻；原因：极向量目标未设置；修复：补 1 个膝盖极向量控制器再测。
- 症状：测试拼图漏姿势；原因：只截了 4 个姿势；修复：补齐第 5 个姿势后再签字。

## 验收
- [ ] 表头含角色名、版本号和 3 条骨骼链
- [ ] 5 个测试姿势全部截图并标注检查部位
- [ ] 每个姿势的动作与穿模 2 项均已填写
- [ ] 重启工程后 3 条链各驱动 1 次通过
- [ ] 失败项有修复记录和复测日期
- [ ] 1 页表与 1 张 5 姿势拼图齐全

## 同站延伸
<a href="../template-mg-storyboard/">MG 动态分镜表：3 场景 4 图层模板</a> · <a href="../history-cel-to-digital/">从赛璐珞到数码上色：动画制作流程的 3 次迁移</a>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。帧率、关键帧间距与循环长度会随软件、画幅和角色比例变化，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
