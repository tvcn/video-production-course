---
id: tools.template.tool-delivery-qc-check
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-delivery-qc-check
translation_status: source
title: "成片交付 QC 检查表：导出前 5 分钟过一遍"
summary: "成片导出与交付前的 8 项 QC：技术参数、声音响度、字幕、黑帧、命名、授权与双备份，附可直接复制的检查表。"
slug: tool-delivery-qc-check
aliases: [tool-delivery-qc-check]
canonical_site: tools
canonical_path: /article/tool-delivery-qc-check/
status: published
diagram: /images/diagrams/zh/tool-delivery-qc-check.svg
diagram_alt: 成片交付 QC 四步图
diagram_caption: 导出前查 8 项：分辨率、帧率、响度、字幕、黑帧、文件名、授权、备份。
difficulty: beginner
stage: field-note
format: worksheet
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [S-BH, S-ADOBE, S-YT]
depth: deep
deep_minutes: 7
related: [main.path.path-producer, tools.template.tool-multiplatform-cut-check]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation", "finish", "delivery"]
---
<!-- DEEP_DIVE_START -->
<p>任务与结论：成片交付最怕“导出后才发现”。用 5 分钟按 8 项过一遍，能挡住大部分低级错误：黑帧、爆音、字幕错字、文件名混乱。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-delivery-qc-check-core">
  <img src="/images/diagrams/zh/tool-delivery-qc-check.svg" width="1280" height="720" alt="成片交付 QC 四步图">
  <figcaption>导出前查 8 项：分辨率、帧率、响度、字幕、黑帧、文件名、授权、备份。</figcaption>
</figure>
<!-- DIAGRAM_END -->

客户或平台不会替你检查技术问题，出错直接影响专业度。把 QC 固化成导出前的最后一步，每次都能稳定复现。

| 类别 | 检查项 | 通过标准 |
| --- | --- | --- |
| 画面 | 分辨率、帧率、黑帧、安全区 | 与合同/平台一致，无 >2 帧黑帧 |
| 声音 | 响度、峰值、左右声道 | 整体约 -14 至 -16 LUFS，无爆音 |
| 字幕 | 错别字、时间轴、对比度 | 逐句校对，白字有描边/底 |
| 文件与权益 | 命名、版本、授权、双备份 | 客户名_项目_v3_日期；授权台账齐全 |

## 操作步骤

1. **先完整看一遍成片**：不要只看片段；从头到尾用手机外放看一遍，记下所有卡顿、黑帧、错字。
2. **用软件看技术指标**：检查分辨率和帧率；用响度表看整体 LUFS 与峰值；查黑帧和冻结帧。
3. **字幕逐句校对**：人名、地名、数字、单位逐项核对；检查每行长度与安全区，导出 SRT 备份。
4. **按命名规范打包双备份**：文件名含客户/项目/版本/日期；成片、字幕、工程、授权与素材清单放 2 个位置。

例如 60 秒广告成片：导出 1920×1080、25fps、H.264 10Mbps；响度 -15 LUFS、峰值 -1dBTP；字幕 14 句逐句校对无错字；全片无超过 2 帧黑帧；文件命名 client_shop_v3_20261227.mp4，成片+字幕+工程+授权表双硬盘备份。

- 只看了开头 10 秒就交付，结尾有 8 帧黑场
- 响度忽大忽小，手机外放听不清对白
- 发给客户的文件叫 final_final_2.mp4，没人知道哪版最新

- [ ] 全片完整看过 1 遍（含手机外放）
- [ ] 分辨率/帧率/黑帧/响度均达标
- [ ] 字幕无错字，安全区与对比度合格
- [ ] 文件名、版本号、授权台账与双备份齐全

<!-- SOURCES_START -->
## 参考与延伸阅读

- [1. B&H Explora 摄影与灯光公开教程](https://www.bhphotovideo.com/explora（核对曝光、灯光与录音基础）) — 官方公开页面
- [2. Adobe Premiere Pro 用户指南](https://helpx.adobe.com/premiere-pro/user-guide.html（核对剪辑、色彩与导出设置）) — 官方公开页面
- [3. YouTube 社区准则与版权说明](https://www.youtube.com/howyoutubeworks/policies/copyright/（核对平台发布与版权要求）) — 官方公开页面

<!-- SOURCES_END -->
