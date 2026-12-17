---
id: main.method.ai-shoot-decision
site: main
type: article
lang: zh
route_role: core
translation_key: main.method.ai-shoot-decision
translation_status: source
title: 实拍、生成还是混合：先做这道判断门
summary: 不是所有镜头都该生成；先看有没有可拍对象、要不要证据、能不能授权。三问决定路线，路线决定下一步页面。
slug: ai-shoot-decision
aliases: [ai-shoot-decision]
canonical_site: main
canonical_path: /article/ai-shoot-decision/
status: published
diagram: /images/diagrams/zh/ai-shoot-decision.svg
diagram_alt: 实拍、生成、混合三分支决策图。
diagram_caption: 看“有没有可拍对象”“要不要证据”“能不能授权”三问，比各分支的下一步页面，据此选路线而不是选工具。
difficulty: beginner
stage: field-note
format: handbook
authors: [TVCN 编辑部]
last_verified: '2026-12-01'
review_due: '2027-06-01'
depth: deep
deep_minutes: 9
related: [main.method.method-ai-rights, context.law.ai-label-law, main.method.delivery-gate]
verified: 2026-12-01
source_kind: experience
sources: []
---
<!-- DEEP_DIVE_START -->
## 先看结论

任务：先判断这条片子该实拍、生成还是混合。结论：路线由三个问题决定——有没有可拍对象、要不要可核对证据、能不能拿到授权。工具排在路线之后。

<!-- DIAGRAM_START -->
<figure data-media-id="ai-shoot-decision-core">
  <img src="/images/diagrams/zh/ai-shoot-decision.svg" alt="实拍、生成、混合三分支决策图。">
  <figcaption>看“有没有可拍对象”“要不要证据”“能不能授权”三问，比各分支的下一步页面，据此选路线而不是选工具。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 三问决策表

| 问 | 答“是”走 | 答“否”走 | 验证方法 |
|---|---|---|---|
| 有可拍的真实对象或现场吗 | 实拍为主，需要人证/物证/时间地点证据的镜头必须实拍 | 没有对象，或对象无法接近、无法安全拍摄时，进入第二问 | 在纸上写出对象名和能拍到的时间地点；写不出来就不是实拍候选 |
| 这条片子要可核对的证据吗 | 证据镜头实拍，转场、空镜、示意可用生成 | 不需要证据，只要视觉表达时，进入第三问 | 逐镜标“可核对/仅示意”，标成可核对却用生成就退回实拍 |
| 能拿到人物、音乐、素材与 AI 披露授权吗 | 混合可行：实拍证据 + 生成补充 | 任一授权缺失先停，补授权或换可替代素材 | 逐项填授权清单；有一项“待确认”就不进入交付 |

## 三条路线的下一步

