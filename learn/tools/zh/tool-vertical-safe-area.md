---
id: tools.template.tool-vertical-safe-area
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-vertical-safe-area
translation_status: source
title: "竖屏 9:16 安全区模板：1080×1920 怎么摆字幕"
summary: "短视频竖屏构图的像素级安全区模板：标题、人物眼睛、字幕与按钮遮挡区怎么摆，附参数表和验收清单。"
slug: tool-vertical-safe-area
aliases: [tool-vertical-safe-area]
canonical_site: tools
canonical_path: /article/tool-vertical-safe-area/
status: published
diagram: /images/diagrams/zh/tool-vertical-safe-area.svg
diagram_alt: 竖屏 9:16 安全区模板图
diagram_caption: 1080×1920 画布：顶部留 220 像素、底部留 360 像素、左右各留 60 像素给平台 UI。
difficulty: beginner
stage: field-note
format: worksheet
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [S-BH, S-ADOBE, S-W3C]
depth: deep
deep_minutes: 7
related: [tools.template.tool-multiplatform-cut-check, formats.case.case-podcast-vertical]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DEEP_DIVE_START -->
<p>任务与结论：竖屏不是把横屏塞满，而是先留出平台 UI 会盖住的区域，再把人物和字幕放进真正可见的中间。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-vertical-safe-area-core">
  <img src="/images/diagrams/zh/tool-vertical-safe-area.svg" width="1280" height="720" alt="竖屏 9:16 安全区模板图">
  <figcaption>1080×1920 画布：顶部留 220 像素、底部留 360 像素、左右各留 60 像素给平台 UI。</figcaption>
</figure>
<!-- DIAGRAM_END -->

同一支竖屏视频在不同 App 里会被顶部状态栏、右侧按钮和底部文案遮挡。按 1080×1920 划分安全区，可以一次导出多地播放。

| 区域 | 像素位置 | 放什么 |
| --- | --- | --- |
| 顶部危险区 | 0–220px | 不放标题与人物眼睛 |
| 中间安全区 | 220–1560px | 人物眼睛、主体、上三分之一 |
| 字幕带 | 1200–1500px | 每行不超过 14 字，深色描边 |
| 底部危险区 | 1560–1920px | 避开按钮、账号名与购物车 |

## 操作步骤

1. **先建 1080×1920 安全参考线**：在剪辑软件里画 4 条线：上 220、下 1560、左右 60；导出前打开对照。
2. **人物眼睛放上三分之一**：让眼睛落在约 600–700px 高度，头顶不要贴顶；人物面向镜头留出视线空间。
3. **字幕放中下部安全带**：字幕基线约 1300–1450px，每行不超过 14 字；白字加深色描边或半透明底。
4. **导出后用真机预览**：在目标 App 预览一遍，检查右侧按钮和底部文案是否挡住字幕或产品。

例如 1080×1920 竖屏：人物眼睛放在 y=640，字幕放在 y=1380，左右各留 60；标题放 y=260，避开顶部 220；底部 360 像素只放背景，不放关键信息。真机预览时右侧 120 像素按钮区没有压住任何文字。

## 常见失败与误读

- 字幕放在底部 1800px，被账号名和购物车遮住
- 人物头顶贴画面边缘，看起来像被切了一刀
- 白字没有描边，叠在亮窗上完全看不清

- [ ] 1080×1920 参考线已建并逐镜检查
- [ ] 人物眼睛在上三分之一、左右留视线空间
- [ ] 字幕不进入底部 360px、每行不超 14 字
- [ ] 目标 App 真机预览通过

<!-- SOURCES_START -->
## 参考与延伸阅读

- [1. B&H Explora 摄影与灯光公开教程](https://www.bhphotovideo.com/explora（核对曝光、灯光与录音基础）) — 官方公开页面
- [2. Adobe Premiere Pro 用户指南](https://helpx.adobe.com/premiere-pro/user-guide.html（核对剪辑、色彩与导出设置）) — 官方公开页面
- [3. W3C WCAG 2.1 快速参考](https://www.w3.org/WAI/WCAG21/quickref/（核对字幕可读性与对比度）) — 官方公开页面

<!-- SOURCES_END -->
