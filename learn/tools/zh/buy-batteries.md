---
id: tools.guide.buy-batteries
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.guide.buy-batteries
translation_status: source
title: 购买电池：容量、通信与安全
summary: 电池不是“能开机就行”。副厂电池可能不显示电量、突然掉电、胀包；拍一天项目，电池是安全件，不是省钱件。
slug: buy-batteries
aliases:
- buy-batteries
canonical_site: tools
canonical_path: /article/buy-batteries/
status: published
diagram: /images/diagrams/zh/buy-batteries.svg
diagram_alt: '购买电池：容量、通信与安全 检查图：条件、通过线与记录'
diagram_caption: '「购买电池」检查图从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: handbook
format: guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S23
- S29
test_context: 复核环境（购买电池）：Windows 11 工作站 + iPhone 13，Chrome 131；核对“购买电池：容量、通信与安全”用公开参数加短时样片，不追求实验室级仪器读数。
known_failures: 已知失败：低价渠道固件/保修不一致；样片不能代表量产；页内价格与库存会过期。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-camera-budget, tools.guide.buy-camera-cine, shoot.camera.axis-line]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="buy-batteries-core">
  <img src="/images/diagrams/zh/buy-batteries.svg" width="1280" height="720" alt="购买电池：容量、通信与安全 检查图：条件、通过线与记录">
  <figcaption>「购买电池」检查图从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>电池不是“能开机就行”。副厂电池可能不显示电量、突然掉电、胀包；拍一天项目，电池是安全件，不是省钱件。 先确认「购买电池」的真实配置与使用条件，再按检查表逐项打勾；选购时按“购买电池：容量、通信与安全”逐项过；任一项失败，价格与参数再好看也不下单。</strong></p>
<p>用一次可复现检查，把「购买电池：容量、通信与安全」从参数表变成能放进项目采购单的结论。</p>

## 适用范围与边界

复核环境（购买电池）：Windows 11 工作站 + iPhone 13，Chrome 131；核对“购买电池：容量、通信与安全”用公开参数加短时样片，不追求实验室级仪器读数。
<ul><li>只看标称容量，不算一天换电次数</li><li>副厂不显示电量或突然掉电，耽误拍摄</li><li>低价渠道无保修；样片电池不代表量产批次</li></ul>

## 完整例子

设定：以下为「购买电池」的 TVCN 复核口径，不是实验室测试；先锁定真实配置，再按同一组动作逐项判定。

| 检查项 | 通过线 | 记录方式 |
|---|---|---|
| 容量 | 实测达标称 80% | 连续录制 |
| 电压 | 负载下不骤跌 | 录制中读 |
| 通信 | 电量/温度正常显示 | 机内 |
| 充电 | 认证充电器，时间正常 | 充电记录 |
| 胀包 | 无鼓包/漏液/异味 | 外观/手感 |

复算：容量实测达称 80%，5 项检查全部通过才进入采购；只看价格或 1 项参数不算完成。

最终决定：检查表全部通过才进入采购；只通过价格或单项参数不算完成。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 机内电量跳变、到 20% 突然关机 | 副厂电池通信协议不匹配，或电芯一致性差 | 换原厂/认证电池，满电连录到关机复测续航 |
| 低温下续航腰斩、电压骤跌 | 锂电在低温内阻升高，标称容量不成立 | 保暖贴身备用，按 2.5 倍日耗多备电池 |
| 电池外壳鼓包、充电异常发烫 | 电芯老化或劣质 BMS，属安全风险 | 立即停用并按有害垃圾处理，不继续充放 |
| 便宜副厂标称容量高却录不满 | 只看了 Wh 数字，没实测负载下的有效容量 | 满电连录到关机，实测不足标称 80% 就换 |

## 可复用产出

<a href="../../assets/templates/buy-batteries-record.zh.md" download>下载购买电池：容量、通信与安全检查记录模板（Markdown）</a>

模板按“购买电池：容量、通信与安全”整理成四块：条件表、逐项检查、失败记录、验收栏；每次采购复制一份，只记录可观察事实。

<h2>先判断：你缺的是哪一环</h2><p>机身电池优先原厂或认证副厂；大容量 V-mount 要看电芯与 BMS，不只看 Wh。拍一天至少 2.5 倍预计耗电，极端温度要留余量。任何胀包、掉电、通信异常，立即停用。</p><p><strong>适合：</strong></p><ul><li>整日拍摄，需要可靠供电</li><li>寒冷/高温环境</li><li>多机位，需要统一电池</li></ul><p><strong>不适合：</strong></p><ul><li>只拍短片段</li><li>无认证的超低价副厂</li><li>已经胀包的旧电池</li></ul><h2>测试口径：可复现，不写假跑分</h2><p>满电装机身，连续录到自动关机，记录实际时长与标称差距；负载下看电压是否掉；机内看电量/温度是否正常；充电时摸温度，查是否胀包。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>检查项</th><th>通过线</th><th>参考/记录</th></tr></thead><tbody><tr><td>容量</td><td>实测达标称 80%</td><td>连续录制</td></tr><tr><td>电压</td><td>负载下不骤跌</td><td>录制中读</td></tr><tr><td>通信</td><td>电量/温度正常显示</td><td>机内</td></tr><tr><td>充电</td><td>认证充电器，时间正常</td><td>充电记录</td></tr><tr><td>胀包</td><td>无鼓包/漏液/异味</td><td>外观/手感</td></tr></tbody></table></div><h2>价格带：先看总拥有成本</h2><p>不只看标价，还要看卡、电池、转接、云台、灯架、软件订阅和维修。下面围绕“购买电池：容量、通信与安全”列的是能交付真实项目的最低档配置，不是玩具级报价。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>档位</th><th>参考价</th><th>包含</th><th>注意</th></tr></thead><tbody><tr><td>入门</td><td>150–400</td><td>认证副厂小电池</td><td>通信/寿命有限</td></tr><tr><td>主力</td><td>400–1,200</td><td>原厂/认证大容量</td><td>多块轮换</td></tr><tr><td>进阶</td><td>1,200–3,000</td><td>V-mount/专业 BMS</td><td>充电器与运输</td></tr></tbody></table></div><p>价格为 2026 年 11 月中国大陆渠道参考，含税与否以实际报价为准；不构成购买建议。</p><h2>替代与升级：别在错误的轴上加钱</h2><ul><li>租 V-mount 拍项目</li><li>假电池 + 市电</li><li>充电站 + 多块小电</li></ul><h2>购买执行：带片子去，不带参数去</h2><p>下单前按顺序做一遍；“购买电池：容量、通信与安全”的每一步都要当场过关，不能用“后期能修”掩盖失败。</p><ol><li>满电连续录制到关机</li><li>负载下读电压</li><li>机内看通信</li><li>充电摸温度/查胀包</li><li>算 2.5 倍日耗</li></ol>

<figure data-media-id="tools-buy-batteries-deep-check">
  <img src="/images/diagrams/zh/tools-buy-batteries-check-zh.svg" width="1280" height="720" alt="购买电池：容量、通信与安全 开工前三步现场核对示意图">
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
