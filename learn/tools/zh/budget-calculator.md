---
id: tools.calculator.budget-calculator
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.budget-calculator
translation_status: source
title: 预算计算器：四块怎么分
summary: "把制作费分为拍摄执行、后期、器材与场地、中央预备四块；先按 50/25/15/10% 试算，再用真实报价核对，避免缓冲重复计提和静默超支。"
slug: budget-calculator
aliases:
- budget-calculator
canonical_site: tools
canonical_path: /article/budget-calculator/
status: published
diagram: /images/diagrams/zh/budget-calculator.svg
diagram_alt: "假设总预算 20000 元按拍摄执行 50%、后期 25%、器材与场地 15%、中央预备 10% 分配，超支先调整范围再审批调用预备金"
diagram_caption: "看四块金额与右侧决策：四块只留一次中央预备；拍摄或后期超支时先减范围，确需调用预备金必须审批并记录。图中为 TVCN 原创流程示意，不是实拍。"
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S132, S97, S144]
related: [tools.producing.budget-contingency, tools.producing.budget-map, shoot.camera.axis-line]
source_kind: sourced
known_failures: "比例可能不符合真实报价结构；税费、汇率、现金流、押金与变更审批未纳入计算；示例不能当作市场报价或结算结果。"
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="budget-calculator-core">
  <img src="/images/diagrams/zh/budget-calculator.svg" width="1280" height="720" alt="假设总预算 20000 元按拍摄执行 50%、后期 25%、器材与场地 15%、中央预备 10% 分配，超支先调整范围再审批调用预备金">
  <figcaption>看四块金额与右侧决策：四块只留一次中央预备；拍摄或后期超支时先减范围，确需调用预备金必须审批并记录。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-budget-calculator-deep-check">
  <img src="/images/diagrams/zh/tools-budget-calculator-check-zh.svg" width="1280" height="720" alt="预算计算器：四块怎么分 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：写清总额口径；用 50/25/15/10% 生。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

先用拍摄执行 50%、后期 25%、器材与场地 15%、中央预备 10% 做一版可讨论的分配，再用人员日薪、租赁报价、场地费和后期工作量替换百分比。预备金是风险预算，不是利润，也不需要再给四块各留一次 10%。

以假设总预算 20,000 元为例，四块分别为 10,000、5,000、3,000、2,000 元。某块预计超支时，先减范围或换方案；必须动用预备金时，先审批、再登记，最后更新四块余额。

### 四块怎么分

| 预算块 | 起始比例 | 覆盖内容 | 起始金额：假设 20,000 元 |
|---|---:|---|---:|
| 拍摄执行 | 50% | 导演、摄影、录音、助理、拍摄日交通与餐费 | 10,000 元 |
| 后期 | 25% | 剪辑、调色、混音、字幕、约定的修改轮次 | 5,000 元 |
| 器材与场地 | 15% | 租赁、保险、运输、场地、许可与必要耗材 | 3,000 元 |
| 中央预备 | 10% | 改期、补拍、不可预见超时与已批准变更 | 2,000 元 |

比例只是报价起点，不是行业均价。先把总额与是否含税写清，再谈比例；否则四块金额看起来精确，实际比较的不是同一口径。计算器中输入 50/25/15/10 可复现下面的起始分配；真实项目再按报价调整。

<!-- CALCULATOR -->

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 预算总额与币种、是否含税 | 客户书面 brief、报价单和合同 | 拿含税总额与不含税报价直接比较 |
| 拍摄天数、人员与工种 | 拍摄通告、镜头量和人员方案 | 只写一个拍摄费总数，看不到人天 |
| 器材、场地与保险报价 | 供应商书面报价和有效期 | 只算日租，漏运输、保险、押金或超时 |
| 成片时长与修改轮次 | 交付清单、客户确认的后期范围 | 按分钟报价却不包含字幕、调色或第二版修改 |
| 预备金审批规则 | 项目预算第一页、批准人与额度 | 预备金被当成随时可花的零钱 |

