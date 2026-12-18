---
id: main.deep-delivery-risk
site: main
type: article
lang: zh
route_role: core
translation_key: main.deep-delivery-risk
translation_status: source
title: '交付风险：从母版到客户回执'
summary: '交付不是按导出键，是把唯一母版、平台规格、派生版本和客户回执串成一条可追踪的链。'
slug: deep-delivery-risk
aliases:
- deep-delivery-risk
canonical_site: main
canonical_path: /article/deep-delivery-risk/
status: published
diagram: /images/diagrams/zh/deep-delivery-risk.svg
diagram_alt: '看母版、规格、派生和回执是否分开；任何一段靠聊天记录补，交付就没有真正完成。'
diagram_caption: '看母版、规格、派生和回执是否分开；任何一段靠聊天记录补，交付就没有真正完成。'
difficulty: intermediate
stage: deep-guide
format: handbook
depth: deep
deep_minutes: 8
authors:
- TVCN 编辑部
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [main.method.method-client-revision, main.method.method-deadline, post.deep.deep-master-delivery]
verified: 2026-11-26
source_kind: sourced
sources:
- S28
- S29
content_type: practical-guide
---
<p>片子做完，团队最容易松一口气；风险恰好从这一刻开始。母版在谁手上、平台要哪一版、客户说的“收到”算不算确认，三件事只要有一件含糊，返工就会在最后一小时发生。</p>
<!-- DIAGRAM_START -->
<h2 id="diagram">图解</h2>
<figure class="diagram" data-media-id="deep-delivery-risk-core">
  <img src="/images/diagrams/zh/deep-delivery-risk.svg" alt="看母版、规格、派生和回执是否分开；任何一段靠聊天记录补，交付就没有真正完成。">
  <figcaption>看母版、规格、派生和回执是否分开；任何一段靠聊天记录补，交付就没有真正完成。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="path-post-core">
  <img src="/images/diagrams/zh/path-post.svg" width="1280" height="720" alt="交付风险：从母版到客户回执与剪辑、调色与声音的对照示意图。">
  <figcaption>对照<a href="https://tvcn.org/article/path-post/">剪辑、调色与声音</a>：看“整理、组装、粗剪、声音、调色、QC 和交付七道门按顺序推进”，再回本页核“交付不是按导出键，是把唯一母版、平台规格、派生版本和客户回执串成一条可追踪的链”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：这套流程适用于有平台、有客户、有多版本交付的项目

结论：交付不是按导出键，是把唯一母版、平台规格、派生版本和客户回执串成一条可追踪的链。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：一条 8 分钟短片要交 4 个版本：横版母版、竖版 60 秒、平台 4K、客户内部 1080p | 这套流程适用于有平台、有客户、有多版本交付的项目；不替代合同里的验收条款，也不替代平台审核。客户坚持“先发再看”，可以发低分辨率审片版，但要明确它不是交付版，且带时间码和水印 |
| 现场条件 | 现场做法：锁母版：给唯一通过 QC 的版本打 tag，写清日期、分辨率、色域、响度和文件名 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>这套流程适用于有平台、有客户、有多版本交付的项目；不替代合同里的验收条款，也不替代平台审核。客户坚持“先发再看”，可以发低分辨率审片版，但要明确它不是交付版，且带时间码和水印。</p>

## 怎么做

<p>一条 8 分钟短片要交 4 个版本：横版母版、竖版 60 秒、平台 4K、客户内部 1080p。剪辑把文件命名为 `final_v3_ok.mp4`，用微信发给客户；客户回“收到”。两周后平台说竖版安全区不对，客户说自己只确认了内容，没有确认尺寸。团队重新导出，发现母版已经被调色师改过。</p>

<ol><li>锁母版：给唯一通过 QC 的版本打 tag，写清日期、分辨率、色域、响度和文件名；其他版本标“派生”。</li><li>做一张规格表：平台、客户、内部各一行，列分辨率、帧率、码率、色域、安全区、响度、字幕格式。</li><li>从母版派生，不从旧工程导出；每个派生文件带版本、语言、平台、日期，例如 `film_v1_zh_4k_20261126.mp4`。</li><li>交付包附清单：文件、对应规格、校验值、观看链接和有效期；清单本身也要版本号。</li><li>回执写范围：请客户逐项回复“内容/尺寸/字幕/音乐/署名”确认或修改，不用一个“OK”代替。</li></ol>

## 完整例子

条件：TVCN 编写的演练，不是客户案例或实测。1 个唯一母版（tag + 日期 + 分辨率 + 色域 + 响度）、3 行规格表（平台/客户/内部）、3 个派生版本、1 份交付清单与版本号。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 给通过 QC 的 1 个版本打 tag，写清日期、分辨率、色域、响度与文件名 | 时间线上只剩 1 个母版 tag，0 个 `final_v4` 悬空 |
| 2 | 做 3 行规格表：平台、客户、内部各 1 行，列 7 项参数 | 3 行规格齐全，分辨率、码率、安全区、响度 4 项不再是聊天记录 |
| 3 | 从母版派生 3 个版本，每个带版本、语言、平台、日期 4 项 | 3 个派生文件各能追溯到同 1 个母版 tag |
| 4 | 交付包附 1 份清单：文件、规格、校验值、观看链接、有效期，清单本身带版本号 | 客户按 1 份清单核对 3 个派生文件，0 处靠口述 |
| 5 | 收 1 份带范围的回执：版本数、平台数、有效期 3 项逐条确认 | 回执写明 3 个版本与 3 个平台，0 个只写「收到/OK」 |

