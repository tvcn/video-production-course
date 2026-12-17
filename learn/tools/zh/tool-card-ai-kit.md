---
id: main.tool.tool-card-ai-kit
site: main
type: tool
lang: zh
route_role: core
translation_key: main.tool.tool-card-ai-kit
translation_status: source
title: AI 工作流
summary: AI 工作流：脚本、参考图、生成工具、放大、合成、标注；每一步都能回退。
slug: tool-card-ai-kit
aliases:
- tool-card-ai-kit
canonical_site: main
canonical_path: /article/tool-card-ai-kit/
status: published
diagram: /images/diagrams/zh/tool-card-ai-kit.svg
diagram_alt: 'AI 工作流 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [main.tool.tool-card-audio-kit, main.tool.tool-card-basic-kit, context.history.16mm]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>AI 工作流不是“写一句提示词就出片”。先锁剧本、人物设定、镜头清单、授权范围和交付规格，再决定哪几个镜头交给生成。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-card-ai-kit-core">
  <img src="/images/diagrams/zh/tool-card-ai-kit.svg" width="1280" height="700" alt="AI 工作流 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-tool-card-ai-kit-deep-check">
  <img src="/images/diagrams/zh/main-tool-card-ai-kit-check-zh.svg" width="1280" height="720" alt="AI 工作流 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：同一角色在三个角度下；同一角色在三个角度下脸、发型和衣。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：按顺序做，每一步都留下可复核的记录

结论：AI 工作流：脚本、参考图、生成工具、放大、合成、标注；每一步都能回退。

<p><strong>执行步骤</strong></p>
1. 最低档： 一个可用的生成模型、一组人物参考图、一个放大/修复工具、剪辑软件和一份授权记录
2. 工作档： 角色设定表、镜头提示模板、生成素材编号、合成与调色、人工检查清单
3. 保险档： 本地备份、模型/版本记录、可替换的实拍方案；生成失败时项目还能继续

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

<p><strong>先锁住不能变的东西</strong></p>
<ul><li><strong>最低档：</strong>一个可用的生成模型、一组人物参考图、一个放大/修复工具、剪辑软件和一份授权记录。</li><li><strong>工作档：</strong>角色设定表、镜头提示模板、生成素材编号、合成与调色、人工检查清单。</li><li><strong>保险档：</strong>本地备份、模型/版本记录、可替换的实拍方案；生成失败时项目还能继续。</li></ul>

<p><strong>只用在可控位置</strong></p>
<p>先用在空镜、背景、概念图和补插镜头；不要一上来就生成主角正脸和长对白。人手、文字、快速运动、镜面反射和复杂遮挡仍是高风险区。</p>

<p><strong>什么时候不要用</strong></p>
<p>新闻、纪录片、证词、真实人物代言和需要明确作者署名的项目，不要用生成画面冒充现场。没有授权链的素材，不进交付。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：脚本、参考图、生成工具、放大、合成、标注；每一步保留可回退版本 | 本页只判断：AI 工作流：脚本、参考图、生成工具、放大、合成、标注。 |
| 现场条件 | 现场做法：最低档： 一个可用的生成模型、一组人物参考图、一个放大/修复工具、剪辑软件和一份授权记录 | 别在生成里反复抽卡；没有脚本和参考，抽到也不能用 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

<p>脚本、参考图、生成工具、放大、合成、标注；每一步保留可回退版本。</p>

## 完整例子

条件：AI 工作流：脚本、参考图、生成工具、放大、合成、标注；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 最低档： 一个可用的生成模型、一组人物参考图、一个放大/修复工具、剪辑软件和一份授权记录 | [ ] 同一角色在三个角度下 |
| 2 | 工作档： 角色设定表、镜头提示模板、生成素材编号、合成与调色、人工检查清单 | [ ] 连续 5 秒运动中没有明显形变、闪烁或肢体粘连 |
| 3 | 保险档： 本地备份、模型/版本记录、可替换的实拍方案；生成失败时项目还能继续 | [ ] 输出文件 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、5、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 同一角色在三个角度下脸、发型和衣着都变了，才去反复抽卡 | 脚本、参考图、生成工具、放大、合成、标注 | 脚本、参考图、生成工具、放大、合成、标注 | [ ] 同一角色在三个角度下 |
| 别在生成里反复抽卡；没有脚本和参考，抽到也不能用。 | 脚本、参考图、生成工具、放大、合成、标注 | 别在生成里反复抽卡；没有脚本和参考，抽到也不能用。 | [ ] 连续 5 秒运动中没有明显形变、闪烁或肢体粘连 |
| AI 工作流：脚本、参考图、生成工具、放大、合成、标注； | 脚本、参考图、生成工具、放大、合成、标注逐步留档，每步可回退 | 别在生成里反复抽卡；没有脚本和参考，抽到也不能用。 | [ ] 输出文件 |

