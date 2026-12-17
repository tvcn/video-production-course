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
---
<!-- DEEP_DIVE_START -->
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
  <figcaption>开工前对照这三步现场核对：母版用最高质量 ProRes 或；平台版、竖版、字幕版都从母版转。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：母版文件名带日期、版本和项目名

结论：母版是唯一可信的交付源；平台版、竖版、字幕版都从它派生。

<p><strong>母版只做一次，平台版从母版派生</strong></p>
<p>母版文件名带日期、版本和项目名；存两份，一份离线。以后重发、改字幕、做合集，都从母版开始。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：母版用最高质量 ProRes 或 DNxHR，命名写 master | 母版不是“最大文件”。码率超过平台和屏幕需要，只会增加存储；质量目标是“无可见压缩”，不是数字最大 |
| 现场条件 | 现场做法：母版用最高质量 ProRes 或 DNxHR，命名写 master | 别用“最新版”当文件名；交付要能追溯 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>母版不是“最大文件”。码率超过平台和屏幕需要，只会增加存储；质量目标是“无可见压缩”，不是数字最大。</p>

## 怎么做

<p>母版用最高质量 ProRes 或 DNxHR，命名写 master；平台版、竖版、字幕版都从它转。</p>

<ol><li>母版用最高质量 ProRes 或 DNxHR，命名写 master。</li><li>平台版、竖版、字幕版都从母版转，不反向修改。</li><li>交付前确认母版能打开、能播放、能回套。</li></ol>

## 完整例子

条件：母版是唯一可信的交付源；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 母版用最高质量 ProRes 或 DNxHR，命名写 master | 母版是最高质量格式，文件名明确写 master。 |
| 2 | 平台版、竖版、字幕版都从母版转，不反向修改 | 所有平台版都能追溯到同一个母版，没有反向覆盖。 |
| 3 | 交付前确认母版能打开、能播放、能回套 | 母版在干净机器上能打开、播放和回套项目。 |

复算：母版存 2 份，1 份离线；平台版、竖版、字幕版共 3 个版本都从母版派生；在干净机器上按 1 个母版文件名回套 3 个版本，3 次都能定位到同一母版才算可追溯。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 母版不是“最大文件” | 母版用最高质量 ProRes 或 DNxHR | 平台版、竖版、字幕版都从母版转，不反向修改。 | 母版是最高质量格式，文件名明确写 master。 |
| 别用“最新版”当文件名；交付要能追溯。 | 交付前确认母版能打开、能播放、能回套。 | 只做到“母版是最高质量格式 | 所有平台版都能追溯到同一个母版，没有反向覆盖。 |
| 母版是唯一可信的交付源； | 母版文件名带日期、版本和项目名 | 别用“最新版”当文件名；交付要能追溯。 | 母版在干净机器上能打开、播放和回套项目。 |

## 失败与修复

<p>别用“最新版”当文件名；交付要能追溯。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“母版是最高质量格式，文件名明确写 master”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“所有平台版都能追溯到同一个母版，没有反向覆盖”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用“最新版”当文件名；交付要能追溯。</li></ul>

## 可复用产出

<a href="../../assets/templates/mastering-record.zh.md" download>下载母版：交付前定一个唯一版本工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“母版不是“最大文件””，优先动作是“母版用最高质量 ProRes 或 DNxHR”，验证时看“母版是最高质量格式，文件名明确写 master。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“母版用最高质量 ProRes 或 DNxHR，命名写 master。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 母版是最高质量格式，文件名明确写 master。</li><li><strong>2.</strong> 所有平台版都能追溯到同一个母版，没有反向覆盖。</li><li><strong>3.</strong> 母版在干净机器上能打开、播放和回套项目。</li></ul>

<ul><li>母版是最高质量格式，文件名明确写 master。</li><li>所有平台版都能追溯到同一个母版，没有反向覆盖。</li><li>母版在干净机器上能打开、播放和回套项目。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“母版用最高质量 ProRes 或 DNxHR，命名写 master”；记下一个时间码和一处差异，再决定是否保留。</p>



<figure class="article-photo" data-media-id="photo-post-02-sylejmani-jetullah-socexpressionism-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-02-sylejmani-jetullah-socexpressionism-1-400.webp 640w, /assets/media/derived/photo-post-02-sylejmani-jetullah-socexpressionism-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-02-sylejmani-jetullah-socexpressionism-1-800.webp" alt="母版：交付前定一个唯一版本 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：母版：交付前定一个唯一版本。 <span class="media-credit">摄影：JetullahSylejmani · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-brad-mays-editing-stage-fright-1987" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-brad-mays-editing-stage-fright-1987-400.webp 640w, /assets/media/derived/photo-post-brad-mays-editing-stage-fright-1987-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-brad-mays-editing-stage-fright-1987-800.webp" alt="母版：交付前定一个唯一版本 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1050" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：母版：交付前定一个唯一版本。 <span class="media-credit">摄影：Bradmays · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [合同范围：把“再改一版”写进价格之前](https://context.tvcn.org/article/contract-scope/)，下游读 [资产交接：命名、版本、缓存](https://animation.tvcn.org/article/asset-handoff/)，横向读 [归档：三年后还能打开](https://post.tvcn.org/article/archive/)。

## 参考与延伸阅读

- [S28] [Netflix：合作伙伴帮助](https://partnerhelp.netflixstudios.com/) — 2026-11-26 访问。用于核对「母版只做一次，平台版从母版派生」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI：数字电影系统规范](https://www.dcimovies.com/dci-specification/) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（DCI 数字电影规范，不是流媒体上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)
<!-- SOURCES_END -->