失败对照：第 3 步若从旧工程 `final_v4` 导出 3 个版本，它们与母版 tag 0 处可追溯；退回第 1 步只留 1 个母版，重新派生 3 个文件并重做 1 份清单。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、3、3、1、1、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 这套流程适用于有平台、有客户、有多版本交付的项目 | 锁母版：给唯一通过 QC 的版本打 tag | 做一张规格表：平台、客户、内部各一行 | 母版不唯一： 时间线上还有 `final_v4` |
| 这套流程适用于有平台、有客户、有多版本交付的项目 | 从母版派生，不从旧工程导出 | 只发链接： 链接指向一个还会被覆盖的文件夹 | 规格只写在聊天里： 分辨率、码率、安全区、响度没有一张表 |
| 交付不是按导出键 | 这套流程适用于有平台、有客户、有多版本交付的项目 | 平台退回后直接重传： 没有先改规格表 | 回执没有范围： 客户说“收到/OK” |

## 失败与修复

<ul><li><strong>只发链接：</strong>链接指向一个还会被覆盖的文件夹，客户昨天看的和今天下载的不是同一条。</li><li><strong>用聊天当确认：</strong>“收到”被当成“通过”，出问题时没有一条可引用的确认。</li><li><strong>平台退回后直接重传：</strong>没有先改规格表，同一个错误会在下一个平台再犯一次。</li></ul>

## 验收

<ul><li><strong>母版不唯一：</strong>时间线上还有 `final_v4`、`final_v4_真的`，没人知道哪个是交付源。</li><li><strong>规格只写在聊天里：</strong>分辨率、码率、安全区、响度没有一张表，平台一退回就只能猜。</li><li><strong>回执没有范围：</strong>客户说“收到/OK”，但没有说确认了内容、尺寸、字幕和音乐中的哪几项。</li></ul>

<ul><li>只有一个母版 tag，其他文件都能追溯到它。</li><li>规格表覆盖每个交付对象，且和实际文件对得上。</li><li>客户回执逐项写了确认范围，不是一句“收到”。</li><li>交付包有清单、校验值和有效期。</li></ul>

## 可复用产出

<a href="../../assets/templates/deep-delivery-risk-record.zh.md" download>下载deep delivery risk工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。

<!-- DEEP_DIVE_START -->
## 深读
<p><strong>约 8 分钟。</strong> 下面把同一套判断放进两个不同条件，再看一个反例和一个可复用模型；不是重复前文，而是决定什么时候该换做法。</p>
### 条件 A：平台直投
<p>平台直投时，规格表就是硬门。先把平台的最新规格抄进自己的表，不凭上次经验；每个字段都要有来源和日期。导出后用工具核对，不靠肉眼：分辨率、帧率、码率、色域、响度、字幕、文件名。核对结果写进交付包，平台退回时能直接定位哪一项。</p><p>平台审核时间不可控，交付日要预留一个“退回窗口”。不是预留一天，而是预留一次修改和一次重传的时间；如果平台没有退回，这个窗口用来做内部归档。</p>
### 条件 B：客户自投
<p>客户自投时，团队交付的不是文件，是“客户能自己交出去”的能力。除了文件，还要给一页操作说明：上传到哪个后台、选哪个分类、封面尺寸、标题字数、是否需要字幕文件。最好让客户方的执行人当场做一次，团队在旁边看，确认他知道每一步。</p><p>客户自投最常见的失败不是文件错，是上传错版本。文件名要带平台和版本，邮件主题也写同一串；客户转发给平台时，转发记录本身就是回执的一部分。</p>
### 反例：客户说“收到”之后
<p>一个团队交片后收到客户两个字“收到”，就把项目关了。三个月后客户要改一个署名，团队打开旧链接，发现文件已经被新项目覆盖。没有母版 tag、没有校验值、没有回执范围，最后只能从平台下载一个有平台压缩的版本反推。</p><p>问题不在客户，而在团队把“收到”当成了“验收”。修法是把回执做成一张五项表：内容、尺寸、字幕、音乐、署名；每项都要客户回复“确认”或“修改”。五项都确认，交付才算完成；只确认内容，就只完成了内容。</p>
### 可复用模型
<p><strong>母版 → 规格表 → 派生 → 清单 → 回执。</strong> 母版只一个；规格表按对象分行；派生从母版出发；清单让文件可验证；回执让确认有范围。五段任何一段缺失，交付都只是“发出”，不是“完成”。</p><p>项目结束后把清单、回执和母版 tag 放进归档包；下一次交付先打开归档包，不先打开聊天记录。归档包里最值钱的不是视频，是那张能复用的规格表和回执模板。</p>
<!-- DEEP_DIVE_END -->
<figure class="article-photo" data-media-id="photo-main-pixelmusica-video-production-team" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-pixelmusica-video-production-team-400.webp 640w, /assets/media/derived/photo-main-pixelmusica-video-production-team-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-pixelmusica-video-production-team-800.webp" alt="交付风险：从母版到客户回执 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：交付风险：从母版到客户回执。 <span class="media-credit">摄影：Le Martel · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [素材安全：客户隐私与泄露](https://context.tvcn.org/article/data-security/)，下游读 [母版交付：Master、QC、平台](https://post.tvcn.org/article/deep-master-delivery/)，横向读 [预算控制：报价、预留与超支](https://tvcn.org/article/deep-budget-control/)。

## 参考与延伸阅读

- [S28] [Netflix 制作与交付帮助：Netflix 制作与交付帮助](https://partnerhelp.netflixstudios.com/) — 2026-11-26 访问。用于核对“判断”一节的术语、方法或规则；不核对本页由经验得出的数字、型号与现场结论，也不替代测试或合同。 · 无公开快照（2026-12-16 查询）
- [S29] [YouTube 上传规格：YouTube 上传规格](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对“边界”一节的术语、方法或规则；不核对本页由经验得出的数字、型号与现场结论，也不替代测试或合同。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->

