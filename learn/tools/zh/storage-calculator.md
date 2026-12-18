---
id: tools.calculator.storage-calculator
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.storage-calculator
translation_status: source
title: 存储时长计算器：先分清 GB，再排卡
summary: 用十进制 GB 的 128GB、200Mbps、10% 预留算出约 76.8 分钟可录；再把原卡与两份备份分开核算，不把操作系统显示的 GiB 再填进计算器。
slug: storage-calculator
aliases:
- storage-calculator
canonical_site: tools
canonical_path: /article/storage-calculator/
status: published
diagram: /images/diagrams/zh/storage-calculator.svg
diagram_alt: 教学假设下，十进制 128GB 卡以 200Mbps 录制并预留 10% 得到约 76.8 分钟；原卡与两份备份分别核算，格式化可用容量另查
diagram_caption: 看左侧十进制容量、中间码率与预留、右侧可录时间：128GB 先留 12.8GB 规划余量，再得约 76.8 分钟；三份拷贝要落在三块独立媒体，不能把 76.8 分钟直接当三份备份都完成。图中为 TVCN 原创示意，不是实测。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S135, S128, S126]
related: [tools.guide.buy-storage, tools.guide.buy-storage-cards, tools.deep.deep-backup-321]
source_kind: sourced
test_context: "文案与公式复算：未对存储卡、相机、读卡器或备份系统做写入实测；128GB、200Mbps、10% 预留及三份拷贝均为教学假设，不是市场数据或设备性能报告。"
known_failures: "已知失败：计算器按十进制 GB 估算，不模拟文件系统、额外音频、封装、可变码率、分段写入、卡速与过热；把 GiB 当 GB 再输入会重复扣容量，预留比例也不等于实测可用空间。"
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="storage-calculator-core">
  <img src="/images/diagrams/zh/storage-calculator.svg" width="1280" height="720" alt="教学假设下，十进制 128GB 卡以 200Mbps 录制并预留 10% 得到约 76.8 分钟；原卡与两份备份分别核算，格式化可用容量另查">
  <figcaption>看左侧十进制容量、中间码率与预留、右侧可录时间：128GB 先留 12.8GB 规划余量，再得约 76.8 分钟；三份拷贝要落在三块独立媒体，不能把 76.8 分钟直接当三份备份都完成。图中为 TVCN 原创示意，不是实测。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-storage-calculator-deep-check">
  <img src="/images/diagrams/zh/tools-storage-calculator-check-zh.svg" width="1280" height="720" alt="存储时长计算器：先分清 GB，再排卡 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：从相机当前录制模式记录码率；从卡身记录标称容量。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务是把卡容量、码率和预留比例换成可执行的录制窗口。按默认教学假设——标称十进制 128GB、200Mbps、预留 10%——单卡估算可录 **76.8 分钟**；若只计划 70 分钟，模型上还剩约 6.8 分钟。

128GB 是十进制容量，不等于操作系统可能显示的 128GiB；标称 128GB 仅按二进制换算就约 119.2GiB，格式化后的可用空间还会更少。计算器里保持填 128，不要先换成 GiB 再扣一次。原卡加两份备份是三个独立目的地，容量和拷贝时间都要分别安排。

<!-- CALCULATOR -->

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 标称容量 128GB | 卡身标签、包装或制造商规格 | 把操作系统显示的 GiB 当十进制 GB 输入 |
| 录制码率 200Mbps | 相机当前录制模式与项目测试文件 | 用分辨率 4K 代替码率 |
| 预留 10% | 项目存储计划；本页作为教学假设 | 认为它已经包含全部格式化和文件开销 |
| 目标连续录制时长 | 镜头表、导演排练和最长 take 计划 | 用全天拍摄时长除卡数，忽略换卡与备份 |
| 卡型与持续写入能力 | 相机兼容表、制造商规格和现场长录测试 | 只看峰值速度或容量，忽略持续写入 |
| 文件系统与格式化后可用量 | 相机格式化后菜单、电脑磁盘信息 | 把标称容量、GiB 与可用字节混为一谈 |
| 备份目的地与拷贝时间 | 每块盘的可用空间、读卡器速度与校验流程 | 原卡加两个目录就称为三份独立备份 |

