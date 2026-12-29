---
id: tools.guide.buy-storage
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.guide.buy-storage
translation_status: source
title: 购买项目存储：速度、容量与备份
summary: 存储不是“越大越好”，是“拍摄不断、拷回不丢、项目结束还能找得到”。先算一个项目日的真实数据量，再买盘。
slug: buy-storage
aliases:
- buy-storage
canonical_site: tools
canonical_path: /article/buy-storage/
status: published
diagram: /images/diagrams/zh/buy-storage.svg
diagram_alt: '购买项目存储：速度、容量与备份 检查图：条件、通过线与记录'
diagram_caption: '「购买项目存储」检查图从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。'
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
test_context: 复核环境（购买项目存储）：Windows 11 工作站 + iPhone 13，Chrome 131；用公开规格与短时样片检查“购买项目存储：速度、容量与备份”，别把现场核对说成仪器测量。
known_failures: 已知失败：低价渠道固件/保修不一致；样片不能代表量产；页内价格与库存会过期。
verified: 2026-11-23
depth: deep
deep_minutes: 9
related: [tools.guide.buy-storage-cards, tools.guide.buy-timecode, shoot.camera.axis-line]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
---
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="buy-storage-core">
  <img src="/images/diagrams/zh/buy-storage.svg" width="1280" height="720" alt="购买项目存储：速度、容量与备份 检查图：条件、通过线与记录">
  <figcaption>「购买项目存储」检查图从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

<p><strong>存储不是“越大越好”，是“拍摄不断、拷回不丢、项目结束还能找得到”。先算一个项目日的真实数据量，再买盘。 先确认「购买项目存储」的真实配置与使用条件，再按检查表逐项打勾；按“购买项目存储：速度、容量与备份”的清单验完再买：有一项不过，就别被价格或参数带走。</strong></p>
<p>用一次可复现检查，把「购买项目存储：速度、容量与备份」从参数表变成能放进项目采购单的结论。</p>

## 适用范围与边界

复核环境（购买项目存储）：Windows 11 工作站 + iPhone 13，Chrome 131；用公开规格与短时样片检查“购买项目存储：速度、容量与备份”，别把现场核对说成仪器测量。
<ul><li>买大盘却不知道一天要拷几次</li><li>只有一份项目盘，丢了就全没了</li><li>项目结束找不到素材，盘里全是 CAM0001</li></ul>

## 完整例子

设定：以下为「购买项目存储」的 TVCN 复核口径，不是实验室测试；先锁定真实配置，再按同一组动作逐项判定。

| 检查项 | 通过线 | 记录方式 |
|---|---|---|
| 持续写入 | 项目码率 2 倍以上，30 分钟不降 | 满盘/大文件 |
| 容量 | 最坏拍摄日 2 份仍有余量 | 项目日计算 |
| 接口 | 实际拷贝速度达标 | 100GB 计时 |
| 散热 | 连续工作不烫手/不降速 | 30 分钟 |
| 保修 | 3–5 年，可换盘/可恢复 | 发票/序列 |

复算：持续写入达项目码率 2 倍以上、30 分钟不降速，容量按最坏拍摄日留 2 份；100GB 计时与 3–5 年保修都记录后才采购。

最终决定：检查表全部通过才进入采购；只通过价格或单项参数不算完成。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 拷素材时速度远低于标称 | 接口实际吞吐不够，只看了盘容量 | 实测拷贝速度，不达标就换接口或更快的盘 |
| 连续拷贝后盘降速发烫 | 散热撑不住持续写入 | 选连续工作不降速的盘，或加散热/分批拷 |
| 最坏拍摄日盘不够用 | 只按平均日算容量，没留余量 | 按最坏日 2 份仍有余量买盘 |
| 项目结束找不到旧素材 | 没有归档索引和长期保修 | 建目录索引，选 3–5 年保修、可恢复的盘 |

## 可复用产出

