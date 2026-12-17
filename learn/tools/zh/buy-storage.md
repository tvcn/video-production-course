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
diagram_caption: '从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。'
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
test_context: 复核环境：Windows 11 工作站 + iPhone 13，Chrome 131；机身/镜头按公开规格与短时样片核对，不做实验室仪器测量。
known_failures: 已知失败：低价渠道固件/保修不一致；样片不能代表量产；页内价格与库存会过期。
verified: 2026-11-23
depth: deep
deep_minutes: 9
related: [tools.guide.buy-storage-cards, tools.guide.buy-timecode, shoot.camera.axis-line]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="buy-storage-core">
  <img src="/images/diagrams/zh/buy-storage.svg" width="1280" height="720" alt="购买项目存储：速度、容量与备份 检查图：条件、通过线与记录">
  <figcaption>从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：用一次可复现检查，把「购买项目存储：速度、容量与备份」从参数表变成能放进项目采购单的结论。

结论：存储不是“越大越好”，是“拍摄不断、拷回不丢、项目结束还能找得到”。先算一个项目日的真实数据量，再买盘。 先确认真实配置与使用条件，再按检查表逐项打勾；任何一项不过，都不要因为标价或参数漂亮而下单。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 项目日数据量 | 本页结论：先算一个拍摄日的真实数据量 | 买大盘却不知道一天要拷几次 |
| 拷回与备份 | 本页检查表：双份拷贝、校验、第二地点 | 只有一份项目盘，丢了就全没了 |
| 归档可找 | 命名、目录、发票与保修 | 项目结束找不到素材，盘里全是 CAM0001 |
复核环境：Windows 11 工作站 + iPhone 13，Chrome 131；机身/镜头按公开规格与短时样片核对，不做实验室仪器测量。

## 完整例子

条件：TVCN 复核口径，不是实验室测试；先锁定真实配置，再按同一组动作逐项判定。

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

模板包含条件表、逐项检查、失败记录与验收栏；每次采购复制一份，只记录可观察事实。

<h2>先判断：你缺的是哪一环</h2><p>先算一个项目日：相机码率 × 小时 × 机位数 × 备份份数。4K 10-bit 422 约 100–200 GB/小时，三机位一天 8 小时就是 2.4–4.8 TB，再加两份备份。买盘时不要按“今年够用”，按“最坏一天”算。</p><p><strong>适合：</strong></p><ul><li>多机位/高码率项目</li><li>需要现场拷回与备份</li><li>长期项目归档</li></ul><p><strong>不适合：</strong></p><ul><li>单机位 1080p 轻量项目</li><li>只买一块盘存所有</li><li>把 NAS 当现场盘</li></ul><h2>测试口径：可复现，不写假跑分</h2><p>用项目真实码率录满 30 分钟，或拷一个 100GB 大文件，记录实际写入速度与掉速。不要看接口标称；USB-C 不等于雷雳，机械盘也跑不满 10GbE。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>检查项</th><th>通过线</th><th>参考/记录</th></tr></thead><tbody><tr><td>持续写入</td><td>项目码率 2 倍以上，30 分钟不降</td><td>满盘/大文件</td></tr><tr><td>容量</td><td>最坏拍摄日 2 份仍有余量</td><td>项目日计算</td></tr><tr><td>接口</td><td>实际拷贝速度达标</td><td>100GB 计时</td></tr><tr><td>散热</td><td>连续工作不烫手/不降速</td><td>30 分钟</td></tr><tr><td>保修</td><td>3–5 年，可换盘/可恢复</td><td>发票/序列</td></tr></tbody></table></div><h2>价格带：先看总拥有成本</h2><p>不只看标价，还要看卡、电池、转接、云台、灯架、软件订阅和维修。以下按“能完成一类真实项目”的最低配置分档，不是入门玩具价。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>档位</th><th>参考价</th><th>包含</th><th>注意</th></tr></thead><tbody><tr><td>入门</td><td>1,000–3,000</td><td>2–4TB 便携 SSD + 备份盘</td><td>容量与持续写入有限</td></tr><tr><td>主力</td><td>3,000–8,000</td><td>4–8TB 高速 SSD + 双备份</td><td>接口与散热</td></tr><tr><td>进阶</td><td>8,000–25,000</td><td>NAS/阵列 + 10GbE + 异地备份</td><td>运维与电费</td></tr></tbody></table></div><p>价格为 2026 年 11 月中国大陆渠道参考，含税与否以实际报价为准；不构成购买建议。</p><h2>替代与升级：别在错误的轴上加钱</h2><ul><li>买两块普通 SSD 做双备份</li><li>租现场 DIT</li><li>先用现有盘 + 云备份</li></ul><h2>购买执行：带片子去，不带参数去</h2><p>下单前按顺序做一遍；任何一步失败，都不要用“后期能修”说服自己。</p><ol><li>算最坏拍摄日数据量</li><li>用项目码率录 30 分钟</li><li>拷 100GB 计时</li><li>确认接口与供电</li><li>查保修与数据恢复</li></ol>

