---
id: tools.tutorial.proxy-create
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.proxy-create
translation_status: source
title: 代理生成：剪辑不卡
summary: 代理按时间线和交付分辨率生成，别用完整分辨率硬剪；代理不对，字幕和构图会错。
slug: proxy-create
aliases:
- proxy-create
canonical_site: tools
canonical_path: /article/proxy-create/
status: published
diagram: /images/diagrams/zh/proxy-create.svg
diagram_alt: 代理生成：剪辑不卡的结构示意图。
diagram_caption: 看“按按四分之一分辨率生成 ProRes Proxy，放独立 SSD”和“放独立 SSD”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [tools.delivery.publish-checklist, tools.capability.reflector, shoot.camera.composition]
source_kind: sourced
sources:
- S34
- S60
- S60
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>生成代理时不要改文件名，也不要换目录结构。剪辑软件靠原名和时间码回批；改名会让回批变成手工找文件。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="proxy-create-core">
  <img src="/images/diagrams/zh/proxy-create.svg" alt="代理生成：剪辑不卡的结构示意图。">
  <figcaption>看“按按四分之一分辨率生成 ProRes Proxy，放独立 SSD”和“放独立 SSD”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-proxy-create-deep-check">
  <img src="/images/diagrams/zh/tools-proxy-create-check-zh.svg" width="1280" height="720" alt="代理生成：剪辑不卡 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>代理按时间线和交付分辨率生成，别用完整分辨率硬剪；代理不对，字幕和构图会错。</strong></p>

## 代理要保留原名、时间码和卷名

<p>代理分辨率按时间线需要选：多机位 4K 可以降到 1080p 或 720p，但帧率和色彩空间要跟原素材一致。</p>

## 代理规格：能剪、能回套、不丢原片

<p>代理不是“压小就行”。要在同一时间码、同一帧率、同一文件名下回套原片；否则剪辑一换回原片就错位。</p>
<ol><li>常用：1080p ProRes Proxy 或 H.264 高码率，帧率与源一致，音频保留。</li><li>文件名加 <code>_proxy</code>，不要改卷名和 reel；回套用原始媒体路径。</li><li>原片单独存放，代理单独项目；不要在代理上做最终调色。</li></ol>
<p>验收：随机抽一个剪切点，回套原片后帧位不偏移；音频同步不掉。偏移就检查帧率和时间码。</p>

## 适用范围与边界

<p>代理不是交付。输出母版前确认时间线链接的是原素材；链接代理直接导出，画质会掉一档。</p>
<ul><li>别用代理做最终导出；一换回原片，字幕位置全偏</li></ul>

## 操作步骤

<ol><li>按四分之一分辨率生成 ProRes Proxy。</li><li>放独立 SSD。</li><li>回套时检查时间码和构图。</li></ol>

## 常见错误

<p>这里的常见错误是跳过「代理是四分之一分辨率 ProRes Proxy，放在独立 SSD」。一旦失败，回到上一步重做，不要用剪辑或说明补漏洞。</p>

## 完整例子

<p>教学假设：4K 多机位时间线。按时间线需要生成四分之一分辨率 ProRes Proxy，帧率和色彩空间跟原素材一致；放独立 SSD；回套检查时间码和构图；若字幕位置错，先查代理分辨率而不是重剪。</p>

## 可复用产出

<a href="../../assets/templates/proxy-create-record.zh.md" download>下载代理生成：剪辑不卡工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 代理是四分之一分辨率 ProRes Proxy，放在独立 SSD。 | 通过/不通过，记日期 |
| 检查 2 | 时间线和代理命名能对应回原片。 | 通过/不通过，记日期 |
| 检查 3 | 回套后时间码和构图与代理版一致。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S34] [Adobe：Premiere Pro 官方指南](https://helpx.adobe.com/premiere-pro/user-guide.html) — 2026-11-26 访问。用于核对「代理要保留原名、时间码和卷名」一节的术语/方法/规则（Premiere Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20250821095308/https://helpx.adobe.com/premiere-pro/user-guide.html)
- [S60] [Apple：Final Cut Pro 官方指南](https://support.apple.com/guide/final-cut-pro/welcome/mac) — 2026-11-26 访问。用于核对「代理规格：能剪、能回套、不丢原片」一节的术语/方法/规则（Final Cut Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261013053118/https://support.apple.com/guide/final-cut-pro/welcome/mac)

<!-- SOURCES_END -->
