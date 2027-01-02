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
content_type: practical-guide
formats: []
stages: []
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
## 先看结论

<p>先判断这条片子该实拍、生成还是混合。结论：路线由三个问题决定——有没有可拍对象、要不要可核对证据、能不能拿到授权。工具排在路线之后。</p>

<!-- DIAGRAM_START -->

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
| 实拍为主 | [拍摄路线](https://learn.tvcn.org/article/shot-list/)、[备份 3-2-1](https://learn.tvcn.org/article/backup-3-2-1/) | shot-list.csv、通告单 | 场地/音乐授权、母版回执 |
| 生成补充 | [AI 四问诊断](https://ai.tvcn.org/start/route/)、[按镜头选模型](https://ai.tvcn.org/models/)、[AI 修复](https://ai.tvcn.org/fix/) | AI 提示表、AI 标注检查表 | AI 披露、不可冒充实拍 |
| 混合 | [资产交接](https://learn.tvcn.org/article/asset-handoff/)、[交付规格](https://learn.tvcn.org/article/delivery-specs/) | 授权清单、交付检查表 | 实拍/生成边界逐镜标注 |

## 操作步骤

<ol><li>写下可拍对象或现场，以及能拍到的时间地点；写不出来就进入第二问。</li><li>逐镜标“可核对/仅示意”，证据镜头一律实拍，生成只做转场、空镜或示意。</li><li>填授权清单：人物、音乐、素材、AI 披露；任一项“待确认”先停。</li><li>三问都通过后写路线卡：实拍/生成/混合，逐镜标注并交下一岗。</li></ol>

## 完整例子

<p>教学假设：60 秒产品说明片。先写可拍对象和时间地点；逐镜标可核对或仅示意，证据镜头一律实拍；填人物、音乐、素材、AI 披露授权清单，任一项待确认就停；三问有纸面记录后写路线卡交下一岗。</p>

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 用生成的“开盖”画面证明卖点 | 把视觉可信当成证据 | 改实拍证据镜，生成只做转场 |
| AI 人物没有披露 | 先做脸后补授权 | 停在授权门，补授权或换非人物镜头 |
| 实拍与生成色调接不上 | 混合前没定统一调色 | 先定 LUT，再分别拍/生成 |

## 可复用产出

<a href="../../assets/templates/ai-shoot-decision-record.zh.md" download>下载实拍、生成还是混合：先做这道判断门工作记录模板（Markdown）</a>

模板含三问记录、逐镜实拍/生成标注、授权清单与路线卡；每个项目复制一份，只记录可核对事实。

## 验收

<ul><li>三问逐项回答并有纸面记录</li><li>每个证据镜都标了实拍或生成</li><li>授权清单无“待确认”</li><li>下一个人能按路线卡继续做</li><li>道具、场地、音乐与人物授权均写入清单并有书面来源</li></ul>

## 边界

- 适用于 15–120 秒产品、教程或说明片的路线判断；必须在写脚本前回答三问。
- 需要可核对的证据镜头、人物或音乐授权清单；涉及真实人物、品牌或医疗/金融声明时按对应法规另行审核。
- 不评判模型或工具好坏，也不新增未经核实的 AI 披露要求；工具选择在路线确定之后。

<figure data-media-id="ai-shoot-decision-core">
  <img src="/images/diagrams/zh/ai-shoot-decision.svg" alt="实拍、生成、混合三分支决策图。">
  <figcaption>看“有没有可拍对象”“要不要证据”“能不能授权”三问，比各分支的下一步页面，据此选路线而不是选工具。</figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。预算、周期与人员分工要按你的实际时间和可借设备收缩，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
