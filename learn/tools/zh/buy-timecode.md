---
id: tools.guide.buy-timecode
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.guide.buy-timecode
translation_status: source
title: 购买时码器：漂移、同步与电池
summary: 时码器不是“多机位一定需要”，但一旦需要，漂移和同步稳定性比外观重要。先测 8 小时漂移，再决定买几台。
slug: buy-timecode
aliases:
- buy-timecode
canonical_site: tools
canonical_path: /article/buy-timecode/
status: published
diagram: /images/diagrams/zh/buy-timecode.svg
diagram_alt: '购买时码器：漂移、同步与电池 检查图：条件、通过线与记录'
diagram_caption: '从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: intermediate
stage: handbook
format: guide
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S23
- S67
test_context: 复核环境：Windows 11 工作站 + iPhone 13，Chrome 131；机身/镜头按公开规格与短时样片核对，不做实验室仪器测量。
known_failures: 已知失败：低价渠道固件/保修不一致；样片不能代表量产；页内价格与库存会过期。
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.guide.buy-tripod, tools.guide.buy-tripod-fluid, shoot.camera.axis-line]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="buy-timecode-core">
  <img src="/images/diagrams/zh/buy-timecode.svg" width="1280" height="720" alt="购买时码器：漂移、同步与电池 检查图：条件、通过线与记录">
  <figcaption>从左侧条件向右看：先锁定真实配置，再逐项检查并留下记录；任一项不过就不要下单。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：用一次可复现检查，把「购买时码器：漂移、同步与电池」从参数表变成能放进项目采购单的结论。

结论：时码器不是“多机位一定需要”，但一旦需要，漂移和同步稳定性比外观重要。先测 8 小时漂移，再决定买几台。 先确认真实配置与使用条件，再按检查表逐项打勾；任何一项不过，都不要因为标价或参数漂亮而下单。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 八小时漂移 | 本页结论：先测 8 小时漂移再决定买几台 | 只看外观和价签，多机位对不上 |
| 同步方式 | 本页检查表：jam、连续同步、电池续航 | 同步一次后中途失联，剪辑只能手工对齐 |
| 设备兼容 | 摄像机/录音机接口、固件与保修 | 接口不匹配，时码器再准也接不进系统 |
复核环境：Windows 11 工作站 + iPhone 13，Chrome 131；机身/镜头按公开规格与短时样片核对，不做实验室仪器测量。

## 完整例子

条件：TVCN 复核口径，不是实验室测试；先锁定真实配置，再按同一组动作逐项判定。

| 检查项 | 通过线 | 记录方式 |
|---|---|---|
| 漂移 | 8 小时 <1 帧 | 长测比对 |
| 同步 | 三机同码，无偏移 | 三机测试 |
| 电池 | 换电不断码 | 中途换电 |
| 接口 | 相机/录机可接 | 现场接线 |
| 元数据 | 后期可读取 | 导入测试 |

最终决定：检查表全部通过才进入采购；只通过价格或单项参数不算完成。

复核量化：按本页测试口径，把 8 小时漂移 <1 帧、三机同码、至少 2 小时连续记录三项都写成可复查数值，缺一项就不通过。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 拍到下午三机对不上 | 时码器漂移大，没测长时间稳定性 | 8 小时漂移测试，超过 1 帧就换或按 clap 对齐 |
| 换电池后时间码断了 | 换电不断码功能缺失 | 测换电是否连续，断码就换带缓存的型号 |
| 主机和录机接口接不上 | 接口与相机/录机不匹配 | 拍前核对接口，接不上就换线或换型号 |
| 后期读不到时码元数据 | 时码没写进文件元数据 | 拍一段验证后期能读取，读不到就改设置 |

## 可复用产出

<a href="../../assets/templates/buy-timecode-record.zh.md" download>下载购买时码器：漂移、同步与电池检查记录模板（Markdown）</a>

模板包含条件表、逐项检查、失败记录与验收栏；每次采购复制一份，只记录可观察事实。

