---
id: tools.guide.buy-storage-cards
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.guide.buy-storage-cards
translation_status: source
title: 购买存储卡：VPG、持续写入与发热
summary: 卡的标称读取速度没有意义，持续写入才决定会不会丢帧。先看相机要求的最小持续写入，再买高一档的卡，并至少两张轮换。
slug: buy-storage-cards
aliases:
- buy-storage-cards
canonical_site: tools
canonical_path: /article/buy-storage-cards/
status: published
diagram: /images/diagrams/zh/buy-storage-cards.svg
diagram_alt: '购买存储卡：VPG、持续写入与发热 检查图：条件、通过线与记录'
diagram_caption: '「购买存储卡」检查图从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: handbook
format: guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S70
- S29
- S57
test_context: 复核环境（购买存储卡）：Windows 11 工作站 + iPhone 13，Chrome 131；用公开规格与短时样片检查“购买存储卡：VPG、持续写入与发热”，别把现场核对说成仪器测量。
known_failures: 已知失败：低价渠道固件/保修不一致；样片不能代表量产；页内价格与库存会过期。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-timecode, tools.guide.buy-tripod, shoot.camera.axis-line]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
---
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="buy-storage-cards-core">
  <img src="/images/diagrams/zh/buy-storage-cards.svg" width="1280" height="720" alt="购买存储卡：VPG、持续写入与发热 检查图：条件、通过线与记录">
  <figcaption>「购买存储卡」检查图从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>卡的标称读取速度没有意义，持续写入才决定会不会丢帧。先看相机要求的最小持续写入，再买高一档的卡，并至少两张轮换。 先确认「购买存储卡」的真实配置与使用条件，再按检查表逐项打勾；“购买存储卡：VPG、持续写入与发热”只要有一项不过，就别被低价或漂亮参数说服下单。</strong></p>
<p>用一次可复现检查，把「购买存储卡：VPG、持续写入与发热」从参数表变成能放进项目采购单的结论。</p>

## 适用范围与边界

复核环境（购买存储卡）：Windows 11 工作站 + iPhone 13，Chrome 131；用公开规格与短时样片检查“购买存储卡：VPG、持续写入与发热”，别把现场核对说成仪器测量。
<ul><li>只看标称读取，4K 录制中途掉帧</li><li>一张卡连拍到满，升温后写入掉到规格以下</li><li>低价渠道卡标称 VPG60，实际量产批次不达标</li></ul>

## 完整例子

设定：以下为「购买存储卡」的 TVCN 复核口径，不是实验室测试；先锁定真实配置，再按同一组动作逐项判定。

| 检查项 | 通过线 | 记录方式 |
|---|---|---|
| VPG | 达到相机要求的最低等级 | 说明书/卡标 |
| 持续写入 | 满卡录制不丢帧 | 最高码率 |
| 容量 | 单机位 1–2 小时 | 码率/卡量 |
| 发热 | 30 分钟不报警/不烫手 | 连续录制 |
| 恢复 | 有恢复服务/保修 | 序列/发票 |

复算：容量够单机位 1–2 小时，30 分钟连续录制不报警；5 项检查全过才进入采购。

最终决定：检查表全部通过才进入采购；只通过价格或单项参数不算完成。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 高码率录制中途掉帧 | 持续写入不够，标称读取速度没意义 | 按相机要求买高一档 VPG 卡，满卡录制复测不丢帧 |
| 连录半小时后卡发烫报警 | 卡的散热撑不住目标码率 | 换散热更好的卡或降码率，30 分钟复测不烫手 |
| 只有一张卡，卡满就停拍 | 没留轮换卡和备份 | 至少两张轮换，按单机位 1–2 小时算容量 |
| 卡坏了素材找不回 | 没看恢复服务与保修 | 选有恢复服务/保修的品牌，重要素材及时备份 |

## 可复用产出

<a href="../../assets/templates/buy-storage-cards-record.zh.md" download>下载购买存储卡：VPG、持续写入与发热检查记录模板（Markdown）</a>

围绕“购买存储卡：VPG、持续写入与发热”的模板把条件、检查、失败记录与验收四栏放在一起；每次采购复制一份，只记录可观察事实。

<h2>先判断：你缺的是哪一环</h2><p>先查相机说明书要求的最低卡等级和码率，不要用“能拍 8K”当唯一标准。CFexpress Type B 适合高码率，SD UHS-II 适合 4K 10-bit 但持续写入参差；V90 比 V60 稳，但先确认相机能吃到。</p><p><strong>适合：</strong></p><ul><li>高码率 4K/6K/8K</li><li>多机位/长录制</li><li>需要快速拷回</li></ul><p><strong>不适合：</strong></p><ul><li>只拍 1080p 轻量</li><li>相机只支持 UHS-I</li><li>把一张卡当唯一备份</li></ul><h2>测试口径：可复现，不写假跑分</h2><p>用项目最高码率录满一张卡，回放看是否丢帧/报错；连续录 30 分钟摸卡温；再拷回 100GB 计时。不要用短片段判断，发热问题通常在 20 分钟后出现。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>检查项</th><th>通过线</th><th>参考/记录</th></tr></thead><tbody><tr><td>VPG</td><td>达到相机要求的最低等级</td><td>说明书/卡标</td></tr><tr><td>持续写入</td><td>满卡录制不丢帧</td><td>最高码率</td></tr><tr><td>容量</td><td>单机位 1–2 小时</td><td>码率/卡量</td></tr><tr><td>发热</td><td>30 分钟不报警/不烫手</td><td>连续录制</td></tr><tr><td>恢复</td><td>有恢复服务/保修</td><td>序列/发票</td></tr></tbody></table></div><h2>价格带：先看总拥有成本</h2><p>不只看标价，还要看卡、电池、转接、云台、灯架、软件订阅和维修。“购买存储卡：VPG、持续写入与发热”按“能完成一类真实项目”的最低配置分档，不按入门玩具价估算。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>档位</th><th>参考价</th><th>包含</th><th>注意</th></tr></thead><tbody><tr><td>入门</td><td>300–800</td><td>128GB V60/V90 SD</td><td>高码率可能不够</td></tr><tr><td>主力</td><td>800–2,500</td><td>256–512GB CFexpress B / V90</td><td>读卡器另算</td></tr><tr><td>进阶</td><td>2,500–6,000</td><td>1TB CFexpress/专业卡</td><td>相机兼容性</td></tr></tbody></table></div><p>价格为 2026 年 11 月中国大陆渠道参考，含税与否以实际报价为准；不构成购买建议。</p><h2>替代与升级：别在错误的轴上加钱</h2><ul><li>两张 128GB 轮换</li><li>租高速卡拍高码率</li><li>外录 SSD 替代部分卡</li></ul><h2>购买执行：带片子去，不带参数去</h2><p>下单前按顺序做一遍；“购买存储卡：VPG、持续写入与发热”任何一步失败都先返工，别拿“后期能修”来说服自己。</p><ol><li>查相机最低卡等级</li><li>最高码率录满卡</li><li>连续 30 分钟摸温度</li><li>100GB 拷回计时</li><li>确认读卡器与保修</li></ol>

<figure data-media-id="tools-buy-storage-cards-deep-check">
  <img src="/images/diagrams/zh/tools-buy-storage-cards-check-zh.svg" width="1280" height="720" alt="购买存储卡：VPG、持续写入与发热 开工前三步现场核对示意图">
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic：URSA Mini Pro 12K 规格](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（URSA Mini Pro 12K 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)

<!-- SOURCES_END -->
