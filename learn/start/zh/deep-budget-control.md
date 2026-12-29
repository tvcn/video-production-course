---
id: main.deep-budget-control
site: main
type: article
lang: zh
route_role: core
translation_key: main.deep-budget-control
translation_status: source
title: '预算控制：报价、预留与超支'
summary: '预算不是总价，是每一步谁承担变量；把报价、预留和变更单分开，超支才有位置可查。'
slug: deep-budget-control
aliases:
- deep-budget-control
canonical_site: main
canonical_path: /article/deep-budget-control/
status: published
diagram: /images/diagrams/zh/deep-budget-control.svg
diagram_alt: '看“报价、预留、回款”三道闸是否分开；只要其中一道被总价吞掉，超支就会跑到看不见的地方。'
diagram_caption: '看“报价、预留、回款”三道闸是否分开；只要其中一道被总价吞掉，超支就会跑到看不见的地方。'
difficulty: intermediate
stage: deep-guide
format: handbook
depth: deep
deep_minutes: 8
authors:
- TVCN 编辑部
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [main.method.method-budget-overrun, main.path.path-producing, tools.producing.budget-map]
verified: 2026-11-26
source_kind: sourced
sources:
- S38
- S41
content_type: practical-guide
formats: []
stages: ["initiation"]
---
<p>预算失控很少是因为某一项特别贵，而是因为报价时把变量写成了一个总价。拍摄第三天客户加一个外景，钱从后期挪；后期不够，再从利润里补。等发现时，已经没人记得最初那笔钱对应什么。</p>
<!-- DIAGRAM_START -->
<h2 id="diagram">图解</h2>
<figure class="diagram" data-media-id="deep-budget-control-core">
  <img src="/images/diagrams/zh/deep-budget-control.svg" alt="看“报价、预留、回款”三道闸是否分开；只要其中一道被总价吞掉，超支就会跑到看不见的地方。">
  <figcaption>看“报价、预留、回款”三道闸是否分开；只要其中一道被总价吞掉，超支就会跑到看不见的地方。</figcaption>
</figure>

<figure class="article-diagram" data-media-id="method-budget-overrun-core">
  <img src="/images/diagrams/zh/method-budget-overrun.svg" width="1280" height="720" alt="预算控制与超支处置表的对照示意图。">
  <figcaption>对照<a href="https://tvcn.org/article/method-budget-overrun/">预算超了</a>的处置表：看“超支先动哪一项”，再回本页核报价、预留与超支三格；只写“控制成本”无法执行。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>预算不是总价，是每一步谁承担变量；把报价、预留和变更单分开，超支才有位置可查。</strong></p>

## 适用范围与边界

<p>这套方法适合有变更、有多个交付物的定制项目，不适合平台比价的标准品，也不替代合同、税务和保险。客户预算完全固定时，先减范围，不要减预留；范围不能减，就明确写“变更另计”。</p>

## 操作步骤

<ol><li>把预算拆成四块：可控成本、变量单价、风险预留、管理费；四块分别列，不合成一个总价。</li><li>给每个变量写单价：加一个外景 8,000、加一个版本 2,000、演员改期 3,000；写“包含/不包含”。</li><li>预留先按 15% 算，再倒推能拍几天；预留不是利润，不到结束不动。</li><li>收款按里程碑：签约 30%、开机 30%、粗剪 25%、交付 15%；每个节点绑定一个可验收物。</li><li>任何新增都走一张变更单：改什么、加多少钱、延几天、谁批准；口头确认不算。</li></ol>

## 失败与修复

<ul><li><strong>用总价包死：</strong>客户觉得省事，团队觉得专业；第一次变更就变成“帮个忙”，第二次就变成白做。</li><li><strong>把预留当利润：</strong>排期时把 15% 花掉，真正变更时只能借后期的时间。</li><li><strong>先拍后补合同：</strong>现场已经拍了，客户说“这个不包含”，团队没有证据，只能让。</li></ul>

## 可复用产出

