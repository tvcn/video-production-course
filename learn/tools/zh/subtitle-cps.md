---
id: tools.calculator.subtitle-cps
site: tools
type: calculator
lang: zh
route_role: core
translation_key: tools.calculator.subtitle-cps
translation_status: source
title: 字幕 CPS 计算器：项目工作线不是平台规则
summary: 用 24 字、2 秒算出 12 CPS，对照项目自设工作线与地区/平台书面规格分别判断；超线先删字或增加显示时间，不靠缩小字号。
slug: subtitle-cps
aliases:
- subtitle-cps
canonical_site: tools
canonical_path: /article/subtitle-cps/
status: published
diagram: /images/diagrams/zh/subtitle-cps.svg
diagram_alt: 教学字幕含标点共 24 字、显示 2 秒得到 12 CPS；项目工作线假设为 12 CPS，地区或平台规格须另查，修改后再实播核对
diagram_caption: 看左侧 24 字与 2 秒、中间 12 CPS、右侧两类判断：项目线决定本片是否可读，地区/平台规格决定是否可交付；两者不能互相冒充。据此删字、延长或拆成有独立显示时间的字幕。图中为 TVCN 原创示意，不是平台规则。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S128, S139]
related: [tools.tutorial.subtitle-srt, tools.tutorial.sync-multicam, shoot.camera.composition]
source_kind: sourced
test_context: "文案与公式复算：未招募观众、未做平台上传或设备播放测试；24 字、2 秒、项目工作线 12 CPS 与修改方案均为教学假设，不是地区法规、平台规则或阅读实测。"
known_failures: "已知失败：CPS 是平均值，不反映画面信息量、专名、数字、语言熟练度与显示设备；不同平台计数口径和时间制式可能不同，计算器的 9/15 提示不是合规认证。"
content_type: practical-guide
formats: []
stages: ["sound", "generation", "finish"]
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="subtitle-cps-core">
  <img src="/images/diagrams/zh/subtitle-cps.svg" width="1280" height="720" alt="教学字幕含标点共 24 字、显示 2 秒得到 12 CPS；项目工作线假设为 12 CPS，地区或平台规格须另查，修改后再实播核对">
  <figcaption>看左侧 24 字与 2 秒、中间 12 CPS、右侧两类判断：项目线决定本片是否可读，地区/平台规格决定是否可交付；两者不能互相冒充。据此删字、延长或拆成有独立显示时间的字幕。图中为 TVCN 原创示意，不是平台规则。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-subtitle-cps-deep-check">
  <img src="/images/diagrams/zh/tools-subtitle-cps-check-zh.svg" width="1280" height="720" alt="字幕 CPS 计算器：项目工作线不是平台规则 开工前三步现场核对示意图">
</figure>

## 先看结论

任务是先算密度，再分别过“项目可读性”和“交付合规性”两关。默认教学字幕含标点共 24 字、显示 2 秒，**CPS = 24 ÷ 2 = 12**。若项目工作线假设为 12 CPS，这条刚好压线；页面计算器把它归入通用的 9–15“合适”区间，并不证明任何平台接受。

地区或平台规格要查交付方现行书面要求，确认适用地区、语言、计数口径、时间制式和版本。工作线可以比规格更严，但不能替代规格；反过来，低于某个规格上限也不保证观众读得完。

<!-- CALCULATOR -->

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 字符数 24，含标点 | 字幕文件中的实际文本与项目计数规则 | 按字数估算，漏空格、标点或换行 |
| 显示时长 2 秒 | 入点/出点或 SRT 时间码，统一时间制式 | 用预览窗口长度代替字幕实际显示时间 |
| 项目工作线 12 CPS | 项目字幕规范或导演/审片确认 | 把自设目标写成平台上限 |
| 地区与交付平台 | 交付清单、合同和上传账号地区 | 用别国页面或其他平台的规则替代 |
| 平台计数口径 | 现行书面规范：字符、词、行、标点是否计入 | 默认英文按词、中文按字却不记录依据 |
| 语言与文本复杂度 | 台词、专名、数字、翻译稿和目标观众 | 用平均 CPS 掩盖难读专名 |
| 播放设备与字幕样式 | 目标手机、电视、字幕安全区和字号 | 缩字号塞字，或只在大监看审查 |

