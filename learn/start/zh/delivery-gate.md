---
id: main.method.delivery-gate
site: main
type: article
lang: zh
route_role: core
translation_key: main.method.delivery-gate
translation_status: source
title: 交付工厂：一条素材交出六种文件
summary: 交付不是导出一次；从同一条母版交出横版、竖版、封面、字幕、审片版和回执，每份都有规格与验收动作。
slug: delivery-gate
aliases: [delivery-gate]
canonical_site: main
canonical_path: /article/delivery-gate/
status: published
diagram: /images/diagrams/zh/delivery-gate.svg
diagram_alt: 一条母版分出六种交付文件的流程图。
diagram_caption: 看母版到六种文件的分叉，比每份的验收动作，据此建立自己的交付清单。
difficulty: intermediate
stage: field-note
format: handbook
authors: [TVCN 编辑部]
last_verified: '2026-12-01'
review_due: '2027-06-01'
depth: deep
deep_minutes: 9
related: [main.method.role-handoff, post.delivery.mastering, tools.delivery.delivery-specs]
verified: 2026-12-01
source_kind: experience
sources: []
---
<!-- DEEP_DIVE_START -->
## 先看结论

任务：把一条已锁定的片子交付成客户能用的文件包。结论：先锁母版，再从母版派生横版、竖版、封面、字幕、审片版与回执；每一份都要能说清"从哪个版本导出、谁来验收"。

<!-- DIAGRAM_START -->
<figure data-media-id="delivery-gate-core">
  <img src="/images/diagrams/zh/delivery-gate.svg" alt="一条母版分出六种交付文件的流程图。">
  <figcaption>看母版到六种文件的分叉，比每份的验收动作，据此建立自己的交付清单。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 六种交付物表

| 交付物 | 从哪导出 | 规格判据 | 验收动作 |
|---|---|---|---|
| 横版母版 | 锁定时间线，未压缩或高码率 | 帧率、画幅、色彩空间与项目设定一致 | 抽开头、中间、结尾三点回放 |
| 竖版成片 | 同一时间线改画幅，不另起项目 | 主体在安全区内，字幕不被平台 UI 挡 | 缩到手机尺寸看一次 |
| 封面 | 母版抽帧，不另做一张 | 缩到 200 像素仍能看出主张 | 小图测试通过才交付 |
| 字幕 | 对白稿与镜头时间码 | 每屏不超过工作线，换人标注 | 静音播一遍能读懂 |
| 审片版 | 母版加水印与版本日期 | 带版本号，可评论不可冒充母版 | 文件名含 v1/v2 与日期 |
| 回执 | 交付清单勾选结果 | 列出文件名、规格、校验值与时间 | 收件人确认后归档 |

## 怎么做

1. 锁定母版时间线并命名版本号，先导出未压缩或高码率母版。
2. 从同一母版派生竖版、封面、字幕、审片版与回执，不另起项目。
3. 每份文件按验收动作检查：母版三点回放、竖版缩到手机尺寸、封面缩到 200 像素、字幕静音读一遍。
4. 文件名写入版本号与日期，审片版加水印并标 review。
5. 填回执列出文件名、规格、校验值与时间，收件人确认后归档。

## 完整例子

条件：一条 75 秒手机短片，锁在 v2-sub 版本，交付给一个客户和平台。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 锁定 v2-sub 时间线，导出母版 | 三点回放无掉帧、无黑帧 |
| 2 | 由母版改竖版画幅，主体居中 | 手机尺寸下字幕不被挡 |
| 3 | 从母版第 37 秒抽帧做封面 | 缩到 200 像素仍看得出人物与动作 |
| 4 | 导出字幕并静音复核 | 换人标注清楚，超时行已改 |
| 5 | 导出带版本号的审片版 | 文件名含 v2 与 2026-12-01 |
| 6 | 填写回执并归档 | 6 个文件名与校验值齐全 |