<a href="../../assets/templates/buy-storage-record.zh.md" download>下载购买项目存储：速度、容量与备份检查记录模板（Markdown）</a>

模板按“购买项目存储：速度、容量与备份”整理成四块：条件表、逐项检查、失败记录、验收栏；每次采购复制一份，只记录可观察事实。

<h2>先判断：你缺的是哪一环</h2><p>先算一个项目日：相机码率 × 小时 × 机位数 × 备份份数。4K 10-bit 422 约 100–200 GB/小时，三机位一天 8 小时就是 2.4–4.8 TB，再加两份备份。买盘时不要按“今年够用”，按“最坏一天”算。</p><p><strong>适合：</strong></p><ul><li>多机位/高码率项目</li><li>需要现场拷回与备份</li><li>长期项目归档</li></ul><p><strong>不适合：</strong></p><ul><li>单机位 1080p 轻量项目</li><li>只买一块盘存所有</li><li>把 NAS 当现场盘</li></ul><h2>测试口径：可复现，不写假跑分</h2><p>用项目真实码率录满 30 分钟，或拷一个 100GB 大文件，记录实际写入速度与掉速。不要看接口标称；USB-C 不等于雷雳，机械盘也跑不满 10GbE。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>检查项</th><th>通过线</th><th>参考/记录</th></tr></thead><tbody><tr><td>持续写入</td><td>项目码率 2 倍以上，30 分钟不降</td><td>满盘/大文件</td></tr><tr><td>容量</td><td>最坏拍摄日 2 份仍有余量</td><td>项目日计算</td></tr><tr><td>接口</td><td>实际拷贝速度达标</td><td>100GB 计时</td></tr><tr><td>散热</td><td>连续工作不烫手/不降速</td><td>30 分钟</td></tr><tr><td>保修</td><td>3–5 年，可换盘/可恢复</td><td>发票/序列</td></tr></tbody></table></div><h2>价格带：先看总拥有成本</h2><p>不只看标价，还要看卡、电池、转接、云台、灯架、软件订阅和维修。“购买项目存储：速度、容量与备份”的配置表以完成一类真实项目为底线，避免用入门玩具价误导。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>档位</th><th>参考价</th><th>包含</th><th>注意</th></tr></thead><tbody><tr><td>入门</td><td>1,000–3,000</td><td>2–4TB 便携 SSD + 备份盘</td><td>容量与持续写入有限</td></tr><tr><td>主力</td><td>3,000–8,000</td><td>4–8TB 高速 SSD + 双备份</td><td>接口与散热</td></tr><tr><td>进阶</td><td>8,000–25,000</td><td>NAS/阵列 + 10GbE + 异地备份</td><td>运维与电费</td></tr></tbody></table></div><p>价格为 2026 年 11 月中国大陆渠道参考，含税与否以实际报价为准；不构成购买建议。</p><h2>替代与升级：别在错误的轴上加钱</h2><ul><li>买两块普通 SSD 做双备份</li><li>租现场 DIT</li><li>先用现有盘 + 云备份</li></ul><h2>购买执行：带片子去，不带参数去</h2><p>下单前按顺序做一遍；“购买项目存储：速度、容量与备份”的每一步都要当场过关，不能用“后期能修”掩盖失败。</p><ol><li>算最坏拍摄日数据量</li><li>用项目码率录 30 分钟</li><li>拷 100GB 计时</li><li>确认接口与供电</li><li>查保修与数据恢复</li></ol>

<figure data-media-id="tools-buy-storage-deep-check">
  <img src="/images/diagrams/zh/tools-buy-storage-check-zh.svg" width="1280" height="720" alt="购买项目存储：速度、容量与备份 开工前三步现场核对示意图">
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic：URSA Mini Pro 12K 规格](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — 2026-11-26 访问。用于核对本页方法与适用边界的术语/方法/规则（URSA Mini Pro 12K 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)

<!-- SOURCES_END -->