## 决策表

| 现场情况 | 优先选择 | 验证方式 |
|---|---|---|
| 预算有限、先完成当前项目 | 选「入门」档（1,000–3,000）：2–4TB 便携 SSD + 备份盘 | 按本页检查项实测；注意：容量与持续写入有限 |
| 要覆盖多数真实项目 | 选「主力」档（3,000–8,000）：4–8TB 高速 SSD + 双备份 | 按本页检查项实测；注意：接口与散热 |
| 高强度、多人或长时间项目 | 选「进阶」档（8,000–25,000）：NAS/阵列 + 10GbE + 异地备份 | 按本页检查项实测；注意：运维与电费 |
| 参数漂亮但拿不准 | 不凭标称或低价下单，先按本页「完整例子」逐项实测 | 任一项不过就停，不因为价格或单项参数妥协 |

<figure data-media-id="tools-buy-storage-deep-check">
  <img src="/images/diagrams/zh/tools-buy-storage-check-zh.svg" width="1280" height="720" alt="购买项目存储：速度、容量与备份 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“预算有限、先完成当前项目”，优先动作是“选「入门」档（1,000–3,000）：2–4TB 便携 SSD + 备份盘”，验证时看“按本页检查项实测；注意：容量与持续写入有限”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“现象 真正原因 修复动作”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“最坏一天两份仍有余量。”作为第一项，配合“最坏一天两份仍有余量。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

