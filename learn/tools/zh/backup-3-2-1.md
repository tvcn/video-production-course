---
id: tools.tutorial.backup-3-2-1
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.backup-3-2-1
translation_status: source
title: 3-2-1 备份：当天做完
summary: 3-2-1 备份当天做完：三份、两种介质、一份异地；拖到明天，素材就可能没了。
slug: backup-3-2-1
aliases:
- backup-3-2-1
canonical_site: tools
canonical_path: /article/backup-3-2-1/
status: published
diagram: /images/diagrams/zh/backup-3-2-1.svg
diagram_alt: 3-2-1 备份：当天做完的结构示意图。
diagram_caption: 看“当天拷卡到 SSD”和“再拷到另一块硬盘”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.calculator.bitrate-calculator, tools.tutorial.boom-swing, shoot.camera.composition]
depth: deep
deep_minutes: 5
sources:
- S70
- S29
- S57
source_kind: sourced
content_type: practical-guide
---
<p>3-2-1 不是“上传云就完事”。拍摄当天至少做三份：卡/机身一份、现场硬盘一份、另一块可离线硬盘或云一份；其中一份不在同一栋楼。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="backup-3-2-1-core">
  <img src="/images/diagrams/zh/backup-3-2-1.svg" alt="3-2-1 备份：当天做完的结构示意图。">
  <figcaption>看“当天拷卡到 SSD”和“再拷到另一块硬盘”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：每份都要能读：随机抽一个文件回放，核对文件名和时长

结论：3-2-1 备份当天做完：三份、两种介质、一份异地；拖到明天，素材就可能没了。

<p><strong>三份、两种介质、一份异地，当天做完</strong></p>
<p>每份都要能读：随机抽一个文件回放，核对文件名和时长；只看到“拷贝完成”不算备份。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：当天拷卡到 SSD，再拷到另一块硬盘，最后传 NAS 或云；三份完成再格式化卡 | RAID 不是备份，同步盘也不是备份。误删会同步删除，勒索软件会加密整组。至少保留一份离线、只读或版本化的副本 |
| 现场条件 | 现场做法：当天拷卡到 SSD | 别把“明天再备份”当计划；卡一丢，三份都来不及。 20 秒语音演示：一个检查点和最常见的失败。文字稿与步骤在正文里 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>RAID 不是备份，同步盘也不是备份。误删会同步删除，勒索软件会加密整组。至少保留一份离线、只读或版本化的副本。</p>

## 怎么做

<p>当天拷卡到 SSD，再拷到另一块硬盘，最后传 NAS 或云；三份完成再格式化卡。</p>

<ol><li>当天拷卡到 SSD。</li><li>再拷到另一块硬盘。</li><li>最后传 NAS 或云，三份完成再格式化卡。</li></ol>

## 完整例子

条件：3-2-1 备份当天做完：3 份、2 种介质、1 份异地；每份都要能读——从 3 份各随机抽 1 个文件回放，核对文件名与时长 2 项；只看到"拷贝完成"不算备份。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 当天拷卡到 1 块 SSD，核 1 次文件数 | 3 份拷贝当天完成，文件数一致 |
| 2 | 再拷到 1 块硬盘，确认 2 种介质都可读 | 2 种介质各 1 份，其中 1 份在异地或云端 |
| 3 | 传 1 份到 NAS 或云，3 份确认后才格式化卡 | 卡在 3 份通过 2 项检查后才格式化 |
| 4 | 从 3 份各抽 1 个文件回放，核对 2 项（文件名、时长） | 3 份各 1 个文件都能读，2 项一致 |
| 5 | 格式化 1 张卡前确认 3 份都能读 | 0 张卡在核验前被格式化 |
| 6 | 请 1 人按 3-2-1 复做 10 分钟 | 对方 0 个疑问，3 份通过 |

失败对照：第 4 步若 1 份抽出的文件回放失败，不把"拷贝完成"当作备份；重拷那 1 个文件，再从 3 份各抽 1 个重验，格式化 1 张卡推迟到 3 份都能读之后。

最终决定：3 份、2 种介质、1 份异地且各读出 1 个文件，才算备份；RAID 与同步盘计 0 份。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 3、2、1、3、2、1 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| RAID 不是备份，同步盘也不是备份 | 当天拷卡到 SSD。 | 再拷到另一块硬盘。 | 当天完成三份拷贝，文件数一致。 |
| 别把“明天再备份”当计划；卡一丢，三份都来不及。 | 最后传 NAS 或云，三份完成再格式化卡。 | 只做到“当天完成三份拷贝 | 使用两种介质，其中一份在异地或云端。 |
| 3-2-1 备份当天做完：三份、两种介质、一份异地； | 每份都要能读：随机抽一个文件回放，核对文件名和时长 | 别把“明天再备份”当计划；卡一丢，三份都来不及。 | 卡格式化发生在三份确认之后。 |

## 失败与修复