适合解说、访谈、广告和剧情片的字幕密度初筛，以及修改前后复算。快语速对白、唱词、多语种同屏、烧录与嵌入式字幕混用、无障碍字幕等需要另定规范；CPS 不能单独证明内容准确、同步正确或符合交付要求。

## 怎么做

1. 先写项目工作线及其来源；本教学例采用 12 CPS，并明确它不是平台规则。
2. 单独记录交付地区、平台、语言和规范版本；若尚未取得书面规格，把合规状态标为“待核”。
3. 选定字符计数规则。复现本页时，24 包含标点；换语言或平台前先确认空格、标点和换行怎么算。
4. 从字幕入点与出点计算显示秒数；教学例为 2.0 秒，注意时间制式和取整方式。
5. 在计算器输入 24 和 2，记录 12 CPS，再与项目工作线比较，不与计算器提示混为一谈。
6. 若超项目线，先删无意义赘词；需要保留原意时延长显示，或拆成各自有足够显示时间的字幕。
7. 修改后重新计数、重算 CPS，并按地区/平台口径再查一遍；任一口径变更都新增记录。
8. 以成片速度在目标设备播放，检查专名、数字、画面冲突与同步，再签记可读性和交付状态。

先分两条判断线，是因为“看得完”和“交得出去”不是同一个问题。拆句如果没有增加总显示时间，两条各显示 1 秒，CPS 仍是 12，不会自动变慢。

## 完整例子

设定：以下全部是教学假设。一条中文字幕含标点共 24 字，显示 2.0 秒；项目工作线暂定 12 CPS。没有取得任何地区或平台的现行书面规格，也没有观众测试。

### 完整代入表

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | 按含标点口径逐字计数 | 24 字 |
| 2 | 显示时长 = 出点 − 入点 | 2.0 秒 |
| 3 | CPS = 字符数 ÷ 显示秒数 = 24 ÷ 2 | 12 CPS |
| 4 | 与项目工作线 12 CPS 比较 | 12 ≤ 12，项目线压线通过 |
| 5 | 读取计算器通用提示 | 9 < 12 ≤ 15，显示“合适”；不是平台认证 |
| 6 | 方案 A：删去 4 字，保持 2.0 秒 | 20 ÷ 2 = 10 CPS |
| 7 | 方案 B：保留 24 字，延长到 3.0 秒 | 24 ÷ 3 = 8 CPS |
| 8 | 方案 C：拆成 12 字两条，各显示 2.0 秒 | 每条 6 CPS；总显示需 4.0 秒 |

复算：一条 24 字字幕显示 2.0 秒得 12 CPS，删 4 字保持 2.0 秒降到 10 CPS、或延长到 3.0 秒降到 8 CPS，两案都压在项目线 12 以下且保原意。

最终决定：先采用方案 A 或 B，保持原意与同步；若必须拆句，采用方案 C 并确认剪辑中确实有 4 秒显示空间。地区/平台交付状态仍为“待核”，不能因项目线通过就改成“合规”。

## 怎么选

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| CPS 超过项目工作线 | 删除赘词并保持关键信息 | 延长显示或拆分镜头 | 新字符数与秒数可复算 |
| 删除字词会改变原意 | 延长显示或调整剪辑 | 改写为更短等义表达并审校 | 翻译/导演确认原意未变 |
| 拆句后总时长不够 | 不要只在原 2 秒内拆两条 | 延长出点或改剪切点 | 每条都有真实显示秒数 |
| 项目线低于平台书面上限 | 仍按项目线保证可读 | 记录差异并由负责人批准例外 | 项目记录与平台版本同时存在 |
| 平台计数口径不同 | 按该口径重新计数 | 将合规状态保持为待核 | 规范条款和计数样例可追溯 |
| 专名或数字导致读不完 | 单独延长并保留语义 | 拆成两条或改视觉呈现 | 目标设备正常速度一次读完 |
| 双语同屏过于拥挤 | 先保证主语言，减少同屏信息 | 分时显示或单独交付语言版 | 两种语言都完成播放复核 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 拆成两条后仍然读不完 | 两条各只有 1 秒，总显示时间没有增加 | 给每条独立时长，重新计算 CPS |
| 页面“合适”却被平台退回 | 通用提示被误当成交付规格 | 查现行书面要求，按平台口径重做 |
| 同一句在不同软件结果不同 | 空格、标点、换行或时间制式计数不同 | 固定计数规则并保存原始时间码 |
| 数字很低但观众仍停顿 | 专名、生词、画面信息或字号造成认知负担 | 单独播放测试并延长关键句 |
| 为了压 CPS 不断缩字号 | 用视觉缩小替代时间与文本设计 | 恢复可读字号，删字或延长 |
| 延长字幕后与下一句重叠 | 只改出点，没有检查相邻字幕 | 逐条检查入出点、间隔和同步 |
| 英文按字数算完仍超交付线 | 规范可能要求按词或另一种口径 | 按该规范重做计数并记录转换方法 |

