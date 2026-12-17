---
id: tools.deep.deep-backup-321
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.deep.deep-backup-321
translation_status: source
title: 3-2-1 备份：从卡到异地
summary: 备份不是复制一份；三份、两种介质、一份异地，才算把素材从现场带回来。
slug: deep-backup-321
aliases:
- deep-backup-321
canonical_site: tools
canonical_path: /article/deep-backup-321/
status: published
diagram: /images/diagrams/zh/deep-backup-321.svg
diagram_alt: '3-2-1 备份：从卡到异地 决策图：从条件经三道门槛到同条件对照与验收。'
diagram_caption: '从左侧「3-2-1 备份：当天做完」向右看：先用「当天完成三份拷贝，文件数一致」定输入，再用「使用两种介质，其中一份在异地或云端」做动作，最后用「卡格式化发生在三份确认之后」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [tools.deep.deep-camera-lens-kit, tools.deep.deep-live-stream-chain, shoot.camera.axis-line]
sources:
- S70
- S29
- S57
source_kind: sourced
---
<p>备份不是复制一份；三份、两种介质、一份异地，才算把素材从现场带回来。 本页把「3-2-1 备份：当天做完」「NAS：团队共享」「LTO 归档：长期冷备」接成一条可交付的工作链：先写条件，再按三道门槛做最小实验，最后用同一份记录表验收。</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="deep-backup-321-core">
  <img src="/images/diagrams/zh/deep-backup-321.svg" width="1280" height="720" alt="3-2-1 备份：从卡到异地 决策图：从条件经三道门槛到同条件对照与验收。">
  <figcaption>从左侧「3-2-1 备份：当天做完」向右看：先用「当天完成三份拷贝，文件数一致」定输入，再用「使用两种介质，其中一份在异地或云端」做动作，最后用「卡格式化发生在三份确认之后」验收；任一门槛不成立就回到对应单页。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="storage-core">
  <img src="/images/diagrams/zh/storage.svg" width="1280" height="720" alt="3-2-1 备份：从卡到异地与素材管理：当天备份，命名可查的对照示意图。">
  <figcaption>对照<a href="https://tools.tvcn.org/article/storage/">素材管理：当天备份，命名可查</a>：看“素材卡复制到工作盘、离线盘和异地副本，三份都经过校验与恢复测试后才允许格式化素材卡”，再回本页核“备份不是复制一份；三份、两种介质、一份异地，才算把素材从现场带回来”；两处对不上就回到原始记录。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论


任务：把一天拍下来的卡，在收工当天变成三份能找到、能核对的拷贝，交出一份别人能照着找到的记录。

结论：输入以「当天完成三份拷贝，文件数一致」锁定；动作以「使用两种介质，其中一份在异地或云端」检查；交接以「卡格式化发生在三份确认之后」判定。三项中任何一项不成立，就回到对应单页修那个点，不要拿整条链掩盖它。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 「3-2-1 备份：当天做完」的输入 | 对应单页、素材清单与现场记录 | 别把“明天再备份”当计划；卡一丢，三份都来不及 |
| 「NAS：团队共享」的中间结果 | 对应单页、样片或工程文件 | 别给全组读写权限；两个人同时改一个文件，版本就没了 |
| 「LTO 归档：长期冷备」的交接判据 | 对应单页与第三次复核 | 别把 LTO 当剪辑盘；恢复 1 TB 要几小时，今天剪不完 |
| 记录与回放 | 同一份记录表、同一组条件 | 只记结论不记条件，下一个人无法复做 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改两处，结果无法归因 |

本页适合已经掌握三个单页、需要在限定时间内把它们接成可交付结果的创作者。它不替代系统训练，也不把某一种工具流程当成唯一答案。

## 怎么做


1. 把卡上的文件数记为 N，先在机器上抽一段确认能正常回放；N 没记下就不格式化卡。
2. 当天做三份拷贝：工作盘一份、第二块盘一份、异地或云端一份，每份各自数出文件数。
3. 三份文件数都等于 N 才继续；少一个就先查缺的是哪一个文件，补齐后重数三份。
4. 核对三份至少覆盖两种介质，且有一份在异地或云端；三份都在同一台 NAS 不算满足。
5. 按角色分配写权限，只留一人维护主版本，其他人只读；当天要剪的素材留在 NAS 或 SSD。
6. 1 TB 的 LTO 只做长期归档；三份确认后才格式化卡，让下一个人按记录独立找到三份。

## 完整例子


条件：TVCN 编写的演练，不是客户案例或实测。对象是一张 1 TB 的卡；文件数记为 N，3 份拷贝、2 种介质。N 由现场实际清点得出，不预设数量。