适合小型商业片、访谈、产品短片和活动片的早期估算。长片、大型广告、多国制作、票房分成和复杂融资需要单独模型；本页不代替现金流、税务或法律计算。

## 怎么做

1. 写清总额口径：币种、含税与否、支付节点、不可报销项和是否包含预备金。
2. 用 50/25/15/10% 生成起始四块，并把每块拆成可报价的行项目。
3. 用真实报价替换比例：人按人天，器材与场地按天数，后期按交付物和修改轮次。
4. 每天更新已发生、已承诺和预计支出；比较“完工预测”与预算块，不等发票到齐才看超支。
5. 超支先在同一块内减范围或换方案；跨块调用预备金必须审批，并保留变更记录。

### 先算人，再算设备

**人员 = Σ（日薪 × 人数 × 天数）+ 交通 + 餐费 + 已确认加班**

**后期 = 剪辑人天 × 日薪 + 调色 + 混音 + 字幕 + 修改轮次**

**器材与场地 = Σ（日租 × 天数）+ 保险 + 运输 + 场地 + 许可 + 超时预备项**

先算人，是因为拍摄日数和工种通常决定项目能否执行；设备可以在满足镜头需求后比较租、借或简化。不要用压低人员或安全项的方式，把一个本来拍不完的计划凑成预算。

完工预测 = 已发生支出 + 已承诺未付支出 + 尚未发生但预计要付的支出。比较时用完工预测，不用只统计已经付掉的钱。

## 完整例子

条件：假设两日产品短片，总预算 20,000 元，已含拟讨论的税费口径；所有单价、项目与读数均为演示，不是客户报价或市场均价。

### 现场

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 20,000 × 50% / 25% / 15% / 10% | 拍摄 10,000；后期 5,000；器材场地 3,000；预备 2,000 元 |
| 2 | 拍摄：摄影 2×2,000 + 导演 2×1,500 + 录音 2×1,000 + 助理 2×400 + 交通餐费 1,000 | 10,800 元，超块 800 元 |
| 3 | 后期：剪辑 3×1,000 + 调色 900 + 混音 700 + 两轮修改 1,200 | 5,800 元，超块 800 元 |
| 4 | 器材场地：相机 2×800 + 灯光 2×400 + 场地 2×300 | 3,000 元，与块上限一致 |
| 5 | 初始完工预测：10,800 + 5,800 + 3,000 | 19,600 元，比三块上限多 1,600 元 |
| 6 | 先减范围：交通餐费省 200；第二轮修改从收费改为包含一轮，省 600 | 节省 800 元，新预测 18,800 元 |
| 7 | 审批从中央预备调入拍摄 600、后期 200 | 预备余 1,200 元；变更已登记 |
| 8 | 新分配：10,600 + 5,200 + 3,000 + 1,200 | 20,000 元，总额闭合 |

最终决定：拍摄与后期的范围先缩减，再调用 800 元预备金，保留 1,200 元。若客户不同意减少修改轮次，就重新确认总预算或交付日期，不能把超支藏到器材块，也不能把预备金直接记成利润。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 人员报价已经超过拍摄块 | 先减人数、天数或镜头范围 | 增加总预算并重新签约 | 人天表和镜头清单同时减少 |
| 器材只差一点但会明显影响画面 | 保留关键器材，简化非上镜设备 | 租借或分阶段租赁 | 每个替代项写明对镜头的影响 |
| 后期要求增加一轮修改 | 写明新增人天与交付日期 | 从其他非关键项调剂并审批 | 修改轮次和变更金额进入记录 |
| 预计使用超过一半中央预备 | 重新确认范围、日期或总额 | 暂停新支出，升级批准 | 完工预测和预备余额重新计算 |
| 某供应商临时涨价 | 比较有效报价和替代供应商 | 动用已批准的预备额度 | 新报价、批准人和日期齐全 |
| 四块比例之和不是 100% | 先找出漏项或重复计提 | 明确未分配余额并升级确认 | 四块加未分配等于预算总额 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 四块都有 10% 缓冲，中央又留 10% | 同一风险被重复计提，可花金额被压低 | 只保留一次中央预备；块内缓冲改为具体行项目 |
| 拍摄看起来没超，完工时却突然不够 | 只统计已付款，没有已承诺和预计支出 | 每天更新完工预测，按块比较 |
| 器材报价低，结算却高 | 漏算运输、保险、超时、耗材或押金 | 向供应商索取全费用清单并注明押金是否可退 |
| 后期按分钟报完仍然超 | 修改轮次、字幕、调色和版本输出没有写进范围 | 按交付物列价，把轮次与超轮计价写清 |
| 预备金很快被花完 | 没有触发条件和批准额度，日常支出也从中支付 | 限定用途，设置批准人并每日记录余额 |
| 调账后总额变了 | 跨块移动被重复加总，或没有更新总额口径 | 保留一笔调入、一笔调出，四块与总额重新闭合 |

