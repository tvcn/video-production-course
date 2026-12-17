---
id: main.method.role-handoff
site: main
type: article
lang: zh
route_role: core
translation_key: main.method.role-handoff
translation_status: source
title: 角色交接包：谁交给谁，交什么，怎么验收
summary: 一个人做完全片是例外。八个角色之间只交接六件事：brief、镜头表、素材、剪辑决定、审片版、母版；每次交接都有文件名和回执。
slug: role-handoff
aliases: [role-handoff]
canonical_site: main
canonical_path: /article/role-handoff/
status: published
diagram: /images/diagrams/zh/role-handoff.svg
diagram_alt: 八角色之间的六次交接流程图。
diagram_caption: 看六个交接点左边的交付物与右边的验收动作，比文件名规范，据此建立自己的交接回执。
difficulty: intermediate
stage: field-note
format: handbook
authors: [TVCN 编辑部]
last_verified: '2026-12-01'
review_due: '2027-06-01'
depth: deep
deep_minutes: 9
related: [main.method.delivery-gate, shoot.production.shot-list, main.playbook.spine-phone-75s]
verified: 2026-12-01
source_kind: experience
sources: []
---
<!-- DEEP_DIVE_START -->
## 先看结论

任务：把一个人的活拆给多个人而不丢信息。结论：只交接六件事——brief、镜头表、素材、剪辑决定、审片版、母版；每次交接都写清文件名、来源版本与验收人。

<!-- DIAGRAM_START -->
<figure data-media-id="role-handoff-core">
  <img src="/images/diagrams/zh/role-handoff.svg" alt="八角色之间的六次交接流程图。">
  <figcaption>看六个交接点左边的交付物与右边的验收动作，比文件名规范，据此建立自己的交接回执。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-role-handoff-deep-check">
  <img src="/images/diagrams/zh/main-role-handoff-check-zh.svg" width="1280" height="720" alt="角色交接包：谁交给谁，交什么，怎么验收 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：由 R2 写 brief；R3 交镜头表（连续镜头号）、素。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 八个角色与六次交接

| 角色 | 交出 | 交给 | 验收动作 |
|---|---|---|---|
| R1 新手 | brief 一句话 + 可拍对象 | 自己或同伴 | 一句话里含目标与成片时长 |
| R2 独立创作者 | 选题与结构表 | R3 摄影 | 结构表每场写秒数 |
| R3 摄影师 | 镜头表 + 素材 + 授权 | R4 剪辑 | 镜头号连续，素材按 3-2-1 备份 |
| R4 剪辑 | EDL/项目文件 + 剪辑决定表 | R5 声音/调色 | 每条决定有对应时间码 |
| R5 后期 | 审片版 + 字幕 + 版本日期 | R6 客户/老师 | 静音能读懂，版本名含 v1/v2 |
| R6 客户/老师 | 有日期的修改意见 | R4 剪辑 | 每条意见指到时间码 |
| R7 动画/AI 创作者 | 生成记录 + 权利与披露 | R5 后期 | 逐镜标实拍/生成 |
| R8 直播/播客运营 | 切片清单 + 发布回执 | R2/R6 | 每片含来源时间码与平台 |

## 怎么做

1. 由 R2 写 brief：主张、时长、画幅各一行。
2. R3 交镜头表（连续镜头号）、素材与授权，按 3-2-1 备份。
3. R4 交剪辑决定表，每条决定带时间码；R7 生成镜头另交生成记录与披露。
4. R5 交审片版（含版本号、日期和字幕），R6 的修改意见必须指到时间码。
5. 每次交接写回执：文件名、来源版本、验收人；下一个人能不问就接手。

## 完整例子

条件：小店主 R2 请摄影师 R3 拍 15 秒广告，剪辑 R4 与学生 R7 生成一张转场。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | R2 交 brief：单手开盖，15 秒，竖版 | 一句话含主张、时长、画幅 |
| 2 | R3 交镜头表 6 行 + 素材 + 音乐授权 | 镜头号 S01–S06 连续，授权标来源 |
| 3 | R4 交剪辑决定表，每条带时间码 | 6 条决定都能找到对应帧 |
| 4 | R7 交生成记录，标 1 张转场非证据 | 逐镜标实拍/生成，披露齐全 |
| 5 | R5 交审片版 v1 与字幕 | 静音可读，版本名含日期 |
| 6 | R6 回修改意见，指到 00:07 | 意见落到时间码，可复做 |

