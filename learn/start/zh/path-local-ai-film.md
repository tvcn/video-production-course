---
id: main.path.path-local-ai-film
site: main
type: path
lang: zh
route_role: core
translation_key: main.path.path-local-ai-film
translation_status: source
title: 本地 AI 片场之路：把传统拍片流程接到本地 AI 出片
summary: 七站学习路径：从一句话故事、分镜定妆、镜头分工到本地出片、配音字幕与交付台账；每站给出交付物、验收标准、显存与工时算法，照着流程就能做出一条 60 秒样片。
slug: path-local-ai-film
aliases: [path-local-ai-film]
canonical_site: main
canonical_path: /article/path-local-ai-film/
status: published
diagram: /images/diagrams/zh/path-local-ai-film.svg
diagram_alt: 本地 AI 片场之路七站学习路径图：定题与故事、分镜与定妆、镜头分工、本地出片、配音与音乐、剪辑与字幕、交付与台账。
diagram_caption: 七站分别对应 AI 分站 /studio/ 的一个工位；一站做完再进下一站，不跳站。
difficulty: beginner
stage: field-note
format: learning-path
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1, FFmpeg]
depth: deep
deep_minutes: 12
related: [story.screenplay.logline, tools.template.tool-ai-budget-time, formats.case.case-local-ai-bookshop]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["initiation"]
---
<!-- DEEP_DIVE_START -->
<p>任务：用一台 24GB 显存的电脑，把一条 60 秒短片从想法做到能交片。读完这条路径，你能把传统拍片流程拆成七个工位，知道每一站交付什么、怎么验收、AI 该用在哪一步、哪一步必须回到实拍或人工。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="path-local-ai-film-core">
  <img src="/images/diagrams/zh/path-local-ai-film.svg" width="1280" height="720" alt="本地 AI 片场之路七站学习路径：定题与故事、分镜与定妆、镜头分工、本地出片、配音与音乐、剪辑与字幕、交付与台账。">
  <figcaption>七站分别对应 AI 分站 /studio/ 的一个工位；一站做完再进下一站，不跳站。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 本地 AI 出片不是“输入提示词等结果”，而是把传统流程里**写故事、画分镜、排镜头、控连续性、做声音、过验收**六个能力接到本地模型上。七站走完，你得到的不是“AI 很厉害”的感想，而是一条有镜头表、有记录卡、有授权与标识的 60 秒成片。

**适用条件：** 有 12GB 以上显存的电脑（推荐 24GB），会用剪映或达芬奇一类剪辑软件，愿意按流程做记录。没有显卡也能走前三站，出片改用实拍。

**不适用：** 需要电视台级稳定交付、要求每个镜头 100% 可控、或所在机构禁止生成式内容的项目。

| 站 | 学什么 | 交付物 | 验收标准 |
| --- | --- | --- | --- |
| 1 定题与故事 | 一句话故事、10 分钟 beat sheet | 一句话梗概 + 5 段节拍 | 主角、欲望、障碍各能用一个名词说清 |
| 2 分镜与定妆 | 6 格分镜、角色定妆卡与参考图 | 6 格分镜 + 定妆卡 | 每格写清景别、焦段、光向 |
| 3 镜头分工 | 镜头表分出实拍 / AI 补镜 / 混合 | 镜头表 + 连续性核对表 | 每个 AI 镜头都写明理由与备选 |
| 4 本地出片 | 选模型、算显存、跑 5 秒样片 | 5 秒样片 3 条 + 记录卡 | 单条耗时、失败次数、种子全部记录 |
| 5 配音与音乐 | 真人配音或本地 TTS、音乐授权 | 音轨 2 条 + 授权/标识记录 | 每段声音来源可查，合成语音已标识 |
| 6 剪辑与字幕 | 粗剪节奏、字幕 QC、混音检查 | 60 秒成片 v1 | 字幕行宽 ≤16 字、CPS ≤9、对白清楚 |
| 7 交付与台账 | 导出母版与竖版、归档记录 | 成片 + AI 使用记录表 | 许可、标识、记录卡三样齐全 |