<a href="../../assets/templates/deep-budget-control-record.zh.md" download>下载预算控制：报价、预留与超支工作记录模板（Markdown）</a>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | 变量没有单价：演员改期、加外景、加版本，报价单上没有对应数字，只能“到时候再说”。 | 通过/不通过，记日期 |
| 检查 2 | 预留低于 10%：不是利润薄，是没有给变更留位置；第一次变更就会吃掉后期。 | 通过/不通过，记日期 |
| 检查 3 | 收款节点和交付节点错位：片子交完才收 70%，客户改到第三版时，团队已经没有谈判筹码。 | 通过/不通过，记日期 |
| 检查 4 | 报价单上每个变量都有单价，且写清包含/不包含。 | 通过/不通过，记日期 |
| 检查 5 | 风险预留不低于 15%，且在排期里没有被花掉。 | 通过/不通过，记日期 |
| 检查 6 | 至少有 3 个收款里程碑，每个都绑定一个可验收物。 | 通过/不通过，记日期 |
| 检查 7 | 最近一次变更有一张签过字的变更单。 | 通过/不通过，记日期 |

## 深读
<p><strong>约 8 分钟。</strong> 下面把「预算控制」放进两个不同条件，再看一个反例和一个可复用模型；不是重复前文，而是决定什么时候该换做法。</p>
### 条件 A：客户预算固定
<p>预算固定时，不要在同一张报价单上“挤”出预留，而是先把范围分三层：必须拍、可以减、可以加。必须拍的部分先锁成本；可以减的部分写成选项；可以加的部分单独报价。这样客户砍价时砍的是选项，不是团队的预留。</p><p>排期也要跟着分层：必须拍的部分先占满拍摄日，选项部分放在机动半天。机动半天不是空着，是用来接变更；没有变更就补 B-roll，不要提前塞满。</p>
### 条件 B：开放式预算
<p>预算开放时，风险不是钱不够，是范围无限扩张。报价单要加“范围上限”：多少个场景、多少个版本、多少拍摄日；超过上限自动触发变更单，而不是继续“做好一点”。同时把管理费单列，让客户看见协调本身也是成本。</p><p>开放式项目最容易在后期超支：每个部门都说“再加一点更好”。制片要设一个“停止点”：粗剪看完当天，所有人只能提三类问题——信息缺失、结构错误、技术故障；审美偏好进入下一版预算。</p>
### 反例：预留 15% 仍然超支
<p>一个项目留了 15%，还是超了 2 万。查下来不是预留太少，而是预留被当成“可花预算”：导演用 8,000 加了一个镜头，客户用 7,000 加了一个版本，两笔都从预留走，没人记录。到第三次变更时，预留已经空了。</p><p>修法不是把预留提到 25%，而是给预留加一道门：任何从预留支出的变更，都必须同时写“这笔钱原本留给什么风险”。如果写不出，就不批。预留不是池子，是保险；保险不能随便理赔。</p>
### 可复用模型
<p><strong>报价 = 可控成本 + 变量单价 × 预估次数 + 风险预留 + 管理费。</strong> 可控成本是拍不拍都要花的钱；变量单价是客户一改就增加的钱；风险预留是给未知的；管理费是协调、排期、沟通和收尾。四块分开放，客户砍价时知道砍的是哪一块，团队也知道哪一块不能动。</p><p>每月复盘一次：实际变更次数、平均变更金额、预留使用率。连续两个项目预留使用率超过 80%，说明报价结构需要改，不是团队不够努力。</p>
<!-- DEEP_DIVE_END -->

<figure class="article-photo" data-media-id="photo-main-recording-session-takes-place-with-camera-and-co" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-recording-session-takes-place-with-camera-and-co-400.webp 640w, /assets/media/derived/photo-main-recording-session-takes-place-with-camera-and-co-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-recording-session-takes-place-with-camera-and-co-800.webp" alt="预算控制：报价、预留与超支 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：预算控制：报价、预留与超支。 <span class="media-credit">摄影：Shixart1985 · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S38] [国家税务总局：税收政策文件](https://www.chinatax.gov.cn/chinatax/n810341/n810755/index.html) — 2026-11-26 访问。用于核对“判断”一节的术语、方法或规则；不核对本页由经验得出的数字、型号与现场结论，也不替代测试或合同。
- [S41] [美国编剧工会：电影与电视基础协议](https://www.wga.org/contracts/contracts/mba) — 2026-11-26 访问。用于核对“边界”一节的术语、方法或规则；不核对本页由经验得出的数字、型号与现场结论，也不替代测试或合同。

<!-- SOURCES_END -->
