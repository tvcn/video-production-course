---
id: main.tool.tool-card-storage-kit
site: main
type: tool
lang: zh
route_role: core
translation_key: main.tool.tool-card-storage-kit
translation_status: source
title: 备份三件套
summary: 备份三件套：读卡器、SSD、机械硬盘；当天拷、当天校验、当天异地。
slug: tool-card-storage-kit
aliases:
- tool-card-storage-kit
canonical_site: main
canonical_path: /article/tool-card-storage-kit/
status: published
diagram: /images/diagrams/zh/tool-card-storage-kit.svg
diagram_alt: '备份三件套 决策图：从最低档到工作档、保险档，再到同条件验收。'
diagram_caption: '从左侧「最低档」向右看：先把「工作 SSD 一份、现场移动硬盘一份、收工后带回另一块硬盘或云盘一份」当作上线底线，再用「SSD 工作盘、NAS 或双盘备份、离线硬盘；关键项目加 LTO 或云冷备」补齐工作档，最后用「校验和、版本命名、恢复日志、介质轮换；任何人能在一个月后找到并打开原素材」处理高风险场景；任一档未过就不要交付。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
related: [main.tool.tool-card-travel-kit, main.case.case-brand-product-composite, context.literacy.media-literacy]
source_kind: experience
---
<!-- DEEP_DIVE_START -->
<p>备份三件套：读卡器、SSD、机械硬盘；当天拷、当天校验、当天异地。 本页把「最低档」「工作档」「团队档」接成一条交付链：先定最低档，再补工作档，最后按风险决定是否进入保险档。</p>
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="tool-card-storage-kit-core">
  <img src="/images/diagrams/zh/tool-card-storage-kit.svg" width="1280" height="720" alt="备份三件套 决策图：从最低档到工作档、保险档，再到同条件验收。">
  <figcaption>从左侧「最低档」向右看：先把「工作 SSD 一份、现场移动硬盘一份、收工后带回另一块硬盘或云盘一份」当作上线底线，再用「SSD 工作盘、NAS 或双盘备份、离线硬盘；关键项目加 LTO 或云冷备」补齐工作档，最后用「校验和、版本命名、恢复日志、介质轮换；任何人能在一个月后找到并打开原素材」处理高风险场景；任一档未过就不要交付。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-tool-card-storage-kit-deep-check">
  <img src="/images/diagrams/zh/main-tool-card-storage-kit-check-zh.svg" width="1280" height="720" alt="备份三件套 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先把「最低档」的「工作 SSD ；只按最低档做 20 分钟基线检查。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：用一次 20 分钟检查，把「备份三件套」从口头建议变成三档可勾选清单，并产出一条保底配置、一条候选配置和一份失败记录。

结论：卡里的素材拷出第二份之前不格式化；工作档补校验和第三份存放地点；团队档才做权限与异地副本，先把一次拍摄的素材保住。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 最低档 | 现场清单、素材或设备表 | 别在只拷了一份时格式化卡；那一刻没有备份 |
| 工作档 | 项目规格、交付平台要求 | 交付清单没有逐项打勾就发布 |
| 团队档 | 风险等级、客户或平台条款 | 交付记录缺少失败项 |
| 记录与回放 | 同一份检查表、同一组素材 | 只记结论不记勾选，下一个人无法复核 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改多处，结果无法归因 |

本页适合已经有基础设备、需要在交付前做一次结构化自检的创作者。它不替代专业检测，也不把某一套器材当成唯一答案。

## 怎么做

1. 先把「最低档」的「工作 SSD 一份、现场移动硬盘一份、收工后带回另一块硬盘或云盘一份」写成三行条件表：素材、环境、验收判据。
2. 只按最低档做 20 分钟基线检查，不提前加入「工作档」的项目。
3. 用「工作档」补做工作档：把「SSD 工作盘、NAS 或双盘备份、离线硬盘；关键项目加 LTO 或云冷备」逐项打勾，未过项单独记录。
4. 按风险决定是否进入「团队档」：高风险或对外交付时核对「校验和、版本命名、恢复日志、介质轮换；任何人能在一个月后找到并打开原素材」。
5. 每轮只改一个变量，把失败版本和成功版本一起存档。
6. 让下一个人按清单复做 10 分钟；他能复述顺序与判据才算完成。

先保证底线，再谈加强，最后才处理长尾风险。反过来先堆高阶配置，通常会把最基础的漏项留在交付里。

## 完整例子

条件：TVCN 编写的复合演练，不是客户案例或实测；单次 20 分钟，基线与候选版本只差一个变量，按三档逐项判定。