七站分别对应 AI 分站工位：[故事工位](https://ai.tvcn.org/studio/story/)、[分镜工位](https://ai.tvcn.org/studio/storyboard/)、[镜头工位](https://ai.tvcn.org/studio/video/)、[本地栈工位](https://ai.tvcn.org/studio/stack/install/)、[声音工位](https://ai.tvcn.org/studio/voice/)、[剪辑工位](https://ai.tvcn.org/studio/edit/)、[交付工位](https://ai.tvcn.org/studio/deliver/)。配套实操可看四个教学示范：[独立书店 60 秒片](/article/case-local-ai-bookshop/)、[30 秒产品片](/article/case-hybrid-product-30s/)、[同一场夜戏三条路线](/article/case-one-scene-night/)、[纪录短片字幕与朗读](/article/case-ai-subtitle-voice-doc/)；模板见[预算与工期表](/article/tool-ai-budget-time/)等 6 篇。

## 完整例子：60 秒样片的工期与显存预算

设定：24GB 显存，目标 60 秒、9 个镜头（6 个实拍 + 3 个本地 AI 空镜），两人团队。以下为教学预算，不是本机实测。

| 阶段 | 工时 | 显存/算力 | 备注 |
| --- | --- | --- | --- |
| 1 故事与节拍 | 2 小时 | 无 | 一句话反复改 3 版 |
| 2 分镜与定妆 | 3 小时 | 无 | 6 格手绘即可 |
| 3 镜头表与连续性 | 1.5 小时 | 无 | 每镜标实拍或 AI |
| 4 本地出片 | 3 小时 | 24GB，5 秒 480P | 3 镜 × 每镜试 4 次 = 12 次 |
| 5 配音与音乐 | 2 小时 | CPU 可跑本地 TTS | 真人配音另计 |
| 6 剪辑与字幕 | 4 小时 | 无 | 字幕 QC 留 30 分钟 |
| 7 交付与台账 | 1 小时 | 无 | 母版 + 竖版各一 |
| 合计 | 约 16.5 小时 | 单卡 24GB | 两人约 2 个工作日 |

显存算法：单次耗时 × 尝试次数 × 镜头数 = 出片总时长。按单次 4 分钟、每镜 4 次、3 镜算，约 48 分钟纯生成；再加模型加载与失败重试，预算 3 小时较稳。

## 怎么做：第一周就走完七站

1. **第 1 天：** 写一句话故事与 5 段节拍，找朋友念一遍，听不懂就改。
2. **第 2 天：** 画 6 格分镜，给每个角色写定妆卡（年龄、发型、上衣颜色、禁止变化项）。
3. **第 3 天：** 填镜头表，确定哪些镜头实拍、哪些 AI 补镜；填连续性核对表。
4. **第 4 天：** 装好本地模型，先跑 5 秒 480P 样片，记录耗时、失败次数、种子。
5. **第 5 天：** 实录或本地 TTS 配音，整理音乐授权；按法规给合成语音加标识。
6. **第 6 天：** 粗剪、字幕 QC、混音；导出 60 秒成片与竖版 30 秒。
7. **第 7 天：** 归档记录卡、许可与标识，写 200 字复盘：哪一步花了最多时间。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 第一站就卡住，故事说不清 | 想拍“感觉”而不是事件 | 用“谁想要什么，被什么挡住”重写一句话 |
| AI 镜头人物前后不像 | 没有定妆卡与参考图 | 固定参考图与种子，只生成背影或手部 |
| 出片排到晚上还没好 | 没按“单次耗时 × 尝试次数”算工期 | 降分辨率、减少镜数，先交 3 镜版本 |
| 声音被平台要求整改 | 用了未授权音乐或未标识合成语音 | 换可商用音乐，给合成语音加显式标识 |
| 成片交不出去 | 记录卡、许可、标识缺一项 | 用第 7 站清单逐项补齐再交 |

## 验收清单

- [ ] 一句话故事与 5 段节拍齐全，非主创能复述。
- [ ] 6 格分镜与定妆卡完成，每格有景别、焦段、光向。
- [ ] 镜头表标明实拍 / AI / 混合，并附连续性核对表。
- [ ] 本地样片有记录卡：模型、版本、提示词、种子、耗时、失败次数。
- [ ] 配音与音乐有授权/标识记录。
- [ ] 成片通过字幕 QC 与混音检查，母版与竖版都已导出。
- [ ] 交付包含 AI 使用记录表与许可清单。

## 边界

- 这是一条学习路径，不是“零基础一天出大片”的承诺；工时数字为教学预算，请按自己的机器与团队重算。
- 本地模型的许可、显存与能力以官方仓库与模型卡为准；许可差异可看[开源视频生成模型简史](https://his.tvcn.org/article/open-video-model-history/)。
- 生成内容的标识义务以《人工智能生成合成内容标识办法》与平台规则为准。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [2. Wan2.1 官方仓库（Apache 2.0，模型与显存口径）](https://github.com/Wan-Video/Wan2.1) — 官方公开页面
- [3. FFmpeg 官方文档（转码、字幕与音轨处理）](https://ffmpeg.org/documentation.html) — 官方公开页面
- [4. 国家网信办等，《人工智能生成合成内容标识办法》](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — 官方公开页面

<!-- SOURCES_END -->