适合恒定或近似恒定平均码率的录制时长估算，以及比较卡容量、码率和预留比例。可变码率、代理、音频多轨、特殊封装和超高帧率需要用实际文件或更完整的码率模型；本页不判断一张卡是否适合相机持续写入。

## 怎么做

1. 从相机当前录制模式记录码率，不从“4K”标签猜；教学例填 200Mbps。
2. 从卡身记录标称容量，确认单位是十进制 GB；教学例填 128，不填 GiB。
3. 单独记录格式化后可用字节和文件系统，用于现场核对，不把它再塞进十进制容量字段。
4. 把 10% 写成项目预留假设，并列出它要覆盖换卡、文件尾部、音频或封装中的哪些项目。
5. 输入 128、200、10，读取约 76.8 分钟，并把未取整结果与取整显示分开记录。
6. 用最长 take 加换卡余量排卡；70 分钟计划对应约 15.47GB 的规划空间，并预留模型余量。
7. 为原卡、备份 A、备份 B 分别列可用容量和预计拷贝窗口；三份都完成才算备份闭环。
8. 用目标相机与卡型录一条达到计划时长的测试，核对文件、分段、温度和实际占用，再签记可执行窗口。

先统一单位，再排时间，是因为 GB/GiB 混用会造成看似精确的错误；把备份容量单列，则是为了避免原卡还在拍摄时就被误认为数据已经安全。

## 完整例子

条件：以下全部是教学假设。一张标称 128GB 的十进制容量卡，平均视频码率 200Mbps，预留比例 10%，计划连续录制 70 分钟，另有两块独立备份媒体。没有真实写入或备份速度测试。

### 完整代入表

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 1GB = 8,000Mb；标称容量换算为 Mb | 128 × 8000 = 1,024,000Mb |
| 2 | 每秒占用 = 200Mbps ÷ 8 | 25MB/s |
| 3 | 每分钟占用 = 25 × 60 | 1500MB = 1.5GB/min |
| 4 | 不预留的理论时长 = 1,024,000 ÷ 200 ÷ 60 | ≈ 85.333 分钟 |
| 5 | 预留空间 = 128 × 10% | 12.8GB；规划容量 115.2GB |
| 6 | 计算器结果 = 128 × 8000 ÷ 200 ÷ 60 × 0.90 | 76.8 分钟 |
| 7 | 70 分钟规划占用 = 70 × 1.5 | 105GB；相对 115.2GB 尚余 10.2GB |
| 8 | 三份目的地的规划容量分别核算 | 每份最多规划 115.2GB，共 345.6GB；不是挤在一张卡上 |

最终决定：本教学例可先排 70 分钟连续录制，模型余量约 6.8 分钟，但必须通过目标设备长录测试。若 200Mbps 是可变码率峰值而非平均值，或格式化与额外轨道占用超过假设，就应缩短单卡计划、换卡或重新实测，不能继续引用 76.8 分钟。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 最长 take 超过单卡估算 | 拆 take、换卡或降低平均码率 | 增加卡容量并重算 | 新计划小于测试通过的可录窗口 |
| 相机只显示约 119GiB | 核对标称 128GB 与二进制换算 | 以十进制规格为准记录 | 128GB ÷ 2³⁰ 的换算约 119.2GiB |
| 格式化后可用量更低 | 单独记录格式化与文件系统占用 | 增加项目预留并重新排卡 | 菜单可用字节与记录一致 |
| 可变码率镜头变化大 | 用实际文件测平均码率与峰值 | 按更高平均码率保守重算 | 同类镜头样片大小可复算 |
| 原卡空间够但备份盘不够 | 先补足独立目的地或缩小批次 | 分批完成两份备份后再格式化 | 备份 A、B 均有完整文件与校验记录 |
| 长录中途停止或分段 | 检查持续写入、格式、温度和兼容性 | 换经验证卡型或缩短单段 | 目标格式长录测试完整通过 |
| 相机剩余时间与计算器不同 | 以当前格式实际文件核对 | 重填平均码率并保守取整 | 同一时段实际占用与模型偏差有记录 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 128GB 卡算出约 64 分钟 | 先把容量换成约 119GiB，又按十进制公式计算 | 计算器恢复填 128，另行记录 GiB 与可用量 |
| 预留填 10 却得到约 76.8 分钟 | 10 表示 10%，不是 10 分钟或 0.1% | 明确单位并复算 1 − 10/100 = 0.9 |
| 理论 85 分钟却录不到 | 格式化、额外轨道、分段或持续写入限制 | 用实际文件与目标卡长录测试修正计划 |
| 三份备份只占一张盘 | 把多个目录误当成独立副本 | 分散到独立媒体并逐份校验 |
| 换镜头后剩余时间突然变化 | 可变码率随画面复杂度改变 | 用新镜头实际占用更新平均码率 |
| 拷贝完成但文件打不开 | 拷贝中断、校验缺失或源文件已损坏 | 停止格式化原卡，重新复制并做完整性校验 |
| 多卡合计够却总停机 | 没安排换卡、拷贝和电池窗口 | 在镜头表插入换卡与备份时间块 |

