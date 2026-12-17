---
id: post.delivery.archive
site: post
type: article
lang: zh
route_role: core
translation_key: post.delivery.archive
translation_status: source
title: 归档：三年后还能打开
summary: 归档不是把文件拖进硬盘，是保证三年后还能找到、还能打开、还能改。
slug: archive
aliases:
- archive
canonical_site: post
canonical_path: /article/archive/
status: published
diagram: /images/diagrams/zh/archive.svg
diagram_alt: 归档：三年后还能打开的结构示意图。
diagram_caption: 看“归档三件：素材、项目文件、说明”和“说明写软件版本、插件、LUT 和恢复步骤”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.assets.archive-reuse, post.accessibility.audio-description, shoot.camera.composition]
source_kind: sourced
sources:
- S28
- S29
- S13
- S61
---
<!-- DEEP_DIVE_START -->
<p>归档包要包含：最终工程、原素材或代理、字体、LUT、音乐授权、字幕、交付文件和一页说明。缺字体和 LUT，下次打开就是满屏报错。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="archive-core">
  <img src="/images/diagrams/zh/archive.svg" alt="归档：三年后还能打开的结构示意图。">
  <figcaption>看“归档三件：素材、项目文件、说明”和“说明写软件版本、插件、LUT 和恢复步骤”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-archive-deep-check">
  <img src="/images/diagrams/zh/post-archive-check-zh.svg" width="1280" height="720" alt="归档：三年后还能打开 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：归档三件；说明写软件版本、插件、LUT 和。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：用校验和生成清单，存两份，一份离线

结论：归档不是把文件拖进硬盘，是保证三年后还能找到、还能打开、还能改。

<p><strong>归档不是“打包”，是“下次能打开”</strong></p>
<p>用校验和生成清单，存两份，一份离线；每年抽一个包恢复测试。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：归档三件：素材、项目文件、说明；说明写软件版本、插件、LUT、恢复步骤，抽一个文件试恢复 | 归档不是把所有版本都塞进去。只留最终工程和必要素材；旧版本另存，否则包大到没人敢开 |
| 现场条件 | 现场做法：归档三件：素材、项目文件、说明 | 别只存素材不存项目；三年后你只有一堆打不开的卡 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>归档不是把所有版本都塞进去。只留最终工程和必要素材；旧版本另存，否则包大到没人敢开。</p>

## 怎么做

<p>归档三件：素材、项目文件、说明；说明写软件版本、插件、LUT、恢复步骤，抽一个文件试恢复。</p>

<ol><li>归档三件：素材、项目文件、说明。</li><li>说明写软件版本、插件、LUT 和恢复步骤。</li><li>随机抽一个文件恢复到另一台机器，打开确认。</li></ol>

## 完整例子

条件：归档不是把文件拖进硬盘

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 归档三件：素材、项目文件、说明 | 素材、项目文件和说明三样都在，路径能对应。 |
| 2 | 说明写软件版本、插件、LUT 和恢复步骤 | 说明里写清软件、插件、LUT 和恢复步骤。 |
| 3 | 随机抽一个文件恢复到另一台机器，打开确认 | 随机抽一个文件在另一台机器恢复成功，能打开。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 归档不是把所有版本都塞进去。只留最终工程和必要素材 | 归档三件：素材、项目文件、说明。 | 说明写软件版本、插件、LUT 和恢复步骤。 | 素材、项目文件和说明三样都在，路径能对应。 |
| 别只存素材不存项目；三年后你只有一堆打不开的卡。 | 随机抽一个文件恢复到另一台机器，打开确认。 | 只做到“素材、项目文件和说明三样都在 | 说明里写清软件、插件、LUT 和恢复步骤。 |
| 归档不是把文件拖进硬盘 | 用校验和生成清单，存两份，一份离线 | 别只存素材不存项目；三年后你只有一堆打不开的卡。 | 随机抽一个文件在另一台机器恢复成功，能打开。 |

## 失败与修复

<p>别只存素材不存项目；三年后你只有一堆打不开的卡。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“素材、项目文件和说明三样都在，路径能对应”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“说明里写清软件、插件、LUT 和恢复步骤”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别只存素材不存项目；三年后你只有一堆打不开的卡。</li></ul>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“归档不是把所有版本都塞进去。只留最终工程和必要素材”，优先动作是“归档三件：素材、项目文件、说明。”，验证时看“素材、项目文件和说明三样都在，路径能对应。”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“”作为第一项，配合“归档三件：素材、项目文件、说明。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 素材、项目文件和说明三样都在，路径能对应。</li><li><strong>2.</strong> 说明里写清软件、插件、LUT 和恢复步骤。</li><li><strong>3.</strong> 随机抽一个文件在另一台机器恢复成功，能打开。</li></ul>

<ul><li>素材、项目文件和说明三样都在，路径能对应。</li><li>说明里写清软件、插件、LUT 和恢复步骤。</li><li>随机抽一个文件在另一台机器恢复成功，能打开。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“归档三件：素材、项目文件、说明”；记下一个时间码和一处差异，再决定是否保留。</p>

## 可复用产出

<a href="../../assets/templates/archive-record.zh.md" download>下载archive工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。



<figure class="article-photo" data-media-id="photo-post-recording-sound-am-1965-78-20-3" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-recording-sound-am-1965-78-20-3-400.webp 640w, /assets/media/derived/photo-post-recording-sound-am-1965-78-20-3-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-recording-sound-am-1965-78-20-3-800.webp" alt="归档：三年后还能打开 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：归档：三年后还能打开。 <span class="media-credit">摄影：Metropolitan Phonograph Co. · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-editing-department-of-faculty-of-dramatic-arts-i-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-4-400.webp 640w, /assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-editing-department-of-faculty-of-dramatic-arts-i-4-800.webp" alt="归档：三年后还能打开 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：归档：三年后还能打开。 <span class="media-credit">摄影：Faculty of Dramatic Arts in Belgrade · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [对白潜台词：一个人也能演](https://story.tvcn.org/article/deep-dialogue-subtext/)，下游读 [ProRes 导出：归档与交付](https://tools.tvcn.org/article/export-prores/)，横向读 [母版：交付前定一个唯一版本](https://post.tvcn.org/article/mastering/)。

## 参考与延伸阅读

- [S28] [Netflix：合作伙伴帮助](https://partnerhelp.netflixstudios.com/) — 2026-11-26 访问。用于核对「归档不是“打包”，是“下次能打开”」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · 无公开快照（2026-12-16 查询）
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S13] [DCI：数字电影系统规范](https://www.dcimovies.com/dci-specification/) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（DCI 数字电影规范，不是流媒体上传规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261204100336/https://www.dcimovies.com/dci-specification/)
<!-- SOURCES_END -->

