---
id: post.case.case-color-match-mixed
site: post
type: case
lang: zh
route_role: core
translation_key: post.case.case-color-match-mixed
translation_status: source
title: "混合光调色复盘：窗光、钨丝灯与 LED 怎么统一"
summary: "一次室内 5 镜混合光拍摄的调色复盘：现场灰卡、示波器匹配、肤色校正与 3 个常见失败。"
slug: case-color-match-mixed
aliases: [case-color-match-mixed]
canonical_site: post
canonical_path: /article/case-color-match-mixed/
status: published
diagram: /images/diagrams/zh/case-color-match-mixed.svg
diagram_alt: 混合光调色四步复盘图
diagram_caption: 先拍灰卡/白纸，再用示波器对齐曝光与白平衡；不要用滤镜掩盖跳色。
difficulty: beginner
stage: field-note
format: case-study
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [S-BH, S-ADOBE, S-CC]
depth: deep
deep_minutes: 9
related: [main.path.path-editor-colorist, formats.case.case-local-ai-bookshop]
source_kind: sourced
content_type: case-study
formats: []
stages: []
---
<!-- DEEP_DIVE_START -->
<p>任务与结论：混合光不可怕，可怕的是每拍一个机位就换一次自动白平衡。调色第一步不是套风格，而是让相邻镜头看起来像同一时间、同一空间。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="case-color-match-mixed-core">
  <img src="/images/diagrams/zh/case-color-match-mixed.svg" width="1280" height="720" alt="混合光调色四步复盘图">
  <figcaption>先拍灰卡/白纸，再用示波器对齐曝光与白平衡；不要用滤镜掩盖跳色。</figcaption>
</figure>
<!-- DIAGRAM_END -->

室内常有窗光、暖色灯和 LED 补光三种色温，直接套滤镜会让肤色一会儿橙一会儿青。先拍参照物，再在示波器上对齐，最后才做整体风格。

| 步骤 | 看什么 | 通过标准 |
| --- | --- | --- |
| 曝光对齐 | 波形/直方图中间调 | 5 个镜头肤色亮度差不超过 0.3 档 |
| 白平衡对齐 | 白纸/灰卡与肤色 | 白墙不过黄不过蓝，肤色自然 |
| 镜头匹配 | 相邻镜头切换 | 不跳色、不跳饱和 |
| 风格与输出 | 整体色调与平台压缩 | 手机与电脑观感一致，未压出色块 |

## 操作步骤

1. **现场先拍 1 张灰卡**：每个光线条件拍 3 秒灰卡或白纸，放在同一位置；后期用它校白平衡和曝光。
2. **用示波器对齐 5 个镜头**：先校中间调与黑位，再看肤色矢量；不要凭眼睛直接拉饱和度。
3. **局部修正人物肤色**：窗光侧的蓝反光用局部色温或遮罩修，别把整张画面拉暖导致背景发黄。
4. **最后才加风格 LUT**：风格 LUT 放最后并降强度；导出前在手机看一遍，检查暗部是否糊成一团。

例如 5 个室内镜头：3 个靠窗偏蓝、2 个靠暖灯偏黄。后期先用灰卡对齐白平衡，再把 5 个镜头中间调统一到约 45% 亮度；肤色从偏橙拉回自然，背景暖灯保留 20% 暖度；最后套 30% 强度风格 LUT，手机回看无断层。

## 常见失败与误读

- 全程自动白平衡，切镜头时人物脸色忽冷忽热
- 用高饱和滤镜掩盖曝光不足，暗部噪点被放大
- 字幕白色叠在过曝窗景上，完全看不清

- [ ] 每个光线条件有灰卡/白纸参照
- [ ] 相邻镜头切换不跳曝光、不跳白平衡
- [ ] 肤色自然、不过橙不过青
- [ ] 手机与电脑回看字幕对比度与暗部细节合格

<!-- SOURCES_START -->
## 参考与延伸阅读

- [1. B&H Explora 摄影与灯光公开教程](https://www.bhphotovideo.com/explora（核对曝光、灯光与录音基础）) — 官方公开页面
- [2. Adobe Premiere Pro 用户指南](https://helpx.adobe.com/premiere-pro/user-guide.html（核对剪辑、色彩与导出设置）) — 官方公开页面
- Creative Commons 许可说明，https://creativecommons.org/licenses/（核对调色 LUT/预设的来源与授权）

<!-- SOURCES_END -->
