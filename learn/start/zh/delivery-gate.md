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
content_type: practical-guide
formats: []
stages: ["initiation", "delivery"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
## 先看结论

<p>把一条已锁定的片子交付成客户能用的文件包。结论：先锁母版，再从母版派生横版、竖版、封面、字幕、审片版与回执；每一份都要能说清"从哪个版本导出、谁来验收"。</p>

<!-- DIAGRAM_START -->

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

## 操作步骤

<ol><li>锁定母版时间线并命名版本号，先导出未压缩或高码率母版。</li><li>从同一母版派生竖版、封面、字幕、审片版与回执，不另起项目。</li><li>每份文件按验收动作检查：母版三点回放、竖版缩到手机尺寸、封面缩到 200 像素、字幕静音读一遍。</li><li>文件名写入版本号与日期，审片版加水印并标 review。</li><li>填回执列出文件名、规格、校验值与时间，收件人确认后归档。</li></ol>

## 完整例子

<p>教学假设：一条锁定 60 秒母版。先锁母版时间线命名 v1.0 导出高码率母版；从同母版派生竖版、封面、字幕、审片版与回执；每份按动作验：母版三点回放、竖版缩到手机尺寸、封面缩到 200 像素、字幕静音读；文件名写版本号和日期。</p>

## 失败与修复

下面逐条列出「交付工厂」在现场最容易出现的失败与误读；“交付工厂：一条素材交出六种文件”这张表只回答两件事：怎么改，改完从哪看出来；术语不必背。

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 客户拿审片版当母版发布 | 文件名没写版本属性 | 审片版加水印并命名 review-v2 |
| 竖版字幕被平台按钮挡住 | 只按横版安全区检查 | 按竖版安全区重排字幕 |
| 封面缩略看不出内容 | 按原尺寸设计 | 缩到 200 像素重做 |

## 可复用产出

<a href="../../assets/templates/delivery-gate-record.zh.md" download>下载交付工厂：一条素材交出六种文件工作记录模板（Markdown）</a>

模板含母版版本、六份交付物清单、验收动作与回执栏；每次交付复制一份，只记录可核对的文件名与校验值。

## 验收

<ul><li>六份交付物齐全</li><li>每份文件有版本号与来源版本</li><li>回执含校验值并归档</li><li>下一个人能按文件名找到对应版本</li><li>母版三点回放通过，竖版在手机尺寸下字幕不被平台 UI 挡住</li></ul>

## 边界

这套六件套适合一个人或小团队把一条母版交清楚；它不替代平台自身的编码规格，也不替你做版权与授权判断。平台规格变化或客户另有交付表时，以对方书面要求为准，只保留本页的版本号与回执做法。

- 适用于 1 人或小团队、1 条已锁定母版派生 6 份文件的交付；需要客户确认的交付清单与平台最新规格。
- 每份派生文件必须能回溯到同一母版版本号；客户另行提供交付表或平台规格更新时，以书面要求为准。
- 不负责版权与授权判断，也不替代平台上传规范；审片版不得当作母版外发。

<figure data-media-id="delivery-gate-core">
  <img src="/images/diagrams/zh/delivery-gate.svg" alt="一条母版分出六种交付文件的流程图。">
  <figcaption>看母版到六种文件的分叉，比每份的验收动作，据此建立自己的交付清单。</figcaption>
</figure>

<!-- SOURCES_START -->
**工作稿，不是实测报告。** 这一页由 TVCN 编辑部按公开教程和制作经验整理，没有附独立实验数据。预算、周期与人员分工要按你的实际时间和可借设备收缩，文中数字只适合当作起点。

**动手前自己验一次。** 用你手头的设备、软件版本和真实场地，按文中步骤做一段 30 秒到 2 分钟的小样；结果不一致时，以你的现场记录为准，一次只改一个变量再试。

<!-- SOURCES_END -->
