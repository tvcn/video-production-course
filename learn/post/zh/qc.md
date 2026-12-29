---
id: post.delivery.qc
site: post
type: article
lang: zh
route_role: core
translation_key: post.delivery.qc
translation_status: source
title: 技术检查：黑帧、静帧、断音
summary: 技术检查按清单看：黑帧、静帧、断音、字幕越界、声道错位。
slug: qc
aliases:
- qc
canonical_site: post
canonical_path: /article/qc/
status: published
diagram: /images/diagrams/zh/qc.svg
diagram_alt: 技术检查：黑帧、静帧、断音的结构示意图。
diagram_caption: 看“按清单过：黑帧、静帧、断音、字幕出画、声道左右”和“用校准监视器和耳机看听，不用笔记本喇叭判断”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.sound.room-tone, post.vfx.rotoscoping, shoot.camera.composition]
source_kind: sourced
sources:
- S28
- S29
- S13
- S29
content_type: practical-guide
formats: []
stages: []
---
<p>别用笔记本喇叭判断声音；低频和断音你都听不到。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="qc-core">
  <img src="/images/diagrams/zh/qc.svg" alt="技术检查：黑帧、静帧、断音的结构示意图。">
  <figcaption>看“按清单过：黑帧、静帧、断音、字幕出画、声道左右”和“用校准监视器和耳机看听，不用笔记本喇叭判断”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-qc-deep-check">
  <img src="/images/diagrams/zh/post-qc-check-zh.svg" width="1280" height="720" alt="技术检查：黑帧、静帧、断音 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>技术检查按清单看：黑帧、静帧、断音、字幕越界、声道错位。</strong></p>

## QC 清单

<p>按交付规格过一遍：分辨率、帧率、时长、声道、响度、字幕、安全框、文件命名。不要只看画面；声音和字幕是最容易漏的两项。</p><ol><li>黑帧/静帧：从片头到片尾 1x 速度过一遍，记录时间码。</li><li>断音/爆音：用耳机听，不是看波形；检查左右声道和相位。</li><li>字幕：检查出画、错字、换行、时间轴、强制字幕。</li></ol>

## 过片顺序

<ol><li>先 conform，确认时间线和母版一致；不要拿平台压缩版做 QC。</li><li>再全片 1x 播放，遇到问题立刻标时间码和帧号。</li><li>最后用示波器/校准监视器/耳机复查；笔记本喇叭只做参考。</li></ol><p>QC 不是抽查，是整片过；一次只看 10 分钟，休息后再看，避免注意力疲劳。</p>

## 最容易漏的

<ol><li>笔记本喇叭听不出低频和断音；必须用耳机或监听。</li><li>只看平台预览，不看母版；平台会重编码，问题被掩盖。</li><li>字幕只检查第一屏；后面越界、错字、时间轴漂移没看到。</li><li>声道左右反了，耳机听不出来；要看相位表或单声道检查。</li></ol>

## QC 记录

<ul><li>每个问题有时间码、帧号、类型、修复状态；修完再回看同一位置。</li><li>黑帧、静帧、断音、字幕、声道、响度六项都有 pass/fail。</li><li>用校准监视器和耳机复查，不用笔记本喇叭做最终判断。</li><li>记录母版文件名、交付版本、QC 人和日期；平台版不代替母版。</li></ul>

## 交付记录

<p>交付前记：母版文件名、时长、分辨率、帧率、响度、字幕版本、QC 人和日期。平台上传版另存，不覆盖母版；发现问题回到母版修。</p>

## 适用范围与边界

<p>本页的适用范围是「技术检查：黑帧、静帧、断音」。像环境音：别让画面住在真空里、遮罩：一笔一笔跟、构图：先让观众知道看哪里这类问题各有专门页面，请先查那一页；本页不替它们下结论，也不在这里展开参数。</p>

## 操作步骤

<ol><li>按清单过：黑帧、静帧、断音、字幕出画、声道左右。</li><li>用校准监视器和耳机看听，不用笔记本喇叭判断。</li><li>发现问题标时间码，回到母版修，不在平台版上补。</li></ol>

## 完整例子

<p>教学假设：3 分钟成片交付前。先 conform 确认时间线与母版一致；按清单查黑帧、静帧、断音、字幕出画、声道左右；用校准监视器和耳机看听；发现问题记时间码回母版修，不在平台压缩版上补。</p>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 黑帧、静帧和断音都按时间码标出并修掉。 | 通过/不通过，记日期 |
| 检查 2 | 字幕没有出画，声道左右正确。 | 通过/不通过，记日期 |
| 检查 3 | 用校准监视器和耳机复查，笔记本喇叭不作为依据。 | 通过/不通过，记日期 |

## 可复用产出

<a href="../../assets/templates/qc-record.zh.md" download>下载qc工作记录模板（Markdown）</a>

<figure class="article-photo" data-media-id="photo-post-bikram-sikhar-roy-during-obhyesh-dubbing" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-bikram-sikhar-roy-during-obhyesh-dubbing-400.webp 640w, /assets/media/derived/photo-post-bikram-sikhar-roy-during-obhyesh-dubbing-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-bikram-sikhar-roy-during-obhyesh-dubbing-800.webp" alt="技术检查：黑帧、静帧、断音 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：技术检查：黑帧、静帧、断音。 <span class="media-credit">摄影：The contributer77 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-splice-vision-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-vision-4-400.webp 640w, /assets/media/derived/photo-post-splice-vision-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-vision-4-800.webp" alt="技术检查：黑帧、静帧、断音 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：技术检查：黑帧、静帧、断音。 <span class="media-credit">摄影：Sintegrity · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S28] [No Film School：如何起步一家视频制作公司](https://nofilmschool.com/how-start-video-production-company) — 2026-11-26 访问。用于核对「交付记录」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI：数字电影系统规范](https://www.dcimovies.com/dci-specification/) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（DCI 数字电影规范，不是流媒体上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)

<!-- SOURCES_END -->