### 别踩

不要把四块合成一个总数；不要用“每块再留 10%”叠加中央预备；不要在未经批准时跨块借；不要把押金、可退保证金与成本混为一谈；不要在报价过期后继续使用旧金额。

## 验收清单

- [ ] 总额、币种、含税口径、支付节点与预备金是否包含在总额内已写清。
- [ ] 四块有起始比例，也有真实报价支持的行项目。
- [ ] 人员按人天、器材场地按天数、后期按交付物和修改轮次计算。
- [ ] 已发生、已承诺和预计支出每天更新，完工预测可复算。
- [ ] 超支先减范围；跨块调剂有审批、日期和变更记录。
- [ ] 中央预备只计提一次，用途与批准额度明确。
- [ ] 新分配之和等于预算总额，未分配余额为零或已解释。
- [ ] 示例金额没有被写成客户案例、市场均价或实测结果。

## 可复用产出

<a href="../../assets/templates/budget-calculator-record.zh.md" download>下载预算分配与变更记录模板（Markdown）</a>

模板包含总额口径、四块上限、行项目、完工预测、预备金审批、变更记录与结算核对。每个项目复制一份，每次调价新增一行，不覆盖原报价。

## 边界

- 50/25/15/10% 是起始分配方法，不保证适合每个项目，也不是行业统计或市场均价。
- 示例中的人天、单价、修改轮次和金额均为演示；本页没有客户项目或真实结算数据。
- 预备金不是利润。是否需要以及如何披露，必须按合同、财务和税务口径确认。
- 模型不自动处理汇率、税费、分期现金流、融资成本、票房分成或复杂赔偿；这些需要单独计算。
- 最终以双方签署的报价或合同、真实发票和变更单验收；计算器只用于估算和讨论。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《预算计算器：四块怎么分》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 39 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。





<figure class="article-photo" data-media-id="photo-tools-open-range-cows-grazing-in-the-ralston-valley-along" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-open-range-cows-grazing-in-the-ralston-valley-along-400.webp 640w, /assets/media/derived/photo-tools-open-range-cows-grazing-in-the-ralston-valley-along-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-open-range-cows-grazing-in-the-ralston-valley-along-800.webp" alt="预算计算器：四块怎么分 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：预算计算器：四块怎么分。 <span class="media-credit">摄影：Amelia Hollis · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-video-switcher" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-video-switcher-400.webp 640w, /assets/media/derived/photo-tools-video-switcher-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-video-switcher-800.webp" alt="预算计算器：四块怎么分 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：预算计算器：四块怎么分。 <span class="media-credit">摄影：Amuzujoe · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S132] [Adorama：Adorama Learning Center](https://www.adorama.com/alc/)。官方入口登记于 2026-12-16。用于核对核对摄影摄像教学与器材文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261214235949/https://www.adorama.com/alc/)
- [S97] [No Film School：No Film School 制作资料](https://nofilmschool.com/)。官方入口登记于 2026-12-16。用于核对核对独立制作流程与器材经验文章；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261214060112/https://nofilmschool.com/)
- [S144] [Tilta：Tilta 支持](https://tilta.com/support/)。官方入口登记于 2026-12-16。用于核对核对套件、供电与承重配件说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261013092425/https://tilta.com/support/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