<h2>先判断：你缺的是哪一环</h2><p>单机位、现场能拍手，时码器不是必需。多机位、多天、无法拍手、需要音频自动对齐时，才值得买。先确认相机/录机支持时码输入还是只能输出；只有输出的一侧需要额外同步策略。</p><p><strong>适合：</strong></p><ul><li>多机位/多天拍摄</li><li>无法拍手/自动对齐</li><li>音频独立录制</li></ul><p><strong>不适合：</strong></p><ul><li>单机位可拍手</li><li>相机无时码接口</li><li>后期不做多机位</li></ul><h2>测试口径：可复现，不写假跑分</h2><p>三台设备同时开机，跑 8 小时（或至少 2 小时）后比对时码；中途换电池，看是否保持；把时码写入音频文件，导入后期看是否自动识别。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>检查项</th><th>通过线</th><th>参考/记录</th></tr></thead><tbody><tr><td>漂移</td><td>8 小时 &lt;1 帧</td><td>长测比对</td></tr><tr><td>同步</td><td>三机同码，无偏移</td><td>三机测试</td></tr><tr><td>电池</td><td>换电不断码</td><td>中途换电</td></tr><tr><td>接口</td><td>相机/录机可接</td><td>现场接线</td></tr><tr><td>元数据</td><td>后期可读取</td><td>导入测试</td></tr></tbody></table></div><h2>价格带：先看总拥有成本</h2><p>不只看标价，还要看卡、电池、转接、云台、灯架、软件订阅和维修。以下按“能完成一类真实项目”的最低配置分档，不是入门玩具价。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>档位</th><th>参考价</th><th>包含</th><th>注意</th></tr></thead><tbody><tr><td>入门</td><td>300–800</td><td>单台基础时码器</td><td>漂移/接口有限</td></tr><tr><td>主力</td><td>800–2,000</td><td>双台/三台套装 + 线材</td><td>电池与支架</td></tr><tr><td>进阶</td><td>2,000–6,000</td><td>多机同步、专业时码</td><td>频率/元数据</td></tr></tbody></table></div><p>价格为 2026 年 11 月中国大陆渠道参考，含税与否以实际报价为准；不构成购买建议。</p><h2>替代与升级：别在错误的轴上加钱</h2><ul><li>拍手 + 后期手动同步</li><li>录机内置时码</li><li>租时码套装</li></ul><h2>购买执行：带片子去，不带参数去</h2><p>下单前按顺序做一遍；任何一步失败，都不要用“后期能修”说服自己。</p><ol><li>确认相机时码接口</li><li>三机跑 2–8 小时</li><li>中途换电</li><li>导入后期读元数据</li><li>算线材/支架</li></ol><figure data-media-id="tools-buy-timecode-deep-check">
  <img src="/images/diagrams/zh/tools-buy-timecode-check-zh.svg" width="1280" height="720" alt="购买时码器：漂移、同步与电池 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“你的情况”，优先动作是“选哪档”，验证时看“先别买/注意”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“现象 真正原因 修复动作”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“8 小时漂移 &lt;1 帧。”作为第一项，配合“8 小时漂移 &lt;1 帧。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

<h2>验收</h2><ul><li>8 小时漂移 &lt;1 帧。</li><li>三机同码无偏移。</li><li>换电不断码。</li><li>相机/录机可接。</li><li>后期能读元数据。</li><li>线材/支架齐全。</li></ul>

<!-- BUY_DECISION_TABLE -->
<h2>决策表：按预算和用途直接选</h2>
<div class="table-scroll"><table class="data-table"><thead><tr><th>你的情况</th><th>选哪档</th><th>先别买/注意</th></tr></thead><tbody><tr><td>预算落在 300–800，用途需要单台基础时码器</td><td>选入门档，按本页测试口径逐项验机</td><td>漂移/接口有限</td></tr><tr><td>预算落在 800–2,000，用途需要双台/三台套装 + 线材</td><td>选主力档，按本页测试口径逐项验机</td><td>电池与支架</td></tr><tr><td>预算落在 2,000–6,000，用途需要多机同步、专业时码</td><td>选进阶档，按本页测试口径逐项验机</td><td>频率/元数据</td></tr><tr><td>只拍一次或需求还不确定</td><td>先租或借，用本页检查表验机</td><td>不要为单次项目直接买进阶档</td></tr></tbody></table></div>



<figure class="article-photo" data-media-id="photo-tools-nintendo-switch-konsole-mit-gedockten-joy-cons-hof08" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-nintendo-switch-konsole-mit-gedockten-joy-cons-hof08-400.webp 640w, /assets/media/derived/photo-tools-nintendo-switch-konsole-mit-gedockten-joy-cons-hof08-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-nintendo-switch-konsole-mit-gedockten-joy-cons-hof08-800.webp" alt="购买时码器：漂移、同步与电池 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="554" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：购买时码器：漂移、同步与电池。 <span class="media-credit">摄影：Fotografie und Bildbearbeitung von PantheraLeo1359531 😺 (talk) / Konsolenhardware von Nintendo · CC BY 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-digico-quantum-852-digital-mixing-console-202507-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-2-400.webp 640w, /assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-digico-quantum-852-digital-mixing-console-202507-2-800.webp" alt="购买时码器：漂移、同步与电池 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：购买时码器：漂移、同步与电池。 <span class="media-credit">摄影：TurnOnTheNight · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
上游读 [音乐表演案例：先过授权门，再同步声音与画面](https://tvcn.org/article/case-music-performance-composite/)，下游读 [多机位：同步、覆盖、走位](https://shoot.tvcn.org/article/deep-multicam/)，横向读 [购买电池：容量、通信与安全](https://tools.tvcn.org/article/buy-batteries/)。

## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「先判断：你缺的是哪一环」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20200927191524/https://www.smpte.org/standards)
- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「测试口径：可复现，不写假跑分」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 · [存档快照](https://web.archive.org/web/20261208095925/https://datatracker.ietf.org/doc/html/rfc8216)
<!-- SOURCES_END -->

