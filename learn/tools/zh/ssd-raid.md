---
id: tools.capability.ssd-raid
site: tools
type: tool
lang: zh
route_role: core
translation_key: tools.capability.ssd-raid
translation_status: source
title: SSD RAID：剪辑阵列
summary: SSD RAID 是剪辑工作盘，不是归档；阵列一坏，重建比备份更贵。
slug: ssd-raid
aliases:
- ssd-raid
canonical_site: tools
canonical_path: /article/ssd-raid/
status: published
diagram: /images/diagrams/zh/ssd-raid.svg
diagram_alt: SSD RAID：剪辑阵列的结构示意图。
diagram_caption: 看“建 RAID 0 只放工作素材”和“另设 RAID 1 或 NAS 做备份”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S127, S128, S129]
related: [tools.workflow.storage, tools.calculator.storage-calculator, shoot.camera.composition]
verified: 2026-11-23
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
---
<p>只有一块阵列、没有离线备份时，不要把它当唯一素材库。RAID 解决速度或单盘故障，不解决“整个项目消失”。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="ssd-raid-core">
  <img src="/images/diagrams/zh/ssd-raid.svg" alt="SSD RAID：剪辑阵列的结构示意图。">
  <figcaption>看“建 RAID 0 只放工作素材”和“另设 RAID 1 或 NAS 做备份”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-ssd-raid-deep-check">
  <img src="/images/diagrams/zh/tools-ssd-raid-check-zh.svg" width="1280" height="720" alt="SSD RAID：剪辑阵列 开工前三步现场核对示意图">
</figure>

## 先看结论

<p><strong>SSD RAID 是剪辑工作盘，不是归档；阵列一坏，重建比备份更贵。</strong></p>

## 先分清 RAID 与备份

<ul><li><strong>RAID 0：</strong>速度叠加、风险叠加；一块盘坏，整组素材可能都打不开。只适合可重生成的缓存。</li><li><strong>RAID 1/5/6：</strong>有冗余但仍不是备份；控制器坏、误删和勒索软件会同时影响整组。</li><li><strong>接口与散热：</strong>确认 Thunderbolt/USB 版本、持续写入和散热；剪辑阵列过热会掉速。</li></ul>

## 三种原因

<p>针对“SSD RAID：剪辑阵列”，先按三个方向排查；练“SSD RAID：剪辑阵列”时一次只动一个变量，录 30 秒对照，看画面变化落在哪个环节。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>RAID 0 当唯一备份</td><td>一块盘坏，全部素材丢失</td><td>RAID 0 只做工作盘，另做备份</td></tr><tr><td>接口带宽不够</td><td>USB 10Gbps 跑不满多盘阵列</td><td>确认主机接口和线材</td></tr><tr><td>散热不足</td><td>持续写入降速，剪辑卡顿</td><td>测 30 分钟持续写入</td></tr></tbody></table></div>

## 修法

<p>RAID 不是备份，是可用性和速度工具。先保证有一份独立备份，再谈阵列。</p><ol><li>双盘 RAID 0 做工作盘，另用单盘/ NAS 做备份。</li><li>用 10Gbps 以上接口，线材和扩展卡都要匹配。</li><li>给阵列留散热空间，避免叠放。</li><li>每月做一次恢复演练，随机抽一个文件。</li></ol>

## 适用范围与边界

<ul><li>别把 RAID 0 当唯一存储；一块盘坏，全部素材一起没</li></ul>

## 操作步骤

<ol><li>建 RAID 0 只放工作素材。</li><li>另设 RAID 1 或 NAS 做备份。</li><li>跑满盘测试，看降速。</li><li>用 AJA/Blackmagic 测持续读写，不只看峰值。</li><li>连续写 30 分钟，记录速度、温度、是否掉盘。</li><li>确认备份存在，且恢复演练成功过一次。</li></ol>

## 完整例子

代入本页对象复现一次：建 RAID 0 只放工作素材。

复算：建 RAID 0 只放工作素材，用 10Gb 链路，写 30 秒素材后读取校验 5 次，30 分钟内能回套原项目才算可用。

## 失败与修复

<p>别把 RAID 0 当唯一存储；一块盘坏，全部素材一起没。</p>

<p>处理“SSD RAID：剪辑阵列”时，下面三种做法会更糟；先选一个替换动作，别同时改三个变量。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>失败做法</th><th>为什么会更糟</th><th>替换动作</th></tr></thead><tbody><tr><td>RAID 0 存唯一素材</td><td>一块盘故障全丢</td><td>独立备份</td></tr><tr><td>只看峰值速度</td><td>持续写入掉速，剪辑卡</td><td>30 分钟测试</td></tr><tr><td>用 USB 集线器</td><td>带宽共享，速度腰斩</td><td>直连主机</td></tr></tbody></table></div>

## 验收

| 检查项 | 合格信号 | 记录 |
|---|---|---|
| 检查 1 | RAID 0 只存工作素材，原始素材另有备份。 | 通过/不通过，记日期 |
| 检查 2 | RAID 1 或 NAS 的备份任务在运行。 | 通过/不通过，记日期 |
| 检查 3 | 满盘测试记录了写入降速幅度。 | 通过/不通过，记日期 |
| 检查 4 | 能用「SSD RAID：剪辑阵列」的判断处理一个新案例，并写下依据。 | 通过/不通过，记日期 |
| 检查 5 | 在「SSD RAID：剪辑阵列」的练习里留下输入、观察与结果记录，别人能照着复核。 | 通过/不通过，记日期 |

## 可复用产出

<a href="../../assets/templates/ssd-raid-record.zh.md" download>下载ssd raid工作记录模板（Markdown）</a>

<figure class="article-photo" data-media-id="photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102-400.webp 640w, /assets/media/derived/photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-lily-cao-s-flute-bag-and-wireless-microphone-2022102-800.webp" alt="SSD RAID：剪辑阵列 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：SSD RAID：剪辑阵列。 <span class="media-credit">摄影：Solomon203 · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S127] [LEE Filters：彩色效果滤镜](https://www.leefilters.com/lighting/colour-effect-1.html)。参考资料核对日期：2026-12-16。用于核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S128] [Sundance Institute：Artist Accelerator 艺术家扶持项目](https://www.sundance.org/artist-accelerator/)。参考资料核对日期：2026-12-16。用于核对摄影滤镜与照明色纸资料；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S129] [Manfrotto：Manfrotto 支持](https://www.manfrotto.com/global-en/)。参考资料核对日期：2026-12-16。用于核对三脚架、云台与承重说明；不替代现场测试，具体规格与条款以官网现行版本为准。

<!-- SOURCES_END -->
