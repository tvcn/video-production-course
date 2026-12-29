---
id: tools.template.tool-multiplatform-cut-check
site: tools
type: template
lang: zh
route_role: core
translation_key: tools.template.tool-multiplatform-cut-check
translation_status: source
title: "多平台一稿多剪检查表：1 条主片拆成 3 版"
summary: "把 1 条横屏主片拆成 16:9、9:16、1:1 三个版本的检查表：构图安全区、前 3 秒、字幕与导出参数逐项核对。"
slug: tool-multiplatform-cut-check
aliases: [tool-multiplatform-cut-check]
canonical_site: tools
canonical_path: /article/tool-multiplatform-cut-check/
status: published
diagram: /images/diagrams/zh/tool-multiplatform-cut-check.svg
diagram_alt: 多平台一稿多剪四步图
diagram_caption: 同一主片剪横屏、竖屏、方屏三版：检查安全区、字幕、前 3 秒与导出参数。
difficulty: beginner
stage: field-note
format: worksheet
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [S-BH, S-ADOBE, S-YT]
depth: deep
deep_minutes: 7
related: [tools.template.tool-vertical-safe-area, tools.template.tool-delivery-qc-check]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DEEP_DIVE_START -->
<p>任务与结论：一稿多剪不是把横屏直接压成竖屏，而是从原素材重新取景、重排开头、重设字幕安全区，再分别导出。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-multiplatform-cut-check-core">
  <img src="/images/diagrams/zh/tool-multiplatform-cut-check.svg" width="1280" height="720" alt="多平台一稿多剪四步图">
  <figcaption>同一主片剪横屏、竖屏、方屏三版：检查安全区、字幕、前 3 秒与导出参数。</figcaption>
</figure>
<!-- DIAGRAM_END -->

同一支片子发到不同平台，最容易被裁掉的是人物头部、字幕和关键产品。用检查表逐项过，能避免“导完才发现画面被切”。

| 版本 | 画面 | 导出参数 |
| --- | --- | --- |
| 横屏 16:9 | 1920×1080，留出平台下方进度条 | H.264，8–12Mbps，-14 LUFS |
| 竖屏 9:16 | 1080×1920，人物眼睛在上 1/3 | H.264，6–10Mbps，字幕不压底部按钮 |
| 方屏 1:1 | 1080×1080，主体居中 | H.264，6–10Mbps，首 3 秒有钩子 |

## 操作步骤

1. **先锁定主片版本**：主片定剪后再拆版；不要在多个比例里同时改结构，否则版本会乱。
2. **从原素材重取竖屏**：不要用裁切放大糊画面；尽量回到 4K 或原始素材重构图。
3. **重做开头 3 秒**：竖屏和方屏把最有用信息放前 3 秒，横屏可以稍缓；分别预览一次。
4. **逐版检查字幕安全区**：把平台 UI 遮挡区标出来，字幕和关键 product 不放底部 20%；导出后手机看一遍。

例如 1 条 60 秒主片：横屏 1920×1080、竖屏 1080×1920、方屏 1080×1080 各导出 1 版；竖屏重取 4 个镜头，字幕上移 180 像素，删掉 8 秒过渡。3 版共用同一文件名前缀，版本号 v3，分别上传前核对大小不超过 200MB。

## 常见失败与误读

- 把横屏硬裁成竖屏，人物头顶和字幕都被切掉
- 三版都用同一个开头，竖屏前 3 秒没有信息
- 一个版本改了结尾，其他版本没同步更新

- [ ] 三版都从主片定剪后拆分
- [ ] 人物/字幕/关键信息在安全区内
- [ ] 每版前 3 秒有明确信息
- [ ] 导出参数、文件名、版本号齐全

<!-- SOURCES_START -->
## 参考与延伸阅读

- [1. B&H Explora 摄影与灯光公开教程](https://www.bhphotovideo.com/explora（核对曝光、灯光与录音基础）) — 官方公开页面
- [2. Adobe Premiere Pro 用户指南](https://helpx.adobe.com/premiere-pro/user-guide.html（核对剪辑、色彩与导出设置）) — 官方公开页面
- [3. YouTube 社区准则与版权说明](https://www.youtube.com/howyoutubeworks/policies/copyright/（核对平台发布与版权边界）) — 官方公开页面

<!-- SOURCES_END -->
