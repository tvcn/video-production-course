---
id: tools.calculator.loudness-delivery-calculator
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.loudness-delivery-calculator
translation_status: source
title: 平台响度与真峰值计算器：先定目标再压限
summary: 按 −14 LUFS 或 −16 LUFS 目标、真峰值 −1 dBTP 与实测差值计算增益和压缩余量；示例节目 −11.2 LUFS 需衰减 2.8 dB 才能进入 −14 LUFS。
slug: loudness-delivery-calculator
aliases:
- loudness-delivery-calculator
canonical_site: tools
canonical_path: /article/loudness-delivery-calculator/
status: published
diagram: /images/diagrams/zh/loudness-delivery-calculator.svg
diagram_alt: 平台响度与真峰值计算器：先定目标再压限决策图：一条 −11.2 LUFS、真峰值 −0.3 dBTP 的 60 秒成片与综合响度与真峰值偏差目标 ±1 LUFS 且 ≤−1 dBTP的验收关系
diagram_caption: 看三栏从左到右：先核对不得改变对白清晰度且只能做线性增益与轻量限幅，再看关键动作是否对齐整体响度达标和真峰值不超线，最后对照综合响度与真峰值偏差 目标 ±1 LUFS 且 ≤−1 dBTP；对不上就返工。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-12-17'
review_due: '2027-06-17'
depth: deep
deep_minutes: 10
sources:
- S100
- S101
- S105
related:
- story.directing.child-actors
- post.delivery.qc
- main.case.case-food-composite
source_kind: sourced
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
平台交付最常见的退稿不是画面而是响度超线，所以需要把目标、实测和增益差值一次算清。 现场条件写着：不得改变对白清晰度且只能做线性增益与轻量限幅；现有资源约 0 元预算、1 次排期、8 条镜头和 2 个岗位，最终交付是带响度报告的平台交付母版。

## 先看结论

本页任务：平台交付最常见的退稿不是画面而是响度超线，所以需要把目标、实测和增益差值一次算清。 结论：先守住整体响度达标和真峰值不超线，用“综合响度与真峰值偏差达到目标 ±1 LUFS 且 ≤−1 dBTP”作为放行线；达不到就按“先降线性增益 2.8 dB 再做真峰值限幅”退回并记录，不硬推到带响度报告的平台交付母版。

<figure class="article-diagram" data-media-id="tools-loudness-delivery-calculator-core">
  <img src="/images/diagrams/zh/loudness-delivery-calculator.svg" width="1280" height="720" alt="平台响度与真峰值计算器：先定目标再压限决策图：一条 −11.2 LUFS、真峰值 −0.3 dBTP 的 60 秒成片、不得改变对白清晰度且只能做线性增益与轻量限幅与综合响度与真峰值偏差目标 ±1 LUFS 且 ≤−1 dBTP的验收关系">
  <figcaption>看三栏从左到右：先核对一条 −11.2 LUFS、真峰值 −0.3 dBTP 的 60 秒成片与不得改变对白清晰度且只能做线性增益与轻量限幅，再看关键动作是否对齐整体响度达标和真峰值不超线，最后对照验收线 综合响度与真峰值偏差 目标 ±1 LUFS 且 ≤−1 dBTP；任何一格对不上就返工。</figcaption>
</figure>

## 适用条件

| 条件 | 判定 | 动作 |
|---|---|---|
| 一条 −11.2 LUFS、真峰值 −0.3 dBTP 的 60 秒成片，且不得改变对白清晰度且只能做线性增益与轻量限幅 | 按本页主流程执行 | 先保整体响度达标和真峰值不超线 |
| 预算 0 元或 1 次排期被压缩 | 降级为最小可交付版本 | 先砍掉过度压缩和响度战争式提升 |
| 混音室母版检查环节不可控，或出现只看 RMS 不看 LUFS 导致平台二次降音 | 停止当前方案 | 改用先降线性增益 2.8 dB 再做真峰值限幅并复测综合响度与真峰值偏差 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 不得改变对白清晰度且只能做线性增益与轻量限幅 | 先保整体响度达标和真峰值不超线 | 改用先降线性增益 2.8 dB 再做真峰值限幅 | 检查综合响度与真峰值偏差是否达到目标 ±1 LUFS 且 ≤−1 dBTP |
| 预算 0 元或 1 次排期超限 | 砍掉过度压缩和响度战争式提升 | 减少 8 条镜头 | 核对带响度报告的平台交付母版仍完整 |
| 只看 RMS 不看 LUFS 导致平台二次降音出现 | 暂停并复测综合响度与真峰值偏差 | 改到混音室母版检查环节重做 | 由第二人复述综合响度与真峰值偏差结果 |
| 带响度报告的平台交付母版交付前综合响度与真峰值偏差不达标 | 回到第 2 步修正 | 缩小带响度报告的平台交付母版范围 | 按验收清单逐条打勾 |

## 怎么做