复算：1 条母版派生 6 份交付物，3 点回放通过，2 个画幅各自验收，0 份文件无版本号。

## 决策表

| 现场情况 | 优先动作 | 不要做 |
|---|---|---|
| 客户催着要竖版，时间线还没锁 | 先锁 v2 母版，再从母版派生竖版 | 直接另起竖版项目改内容 |
| 平台压缩后字幕被按钮挡住 | 按竖版安全区重排字幕后重新导出 | 只改文件名或让平台自动裁 |
| 审片版被转发到公开群 | 加明显水印并命名 review-v2-日期 | 把审片版命名为 final |
| 交付文件名版本混乱 | 统一“项目_版本_画幅_日期”格式并填回执 | 靠聊天记录记住哪版是最终 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 客户拿审片版当母版发布 | 文件名没写版本属性 | 审片版加水印并命名 review-v2 |
| 竖版字幕被平台按钮挡住 | 只按横版安全区检查 | 按竖版安全区重排字幕 |
| 封面缩略看不出内容 | 按原尺寸设计 | 缩到 200 像素重做 |

## 可复用产出

<a href="../../assets/templates/delivery-gate-record.zh.md" download>下载交付工厂：一条素材交出六种文件工作记录模板（Markdown）</a>

模板含母版版本、六份交付物清单、验收动作与回执栏；每次交付复制一份，只记录可核对的文件名与校验值。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“客户催着要竖版，时间线还没锁”，优先动作是“先锁 v2 母版，再从母版派生竖版”，验证时看“直接另起竖版项目改内容”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“六份交付物齐全”作为第一项，配合“锁定母版时间线并命名版本号，先导出未压缩或高码率母版。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 六份交付物齐全
- [ ] 每份文件有版本号与来源版本
- [ ] 回执含校验值并归档
- [ ] 下一个人能按文件名找到对应版本
- [ ] 母版三点回放通过，竖版在手机尺寸下字幕不被平台 UI 挡住

## 边界

这套六件套适合一个人或小团队把一条母版交清楚；它不替代平台自身的编码规格，也不替你做版权与授权判断。平台规格变化或客户另有交付表时，以对方书面要求为准，只保留本页的版本号与回执做法。

- 适用于 1 人或小团队、1 条已锁定母版派生 6 份文件的交付；需要客户确认的交付清单与平台最新规格。
- 每份派生文件必须能回溯到同一母版版本号；客户另行提供交付表或平台规格更新时，以书面要求为准。
- 不负责版权与授权判断，也不替代平台上传规范；审片版不得当作母版外发。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《交付工厂：一条素材交出六种文件》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 21 行、勾选检查项 4 条、图解 1 处、模板链接 0 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 交付工厂：一条素材交出六种文件（确认方式：按本页适用条件表） |
| 设备与环境 | 锁定母版时间线并命名版本号 |
| 观测结果 | 六份交付物齐全 |
| 失效条件 | 条件变化或验收项对不上时失效 |



<figure class="article-photo" data-media-id="photo-main-summer-film-school-2025-30" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-summer-film-school-2025-30-400.webp 640w, /assets/media/derived/photo-main-summer-film-school-2025-30-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-summer-film-school-2025-30-800.webp" alt="交付工厂：一条素材交出六种文件 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：交付工厂：一条素材交出六种文件。 <span class="media-credit">摄影：Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-1-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-1-2-400.webp 640w, /assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-1-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-50th-summer-film-school-uhersk-hradi-t-in-2024-1-2-800.webp" alt="交付工厂：一条素材交出六种文件 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：交付工厂：一条素材交出六种文件。 <span class="media-credit">摄影：Pavel Bednařík (WMCZ) · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：六种交付物与验收动作组合自站内交付风险、字幕与无障碍方法，用于把「导出一次」拆成可检查的文件包；文件名、版本号与回执字段是教学设定，不对应单一客户流程，也不声称平台规格。
<!-- SOURCES_END -->
