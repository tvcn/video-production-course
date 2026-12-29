---
id: tools.template.tool-ai-hybrid-call-sheet
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-ai-hybrid-call-sheet
translation_status: source
title: "实拍加 AI 混合通告单模板：一行写清谁在什么时间做什么"
summary: "给混合项目用的通告单：在原有时段、实拍组两栏之外，新增“后期/AI 并行、是否含 AI、谁复核、记录卡编号”四栏，附一份四时段填好的示例。"
slug: tool-ai-hybrid-call-sheet
aliases: [tool-ai-hybrid-call-sheet]
canonical_site: tools
canonical_path: /article/tool-ai-hybrid-call-sheet/
status: published
diagram: /images/diagrams/zh/tool-ai-hybrid-call-sheet.svg
diagram_alt: 实拍加 AI 混合通告单四时段示例图：时段、实拍组、后期与 AI 并行三栏。
diagram_caption: 通告单新增是否含 AI、谁复核、记录卡编号三列；没有记录卡的生成镜头不进剪辑。
difficulty: beginner
stage: field-note
format: template
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-ai-budget-time, tools.template.tool-ai-shot-continuity]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>任务：一张通告单同时管住实拍组和本地 AI 后期，避免“等生成”拖住现场，也避免没有记录的 AI 镜头混进成片。读完直接拿走栏位表与填法示例。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-ai-hybrid-call-sheet-core">
  <img src="/images/diagrams/zh/tool-ai-hybrid-call-sheet.svg" width="1280" height="720" alt="实拍加 AI 混合通告单四时段示例：时段、实拍组、后期与 AI 并行三栏。">
  <figcaption>通告单新增是否含 AI、谁复核、记录卡编号三列；没有记录卡的生成镜头不进剪辑。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 混合通告单的关键是**给 AI 镜头加可追溯栏位**：是否含 AI、谁复核、记录卡编号。没有记录卡的生成镜头不进剪辑；实拍组收工前，后期组要交当日生成候选与取舍说明。

| 栏位 | 填什么 | 示例 |
| --- | --- | --- |
| 时段 | 起止时间 | 09:00–11:00 |
| 实拍组 | 机位、镜头号、内容 | 产品特写 4 镜（镜头 1–4） |
| 后期 / AI 并行 | 当天要跑的生成或整理任务 | 整理背景板，核对光向与色温 |
| 是否含 AI | 是 / 否 | 是（镜头 8–9） |
| 谁复核 | 姓名 | 王×× |
| 记录卡编号 | 每镜一张 | REC-008、REC-009 |

| 时段 | 实拍组 | 后期 / AI 并行 |
| --- | --- | --- |
| 09:00–11:00 | 拍产品特写 4 镜 | 整理已生成背景板，核对光向与色温 |
| 11:00–13:00 | 拍手部动作 3 镜 | 导出上午素材，标记好镜与备用文件 |
| 14:00–16:00 | 补拍反光板镜 2 镜 | 生成 2 个空镜候选（镜头 8–9），留记录卡 |
| 16:00–17:00 | 现场对片，确认次日清单 | 当日生成 14 次选 2 条，归档种子与提示词 |

1. **开机前填好镜头表。** 每个镜头标明实拍、AI 补镜还是混合。
2. **给 AI 镜头编号。** 每个生成镜头一个记录卡号（REC-001 起），写进通告单对应时段。
3. **现场每小时对一次。** 实拍组与后期组各报进度，发现生成卡住立刻改实拍或换方案。
4. **收工前归档。** 记录卡与素材一起备份，没有卡的镜头直接弃用。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 现场等生成结果 | 把 AI 出片排进实拍等待时间 | 生成任务放空档或夜间跑，现场只做不依赖结果的事 |
| 找不到某条镜头用哪次生成 | 没有记录卡编号 | 立即补卡并按文件时间回溯，之后无卡不进剪辑 |
| 光影对不上又重拍 | 实拍前没填连续性核对表 | 实拍前先填基准（光向、色温、焦段），现场拍照存档 |
| 复核人不在场 | 通告单没写“谁复核” | 每个 AI 镜头指定唯一复核人，缺人则不采用 |

## 验收清单

- [ ] 通告单每个时段都有实拍组与后期组两栏。
- [ ] 所有 AI 镜头有记录卡编号、复核人。
- [ ] 收工前当日记录卡与素材已备份。
- [ ] 第二天清单已由实拍与后期双方确认。

- 本页是模板与填法，不替代你所在地区的拍摄许可、用电安全与劳动时间规定。
- 生成内容标识与授权按平台规则和《人工智能生成合成内容标识办法》执行。

把实拍与 AI 镜头写在同一张通告单上，最重要的是让摄影师、演员和后期知道“今天必须拿走什么”。下面是一份两日制的排法，可直接套进自己的表。

| 时间 | 实拍组 | AI/后期组 | 当天必须交出的记录 |
| --- | --- | --- | --- |
| 第 1 天上午 | 定妆、机位测试、实拍人物近景 | 确认角色定妆卡与场景参考图 | 3 张定妆照、每条至少 2 个可用镜次 |
| 第 1 天下午 | 空镜、手部与道具特写 | 生成 3 条风格样片并确认参数 | 镜头编号、时长、素材备份清单 |
| 第 2 天上午 | 补拍遗漏镜头（若有） | 批量生成剩余 AI 镜头，逐条记录种子与失败次数 | 生成记录卡（模型/版本/耗时/失败原因） |
| 第 2 天下午 | 不排新拍摄，只做补录 | 粗剪、字幕、声音、客户审片 | v1 成片与修改清单 |

**交接规则：** 实拍文件按“日期-场景-镜号”命名，AI 输出同时保存提示词、种子、参考图、参数和原始输出；任何一方改镜头，都在同一张表里改状态，不在聊天记录里口头改。**失败预警：** 把 AI 生成排在实拍之前却不给参考图，会导致演员服装、光向和背景都对不上；把 AI 当“随时可重来”而不预留 GPU 时间，最后一天容易卡在渲染。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [Hugging Face Diffusers 官方文档](https://huggingface.co/docs/diffusers/index) — 2026-12-27 核对。用于支撑《实拍加 AI 混合通告单模板：一行写清谁在什么时间做什么》中混合流程中的本地模型版本与输入约束相关表述；具体条款与参数以官方现行页面为准。
- [2. Wan2.1 官方仓库（本地模型与许可）](https://github.com/Wan-Video/Wan2.1) — 官方公开页面

<!-- SOURCES_END -->