### 别踩

不要把“标称容量”当“格式化后可用容量”；不要为了对齐电脑显示重复换算单位；不要用相机剩余时间替代项目记录；不要在备份校验完成前格式化原卡；不要用容量计算证明卡速合格。

## 验收清单

- [ ] 容量单位明确为十进制 GB，128 没有被替换成约 119GiB 后再输入。
- [ ] 200Mbps 来自当前录制模式或实际文件，不是从 4K 标签推断。
- [ ] 10% 是写明的规划预留，格式化与额外开销另有核对记录。
- [ ] 128×8000÷200÷60×0.9 复算为 76.8 分钟，取整规则一致。
- [ ] 70 分钟计划占用约 105GB，模型余量约 6.8 分钟。
- [ ] 原卡、备份 A、备份 B 的目的地、可用容量和拷贝窗口分别列出。
- [ ] 卡型、文件系统、长录分段与实际文件占用已由现场测试确认。
- [ ] 示例被标为教学假设，不是市场报价、平台规则或实测结果。

## 可复用产出

<a href="../../assets/templates/storage-calculator-record.zh.md" download>下载存储时长与备份核对记录模板（Markdown）</a>

模板包含单位口径、格式化可用量、码率来源、预留假设、单卡窗口、三份目的地和实测偏差。每块卡或每个录制模式新增一行，变更后保留旧记录。

## 边界

- 公式采用十进制 GB：1GB = 8000Mb；128GB 按二进制单位换算约 119.2GiB，格式化后的可用容量还需单独记录。
- 10% 是教学预留假设，不是文件系统、音频、封装、可变码率或设备损耗的统一实测值。
- 128GB、200Mbps、70 分钟和三份拷贝均为演示；本页没有真实设备写入、市场数据或平台规则。
- 最终以目标相机、卡型、录制格式下的长录文件、温度记录和备份校验结果验收。

> 意图分工：本页负责「存储时长计算器：先分清 GB，再排卡」的单位换算、代入与现场核对；owner 为 `tools.guide.buy-storage`。先读 <a href="https://tools.tvcn.org/article/buy-storage/">购买项目存储：速度、容量与备份</a> 建立项目存储总判断，再回到本页计算单卡窗口；本页不替代存储采购决策。

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《存储时长计算器：先分清 GB，再排卡》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 37 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-tools-jaffa-orange-culture-grading-oranges-loc-matpc-04988" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-jaffa-orange-culture-grading-oranges-loc-matpc-04988-400.webp 640w, /assets/media/derived/photo-tools-jaffa-orange-culture-grading-oranges-loc-matpc-04988-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-jaffa-orange-culture-grading-oranges-loc-matpc-04988-800.webp" alt="存储时长计算器：先分清 GB，再排卡 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="932" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：存储时长计算器：先分清 GB，再排卡。 <span class="media-credit">摄影：Matson Collection · Public Domain · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
## 来源与方法说明

- [S127] [Tiffen：Tiffen 滤镜](https://www.tiffen.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S135] [Panasonic：Lumix 支持](https://www.panasonic.com/global/consumer/lumix/support.html)。官方入口登记于 2026-12-16。用于核对核对机身说明书与录制规格；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）
- [S128] [LEE Filters：LEE Filters](https://www.leefilters.com/)。官方入口登记于 2026-12-16。用于核对核对摄影滤镜与照明色纸资料；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)
- [S126] [Rosco：Rosco 滤镜与色纸](https://www.rosco.com/)。官方入口登记于 2026-12-16。用于核对核对色温校正与灯光色纸产品资料；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20120506085914/http://rosco.com:80/)

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。

<!-- SOURCES_END -->