<p>别把“明天再备份”当计划；卡一丢，三份都来不及。</p><figure class="article-audio"><audio controls preload="none" src="../../assets/audio/zh/tool-backup-3-2-1.zh.mp3"></audio><figcaption>20 秒语音演示：一个检查点和最常见的失败。文字稿与步骤在正文里。</figcaption></figure>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“当天完成三份拷贝，文件数一致”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“使用两种介质，其中一份在异地或云端”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别把“明天再备份”当计划；卡一丢，三份都来不及。</li></ul>

## 可复用产出

<a href="../../assets/templates/backup-3-2-1-record.zh.md" download>下载3-2-1 备份：当天做完工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 当天完成三份拷贝，文件数一致。</li><li><strong>2.</strong> 使用两种介质，其中一份在异地或云端。</li><li><strong>3.</strong> 卡格式化发生在三份确认之后。</li></ul>

<ul><li>当天完成三份拷贝，文件数一致。</li><li>使用两种介质，其中一份在异地或云端。</li><li>卡格式化发生在三份确认之后。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“当天拷卡到 SSD”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>

<!-- DEEP_DIVE_START -->
## 深读
<p><strong>约 5 分钟。</strong> 备份不是把文件拖进另一块盘，是确保明天还能打开、还能导出。</p>
### 当天备份流程
<p>拷卡、校验、改名、两份媒介、一份离开机器。文件名统一“日期_项目_机位_卡号”；不要用“final”。拷完抽三个文件打开，不要只看进度条。</p><p>当天不做，等于明天从零开始。剪辑前先确认两份都在，再格式化卡。</p>
### 恢复演练
<p>每月随机抽一个项目，从备份盘打开工程、找到原始素材、导出一分钟。记录花了多久、缺了什么。没有演练过的备份，只是心理安慰。</p><p>把恢复步骤写成一页纸，放在项目盘根目录。半年后你会忘记密码、软件版本和那根转接线放在哪。</p>
### 卡、盘、云的分工
<p>卡是运输工具，不是仓库；工作盘是正在剪的那份；备份盘和异地副本才是保险。三样各干各的，不要互相替代。</p><p>云盘适合小文件和最终交付，不适合每天几百 GB 的原始素材。上传时间也是成本。</p>
### 命名和文件夹
<p>项目根目录只放四样：素材、工程、输出、文档。素材按日期_机位分，工程按版本分，输出按平台分。不要把所有东西堆在桌面。</p><p>禁止“final”“final2”“真的final”。用日期和版本号，三个月后还知道哪个是最后交付。</p>
### 每次拷卡，照着这十步做
<ul><li>先确认卡上素材能正常回放</li><li>拷到第一块工作盘</li><li>用校验工具比对文件数量和解码</li><li>改名为日期_项目_机位_卡号</li><li>拷到第二块备份盘</li><li>让其中一份离开这台机器</li><li>随机打开三个文件确认能播</li><li>确认两份都在，再格式化卡</li><li>把恢复步骤写在项目盘根目录</li><li>每月抽一个项目做一次恢复演练</li></ul><p>备份不是把文件拖过去，是确保明天还能打开、还能导出、还能交片。格式化卡之前，把两份备份各打开一次；能打开、能播放、能导出，才算备份完成。</p>
<!-- DEEP_DIVE_END -->


> 意图分工：本页负责「3-2-1 备份：当天做完」的可执行细节；同集群先读 <a href="https://tools.tvcn.org/article/buy-storage/">购买项目存储：速度、容量与备份</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-tools-dolly-2008-07-20-1605z" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-dolly-2008-07-20-1605z-400.webp 640w, /assets/media/derived/photo-tools-dolly-2008-07-20-1605z-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-dolly-2008-07-20-1605z-800.webp" alt="3-2-1 备份：当天做完 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1024" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：3-2-1 备份：当天做完。 <span class="media-credit">摄影：NASA image created by Jesse Allen, using data obtained from the Goddard Land Processes data archives (LAADS). Caption by Jesse Allen. · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-photographic-lenses-and-tubes-2025" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-photographic-lenses-and-tubes-2025-400.webp 640w, /assets/media/derived/photo-tools-photographic-lenses-and-tubes-2025-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-photographic-lenses-and-tubes-2025-800.webp" alt="3-2-1 备份：当天做完 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="824" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：3-2-1 备份：当天做完。 <span class="media-credit">摄影：Carlos Valenzuela Montuy · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [备份三件套](https://tvcn.org/article/tool-card-storage-kit/)，下游读 [备份恢复：演一次恢复](https://post.tvcn.org/article/backup-recovery/)，横向读 [3-2-1 备份：从卡到异地](https://tools.tvcn.org/article/deep-backup-321/)。

## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「三份、两种介质、一份异地，当天做完」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic：URSA Mini Pro 12K 规格](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（URSA Mini Pro 12K 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)

<!-- SOURCES_END -->


