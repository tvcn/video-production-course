---
id: post.delivery.mastering
site: post
type: article
lang: zh
route_role: core
translation_key: post.delivery.mastering
translation_status: source
title: 母版：交付前定一个唯一版本
summary: 母版是唯一可信的交付源；平台版、竖版、字幕版都从它派生。
slug: mastering
aliases:
- mastering
canonical_site: post
canonical_path: /article/mastering/
status: published
diagram: /images/diagrams/zh/mastering.svg
diagram_alt: 母版：交付前定一个唯一版本的结构示意图。
diagram_caption: 看“母版用最高质量 ProRes 或 DNxHR，命名写 master”和“平台版、竖版、字幕版都从母版转，不反向修改”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.editing.mix-dialogue, post.accessibility.multilingual-subtitles, shoot.camera.composition]
source_kind: sourced
sources:
- S28
- S29
- S13
- S27
content_type: practical-guide
formats: []
stages: ["finish"]
---
<p>母版是唯一高质量文件：最高分辨率、最高码率、无字幕或独立字幕、声音分轨。平台版从母版导出，不要拿平台版再二次压缩。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="mastering-core">
  <img src="/images/diagrams/zh/mastering.svg" alt="母版：交付前定一个唯一版本的结构示意图。">
  <figcaption>看“母版用最高质量 ProRes 或 DNxHR，命名写 master”和“平台版、竖版、字幕版都从母版转，不反向修改”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-mastering-deep-check">
  <img src="/images/diagrams/zh/post-mastering-check-zh.svg" width="1280" height="720" alt="母版：交付前定一个唯一版本 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>母版是唯一可信的交付源；平台版、竖版、字幕版都从它派生。</strong></p>

## 母版只做一次，平台版从母版派生

<p>母版文件名带日期、版本和项目名；存两份，一份离线。以后重发、改字幕、做合集，都从母版开始。</p>

## 适用范围与边界

<p>母版不是“最大文件”。码率超过平台和屏幕需要，只会增加存储；质量目标是“无可见压缩”，不是数字最大。</p>
<ul><li>别用“最新版”当文件名；交付要能追溯</li></ul>

## 操作步骤

<ol><li>母版用最高质量 ProRes 或 DNxHR，命名写 master。</li><li>平台版、竖版、字幕版都从母版转，不反向修改。</li><li>交付前确认母版能打开、能播放、能回套。</li></ol>

## 常见错误

<p>若「母版是最高质量格式，文件名明确写 master」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：3 分钟短片的交付。先导出 ProRes 422 HQ 母版并命名 master_v03；横版、竖版、字幕版都从这条母版转出；交付前在另一台电脑打开母版、播放三段并回套工程，确认没有只存在于剪辑电脑的链接。若回套失败，先修工程再重新导出，不拿平台压缩版冒充母版。</p>

## 可复用产出

<a href="../../assets/templates/mastering-record.zh.md" download>下载母版：交付前定一个唯一版本工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 母版是最高质量格式，文件名明确写 master。 | 通过/不通过，记日期 |
| 检查 2 | 所有平台版都能追溯到同一个母版，没有反向覆盖。 | 通过/不通过，记日期 |
| 检查 3 | 母版在干净机器上能打开、播放和回套项目。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S28] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「母版只做一次，平台版从母版派生」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI：数字电影系统规范](https://www.dcimovies.com/dci-specification/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（DCI 数字电影规范，不是流媒体上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)

<!-- SOURCES_END -->