| 路线 | 现在读 | 现在填 | 交付硬门 |
|---|---|---|---|
| 实拍为主 | [拍摄路线](https://shoot.tvcn.org/article/shot-list/)、[备份 3-2-1](https://context.tvcn.org/article/backup-3-2-1/) | shot-list.csv、通告单 | 场地/音乐授权、母版回执 |
| 生成补充 | [AI 四问诊断](https://ai.tvcn.org/start/route/)、[按镜头选模型](https://ai.tvcn.org/models/)、[AI 修复](https://ai.tvcn.org/fix/) | AI 提示表、AI 标注检查表 | AI 披露、不可冒充实拍 |
| 混合 | [资产交接](https://shoot.tvcn.org/article/asset-handoff/)、[交付规格](https://post.tvcn.org/article/delivery-specs/) | 授权清单、交付检查表 | 实拍/生成边界逐镜标注 |

## 怎么做

1. 写下可拍对象或现场，以及能拍到的时间地点；写不出来就进入第二问。
2. 逐镜标“可核对/仅示意”，证据镜头一律实拍，生成只做转场、空镜或示意。
3. 填授权清单：人物、音乐、素材、AI 披露；任一项“待确认”先停。
4. 三问都通过后写路线卡：实拍/生成/混合，逐镜标注并交下一岗。

## 完整例子

条件：一条 15 秒产品广告，产品在手，卖点是“杯盖单手可开”；没有代言人，音乐来自授权库。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 问“有可拍对象吗”：产品在手、桌面可拍 | 写出对象与场地，实拍候选成立 |
| 2 | 问“要可核对证据吗”：卖点必须看见单手开盖 | 证据镜标实拍，不开盖的镜头不进片 |
| 3 | 问“能授权吗”：产品自拍、音乐有授权、无人物出镜 | 三项授权齐全，无 AI 人物披露问题 |
| 4 | 决定混合：实拍开盖证据 + 生成一张材质空镜作转场 | 逐镜标实拍/生成，空镜不作为卖点证据 |

复算：3 个问题逐项回答，2 个证据镜实拍，1 个生成空镜只做转场，0 个生成镜冒充证据，路线成立。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 用生成的“开盖”画面证明卖点 | 把视觉可信当成证据 | 改实拍证据镜，生成只做转场 |
| AI 人物没有披露 | 先做脸后补授权 | 停在授权门，补授权或换非人物镜头 |
| 实拍与生成色调接不上 | 混合前没定统一调色 | 先定 LUT，再分别拍/生成 |

## 可复用产出

<a href="../../assets/templates/ai-shoot-decision-record.zh.md" download>下载实拍、生成还是混合：先做这道判断门工作记录模板（Markdown）</a>

模板含三问记录、逐镜实拍/生成标注、授权清单与路线卡；每个项目复制一份，只记录可核对事实。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“问”，优先动作是“答“是”走”，验证时看“验证方法”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“三问逐项回答并有纸面记录”作为第一项，配合“写下可拍对象或现场，以及能拍到的时间地点；写不出来就进入第二问。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 三问逐项回答并有纸面记录
- [ ] 每个证据镜都标了实拍或生成
- [ ] 授权清单无“待确认”
- [ ] 下一个人能按路线卡继续做
- [ ] 道具、场地、音乐与人物授权均写入清单并有书面来源

## 边界

- 适用于 15–120 秒产品、教程或说明片的路线判断；必须在写脚本前回答三问。
- 需要可核对的证据镜头、人物或音乐授权清单；涉及真实人物、品牌或医疗/金融声明时按对应法规另行审核。
- 不评判模型或工具好坏，也不新增未经核实的 AI 披露要求；工具选择在路线确定之后。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《实拍、生成还是混合：先做这道判断门》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 21 行、勾选检查项 4 条、图解 1 处、模板链接 0 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 实拍、生成还是混合：先做这道判断门（确认方式：按本页适用条件表） |
| 设备与环境 | 写下可拍对象或现场 |
| 观测结果 | 三问逐项回答并有纸面记录 |
| 失效条件 | 条件变化或验收项对不上时失效 |



<figure class="article-photo" data-media-id="photo-main-video-production-class-50551734163" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-video-production-class-50551734163-400.webp 640w, /assets/media/derived/photo-main-video-production-class-50551734163-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-video-production-class-50551734163-800.webp" alt="实拍、生成还是混合：先做这道判断门 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：实拍、生成还是混合：先做这道判断门。 <span class="media-credit">摄影：Jorge Franganillo · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-0-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-0-4-400.webp 640w, /assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-0-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-0-4-800.webp" alt="实拍、生成还是混合：先做这道判断门 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：实拍、生成还是混合：先做这道判断门。 <span class="media-credit">摄影：Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：路线由三问与可观察证据推导，组合自站内既有的授权、证据与交付判据；三问顺序、分支页面与「工具排在路线之后」为教学设定，不是平台规则或客户项目统计。本页不新增未经核实的生成内容披露要求。
<!-- SOURCES_END -->
