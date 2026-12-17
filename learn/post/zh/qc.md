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
---
<!-- DEEP_DIVE_START -->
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
  <figcaption>开工前对照这三步现场核对：按清单过；用校准监视器和耳机看听。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：按交付规格过一遍：分辨率

结论：技术检查按清单看：黑帧、静帧、断音、字幕越界、声道错位。

<p><strong>QC 清单</strong></p>
<p>按交付规格过一遍：分辨率、帧率、时长、声道、响度、字幕、安全框、文件命名。不要只看画面；声音和字幕是最容易漏的两项。</p><ol><li>黑帧/静帧：从片头到片尾 1x 速度过一遍，记录时间码。</li><li>断音/爆音：用耳机听，不是看波形；检查左右声道和相位。</li><li>字幕：检查出画、错字、换行、时间轴、强制字幕。</li></ol>

<p><strong>过片顺序</strong></p>
<ol><li>先 conform，确认时间线和母版一致；不要拿平台压缩版做 QC。</li><li>再全片 1x 播放，遇到问题立刻标时间码和帧号。</li><li>最后用示波器/校准监视器/耳机复查；笔记本喇叭只做参考。</li></ol><p>QC 不是抽查，是整片过；一次只看 10 分钟，休息后再看，避免注意力疲劳。</p>

<p><strong>最容易漏的</strong></p>
<ol><li>笔记本喇叭听不出低频和断音；必须用耳机或监听。</li><li>只看平台预览，不看母版；平台会重编码，问题被掩盖。</li><li>字幕只检查第一屏；后面越界、错字、时间轴漂移没看到。</li><li>声道左右反了，耳机听不出来；要看相位表或单声道检查。</li></ol>

<p><strong>QC 记录</strong></p>
<ul><li>每个问题有时间码、帧号、类型、修复状态；修完再回看同一位置。</li><li>黑帧、静帧、断音、字幕、声道、响度六项都有 pass/fail。</li><li>用校准监视器和耳机复查，不用笔记本喇叭做最终判断。</li><li>记录母版文件名、交付版本、QC 人和日期；平台版不代替母版。</li></ul>

<p><strong>交付记录</strong></p>
<p>交付前记：母版文件名、时长、分辨率、帧率、响度、字幕版本、QC 人和日期。平台上传版另存，不覆盖母版；发现问题回到母版修。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：按清单过：黑帧、静帧、断音、字幕出画、声道左右；用校准监视器看，不用笔记本喇叭判断 | 本页只解决「技术检查：黑帧、静帧、断音」这一个问题；不替代 环境音：别让画面住在真空里、遮罩：一笔一笔跟、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 |
| 现场条件 | 现场做法：按清单过：黑帧、静帧、断音、字幕出画、声道左右 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「技术检查：黑帧、静帧、断音」这一个问题；不替代 环境音：别让画面住在真空里、遮罩：一笔一笔跟、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

<p>按清单过：黑帧、静帧、断音、字幕出画、声道左右；用校准监视器看，不用笔记本喇叭判断。</p>

<p>把这件事拆成现场能检查的动作。</p><ol><li>按清单过：黑帧、静帧、断音、字幕出画、声道左右。</li><li>用校准监视器和耳机看听，不用笔记本喇叭判断。</li><li>发现问题标时间码，回到母版修，不在平台版上补。</li></ol>

## 完整例子

条件：技术检查按清单看：黑帧、静帧、断音、字幕越界、声道错位。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 按清单过：黑帧、静帧、断音、字幕出画、声道左右 | 黑帧、静帧和断音都按时间码标出并修掉。 |
| 2 | 用校准监视器和耳机看听，不用笔记本喇叭判断 | 字幕没有出画，声道左右正确。 |
| 3 | 发现问题标时间码，回到母版修，不在平台版上补 | 用校准监视器和耳机复查，笔记本喇叭不作为依据。 |

复算：黑帧、静帧、断音、字幕、声道、响度 6 项都按时间码标出；1x 全片过一遍，每 10 分钟停一次记录；同一时间码在母版上复查 1 次，平台版不再补修。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决「技术检查：黑帧、静帧、断音」这一个问题 | 按清单过：黑帧、静帧、断音、字幕出画、声道左右。 | 用校准监视器和耳机看听，不用笔记本喇叭判断。 | 黑帧、静帧和断音都按时间码标出并修掉。 |
| 本页只解决「技术检查：黑帧、静帧、断音」这一个问题 | 发现问题标时间码，回到母版修，不在平台版上补。 | 只做到“黑帧、静帧和断音都按时间码标出并修掉”的形式 | 字幕没有出画，声道左右正确。 |
| 技术检查按清单看：黑帧、静帧、断音、字幕越界、声道错位。 | 按交付规格过一遍：分辨率 | 第 3 条验收“用校准监视器和耳机复查 | 用校准监视器和耳机复查，笔记本喇叭不作为依据。 |

## 失败与修复

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“黑帧、静帧和断音都按时间码标出并修掉”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“字幕没有出画，声道左右正确”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“用校准监视器和耳机复查，笔记本喇叭不作为依据”没人复核，交片时才发现。</li></ul>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“本页只解决「技术检查：黑帧、静帧、断音」这一个问题”，优先动作是“按清单过：黑帧、静帧、断音、字幕出画、声道左右。”，验证时看“黑帧、静帧和断音都按时间码标出并修掉。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“按清单过：黑帧、静帧、断音、字幕出画、声道左右。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 黑帧、静帧和断音都按时间码标出并修掉。</li><li><strong>2.</strong> 字幕没有出画，声道左右正确。</li><li><strong>3.</strong> 用校准监视器和耳机复查，笔记本喇叭不作为依据。</li></ul>

<ul><li>黑帧、静帧和断音都按时间码标出并修掉。</li><li>字幕没有出画，声道左右正确。</li><li>用校准监视器和耳机复查，笔记本喇叭不作为依据。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“按清单过：黑帧、静帧、断音、字幕出画、声道左右”；记下一个时间码和一处差异，再决定是否保留。</p>

## 可复用产出

<a href="../../assets/templates/qc-record.zh.md" download>下载qc工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。



<figure class="article-photo" data-media-id="photo-post-bikram-sikhar-roy-during-obhyesh-dubbing" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-bikram-sikhar-roy-during-obhyesh-dubbing-400.webp 640w, /assets/media/derived/photo-post-bikram-sikhar-roy-during-obhyesh-dubbing-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-bikram-sikhar-roy-during-obhyesh-dubbing-800.webp" alt="技术检查：黑帧、静帧、断音 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：技术检查：黑帧、静帧、断音。 <span class="media-credit">摄影：The contributer77 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-splice-vision-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-vision-4-400.webp 640w, /assets/media/derived/photo-post-splice-vision-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-vision-4-800.webp" alt="技术检查：黑帧、静帧、断音 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：技术检查：黑帧、静帧、断音。 <span class="media-credit">摄影：Sintegrity · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [AI 内容标识：技术标识、平台披露与地区法律](https://context.tvcn.org/article/ai-label-law/)，下游读 [教程拉片：5 分钟怎么让人学会](https://formats.tvcn.org/article/tutorial-breakdown/)，横向读 [归档：三年后还能打开](https://post.tvcn.org/article/archive/)。

## 参考与延伸阅读

- [S28] [Netflix：合作伙伴帮助](https://partnerhelp.netflixstudios.com/) — 2026-11-26 访问。用于核对「交付记录」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI：数字电影系统规范](https://www.dcimovies.com/dci-specification/) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（DCI 数字电影规范，不是流媒体上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)
<!-- SOURCES_END -->

