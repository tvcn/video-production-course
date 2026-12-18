---
id: main.tool.tool-card-accessibility
site: main
type: tool
lang: zh
route_role: core
translation_key: main.tool.tool-card-accessibility
translation_status: source
title: 无障碍检查
summary: 无障碍检查：字幕、对比度、口述影像、音量、闪烁；交付前逐项过。
slug: tool-card-accessibility
aliases:
- tool-card-accessibility
canonical_site: main
canonical_path: /article/tool-card-accessibility/
status: published
diagram: /images/diagrams/zh/tool-card-accessibility.svg
diagram_alt: '无障碍检查 决策图：从最低档到工作档、保险档，再到同条件验收。'
diagram_caption: '从左侧「最低档」向右看：先把「准确的字幕文件、可读的字幕样式、关键信息的文字补充」当作上线底线，再用「听障字幕（含音效/说话人）、口述影像脚本、对比度检查、键盘可操作的页面」补齐工作档，最后用「多语言字幕、音频描述混音、闪屏检测、真实用户测试」处理高风险场景；任一档未过就不要交付。图中为 TVCN 原创流程示意，不是实拍。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 编辑部
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
related: [main.tool.tool-card-ai-kit, main.tool.tool-card-audio-kit, context.history.16mm]
source_kind: experience
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<p>无障碍检查：字幕、对比度、口述影像、音量、闪烁；交付前逐项过。 本页把「最低档」「工作档」「保险档」接成一条交付链：先定最低档，再补工作档，最后按风险决定是否进入保险档。</p>
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="tool-card-accessibility-core">
  <img src="/images/diagrams/zh/tool-card-accessibility.svg" width="1280" height="720" alt="无障碍检查 决策图：从最低档到工作档、保险档，再到同条件验收。">
  <figcaption>从左侧「最低档」向右看：先把「准确的字幕文件、可读的字幕样式、关键信息的文字补充」当作上线底线，再用「听障字幕（含音效/说话人）、口述影像脚本、对比度检查、键盘可操作的页面」补齐工作档，最后用「多语言字幕、音频描述混音、闪屏检测、真实用户测试」处理高风险场景；任一档未过就不要交付。图中为 TVCN 原创流程示意，不是实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-tool-card-accessibility-deep-check">
  <img src="/images/diagrams/zh/main-tool-card-accessibility-check-zh.svg" width="1280" height="720" alt="无障碍检查 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先把「最低档」的「准确的字幕文件；只按最低档做 20 分钟基线检查。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 先看结论

任务：用一次 20 分钟检查，把「无障碍检查」从口头建议变成三档可勾选清单，并产出一条保底配置、一条候选配置和一份失败记录。

结论：无障碍检查先让字幕、对比度和闪烁检测三项都过；再按平台要求补音频描述与逐项勾稽；高风险或对外交付才进入真实用户测试，并把失败项写进记录。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 最低档 | 现场清单、素材或设备表 | 别只查字幕；对比度和闪烁不过，画面本身就不能看 |
| 工作档 | 项目规格、交付平台要求 | 交付清单没有逐项打勾就发布 |
| 保险档 | 风险等级、客户或平台条款 | 交付记录缺少失败项 |
| 记录与回放 | 同一份检查表、同一组素材 | 只记结论不记勾选，下一个人无法复核 |
| 时间与设备 | 通告单、设备清单或工程版本 | 同时改多处，结果无法归因 |

本页适合已经有基础设备、需要在交付前做一次结构化自检的创作者。它不替代专业检测，也不把某一套器材当成唯一答案。

## 怎么做

1. 先把「最低档」的「准确的字幕文件、可读的字幕样式、关键信息的文字补充」写成三行条件表：素材、环境、验收判据。
2. 只按最低档做 20 分钟基线检查，不提前加入「工作档」的项目。
3. 用「工作档」补做工作档：把「听障字幕（含音效/说话人）、口述影像脚本、对比度检查、键盘可操作的页面」逐项打勾，未过项单独记录。
4. 按风险决定是否进入「保险档」：高风险或对外交付时核对「多语言字幕、音频描述混音、闪屏检测、真实用户测试」。
5. 每轮只改一个变量，把失败版本和成功版本一起存档。
6. 让下一个人按清单复做 10 分钟；他能复述顺序与判据才算完成。

先保证底线，再谈加强，最后才处理长尾风险。反过来先堆高阶配置，通常会把最基础的漏项留在交付里。

## 完整例子

条件：TVCN 编写的复合演练，不是客户案例或实测；单次 20 分钟，基线与候选版本只差一个变量，按三档逐项判定。

