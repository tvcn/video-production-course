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
条件：15 秒、6 镜、24fps。复算：6 × 2.5 秒 = 15 秒；每镜 2.5 秒 × 24fps = 60 帧，6 镜共 360 帧；每镜 1 句约 10 字配音，每秒 4 字约 2.5 秒读完。复测：样片播放 3 遍，6 镜均无空白格。

## 决策表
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
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“动画样片表某镜填不出可见变化”，优先动作是“把该镜动作加 1 个起止状态”，验证时看“不看字幕能说出前后差别”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“表头写明 15 秒、6 镜、24fps”作为第一项，配合“在表头填片名、总时长 15 秒、6 镜和帧率 24fps，确认每镜目标 60 帧。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 表头写明 15 秒、6 镜、24fps
- [ ] 6 行每行都有镜号、起止帧、可见变化、配音和结果
- [ ] 每镜 60 帧、总帧数 360 帧
- [ ] 每句配音按 4 字/秒估算不超 2.5 秒
- [ ] 相邻镜头没有重复动作
- [ ] 复查 1 次后 6 镜均有结果

## 同站延伸
<a href="../template-rig-checklist/">绑定交付检查表：3 条骨骼链测试模板</a> · <a href="../template-mg-storyboard/">MG 动态分镜表：3 场景 4 图层模板</a>
<p>延伸阅读：<a href="https://animation.tvcn.org/article/2d-animation/">2D 动画基础</a> · <a href="https://animation.tvcn.org/article/animation-principles/">动画十二原则</a></p>
## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 15 秒样片、6 镜（确认方式：逐镜检查表 6 行） |
| 设备与环境 | 在表头填片名、总时长 15 秒、6 镜和帧率 24fps |
| 观测结果 | 表头写明 15 秒、6 镜、24fps |
| 失效条件 | 症状：样片和表对不上；原因：表里帧号按 25fps 填；修复：全部改成 24fps 并按 60 帧复核。 |



<figure class="article-photo" data-media-id="photo-animation-storyboarding-template-02" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-storyboarding-template-02-400.webp 640w, /assets/media/derived/photo-animation-storyboarding-template-02-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-storyboarding-template-02-800.webp" alt="动画样片表：6 镜节奏检查模板 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="905" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：动画样片表：6 镜节奏检查模板。 <span class="media-credit">摄影：Tomas Mitkus · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
