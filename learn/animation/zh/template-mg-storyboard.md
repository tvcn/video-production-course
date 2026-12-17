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
条件：30 秒、3 场景、4 图层、25fps。复算：3 × 10 秒 = 30 秒；每场 10 秒 × 25fps = 250 帧；3 场 × 4 层 = 12 格，每格填 1 个入场秒数和 1 条曲线。复测：逐场对比静帧与表格，12 格全部有值。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| MG 动态分镜表某场景数字格为空 | 数字还没定文案 | 补 1 个具体数字和入场秒数再继续 |
| 文字出场太早挡住产品 | 文字第 1 秒入场 | 文字改到第 3 秒入场并复查静帧 |
| 3 个场景运动方式完全相同 | 每层都用同一个缓动 | 至少 1 场景改用不同运动方向 |
| 场景结束前字还没读完 | 文字只停 1 秒 | 提前 1 秒入场并保留 2 秒停留 |

## 失败与修复
- 症状：表格秒数与时间线不符；原因：秒数按 30fps 估算；修复：统一按 25fps 重算并改表。
- 症状：产品层与文字层遮挡；原因：图层顺序摆反；修复：把产品层移到文字层上方。
- 症状：静帧和表里动作不一致；原因：表格改后没同步工程；修复：按表格重摆关键帧并重导静帧。

<figure data-media-id="animation-template-mg-storyboard-deep-check">
  <img src="/images/diagrams/zh/animation-template-mg-storyboard-check-zh.svg" width="1280" height="720" alt="MG 动态分镜表：3 场景 4 图层模板 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“MG 动态分镜表某场景数字格为空”，优先动作是“数字还没定文案”，验证时看“补 1 个具体数字和入场秒数再继续”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“表头含 30 秒、3 场景、25fps”作为第一项，配合“在表头填片名、30 秒、3 场景与 25fps，给每个场景留 1 组 4 图层格。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 表头含 30 秒、3 场景、25fps
- [ ] 3 场景各 4 图层共 12 格全部填满
- [ ] 每格有 1 个入场秒数和 1 条运动曲线
- [ ] 每场景 250 帧、全片 750 帧
- [ ] 表后附 3 张静帧且与表格一致
- [ ] 场景结束前 1 秒所有文字数字可读

## 同站延伸
<a href="../history-cel-to-digital/">从赛璐珞到数码上色：动画制作流程的 3 次迁移</a> · <a href="../history-stop-motion-evolution/">定格动画技术演进：从逐帧摆拍到数字合成</a>
<p>延伸阅读：<a href="https://animation.tvcn.org/article/2d-animation/">2D 动画基础</a> · <a href="https://animation.tvcn.org/article/animation-principles/">动画十二原则</a></p>
## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 30 秒、3 场景、4 图层（确认方式：分镜表 3 行×4 层） |
| 设备与环境 | 在表头填片名、30 秒、3 场景与 25fps |
| 观测结果 | 表头含 30 秒、3 场景、25fps |
| 失效条件 | 症状：表格秒数与时间线不符；原因：秒数按 30fps 估算；修复：统一按 25fps 重算并改表。 |



<figure class="article-photo" data-media-id="photo-animation-storyboard-iv-n-l-pez-fuente" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-storyboard-iv-n-l-pez-fuente-400.webp 640w, /assets/media/derived/photo-animation-storyboard-iv-n-l-pez-fuente-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-storyboard-iv-n-l-pez-fuente-800.webp" alt="MG 动态分镜表：3 场景 4 图层模板 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="898" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：MG 动态分镜表：3 场景 4 图层模板。 <span class="media-credit">摄影：Iván López Fuente · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