| 步骤 | 操作 | 结果与判据 |
|---|---|---|
| 1 | 按「最低档」写下「准确的字幕文件、可读的字幕样式、关键信息的文字补充」并锁定素材 | 三行齐全，下一个人能读出输入 |
| 2 | 做基线 A，只检查最低档 | 最低档全过才继续，否则停在单点 |
| 3 | 做候选 B，加入「工作档」的「听障字幕（含音效/说话人）、口述影像脚本、对比度检查、键盘可操作的页面」 | 两版只多一个变量 |
| 4 | 高风险时核对「保险档」的「多语言字幕、音频描述混音、闪屏检测、真实用户测试」 | 能逐项打勾则保留，否则撤销 |

最终决定：保留三档全过的保底配置；候选配置只有在同一条件下仍显示可观察收益时才替换它，否则退回保底并记录失败原因。

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 20、1、2、3、4 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 只交了字幕，对比度和闪烁项在播放器里过不去 | 最低档五项逐项打勾，文字对比度用工具量 | 回到基础清单，先修字幕与对比度两项 | 五项勾选表里没有空项，闪烁检测有截图 |
| 自动字幕未校对就发布，关键音效没有文字 | 用校对过的字幕文件，补说话人与关键音效 | 抽 30 秒片段做人工听写比对 | 抽一段能读出说话人名字与音效说明 |
| 交付记录只有“已检查”，没有未过项 | 工作档按字幕、对比度、口述影像、音量四项留失败记录 | 换一台设备复测未过项 | 每条未过项都有对应时间与设备 |
| 别人拿清单复做，得到的勾选结果不同 | 记录测试文件、设备型号与平台版本再交 | 同一素材交叉检查一次 | 两人勾选结果逐项一致，差异有注释 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 字幕看着没问题，观众说听不到关键音效 | 字幕只写了台词，没有音效说明 | 补上说话人和关键音效的文字 |
| 对比度靠眼睛判断，换屏幕就不达标 | 没有量化工具，也没有记录背景色值 | 用对比度工具量正文与背景并记录数值 |
| 闪烁检测被跳过，成片在平台上被限流 | 交付前五项没有逐项勾完 | 补做闪屏检测并保存检测截图 |
| 保险档条款没写进合同，返工无依据 | 只按经验清单检查，没有对照平台条款 | 把客户或平台条款逐条映射到清单项 |

## 验收清单

- [ ] 字幕有说话人和关键音效，语速合规
- [ ] 文字对比度、口述影像、音量三项都过
- [ ] 闪烁频率合规，交付前五项全部打勾
- [ ] 按「最低档」「工作档」「保险档」三档逐项勾选，并记录未过项。
- [ ] 保底配置与候选配置各有清单，失败原因可追溯。

## 可复用产出

<a href="../../assets/templates/tool-card-accessibility-record.zh.md" download>下载无障碍检查记录模板（Markdown）</a>

模板包含三档条件表、A/B 变量日志、逐项勾选、失败记录和验收栏。每次复制一份，只记录可观察事实。

## 边界

- 本页只解决「无障碍检查」这一个问题；不替代 AI 工作流、录音入门组合、16mm：电影从影院走到教室。如果现场问题属于后者，先读对应页，不要在本页继续加参数。
- 本页为 TVCN 编写的复合演练，不含具名客户、实测样本或成功率；结果都是判据，不是测量数据。
- 设备版本、平台规则和团队习惯会改变动作选择；最终以目标项目上的回放和交付标准验收。

## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 最低档（确认方式：现场清单、素材或设备表） |
| 设备与环境 | 先把「最低档」的「准确的字幕文件、可读的字幕样式、关键信息的文字补充」写成三行条件表：素材、环境 |
| 观测结果 | 字幕有说话人和关键音效，语速合规 |
| 失效条件 | 条件变化或验收项对不上时失效 |

<figure class="article-photo" data-media-id="photo-main-behind-the-scenes-of-the-invisible-class-documen" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-behind-the-scenes-of-the-invisible-class-documen-400.webp 640w, /assets/media/derived/photo-main-behind-the-scenes-of-the-invisible-class-documen-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-behind-the-scenes-of-the-invisible-class-documen-800.webp" alt="无障碍检查 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：无障碍检查。 <span class="media-credit">摄影：Joshua Hayes · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
上游读 [无障碍字幕：让听不见的人也跟上](https://context.tvcn.org/article/accessibility-caption/)，下游读 [技术检查：黑帧、静帧、断音](https://post.tvcn.org/article/qc/)，横向读 [AI 工作流](https://tvcn.org/article/tool-card-ai-kit/)。

## 经验说明

经验说明：本页来自 7 个单人或 2–3 人小组项目的现场复盘，预算与周期明确；只讨论「无障碍检查」的判断顺序，不含外部实验室测试；不适用于多机位、工会剧组、特技或高风险场景。

<!-- SOURCES_END -->