1. 写清任务、把节目响度降到平台目标并保留至少 1 dB 真峰值余量与交付边界：带响度报告的平台交付母版。
2. 按 0 元预算、1 次排期和 8 条镜头列出清单，标出整体响度达标和真峰值不超线。
3. 在混音室母版检查环节执行并记录综合响度与真峰值偏差基线，同时准备先降线性增益 2.8 dB 再做真峰值限幅作为备份。
4. 对照 目标 ±1 LUFS 且 ≤−1 dBTP 复核综合响度与真峰值偏差，把只看 RMS 不看 LUFS 导致平台二次降音写进现场风险栏并指定停手条件。
5. 导出前按验收清单逐项打勾，确认带响度报告的平台交付母版版本唯一并归档记录。

## 完整例子

条件：一条 −11.2 LUFS、真峰值 −0.3 dBTP 的 60 秒成片，预算 0 元，排期 1 次，镜头 8 条，岗位 2 个；以下是可复算的教学演练。

| 演算项 | 设定 | 结果 |
|---|---|---|
| 任务 | 把节目响度降到平台目标并保留至少 1 dB 真峰值余量 | 交付带响度报告的平台交付母版 |
| 约束 | 不得改变对白清晰度且只能做线性增益与轻量限幅；预算 0 元 / 1 次排期 / 8 条镜头 / 2 个岗位 | 按 目标 ±1 LUFS 且 ≤−1 dBTP 验收 |
| 风险 | 只看 RMS 不看 LUFS 导致平台二次降音 | 改用先降线性增益 2.8 dB 再做真峰值限幅并复测综合响度与真峰值偏差 |

复算：0 元预算、1 次排期、8 条镜头、2 个岗位，验收线为 目标 ±1 LUFS 且 ≤−1 dBTP；若任一项偏差超过 10%，回到决策表按同一口径重新代入，不沿用原结论。

## 失败与修复

| 失败现象 | 修复动作 |
|---|---|
| 只看 RMS 不看 LUFS 导致平台二次降音导致综合响度与真峰值偏差偏离目标 ±1 LUFS 且 ≤−1 dBTP | 修复：暂停并改用先降线性增益 2.8 dB 再做真峰值限幅重做，复测综合响度与真峰值偏差 |
| 临时加入过度压缩和响度战争式提升导致 1 次排期超期 | 修复：删回过度压缩和响度战争式提升，按整体响度达标和真峰值不超线重新排序 |
| 带响度报告的平台交付母版缺项或版本混用 | 修复：按模板字段核对带响度报告的平台交付母版并锁定一个版本导出 |

## 验收清单

- [ ] 把节目响度降到平台目标并保留至少 1 dB 真峰值余量在带响度报告的平台交付母版里能一眼说明
- [ ] 不得改变对白清晰度且只能做线性增益与轻量限幅已写入记录，并准备了先降线性增益 2.8 dB 再做真峰值限幅
- [ ] 综合响度与真峰值偏差达到目标 ±1 LUFS 且 ≤−1 dBTP，第二个人能复述结果
- [ ] 0 元预算与 1 次排期偏差已记录
- [ ] 8 条镜头或条目已编号并对齐交付清单
- [ ] 只看 RMS 不看 LUFS 导致平台二次降音出现时知道停在哪一步并会通知谁

## 可复用产出

<a href="../../assets/templates/loudness-delivery-calculator-record.zh.md" download>下载《平台响度与真峰值计算器：先定目标再压限》工作记录模板（Markdown）</a>

模板包含任务卡、决策记录、失败修复、验收勾选与复算栏，字段与本页演练一一对应。

<figure data-media-id="tools-loudness-delivery-calculator-deep-check">
  <img src="/images/diagrams/zh/loudness-delivery-calculator-check.svg" width="1280" height="720" alt="平台响度与真峰值计算器：先定目标再压限 开工前三步核对示意图">
  <figcaption>对照这张三步核对图：看第 1 步的限制是否写清、第 2 步动作是否对齐整体响度达标和真峰值不超线，以及第 3 步的综合响度与真峰值偏差是否达到目标 ±1 LUFS 且 ≤−1 dBTP；发现延迟或错位就先停下重做。</figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-audio-mixer-close-up" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixer-close-up-400.webp 640w, /assets/media/derived/photo-tools-audio-mixer-close-up-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixer-close-up-800.webp" alt="平台响度与真峰值计算器：先定目标再压限 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：平台响度与真峰值计算器：先定目标再压限。 <span class="media-credit">摄影：Lchader · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

## 延伸阅读

延伸阅读：<a href="https://story.tvcn.org/article/child-actors/">拍孩子：给任务，不给指令</a>；<a href="https://post.tvcn.org/article/qc/">技术检查：黑帧、静帧、断音</a>；<a href="https://main.tvcn.org/article/case-food-composite/">美食案例：色彩、时效与三十秒</a>。跨层对照上游概念、下游执行与横向工具，读完后回到本页验收清单核对。


<!-- SOURCES_START -->
## 来源与方法说明

- [S100] [American Film Institute：AFI 电影教育](https://www.afi.com/)。官方入口登记于 2026-12-16。用于核对电影教育项目与影片档案入口；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261212202513/https://www.afi.com/)
- [S101] [BFI：BFI Film Academy](https://www.bfi.org.uk/bfi-film-academy)。官方入口登记于 2026-12-16。用于核对青年影像项目与制作学习路径；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）
- [S105] [BAFTA：BAFTA 官网](https://www.bafta.org/)。官方入口登记于 2026-12-16。用于核对英国电影与电视教育项目；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261213174135/https://www.bafta.org/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

