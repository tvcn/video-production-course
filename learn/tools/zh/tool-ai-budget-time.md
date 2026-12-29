---
id: tools.template.tool-ai-budget-time
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-ai-budget-time
translation_status: source
title: "本地 AI 出片预算与工期表模板：先算显存，再算工时"
summary: "把“单次耗时 × 尝试次数 × 镜头数”写进预算表：按 24GB、16GB、12GB 以下三档给建议档位与工期系数，附可直接抄用的栏位和 10 镜样片算例。"
slug: tool-ai-budget-time
aliases: [tool-ai-budget-time]
canonical_site: tools
canonical_path: /article/tool-ai-budget-time/
status: published
diagram: /images/diagrams/zh/tool-ai-budget-time.svg
diagram_alt: 本地 AI 出片预算与工期三档对照图：24GB、16GB、12GB 以下的建议档位与工期算法。
diagram_caption: 先按显存档位选任务，再用“单次耗时 × 尝试次数 × 镜头数”算工期。
difficulty: beginner
stage: field-note
format: template
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [Studio, Wan2.1]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-ai-hybrid-call-sheet, tools.template.tool-ai-shot-continuity]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["initiation", "keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>任务：给本地 AI 出片项目做一张能签字确认的预算与工期表。读完拿走三样东西：显存档位对照、工期计算公式、可直接抄进表格的栏位。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-ai-budget-time-core">
  <img src="/images/diagrams/zh/tool-ai-budget-time.svg" width="1280" height="720" alt="本地 AI 出片预算与工期三档对照图：24GB、16GB、12GB 以下的建议任务与工期算法。">
  <figcaption>先按显存档位选任务，再用“单次耗时 × 尝试次数 × 镜头数”算工期。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 工期不是“问模型要多久”，而是算出来的：**总时长 = 单次耗时 × 每镜尝试次数 × 镜头数 × 1.3（加载与重试系数）**。先按显存定档位，再把算出来的数字写进预算表，最后才谈交片日期。

| 显存档位 | 建议先跑 | 工期算法 |
| --- | --- | --- |
| 24GB | 5 秒 480P 一镜，单次 2 至 5 分钟 | 每镜 3 次尝试；10 镜 = 30 次 ≈ 2 小时出片 |
| 16GB | 小参数或量化模型，降分辨率或帧数 | 尝试次数上调到每镜 4 次，预算至少加 33% |
| 12GB 以下 | 只做参考图与短视频试验，不进正式片 | 正式镜头改实拍，AI 只做分镜预览 |

## 完整例子：10 镜 60 秒样片的预算

设定：24GB 显存，10 个镜头，单次 4 分钟，每镜 3 次，系数 1.3。

| 项目 | 计算 | 结果 |
| --- | --- | --- |
| 纯生成时长 | 4 分钟 × 3 次 × 10 镜 | 120 分钟 |
| 含加载与重试 | 120 × 1.3 | 156 分钟（约 2.6 小时） |
| 加剪辑与字幕 | 156 分钟 + 4 小时 | 约 6.6 小时 |
| 两人并行实拍日 | 另计 1 天 | 总计约 2 个工作日 |

1. **先测单次耗时。** 用最小档位跑 1 次 5 秒样片，把分钟数写进表格第一栏。
2. **定尝试次数。** 第一次做设 3 次/镜；人物正脸或复杂动作设 4 至 5 次。
3. **算总时长。** 按公式算，再加 30% 系数留给加载、报错与重启。
4. **写进合同或排期。** 把“显存、镜数、尝试次数、单次耗时、总时长”五行并列，双方确认后再开工。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 工期估短一半 | 没算失败重试 | 用 1.3 系数并记录实际失败率，下个项目修正 |
| 中途显存不够 | 档位选高了 | 立刻降分辨率或换小模型，保住交付节点 |
| 半天都在等加载 | 频繁切换模型 | 一次加载连续跑同模型镜头，再换模型 |
| 报价被压 | 没把记录与验收工时算进去 | 把记录卡、字幕 QC、标识检查单独列工时 |

## 验收清单

- [ ] 预算表写明显存、模型、分辨率、单次耗时。
- [ ] 每镜尝试次数与镜头数已填，总时长按公式算出。
- [ ] 加载与重试系数（建议 1.3）已单列。
- [ ] 剪辑、字幕、记录与验收工时单独列出。
- [ ] 排期表与实测记录能互相对照。

- 表内耗时为教学算法示例，不是本机实测；请用你自己的样片实测值替换。
- 显存口径以官方仓库与模型卡为准；模型许可差异见 https://his.tvcn.org/article/open-video-model-history/ 。

预算表不是算一次就完，至少要做一次敏感性测试：把分辨率从 480P 提到 720P、单镜从 5 秒加到 8 秒、每镜尝试次数从 3 次加到 5 次、打开量化或低显存卸载模式，各算一遍总工期。

| 变量 | 变化 | 对工期的影响 | 怎么记在表里 |
| --- | --- | --- | --- |
| 分辨率 | 480P → 720P | 单次耗时明显上升，24GB 以下更容易爆显存 | 单列“分辨率档”，不要把 480P 的耗时直接套到 720P |
| 单镜时长 | 5 秒 → 8 秒 | 单次耗时和失败重试一起涨 | 每镜写清目标时长，不按“一条 5 秒”估全部 |
| 尝试次数 | 3 次 → 5 次 | 总次数按比例增加 | 把“失败率”写进工期，不默认一次过 |
| 显存策略 | 全量加载 / 量化 / 卸载 | 单次可能变慢，但能避免 OOM 停机 | 表头写清模型版本与量化方式，换配置重新估 |

**失败预警：** 表算出来只够 1 天，却把补拍、字幕、客户改稿排在第二天，十有八九会翻车。工期表至少留出“验收与改稿”一栏；如果显存只有 12GB 以下，正式镜头不要硬上，先用参考图与 3 秒样片试水，把成片镜头改实拍或降低镜头数。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S-EXT1] [Hugging Face Diffusers 官方文档](https://huggingface.co/docs/diffusers/index) — 2026-12-27 核对。用于支撑《本地 AI 出片预算与工期表模板：先算显存，再算工时》中本地扩散模型管线的显存与耗时边界相关表述；具体条款与参数以官方现行页面为准。
- [2. Wan2.1 官方仓库（模型档位与显存口径）](https://github.com/Wan-Video/Wan2.1) — 官方公开页面

<!-- SOURCES_END -->
