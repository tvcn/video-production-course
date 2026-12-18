---
id: tools.calculator.subtitle-reading-calculator
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.subtitle-reading-calculator
translation_status: source
title: 字幕阅读速度与停留时间计算器
summary: 用每行字符数、每秒字符数 CPS 与最短停留 1.2 秒计算字幕切分；示例 28 字对白按 6.5 CPS 需 4.3 秒，拆成两行 14 字各 2.2 秒仍低于 3 秒需重写。
slug: subtitle-reading-calculator
aliases:
- subtitle-reading-calculator
canonical_site: tools
canonical_path: /article/subtitle-reading-calculator/
status: published
diagram: /images/diagrams/zh/subtitle-reading-calculator.svg
diagram_alt: 字幕阅读速度与停留时间计算器决策图：一段 28 个汉字的对白字幕与每条字幕 CPS 与停留时长CPS ≤6.5 且停留 ≥1.2 秒的验收关系
diagram_caption: 看三栏从左到右：先核对单行不超过 16 个汉字且最短停留不低于 1.2 秒，再看关键动作是否对齐阅读速度、语义完整与镜头切点一致，最后对照每条字幕 CPS 与停留时长 CPS ≤6.5 且停留 ≥1.2 秒；对不上就返工。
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
- story.directing.directing-debut
- post.editing.edit-pacing
- main.case.case-music-video
source_kind: sourced
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
字幕不是把听写稿按字数平均切开，而是要让观众在镜头切走前读完并理解每一条。 现场条件写着：单行不超过 16 个汉字且最短停留不低于 1.2 秒；现有资源约 0 元预算、1 次排期、10 条镜头和 1 个岗位，最终交付是通过阅读速度检查的 SRT 字幕表。

## 先看结论

本页任务：字幕不是把听写稿按字数平均切开，而是要让观众在镜头切走前读完并理解每一条。 结论：先守住阅读速度、语义完整与镜头切点一致，用“每条字幕 CPS 与停留时长达到CPS ≤6.5 且停留 ≥1.2 秒”作为放行线；达不到就按“保留核心信息重写为两条各 12 字字幕”退回并记录，不硬推到通过阅读速度检查的 SRT 字幕表。

<figure class="article-diagram" data-media-id="tools-subtitle-reading-calculator-core">
  <img src="/images/diagrams/zh/subtitle-reading-calculator.svg" width="1280" height="720" alt="字幕阅读速度与停留时间计算器决策图：一段 28 个汉字的对白字幕、单行不超过 16 个汉字且最短停留不低于 1.2 秒与每条字幕 CPS 与停留时长CPS ≤6.5 且停留 ≥1.2 秒的验收关系">
  <figcaption>看三栏从左到右：先核对一段 28 个汉字的对白字幕与单行不超过 16 个汉字且最短停留不低于 1.2 秒，再看关键动作是否对齐阅读速度、语义完整与镜头切点一致，最后对照验收线 每条字幕 CPS 与停留时长 CPS ≤6.5 且停留 ≥1.2 秒；任何一格对不上就返工。</figcaption>
</figure>

## 适用条件

| 条件 | 判定 | 动作 |
|---|---|---|
| 一段 28 个汉字的对白字幕，且单行不超过 16 个汉字且最短停留不低于 1.2 秒 | 按本页主流程执行 | 先保阅读速度、语义完整与镜头切点一致 |
| 预算 0 元或 1 次排期被压缩 | 降级为最小可交付版本 | 先砍掉无意义重复语气词和跨越镜头切换的长句 |
| 字幕校对时间线不可控，或出现逐字对齐对白导致一条字幕跨两个镜头 | 停止当前方案 | 改用保留核心信息重写为两条各 12 字字幕并复测每条字幕 CPS 与停留时长 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 单行不超过 16 个汉字且最短停留不低于 1.2 秒 | 先保阅读速度、语义完整与镜头切点一致 | 改用保留核心信息重写为两条各 12 字字幕 | 检查每条字幕 CPS 与停留时长是否达到CPS ≤6.5 且停留 ≥1.2 秒 |
| 预算 0 元或 1 次排期超限 | 砍掉无意义重复语气词和跨越镜头切换的长句 | 减少 10 条镜头 | 核对通过阅读速度检查的 SRT 字幕表仍完整 |
| 逐字对齐对白导致一条字幕跨两个镜头出现 | 暂停并复测每条字幕 CPS 与停留时长 | 改到字幕校对时间线重做 | 由第二人复述每条字幕 CPS 与停留时长结果 |
| 通过阅读速度检查的 SRT 字幕表交付前每条字幕 CPS 与停留时长不达标 | 回到第 2 步修正 | 缩小通过阅读速度检查的 SRT 字幕表范围 | 按验收清单逐条打勾 |

## 怎么做

1. 写清任务、算出每条字幕的停留时间并判断是否需要改写或拆分与交付边界：通过阅读速度检查的 SRT 字幕表。
2. 按 0 元预算、1 次排期和 10 条镜头列出清单，标出阅读速度、语义完整与镜头切点一致。
3. 在字幕校对时间线执行并记录每条字幕 CPS 与停留时长基线，同时准备保留核心信息重写为两条各 12 字字幕作为备份。
4. 对照 CPS ≤6.5 且停留 ≥1.2 秒 复核每条字幕 CPS 与停留时长，把逐字对齐对白导致一条字幕跨两个镜头写进现场风险栏并指定停手条件。
5. 导出前按验收清单逐项打勾，确认通过阅读速度检查的 SRT 字幕表版本唯一并归档记录。

