---
id: post.assets.proxy-cache
site: post
type: article
lang: zh
route_role: core
translation_key: post.assets.proxy-cache
translation_status: source
title: 代理与缓存：别让硬盘先满
summary: 代理和缓存要放在独立盘，别让剪辑盘先满；满了就会掉帧。
slug: proxy-cache
aliases:
- proxy-cache
canonical_site: post
canonical_path: /article/proxy-cache/
status: published
diagram: /images/diagrams/zh/proxy-cache.svg
diagram_alt: 代理与缓存：别让硬盘先满的结构示意图。
diagram_caption: 看“代理和缓存放第二块 SSD”和“系统盘留 20% 空间，剪辑盘不要红”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.editing.proxy-workflow, post.delivery.qc, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S60
content_type: practical-guide
formats: []
stages: []
---
<p>代理是低分辨率副本，用来剪辑；缓存是软件生成的预览文件，用来播放特效。删缓存不会丢原素材，删代理会让时间线离线；两者要分目录。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="proxy-cache-core">
  <img src="/images/diagrams/zh/proxy-cache.svg" alt="代理与缓存：别让硬盘先满的结构示意图。">
  <figcaption>看“代理和缓存放第二块 SSD”和“系统盘留 20% 空间，剪辑盘不要红”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-proxy-cache-deep-check">
  <img src="/images/diagrams/zh/post-proxy-cache-check-zh.svg" width="1280" height="720" alt="代理与缓存：别让硬盘先满 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>代理和缓存要放在独立盘，别让剪辑盘先满；满了就会掉帧。</strong></p>

## 代理和缓存不是一回事

<p>代理放“Proxy”文件夹，缓存放软件默认缓存目录；清理时只清缓存，不动代理。</p>

## 适用范围与边界

<p>不要用清理软件一键删“媒体缓存”。它可能把代理和原素材一起扫掉；先确认路径，再删。</p>
<ul><li>别删原始素材换空间；缓存可以重建，素材不能</li></ul>

## 操作步骤

<ol><li>代理和缓存放第二块 SSD。</li><li>系统盘留 20% 空间，剪辑盘不要红。</li><li>盘满先清缓存，不要删原始素材。</li></ol>

## 常见错误

<p>「代理和缓存在第二块盘，剪辑盘仍有可用空间」若只当成可做可不做的步骤，问题常会留到交付才暴露。发现检查失败就停下返工，不要继续往后做。</p>

## 完整例子

<p>教学假设：4K 多机位剪辑。把代理和缓存放第二块 SSD，系统盘留 20% 空间；剪辑盘变红时先清缓存和旧代理，不删原始素材；清理后确认时间线还能正常回放，再继续剪。</p>

## 可复用产出

<a href="../../assets/templates/proxy-cache-record.zh.md" download>下载代理与缓存：别让硬盘先满工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 代理和缓存在第二块盘，剪辑盘仍有可用空间。 | 通过/不通过，记日期 |
| 检查 2 | 系统盘保留至少 20%，没有红色警告。 | 通过/不通过，记日期 |
| 检查 3 | 清缓存后项目能重建，原始素材一条没少。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「代理和缓存不是一回事」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
