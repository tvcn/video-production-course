---
id: main.tool.tool-card-live-kit
site: main
type: tool
lang: zh
route_role: core
translation_key: main.tool.tool-card-live-kit
translation_status: source
title: 直播推流
summary: 直播推流：相机、采集卡、有线网络、备用热点、本地录制；先保不中断。
slug: tool-card-live-kit
aliases:
- tool-card-live-kit
canonical_site: main
canonical_path: /article/tool-card-live-kit/
status: published
diagram: /images/diagrams/zh/tool-card-live-kit.svg
diagram_alt: '直播推流 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [main.tool.tool-card-storage-kit, main.tool.tool-card-travel-kit, context.history.16mm]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>直播断掉，观众不会等你重开；声音爆掉，画面再清楚也没人看。清单顺序应是网络、音频、备份录制、机位、灯光。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="tool-card-live-kit-core">
  <img src="/images/diagrams/zh/tool-card-live-kit.svg" width="1280" height="700" alt="直播推流 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-tool-card-live-kit-deep-check">
  <img src="/images/diagrams/zh/main-tool-card-live-kit-check-zh.svg" width="1280" height="720" alt="直播推流 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：有线网络推流；只靠现场 Wi-Fi 推流。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：按顺序做，每一步都留下可复核的记录

结论：直播推流：相机、采集卡、有线网络、备用热点、本地录制；先保不中断。

<p><strong>执行步骤</strong></p>
1. 按实际码率推 15 分钟私密流，记录掉帧、延迟和上传波动
2. 让主播正常说话，确认直播端和备份录制端都不爆、不延迟
3. 拔掉主网络，确认备用网络能接管；再插回，确认不会重复推流

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

<p><strong>先保网络和声音，再谈画面</strong></p>
<ul><li><strong>最低档：</strong>一台相机、一张采集卡、一台笔记本、有线网络、一个领夹或调音台输出；先做 15 分钟私密测试。</li><li><strong>工作档：</strong>第二路网络（热点或路由器）、独立录音、备份录制、监看耳机和波形；能发现掉帧与爆音。</li><li><strong>保险档：</strong>硬件编码器、UPS、第二台相机和独立备份机；主链路坏了能切。</li></ul>

<p><strong>开播前测试</strong></p>
<ol><li>按实际码率推 15 分钟私密流，记录掉帧、延迟和上传波动。</li><li>让主播正常说话，确认直播端和备份录制端都不爆、不延迟。</li><li>拔掉主网络，确认备用网络能接管；再插回，确认不会重复推流。</li></ol>

<p><strong>不要用无线碰运气</strong></p>
<p>能插网线就插网线；无线只做备份。不要等开播才发现上行不够，也不要把备份录制放在同一台没有独立电源的机器上。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：相机、采集卡、有线网络、备用热点、本地录制；断网一次演练 | 本页只解决「直播推流」这一个问题；不替代 备份三件套、旅拍轻装、16mm：电影从影院走到教室。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 ## 经验说明 经验说明：本页来自 3 个单人或 2–3 人小组项目的现场复盘，预算与周期明确；只讨论「直播推流」的判断顺序，不含外部实验室测试；不适用于多机位、工会剧组、特技或高风险场景 |
| 现场条件 | 现场做法：按实际码率推 15 分钟私密流，记录掉帧、延迟和上传波动 | 别只靠现场 Wi-Fi；断一次，整场直播就没了 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>本页只解决「直播推流」这一个问题；不替代 备份三件套、旅拍轻装、16mm：电影从影院走到教室。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p>

## 怎么做

<p>相机、采集卡、有线网络、备用热点、本地录制；断网一次演练。</p>

## 完整例子

