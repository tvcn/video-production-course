---
id: formats.case.case-local-ai-bookshop
site: formats
type: case
lang: zh
route_role: core
translation_key: formats.case.case-local-ai-bookshop
translation_status: source
title: "教学复盘：独立书店 60 秒片，6 个实拍镜加 3 个本地 AI 空镜"
summary: "两人、24GB 显存、两天做完：实拍 6 镜保真实感，本地 AI 补 3 个插入空镜；含镜头分工表、成本工时与踩坑修复，适合第一次做混合短片的小团队。"
slug: case-local-ai-bookshop
aliases: [case-local-ai-bookshop]
canonical_site: formats
canonical_path: /article/case-local-ai-bookshop/
status: published
diagram: /images/diagrams/zh/case-local-ai-bookshop.svg
diagram_alt: 独立书店 60 秒片实拍镜头、本地 AI 空镜与成本工时的三栏对照图。
diagram_caption: 实拍负责人物与招牌，AI 只补 3 个插入空镜；成本 0 元 API，总工时约 2 天。
difficulty: beginner
stage: field-note
format: case-study
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1, CAC]
depth: deep
deep_minutes: 9
related: [main.path.path-local-ai-film, tools.template.tool-ai-hybrid-call-sheet, story.screenplay.logline]
source_kind: sourced
content_type: case-study
formats: ["narrative-short"]
stages: ["initiation", "story", "script", "storyboard", "keyframes", "sound", "generation", "editing", "finish", "delivery"]
---
<!-- DEEP_DIVE_START -->
<p>任务：一家独立书店想拍 60 秒宣传片，预算只够两个人两天。读完这份教学复盘，你能看清实拍与本地 AI 空镜怎样分工、成本与工时怎么算、哪一步最容易返工。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="case-local-ai-bookshop-core">
  <img src="/images/diagrams/zh/case-local-ai-bookshop.svg" width="1280" height="720" alt="独立书店 60 秒片：6 个实拍镜头、3 个本地 AI 空镜与成本工时的三栏对照图。">
  <figcaption>实拍负责人物与招牌，AI 只补 3 个插入空镜；成本 0 元 API，总工时约 2 天。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 这家书店的片子适合“实拍主体 + 本地 AI 补空镜”。人物、招牌、读者侧脸必须实拍；书页翻动、雨夜橱窗、旧照片修复三个插入镜头用本地模型生成。总成本 0 元 API，总工时约 2 天（16 小时）。教学示范，数字为演示预算。

| 镜头 | 类型 | 内容 | 为什么这样分 |
| --- | --- | --- | --- |
| 1–6 | 实拍 | 店主翻书、门口招牌、书架横移、读者侧脸、收银台特写、夜景外景 | 有人物正脸、真实环境声与招牌文字，AI 容易出错 |
| 7 | 本地 AI | 书页翻动特写 | 微距翻页难拍稳，AI 可补氛围插入 |
| 8 | 本地 AI | 雨夜橱窗 | 外景下雨不可控，AI 生成 1 条备用 |
| 9 | 本地 AI | 旧照片修复动效 | 老照片只有一张，AI 做轻微动态化 |

| 项目 | 工时/成本 | 说明 |
| --- | --- | --- |
| 实拍 | 1 天，2 人 | 1 台微单 + 1 支变焦 + 店内暖光 |
| 本地出片 | 3 小时，0 元 API | 试 14 次选 3 条，24GB 显存，5 秒 480P |
| 剪辑与调色 | 4 小时 | 统一色温到约 4000K |
| 音乐与字幕 | 1.5 小时 | 可商用曲库 + 字幕 QC |
| 合计 | 约 16 小时 | 两人约 2 个工作日 |

1. **拍前踩点。** 记下店内光源位置与色温，招牌镜头留出 30 秒拍干净空镜。
2. **先拍实拍。** 6 个镜头一次拍完，当天备份两份，标好文件名。
3. **再跑 AI。** 提示词写清“自然光、暖色、无人物正脸、浅景深”，每镜只留 3 条候选。
4. **合成验收。** 逐镜对照色温、颗粒与光线方向；不一致就调色而不是重生成。
5. **交付留证。** 片尾标注“含 AI 辅助生成画面”，记录卡与音乐授权一起归档。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| AI 书页镜头出现乱码文字 | 模型生成书页上的字容易变形 | 提示词写“无文字书页”，或虚化处理 |
| 橱窗镜头光线方向与实拍相反 | 提示词没写光向 | 补写“路灯从画面右侧打来”，重试 3 次 |
| 店主说画面“太假” | AI 空镜颗粒过干净 | 加轻微胶片颗粒与噪点匹配实拍 |
| 字幕被平台标红 | 字幕与画面口型不同步 | 按字幕 QC 五步重查时间轴（见 /article/tool-ai-subtitle-qc/） |

例如：独立书店 60 秒片用 6 个实拍镜加 3 个本地 AI 空镜；14 次生成选出 3 个镜头，全片合计约 16 小时、0 元 API 成本。

## 验收清单

- [ ] 6 个实拍镜头文件名与镜头表一一对应。
- [ ] 3 个 AI 空镜各有记录卡（提示词、种子、模型版本、取舍理由）。
- [ ] 全片色温与颗粒统一，AI 镜头不出现人物正脸。
- [ ] 片尾或简介有 AI 辅助生成标注。
- [ ] 音乐与字体授权已归档。

- 这是教学示范复盘：工时、成本与尝试次数为演示设定，不是客户项目实测；换项目请按 /article/tool-ai-budget-time/ 重算。
- 本地模型许可与显存以官方仓库为准；生成内容标识按《人工智能生成合成内容标识办法》与平台规则执行。
- 完整学习路径见[本地 AI 片场之路](/article/path-local-ai-film/)。

这条 60 秒书店片在初剪后收到三类典型意见：把 3 个 AI 空镜换一个、把旁白删短、加一句“本片部分空镜为 AI 生成”。编辑可以用一张改稿边界表回应，而不是无限返工。

| 意见 | 处理 | 原因 | 工时 |
| --- | --- | --- | --- |
| 换掉 1 个 AI 空镜 | 重新生成 1 镜并从备选里替换，保留同光向与色调 | 只换单个镜头不破坏整体结构 | 约 40 分钟，含验收 |
| 旁白删短 10 秒 | 重排字幕断句和音乐落点，不重新拍摄 | 实拍人物镜头不变 | 约 1 小时 |
| 加 AI 标识 | 片尾与发布文案各加 1 处，台账补记 | 让观众知道空镜来源，降低误导 | 约 15 分钟 |

**失败与边界：** 客户若要求把真实书店的招牌或书封改成 AI 生成画面，要拒绝并说明“真实场景与商品的可见信息不应被生成替代”；若要求把 AI 镜头加进新闻性或证言段落，也应改为实拍或删除。成片交付包同时附镜头分工表、AI 使用记录与素材授权清单，方便客户二次发布时复核。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [2. Wan2.1 官方仓库（Apache 2.0）](https://github.com/Wan-Video/Wan2.1) — 官方公开页面
- [3. 国家网信办等，《人工智能生成合成内容标识办法》](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — 官方公开页面

<!-- SOURCES_END -->