## 完整例子

条件：一段 28 个汉字的对白字幕，预算 0 元，排期 1 次，镜头 10 条，岗位 1 个；以下是可复算的教学演练。

| 演算项 | 设定 | 结果 |
|---|---|---|
| 任务 | 算出每条字幕的停留时间并判断是否需要改写或拆分 | 交付通过阅读速度检查的 SRT 字幕表 |
| 约束 | 单行不超过 16 个汉字且最短停留不低于 1.2 秒；预算 0 元 / 1 次排期 / 10 条镜头 / 1 个岗位 | 按 CPS ≤6.5 且停留 ≥1.2 秒 验收 |
| 风险 | 逐字对齐对白导致一条字幕跨两个镜头 | 改用保留核心信息重写为两条各 12 字字幕并复测每条字幕 CPS 与停留时长 |

复算：0 元预算、1 次排期、10 条镜头、1 个岗位，验收线为 CPS ≤6.5 且停留 ≥1.2 秒；若任一项偏差超过 10%，回到决策表按同一口径重新代入，不沿用原结论。

## 失败与修复

| 失败现象 | 修复动作 |
|---|---|
| 逐字对齐对白导致一条字幕跨两个镜头导致每条字幕 CPS 与停留时长偏离CPS ≤6.5 且停留 ≥1.2 秒 | 修复：暂停并改用保留核心信息重写为两条各 12 字字幕重做，复测每条字幕 CPS 与停留时长 |
| 临时加入无意义重复语气词和跨越镜头切换的长句导致 1 次排期超期 | 修复：删回无意义重复语气词和跨越镜头切换的长句，按阅读速度、语义完整与镜头切点一致重新排序 |
| 通过阅读速度检查的 SRT 字幕表缺项或版本混用 | 修复：按模板字段核对通过阅读速度检查的 SRT 字幕表并锁定一个版本导出 |

## 验收清单

- [ ] 算出每条字幕的停留时间并判断是否需要改写或拆分在通过阅读速度检查的 SRT 字幕表里能一眼说明
- [ ] 单行不超过 16 个汉字且最短停留不低于 1.2 秒已写入记录，并准备了保留核心信息重写为两条各 12 字字幕
- [ ] 每条字幕 CPS 与停留时长达到CPS ≤6.5 且停留 ≥1.2 秒，第二个人能复述结果
- [ ] 0 元预算与 1 次排期偏差已记录
- [ ] 10 条镜头或条目已编号并对齐交付清单
- [ ] 逐字对齐对白导致一条字幕跨两个镜头出现时知道停在哪一步并会通知谁

## 可复用产出

<a href="../../assets/templates/subtitle-reading-calculator-record.zh.md" download>下载《字幕阅读速度与停留时间计算器》工作记录模板（Markdown）</a>

模板包含任务卡、决策记录、失败修复、验收勾选与复算栏，字段与本页演练一一对应。

<figure data-media-id="tools-subtitle-reading-calculator-deep-check">
  <img src="/images/diagrams/zh/subtitle-reading-calculator-check.svg" width="1280" height="720" alt="字幕阅读速度与停留时间计算器 开工前三步核对示意图">
  <figcaption>对照这张三步核对图：看第 1 步的限制是否写清、第 2 步动作是否对齐阅读速度、语义完整与镜头切点一致，以及第 3 步的每条字幕 CPS 与停留时长是否达到CPS ≤6.5 且停留 ≥1.2 秒；发现延迟或错位就先停下重做。</figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-audio-mixer-wide-shot" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-audio-mixer-wide-shot-400.webp 640w, /assets/media/derived/photo-tools-audio-mixer-wide-shot-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-audio-mixer-wide-shot-800.webp" alt="字幕阅读速度与停留时间计算器 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：字幕阅读速度与停留时间计算器。 <span class="media-credit">摄影：Lchader · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

## 延伸阅读

延伸阅读：<a href="https://story.tvcn.org/article/directing-debut/">第一次当导演：先保表演，再保机位</a>；<a href="https://post.tvcn.org/article/edit-pacing/">节奏不是快，是观众什么时候想听下一句</a>；<a href="https://main.tvcn.org/article/case-music-video/">MV 案例：三个母题撑一首歌</a>。跨层对照上游概念、下游执行与横向工具，读完后回到本页验收清单核对。


<!-- SOURCES_START -->
## 来源与方法说明

- [S100] [American Film Institute：AFI 电影教育](https://www.afi.com/)。官方入口登记于 2026-12-16。用于核对电影教育项目与影片档案入口；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261212202513/https://www.afi.com/)
- [S101] [BFI：BFI Film Academy](https://www.bfi.org.uk/bfi-film-academy)。官方入口登记于 2026-12-16。用于核对青年影像项目与制作学习路径；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）
- [S105] [BAFTA：BAFTA 官网](https://www.bafta.org/)。官方入口登记于 2026-12-16。用于核对英国电影与电视教育项目；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261213174135/https://www.bafta.org/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

