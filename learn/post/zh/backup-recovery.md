---
id: post.assets.backup-recovery
site: post
type: article
lang: zh
route_role: core
translation_key: post.assets.backup-recovery
translation_status: source
title: 备份恢复：演一次恢复
summary: 备份不是复制完就算，随机抽一个文件恢复一次，才算验证。
slug: backup-recovery
aliases:
- backup-recovery
canonical_site: post
canonical_path: /article/backup-recovery/
status: published
diagram: /images/diagrams/zh/backup-recovery.svg
diagram_alt: 备份恢复：演一次恢复的结构示意图。
diagram_caption: 看“按 3-2-1：三份、两种介质、一份异地”和“随机抽一个文件恢复到另一台机器”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.vfx.cg-integration, post.vfx.cleanup, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S61
content_type: practical-guide
formats: []
stages: ["delivery"]
---
<p>别只复制不恢复；坏盘不会提前通知你。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="backup-recovery-core">
  <img src="/images/diagrams/zh/backup-recovery.svg" alt="备份恢复：演一次恢复的结构示意图。">
  <figcaption>看“按 3-2-1：三份、两种介质、一份异地”和“随机抽一个文件恢复到另一台机器”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-backup-recovery-deep-check">
  <img src="/images/diagrams/zh/post-backup-recovery-check-zh.svg" width="1280" height="720" alt="备份恢复：演一次恢复 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>备份不是复制完就算，随机抽一个文件恢复一次，才算验证。</strong></p>

## 3-2-1 落到桌面

<p>三份：卡/机内、现场 SSD、备份盘；两种介质：SSD/HDD 或 LTO；一份异地：云或另一栋楼。不要把 RAID 当备份，它只防盘坏，不防误删、勒索和火灾。</p><ol><li>拷卡后先做校验和，再格式化卡；没有两份可读副本，不要清卡。</li><li>现场 SSD 与备份盘分开供电、分开带走；不要放在同一个包里。</li><li>每天收工前看一次备份日志；失败要当场重跑，不要等回工作室。</li></ol>

## 恢复演练

<ol><li>随机抽一个文件，不要挑刚拷完的那个；从备份盘恢复到另一台机器。</li><li>打开或回套，确认能播放、能进 NLE；不要只看文件大小。</li><li>记录恢复耗时、路径、校验和；下次演练换一个人做。</li></ol><p>恢复演练每季度一次；项目交付前至少做一次。</p>

## 假备份

<ol><li>RAID 当备份：阵列重建时再坏一块，数据全没；RAID 不是版本历史。</li><li>同步盘当备份：删了本地，云也删；同步不是备份。</li><li>只备份到同一栋楼：火灾/水灾一起没；异地必须真的异地。</li><li>只复制不校验：坏文件静默通过，直到打开才发现。</li></ol>

## 恢复记录

<p>每次演练记：日期、随机文件、来源盘、校验和、恢复到哪台机器、打开结果、耗时、操作人。没有打开结果的演练，不算通过。</p>

## 适用范围与边界

<p>这一页只处理「备份恢复：演一次恢复」。如果你的问题其实是CG 合成：光、影、雾一起对、清理：去掉穿帮，不擦掉信息、构图：先让观众知道看哪里，先读对应页面把前提解决，再回这里；不要把本页的步骤硬套到那些场景。</p>

## 操作步骤

<ol><li>按 3-2-1：三份、两种介质、一份异地。</li><li>随机抽一个文件恢复到另一台机器。</li><li>打开确认能播放或能回套，记录恢复耗时。</li></ol>

## 完整例子

<p>教学假设：1 天拍摄 128GB 素材。按 3-2-1 存三份：卡、移动 SSD、异地云盘；随机抽一个 4GB 文件夹恢复到另一台电脑，打开能播放；记录恢复耗时 18 分钟，若打不开就重做备份并检查校验值。</p>

## 可复用产出

<a href="../../assets/templates/backup-recovery-record.zh.md" download>下载备份恢复：演一次恢复工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 三份副本、两种介质、一份异地都能指认；每份都有校验和。 | 通过/不通过，记日期 |
| 检查 2 | 随机文件在另一台机器恢复成功，能播放或回套。 | 通过/不通过，记日期 |
| 检查 3 | 恢复耗时、步骤、校验和有人记录；下次换人也能照做。 | 通过/不通过，记日期 |
| 检查 4 | 卡格式化前确认两份可读副本；备份日志无失败项。 | 通过/不通过，记日期 |
| 检查 5 | 三份备份、两种介质、一份异地都能指认。 | 通过/不通过，记日期 |
| 检查 6 | 随机文件在另一台机器恢复成功，能打开。 | 通过/不通过，记日期 |
| 检查 7 | 恢复耗时和步骤有记录，下一次能照做。 | 通过/不通过，记日期 |

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「假备份」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