### 别踩

不要把计算器的 9–15 提示写成行业统一标准；不要把地区/平台规则套到所有观众；不要用缩字号掩盖密度；不要把“平均 CPS 合格”写成“观众一定读得完”；不要在没有增加显示时间时声称拆句降低了 CPS。

## 验收清单

- [ ] 24 字、2.0 秒及含标点计数规则有原始字幕记录。
- [ ] 24 ÷ 2 复算为 12 CPS，时间制式与取整方式已注明。
- [ ] 项目工作线 12 CPS 标为教学假设，没有写成平台规则。
- [ ] 地区、平台、语言、规范版本和计数口径已记录，或明确标为待核。
- [ ] 修改后的字符数与显示秒数重新计算，拆句有独立显示时间。
- [ ] 专名、数字、双语义和难句经过单独播放检查。
- [ ] 字幕字号、安全区、入出点和同步在目标设备上通过复核。
- [ ] 示例没有被写成阅读实测、观众研究或平台合规证明。

## 可复用产出

<a href="../../assets/templates/subtitle-cps-record.zh.md" download>下载字幕 CPS 与规格核对记录模板（Markdown）</a>

模板包含项目工作线、地区/平台规格来源、计数口径、入出点、修改前后 CPS、目标设备复核和待核事项。每条重点字幕新增一行，规范更新时保留旧版本记录。

## 边界

- CPS = 字符数 ÷ 显示秒数，只是平均密度；不模拟理解、记忆、画面冲突、阅读设备或观众语言能力。
- 项目工作线 12 CPS 与计算器 9/15 提示都是本页教学或通用提示，不是地区法规、平台规则或行业统一标准。
- 24 字、2 秒及三种修改方案均为教学假设；本页没有观众测试、平台上传或实测数据。
- 最终以项目可读性复核和交付方现行书面规格分别验收；任一缺失都不能宣称合规。

<figure class="article-photo" data-media-id="photo-tools-shure-fp24-preamp-connected-to-an-edirol-r-09" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-shure-fp24-preamp-connected-to-an-edirol-r-09-400.webp 640w, /assets/media/derived/photo-tools-shure-fp24-preamp-connected-to-an-edirol-r-09-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-shure-fp24-preamp-connected-to-an-edirol-r-09-800.webp" alt="字幕 CPS 计算器：项目工作线不是平台规则 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：字幕 CPS 计算器：项目工作线不是平台规则。 <span class="media-credit">摄影：dobroide · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S127] [LEE Filters：彩色效果滤镜](https://www.leefilters.com/lighting/colour-effect-1.html)。参考资料核对日期：2026-12-16。用于核对摄影滤镜种类与系数说明；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S128] [Sundance Institute：Artist Accelerator 艺术家扶持项目](https://www.sundance.org/artist-accelerator/)。参考资料核对日期：2026-12-16。用于核对摄影滤镜与照明色纸资料；不替代现场测试，具体规格与条款以官网现行版本为准。
- [S139] [Sound Devices：Sound Devices 支持](https://www.sounddevices.com/support/)。参考资料核对日期：2026-12-16。用于核对录音机、时码与输入设置；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261028120819/https://www.sounddevices.com/support/)

<!-- SOURCES_END -->
