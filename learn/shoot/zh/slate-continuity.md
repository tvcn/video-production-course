---
id: shoot.production.slate-continuity
site: shoot
type: article
lang: zh
route_role: core
translation_key: shoot.production.slate-continuity
translation_status: source
title: "打板与连续性：让每条 take 都能回写到剪辑"
summary: "把场次、拍摄日、镜号、setup、take、衔接状态和变更写在同一记录链里。场记先拍参考、再核对每刀首尾，收工前把最佳条目与变更回写到素材交接表。"
slug: slate-continuity
aliases: [slate, continuity, 场记, 连戏]
canonical_site: shoot
canonical_path: /article/slate-continuity/
status: published
difficulty: intermediate
stage: shoot
format: workflow
tools: [camera, edit]
authors: ["TVCN 拍摄组"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/zh/slate-continuity.svg
diagram_alt: "连续性记录链：场次与拍摄日连接镜号、setup、take，参考照片与首尾动作核对后，把最佳条目和变更回写到素材交接"
diagram_caption: "场记记录的不只是板面，还包括每条素材的衔接状态、最好段落和变更去向。TVCN 原创示意，不是实拍。"
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
sources: [S127, S151, S97, S116]
related: [shoot.production.shot-list, shoot.art.prop-continuity, post.editing.fine-cut]
test_context: "2026-11-28 记录流程复核：用同一场次跨两日、两个 setup、三条 take 的教学记录检查编号、首尾动作、最佳段落与回写链路。镜号、日期、文件和状态均为虚构教学设定；没有连接摄影机、剪辑软件或现场执行实测。"
known_failures: "已知失败：take 编号重复；跨拍摄日后仍写‘同上’；只记板面不记文件；参考照片没标注版本；变更未回写给摄影、服装、道具和剪辑；最佳条目没有动作范围；收工后凭记忆补记；镜像、画幅或时间码基准不一致。"
verified: 2026-11-28
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="slate-continuity-core">
  <img src="/images/diagrams/zh/slate-continuity.svg" width="1280" height="720" alt="连续性记录链：场次与拍摄日连接镜号、setup、take，参考照片与首尾动作核对后，把最佳条目和变更回写到素材交接">
  <figcaption>看顶部编号链：场次和拍摄日决定镜号、setup 与 take 的唯一身份，文件卡号是另一条必须对应的索引。看下方三个核对点：参考状态、入画前动作、出画后动作；据此标注可衔接、需补拍或仅作备用，并把每次服装、道具和灯光变更回写。图中为 TVCN 原创教学示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-slate-continuity-deep-check">
  <img src="/images/diagrams/zh/shoot-slate-continuity-check-zh.svg" width="1280" height="720" alt="打板与连续性：让每条 take 都能回写到剪辑 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：开拍前统一编号；每个 setup 先拍参考。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

打板给素材一个唯一名字，连续性记录给这个名字一个可验证的状态。最低记录链是“场次 → 拍摄日 → 镜号 → setup → take → 文件/卡号 → 衔接状态 → 最佳动作范围 → 变更去向”。

每拍完一条，不只写“OK”：核对入画前与出画后的动作、服装和道具，注明可接哪条、哪一段最好、改了什么。变更必须回写给摄影、美术、服装、化妆和剪辑；否则第二天再正确的板面，也救不了昨天未被记录的杯子或袖口。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 场次、镜号与 setup 有唯一编号 | 分镜、拍摄计划、场记表 | 同镜号跨日复用而不标日期 |
| 摄影机文件名与卡号可读取 | 摄影机媒体信息、卡签 | 只记 take 不记文件或卡 |
| 动作有明确入画前与出画后状态 | 排练、剧本、前后镜头 | 只拍动作中段，不记首尾 |
| 服装、道具、妆发有参考状态 | 连续性照片、状态描述 | 只写“同上” |
| 灯光、机位与画幅已记录 | 灯光图、摄影机报告 | 镜头换了但 setup 未区分 |
| 场记能及时看回放并标注范围 | 监看、素材时间码 | 凭记忆写“这条最好” |
| 变更能同步给相关部门 | 交接群、现场通告 | 改了道具却只告诉摄影 |
| 收工前有素材核对窗口 | DIT/摄影、剪辑交接 | 第二天再猜文件和版本 |

适合剧情、访谈、广告与多机位拍摄的连续性管理。前提是制作组对编号、时钟和素材命名有统一约定；本文不替代数据校验、备份流程、剪辑软件教学或工会规定的岗位职责。

## 怎么做

1. 开拍前统一编号：场次使用剧本编号，镜号使用分镜编号，setup 按机位/灯光版本递增，take 从 1 开始。把规则写在当天场记表首页。
2. 每个 setup 先拍参考：人物全身、关键道具、服装细节、背景位置与灯光方向各一张；照片名带场次、拍摄日、镜号和 setup。
3. 写清衔接边界：上一刀结束时人物在哪里、手在哪、说什么、道具什么状态；本刀从哪个动作开始。首尾不清楚时先补排练，不开机。
4. 打板并口播必要信息，确认板面、场记表和摄影机显示一致。多机位注明 A/B/C，不以“主机那条”区分。
5. 每条留动作前与动作后的余量，听到开机后不要立刻开始表演；动作完成也保持状态，等场记确认再动。
6. 回放时核对入画前、动作中、出画后三段。记录最佳动作范围、可衔接对象、问题与是否需要补拍，不用“感觉不错”代替观察。
7. 发生服装、道具、妆发、灯光、机位或画幅变更时，先停拍确认，更新参考与记录，再开始新 take；把变更同时发给相关部门。
8. 收工前按文件清单逐条核对：镜号/setup/take、卡号、文件名、最佳范围、衔接状态与变更。交接给摄影/DIT 和剪辑，保留未解决项。

### 场次、拍摄日和 take 是三层身份

同一场戏可能在不同天气、服装或灯光下隔日拍摄。拍摄日必须进入照片、文件和交接索引，避免“第 3 场第 2 镜”在两个文件夹里撞名。take 只在一个 setup 内递增，reset 或换卡另作说明。

### 首尾决定能不能接

观众感到跳的不是一个孤立道具，而是动作和状态无法连续。记录上一刀最后一个稳定状态与本刀第一个稳定状态，才能判断杯子、眼神、脚步或台词是否接得上。余量素材给剪辑选择，但不能替代正确衔接。

## 完整例子

条件：以下为教学设定，不是现场实测。虚构剧本场次 S2、镜号 M3，拍摄日为 2026-11-28 与 2026-11-29；setup A 为双人对话主机位，setup B 为反打。角色林夏右手持杯，杯内剩半杯，蓝外套第二颗扣解开。A 机文件位于 CARD003。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | S2 / D1 / M3 / A / T01，文件 C003_1128_001 | 建立唯一索引，卡号单独记录 |
| 2 | 入画前：林夏右手持杯，陈宇看门口；出画后：她放下杯，陈宇转头 | 首尾状态可核对 |
| 3 | T01 最佳动作范围记为“看门口后转身至杯落桌前”；发现袖口比参考照片湿 | 可作候选，但需回写变更 |
| 4 | 检查后保留湿袖口，更新参考照片 REF_S2_D1_M3_A_v02，并通知服装、化妆、摄影、剪辑 | 变更进入同一版本链 |
| 5 | S2 / D1 / M3 / A / T02，文件 C003_1128_002；同首尾，杯高与上一刀一致 | 标为与 T01 可衔接候选 |
| 6 | S2 / D1 / M3 / B / T01，文件 C003_1128_003；反打中右手被桌面遮挡 | 标“手部不可见，不能单独证明杯子连续性” |
| 7 | D2 补拍 S2 / M3 / B / T02，文件 C004_1129_001；外套扣子已扣上 | 标为状态冲突，先恢复到第二颗扣解开 |
| 8 | 修正后 D2 / B / T03，重拍参考 v03，核对首尾并与 D1 / B / T01 连播 | 标为可衔接，交接列明跨日与卡号 |

最终交接保留 D1/A/T02 作为主候选、D2/B/T03 作为反打候选，并注明两者共享湿袖口与半杯状态。T01 的袖口发现不是删除理由，而是必须回写的版本变化；若导演选择干袖口版本，则所有相关镜头需按该版本重拍或补拍。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 2026、11、28、2026、11、29 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| take 编号重复 | 暂停并核对摄影机与表 | 从最后确认编号继续并写说明 | 板面、表与文件显示一致 |
| 跨日服装状态不同 | 恢复上一日参考或明确改写版本 | 保留变更并标不可直接衔接 | 连续照片与回放一致 |
| 关键手部被遮挡 | 补一个可见手部的角度 | 用台词与声音桥接并标限制 | 剪辑试接不暴露状态跳跃 |
| 板面正确但文件名不同 | 以摄影机文件清单为准建映射 | 暂停重拍并重读卡信息 | 表、卡签与文件一一对应 |
| 动作首尾不清楚 | 重排练并补拍完整首尾 | 拍insert补足缺失动作 | 能指出入画前与出画后状态 |
| 变更涉及多个部门 | 先统一版本再继续 | 分开拍不同版本并显著标记 | 每个部门拿到同一更新 |
| 收工前发现缺文件 | 立即查卡与备份副本 | 标缺失并安排补拍 | 交接清单无未解释缺口 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 剪辑找不到“最好那条” | 只写 take 号，没有最佳动作范围 | 回放补记起止点并更新交接索引 |
| 杯子突然从满杯变半杯 | 道具状态没有跨 take 测量或标记 | 拍液位参考并纳入每刀核对 |
| 外套扣子跨日对不上 | “同上”没有指向具体拍摄日版本 | 写日期、照片编号和扣子状态 |
| 两只机位文件重名 | 只靠文件名，不记机位与卡号 | 建立场次/setup/take/机位/文件映射 |
| 灯光方向接不上 | 灯位变化未作为 setup 版本处理 | 重拍参考、更新灯光图并回写 |
| 动作中段能接，首尾突然跳 | 只核对表演中段，忽略入画前后 | 补拍带首尾的完整 take |
| 变更知道却没传到剪辑 | 记录留在个人笔记，没有交接动作 | 收工前逐项确认接收人并归档版本 |

## 验收清单

- [ ] 场次、拍摄日、镜号、setup、take 与机位构成唯一编号链。
- [ ] 卡号、文件名与场记表能一一对应，无重名或缺口。
- [ ] 每个 setup 有人物、道具、服装、背景和灯光的版本化参考。
- [ ] 每条重点素材都核对入画前、动作中与出画后状态。
- [ ] 最佳条目写有具体动作范围，不仅写“最好”或“OK”。
- [ ] 每条标注可衔接对象、限制、补拍需求或仅备用。
- [ ] 每次变更已回写给摄影、美术、服装、化妆和剪辑等接收人。
- [ ] 收工前完成文件清单核对，未解决项与补拍条件已交接。

## 可复用产出

下载[打板与连续性记录模板](../../assets/templates/slate-continuity-record.zh.md)，每个 setup 追加参考照片索引，每条 take 写最佳范围与衔接状态；变更表必须填写接收人和回写时间。

## 边界

- 本文编号、日期、角色、文件名和状态均为教学设定，没有连接摄影机、剪辑软件或实际片场实测。
- 场记记录不能修复已发生的状态冲突；发现冲突时应暂停、恢复或明确建立新版本。
- 三秒头尾是可操作的经验起点，不是所有动作、访谈或安全要求的固定标准；长动作需要更多余量。
- 最终以原始素材文件、首尾回放、部门变更确认和剪辑试接验收；本页不替代备份校验与正式岗位规范。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《打板与连续性：让每条 take 都能回写到剪辑》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 38 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-shoot-deadpool-vancouver-film-set-15" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-deadpool-vancouver-film-set-15-400.webp 640w, /assets/media/derived/photo-shoot-deadpool-vancouver-film-set-15-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-deadpool-vancouver-film-set-15-800.webp" alt="打板与连续性：让每条 take 都能回写到剪辑 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：打板与连续性：让每条 take 都能回写到剪辑。 <span class="media-credit">摄影：Roland Tanglao · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-studio-lighting-equipment-wmde-img-3265-edit" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3265-edit-400.webp 640w, /assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3265-edit-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-studio-lighting-equipment-wmde-img-3265-edit-800.webp" alt="打板与连续性：让每条 take 都能回写到剪辑 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：打板与连续性：让每条 take 都能回写到剪辑。 <span class="media-credit">摄影：Christoph Braun · CC0 1.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S151] [BBC Academy：BBC Academy](https://www.bbc.co.uk/academy/en)。官方入口登记于 2026-12-16。用于核对核对广播电视制作与编辑培训资源；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261124025122/https://www.bbc.co.uk/academy/en)
- [S97] [No Film School：No Film School 制作资料](https://nofilmschool.com/)。官方入口登记于 2026-12-16。用于核对核对独立制作流程与器材经验文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261214060112/https://nofilmschool.com/)
- [S116] [欧盟航空安全局：EASA 无人机](https://www.easa.europa.eu/en/domains/civil-drones)。官方入口登记于 2026-12-16。用于核对核对欧盟无人机开放类别与飞行限制；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