<h2>验收</h2><ul><li>最坏一天两份仍有余量。</li><li>持续写入达码率 2 倍。</li><li>拷贝速度实测达标。</li><li>连续 30 分钟不降速。</li><li>至少两份异地/异盘。</li><li>保修与恢复方案可查。</li></ul>
<h2>决策树：工作盘、备份、归档分开</h2>
<p>大多数人把“存储”当成一个盘，结果是工作盘坏了没有备份，归档盘又太慢。先分三层：工作盘要快，备份要独立，归档要能读十年。</p><ol><li>工作盘：SSD/RAID 0，容量覆盖当前项目，速度≥项目码率 2 倍。</li><li>备份：独立机械盘/NAS，至少一份离线。</li><li>归档：LTO 或冷备盘，能校验、能恢复。</li><li>每层都写清命名、校验和保留周期。</li></ol>
<h2>八项对比：容量、速度、冗余不能同时最优</h2>
<div class="table-scroll"><table class="data-table"><thead><tr><th>对比项</th><th>通过线</th><th>适用</th><th>不适用</th></tr></thead><tbody><tr><td>工作盘</td><td>持续写入≥项目码率 2 倍</td><td>剪辑</td><td>长期归档</td></tr><tr><td>RAID 0</td><td>双盘速度够，另有备份</td><td>工作盘</td><td>唯一副本</td></tr><tr><td>RAID 1/5</td><td>单盘故障可重建</td><td>团队共享</td><td>极高写入</td></tr><tr><td>NAS</td><td>10GbE 可达 500MB/s</td><td>多人协作</td><td>单人移动</td></tr><tr><td>移动硬盘</td><td>USB 10Gbps 稳定</td><td>现场备份</td><td>长期冷备</td></tr><tr><td>LTO</td><td>离线、可校验、寿命长</td><td>归档</td><td>频繁读取</td></tr><tr><td>云</td><td>恢复时间可接受</td><td>异地备份</td><td>大项目日剪</td></tr><tr><td>总成本</td><td>工作+备份+归档+恢复演练</td><td>任何项目</td><td>只看每 TB 单价</td></tr></tbody></table></div>
<h2>测试口径：持续写入和恢复演练</h2>
<p>连续写 30 分钟，记录速度、温度、掉盘；随机抽一个文件从备份恢复，记录耗时；核对 checksum。没有做的：实验室 IOPS、长期老化测试。</p>
<h2>继续读：存储与备份中枢</h2>
<p>先读卡，再读阵列和备份。</p><ul><li><a href="/article/buy-storage-cards/">购买存储卡：VPG、持续写入与发热</a></li><li><a href="/article/buy-nas-raid/">购买 NAS/RAID：吞吐、重建与噪声</a></li><li><a href="/article/ssd-raid/">SSD RAID：剪辑阵列</a></li><li><a href="/article/backup-3-2-1/">3-2-1 备份：当天做完</a></li><li><a href="/article/restore-test/">恢复演练：随机抽一个文件</a></li><li><a href="/article/storage/">素材管理：当天备份，命名可查</a></li><li><a href="/article/set-mediabay/">素材车：现场拷卡与命名</a></li><li><a href="/article/lto-archive/">LTO 归档：长期冷备</a></li><li><a href="/article/export-prores/">ProRes 导出：归档与交付</a></li><li><a href="/article/proxy-create/">代理生成：剪辑不卡</a></li></ul>
<h2>核验与价格日期</h2>
<p>核验日期：2026-11-23。价格为中国大陆渠道参考；持续写入与恢复时间是本机短测，不是实验室跑分。</p>
<!-- P5_EXTRA_START -->
<h2>购买顺序：先租再买</h2>
<p>先借一块卡/SSD 跑一次真实项目，记录持续写入和拷卡时间；再决定容量和冗余。</p><ol><li>先租一次目标机身和常用镜头，拍一条真实项目。</li><li>确认卡口、转接、自动对焦和供电。</li><li>把卡、电、监看、存储、维修算进总价。</li><li>留 10% 预算给意外和耗材。</li><li>第二支镜头等第一条片子交付后再买。</li></ol>
<h2>补：失败案例</h2>
<p>存储最常见的错误，是拿 RAID 0 当唯一副本。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>失败做法</th><th>后果</th><th>替换动作</th></tr></thead><tbody><tr><td>RAID 0 存唯一素材</td><td>一块盘坏，全项目丢失</td><td>独立备份</td></tr><tr><td>只测峰值速度</td><td>持续写入掉速，剪辑卡</td><td>30 分钟持续写</td></tr><tr><td>用 USB 集线器</td><td>带宽共享，速度腰斩</td><td>直连主机</td></tr></tbody></table></div>
<!-- P5_EXTRA2_START -->
<h2>补：购买前检查表</h2>
<p>存储在项目当天才暴露问题；买之前先做一次恢复演练。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>检查</th><th>通过线</th><th>记录</th></tr></thead><tbody><tr><td>持续写入</td><td>30 分钟不低于项目码率 2 倍</td><td>测速截图</td></tr><tr><td>备份</td><td>至少一份独立副本</td><td>备份清单</td></tr><tr><td>恢复</td><td>随机文件能恢复</td><td>恢复计时</td></tr><tr><td>校验</td><td>checksum 一致</td><td>校验工具</td></tr></tbody></table></div>
<!-- P5_EXTRA3_START -->
<h2>现场一句话</h2>
<p>工作盘可以坏，备份不能一起坏；这就是三层存储的全部意义。</p>



<figure class="article-photo" data-media-id="photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-topo" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-topo-400.webp 640w, /assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-topo-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sony-playstation-2-scph-5001-v9-caixa-original-topo-800.webp" alt="购买项目存储：速度、容量与备份 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：购买项目存储：速度、容量与备份。 <span class="media-credit">摄影：Deni Williams from São Paulo, Brasil / Brazil · CC BY 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-mixer-video" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-mixer-video-400.webp 640w, /assets/media/derived/photo-tools-mixer-video-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-mixer-video-800.webp" alt="购买项目存储：速度、容量与备份 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：购买项目存储：速度、容量与备份。 <span class="media-credit">摄影：Giacomob (mimap) · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [备份三件套](https://tvcn.org/article/tool-card-storage-kit/)，下游读 [无线领夹：藏麦与备份](https://shoot.tvcn.org/article/wireless-lav/)，横向读 [购买电池：容量、通信与安全](https://tools.tvcn.org/article/buy-batteries/)。

## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「决策树：工作盘、备份、归档分开」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171?hl=en) — 2026-11-26 访问。用于核对「先判断：你缺的是哪一环」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
- [S57] [Blackmagic：URSA Mini Pro 12K 规格](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — 2026-11-26 访问。用于核对「继续读：存储与备份中枢」一节的术语/方法/规则（URSA Mini Pro 12K 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20260924205730/https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs)
<!-- SOURCES_END -->