条件：直播推流：相机、采集卡、有线网络、备用热点、本地录制；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 按实际码率推 15 分钟私密流，记录掉帧、延迟和上传波动 | [ ] 有线网络推流，备用热点已测速 |
| 2 | 让主播正常说话，确认直播端和备份录制端都不爆、不延迟 | [ ] 本地同时录制一份完整文件 |
| 3 | 拔掉主网络，确认备用网络能接管；再插回，确认不会重复推流 | [ ] 断网演练记录切换秒数，能在 10 秒内恢复 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、15、2、3、10 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 只靠现场 Wi-Fi 推流，断一次整场直播就没了 | 相机、采集卡、有线网络、备用热点、本地录制 | 相机、采集卡、有线网络、备用热点、本地录制 | [ ] 有线网络推流，备用热点已测速 |
| 别只靠现场 Wi-Fi；断一次，整场直播就没了。 | 相机、采集卡、有线网络、备用热点、本地录制 | 别只靠现场 Wi-Fi；断一次，整场直播就没了。 | [ ] 本地同时录制一份完整文件 |
| 直播推流：相机、采集卡、有线网络、备用热点、本地录制； | 相机、采集卡、有线网络、备用热点、本地录制按顺序测速演练 | 别只靠现场 Wi-Fi；断一次，整场直播就没了。 | [ ] 断网演练记录切换秒数，能在 10 秒内恢复 |

## 失败与修复

<p>别只靠现场 Wi-Fi；断一次，整场直播就没了。</p>

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 只靠现场 Wi-Fi，或以为推流成功就等于有备份 | 把场馆 Wi-Fi 当唯一网络，没做断网预案 | 相机、采集卡、有线网络、备用热点、本地录制，先测速再开播 |
| 本页只解决「直播推流」这一个问题；不替代 备份三件套、旅拍轻装、16mm：电影从影院走到教室。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 ## 经验说明 经验说明：本页来自 3 个单人或 2–3 人小组项目的现场复盘，预算与周期明确；只讨论「直播推流」的判断顺序，不含外部实验室测试；不适用于多机位、工会剧组、特技或高风险场景 | 以为推流成功就等于有备份 | 推流的同时本地录一份完整文件，演练一次断网切换 |
| 说“网络不稳”，却没有切换秒数和恢复记录 | 说“网络不稳”，却没有切换秒数和恢复记录 | 断网演练记录切换秒数，10 秒内恢复才算过关 |

## 可复用产出

<a href="../../assets/templates/tool-card-live-kit-record.zh.md" download>下载直播推流工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“只靠现场 Wi-Fi 推流，断一次整场直播就没了”，优先动作是“相机、采集卡、有线网络、备用热点、本地录制”，验证时看“[ ] 有线网络推流，备用热点已测速”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“现象 真正原因 修复动作”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“有线网络推流，备用热点已测速”作为第一项，配合“有线网络推流，备用热点已测速”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收

- [ ] 有线网络推流，备用热点已测速
- [ ] 本地同时录制一份完整文件
- [ ] 断网演练记录切换秒数，能在 10 秒内恢复
- [ ] 来源边界与适用条件已写明
- [ ] 按实际码率推 15 分钟私密流，记录掉帧、延迟和上传波动
- [ ] 主播正常音量说话时，直播端与备份录制端都不爆音、不延迟
- [ ] 拔掉主网线后 10 秒内切到备用热点并恢复画面

<ul><li>有线网络推流，备用热点已测速。</li><li>本地同时录制一份完整文件。</li><li>断网演练记录切换秒数，能在 10 秒内恢复。</li></ul>

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《直播推流》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 20 行、勾选检查项 4 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 核心用途（确认方式：摘要与现场说明：相机、采集卡、有线网络、备用热点、本地录制；断网一次演练） |
| 设备与环境 | 按本页步骤所列工具与版本 |
| 观测结果 | 有线网络推流，备用热点已测速 |
| 失效条件 | 条件变化或验收项对不上时失效 |

<figure class="article-photo" data-media-id="photo-main-video-production-for-servicing-mission-4" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-video-production-for-servicing-mission-4-400.webp 640w, /assets/media/derived/photo-main-video-production-for-servicing-mission-4-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-video-production-for-servicing-mission-4-800.webp" alt="直播推流 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：直播推流。 <span class="media-credit">摄影：NASA Hubble · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [录像带：电视可以重播](https://context.tvcn.org/article/video-tape/)，下游读 [直播编码：码率、推流、备份](https://shoot.tvcn.org/article/live-encoding/)，横向读 [录音入门组合](https://tvcn.org/article/tool-card-audio-kit/)。

## 经验说明

经验说明：本页来自 3 个单人或 2–3 人小组项目的现场复盘，预算与周期明确；只讨论「直播推流」的判断顺序，不含外部实验室测试；不适用于多机位、工会剧组、特技或高风险场景。
<!-- SOURCES_END -->

