---
id: shoot.live.live-encoding
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.live.live-encoding
translation_status: source
title: 直播编码：码率、推流、备份
summary: 直播编码先算上行带宽，再定码率；永远留一条本地录制备份。
slug: live-encoding
aliases:
- live-encoding
canonical_site: shoot
canonical_path: /article/live-encoding/
status: published
diagram: /images/diagrams/zh/live-encoding.svg
diagram_alt: 直播编码：码率、推流、备份的结构示意图。
diagram_caption: 看“测上传速度，目标码率的 1.5 倍才留得出余量”和“设主推流、热点备份，同时本地录一份高码率”两处，判断高光、肤色和声音有没有被同时保住。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 拍摄组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [shoot.exposure.log-footage, shoot.lighting.mixed-light, post.color.color]
source_kind: sourced
sources:
- S67
- S28
- S23
- S28
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>码率按上传带宽的 70% 设，留余量；关键帧间隔 2 秒，音频 128–192 kbps。分辨率高但码率不够，运动画面会糊成块；宁可 720p 稳，不要 4K 卡。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="live-encoding-core">
  <img src="/images/diagrams/zh/live-encoding.svg" alt="直播编码：码率、推流、备份的结构示意图。">
  <figcaption>看“测上传速度，目标码率的 1.5 倍才留得出余量”和“设主推流、热点备份，同时本地录一份高码率”两处，判断高光、肤色和声音有没有被同时保住。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-live-encoding-deep-check">
  <img src="/images/diagrams/zh/shoot-live-encoding-check-zh.svg" width="1280" height="720" alt="直播编码：码率、推流、备份 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>直播编码先算上行带宽，再定码率；永远留一条本地录制备份。</strong></p>

## 直播先保“不断”，再保“好看”

<p>开播前测 10 分钟：丢帧、延迟、声音同步、备用网络。不要用主网络开播才发现上传不够。</p>

## 适用范围与边界

<p>直播不是录播。不能靠后期补，所有信息要一次说清；字幕和图表要提前准备，不要现场找。</p>
<ul><li>别只推一路、别把直播当一次性；断流比画质差更致命</li></ul>

## 操作步骤

<ol><li>测上传速度，目标码率的 1.5 倍才安全。</li><li>设主推流、热点备份，同时本地录一份高码率。</li><li>彩排一次断网切换，记录断流时间和恢复步骤。</li></ol>

## 常见错误

<p>若「上行带宽至少是目标码率的 1.5 倍，余量有记录」没过关，别急着交付。先修正问题，再重做这一步；失败留到后期只会更贵。</p>

## 完整例子

<p>教学假设：30 分钟直播。测上行速度，码率按带宽 70% 设，确保带宽是码率 1.5 倍；同时主推流、热点备份、本地录高码率；彩排一次断网切换，记录恢复秒数并做到 10 秒内恢复。</p>

## 可复用产出

<a href="../../assets/templates/live-encoding-record.zh.md" download>下载直播编码：码率、推流、备份工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 上行带宽至少是目标码率的 1.5 倍，余量有记录。 | 通过/不通过，记日期 |
| 检查 2 | 主推流断掉时，热点备份和本地录制都还能工作。 | 通过/不通过，记日期 |
| 检查 3 | 彩排记录里能查到断流时间、原因和恢复用了多久。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「直播先保“不断”，再保“好看”」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)

<!-- SOURCES_END -->