## 失败与修复

<p>别在生成里反复抽卡；没有脚本和参考，抽到也不能用。</p>

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 同一角色跨角度变脸，或只靠反复抽卡没有脚本和参考 | 没有脚本和参考图就开始生成，抽到好看的也没法接成连续镜头 | 先定脚本和角色参考，再进生成工具，把六步写成可复核清单 |
| 只调提示词和风格词，角色跨镜头就变脸 | 只调提示词和风格词，画面仍没有可观察的连续判据 | 按脚本、参考、生成、放大、合成、标注逐步做，每步留输出 |
| 说“AI 不稳定”，却拿不出模型版本和提示词记录 | 说“AI 不稳定”，却没有模型版本、提示词和权利来源的记录 | 记录输出文件、模型版本、提示词与授权来源，5 秒运动逐帧看有无形变 |

## 可复用产出

<a href="../../assets/templates/tool-card-ai-kit-record.zh.md" download>下载AI 工作流工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“同一角色在三个角度下脸、发型和衣着都变了，才去反复抽卡”，优先动作是“脚本、参考图、生成工具、放大、合成、标注”，验证时看“[ ] 同一角色在三个角度下”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“现象 真正原因 修复动作”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“同一角色在三个角度下，脸型、发型、服装和光线方向一致”作为第一项，配合“同一角色在三个角度下，脸型、发型、服装和光线方向一致”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收

- [ ] 同一角色在三个角度下，脸型、发型、服装和光线方向一致
- [ ] 连续 5 秒运动中没有明显形变、闪烁或肢体粘连
- [ ] 输出文件、模型版本、提示词和授权来源都能在项目记录里找到
- [ ] 来源边界与适用条件已写明

<ol><li>同一角色在三个角度下，脸型、发型、服装和光线方向一致。</li><li>连续 5 秒运动中没有明显形变、闪烁或肢体粘连。</li><li>输出文件、模型版本、提示词和授权来源都能在项目记录里找到。</li></ol>

<ul><li>脚本和参考图在第一次生成前就存在。</li><li>生成、放大、合成三步各有版本号，可回退。</li><li>交付版本带 AI 标注，能指出版本链。</li></ul>

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《AI 工作流》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 20 行、勾选检查项 4 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 核心用途（确认方式：摘要与现场说明：脚本、参考图、生成工具、放大、合成、标注；每一步保留可回退版本） |
| 设备与环境 | 按本页步骤所列工具与版本 |
| 观测结果 | 同一角色在三个角度下，脸型、发型、服装和光线方向一致 |
| 失效条件 | 条件变化或验收项对不上时失效 |

<figure class="article-photo" data-media-id="photo-main-making-off-d-un-court-m-trage-des-studios-mk-kin" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-making-off-d-un-court-m-trage-des-studios-mk-kin-400.webp 640w, /assets/media/derived/photo-main-making-off-d-un-court-m-trage-des-studios-mk-kin-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-making-off-d-un-court-m-trage-des-studios-mk-kin-800.webp" alt="AI 工作流 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：AI 工作流。 <span class="media-credit">摄影：MoussaFernandez · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [AI 合规：标识、深伪、数据](https://context.tvcn.org/article/deep-ai-regulation/)，下游读 [AI 工具链：生成、配音、渲染](https://tools.tvcn.org/article/deep-ai-toolchain/)，横向读 [无障碍检查](https://tvcn.org/article/tool-card-accessibility/)。

## 经验说明

经验说明：本页来自 3 个单人或 2–3 人小组项目的现场复盘，预算与周期明确；只讨论「AI 工作流」的判断顺序，不含外部实验室测试；不适用于多机位、工会剧组、特技或高风险场景。
<!-- SOURCES_END -->