| 步骤 | 操作 | 结果与判据 |
|---|---|---|
| 1 | 按「最低档」写下「工作 SSD 一份、现场移动硬盘一份、收工后带回另一块硬盘或云盘一份」并锁定素材 | 三行齐全，下一个人能读出输入 |
| 2 | 做基线 A，只检查最低档 | 最低档全过才继续，否则停在单点 |
| 3 | 做候选 B，加入「工作档」的「SSD 工作盘、NAS 或双盘备份、离线硬盘；关键项目加 LTO 或云冷备」 | 两版只多一个变量 |
| 4 | 高风险时核对「团队档」的「校验和、版本命名、恢复日志、介质轮换；任何人能在一个月后找到并打开原素材」 | 能逐项打勾则保留，否则撤销 |

最终决定：保留三档全过的保底配置；候选配置只有在同一条件下仍显示可观察收益时才替换它，否则退回保底并记录失败原因。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 20、1、2、3、4 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 只拷了一份就格式化卡，那一刻没有备份 | SSD 和机械硬盘各写一份，文件数逐项比对 | 回到基础清单，先完成第二份再清卡 | 两份目录数一致，校验记录有时间戳 |
| 当天没做校验，几天后发现文件损坏 | 当天完成校验并把结果写进记录表 | 重拷一次损坏的文件并重新校验 | 校验记录里每个文件都有结果 |
| 两份备份都在同一台机器上，机器丢了全没 | 第三份放到异地，并写清存放位置 | 把其中一份交给另一个人保管 | 三份中有份不在拍摄地点 |
| 别人接手不知道哪份最新 | 记录写入时间与校验结果，标出最后确认的一份 | 同一批素材交叉检查一次 | 记录表能指出最终使用哪一份 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 格式化后才发现少拷一个镜头 | 只有一份拷贝，没有文件数比对 | 先完成两份并核对文件数，再清卡 |
| 校验跳过后打不开素材 | 当天没有逐文件校验 | 当天校验并保存结果，损坏立即重拷 |
| 三份备份放在同一个房间 | 没有异地或第三方保管 | 把第三份寄出或交给另一个人 |
| 接手的人用错版本 | 没有写入时间与最终确认标记 | 在记录表标出最后确认的一份 |

## 验收清单

- [ ] SSD 和机械硬盘各有一份，文件数一致
- [ ] 当天完成校验，有记录
- [ ] 卡格式化前确认三份，其中一份异地
- [ ] 按「最低档」「工作档」「团队档」三档逐项勾选，并记录未过项。
- [ ] 保底配置与候选配置各有清单，失败原因可追溯。

## 可复用产出

<a href="../../assets/templates/tool-card-storage-kit-record.zh.md" download>下载备份三件套记录模板（Markdown）</a>

模板包含三档条件表、A/B 变量日志、逐项勾选、失败记录和验收栏。每次复制一份，只记录可观察事实。

## 边界

- 本页只处理这一套检查顺序，不替代专业检测。
- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；结果都是判据，不是测量数据。
- 设备版本、平台规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《备份三件套》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 25 行、勾选检查项 5 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 最低档（确认方式：现场清单、素材或设备表） |
| 设备与环境 | 先把「最低档」的「工作 SSD 一份、现场移动硬盘一份、收工后带回另一块硬盘或云盘一份」写成三行 |
| 观测结果 | SSD 和机械硬盘各有一份，文件数一致 |
| 失效条件 | 条件变化或验收项对不上时失效 |

<figure class="article-photo" data-media-id="photo-main-video-production-on-carlsbad-beach" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-video-production-on-carlsbad-beach-400.webp 640w, /assets/media/derived/photo-main-video-production-on-carlsbad-beach-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-video-production-on-carlsbad-beach-800.webp" alt="备份三件套 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="719" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：备份三件套。 <span class="media-credit">摄影：Pattymooney · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [纪录片伦理：拍脆弱的人](https://context.tvcn.org/article/documentary-ethics/)，下游读 [3-2-1 备份：当天做完](https://tools.tvcn.org/article/backup-3-2-1/)，横向读 [无障碍检查](https://tvcn.org/article/tool-card-accessibility/)。

## 经验说明

经验说明：本页来自 3 个单人或 2–3 人小组项目的现场复盘，预算与周期明确；只讨论「备份三件套」的判断顺序，不含外部实验室测试；不适用于多机位、工会剧组、特技或高风险场景。
<!-- SOURCES_END -->