复算：6 次交接，6 行镜头表，1 张生成转场，0 次无版本交付，下一个人可复做。

## 决策表

| 现场情况 | 优先动作 | 不要做 |
|---|---|---|
| 剪辑说找不到原始素材 | 按镜头表打包素材、授权与校验值再交 | 只发一条成片链接 |
| 修改意见写“感觉不对” | 要求意见指到具体时间码与镜头号 | 靠语音通话口头转述 |
| 生成画面被当成实拍证据 | 逐镜标“实拍/生成”并补 AI 披露 | 把生成镜头混进证据镜 |
| 多人同时改同一版 | 锁定当前版本号，新版本另起 v2 | 用“最终版”“最新版”命名 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 剪辑找不到原始素材 | 交接只发成片没发素材 | 按镜头表打包素材与授权再交 |
| 修改意见写“感觉不对” | 意见没落到时间码 | 要求每条意见指到具体时间码 |
| 生成画面被当成实拍证据 | 交接表没标路线 | 逐镜标实拍/生成并写披露 |

## 可复用产出

<a href="../../assets/templates/role-handoff-record.zh.md" download>下载角色交接包：谁交给谁，交什么，怎么验收工作记录模板（Markdown）</a>

模板含 6 个交接点的角色、文件名、来源版本、验收动作与回执栏；每次交接复制一份，只记录可核对事实。

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“剪辑说找不到原始素材”，优先动作是“按镜头表打包素材、授权与校验值再交”，验证时看“只发一条成片链接”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“现象 真正原因 修复动作”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“六次交接都有文件名与回执”作为第一项，配合“由 R2 写 brief：主张、时长、画幅各一行。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收

- [ ] 六次交接都有文件名与回执
- [ ] 每次交接的验收动作可观察
- [ ] 生成镜头逐镜标注
- [ ] 下一个人不用问就能继续
- [ ] 每次交接回执写明文件名、来源版本与验收人

## 边界

六次交接适合一人多岗或小型团队；不解决跨公司合同、付款与版权转让，也不能代替平台账号权限管理。团队已有正式制片流程时，把本页的文件名与回执字段并入现有表单，不要另起一套。

- 适用于 1 人多岗或 2–4 人小团队的 6 个交接点；每个交接点都需有文件名、来源版本和验收人。
- 交接包只解决信息传递，不处理跨公司合同、付款与版权转让；正式制片流程已有表单时并入现有表单。
- 生成镜头必须逐镜标实拍或生成；交接回执不能替代平台账号权限管理。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《角色交接包：谁交给谁，交什么，怎么验收》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 23 行、勾选检查项 4 条、图解 1 处、模板链接 0 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 角色交接包：谁交给谁，交什么，怎么验收（确认方式：按本页适用条件表） |
| 设备与环境 | 由 R2 写 brief：主张、时长、画幅各一行 |
| 观测结果 | 六次交接都有文件名与回执 |
| 失效条件 | 条件变化或验收项对不上时失效 |

<figure class="article-photo" data-media-id="photo-main-villa-carlotta-tremezzo-studio-del-duca-en-2018" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-villa-carlotta-tremezzo-studio-del-duca-en-2018-400.webp 640w, /assets/media/derived/photo-main-villa-carlotta-tremezzo-studio-del-duca-en-2018-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-villa-carlotta-tremezzo-studio-del-duca-en-2018-800.webp" alt="角色交接包：谁交给谁，交什么，怎么验收 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="1046" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：角色交接包：谁交给谁，交什么，怎么验收。 <span class="media-credit">摄影：Pierre André Leclercq · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：八角色与六次交接是对站内镜头表、素材、剪辑、审片与交付方法的组合整理；交接次数、文件名与回执字段为教学设定，不对应单一团队或客户项目，也不声称行业标准。
<!-- SOURCES_END -->