| 步骤 | 输入与动作 | 可观察结果 |
|---|---|---|
| 1 | 清点卡上文件数记为 N，抽一段回放 | N 有记录，抽出的片段能正常解码 |
| 2 | 当天拷到工作盘、第二块盘、异地或云端，各数一次文件数 | 3 份各有自己的文件数记录 |
| 3 | 把3 份文件数与 N 逐一比对 | 3 个数字都等于 N；不等就先补缺的文件 |
| 4 | 核对介质种类与存放位置 | 至少2 种介质，其中 1 份在异地或云端 |
| 5 | 收回非必要的写权限，把当天要剪的留在 NAS 或 SSD | 同一文件不会被2 人同时覆盖；1 TB 的 LTO 不参与当天剪辑 |
| 6 | 3 份确认后格式化卡，请下一个人按记录找3 份 | 对方独立找到3 份并各数出 N 个文件 |

失败对照：第 3 步若云端那份比 N 少 1，回到「当天完成3 份拷贝，文件数一致」，只补缺的那一个文件，再重数3 份。不要在少一份的状态下格式化卡，也不要把 LTO 里的归档算作第3 份——从 LTO 恢复 1 TB 要几小时，顶替不了当天可用的那份。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、3、2、1、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 想「明天再备份」，卡却可能先丢 | 收工当天就完成三份拷贝，核对每份文件数一致 | 先退回「3-2-1 备份：当天做完」单页 | 三份拷贝文件数一致，卡在三份确认前不格式化 |
| 全组都有读写权限，两人同时改一个文件 | 按角色分配权限，只给需要的人写权限 | 缩短到 10 分钟，只验证权限冲突这一点 | 同一文件不会被两人同时覆盖，版本可追溯 |
| 把 LTO 当剪辑盘用，恢复 1 TB 要几小时 | 把 LTO 只用于长期冷备，剪辑用 NAS 或 SSD | 今天要剪的素材留在本地阵列 | 当天能剪的素材无需从 LTO 恢复 |
| 交接后对方找不到某份备份 | 补齐三份位置、介质与日志 | 约定同条件复核时间，当场核对一次 | 对方按记录独立找到全部三份 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 卡丢了才发现三份一份都没做 | 把备份推迟到「明天」，没在当天完成 | 收工当天做满三份，三份确认后才格式化卡 |
| 两个人的修改互相覆盖，版本没了 | 全组读写权限，没有按角色分配 | 收回非必要写权限，只留一人维护主版本 |
| 要从 LTO 调素材，半天剪不出来 | 把冷备介质当成在线剪辑盘用 | 当天要剪的留在 NAS/SSD，LTO 只做长期归档 |
| 下一个人照记录找不到某份备份 | 位置、介质与日志没有留存 | 存档失败记录并补写三份位置日志，让对方独立核对 |

## 验收清单

- [ ] 当天完成三份拷贝，文件数一致
- [ ] 使用两种介质，其中一份在异地或云端
- [ ] 卡格式化发生在三份确认之后
- [ ] 先确认卡上素材能正常回放
- [ ] 拷到第一块工作盘
- [ ] 用校验工具比对文件数量和解码
- [ ] 每项判据与演练结果都已勾选记录；三份位置、介质、文件数与失败记录各有存档，失败原因可追溯。

## 可复用产出


<a href="../../assets/templates/deep-backup-321-record.zh.md" download>下载3-2-1 备份：从卡到异地记录模板（Markdown）</a> 模板包含本页专属字段：卡上文件数 N、三份拷贝各自的文件数与存放位置、介质种类、异地或云端标记、写权限分配、卡格式化时点。每场复制一份，只记录可观察事实，不用「自然」「不对」这类无法复核的结论。

## 边界

- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；所有结果都是判据，不是测量数据。
- 来源只支撑术语与通用规则，不验证本页的条件组合、时间数值与验收门槛。
- 设备版本、地区规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。



<figure class="article-photo" data-media-id="photo-tools-vision-mixer-22114818135" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-vision-mixer-22114818135-400.webp 640w, /assets/media/derived/photo-tools-vision-mixer-22114818135-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-vision-mixer-22114818135-800.webp" alt="3-2-1 备份：从卡到异地 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：3-2-1 备份：从卡到异地。 <span class="media-credit">摄影：Alex Liivet from Chester, United Kingdom · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-eta-mixer-1986" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-eta-mixer-1986-400.webp 640w, /assets/media/derived/photo-tools-eta-mixer-1986-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-eta-mixer-1986-800.webp" alt="3-2-1 备份：从卡到异地 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="961" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：3-2-1 备份：从卡到异地。 <span class="media-credit">摄影：Liilia Moroz · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [备份三件套](https://tvcn.org/article/tool-card-storage-kit/)，下游读 [备份恢复：演一次恢复](https://post.tvcn.org/article/backup-recovery/)，横向读 [3-2-1 备份：当天做完](https://tools.tvcn.org/article/backup-3-2-1/)。

## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「问题」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「判断」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic：URSA Mini Pro 12K 规格](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — 2026-11-26 访问。用于核对「做法」一节的术语/方法/规则（URSA Mini Pro 12K 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)
<!-- SOURCES_END -->
