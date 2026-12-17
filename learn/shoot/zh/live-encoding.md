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
---
<!-- DEEP_DIVE_START -->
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
  <figcaption>开工前对照这三步现场核对：测上传速度；设主推流、热点备份。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：开播前测 10 分钟：丢帧、延迟、声音同步、备用网络

结论：直播编码先算上行带宽，再定码率；永远留一条本地录制备份。

<p><strong>直播先保“不断”，再保“好看”</strong></p>
<p>开播前测 10 分钟：丢帧、延迟、声音同步、备用网络。不要用主网络开播才发现上传不够。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先测上传速度：要达到目标码率的 1.5 倍才留得出余量。设主推流和热点备份，同时本地录一份高码率 | 直播不是录播。不能靠后期补，所有信息要一次说清；字幕和图表要提前准备，不要现场找 |
| 现场条件 | 现场做法：测上传速度，目标码率的 1.5 倍才安全 | 别只推一路、别把直播当一次性；断流比画质差更致命 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>直播不是录播。不能靠后期补，所有信息要一次说清；字幕和图表要提前准备，不要现场找。</p>

## 怎么做

<p>先测上传速度：要达到目标码率的 1.5 倍才留得出余量。设主推流和热点备份，同时本地录一份高码率。</p>

<ol><li>测上传速度，目标码率的 1.5 倍才安全。</li><li>设主推流、热点备份，同时本地录一份高码率。</li><li>彩排一次断网切换，记录断流时间和恢复步骤。</li></ol>

## 完整例子

条件：直播编码先算上行带宽

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 测上传速度，目标码率的 1.5 倍才安全 | 上行带宽至少是目标码率的 1.5 倍，余量有记录。 |
| 2 | 设主推流、热点备份，同时本地录一份高码率 | 主推流断掉时，热点备份和本地录制都还能工作。 |
| 3 | 彩排一次断网切换，记录断流时间和恢复步骤 | 彩排记录里能查到断流时间、原因和恢复用了多久。 |

复算：上行带宽先留 1.5 倍余量，主推流外留 1 路热点备份和 1 份本地录制，每 10 分钟看一次码率，彩排 1 次断网切换。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 直播不是录播。不能靠后期补，所有信息要一次说清 | 测上传速度，目标码率的 1.5 倍才安全。 | 设主推流、热点备份，同时本地录一份高码率。 | 上行带宽至少是目标码率的 1.5 倍，余量有记录。 |
| 别只推一路、别把直播当一次性；断流比画质差更致命。 | 彩排一次断网切换，记录断流时间和恢复步骤。 | 只做到“上行带宽至少是目标码率的 1.5 倍 | 主推流断掉时，热点备份和本地录制都还能工作。 |
| 直播编码先算上行带宽 | 开播前测 10 分钟：丢帧、延迟、声音同步、备用网络 | 别只推一路、别把直播当一次性；断流比画质差更致命。 | 彩排记录里能查到断流时间、原因和恢复用了多久。 |

## 失败与修复

<p>别只推一路、别把直播当一次性；断流比画质差更致命。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“上行带宽至少是目标码率的 1.5 倍，余量有记录”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“主推流断掉时，热点备份和本地录制都还能工作”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别只推一路、别把直播当一次性；断流比画质差更致命。</li></ul>

## 可复用产出

<a href="../../assets/templates/live-encoding-record.zh.md" download>下载直播编码：码率、推流、备份工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“直播不是录播。不能靠后期补，所有信息要一次说清”，优先动作是“测上传速度，目标码率的 1.5 倍才安全。”，验证时看“上行带宽至少是目标码率的 1.5 倍，余量有记录。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“测上传速度，目标码率的 1.5 倍才安全。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 上行带宽至少是目标码率的 1.5 倍，余量有记录。</li><li><strong>2.</strong> 主推流断掉时，热点备份和本地录制都还能工作。</li><li><strong>3.</strong> 彩排记录里能查到断流时间、原因和恢复用了多久。</li></ul>

<ul><li>上行带宽至少是目标码率的 1.5 倍，余量有记录。</li><li>主推流断掉时，热点备份和本地录制都还能工作。</li><li>彩排记录里能查到断流时间、原因和恢复用了多久。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用同一扇窗拍三条 10 秒，只改“测上传速度，目标码率的 1.5 倍才安全”；比较高光、肤色和背景，选一条能直接剪的。</p>





<figure class="article-photo" data-media-id="photo-shoot-tv-crane" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-tv-crane-400.webp 640w, /assets/media/derived/photo-shoot-tv-crane-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-tv-crane-800.webp" alt="直播编码：码率、推流、备份 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：直播编码：码率、推流、备份。 <span class="media-credit">摄影：Runner1616 · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-dolly-1954-path" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-dolly-1954-path-400.webp 640w, /assets/media/derived/photo-shoot-dolly-1954-path-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-dolly-1954-path-800.webp" alt="直播编码：码率、推流、备份 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="864" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：直播编码：码率、推流、备份。 <span class="media-credit">摄影：Hurricane Noah · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [录像带：电视可以重播](https://context.tvcn.org/article/video-tape/)，下游读 [备份恢复：演一次恢复](https://post.tvcn.org/article/backup-recovery/)，横向读 [多机位与直播：先把时间码、返送和录制锁死](https://shoot.tvcn.org/article/multicam-live/)。

## 参考与延伸阅读

- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「直播先保“不断”，再保“好看”」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
- [S28] [Netflix：合作伙伴帮助](https://partnerhelp.netflixstudios.com/) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
<!-- SOURCES_END -->

